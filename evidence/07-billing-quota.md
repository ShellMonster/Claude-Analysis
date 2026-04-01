# 计费与额度系统分析

## 一、费用计算公式

### 1.1 核心计算函数
来源: `utils/modelCost.ts` → `tokensToUSDCost()`

```
总费用 = (input_tokens / 1,000,000) × input_price
       + (output_tokens / 1,000,000) × output_price
       + (cache_read_input_tokens / 1,000,000) × cache_read_price
       + (cache_creation_input_tokens / 1,000,000) × cache_write_price
       + web_search_requests × $0.01
```

### 1.2 各模型 Token 单价（$/M tokens）

| 模型 | Canonical Name | Input ($/M) | Output ($/M) | Cache Write ($/M) | Cache Read ($/M) | Web Search ($/req) | 价格层级 |
|------|---------------|-------------|--------------|-------------------|------------------|-------------------|---------|
| Claude 3.5 Haiku | claude-3-5-haiku | $0.80 | $4.00 | $1.00 | $0.08 | $0.01 | COST_HAIKU_35 |
| Claude Haiku 4.5 | claude-haiku-4-5 | $1.00 | $5.00 | $1.25 | $0.10 | $0.01 | COST_HAIKU_45 |
| Claude 3.5 Sonnet v2 | claude-3-5-sonnet | $3.00 | $15.00 | $3.75 | $0.30 | $0.01 | COST_TIER_3_15 |
| Claude 3.7 Sonnet | claude-3-7-sonnet | $3.00 | $15.00 | $3.75 | $0.30 | $0.01 | COST_TIER_3_15 |
| Claude Sonnet 4 | claude-sonnet-4 | $3.00 | $15.00 | $3.75 | $0.30 | $0.01 | COST_TIER_3_15 |
| Claude Sonnet 4.5 | claude-sonnet-4-5 | $3.00 | $15.00 | $3.75 | $0.30 | $0.01 | COST_TIER_3_15 |
| Claude Sonnet 4.6 | claude-sonnet-4-6 | $3.00 | $15.00 | $3.75 | $0.30 | $0.01 | COST_TIER_3_15 |
| Claude Opus 4 | claude-opus-4 | $15.00 | $75.00 | $18.75 | $1.50 | $0.01 | COST_TIER_15_75 |
| Claude Opus 4.1 | claude-opus-4-1 | $15.00 | $75.00 | $18.75 | $1.50 | $0.01 | COST_TIER_15_75 |
| Claude Opus 4.5 | claude-opus-4-5 | $5.00 | $25.00 | $6.25 | $0.50 | $0.01 | COST_TIER_5_25 |
| Claude Opus 4.6 (标准) | claude-opus-4-6 | $5.00 | $25.00 | $6.25 | $0.50 | $0.01 | COST_TIER_5_25 |
| Claude Opus 4.6 (Fast Mode) | claude-opus-4-6 | $30.00 | $150.00 | $37.50 | $3.00 | $0.01 | COST_TIER_30_150 |

### 1.3 价格层级汇总

| 层级常量 | Input | Output | 适用模型 |
|---------|-------|--------|---------|
| COST_HAIKU_35 | $0.80 | $4.00 | Haiku 3.5 |
| COST_HAIKU_45 | $1.00 | $5.00 | Haiku 4.5 |
| COST_TIER_3_15 | $3.00 | $15.00 | 所有 Sonnet 模型 |
| COST_TIER_5_25 | $5.00 | $25.00 | Opus 4.5, Opus 4.6 (标准) |
| COST_TIER_15_75 | $15.00 | $75.00 | Opus 4, Opus 4.1 |
| COST_TIER_30_150 | $30.00 | $150.00 | Opus 4.6 (Fast Mode) |

### 1.4 特殊计费规则
- **Opus 4.6 Fast Mode**: 当 `usage.speed === 'fast'` 且 `isFastModeEnabled()` 为 true 时，使用 COST_TIER_30_150（6倍标准价格）
- **未知模型**: 使用默认模型价格或 COST_TIER_5_25 ($5/$25) 作为兜底
- **Web Search**: 统一 $0.01/请求（即 $10/1000 请求）
- **Cache 定价规律**: Cache Write = Input × 1.25, Cache Read = Input × 0.1

### 1.5 模型选择默认值
来源: `utils/model/model.ts`

| 用户类型 | 默认模型 | 1M 上下文 |
|---------|---------|----------|
| Max 订阅者 | Opus 4.6 | 是（如启用 merge） |
| Team Premium | Opus 4.6 | 是（如启用 merge） |
| Pro / Enterprise / Team Standard | Sonnet 4.6 | 否 |
| Ant (内部) | Opus 4.6 [1m] | 是 |
| 3P 提供商 (Bedrock/Vertex) | Sonnet 4.5 / Opus 4.6 | 视配置 |

