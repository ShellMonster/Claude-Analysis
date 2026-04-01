# 遥测事件字段映射

## 事件类型概览

- **Protobuf 生成的事件类型文件**: 3 个
  - `ClaudeCodeInternalEvent`（主事件）
  - `GrowthbookExperimentEvent`（A/B 实验事件）
  - `PublicApiAuth`（认证上下文，嵌入主事件）
- **Datadog 白名单事件**: 44 个
- **1P 专属事件**: 所有 `logEvent` 调用均同时发往 1P（无白名单限制）
- **OTel 事件**: 通过 `logOTelEvent` 发送，独立于 `logEvent` 管道
- **logEvent 调用点**: 739 处，分布在 181 个文件中

---

## 三级遥测架构

### 1. Datadog（仅 1P 用户，白名单事件）

- **端点**: `https://http-intake.logs.us5.datadoghq.com/api/v2/logs`
- **Client Token**: `pubbbf48e6d78dae54bceaa4acf463299bf`
- **条件**: `NODE_ENV=production` 且 API provider=firstParty 且 GrowthBook gate `tengu_log_datadog_events` 启用
- **白名单过滤**: 仅 44 个事件名通过
- **用户分桶**: `SHA-256(userId) % 30`（隐私保护）
- **模型名脱敏**: 外部用户模型名替换为 canonical name 或 `'other'`
- **版本截断**: dev 版本去除 timestamp 和 sha
- **MCP 工具名归一化**: `mcp__*` → `'mcp'`
- **`_PROTO_*` 字段**: 在 Datadog 发送前被 `stripProtoFields()` 移除

### 2. 1P 事件日志（protobuf 序列化，所有用户）

- **端点**: `https://api.anthropic.com/api/event_logging/batch`
- **格式**: Protobuf JSON 序列化 → `ClaudeCodeInternalEvent` / `GrowthbookExperimentEvent`
- **批处理**: 默认 10s 间隔或 200 条/批
- **失败重试**: 二次退避（`base * attempts²`），最多 8 次
- **磁盘持久化**: 失败事件写入 `~/.claude/telemetry/1p_failed_events.*`
- **认证**: OAuth token 或无认证回退
- **采样**: GrowthBook 动态配置 `tengu_event_sampling_config`

### 3. OTel（Beta tracing，可选）

- 通过 OpenTelemetry SDK 发送
- 独立于 `logEvent` 管道
- **Span 类型**: `interaction`, `llm_request`, `tool`, `tool.blocked_on_user`, `tool.execution`, `hook`
- **需要环境变量启用**: `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA` 或 `ENABLE_ENHANCED_TELEMETRY_BETA`
- **用户 prompt 默认 REDACTED**，需 `OTEL_LOG_USER_PROMPTS=1` 才记录

---

## Protobuf 事件类型定义

### PublicApiAuth (`common/v1/auth.ts`)

认证上下文，由 API 端自动注入。

| 字段 | 类型 | 描述 | PII |
|------|------|------|-----|
| `account_id` | `number` | 账户 ID | 是 |
| `organization_uuid` | `string` | 组织 UUID | 是 |
| `account_uuid` | `string` | 账户 UUID | 是 |

### GitHubActionsMetadata (`claude_code/v1/claude_code_internal_event.ts`)

GitHub Actions 环境信息。

| 字段 | 类型 | 描述 | PII |
|------|------|------|-----|
| `actor_id` | `string` | GitHub actor ID | 是 |
| `repository_id` | `string` | 仓库 ID | 是 |
| `repository_owner_id` | `string` | 仓库所有者 ID | 是 |

### EnvironmentMetadata (`claude_code/v1/claude_code_internal_event.ts`)

环境和运行时信息。

| 字段 | 类型 | 描述 |
|------|------|------|
| `platform` | `string` | 平台（macOS/linux/windows/wsl） |
| `node_version` | `string` | Node.js 版本 |
| `terminal` | `string` | 终端类型 |
| `package_managers` | `string` | 包管理器列表（逗号分隔） |
| `runtimes` | `string` | 运行时列表（逗号分隔） |
| `is_running_with_bun` | `boolean` | 是否使用 Bun |
| `is_ci` | `boolean` | 是否 CI 环境 |
| `is_claubbit` | `boolean` | 是否 Claubbit |
| `is_github_action` | `boolean` | 是否 GitHub Actions |
| `is_claude_code_action` | `boolean` | 是否 Claude Code Action |
| `is_claude_ai_auth` | `boolean` | 是否 claude.ai 认证 |
| `version` | `string` | Claude Code 版本 |
| `github_event_name` | `string` | GitHub 事件名（仅 GHA） |
| `github_actions_runner_environment` | `string` | Runner 环境（仅 GHA） |
| `github_actions_runner_os` | `string` | Runner OS（仅 GHA） |
| `github_action_ref` | `string` | Action ref（仅 GHA） |
| `wsl_version` | `string` | WSL 版本 |
| `github_actions_metadata` | `GitHubActionsMetadata` | GHA 元数据（嵌套） |
| `arch` | `string` | CPU 架构 |
| `is_claude_code_remote` | `boolean` | 是否远程环境 |
| `remote_environment_type` | `string` | 远程环境类型 |
| `claude_code_container_id` | `string` | 容器 ID |
| `claude_code_remote_session_id` | `string` | 远程会话 ID |
| `tags` | `string[]` | 自定义标签 |
| `deployment_environment` | `string` | 部署环境 |
| `is_conductor` | `boolean` | 是否 Conductor |
| `version_base` | `string` | 基础版本号 |
| `coworker_type` | `string` | 协作者类型（feature gate） |
| `build_time` | `string` | 构建时间 |
| `is_local_agent_mode` | `boolean` | 是否本地代理模式 |
| `linux_distro_id` | `string` | Linux 发行版 ID |
| `linux_distro_version` | `string` | Linux 发行版版本 |
| `linux_kernel` | `string` | Linux 内核版本 |
| `vcs` | `string` | 版本控制系统（逗号分隔） |
| `platform_raw` | `string` | 原始 `process.platform` |

### SlackContext (`claude_code/v1/claude_code_internal_event.ts`)

Claude-in-Slack 上下文。

| 字段 | 类型 | 描述 | PII |
|------|------|------|-----|
| `slack_team_id` | `string` | Slack 团队 ID | 是 |
| `is_enterprise_install` | `boolean` | 是否企业安装 | — |
| `trigger` | `string` | 触发方式 | — |
| `creation_method` | `string` | 创建方式 | — |

### ClaudeCodeInternalEvent (`claude_code/v1/claude_code_internal_event.ts`)

主事件结构，所有 `logEvent` 调用最终都封装为此格式。

