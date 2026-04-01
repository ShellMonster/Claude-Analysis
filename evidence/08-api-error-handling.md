# API 错误处理与风控响应

## 一、HTTP 状态码到处理策略的映射

| 状态码 | 分类标签 (classifyAPIError) | 重试策略 | 用户消息 | 源码位置 |
|--------|---------------------------|----------|----------|----------|
| 400 | prompt_too_long / image_too_large / tool_use_mismatch / invalid_model / pdf_too_large / pdf_password_protected | 不重试(除 max_tokens overflow) | 具体错误描述 | errors.ts:560-733 |
| 401 | auth_error / invalid_api_key / oauth_org_not_allowed | 重试(刷新 token) | "Please run /login" 或 CCR 模式 "Authentication error" | errors.ts:864-883, withRetry.ts:773-776 |
| 403 | auth_error / token_revoked / oauth_org_not_allowed | 重试(刷新 token) | "OAuth token revoked · Please run /login" 等 | errors.ts:838-883, withRetry.ts:779-781 |
| 404 | client_error (fallback) | 不重试 | "The model X is not available" + /model 建议 | errors.ts:905-914 |
| 408 | server_error | 重试 | — | withRetry.ts:760 |
| 409 | server_error | 重试 | — | withRetry.ts:763 |
| 413 | client_error | 不重试 | "Request too large" | errors.ts:659-664 |
| 429 | rate_limit | 条件重试(非订阅用户/企业用户) | 速率限制消息(见下文) | errors.ts:466-558, withRetry.ts:767-769 |
| 500+ | server_error | 重试 | — | withRetry.ts:784 |
| 529 | server_overload / repeated_529 | 重试(最多3次后 fallback) | "Repeated 529 Overloaded errors" | errors.ts:1002-1008, withRetry.ts:327-365 |
| 连接错误 | connection_error / ssl_cert_error | 重试 | SSL/CloudFlare 错误消息 | errorUtils.ts:200-260 |
| 超时 | api_timeout | 重试 | "Request timed out" | errors.ts:434-443 |

### 特殊错误处理

| 错误类型 | 分类标签 | 处理方式 |
|----------|----------|----------|
| SDK Timeout (APIConnectionTimeoutError) | api_timeout | 返回 "Request timed out" 消息 |
| SSL 证书错误 (14种 OpenSSL 错误码) | ssl_cert_error | 返回具体 SSL 错误消息 + 代理建议 |
| CloudFlare HTML 错误页 | connection_error | sanitizeMessageHTML 提取 <title> |
| ImageSizeError / ImageResizeError | — | 返回 "Image was too large" |
| Credit balance too low | credit_balance_low | 返回 "Credit balance is too low" |
| Organization disabled | invalid_request | 区分 env var / OAuth 场景 |
| Emergency capacity off switch | capacity_off_switch | "Opus is experiencing high load" |
| Refusal (stop_reason) | — | Usage Policy 违规提示 + 模型切换建议 |

## 二、重试策略详细参数

### 核心参数
- **默认最大重试次数**: 10 次 (`DEFAULT_MAX_RETRIES = 10`)
- **可通过环境变量覆盖**: `CLAUDE_CODE_MAX_RETRIES`
- **基础延迟**: 500ms (`BASE_DELAY_MS = 500`)
- **最大延迟上限**: 32,000ms (32秒)
- **退避策略**: 指数退避 + 抖动
  - 公式: `min(500 * 2^(attempt-1), 32000) + random(0, 0.25 * baseDelay)`
  - 示例: attempt 1 → 500-625ms, attempt 2 → 1000-1250ms, attempt 3 → 2000-2500ms, ..., attempt 7+ → 32000-40000ms

### Retry-After 头处理
- 如果服务器返回 `retry-after` 头，直接使用该值(秒转毫秒)
- `retry-after` 优先级高于指数退避计算

### shouldRetry() 决策逻辑 (withRetry.ts:696-787)

```
1. Mock 错误 → 不重试
2. 持久模式 + 429/529 → 始终重试
3. CCR 模式 + 401/403 → 重试(绕过 x-should-retry)
4. overloaded_error 消息 → 重试
5. max_tokens overflow → 重试(调整 max_tokens)
6. x-should-retry: true → 订阅用户不重试, 企业用户重试
7. x-should-retry: false → Ant 用户 5xx 重试, 其他不重试
8. APIConnectionError → 重试
9. 408 → 重试
10. 409 → 重试
11. 429 → 非订阅用户或企业用户重试
12. 401 → 清除 API key 缓存后重试
13. 403 OAuth token revoked → 重试
14. 5xx → 重试
15. 其他 → 不重试
```

