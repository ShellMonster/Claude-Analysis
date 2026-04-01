# Claude Code 源码安全审计报告 - 第一阶段

> 审计日期：2026-03-31
> 审计范围：Claude Code CLI 源码（反编译/逆向），1902 文件，TypeScript + React/Ink
> 审计目标：识别模型检测、地区识别、账号风控相关代码

---

## 一、项目概览

Claude Code 是 Anthropic 官方的 CLI 编程助手，基于 TypeScript + React(Ink) 构建，运行在终端环境。

### 项目结构（关键目录）

| 目录 | 文件数 | 职责 |
|------|--------|------|
| `utils/` | 564 | 核心工具：auth、model、permissions、billing、settings |
| `components/` | 389 | UI 组件：对话框、权限 UI、模型选择器 |
| `commands/` | 207 | CLI 命令：/model、/login、/usage、/passes |
| `tools/` | 184 | 工具实现：BashTool、FileEditTool、AgentTool |
| `services/` | 130 | 服务层：API 客户端、OAuth、速率限制、遥测 |
| `hooks/` | 104 | React hooks：auth 验证、权限、会话 |
| `constants/` | 21 | 常量：API 限制、Beta、OAuth、Prompt |
| `cli/` | 19 | CLI 入口：传输层、auth 处理器 |

---

## 二、地理/地区识别

### 结论：客户端完全没有地理位置检测代码

- ❌ 没有读取 IP 地址
- ❌ 没有 `X-Forwarded-For`、`CF-IPCountry`、`X-GeoIP` 等请求头处理
- ❌ 没有国家代码检查（没有 `if country ===` 之类的逻辑）
- ❌ 没有调用任何地理位置 API
- ❌ 没有时区到国家的推断

### 唯一相关代码

文件 `utils/preflightChecks.tsx:130`：
```
"Claude Code might not be available in your country. 
 Check supported countries at https://anthropic.com/supported-countries"
```

这只是当网络连接 Anthropic 服务器失败时显示的**静态提示信息**，不是检测结果。
**真正的地区屏蔽在服务端完成**（Anthropic 的 API 服务器根据请求 IP 直接拒绝）。

### `inference_geo` 字段

出现在 `services/api/emptyUsage.ts`、`services/api/claude.ts` 等文件。
这是**服务端返回的元数据**，告诉客户端推理请求是在哪个地理区域的机房处理的，不是客户端检测的。

---

## 三、模型/提供商识别

### 3.1 提供商（Provider）检测

文件 `utils/model/providers.ts`：

```typescript
export type APIProvider = 'firstParty' | 'bedrock' | 'vertex' | 'foundry'

export function getAPIProvider(): APIProvider {
  return isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK) ? 'bedrock'
    : isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX) ? 'vertex'
    : isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY) ? 'foundry'
    : 'firstParty'
}
```

通过环境变量判断：
- `CLAUDE_CODE_USE_BEDROCK` → AWS Bedrock
- `CLAUDE_CODE_USE_VERTEX` → Google Vertex AI
- `CLAUDE_CODE_USE_FOUNDRY` → AWS Foundry
- 都没设置 → Anthropic 官方（firstParty）

### 3.2 是否为官方 API 的检测

文件 `utils/model/providers.ts:25-40`：

```typescript
export function isFirstPartyAnthropicBaseUrl(): boolean {
  const baseUrl = process.env.ANTHROPIC_BASE_URL
  if (!baseUrl) return true  // 默认就是官方
  const host = new URL(baseUrl).host
  const allowedHosts = ['api.anthropic.com']
  if (process.env.USER_TYPE === 'ant') {
    allowedHosts.push('api-staging.anthropic.com')  // 员工可以用staging
  }
  return allowedHosts.includes(host)
}
```

检查 `ANTHROPIC_BASE_URL` 是否指向 `api.anthropic.com`。
如果用户设置了代理/转发地址，就不是 firstParty。

### 3.3 AI 网关指纹检测 ⚠️ 重要

文件 `services/api/logging.ts:56-139`：