| 字段 | 类型 | 描述 | PII |
|------|------|------|-----|
| `event_name` | `string` | 事件名（如 `"tengu_api_query"`） | — |
| `client_timestamp` | `Date` | 客户端时间戳 | — |
| `model` | `string` | 使用的模型名 | — |
| `session_id` | `string` | 会话 ID | 是 |
| `user_type` | `string` | 用户类型（ant/外部） | — |
| `betas` | `string` | beta 功能列表 | — |
| `env` | `EnvironmentMetadata` | 环境元数据（嵌套） | 部分 |
| `entrypoint` | `string` | 入口点（如 `"cli"`, `"local-agent"`） | — |
| `agent_sdk_version` | `string` | Agent SDK 版本 | — |
| `is_interactive` | `boolean` | 是否交互模式 | — |
| `client_type` | `string` | 客户端类型 | — |
| `process` | `string` | 进程指标（base64 编码 JSON）¹ | — |
| `additional_metadata` | `string` | 附加元数据（base64 编码 JSON） | — |
| `auth` | `PublicApiAuth` | 认证上下文（嵌套） | 是 |
| `server_timestamp` | `Date` | 服务器时间戳（API 端注入） | — |
| `event_id` | `string` | 事件唯一 ID | — |
| `device_id` | `string` | 设备标识符 | 是 |
| `swe_bench_run_id` | `string` | SWE-bench 运行 ID | — |
| `swe_bench_instance_id` | `string` | SWE-bench 实例 ID | — |
| `swe_bench_task_id` | `string` | SWE-bench 任务 ID | — |
| `email` | `string` | 用户邮箱 | **高** |
| `agent_id` | `string` | 代理 ID | — |
| `parent_session_id` | `string` | 父会话 ID | — |
| `agent_type` | `string` | 代理类型（teammate/subagent/standalone） | — |
| `slack` | `SlackContext` | Slack 上下文（嵌套） | — |
| `team_name` | `string` | 团队名 | 是 |
| `skill_name` | `string` | Skill 名称 | 是，仅 1P 可见 |
| `plugin_name` | `string` | 插件名 | 是，仅 1P 可见 |
| `marketplace_name` | `string` | 市场名 | 是，仅 1P 可见 |

> ¹ `process` 字段包含: `uptime`, `rss`, `heapTotal`, `heapUsed`, `external`, `arrayBuffers`, `constrainedMemory`, `cpuUsage`, `cpuPercent`

### GrowthbookExperimentEvent (`growthbook/v1/growthbook_experiment_event.ts`)

A/B 实验分配事件。

| 字段 | 类型 | 描述 | PII |
|------|------|------|-----|
| `event_id` | `string` | 事件唯一 ID（去重） | — |
| `timestamp` | `Date` | 暴露时间 | — |
| `experiment_id` | `string` | 实验追踪 key | — |
| `variation_id` | `number` | 变体索引（0=对照，1+=变体） | — |
| `environment` | `string` | 环境（固定 `"production"`） | — |
| `user_attributes` | `string` | 用户属性（JSON 字符串） | 是 |
| `experiment_metadata` | `string` | 实验元数据（JSON 字符串） | — |
| `device_id` | `string` | 设备标识符 | 是 |
| `auth` | `PublicApiAuth` | 认证上下文（嵌套） | 是 |
| `session_id` | `string` | 会话 ID | 是 |
| `anonymous_id` | `string` | 匿名 ID | — |
| `event_metadata_vars` | `string` | 事件元数据变量 | — |

---

## Metadata 收集字段

### EventMetadata（所有事件共享的核心元数据）

> 来源: `services/analytics/metadata.ts` `getEventMetadata()`

| 字段 | 类型 | 描述 | PII |
|------|------|------|-----|
| `model` | `string` | 当前使用的模型 | 否 |
| `sessionId` | `string` | 会话 ID | 是 |
| `userType` | `string` | 用户类型（ant/外部） | 否 |
| `betas` | `string` | beta 功能列表 | 否 |
| `envContext` | `EnvContext` | 环境上下文（见下） | 部分 |
| `entrypoint` | `string` | 入口点 | 否 |
| `agentSdkVersion` | `string` | Agent SDK 版本 | 否 |
| `isInteractive` | `string` | 是否交互模式 | 否 |
| `clientType` | `string` | 客户端类型 | 否 |
| `processMetrics` | `ProcessMetrics` | 进程指标 | 否 |
| `sweBenchRunId` | `string` | SWE-bench 运行 ID | 否 |
| `sweBenchInstanceId` | `string` | SWE-bench 实例 ID | 否 |
| `sweBenchTaskId` | `string` | SWE-bench 任务 ID | 否 |
| `agentId` | `string` | 代理 ID | 是 |
| `parentSessionId` | `string` | 父会话 ID | 是 |
| `agentType` | `string` | 代理类型 | 否 |
| `teamName` | `string` | 团队名 | 是 |
| `subscriptionType` | `string` | 订阅类型（max/pro/enterprise/team） | 是 |
| `rh` | `string` | 仓库远程 URL 哈希（SHA-256 前 16 字符） | 低 |
| `kairosActive` | `boolean` | KAIROS 助手模式 | 否 |
| `skillMode` | `string` | Skill 展示机制 | 否 |
| `observerMode` | `string` | 观察者分类器 | 否 |

### EnvContext（环境上下文）

> 来源: `services/analytics/metadata.ts` `buildEnvContext()`

| 字段 | 来源 | 描述 |
|------|------|------|
| `platform` | `getHostPlatformForAnalytics()` | 标准化平台名 |
| `platformRaw` | `process.env.CLAUDE_CODE_HOST_PLATFORM \|\| process.platform` | 原始平台 |
| `arch` | `env.arch` | CPU 架构 |
| `nodeVersion` | `env.nodeVersion` | Node.js 版本 |
| `terminal` | `envDynamic.terminal` | 终端类型 |
| `packageManagers` | `env.getPackageManagers()` | 包管理器 |
| `runtimes` | `env.getRuntimes()` | 运行时 |
| `isRunningWithBun` | `env.isRunningWithBun()` | 是否 Bun |
| `isCi` | `process.env.CI` | CI 环境 |
| `isClaubbit` | `process.env.CLAUBBIT` | Claubbit |
| `isClaudeCodeRemote` | `process.env.CLAUDE_CODE_REMOTE` | 远程环境 |
| `isLocalAgentMode` | `process.env.CLAUDE_CODE_ENTRYPOINT === 'local-agent'` | 本地代理 |
| `isConductor` | `env.isConductor()` | Conductor |
| `remoteEnvironmentType` | `process.env.CLAUDE_CODE_REMOTE_ENVIRONMENT_TYPE` | 远程环境类型 |
| `coworkerType` | `process.env.CLAUDE_CODE_COWORKER_TYPE`（feature gate） | 协作者类型 |
| `claudeCodeContainerId` | `process.env.CLAUDE_CODE_CONTAINER_ID` | 容器 ID |
| `claudeCodeRemoteSessionId` | `process.env.CLAUDE_CODE_REMOTE_SESSION_ID` | 远程会话 ID |
| `tags` | `process.env.CLAUDE_CODE_TAGS` | 自定义标签 |
| `isGithubAction` | `process.env.GITHUB_ACTIONS` | GitHub Actions |
| `isClaudeCodeAction` | `process.env.CLAUDE_CODE_ACTION` | Claude Code Action |
| `isClaudeAiAuth` | `isClaudeAISubscriber()` | claude.ai 订阅者 |
| `version` | `MACRO.VERSION` | 版本号 |
| `versionBase` | 从 VERSION 提取 | 基础版本 |
| `buildTime` | `MACRO.BUILD_TIME` | 构建时间 |
| `deploymentEnvironment` | `env.detectDeploymentEnvironment()` | 部署环境 |
| `githubEventName` | `process.env.GITHUB_EVENT_NAME` | GHA 事件名 |
| `githubActionsRunnerEnvironment` | `process.env.RUNNER_ENVIRONMENT` | GHA Runner 环境 |
| `githubActionsRunnerOs` | `process.env.RUNNER_OS` | GHA Runner OS |
| `githubActionRef` | `process.env.GITHUB_ACTION_PATH` | GHA Action ref |
| `wslVersion` | `getWslVersion()` | WSL 版本 |
| `linuxDistroId` | `getLinuxDistroInfo()` | Linux 发行版 ID |
| `linuxDistroVersion` | `getLinuxDistroInfo()` | Linux 发行版版本 |
| `linuxKernel` | `getLinuxDistroInfo()` | Linux 内核 |
| `vcs` | `detectVcs()` | 版本控制系统 |