---

## 二、Token 计数逻辑

### 2.1 核心计数函数
来源: `utils/tokens.ts`

#### `getTokenCountFromUsage(usage)` — 上下文窗口总 token 数
```
total = input_tokens + cache_creation_input_tokens + cache_read_input_tokens + output_tokens
```

#### `tokenCountWithEstimation(messages)` — 当前上下文大小（阈值检查的权威函数）
1. 从消息数组末尾向前查找最近的带 usage 的 assistant 消息
2. 处理并行工具调用：回溯到同一 API 响应的第一个分片记录（相同 message.id）
3. 计算: `getTokenCountFromUsage(usage) + roughTokenCountEstimationForMessages(后续消息)`
4. 用于: autocompact 触发、session memory 初始化等

#### `finalContextTokensFromLastResponse(messages)` — 服务端预算计算
1. 优先使用 `usage.iterations[-1]` 的 `input_tokens + output_tokens`（排除 cache）
2. 无 iterations 时回退到顶层 `input_tokens + output_tokens`
3. 用于: task_budget.remaining 计算，匹配服务端 renderer.py:292 的公式

#### `messageTokenCountFromLastAPIResponse(messages)` — 仅输出 token
- 只返回 `output_tokens`，用于衡量单次响应生成量
- **警告**: 不适用于阈值比较

### 2.2 Token 预算解析
来源: `utils/tokenBudget.ts`

支持用户在消息中指定 token 预算:
- 简写开头: `+500k` → 500,000 tokens
- 简写结尾: `用 +2m tokens.` → 2,000,000 tokens
- 完整写法: `use 500k tokens` / `spend 2m tokens`
- 后缀: k=1,000, m=1,000,000, b=1,000,000,000

### 2.3 预算执行
来源: `query/tokenBudget.ts`

- **完成阈值**: 90%（`COMPLETION_THRESHOLD = 0.9`）
- **递减阈值**: 500 tokens（连续 3 次增量 < 500 时判定为递减回报）
- 当 token 使用 < 90% 预算时，发送继续消息
- 当达到 90% 或检测到递减回报时，停止并记录完成事件

---

## 三、额度检查完整链路

### 3.1 额度状态类型
来源: `services/claudeAiLimits.ts`

```typescript
type QuotaStatus = 'allowed' | 'allowed_warning' | 'rejected'

type RateLimitType =
  | 'five_hour'      // 5小时会话限制
  | 'seven_day'      // 7天周限制
  | 'seven_day_opus' // 7天 Opus 限制
  | 'seven_day_sonnet' // 7天 Sonnet 限制
  | 'overage'        // 超量使用限制
```

### 3.2 额度检查流程

```
┌─────────────────────────────────────────────────────────────┐
│ 1. 启动时: checkQuotaStatus()                                │
│    ├─ 跳过条件: 非必要流量 / 非订阅者 / 非交互模式            │
│    └─ 发送最小请求 (makeTestQuery) → 提取响应头               │
│                                                               │
│ 2. 每次 API 响应: extractQuotaStatusFromHeaders(headers)     │
│    ├─ 检查 shouldProcessRateLimits (订阅者或 mock)            │
│    ├─ 处理响应头 (processRateLimitHeaders, 支持 mock)          │
│    ├─ 提取原始利用率 (extractRawUtilization)                   │
│    ├─ 计算新限制 (computeNewLimitsFromHeaders)                 │
│    ├─ 缓存 extra usage 禁用原因                               │
│    └─ 如有变化则 emitStatusChange → 通知所有监听器             │
│                                                               │
│ 3. API 错误 (429): extractQuotaStatusFromError(error)        │
│    ├─ 仅处理 429 状态码                                       │
│    ├─ 从错误响应头提取限制信息                                 │
│    └─ 强制设置 status = 'rejected'                            │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 关键响应头

| 响应头 | 含义 |
|-------|------|
| `anthropic-ratelimit-unified-status` | 额度状态: allowed / allowed_warning / rejected |
| `anthropic-ratelimit-unified-reset` | 重置时间 (Unix 时间戳秒) |
| `anthropic-ratelimit-unified-fallback` | 是否有降级模型可用 |
| `anthropic-ratelimit-unified-representative-claim` | 限制类型 (five_hour/seven_day/...) |
| `anthropic-ratelimit-unified-overage-status` | 超量额度状态 |
| `anthropic-ratelimit-unified-overage-reset` | 超量额度重置时间 |
| `anthropic-ratelimit-unified-overage-disabled-reason` | 超量禁用原因 |
| `anthropic-ratelimit-unified-{5h/7d}-utilization` | 利用率 (0-1) |
| `anthropic-ratelimit-unified-{5h/7d}-reset` | 窗口重置时间 |
| `anthropic-ratelimit-unified-{5h/7d/overage}-surpassed-threshold` | 超越的阈值级别 |

### 3.4 超量使用判定
```typescript
isUsingOverage = (status === 'rejected') && 
                (overageStatus === 'allowed' || overageStatus === 'allowed_warning')