### 529 特殊重试逻辑
- **最大 529 重试次数**: 3 次 (`MAX_529_RETRIES = 3`)
- **仅前台查询源重试 529**: repl_main_thread, sdk, agent:*, compact, hook_agent, hook_prompt, verification_agent, side_question, auto_mode, bash_classifier
- **后台查询源(标题/摘要/建议/分类器)**: 遇到 529 立即放弃，不重试
- **连续 529 达到上限后**: 触发 model fallback 或抛出 REPEATED_529_ERROR_MESSAGE

### 持久重试模式 (Unattended Retry)
- **启用条件**: `CLAUDE_CODE_UNATTENDED_RETRY=1` + feature flag `UNATTENDED_RETRY`
- **最大退避**: 5 分钟 (`PERSISTENT_MAX_BACKOFF_MS = 5 * 60 * 1000`)
- **重置上限**: 6 小时 (`PERSISTENT_RESET_CAP_MS = 6 * 60 * 60 * 1000`)
- **心跳间隔**: 30 秒 (`HEARTBEAT_INTERVAL_MS = 30_000`)
- **429 特殊处理**: 读取 `anthropic-ratelimit-unified-reset` 头等待到重置时间
- **长等待分块**: 超过 60 秒的等待分块为 30 秒心跳，防止宿主环境标记空闲

### 401 Token 刷新流程
1. 检测到 401 错误
2. 获取当前 OAuth access token
3. 调用 `handleOAuth401Error(failedAccessToken)` 刷新 token
4. 重新创建 API client (`getClient()`)
5. 清除 API key helper 缓存
6. 重试请求

### ECONNRESET/EPIPE 处理
- 检测到陈旧连接 → 禁用 keep-alive (`disableKeepAlive()`)
- 重新创建 client 连接

## 三、风控降级行为

### Model Fallback (模型降级)

**触发条件**:
- 连续 529 错误达到 3 次 (`MAX_529_RETRIES = 3`)
- 且用户使用非自定义 Opus 模型 (`isNonCustomOpusModel`) 或设置了 `FALLBACK_FOR_ALL_PRIMARY_MODELS`
- 且有 `fallbackModel` 配置

**降级流程**:
1. `consecutive529Errors` 计数器递增
2. 达到阈值 → 抛出 `FallbackTriggeredError(originalModel, fallbackModel)`
3. 上层捕获后切换到 fallback model 重新发起请求
4. 记录 `tengu_api_opus_fallback_triggered` 事件

**外部用户特殊处理**:
- 如果没有 fallbackModel 且是外部用户 → 抛出 "Repeated 529 Overloaded errors"

### Fast Mode Cooldown (快速模式冷却)

**触发条件**:
- Fast mode 活跃时收到 429 或 529 错误
- 且非持久重试模式

**决策逻辑** (withRetry.ts:267-305):
1. **Overage 被拒绝**: 如果 `anthropic-ratelimit-unified-overage-disabled-reason` 头存在 → 永久禁用 fast mode
2. **短 Retry-After (< 20秒)**: 等待后保持 fast mode 重试(保留 prompt cache)
3. **长 Retry-After (>= 20秒) 或无 Retry-After**: 触发 cooldown

**Cooldown 参数**:
- **默认持续时间**: 30 分钟 (`DEFAULT_FAST_MODE_FALLBACK_HOLD_MS = 30 * 60 * 1000`)
- **最短持续时间**: 10 分钟 (`MIN_COOLDOWN_MS = 10 * 60 * 1000`)
- **短重试阈值**: 20 秒 (`SHORT_RETRY_THRESHOLD_MS = 20 * 1000`)
- **Cooldown 原因**: `rate_limit` 或 `overloaded`

**Cooldown 期间行为**:
- `retryContext.fastMode = false` → 切换到标准速度模型
- `triggerFastModeCooldown(resetTimestamp, reason)` 设置运行时状态
- 状态变为 `{ status: 'cooldown', resetAt, reason }`
- Cooldown 过期后自动恢复 fast mode

**Fast Mode 永久禁用场景**:
1. API 返回 400 "Fast mode is not enabled" → `handleFastModeRejectedByAPI()`
2. Overage 被拒绝(非 out_of_credits) → `handleFastModeOverageRejection()`
3. Org 级别禁用 → prefetch 检测到后永久关闭