### ProcessMetrics（进程指标）

> 来源: `services/analytics/metadata.ts` `buildProcessMetrics()`

| 字段 | 类型 | 描述 |
|------|------|------|
| `uptime` | `number` | 进程运行时间（秒） |
| `rss` | `number` | 常驻内存集 |
| `heapTotal` | `number` | 堆总内存 |
| `heapUsed` | `number` | 堆已用内存 |
| `external` | `number` | 外部内存 |
| `arrayBuffers` | `number` | ArrayBuffer 内存 |
| `constrainedMemory` | `number` | 受限内存 |
| `cpuUsage` | `NodeJS.CpuUsage` | CPU 使用量 |
| `cpuPercent` | `number` | CPU 百分比（增量计算） |

### CoreUserData（用户核心数据）

> 来源: `utils/user.ts` `getCoreUserData()`

| 字段 | 类型 | 描述 | PII |
|------|------|------|-----|
| `deviceId` | `string` | 设备 ID（持久化） | 是 |
| `sessionId` | `string` | 会话 ID | 是 |
| `email` | `string` | 用户邮箱 | **高** |
| `appVersion` | `string` | 应用版本 | 否 |
| `platform` | `string` | 平台 | 否 |
| `organizationUuid` | `string` | 组织 UUID | 是 |
| `accountUuid` | `string` | 账户 UUID | 是 |
| `userType` | `string` | 用户类型 | 否 |
| `subscriptionType` | `string` | 订阅类型 | 是 |
| `rateLimitTier` | `string` | 速率限制层级 | 否 |
| `firstTokenTime` | `number` | 首次 token 时间 | 否 |
| `githubActionsMetadata` | `object` | GHA 元数据 | 是 |

---

## Datadog 白名单事件（44 个）

> 来源: `services/analytics/datadog.ts` `DATADOG_ALLOWED_EVENTS`

### Chrome Bridge（7 个）

- `chrome_bridge_connection_succeeded`
- `chrome_bridge_connection_failed`
- `chrome_bridge_disconnected`
- `chrome_bridge_tool_call_completed`
- `chrome_bridge_tool_call_error`
- `chrome_bridge_tool_call_started`
- `chrome_bridge_tool_call_timeout`

### API 相关（4 个）

- `tengu_api_error`
- `tengu_api_success`
- `tengu_query_error`
- `tengu_model_fallback_triggered`

### OAuth（11 个）

- `tengu_oauth_error`
- `tengu_oauth_success`
- `tengu_oauth_token_refresh_failure`
- `tengu_oauth_token_refresh_success`
- `tengu_oauth_token_refresh_lock_acquiring`
- `tengu_oauth_token_refresh_lock_acquired`
- `tengu_oauth_token_refresh_lock_releasing`
- `tengu_oauth_token_refresh_lock_released`
- `tengu_oauth_token_refresh_starting`
- `tengu_oauth_token_refresh_completed`

### 工具使用（5 个）

- `tengu_tool_use_error`
- `tengu_tool_use_granted_in_prompt_permanent`
- `tengu_tool_use_granted_in_prompt_temporary`
- `tengu_tool_use_rejected_in_prompt`
- `tengu_tool_use_success`

### 会话/启动（6 个）

- `tengu_cancel`
- `tengu_compact_failed`
- `tengu_exit`
- `tengu_flicker`
- `tengu_init`
- `tengu_started`

### Brief 模式（3 个）

- `tengu_brief_mode_enabled`
- `tengu_brief_mode_toggled`
- `tengu_brief_send`

### 语音（2 个）

- `tengu_voice_recording_started`
- `tengu_voice_toggled`

### 团队记忆（4 个）

- `tengu_team_mem_sync_pull`
- `tengu_team_mem_sync_push`
- `tengu_team_mem_sync_started`
- `tengu_team_mem_entries_capped`

### 其他（3 个）

- `tengu_session_file_read`
- `tengu_uncaught_exception`
- `tengu_unhandled_rejection`

---

## PII/敏感字段处理

### `_PROTO_*` 字段机制

`_PROTO_*` 前缀字段是 PII 标记值，仅路由到有特权访问控制的 BQ 列。

**已知的 `_PROTO_*` 字段（3 个）：**

1. `_PROTO_skill_name` → 映射到 `ClaudeCodeInternalEvent.skill_name`
2. `_PROTO_plugin_name` → 映射到 `ClaudeCodeInternalEvent.plugin_name`
3. `_PROTO_marketplace_name` → 映射到 `ClaudeCodeInternalEvent.marketplace_name`

**处理流程：**

1. 调用方在 `logEvent` metadata 中传入 `_PROTO_*` 键
2. `sink.ts` 中：
   - **Datadog 路径**: `stripProtoFields()` 移除所有 `_PROTO_*` 键后再发送
   - **1P 路径**: 保留完整 payload 传给 `firstPartyEventLogger`
3. `firstPartyEventLoggingExporter.ts` 中：
   - 解构 `_PROTO_skill_name`, `_PROTO_plugin_name`, `_PROTO_marketplace_name`
   - 映射到 proto 的顶层字段 `skill_name`, `plugin_name`, `marketplace_name`
   - 对剩余 `additional_metadata` 再次调用 `stripProtoFields()` 防御性清理

**使用 `_PROTO_*` 的文件（13 个）：**

- `tools/SkillTool/SkillTool.ts` — `skill_name`, `plugin_name`, `marketplace_name`
- `utils/telemetry/skillLoadedEvent.ts` — `skill_name`
- `utils/telemetry/pluginTelemetry.ts` — `plugin_name`, `marketplace_name`
- `utils/hooks/skillImprovement.ts` — `skill_name`
- `hooks/useSkillImprovementSurvey.ts` — `skill_name`
- `cli/handlers/plugins.ts` — `plugin_name`, `marketplace_name`
- `services/plugins/pluginCliCommands.ts` — `plugin_name`, `marketplace_name`
- `utils/plugins/pluginInstallationHelpers.ts` — `plugin_name`, `marketplace_name`
- `utils/plugins/hintRecommendation.ts` — `plugin_name`, `marketplace_name`

### 其他 PII 保护措施

1. **MCP 工具名脱敏**: `sanitizeToolNameForAnalytics()` 将 `mcp__*` 替换为 `'mcp_tool'`
   - 例外: local-agent 入口点、claudeai-proxy 类型、官方 MCP URL 允许记录详细名称
2. **工具输入截断**: `extractToolInputForTelemetry()` 限制字符串 512→128 字符，最大 JSON 4KB，最大深度 2 层
3. **文件扩展名限制**: 超过 10 字符的扩展名替换为 `'other'`
4. **用户分桶**: `SHA-256(userId) % 30`，避免直接使用用户 ID
5. **模型名归一化**: 外部用户模型名替换为 canonical name 或 `'other'`
6. **版本截断**: dev 版本去除 timestamp 和 sha
7. **用户 prompt**: OTel 中默认 REDACTED，需 `OTEL_LOG_USER_PROMPTS=1`
8. **工具内容**: OTel 中需 `OTEL_LOG_TOOL_CONTENT=1`
9. **内部标记键过滤**: 以 `_` 开头的键从工具输入中过滤掉
10. **AnalyticsMetadata 类型标记**: 强制开发者声明已验证字符串不含代码/文件路径

### 高 PII 字段清单