```
即: 标准额度已耗尽，但超量额度仍可用。

### 3.5 使用量 API
来源: `services/api/usage.ts`

- **端点**: `GET {BASE_API_URL}/api/oauth/usage`
- **返回数据**: 各窗口利用率 (5小时/7天/Opus/Sonnet) + extra_usage 状态
- **条件**: 需要订阅者身份 + profile scope + 未过期的 OAuth token
- **超时**: 5 秒

---

## 四、超量信用（Overage Credit Grant）机制

### 4.1 授权端点
来源: `services/api/overageCreditGrant.ts`

- **端点**: `GET {BASE_API_URL}/api/oauth/organizations/{orgUUID}/overage_credit_grant`
- **认证**: OAuth headers (accessToken)
- **返回数据**:
  ```typescript
  {
    available: boolean      // 是否可用
    eligible: boolean       // 是否符合资格
    granted: boolean        // 是否已授权
    amount_minor_units: number | null  // 金额（最小单位，如美分）
    currency: string | null           // 货币（目前仅 USD）
  }
  ```

### 4.2 缓存机制
- **缓存 TTL**: 1 小时 (`CACHE_TTL_MS = 60 * 60 * 1000`)
- **缓存位置**: 全局配置 `overageCreditGrantCache[orgUUID]`
- **缓存结构**: `{ info: OverageCreditGrantInfo, timestamp: number }`
- **优化**: 数据未变且未过期时跳过写入，避免配置文件写入放大
- **失效**: `invalidateOverageCreditGrantCache()` 删除当前组织的缓存条目

### 4.3 触发条件
- `refreshOverageCreditGrantCache()` 在 upsell 界面即将渲染且缓存为空时触发
- Fire-and-forget 模式，不阻塞 UI
- 跳过条件: `isEssentialTrafficOnly()` 或无组织 UUID

### 4.4 金额格式化
- 仅支持 USD: `amount_minor_units / 100` → `$X.XX`

---

## 五、OverageDisabledReason 枚举（完整列表）

来源: `services/claudeAiLimits.ts` 第 107-121 行

| 枚举值 | 含义 |
|-------|------|
| `overage_not_provisioned` | 组织或席位层级未配置超量额度 |
| `org_level_disabled` | 组织级别未启用超量使用 |
| `org_level_disabled_until` | 组织超量使用被临时禁用（有时间限制） |
| `out_of_credits` | 组织信用额度不足（余额耗尽） |
| `seat_tier_level_disabled` | 席位层级未启用超量使用 |
| `member_level_disabled` | 账户级别被单独禁用超量使用 |
| `seat_tier_zero_credit_limit` | 席位层级的信用限额为零 |
| `group_zero_credit_limit` | 解析后的组限制信用限额为零 |
| `member_zero_credit_limit` | 账户的信用限额为零 |
| `org_service_level_disabled` | 组织服务级别禁用了超量使用 |
| `org_service_zero_credit_limit` | 组织服务的信用限额为零 |
| `no_limits_configured` | 账户未配置任何超量限制 |
| `unknown` | 未知原因（不应出现） |

### 5.1 禁用原因分类

**组织级别**:
- `org_level_disabled` — 组织全局关闭
- `org_level_disabled_until` — 组织临时关闭
- `org_service_level_disabled` — 特定服务关闭
- `org_service_zero_credit_limit` — 服务限额为零

**席位/层级级别**:
- `seat_tier_level_disabled` — 层级未启用
- `seat_tier_zero_credit_limit` — 层级限额为零

**组成员级别**:
- `group_zero_credit_limit` — 组限额为零

**个人账户级别**:
- `member_level_disabled` — 个人被禁用
- `member_zero_credit_limit` — 个人限额为零

**配置/状态**:
- `overage_not_provisioned` — 未配置
- `out_of_credits` — 余额耗尽
- `no_limits_configured` — 无限制配置
- `unknown` — 未知

---

## 六、早期预警系统

### 6.1 双重检测机制

#### 机制 1: 服务端阈值头（优先）
- 检查 `anthropic-ratelimit-unified-{claim}-surpassed-threshold` 头
- 支持 claim 类型: `5h`, `7d`, `overage`
- 服务端直接告知已超越的阈值级别

#### 机制 2: 客户端时间相对计算（兜底）
当服务端不发送 surpassed-threshold 头时，客户端自行计算。

### 6.2 预警配置

| 窗口 | 利用率阈值 | 时间进度阈值 | 含义 |
|------|-----------|-------------|------|
| 5小时 | ≥ 90% | ≤ 72% | 5小时窗口已过 72% 时间但用了 90% 额度 |
| 7天 | ≥ 75% | ≤ 60% | 7天窗口已过 60% 时间但用了 75% 额度 |
| 7天 | ≥ 50% | ≤ 35% | 7天窗口已过 35% 时间但用了 50% 额度 |
| 7天 | ≥ 25% | ≤ 15% | 7天窗口已过 15% 时间但用了 25% 额度 |

### 6.3 预警消息逻辑
来源: `services/rateLimitMessages.ts`

- **利用率 < 70%**: 不显示预警（防止窗口重置后的误报）
- **Team/Enterprise + extra usage 已启用 + 非计费用户**: 不显示预警（会无缝切换到超量）
- **预警消息格式**: `You've used {X}% of your {limitName} · resets {time} · {upsell}`
- **限制显示名**: five_hour→session limit, seven_day→weekly limit, seven_day_opus→Opus limit, seven_day_sonnet→Sonnet limit, overage→extra usage