### Fast Mode 可用性检查链
1. `isFastModeEnabled()` → 环境变量 `CLAUDE_CODE_DISABLE_FAST_MODE` 未设置
2. `isFastModeAvailable()` → 无禁用原因
3. `isFastModeSupportedByModel()` → 仅 Opus 4.6 模型
4. `isFastModeCooldown()` → 未在 cooldown 中
5. Org 状态检查 → API 预检 `/api/claude_code_penguin_mode`

## 四、用户可见的风控相关消息列表

### 速率限制消息 (rateLimitMessages.ts)

| 消息 | 触发条件 | 严重级别 |
|------|----------|----------|
| "You've hit your {limit} · resets {time}" | 限制被拒绝(rejected) | error |
| "You've hit your {limit}. If you have feedback... /reset-limits" | Ant 用户限制被拒绝 | error |
| "You've used {N}% of your {limit} · resets {time}" | 接近限制(warning, >70% 利用率) | warning |
| "Approaching {limit} · resets {time}" | 接近限制(无利用率数据) | warning |
| "You're now using extra usage · Your {limit} resets {time}" | 进入 overage 模式 | info |
| "You're close to your extra usage spending limit" | Overage 接近上限 | warning |
| "You're out of extra usage · resets {time}" | Overage 额度用尽 | error |

### 限制类型名称映射

| rateLimitType | 显示名称 | Pro/Enterprise 显示 |
|---------------|----------|---------------------|
| five_hour | session limit | session limit |
| seven_day | weekly limit | weekly limit |
| seven_day_opus | Opus limit | Opus limit |
| seven_day_sonnet | Sonnet limit | weekly limit (Pro/Enterprise) |
| overage | extra usage limit | extra usage limit |

### Upsell 提示 (warning 消息附加)

| 场景 | 提示 |
|------|------|
| 5小时限制 + Team/Enterprise + 无 overage | "/extra-usage to request more" |
| 5小时限制 + Pro/Max | "/upgrade to keep using Claude Code" |
| Overage 接近上限 + Team/Enterprise + 无 overage | "/extra-usage to request more" |

### 认证错误消息

| 消息 | 触发条件 |
|------|----------|
| "Not logged in · Please run /login" | x-api-key 错误(OAuth 用户) |
| "Invalid API key · Fix external API key" | x-api-key 错误(外部 API key) |
| "OAuth token revoked · Please run /login" | OAuth token 被撤销 |
| "Your account does not have access to Claude Code. Please run /login." | Org 不允许 OAuth |
| "Authentication error · This may be a temporary network issue" | CCR 模式认证错误 |
| "Your ANTHROPIC_API_KEY belongs to a disabled organization · ..." | Org 被禁用 + env var |

### 容量/过载消息

| 消息 | 触发条件 |
|------|----------|
| "Repeated 529 Overloaded errors" | 连续 529 超过上限 |
| "Opus is experiencing high load, please use /model to switch to Sonnet" | Emergency off switch |
| "API Error: Request rejected (429) · {detail}" | 无 quota 头的 429 |
| "API Error: Extra usage is required for 1M context · ..." | 长上下文需要 extra usage |

### Fast Mode 消息

| 消息 | 触发条件 |
|------|----------|
| "Fast mode requires a paid subscription" | 免费用户 |
| "Fast mode has been disabled by your organization" | Org 禁用 |
| "Fast mode requires extra usage billing · /extra-usage to enable" | 未启用 extra usage |
| "Fast mode unavailable due to network connectivity issues" | 网络错误 |
| "Fast mode disabled · extra usage credits exhausted" | 额度用尽 |
| "Fast mode disabled · extra usage disabled by your organization" | Org 级别禁用 |
| "Fast mode disabled · extra usage spending cap reached" | Org 消费上限 |
| "Fast mode disabled · extra usage disabled for your account" | 账户级别禁用 |
| "Fast mode disabled · extra usage not available for your plan" | 计划不支持 |

### SSL/连接错误消息 (errorUtils.ts)