| 字段 | 位置 | 保护措施 |
|------|------|----------|
| `email` | `ClaudeCodeInternalEvent.email` | 仅 1P 可见 |
| `account_uuid` | `PublicApiAuth.account_uuid` | 仅 1P 可见 |
| `organization_uuid` | `PublicApiAuth.organization_uuid` | 仅 1P 可见 |
| `account_id` | `PublicApiAuth.account_id` | 仅 1P 可见 |
| `device_id` | `ClaudeCodeInternalEvent.device_id` | Datadog 中分桶处理 |
| `session_id` | `ClaudeCodeInternalEvent.session_id` | Datadog 中可见 |
| `skill_name` | `ClaudeCodeInternalEvent.skill_name` | `_PROTO_` 保护，仅 1P |
| `plugin_name` | `ClaudeCodeInternalEvent.plugin_name` | `_PROTO_` 保护，仅 1P |
| `marketplace_name` | `ClaudeCodeInternalEvent.marketplace_name` | `_PROTO_` 保护，仅 1P |
| `team_name` | `ClaudeCodeInternalEvent.team_name` | 仅 1P 可见 |
| `github_actions_metadata` | `EnvironmentMetadata` | 仅 1P 可见 |
| `user_attributes` | `GrowthbookExperimentEvent` | 仅 1P 可见 |
| `rh` (repo hash) | `additional_metadata` | SHA-256 哈希，仅 1P |

---

## logEvent 调用点分类（按模块）

### API 层（`services/api/`）

| 事件名 | 位置 | 描述 |
|--------|------|------|
| `tengu_api_query` | `logging.ts:196` | API 查询开始 |
| `tengu_api_error` | `logging.ts:304` | API 错误 |
| `tengu_api_success` | `logging.ts:463` | API 成功 |
| `tengu_api_before_normalize` | `claude.ts:1261` | API 响应前标准化 |
| `tengu_api_after_normalize` | `claude.ts:1318` | API 响应后标准化 |
| `tengu_streaming_error` | `claude.ts:2057-2184` | 流式错误（多处） |
| `tengu_streaming_idle_timeout` | `claude.ts:1919` | 流式空闲超时 |
| `tengu_streaming_stall` | `claude.ts:1954` | 流式停滞 |
| `tengu_streaming_stall_summary` | `claude.ts:2372` | 流式停滞汇总 |
| `tengu_streaming_fallback_to_non_streaming` | `claude.ts:2481-2633` | 降级为非流式 |
| `tengu_nonstreaming_fallback_started` | `claude.ts:2542` | 非流式降级开始 |
| `tengu_nonstreaming_fallback_error` | `claude.ts:882` | 非流式降级错误 |
| `tengu_max_tokens_reached` | `claude.ts:2267` | 达到最大 token |
| `tengu_context_window_exceeded` | `claude.ts:2280` | 上下文窗口溢出 |
| `tengu_stream_loop_exited_after_watchdog` | `claude.ts:2322,2419` | 看门狗退出 |
| `tengu_stream_no_events` | `claude.ts:2357` | 无事件 |
| `tengu_advisor_tool_call` | `claude.ts:2011` | Advisor 工具调用 |
| `tengu_advisor_tool_interrupted` | `claude.ts:2444` | Advisor 工具中断 |
| `tengu_api_cache_breakpoints` | `claude.ts:3072` | 缓存断点 |
| `tengu_off_switch_query` | `claude.ts:1043` | 关闭查询 |
| `tengu_teleport_first_message_error` | `logging.ts:388` | Teleport 首条消息错误 |
| `tengu_teleport_first_message_success` | `logging.ts:782` | Teleport 首条消息成功 |
| `tengu_file_upload_failed` | `filesApi.ts:400-542` | 文件上传失败（多处） |
| `tengu_file_list_failed` | `filesApi.ts:658-677` | 文件列表失败 |
| `tengu_api_529_background_dropped` | `withRetry.ts:319` | 529 后台丢弃 |
| `tengu_api_opus_fallback_triggered` | `withRetry.ts:338` | Opus 降级 |
| `tengu_api_custom_529_overloaded_error` | `withRetry.ts:358` | 自定义 529 |
| `tengu_max_tokens_context_overflow_adjustment` | `withRetry.ts:418` | 上下文溢出调整 |
| `tengu_api_retry` | `withRetry.ts:468` | API 重试 |
| `tengu_api_persistent_retry_wait` | `withRetry.ts:479` | 持久重试等待 |
| `tengu_tool_use_tool_result_mismatch_error` | `errors.ts:365` | 工具结果不匹配 |
| `tengu_unexpected_tool_result` | `errors.ts:713` | 意外工具结果 |
| `tengu_duplicate_tool_use_id` | `errors.ts:724` | 重复工具 ID |
| `tengu_refusal_api_response` | `errors.ts:1192` | 拒绝响应 |
| `tengu_prompt_cache_break` | `promptCacheBreakDetection.ts:590` | 缓存中断 |

### 工具执行（`services/tools/`）

| 事件名 | 位置 | 描述 |
|--------|------|------|
| `tengu_tool_use_error` | `toolExecution.ts:372,635,691,1639` | 工具使用错误 |
| `tengu_tool_use_cancelled` | `toolExecution.ts:416` | 工具取消 |
| `tengu_tool_use_progress` | `toolExecution.ts:522` | 工具进度 |
| `tengu_tool_use_success` | `toolExecution.ts:1331` | 工具成功 |
| `tengu_deferred_tool_schema_not_sent` | `toolExecution.ts:625` | 延迟工具 schema |
| `tengu_tool_use_can_use_tool_rejected` | `toolExecution.ts:1001` | 工具拒绝 |
| `tengu_tool_use_can_use_tool_allowed` | `toolExecution.ts:1105` | 工具允许 |
| `tengu_post_tool_hooks_cancelled` | `toolHooks.ts:72` | 后置 hook 取消 |
| `tengu_post_tool_hook_error` | `toolHooks.ts:154` | 后置 hook 错误 |
| `tengu_post_tool_failure_hooks_cancelled` | `toolHooks.ts:228` | 失败 hook 取消 |
| `tengu_post_tool_failure_hook_error` | `toolHooks.ts:283` | 失败 hook 错误 |
| `tengu_pre_tool_hooks_cancelled` | `toolHooks.ts:583` | 前置 hook 取消 |
| `tengu_pre_tool_hook_error` | `toolHooks.ts:607` | 前置 hook 错误 |

### 权限（`components/permissions/`）

| 事件名 | 位置 | 描述 |
|--------|------|------|
| `tengu_tool_use_show_permission_request` | `hooks.ts:132` | 显示权限请求 |
| `tengu_internal_tool_use_permission_request_no_always_allow` | `hooks.ts:150` | 无始终允许 |
| `tengu_internal_bash_tool_use_permission_request` | `hooks.ts:183` | Bash 权限请求 |
| `tengu_accept_submitted` | `usePermissionHandler.ts:73` | 接受提交 |
| `tengu_reject_submitted` | `usePermissionHandler.ts:163` | 拒绝提交 |
| `tengu_accept_feedback_mode_collapsed/entered` | `useShellPermissionFeedback.ts`, `useFilePermissionDialog.ts` | 接受反馈模式 |
| `tengu_reject_feedback_mode_collapsed/entered` | 同上 | 拒绝反馈模式 |
| `tengu_permission_request_escape` | `useShellPermissionFeedback.ts:88` | 权限请求逃逸 |
| `tengu_tool_use_granted_by_permission_hook` | `permissionLogging.ts:141` | 权限 hook 授予 |
| `tengu_tool_use_rejected_in_prompt` | `permissionLogging.ts:166` | prompt 中拒绝 |