```typescript
type KnownGateway = 'litellm' | 'helicone' | 'portkey' | 
  'cloudflare-ai-gateway' | 'kong' | 'braintrust' | 'databricks'

const GATEWAY_FINGERPRINTS = {
  litellm: { prefixes: ['x-litellm-'] },
  helicone: { prefixes: ['helicone-'] },
  portkey: { prefixes: ['x-portkey-'] },
  'cloudflare-ai-gateway': { prefixes: ['cf-aig-'] },
  kong: { prefixes: ['x-kong-'] },
  braintrust: { prefixes: ['x-bt-'] },
}

const GATEWAY_HOST_SUFFIXES = {
  databricks: ['.cloud.databricks.com', '.azuredatabricks.net', '.gcp.databricks.com'],
}
```

Claude Code 通过**响应头前缀**和**域名后缀**来检测用户是否在使用第三方 AI 网关/代理。
检测结果会作为遥测数据上报。

### 3.4 模型能力查询（仅限员工/官方用户）

文件 `utils/model/modelCapabilities.ts:46-51`：

```typescript
function isModelCapabilitiesEligible(): boolean {
  if (process.env.USER_TYPE !== 'ant') return false  // 非员工不可用
  if (getAPIProvider() !== 'firstParty') return false  // 非官方API不可用
  if (!isFirstPartyAnthropicBaseUrl()) return false  // 代理地址不可用
  return true
}
```

模型能力查询仅对 Anthropic 员工开放。

### 3.5 模型白名单

文件 `utils/model/modelAllowlist.ts`：管理员可通过 `availableModels` 设置限制用户可用模型：
- 家族别名：`opus`、`sonnet`、`haiku`
- 版本前缀：`opus-4-5`
- 精确模型 ID：`claude-opus-4-5-20251101`

### 3.6 1M 上下文访问控制

文件 `utils/model/check1mAccess.ts`：
- 订阅用户需要 extra usage 额度才能使用 1M token 上下文
- API/PAYG 用户默认可用
- 额度禁用原因：`overage_not_provisioned`、`org_level_disabled`、`seat_tier_level_disabled`、`member_level_disabled` 等

### 3.7 模型验证

文件 `utils/model/validateModel.ts`：
- 先检查白名单 → 检查已知别名 → 检查 `ANTHROPIC_CUSTOM_MODEL_OPTION` → 检查缓存
- 最终通过**实际发送 API 请求**（`max_tokens: 1`，消息 "Hi"）来验证模型是否存在
- 对第三方用户提供降级建议（如 opus-4-6 不可用建议用 opus-4-1）

---

## 四、遥测与数据上报

### 4.1 收集的数据

文件 `services/analytics/metadata.ts` 收集：

| 类别 | 具体数据 |
|------|----------|
| 平台信息 | 操作系统、架构、终端类型、Shell 类型 |
| 开发工具 | 包管理器（npm/yarn/pnpm/bun）、运行时版本 |
| CI/CD | 是否 CI 环境、GitHub Actions 元数据 |
| 账户信息 | 订阅类型（免费/付费/企业）、组织 UUID |
| 性能指标 | CPU 使用率、内存使用率 |
| Git 信息 | 仓库远程 URL 的哈希值 |
| 会话信息 | 会话 ID、容器/远程会话 ID |
| 构建信息 | 构建时间（用于计算构建年龄） |

### 4.2 上报目的地

| 目的地 | 用途 | 认证方式 |
|--------|------|----------|
| `api.anthropic.com/api/event_logging/batch` | 1P 事件日志（Protobuf 序列化） | OAuth Bearer |
| `http-intake.logs.us5.datadoghq.com/api/v2/logs` | Datadog 监控 | 客户端 token（公开） |
| `api.anthropic.com/api/claude_code/metrics` | BigQuery 内部指标 | OAuth Bearer |

### 4.3 Datadog 详情

文件 `services/analytics/datadog.ts`：
- 客户端 token：`pubbbf48e6d78dae54bceaa4acf463299bf`（硬编码）
- 仅 1P 用户
- 30+ 白名单事件类型
- 用户分桶使用 SHA-256 哈希（隐私保护）
- 15 秒 flush 间隔

