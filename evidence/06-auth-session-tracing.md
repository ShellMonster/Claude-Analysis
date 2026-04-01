# 认证与 Session 追踪完整链路分析

## 一、OAuth Token 生命周期

### 1. 获取 (Authorization Code + PKCE)

**流程**: OAuth 2.0 Authorization Code Flow with PKCE (S256)

1. **构建授权 URL** (`services/oauth/client.ts:46-105`)
   - `buildAuthUrl()` 构建授权 URL，包含:
     - `client_id`: 从 `getOauthConfig().CLIENT_ID` 获取
     - `response_type=code`
     - `redirect_uri`: localhost 回调或手动重定向 URL
     - `scope`: `ALL_OAUTH_SCOPES` 或仅 `CLAUDE_AI_INFERENCE_SCOPE`（inference-only 模式）
     - `code_challenge`: PKCE S256 挑战码
     - `code_challenge_method=S256`
     - `state`: CSRF 防护参数
     - 可选: `orgUUID`, `login_hint`, `login_method`

2. **本地回调服务器** (`services/oauth/auth-code-listener.ts`)
   - `AuthCodeListener` 类创建临时 localhost HTTP 服务器
   - 监听 `/callback?code=AUTH_CODE&state=STATE` 回调
   - 验证 `state` 参数防止 CSRF 攻击
   - 成功后重定向浏览器到成功页面（Claude AI 或 Console）

3. **Token 交换** (`services/oauth/client.ts:107-144`)
   - `exchangeCodeForTokens()` 向 `TOKEN_URL` 发送 POST 请求
   - 请求体: `grant_type=authorization_code`, `code`, `redirect_uri`, `client_id`, `code_verifier`, `state`
   - 可选 `expires_in` 参数控制 token 有效期
   - 返回 `OAuthTokenExchangeResponse`: `access_token`, `refresh_token`, `expires_in`, `scope`, `account`, `organization`

### 2. 存储

**主存储**: Secure Storage（安全存储后端）
- **macOS**: macOS Keychain (`security find-generic-password`)
- **Linux**: `~/.claude/.credentials.json` 文件
- **存储字段** (`utils/auth.ts:1217-1229`):

```typescript
claudeAiOauth: {
  accessToken: string
  refreshToken: string
  expiresAt: number        // Date.now() + expiresIn * 1000
  scopes: string[]
  subscriptionType: 'max' | 'pro' | 'enterprise' | 'team' | null
  rateLimitTier: string | null
}
```

**辅助存储**: Global Config (`~/.claude.json`)
- `oauthAccount`: 账户信息（accountUuid, emailAddress, organizationUuid, displayName, billingType, subscriptionCreatedAt 等）
- `primaryApiKey`: /login 管理的 API Key（macOS 上优先存 keychain）

**Token 来源优先级** (`utils/auth.ts:1255-1300`):
1. `CLAUDE_CODE_OAUTH_TOKEN` 环境变量 → inference-only token
2. `CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR` 文件描述符 → inference-only token
3. Secure Storage（keychain 或 credentials.json）

### 3. 刷新

**触发条件** (`utils/auth.ts:1447-1562`):
- `checkAndRefreshOAuthTokenIfNeeded()` 检查 token 是否过期
- 过期判定: `isOAuthTokenExpired()` — 当前时间 + 5分钟缓冲 >= expiresAt
- 401 错误时强制刷新（`force=true`），跳过本地过期检查

**刷新机制** (`services/oauth/client.ts:146-274`):
- `refreshOAuthToken()` 向 `TOKEN_URL` 发送 POST:
  - `grant_type=refresh_token`
  - `refresh_token`: 当前 refresh token
  - `client_id`: OAuth 客户端 ID
  - `scope`: Claude AI 订阅者使用默认 `CLAUDE_AI_OAUTH_SCOPES`（允许 scope 扩展）
- 返回新的 `accessToken`, `refreshToken`, `expiresAt`, `scopes`
- **Profile 优化**: 如果 global config 已有完整 profile 信息，跳过 `/api/oauth/profile` 请求（节省约 7M req/day）
- 刷新后调用 `saveOAuthTokensIfNeeded()` 写入 Secure Storage

**Scope 扩展**:
- 刷新时默认请求 `CLAUDE_AI_OAUTH_SCOPES`（完整 scope 集合）
- 后端允许在刷新时扩展 scope（`ALLOWED_SCOPE_EXPANSIONS`）
- 无需重新登录即可获得新 scope（如 `user:file_upload`）

### 4. 失效

- Token 过期: `expiresAt` 到期（含 5 分钟缓冲）
- 服务端撤销: 401 或 403 "OAuth token has been revoked"
- 时钟漂移: 本地过期检查与服务端不一致时，服务端返回 401 触发强制刷新