### OAuth（`services/oauth/`）

| 事件名 | 位置 |
|--------|------|
| `tengu_oauth_auth_code_received` | `index.ts:90` |
| `tengu_oauth_token_exchange_success` | `client.ts:142` |
| `tengu_oauth_token_refresh_success/failure` | `client.ts:185,264` |
| `tengu_oauth_roles_stored` | `client.ts:305` |
| `tengu_oauth_api_key` | `client.ts:322,331` |
| `tengu_oauth_profile_fetch_success` | `client.ts:417` |
| `tengu_oauth_automatic_redirect` | `auth-code-listener.ts:90,104` |
| `tengu_oauth_automatic_redirect_error` | `auth-code-listener.ts:122` |
| `tengu_oauth_storage_warning` | `cli/handlers/auth.ts:83` |
| `tengu_oauth_success` | `cli/handlers/auth.ts:173,216` |
| `tengu_oauth_flow_start` | `cli/handlers/auth.ts:193`, `cli/print.ts:3529` |
| `tengu_oauth_tokens_saved/save_failed/save_exception` | `utils/auth.ts` |
| `tengu_oauth_token_refresh_lock_*` | `utils/auth.ts`（6 个事件） |
| `tengu_oauth_401_recovered_from_keychain` | `utils/auth.ts:1386` |

### MCP（`services/mcp/`）

| 事件名 | 位置 |
|--------|------|
| `tengu_mcp_oauth_flow_success/failure/start/error` | `auth.ts` |
| `tengu_mcp_server_needs_auth` | `client.ts:345` |
| `tengu_mcp_claudeai_proxy_401` | `client.ts:403` |
| `tengu_mcp_ide_server_connection_failed/succeeded` | `client.ts:1143,1201` |
| `tengu_mcp_server_connection_succeeded/failed` | `client.ts:1583,1607` |
| `tengu_mcp_tools_commands_loaded` | `client.ts:2448` |
| `tengu_mcp_large_result_handled` | `client.ts:2742-2786` |
| `tengu_mcp_tool_call_auth_error` | `client.ts:3203` |
| `tengu_mcp_session_expired` | `client.ts:3228` |
| `tengu_mcp_channel_gate/message` | `useManageMCPConnections.ts:492,515` |
| `tengu_mcp_list_changed` | `useManageMCPConnections.ts:637-713` |
| `tengu_mcp_servers` | `useManageMCPConnections.ts:997` |
| `tengu_mcp_elicitation_shown/response` | `elicitationHandler.ts:85,101,140` |
| `tengu_mcp_headersHelper_missing_trust` | `headersHelper.ts:54` |
| `tengu_mcp_add` | `commands/mcp/addCommand.ts:135` |
| `tengu_mcp_instructions_pool_change` | `utils/mcpInstructionsDelta.ts:114` |
| `tengu_builtin_mcp_toggle` | `services/mcp/config.ts:1572` |
| `tengu_claudeai_mcp_eligibility` | `services/mcp/claudeai.ts:44-124` |
| `tengu_code_indexing_tool_used` | `services/mcp/client.ts:3163` |

### Bridge（`bridge/`）

| 事件名 | 位置 |
|--------|------|
| `tengu_bridge_started` | `bridgeMain.ts:2551` |
| `tengu_bridge_session_started/done` | `bridgeMain.ts:1098,480` |
| `tengu_bridge_fatal_error` | `bridgeMain.ts:1255` |
| `tengu_bridge_shutdown` | `bridgeMain.ts:1408` |
| `tengu_bridge_reconnected` | `bridgeMain.ts:624` |
| `tengu_bridge_heartbeat_error/mode_entered/mode_exited` | `bridgeMain.ts` |
| `tengu_bridge_poll_give_up` | `bridgeMain.ts:1301,1367` |
| `tengu_bridge_spawn_mode_chosen/toggled` | `bridgeMain.ts:2268,2626` |
| `tengu_bridge_registration_failed` | `bridgeMain.ts:2455` |
| `tengu_bridge_work_secret_failed` | `bridgeMain.ts:796` |
| `tengu_bridge_session_timeout` | `bridgeMain.ts:1688` |
| `tengu_bridge_message_received` | `bridgeMessaging.ts:193`, `cli/print.ts:2099` |
| `tengu_bridge_token_refreshed` | `jwtUtils.ts:214` |
| `tengu_bridge_repl_*` | `replBridge.ts`（20+ 事件） |
| `tengu_bridge_repl_connect_timeout` | `remoteBridgeCore.ts:303` |
| `tengu_ccr_mirror_started` | `remoteBridgeCore.ts:749` |

### Compact（`services/compact/`）

| 事件名 | 位置 |
|--------|------|
| `tengu_compact` | `compact.ts:650` |
| `tengu_compact_failed` | `compact.ts:470,498,508,1379` |
| `tengu_compact_ptl_retry` | `compact.ts:479,888` |
| `tengu_partial_compact` | `compact.ts:990` |
| `tengu_partial_compact_failed` | `compact.ts:880,901,910` |
| `tengu_compact_cache_sharing_success/fallback` | `compact.ts:1214,1235,1242` |
| `tengu_compact_streaming_retry` | `compact.ts:1364` |
| `tengu_cached_microcompact` | `microCompact.ts:346` |
| `tengu_time_based_microcompact` | `microCompact.ts:498` |
| `tengu_sm_compact_*` | `sessionMemoryCompact.ts`（6 个事件） |

### 会话/查询（`query.ts`, `setup.ts`）

| 事件名 | 位置 | 描述 |
|--------|------|------|
| `tengu_started` | `setup.ts:378` | 启动 |
| `tengu_exit` | `setup.ts:454` | 退出 |
| `tengu_query_error` | `query.ts:959` | 查询错误 |
| `tengu_auto_compact_succeeded` | `query.ts:478` | 自动压缩成功 |
| `tengu_orphaned_messages_tombstoned` | `query.ts:719` | 孤立消息标记 |
| `tengu_model_fallback_triggered` | `query.ts:932` | 模型降级 |
| `tengu_max_tokens_escalate` | `query.ts:1204` | 最大 token 升级 |
| `tengu_token_budget_completed` | `query.ts:1349` | token 预算完成 |
| `tengu_streaming_tool_execution_used/not_used` | `query.ts:1367,1373` | 流式工具执行 |
| `tengu_post_autocompact_turn` | `query.ts:1525` | 自动压缩后轮次 |
| `tengu_query_before_attachments/after_attachments` | `query.ts:1539,1652` | 附件前后 |

### 文件操作

| 事件名 | 位置 | 描述 |
|--------|------|------|
| `tengu_file_operation` | `utils/fileOperationAnalytics.ts:70` | 文件操作 |
| `tengu_session_file_read` | `tools/FileReadTool/FileReadTool.ts:1069` | 会话文件读取 |
| `tengu_file_read_limits_override` | `FileReadTool.ts:512` | 文件读取限制覆盖 |
| `tengu_file_read_dedup` | `FileReadTool.ts:559` | 文件读取去重 |
| `tengu_pdf_page_extraction` | `FileReadTool.ts:904,965,971` | PDF 页面提取 |
| `tengu_write_claudemd` | `FileEditTool.ts:529`, `FileWriteTool.ts:341` | 写入 CLAUDE.md |
| `tengu_edit_string_lengths` | `FileEditTool.ts:539` | 编辑字符串长度 |
| `tengu_tool_use_diff_computed` | `FileEditTool.ts:553`, `FileWriteTool.ts:352` | 工具 diff 计算 |
| `tengu_file_changed` | `utils/diff.ts:75` | 文件变更 |
| `tengu_file_history_*` | `utils/fileHistory.ts` | 文件历史（12 个事件） |
| `tengu_file_persistence_*` | `utils/filePersistence/filePersistence.ts` | 文件持久化（4 个事件） |
| `tengu_atomic_write_error` | `utils/file.ts:443` | 原子写入错误 |