### 6.4 升级建议（Upsell）

| 场景 | 订阅类型 | 建议 |
|------|---------|------|
| 5小时限制 | Team/Enterprise (未启用 extra usage) | `/extra-usage to request more` |
| 5小时限制 | Pro/Max | `/upgrade to keep using Claude Code` |
| 超量限制 | Team/Enterprise (未启用 extra usage) | `/extra-usage to request more` |
| 周限制 | 所有 | 无升级建议 |

---

## 七、Extra Usage 计费判定

来源: `utils/extraUsage.ts`

```typescript
isBilledAsExtraUsage(model, isFastMode, isOpus1mMerged):
  - 非订阅者 → false
  - Fast Mode → true (始终作为 extra usage)
  - 非 1M 上下文模型 → false
  - Opus 4.6 + 1m merged → false (合并后不算 extra)
  - Opus 4.6 / Sonnet 4.6 → true
```

---

## 八、费用追踪与展示

### 8.1 费用追踪器
来源: `cost-tracker.ts`

- `addToTotalSessionCost(cost, usage, model)` — 核心入口
  - 累加到模型使用统计
  - 更新全局费用状态
  - 记录到计数器（cost/token 分离）
  - 递归处理 advisor 使用量
- `formatTotalCost()` — 格式化输出
  - 总费用 + API 时长 + 实际时长 + 代码变更行数 + 各模型明细
- `saveCurrentSessionCosts()` — 保存到项目配置（用于会话恢复）

### 8.2 费用 Hook
来源: `costHook.ts`

- `useCostSummary()` — React hook
- 在进程退出时打印费用摘要并保存会话费用
- 仅对有 `hasConsoleBillingAccess()` 的用户显示费用

### 8.3 计费访问权限
来源: `utils/billing.ts`

**Console 计费访问** (`hasConsoleBillingAccess`):
- 订阅者 → false（订阅费用由 Anthropic 承担）
- API Key 用户 + admin/billing 角色 → true
- 无认证 → false

**Claude.ai 计费访问** (`hasClaudeAiBillingAccess`):
- Max/Pro → true
- Team/Enterprise + admin/billing/owner/primary_owner 角色 → true
- 其他 → false

---

## 九、API 限制常量

来源: `constants/apiLimits.ts`

| 常量 | 值 | 含义 |
|------|---|------|
| API_IMAGE_MAX_BASE64_SIZE | 5 MB | 图片 base64 最大长度 |
| IMAGE_TARGET_RAW_SIZE | 3.75 MB | 图片原始大小上限 |
| IMAGE_MAX_WIDTH/HEIGHT | 2000px | 客户端图片最大尺寸 |
| PDF_TARGET_RAW_SIZE | 20 MB | PDF 原始大小上限 |
| API_PDF_MAX_PAGES | 100 | PDF 最大页数 |
| PDF_EXTRACT_SIZE_THRESHOLD | 3 MB | PDF 提取为图片的阈值 |
| PDF_MAX_EXTRACT_SIZE | 100 MB | PDF 提取路径最大大小 |
| PDF_MAX_PAGES_PER_READ | 20 | Read 工具单次最大页数 |
| PDF_AT_MENTION_INLINE_THRESHOLD | 10 | @提及内联 PDF 页数阈值 |
| API_MAX_MEDIA_PER_REQUEST | 100 | 每请求最大媒体数 |