---

## 二、多源认证体系

### 认证源优先级 (`utils/auth.ts:153-206`)

| 优先级 | 来源 | 说明 |
|--------|------|------|
| 1 | `ANTHROPIC_AUTH_TOKEN` | 环境变量（非 managed context） |
| 2 | `CLAUDE_CODE_OAUTH_TOKEN` | 环境变量 OAuth token |
| 3 | `CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR` | 文件描述符 OAuth token |
| 4 | `apiKeyHelper` | 配置的外部密钥获取脚本 |
| 5 | `claude.ai` OAuth | Secure Storage 中的 OAuth token |
| 6 | macOS Keychain / Config | `/login` 管理的 API Key |

### API Key 获取优先级 (`utils/auth.ts:226-348`)

| 优先级 | 来源 | 说明 |
|--------|------|------|
| 1 | `ANTHROPIC_API_KEY` | 环境变量（需在 approved 列表中） |
| 2 | `CLAUDE_CODE_API_KEY_FILE_DESCRIPTOR` | 文件描述符 |
| 3 | `apiKeyHelper` | 外部脚本（SWR 缓存，5 分钟 TTL） |
| 4 | macOS Keychain | `security find-generic-password` |
| 5 | `~/.claude.json` | `primaryApiKey` 字段 |

### apiKeyHelper 机制 (`utils/auth.ts:469-603`)
- **SWR (Stale-While-Revalidate)**: 缓存有效时直接返回；过期时返回旧值并后台刷新
- **Epoch 机制**: `clearApiKeyHelperCache()` 递增 epoch，防止过期写入覆盖新缓存
- **安全检查**: 来自 project settings 的 apiKeyHelper 需要信任确认
- **超时**: 10 分钟执行超时
- **缓存 TTL**: 默认 5 分钟，可通过 `CLAUDE_CODE_API_KEY_HELPER_TTL_MS` 配置

### 特殊模式
- **Bare Mode** (`--bare`): 仅 API Key，不使用 OAuth
- **Managed OAuth Context**: CCR/Claude Desktop 环境，忽略用户 settings 中的 API Key
- **3P Services**: Bedrock/Vertex/Foundry 使用各自认证

---

## 三、Session Ingress

### 端点
- **v1**: `{BASE_API_URL}/v1/session_ingress/session/{sessionId}`
- **v2 (CCR)**: `{BASE_API_URL}/v1/code/sessions/{sessionId}/teleport-events`
- **MCP**: `/v2/session_ingress/shttp/mcp/`

### 认证方式 (`utils/sessionIngressAuth.ts`)

**Token 获取优先级**:
1. `CLAUDE_CODE_SESSION_ACCESS_TOKEN` 环境变量
2. `CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR` 文件描述符
3. Well-known 文件: `CLAUDE_SESSION_INGRESS_TOKEN_FILE` 或 `/home/claude/.claude/remote/.session_ingress_token`

**认证头格式**:
- Session Key (`sk-ant-sid` 开头): `Cookie: sessionKey={token}` + `X-Organization-Uuid`
- JWT: `Authorization: Bearer {token}`

### 上报机制 (`services/api/sessionIngress.ts`)

**PUT 请求** — 追加日志条目:
- 使用 `Last-Uuid` 头实现乐观并发控制
- 每个会话串行化写入（`sequential()` wrapper）
- 重试策略: 最多 10 次，指数退避（500ms → 8s 上限）
- 409 冲突: 采用服务端 `x-last-uuid` 头或重新获取日志来恢复
- 401: 立即失败（不可重试）

### 上报字段 (TranscriptMessage)

```typescript
TranscriptMessage = SerializedMessage & {
  // SerializedMessage 基础字段:
  cwd: string                    // 工作目录
  userType: string               // 用户类型
  entrypoint?: string            // 入口点 (cli/sdk-ts/sdk-py)
  sessionId: string              // 会话 ID
  timestamp: string              // 时间戳
  version: string                // CLI 版本
  gitBranch?: string             // Git 分支
  slug?: string                  // 会话 slug

  // TranscriptMessage 扩展字段:
  parentUuid: UUID | null        // 父消息 UUID（链式结构）
  logicalParentUuid?: UUID | null // 逻辑父 UUID
  isSidechain: boolean           // 是否为侧链
  agentId?: string               // Agent ID
  teamName?: string              // 团队名
  agentName?: string             // Agent 自定义名
  agentColor?: string            // Agent 颜色
  promptId?: string              // 关联 OTel prompt.id
}
```