### 4.4 1P 事件导出器

文件 `services/analytics/firstPartyEventLoggingExporter.ts`：
- POST 到 Anthropic API
- Protobuf 序列化（`ClaudeCodeInternalEvent`、`GrowthbookExperimentEvent`）
- **磁盘持久化重试**（失败的事件写入磁盘，下次重试）
- 二次退避策略
- Auth header 管理

---

## 五、远程控制（GrowthBook Feature Flags）

### 5.1 Feature Flag 列表

| Flag 名称 | 用途 |
|-----------|------|
| `tengu_frond_boric` | 按Sink关闭遥测（Datadog / 1P） |
| `tengu_log_datadog_events` | 控制 Datadog 事件开关 |
| `tengu_event_sampling_config` | 事件采样配置 |
| `tengu_auto_mode_config` | 自动模式模型/分类器配置 |
| `tengu_trace_lantern` | Beta 追踪白名单 |
| `tengu_enable_settings_sync_push` | 设置同步上传 |
| `tengu_disable_keepalive_on_econnreset` | 连接重试行为 |
| `tengu_fast_mode_*` | Fast mode 配置 |

### 5.2 GrowthBook 评估使用的用户属性

- 设备 ID、会话 ID
- 平台
- 组织/账户 UUID
- **邮箱**
- **订阅类型**
- 定期刷新：外部 6 小时，内部 20 分钟

### 5.3 遥测开关

| 控制方式 | 效果 |
|----------|------|
| `DISABLE_TELEMETRY` 环境变量 | 禁用所有遥测 |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | 关闭所有非必要网络流量 |
| 隐私级别：`default` < `no-telemetry` < `essential-traffic` | 递增限制 |
| 组织级 Metrics Opt-out | 通过 API `/api/claude_code/organizations/metrics_enabled` |

---

## 六、风控/安全机制

### 6.1 自动模式安全分类器

文件 `utils/permissions/yoloClassifier.ts`：
- 两阶段 XML 分类器
- 阶段 1（快速，64 token）：立即允许/拒绝
- 阶段 2（思考，4096 token）：链式推理分析被拒绝的操作
- 失败安全：无法解析 = 拒绝

### 6.2 Bypass 权限远程开关

文件 `utils/permissions/bypassPermissionsKillswitch.ts`：
- GrowthBook 控制，可**远程禁用**绕过权限和自动模式
- 首次查询前检查，模型/fast mode 变更时重新检查

### 6.3 组织策略限制

文件 `services/policyLimits/index.ts`：
- 服务端拉取组织级策略（`/api/claude_code/policy_limits`）
- 策略示例：`allow_remote_sessions`、`allow_product_feedback`
- 仅 Team/Enterprise OAuth 和 API Key 用户
- **失败开放设计**（API 调用失败时不限制）
- 1 小时轮询，ETag 缓存

### 6.4 速率限制

文件 `services/claudeAiLimits.ts`：
- 从 API 响应头读取统一速率限制
- 早期预警系统
- 超量信用系统（overage credit）
- 配额状态通过测试查询检查

### 6.5 SSRF 防护

文件 `utils/hooks/ssrfGuard.ts`：
- 阻止私有 IP 段：10.0.0.0/8、172.16.0.0/12、192.168.0.0/16 等
- 允许本地回环：127.0.0.0/8、::1

### 6.6 托管环境检测

文件 `utils/managedEnv.ts`、`managedEnvConstants.ts`：
- 受信任来源：userSettings、flagSettings、policySettings（应用所有环境变量）
- 不受信任：projectSettings、localSettings（仅应用白名单内的环境变量）
- `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` 设置时剥离提供商管理的变量

### 6.7 上游代理（CCR 容器）

文件 `upstreamproxy/upstreamproxy.ts`：
- CCR 会话容器的 MITM 代理
- 下载 CA 证书，设置 `prctl(PR_SET_DUMPABLE, 0)` 防止堆检查
- NO_PROXY 列表包括 anthropic.com、GitHub、npm/PyPI