| 消息 | SSL 错误码 |
|------|------------|
| "Unable to connect to API: SSL certificate verification failed" | UNABLE_TO_VERIFY_LEAF_SIGNATURE, UNABLE_TO_GET_ISSUER_CERT, UNABLE_TO_GET_ISSUER_CERT_LOCALLY |
| "Unable to connect to API: SSL certificate has expired" | CERT_HAS_EXPIRED |
| "Unable to connect to API: SSL certificate has been revoked" | CERT_REVOKED |
| "Unable to connect to API: Self-signed certificate detected" | DEPTH_ZERO_SELF_SIGNED_CERT, SELF_SIGNED_CERT_IN_CHAIN |
| "Unable to connect to API: SSL certificate hostname mismatch" | ERR_TLS_CERT_ALTNAME_INVALID, HOSTNAME_MISMATCH |
| "Unable to connect to API: SSL certificate is not yet valid" | CERT_NOT_YET_VALID |
| "Request timed out. Check your internet connection and proxy settings" | ETIMEDOUT |
| "Unable to connect to API. Check your internet connection" | 通用连接错误 |

### Refusal 消息
- "API Error: Claude Code is unable to respond to this request, which appears to violate our Usage Policy..."
- 附加: "If you are seeing this refusal repeatedly, try running /model claude-sonnet-4-20250514 to switch models."

## 五、错误分类完整标签列表 (classifyAPIError)

| 标签 | 含义 | Datadog 用途 |
|------|------|-------------|
| aborted | 用户中止请求 | — |
| api_timeout | API 超时 | — |
| repeated_529 | 连续 529 过载 | — |
| capacity_off_switch | 紧急容量关闭 | — |
| rate_limit | 429 速率限制 | — |
| server_overload | 529 服务器过载 | — |
| prompt_too_long | Prompt 超长 | — |
| pdf_too_large | PDF 页数超限 | — |
| pdf_password_protected | PDF 密码保护 | — |
| image_too_large | 图片过大 | — |
| tool_use_mismatch | tool_use/tool_result 不匹配 | — |
| unexpected_tool_result | 意外的 tool_result | — |
| duplicate_tool_use_id | 重复的 tool_use ID | — |
| invalid_model | 无效模型名 | — |
| credit_balance_low | 余额不足 | — |
| invalid_api_key | API key 无效 | — |
| token_revoked | OAuth token 被撤销 | — |
| oauth_org_not_allowed | Org 不允许 OAuth | — |
| auth_error | 通用认证错误 | — |
| bedrock_model_access | Bedrock 模型访问错误 | — |
| server_error | 5xx 服务器错误 | — |
| client_error | 4xx 客户端错误 | — |
| ssl_cert_error | SSL 证书错误 | — |
| connection_error | 连接错误 | — |
| unknown | 未知错误 | — |

## 六、API 响应头驱动的风控机制

### 统一速率限制响应头

| 头名称 | 用途 |
|--------|------|
| anthropic-ratelimit-unified-status | 配额状态: allowed / allowed_warning / rejected |
| anthropic-ratelimit-unified-reset | 重置时间(Unix 时间戳秒) |
| anthropic-ratelimit-unified-representative-claim | 限制类型: five_hour / seven_day / seven_day_opus / seven_day_sonnet |
| anthropic-ratelimit-unified-overage-status | Overage 状态: allowed / allowed_warning / rejected |
| anthropic-ratelimit-unified-overage-reset | Overage 重置时间 |
| anthropic-ratelimit-unified-overage-disabled-reason | Overage 禁用原因 |
| anthropic-ratelimit-unified-fallback | 是否有 fallback 可用: "available" |
| anthropic-ratelimit-unified-fallback-percentage | Fallback 百分比 |
| anthropic-ratelimit-unified-{5h/7d}-utilization | 窗口利用率(0-1) |
| anthropic-ratelimit-unified-{5h/7d}-reset | 窗口重置时间 |
| anthropic-ratelimit-unified-{5h/7d}-surpassed-threshold | 是否超过警告阈值 |
| retry-after | 重试等待时间(秒) |
| x-should-retry | 服务器建议是否重试: true / false |

### 早期警告阈值配置

| 窗口 | 利用率阈值 | 时间进度阈值 | 含义 |
|------|-----------|-------------|------|
| 5小时 | 90% | 72% | 5小时窗口已用72%时间但消耗了90%配额 |
| 7天 | 75% | 60% | 7天窗口已用60%时间但消耗了75%配额 |
| 7天 | 50% | 35% | 7天窗口已用35%时间但消耗了50%配额 |
| 7天 | 25% | 15% | 7天窗口已用15%时间但消耗了25%配额 |

## 七、3P 模型降级建议链 (get3PModelFallbackSuggestion)

| 失败模型 | 建议降级到 |
|----------|-----------|
| Opus 4.6 变体 | Opus 4.1 |
| Sonnet 4.6 变体 | Sonnet 4.5 |
| Sonnet 4.5 变体 | Sonnet 4.0 |