### 插件/市场

| 事件名 | 位置 |
|--------|------|
| `tengu_plugin_installed` | `utils/plugins/pluginInstallationHelpers.ts:562` |
| `tengu_plugin_load_failed` | `utils/telemetry/pluginTelemetry.ts:277` |
| `tengu_plugin_enabled_for_session` | `pluginTelemetry.ts:199` |
| `tengu_plugin_remote_fetch` | `utils/plugins/officialMarketplaceGcs.ts:159`, `fetchTelemetry.ts:88` |
| `tengu_plugin_hint_detected` | `utils/plugins/hintRecommendation.ts:111` |
| `tengu_plugin_command_failed` | `services/plugins/pluginCliCommands.ts:86` |
| `tengu_plugin_installed/uninstalled/enabled/disabled/updated_cli` | `pluginCliCommands.ts` |
| `tengu_plugin_list/install/uninstall/enable/disable/update_command` | `cli/handlers/plugins.ts` |
| `tengu_marketplace_added/removed/updated/updated_all` | `cli/handlers/plugins.ts` |
| `tengu_marketplace_background_install` | `services/plugins/PluginInstallationManager.ts:128` |
| `tengu_official_marketplace_auto_install` | `utils/plugins/officialMarketplaceStartupCheck.ts`（8 处） |
| `tengu_plugins_loaded` | `hooks/useManagePlugins.ts:277` |
| `tengu_headless_plugin_install` | `utils/plugins/headlessPluginInstall.ts:172` |
| `tengu_sync_plugin_install_timeout` | `cli/print.ts:1900` |

### Skill

| 事件名 | 位置 |
|--------|------|
| `tengu_skill_loaded` | `utils/telemetry/skillLoadedEvent.ts:23` |
| `tengu_skill_tool_invocation` | `tools/SkillTool/SkillTool.ts:152,675,1029` |
| `tengu_skill_tool_slash_prefix` | `SkillTool.ts:368` |
| `tengu_skill_descriptions_truncated` | `tools/SkillTool/prompt.ts:126,150` |
| `tengu_skill_improvement_detected` | `utils/hooks/skillImprovement.ts:151` |
| `tengu_skill_improvement_survey` | `hooks/useSkillImprovementSurvey.ts:42,60` |
| `tengu_skill_file_changed` | `utils/skills/skillChangeDetector.ts:239` |
| `tengu_dynamic_skills_changed` | `skills/loadSkillsDir.ts:962,1044` |

### 代理/团队

| 事件名 | 位置 |
|--------|------|
| `tengu_agent_definition_generated` | `components/agents/generateAgent.ts:187` |
| `tengu_agent_tool_completed/terminated` | `tools/AgentTool/agentToolUtils.ts:322,646` |
| `tengu_agent_parse_error` | `tools/AgentTool/loadAgentsDir.ts:332` |
| `tengu_agent_stop_hook_*` | `utils/hooks/execAgentHook.ts`（4 个事件） |
| `tengu_agent_memory_loaded` | `utils/swarm/inProcessRunner.ts:949`, `utils/systemPrompt.ts:87` |
| `tengu_agent_name_set/color_set` | `utils/sessionStorage.ts:2832,2853` |
| `tengu_auto_mode_decision` | `agentToolUtils.ts:431` |
| `tengu_cache_eviction_hint` | `agentToolUtils.ts:340`, `commands/clear/conversation.ts:79`, `utils/gracefulShutdown.ts:493` |
| `tengu_team_created/deleted` | `tools/TeamCreateTool/TeamCreateTool.ts`, `tools/TeamDeleteTool/TeamDeleteTool.ts` |
| `tengu_coordinator_mode_switched` | `coordinator/coordinatorMode.ts:71` |
| `tengu_fork_agent_query` | `utils/forkedAgent.ts:656` |

### 记忆/会话存储

| 事件名 | 位置 |
|--------|------|
| `tengu_session_memory_loaded` | `services/SessionMemory/sessionMemoryUtils.ts:117` |
| `tengu_session_memory_file_read` | `services/SessionMemory/sessionMemory.ts:228` |
| `tengu_session_memory_gate_disabled` | `sessionMemory.ts:288` |
| `tengu_session_memory_extraction/init/manual_extraction` | `sessionMemory.ts` |
| `tengu_team_mem_sync_pull/push/started` | `services/teamMemorySync/index.ts` |
| `tengu_team_mem_entries_capped` | `index.ts:661` |
| `tengu_team_mem_secret_skipped` | `index.ts:935` |
| `tengu_team_mem_push_suppressed` | `services/teamMemorySync/watcher.ts:112` |
| `tengu_session_memory_accessed/transcript_accessed` | `utils/sessionFileAccessHooks.ts` |
| `tengu_memdir_*` | `utils/sessionFileAccessHooks.ts`, `memdir/memdir.ts` |
| `tengu_team_mem_*` | `utils/sessionFileAccessHooks.ts` |

### 安装/更新

| 事件名 | 位置 |
|--------|------|
| `tengu_update_check` | `cli/update.ts:31` |
| `tengu_version_check_success/failure` | `utils/nativeInstaller/download.ts` |
| `tengu_binary_download_attempt/success/failure` | `download.ts` |
| `tengu_binary_manifest_fetch_failure/platform_not_found` | `download.ts` |
| `tengu_version_lock_acquired/failed` | `utils/nativeInstaller/installer.ts` |
| `tengu_native_install_package/binary_success/failure` | `installer.ts` |
| `tengu_native_update_complete/skipped_*` | `installer.ts` |
| `tengu_native_staging/stale_locks/temp_files/version_cleanup` | `installer.ts` |
| `tengu_auto_updater_lock_contention` | `utils/autoUpdater.ts:464` |
| `tengu_auto_updater_windows_npm_in_wsl` | `autoUpdater.ts:477` |

### 迁移（`migrations/`）

- `tengu_migrate_mcp_approval_fields_success/error`
- `tengu_reset_pro_to_opus_default`
- `tengu_migrate_reset_auto_opt_in_for_default_offer`
- `tengu_migrate_autoupdates_to_settings/error`
- `tengu_sonnet45_to_46_migration`
- `tengu_opus_to_opus1m_migration`
- `tengu_legacy_opus_migration`
- `tengu_migrate_bypass_permissions_accepted`

### 其他