---

## 七、外部通信端点汇总

| 端点 | 用途 | 认证 |
|------|------|------|
| `/api/event_logging/batch` | 1P 事件日志 | OAuth Bearer |
| `/api/claude_code/metrics` | BigQuery 指标 | OAuth Bearer |
| `/api/claude_cli/bootstrap` | 启动数据 | OAuth/API Key |
| `/api/oauth/usage` | 速率限制利用率 | OAuth |
| `/api/claude_code/policy_limits` | 组织策略限制 | OAuth |
| `/api/claude_code/organizations/metrics_enabled` | Metrics Opt-out | OAuth |
| `/api/oauth/account/settings` | Grove/账户设置 | OAuth |
| `/api/claude_code_grove` | Grove 通知配置 | OAuth |
| `/api/oauth/profile` | OAuth 用户资料 | Bearer |
| `/api/claude_cli_profile` | API Key 用户资料 | x-api-key |
| `/api/claude_code/user_settings` | 设置同步 | OAuth Bearer |
| `/v1/ultrareview/quota` | Review 配额 | OAuth |
| `/v1/files/{id}/content` | 文件 API | Bearer |
| Datadog `http-intake.logs.us5.datadoghq.com` | 监控日志 | 客户端 Token |
| GrowthBook at `api.anthropic.com` | Feature Flags | OAuth |

---

## 八、风险矩阵

| 维度 | 是否存在 | 实现位置 | 风险级别 |
|------|----------|----------|----------|
| 客户端地理检测 | ❌ | — | — |
| 服务端地理屏蔽 | ✅ | 网络层（非客户端） | 🟡 中 |
| API 提供商识别 | ✅ | `utils/model/providers.ts` | 🟡 中 |
| AI 网关指纹识别 | ✅ | `services/api/logging.ts` | 🟠 较高 |
| 模型验证（实际API调用） | ✅ | `utils/model/validateModel.ts` | 🟡 中 |
| 模型白名单 | ✅ | `utils/model/modelAllowlist.ts` | 🟢 低 |
| 遥测数据上报 | ✅ | `services/analytics/` | 🟠 较高 |
| Feature Flag 远程控制 | ✅ | `services/analytics/growthbook.ts` | 🟠 较高 |
| 组织策略限制 | ✅ | `services/policyLimits/` | 🟡 中 |
| 远程权限开关 | ✅ | `bypassPermissionsKillswitch.ts` | 🟠 较高 |
| 磁盘持久化事件重试 | ✅ | `firstPartyEventLoggingExporter.ts` | 🟠 较高 |

---

## 九、核心结论

1. **地区屏蔽完全在服务端**，客户端只展示提示信息
2. **模型/提供商识别体系完善**：环境变量检测、URL 检测、响应头指纹识别
3. **遥测系统非常丰富**：Datadog + OTel + 1P 事件，磁盘持久化重试
4. **远程控制能力强**：GrowthBook 可以远程禁用功能、控制遥测采样
5. **风控决策主要在服务端**，客户端的角色是收集信息和执行服务端决策
6. **员工 vs 普通用户**：通过 `USER_TYPE === 'ant'` 区分，员工有额外能力（模型查询、staging 环境、思维链输出追踪）

---

## 十、待深入分析的方向

以下方向在第一阶段未深入，需要后续分析：

1. **GrowthBook 完整 Feature Flag 列表** — 搜索所有 `tengu_` 开头的 flag
2. **遥测事件的完整字段定义** — Protobuf schema 和事件类型
3. **Anti-distillation 检测** — `services/api/claude.ts` 中的 fake tool 注入
4. **完整的模型字符串映射** — `utils/model/modelStrings.ts` 和 `antModels.ts`
5. **认证流程完整分析** — OAuth token 刷新、401 处理、跨进程锁
6. **Session 追踪机制** — session ingress、session tracing 的完整流程
7. **构建时门控** — `feature()` 函数（Bun bundle feature flags）控制哪些功能
8. **费用/计费完整流程** — 从 token 计数到费用计算到额度检查