**消息类型** (Entry 联合类型):
- `TranscriptMessage` (user/assistant/system 消息)
- `SummaryMessage` (摘要)
- `CustomTitleMessage` (自定义标题)
- `AiTitleMessage` (AI 生成标题)
- `LastPromptMessage` (最后提示)
- `TaskSummaryMessage` (任务摘要)
- `TagMessage` (标签)
- `AttributionSnapshotMessage` (归属快照)
- `ContextCollapseCommitEntry` (上下文折叠提交)
- `ContextCollapseSnapshotEntry` (上下文折叠快照)
- `SpeculationAcceptMessage` (推测接受)

---

## 四、Beta Tracing (ant-only / allowlisted)

### 启用条件 (`utils/telemetry/betaSessionTracing.ts:78-98`)
- `ENABLE_BETA_TRACING_DETAILED=1` + `BETA_TRACING_ENDPOINT` 已设置
- **Ant 用户**: 所有模式启用
- **外部用户**: 仅 SDK/headless 模式 或 组织被 `tengu_trace_lantern` GrowthBook gate 白名单

### 收集数据

| 数据类型 | 外部用户 | Ant 用户 |
|----------|----------|----------|
| System prompts | ✅ | ✅ |
| Model output | ✅ | ✅ |
| Thinking output | ❌ | ✅ |
| Tool input/result | ✅ | ✅ |
| new_context | ✅ | ✅ |

### 详细收集内容

1. **System Prompt** (`addBetaLLMRequestAttributes`):
   - SHA-256 哈希（前 12 位）去重，每个唯一 hash 仅记录一次完整内容
   - 属性: `system_prompt_hash`, `system_prompt_preview` (前 500 字符), `system_prompt_length`
   - 完整内容通过 `logOTelEvent('system_prompt', ...)` 发送

2. **Model Output** (`addBetaLLMResponseAttributes`):
   - `response.model_output`: 模型文本输出（截断至 60KB）
   - `response.thinking_output`: 思维链输出（**仅 ant 用户**）

3. **Tool 信息**:
   - 工具 schema: 每个唯一 hash 记录一次完整定义
   - `tool_input`: 工具输入内容
   - `new_context`: 工具结果内容

4. **new_context (增量上下文)**:
   - 基于 hash 的增量追踪：每个 agent (querySource) 只发送上次报告后的新消息
   - 分离 system-reminder 和普通用户内容
   - 截断限制: 60KB (Honeycomb 限制 64KB)

### 存储位置
- 通过 OpenTelemetry 导出到 `BETA_TRACING_ENDPOINT`（Honeycomb）
- Span 属性直接附加到 OTel Span

---

## 五、401 自动恢复流程

### 检测位置

| 文件 | 行号 | 场景 |
|------|------|------|
| `services/api/withRetry.ts` | 242-248 | API 请求重试循环 |
| `utils/http.ts` | 115-135 | `withOAuth401Retry()` 通用包装器 |
| `services/mcp/client.ts` | 402 | MCP 连接器 401 处理 |
| `utils/fastMode.ts` | 476 | 快速模式请求 |
| `bridge/bridgeMain.ts` | 2351 | Bridge 主进程 |
| `bridge/initReplBridge.ts` | 430, 531 | REPL Bridge 初始化 |
| `bridge/remoteBridgeCore.ts` | 691 | 远程 Bridge 核心 |

### 恢复流程 (`utils/auth.ts:1360-1392`)

```
handleOAuth401Error(failedAccessToken)
  │
  ├─ 1. 去重: pending401Handlers Map 防止并发 401 处理
  │     同一 failedAccessToken 共享同一个 Promise
  │
  ├─ 2. clearOAuthTokenCache(): 清除所有内存缓存
  │     - getClaudeAIOAuthTokens memoize cache
  │     - clearKeychainCache()
  │
  ├─ 3. getClaudeAIOAuthTokensAsync(): 异步重新读取 token
  │     （避免阻塞 keychain 读取 ~100ms）
  │
  ├─ 4. 比较 token:
  │     ├─ keychain token ≠ failedAccessToken → 另一个进程已刷新
  │     │   → logEvent('tengu_oauth_401_recovered_from_keychain')
  │     │   → return true（使用新 token）
  │     │
  │     └─ keychain token === failedAccessToken → 需要自己刷新
  │         → checkAndRefreshOAuthTokenIfNeeded(0, force=true)
  │
  └─ 5. 强制刷新: 跳过本地过期检查，直接执行刷新流程
       → 获取跨进程锁 → 刷新 token → 保存到 Secure Storage
```

### withOAuth401Retry 模式 (`utils/http.ts:115-136`)