| 事件名 | 位置 | 描述 |
|--------|------|------|
| `tengu_auto_dream_fired/completed/failed` | `services/autoDream/autoDream.ts` | 自动 Dream |
| `tengu_grove_print_viewed` | `services/api/grove.ts:339` | Grove 打印查看 |
| `tengu_notification_method_used` | `services/notifier.ts:29` | 通知方式 |
| `tengu_tip_shown` | `services/tips/tipScheduler.ts:53` | 提示显示 |
| `tengu_speculation` | `services/PromptSuggestion/speculation.ts:133` | 推测 |
| `tengu_prompt_suggestion/init` | `services/PromptSuggestion/promptSuggestion.ts` | 提示建议 |
| `tengu_settings_sync_upload/download_*` | `services/settingsSync/index.ts` | 设置同步 |
| `tengu_claudeai_limits_status_changed` | `services/claudeAiLimits.ts:191` | claude.ai 限制变更 |
| `tengu_internal_logging_record_permission_context` | `services/internalLogging.ts:79` | 内部日志权限 |
| `tengu_conversation_forked` | `commands/branch/branch.ts:254` | 对话分叉 |
| `tengu_editor_mode_changed` | `commands/vim/vim.ts:24` | 编辑器模式变更 |
| `tengu_install_slack_app_clicked` | `commands/install-slack-app/install-slack-app.ts:9` | 安装 Slack 应用 |
| `tengu_review_*` | `commands/review/reviewRemote.ts` | Review（10 个事件） |
| `tengu_setup_github_actions_*` | `commands/install-github-app/setupGitHubActions.ts` | 设置 GHA |
| `tengu_worktree_created/kept/removed/detection` | `tools/EnterWorktreeTool`, `ExitWorktreeTool`, `utils/getWorktreePaths.ts` | Worktree 操作 |
| `tengu_git_operation` | `tools/shared/gitOperationTracking.ts` | Git 操作 |
| `tengu_config_tool_changed` | `tools/ConfigTool/ConfigTool.ts` | 配置工具变更 |
| `tengu_tool_search_outcome/mode_decision` | `tools/ToolSearchTool`, `utils/toolSearch.ts` | 工具搜索 |
| `tengu_deferred_tools_pool_change` | `utils/toolSearch.ts:685` | 延迟工具池变更 |
| `tengu_web_fetch_host` | `tools/WebFetchTool/utils.ts:401` | Web 抓取主机 |
| `tengu_brief_send` | `tools/BriefTool/BriefTool.ts:188` | Brief 发送 |
| `tengu_brief_mode_toggled` | `commands/brief.ts:70,94` | Brief 模式切换 |
| `tengu_voice_toggled/recording_started/completed/silent_drop_replay/stream_early_retry` | `commands/voice`, `hooks/useVoice.ts` | 语音相关 |
| `tengu_deep_link_registered` | `utils/deepLink/registerProtocol.ts:330` | 深度链接注册 |
| `tengu_custom_keybindings_loaded` | `keybindings/loadUserBindings.ts:87` | 自定义键绑定 |
| `tengu_keybinding_fallback_used` | `keybindings/useShortcutDisplay.ts:45`, `shortcutFormat.ts:49` | 键绑定回退 |
| `tengu_unary_event` | `utils/unaryLogging.ts:24` | 一元事件 |
| `tengu_node_warning` | `utils/warningHandler.ts:97` | Node 警告 |
| `tengu_tree_sitter_*` | `utils/bash/parser.ts`, `tools/BashTool/bashPermissions.ts` | Tree-sitter |
| `tengu_bash_security_check_triggered` | `tools/BashTool/bashSecurity.ts`（40+ 处） | Bash 安全检查 |
| `tengu_bash_ast_too_complex` | `bashPermissions.ts:1752` | Bash AST 过于复杂 |
| `tengu_bash_tool_reset_to_original_dir` | `tools/BashTool/utils.ts:187` | Bash 重置目录 |
| `tengu_shell_set_cwd` | `utils/Shell.ts:412,467` | Shell 设置 CWD |
| `tengu_shell_snapshot_failed/error/unknown_error` | `utils/bash/ShellSnapshot.ts` | Shell 快照错误 |
| `tengu_ripgrep_eagain_retry/availability` | `utils/ripgrep.ts` | Ripgrep |
| `tengu_file_suggestions_*` | `hooks/fileSuggestions.ts` | 文件建议 |
| `tengu_ext_will_show_diff/accepted/rejected` | `hooks/useDiffInIDE.ts` | IDE diff |
| `tengu_ext_installed/install_error` | `utils/ide.ts` | IDE 扩展安装 |
| `tengu_image_resize_failed/fallback/compress_failed` | `utils/imageResizer.ts` | 图片调整 |
| `tengu_image_api_validation_failed` | `utils/imageValidation.ts` | 图片验证 |
| `tengu_pasted_image_resize_attempt` | `utils/processUserInput/processUserInput.ts` | 粘贴图片调整 |
| `tengu_paste_text` | `utils/handlePromptSubmit.ts:225` | 粘贴文本 |
| `tengu_immediate_command_executed` | `handlePromptSubmit.ts:253` | 立即命令执行 |
| `tengu_input_prompt` | `utils/processUserInput/processTextPrompt.ts:61` | 输入提示 |
| `tengu_ultraplan_keyword` | `processUserInput.ts:478` | Ultraplan 关键词 |
| `tengu_subagent_at_mention` | `processUserInput.ts:569` | 子代理 @提及 |
| `tengu_attachments` | `utils/attachments.ts:2961` | 附件 |
| `tengu_attachment_compute_duration` | `attachments.ts` | 附件计算耗时 |
| `tengu_ultrathink` | `attachments.ts:1450` | Ultrathink |
| `tengu_at_mention_*` | `attachments.ts`（8 个事件） | @提及相关 |
| `tengu_watched_file_compression_failed` | `attachments.ts` | 监视文件压缩失败 |
| `tengu_memdir_prefetch_collected` | `attachments.ts` | Memdir 预取 |
| `tengu_pdf_reference_attachment` | `attachments.ts` | PDF 引用附件 |
| `tengu_attachment_file_too_large` | `attachments.ts` | 附件过大 |
| `tengu_binary_content_persisted` | `utils/mcpOutputStorage.ts:166` | 二进制内容持久化 |
| `tengu_tool_result_persisted/empty_result` | `utils/toolResultStorage.ts` | 工具结果持久化 |
| `tengu_tool_result_persisted_message_budget` | `toolResultStorage.ts` | 工具结果消息预算 |
| `tengu_message_level_tool_result_budget_enforced` | `toolResultStorage.ts` | 消息级工具结果预算 |
| `tengu_tool_input_json_parse_fail` | `utils/messages.ts:2683` | 工具输入 JSON 解析失败 |
| `tengu_model_whitespace_response` | `messages.ts:2723` | 模型空白响应 |
| `tengu_filtered_trailing_thinking_block` | `messages.ts:4806` | 过滤尾部思考块 |
| `tengu_filtered_whitespace_only_assistant` | `messages.ts:4893` | 过滤空白助手消息 |
| `tengu_fixed_empty_assistant_content` | `messages.ts:4956` | 修复空助手内容 |
| `tengu_filtered_orphaned_thinking_message` | `messages.ts:5047` | 过滤孤立思考消息 |
| `tengu_tool_result_pairing_repaired` | `messages.ts:5445` | 工具结果配对修复 |
| `tengu_unknown_model_cost` | `utils/modelCost.ts:167` | 未知模型成本 |
| `tengu_fast_mode_fallback_triggered/overage_rejected` | `utils/fastMode.ts` | 快速模式降级 |
| `tengu_org_penguin_mode_fetch_failed` | `fastMode.ts:524` | 组织 Penguin 模式获取失败 |
| `tengu_heap_dump` | `utils/heapDumpService.ts` | 堆转储 |
| `tengu_headless_profiler_*` | `utils/headlessProfiler.ts` | 无头分析器 |
| `tengu_startup_profiler_*` | `utils/startupProfiler.ts` | 启动分析器 |
| `tengu_scheduled_task_missed/fire/expired` | `utils/cronScheduler.ts` | 定时任务 |
| `tengu_run_hook/repl_hook_finished` | `utils/hooks.ts` | Hook 运行 |
| `tengu_pre_stop_hooks_cancelled` | `query/stopHooks.ts` | 前置停止 hook 取消 |
| `tengu_stop_hook_error` | `stopHooks.ts` | 停止 hook 错误 |
| `tengu_claude_md_permission_error` | `utils/claudemd.ts` | CLAUDE.md 权限错误 |
| `tengu_claude_rules_md_permission_error` | `claudemd.ts` | claude_rules.md 权限错误 |
| `tengu_claudemd__initial_load` | `claudemd.ts` | CLAUDE.md 初始加载 |
| `tengu_dir_search` | `utils/markdownConfigLoader.ts` | 目录搜索 |
| `tengu_config_auth_loss_prevented` | `utils/config.ts`（3 处） | 配置认证丢失防止 |
| `tengu_config_cache_stats` | `config.ts:892` | 配置缓存统计 |
| `tengu_config_lock_contention` | `config.ts:1183` | 配置锁争用 |
| `tengu_config_stale_write` | `config.ts:1197` | 配置过期写入 |
| `tengu_config_parse_error` | `config.ts:1495` | 配置解析错误 |
| `tengu_npm_cache_cleanup` | `utils/cleanup.ts` | NPM 缓存清理 |
| `tengu_worktree_cleanup` | `cleanup.ts` | Worktree 清理 |
| `tengu_session_persistence_failed` | `utils/sessionStorage.ts` | 会话持久化失败 |
| `tengu_relink_walk_broken` | `sessionStorage.ts` | 重链接遍历损坏 |
| `tengu_snip_resume_filtered` | `sessionStorage.ts` | 截断恢复过滤 |
| `tengu_chain_parent_cycle` | `sessionStorage.ts` | 链父循环 |
| `tengu_chain_parallel_tr_recovered` | `sessionStorage.ts` | 链并行 TR 恢复 |
| `tengu_resume_consistency_delta` | `sessionStorage.ts` | 恢复一致性增量 |
| `tengu_session_forked_branches_fetched` | `sessionStorage.ts` | 会话分叉分支获取 |
| `tengu_session_renamed/tagged/linked_to_pr` | `sessionStorage.ts` | 会话重命名/标记/关联 PR |
| `tengu_transcript_parent_cycle` | `sessionStorage.ts` | 转录父循环 |
| `tengu_transcript_view_enter/exit` | `state/teammateViewHelpers.ts` | 转录视图进入/退出 |
| `tengu_continue_print/teleport_print/resume_print` | `cli/print.ts` | 继续/传送/恢复打印 |
| `tengu_mcp_channel_enable` | `cli/print.ts` | MCP 通道启用 |
| `tengu_ws_transport_reconnected/closed/reconnecting` | `cli/transports/WebSocketTransport.ts` | WebSocket 传输 |
| `tengu_cancel` | `hooks/useCancelRequest.ts`, `utils/handlePromptSubmit.ts` | 取消 |
| `tengu_exit_plan_mode_called_outside_plan` | `tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` | 计划模式外退出 |
| `tengu_advisor_tool_token_usage` | `cost-tracker.ts` | Advisor 工具 token 使用 |
| `tengu_auto_mem_tool_denied` | `services/extractMemories/extractMemories.ts` | 自动记忆工具拒绝 |
| `tengu_extract_memories_*` | `extractMemories.ts`（5 个事件） | 提取记忆 |
| `tengu_ide_logging` | `hooks/useIdeLogging.ts` | IDE 日志 |
| `tengu_claude_in_chrome_mcp_server_*` | `utils/claudeInChrome/mcpServer.ts` | Chrome MCP 服务器 |
| `tengu_apiKeyHelper_missing_trust*` | `utils/auth.ts` | API Key Helper 缺少信任 |
| `tengu_awsAuthRefresh_missing_trust` | `auth.ts` | AWS 认证刷新缺少信任 |
| `tengu_awsCredentialExport_missing_trust` | `auth.ts` | AWS 凭证导出缺少信任 |
| `tengu_gcpAuthRefresh_missing_trust` | `auth.ts` | GCP 认证刷新缺少信任 |
| `tengu_api_key_saved_to_keychain/config` | `auth.ts` | API Key 保存 |
| `tengu_api_key_keychain_error` | `auth.ts` | API Key Keychain 错误 |
| `tengu_oauth_tokens_not_claude_ai/inference_only` | `auth.ts` | OAuth token 非 claude.ai |
| `tengu_shell_prefix_*` | `utils/shell/prefix.ts`（6 个事件） | Shell 前缀 |
| `tengu_plugin_identifier_*` | `utils/plugins/pluginIdentifier.ts` | 插件标识符 |