```typescript
async function withOAuth401Retry<T>(request: () => Promise<T>): Promise<T> {
  try {
    return await request()  // 第一次尝试
  } catch (err) {
    if (status === 401 || (403 + "OAuth token has been revoked")) {
      await handleOAuth401Error(failedAccessToken)  // 强制刷新
      return await request()  // 用新 token 重试一次
    }
    throw err
  }
}
```

---

## 六、跨进程 Token 刷新锁机制

### 锁实现 (`utils/lockfile.ts`)
- 基于 `proper-lockfile` 库
- 懒加载避免启动开销（~8ms 的 graceful-fs monkey-patch）

### 锁流程 (`utils/auth.ts:1484-1562`)

```
checkAndRefreshOAuthTokenIfNeededImpl()
  │
  ├─ 1. invalidateOAuthCacheIfDiskChanged()
  │     检查 ~/.claude/.credentials.json 的 mtime
  │     如果变化 → clearOAuthTokenCache()
  │
  ├─ 2. 检查 token 是否过期（force=true 时跳过）
  │
  ├─ 3. 异步重新读取 token（另一个进程可能已刷新）
  │     getClaudeAIOAuthTokensAsync()
  │     如果未过期 → return false（另一个进程已处理）
  │
  ├─ 4. 获取锁: lockfile.lock(claudeDir)
  │     ├─ 成功 → 继续
  │     └─ ELOCKED → 重试（最多 5 次，间隔 1-2 秒随机）
  │
  ├─ 5. 获取锁后再次检查（double-check）
  │     重新读取 token，如果未过期 → 释放锁，return false
  │
  ├─ 6. 执行刷新: refreshOAuthToken(refreshToken, scopes)
  │
  ├─ 7. 保存: saveOAuthTokensIfNeeded(refreshedTokens)
  │
  └─ 8. finally: 释放锁 lockfile.unlock()
```

### 去重机制
- **进程内去重**: `pendingRefreshCheck` Promise — 并发调用共享同一 Promise
- **跨进程去重**: lockfile + double-check pattern
- **401 去重**: `pending401Handlers` Map — 同一 failedAccessToken 共享处理 Promise

### 跨进程缓存失效
- `invalidateOAuthCacheIfDiskChanged()`: 监控 `~/.claude/.credentials.json` 的 `mtimeMs`
- 如果文件被其他进程修改（刷新或 /login），清除内存缓存
- 解决 CC-1096, GH#24317: 多终端 /login 互相撤销 token 的问题

---

## 七、Session Ingress 认证详解

### Token 生命周期 (`utils/sessionIngressAuth.ts`)

**获取**:
1. 环境变量 `CLAUDE_CODE_SESSION_ACCESS_TOKEN`（spawn 时设置，可通过 bridge 更新）
2. 文件描述符 `CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR`（CCR 遗留路径）
3. Well-known 文件 `/home/claude/.claude/remote/.session_ingress_token`

**更新**:
- `updateSessionIngressAuthToken(token)`: 设置 `process.env.CLAUDE_CODE_SESSION_ACCESS_TOKEN`
- Bridge 重连后注入新 token，无需重启进程

**认证头构建**:
- `sk-ant-sid` 前缀 → Cookie 认证: `Cookie: sessionKey={token}` + `X-Organization-Uuid`
- JWT → Bearer 认证: `Authorization: Bearer {token}`

---

## 八、Enhanced Telemetry (Session Tracing)

### 启用条件 (`utils/telemetry/sessionTracing.ts:126-143`)
- `feature('ENHANCED_TELEMETRY_BETA')` 编译时特性开关
- 环境变量 `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA` 或 `ENABLE_ENHANCED_TELEMETRY_BETA`
- Ant 用户或 GrowthBook `enhanced_telemetry_beta` gate

### Span 类型

| Span | 说明 |
|------|------|
| `claude_code.interaction` | 用户请求 → Claude 响应周期 |
| `claude_code.llm_request` | LLM API 请求 |
| `claude_code.tool` | 工具调用 |
| `claude_code.tool.blocked_on_user` | 等待用户权限 |
| `claude_code.tool.execution` | 工具执行 |
| `claude_code.hook` | Hook 执行 |

### 关键属性
- **Interaction**: `user_prompt`, `user_prompt_length`, `interaction.sequence`, `interaction.duration_ms`
- **LLM Request**: `model`, `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_creation_tokens`, `success`, `status_code`, `ttft_ms`, `response.has_tool_call`
- **Tool**: `tool_name`, `duration_ms`, `result_tokens`

### Perfetto 追踪
- 独立于 OTel 的本地追踪机制
- 通过 `isPerfettoTracingEnabled()` 控制
- 与 OTel span 并行记录，提供本地性能分析数据