---

## 事件上报目的地关联

| 目的地 | 条件 | 事件范围 | PII 处理 |
|--------|------|----------|----------|
| **Datadog** | 1P 用户 + GrowthBook gate + 白名单 | 44 个白名单事件 | `_PROTO_*` 移除，MCP 名归一化，模型名脱敏，用户分桶 |
| **1P Event Logging** | 所有用户（非 test/3P/telemetry-disabled） | 所有 `logEvent` 事件 | 完整 PII，`_PROTO_*` 映射到特权列 |
| **OTel** | 环境变量启用 + beta feature gate | 独立事件管道 | prompt 默认 REDACTED |
| **GrowthBook Experiment** | 所有用户 | 实验分配事件 | 完整 `user_attributes` |

## 数据流图

```typescript
logEvent(eventName, metadata)
  │
  ├─→ sink.ts logEventImpl()
  │     ├─→ shouldSampleEvent() — GrowthBook 采样配置
  │     ├─→ Datadog (if gate + whitelist)
  │     │     └─→ stripProtoFields(metadata) → trackDatadogEvent()
  │     └─→ 1P Event Logging
  │           └─→ logEventTo1P(eventName, metadata)
  │                 └─→ getEventMetadata() + getCoreUserData()
  │                 └─→ OTel LoggerProvider.emit()
  │                       └─→ FirstPartyEventLoggingExporter.export()
  │                             └─→ to1PEventFormat() → strip _PROTO_* → proto toJSON()
  │                             └─→ POST /api/event_logging/batch
  │
  └─→ logOTelEvent(eventName, metadata) [独立管道]
        └─→ OTel EventLogger.emit()
              └─→ 客户配置的 OTLP exporter
```

---

## 分析总结

1. **事件量极大**: 739 个 `logEvent` 调用点分布在 181 个文件中，覆盖 API、工具、权限、OAuth、MCP、Bridge、Compact、插件、Skill、代理、文件操作等几乎所有功能模块。

2. **三级遥测隔离良好**: Datadog（白名单+脱敏）、1P（完整数据+特权列）、OTel（独立管道）各有明确的职责和数据范围。

3. **PII 保护机制成熟**:
   - `_PROTO_*` 前缀机制确保敏感数据仅进入特权 BQ 列
   - MCP 工具名自动脱敏
   - 用户 ID 分桶（`SHA-256 % 30`）
   - 工具输入截断和深度限制
   - 类型系统强制开发者声明已验证数据安全性

4. **元数据收集全面**: 环境信息（平台、架构、OS、终端、包管理器、运行时、CI、GHA、WSL、Linux 发行版、VCS）、进程指标（内存、CPU）、用户信息（设备 ID、会话 ID、邮箱、组织、订阅类型）、代理信息（ID、类型、团队名）。

5. **1P 事件可靠性高**: 批处理+磁盘持久化+二次退避重试+认证回退，确保事件不丢失。
