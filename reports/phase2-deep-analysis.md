# Claude Code 源码安全审计报告 - 第二阶段

> 审计日期：2026-04-01
> 审计范围：8 个安全/风控子系统的深度分析
> 前置依赖：第一阶段审计报告（2026-03-31）

---

## 执行摘要

第二阶段审计对 Claude Code 的 8 个核心子系统进行了深度逆向分析，涵盖 Feature Flags、反蒸馏机制、遥测事件、构建时门控、模型系统、认证流程、计费系统和错误处理。

**核心发现**：

1. **Feature Flags 规模远超预期**：82 个 GrowthBook 运行时 flag + 85 个构建时 `feature()` flag，形成双层控制系统
2. **反蒸馏机制设计精巧**：客户端仅发送 opt-in 信号，fake tool 注入和检测完全在服务端，无法通过逆向工程绕过
3. **遥测覆盖面极广**：739 个 `logEvent` 调用点分布在 181 个文件中，30+ 元数据字段，三级遥测架构（Datadog/1P/OTel）
4. **构建时门控几乎不可绕过**：Bun 编译时 DCE 将员工专属代码从外部构建中完全移除，运行时环境变量无效
5. **计费系统复杂度高**：6 个价格层级、13 种 OverageDisabledReason、Fast Mode 6 倍加价
6. **认证体系健壮**：OAuth PKCE + 跨进程锁 + 401 自动恢复 + 6 种认证源

---

## 一、GrowthBook Feature Flags 全量清单

### 1.1 统计概览

| 指标 | 数值 |
|------|------|
| 总 Flag 数量 | 82 |
| 通用 Flag | 72 |
| 员工专属 (ant-only) Flag | 10 |
| Boolean Gate | ~60 |
| Dynamic Config (JSON) | ~20 |
| 刷新间隔（外部用户） | 6 小时 |
| 刷新间隔（员工） | 20 分钟 |

### 1.2 按功能域分类

| 域 | Flag 数量 | 代表性 Flag |
|----|-----------|-------------|
| Bridge/远程 | 12 | `tengu_ccr_bridge`, `tengu_bridge_repl_v2`, `tengu_cobalt_harbor` |
| 分析/遥测 | 5 | `tengu_frond_boric`, `tengu_log_datadog_events`, `tengu_event_sampling_config` |
| MCP/Channel | 5 | `tengu_harbor`, `tengu_harbor_ledger`, `tengu_harbor_permissions` |
| 工具系统 | 10 | `tengu_tool_pear`, `tengu_fgts`, `tengu_sandbox_disabled_commands` |
| Agent/多代理 | 6 | `tengu_amber_stoat`, `tengu_hive_evidence`, `tengu_auto_background_agents` |
| 压缩/记忆 | 8 | `tengu_session_memory`, `tengu_sm_compact`, `tengu_compact_cache_prefix` |
| API/模型 | 6 | `tengu_ant_model_override`, `tengu_streaming_tool_execution2` |
| UI/交互 | 8 | `tengu_terminal_panel`, `tengu_terminal_sidebar`, `tengu_willow_mode` |
| 安全/权限 | 4 | `tengu_sessions_elevated_auth_enforcement`, `tengu_destructive_command_warning` |
| 设置/同步 | 3 | `tengu_enable_settings_sync_push`, `tengu_strap_foyer` |
| 定时任务 | 3 | `tengu_kairos_cron`, `tengu_kairos_cron_durable`, `tengu_kairos_cron_config` |
| 实验/A-B测试 | 3 | `tengu_tide_elm`, `tengu_tern_alloy`, `tengu_timber_lark` |
| 其他 | 9 | `tengu_lodestone_enabled`, `tengu_collage_kaleidoscope` |

### 1.3 员工专属 Flag

| Flag | 用途 |
|------|------|
| `tengu_ant_model_override` | 员工模型覆盖配置（内部代号模型） |
| `tengu_explore_agent` | Explore Agent 模型选择 |
| `tengu_kairos_cron` | 定时任务功能 |
| `tengu_kairos_cron_durable` | 持久化定时任务 |
| `tengu_kairos_cron_config` | 定时任务抖动配置 |
| `tengu_scratch` | Scratch Pad（协调器模式） |
| `tengu_thinkback` | Thinkback 命令 |
| `tengu_bridge_system_init` | Bridge 系统初始化 |
| `tengu_cobalt_harbor` | CCR 自动连接 |
| `tengu_ccr_mirror` | CCR 镜像功能 |

### 1.4 用户属性（Flag 评估使用）

| 属性名 | 类型 | 说明 |
|--------|------|------|
| id / deviceID | string | 设备 ID（GrowthBook 哈希分配） |
| sessionId | string | 当前会话 ID |
| platform | string | 操作系统平台 |
| apiBaseUrlHost | string? | API 基础 URL 主机名 |
| organizationUUID | string? | 组织 UUID |
| accountUUID | string? | 账户 UUID |
| userType | string? | 用户类型（'ant' = 员工） |
| subscriptionType | string? | 订阅类型（pro/max/enterprise） |
| rateLimitTier | string? | 速率限制层级 |
| email | string? | 用户邮箱 |
| appVersion | string? | 应用版本号 |
| github | object? | GitHub Actions 元数据 |

### 1.5 关键安全相关 Flag

| Flag | 安全意义 |
|------|----------|
| `tengu_sessions_elevated_auth_enforcement` | 控制受信任设备检查的强制执行 |
| `tengu_destructive_command_warning` | 危险命令（rm -rf 等）警告 |
| `tengu_sandbox_disabled_commands` | 沙箱中禁用的命令列表（远程可更新） |
| `tengu_frond_boric` | 分析 sink 的 killswitch（可远程关闭遥测） |
| `tengu_event_sampling_config` | 事件采样率（0-1），可远程控制数据收集量 |
| `tengu_max_version_config` | 自动更新版本限制（kill switch） |
| `tengu_attribution_header` | API 请求归因头开关 |

---

## 二、Anti-distillation 反蒸馏机制

### 2.1 架构概述

Claude Code 的反蒸馏机制采用**客户端-服务端分离**设计：

- **客户端角色**：仅发送 opt-in 信号 `anti_distillation: ['fake_tools']`
- **服务端角色**：注入 fake tool 定义并检测模型是否调用它们
- **设计哲学**：检测逻辑完全在服务端，客户端无法被逆向工程绕过

### 2.2 触发条件（四重门控）

注入 `anti_distillation: ['fake_tools']` 需要同时满足：

1. `feature('ANTI_DISTILLATION_CC') === true`（构建时 feature flag）
2. `process.env.CLAUDE_CODE_ENTRYPOINT === 'cli'`（仅 CLI 入口）
3. `shouldIncludeFirstPartyOnlyBetas() === true`（仅 firstParty/foundry 提供商）
4. `getFeatureValue_CACHED_MAY_BE_STALE('tengu_anti_distill_fake_tool_injection', false) === true`（GrowthBook 运行时 flag）

### 2.3 注入方式

`getExtraBodyParams()` 返回值通过展开运算符注入到 API 请求体：
- `services/api/claude.ts:1723`（主请求构建）
- `services/api/claude.ts:562`（API key 验证请求）
- `services/tokenEstimation.ts:309`（token 估算）

### 2.4 关键发现：客户端不存在 fake tool 定义

在源码逆向中，**未找到 `fakeToolDefinition` 函数或变量**。fake tool 的具体定义在服务端，客户端仅发送 opt-in 信号。

### 2.5 辅助反蒸馏机制

| 机制 | 文件 | 说明 |
|------|------|------|
| Streamlined Transform | `utils/streamlinedTransform.ts` | "distillation-resistant" 输出格式，SDK 输出中汇总 tool 调用（仅保留计数），省略 thinking 内容 |
| Connector Text Summarization | `utils/betas.ts:279-298` | API 在 tool 调用间缓冲 assistant 文本并生成摘要（仅 ant 用户） |

### 2.6 对不同用户的影响

| 用户类型 | 是否受影响 | 原因 |
|----------|-----------|------|
| 第一方用户 (firstParty/foundry) | 受影响 | 四重门控全部可能通过 |
| Bedrock 用户 | 不受影响 | `shouldIncludeFirstPartyOnlyBetas()` 返回 false |
| 第三方代理/套壳 | 不受影响 | 信号仅在 firstParty/foundry 渠道发送 |
| SDK 用户 | 不受影响 | `CLAUDE_CODE_ENTRYPOINT !== 'cli'` |

---

## 三、遥测事件字段映射

### 3.1 三级遥测架构

| 目的地 | 条件 | 事件范围 | PII 处理 |
|--------|------|----------|----------|
| Datadog | 1P 用户 + GrowthBook gate + 白名单 | 44 个白名单事件 | `_PROTO_*` 移除，MCP 名归一化，模型名脱敏，用户分桶 |
| 1P Event Logging | 所有用户（非 test/3P/telemetry-disabled） | 所有 logEvent 事件 | 完整 PII，`_PROTO_*` 映射到特权列 |
| OTel | 环境变量启用 + beta feature gate | 独立事件管道 | prompt 默认 REDACTED |

### 3.2 事件规模

| 指标 | 数值 |
|------|------|
| logEvent 调用点 | 739 处 |
| 分布文件数 | 181 个 |
| Datadog 白名单事件 | 44 个 |
| Protobuf 事件类型 | 3 个 |
| 元数据字段 | 30+ |

### 3.3 Protobuf 事件类型

| 类型 | 用途 |
|------|------|
| `ClaudeCodeInternalEvent` | 主事件结构，所有 logEvent 最终封装为此格式 |
| `GrowthbookExperimentEvent` | A/B 实验分配事件 |
| `PublicApiAuth` | 认证上下文（嵌入主事件） |

### 3.4 核心元数据字段

**EventMetadata（所有事件共享）**：

| 字段 | 类型 | PII |
|------|------|-----|
| model | string | 否 |
| sessionId | string | 是 |
| userType | string | 否 |
| betas | string | 否 |
| envContext | EnvContext | 部分 |
| entrypoint | string | 否 |
| processMetrics | ProcessMetrics | 否 |
| subscriptionType | string | 是 |
| rh（仓库 URL 哈希） | string | 低（SHA-256 前 16 字符） |
| agentId | string | 是 |
| parentSessionId | string | 是 |
| teamName | string | 是 |

**EnvContext（环境上下文）**：platform, arch, nodeVersion, terminal, packageManagers, runtimes, isCi, isClaubbit, isClaudeCodeRemote, isGithubAction, version, buildTime, deploymentEnvironment, wslVersion, linuxDistroId, vcs 等 30+ 字段。

**ProcessMetrics**：uptime, rss, heapTotal, heapUsed, external, arrayBuffers, cpuUsage, cpuPercent。

### 3.5 PII 保护机制

| 机制 | 说明 |
|------|------|
| `_PROTO_*` 前缀 | 敏感数据（skill_name, plugin_name, marketplace_name）仅进入特权 BQ 列 |
| MCP 工具名脱敏 | `mcp__*` 替换为 'mcp_tool' |
| 用户分桶 | SHA-256(userId) % 30 |
| 工具输入截断 | 字符串 512→128 字符，JSON 最大 4KB，深度 2 层 |
| 模型名归一化 | 外部用户模型名替换为 canonical name 或 'other' |
| 版本截断 | dev 版本去除 timestamp 和 sha |
| OTel prompt 保护 | 默认 REDACTED，需 `OTEL_LOG_USER_PROMPTS=1` |

### 3.6 高 PII 字段清单

| 字段 | 保护措施 |
|------|----------|
| email | 仅 1P 可见 |
| account_uuid / organization_uuid / account_id | 仅 1P 可见 |
| device_id | Datadog 中分桶处理 |
| skill_name / plugin_name / marketplace_name | `_PROTO_` 保护，仅 1P |
| team_name | 仅 1P 可见 |
| github_actions_metadata | 仅 1P 可见 |
| rh (repo hash) | SHA-256 哈希，仅 1P |

### 3.7 1P 事件可靠性

- 批处理：默认 10s 间隔或 200 条/批
- 失败重试：二次退避（base × attempts²），最多 8 次
- 磁盘持久化：失败事件写入 `~/.claude/telemetry/1p_failed_events.*`
- 认证回退：OAuth token 或无认证

---

## 四、构建时门控机制

### 4.1 三层门控体系

| 层级 | 机制 | 绕过难度 | 说明 |
|------|------|----------|------|
| `feature()` | Bun 编译时 DCE | 极高 | 未启用的代码在构建时被完全移除 |
| `MACRO.*` | Bun `--define` 注入 | 极高 | 运行时常量，无法修改 |
| `USER_TYPE === 'ant'` | Bun `--define` + DCE | 极高 | 编译时常量，运行时设置环境变量无效 |

### 4.2 feature() 调用统计

| 指标 | 数值 |
|------|------|
| 总引用数 | 960 处 |
| 分布文件数 | 212 个 |
| 唯一 feature flag | 85 个 |
| 员工专属 flag | ~80 个 |
| 公开 flag | ~5 个 |

### 4.3 公开 Feature Flag（仅 5 个）

| Flag | 功能 |
|------|------|
| `AUTO_THEME` | 自动主题切换（跟随系统） |
| `IS_LIBC_GLIBC` | glibc 检测（平台相关） |
| `IS_LIBC_MUSL` | musl 检测（平台相关） |

其余 82 个 flag 均为员工专属，在外部构建中被 DCE 移除。

### 4.4 MACRO 属性

| 属性 | 用途 |
|------|------|
| `MACRO.VERSION` | 版本号字符串 |
| `MACRO.BUILD_TIME` | 构建时间戳 |
| `MACRO.PACKAGE_URL` | npm 包 URL |
| `MACRO.NATIVE_PACKAGE_URL` | 原生安装包 URL |
| `MACRO.FEEDBACK_CHANNEL` | 反馈渠道（如 Slack channel） |
| `MACRO.ISSUES_EXPLAINER` | 问题说明链接 |
| `MACRO.VERSION_CHANGELOG` | 版本更新日志 |

### 4.5 USER_TYPE === 'ant' 门控关键位置

| 功能 | 位置 | 说明 |
|------|------|------|
| 模型能力查询 | `utils/model/modelCapabilities.ts:47` | 外部用户无法获取模型详细能力 |
| Thinking Output 追踪 | `services/api/logging.ts:746` | 外部构建不记录 thinking 内容 |
| Prompt Dump | `services/api/dumpPrompts.ts:49` | 缓存 API 请求用于调试（ant only） |
| Staging URL | `utils/model/providers.ts:33` | 员工可连接 staging 环境 |
| GrowthBook 覆盖 | `services/analytics/growthbook.ts:173` | 员工可通过环境变量覆盖 flag |
| 内部模型代号 | `utils/model/model.ts:180` | 外部构建中代号被 DCE 移除 |
| Fault Injection | `bridge/replBridge.ts:330` | 员工构建可注入故障测试 |
| 内部 Beta Header | `constants/betas.ts:30` | 员工发送 `cli-internal` beta header |
| Undercover 模式 | `utils/undercover.ts` | 模拟外部用户体验（dogfooding） |

### 4.6 员工专属功能完整列表（20 项）

模型能力查询、Prompt Dump、Staging 环境访问、内部模型代号、Fault Injection、Mock Rate Limits、GrowthBook 环境变量覆盖、内部 Beta Header、Undercover 模式、Thinking Output 追踪、内部命令集（/tag, /version, /files, /bridge-kick, /thinkback-play）、内部 Skills（remember, verify, loremIpsum, stuck, debug, skillify）、Kairos 会话管理、Coordinator 协调者模式、Voice Mode、Buddy/Companion 助手、Ultraplan、Computer Use MCP、Background Sessions、Bridge/Remote Control。

### 4.7 核心结论

**Claude Code 的门控机制是编译时的，不是运行时的。** 所有员工专属功能在外部构建中通过 dead code elimination 被完全移除。运行时设置 `USER_TYPE=ant` 环境变量无效，因为代码中的 `process.env.USER_TYPE` 已被替换为字面量字符串。唯一绕过方式是从源码重新构建并启用所有 feature flags。

---

## 五、模型系统完整映射

### 5.1 模型家族树（3 个家族，11 个模型）

**Opus 家族**（最强推理）：

| 内部 Key | firstParty ID | 当前默认 |
|----------|--------------|----------|
| opus46 | claude-opus-4-6 | ✅ 所有平台默认 |
| opus45 | claude-opus-4-5-20251101 | |
| opus41 | claude-opus-4-1-20250805 | |
| opus40 | claude-opus-4-20250514 | |

**Sonnet 家族**（平衡性能）：

| 内部 Key | firstParty ID | 当前默认 |
|----------|--------------|----------|
| sonnet46 | claude-sonnet-4-6 | ✅ 1P 默认 |
| sonnet45 | claude-sonnet-4-5-20250929 | ✅ 3P 默认 |
| sonnet40 | claude-sonnet-4-20250514 | |
| sonnet37 | claude-3-7-sonnet-20250219 | |
| sonnet35 | claude-3-5-sonnet-20241022 | |

**Haiku 家族**（快速响应）：

| 内部 Key | firstParty ID | 当前默认 |
|----------|--------------|----------|
| haiku45 | claude-haiku-4-5-20251001 | ✅ 所有平台默认 |
| haiku35 | claude-3-5-haiku-20241022 | |

### 5.2 别名系统

| 别名 | 解析为 | 说明 |
|------|--------|------|
| `sonnet` | sonnet46 (1P) / sonnet45 (3P) | 平衡模型 |
| `opus` | opus46 | 最强推理 |
| `haiku` | haiku45 | 快速响应 |
| `best` | opus46 | 最强模型 |
| `opusplan` | plan 模式用 Opus，否则用 Sonnet | 智能切换 |
| `sonnet[1m]` | sonnet46 + 1M 上下文 | 扩展上下文 |
| `opus[1m]` | opus46 + 1M 上下文 | 扩展上下文 |

### 5.3 默认模型选择策略

| 用户类型 | 默认模型 | 1M 上下文 |
|---------|---------|----------|
| Ant（内部） | opus46[1m] | 是 |
| Max 订阅 | opus46 | 条件启用 |
| Team Premium | opus46 | 条件启用 |
| Pro / Enterprise / Team Standard | sonnet46 (1P) / sonnet45 (3P) | 否 |

### 5.4 降级链

**3P 降级建议**（模型不可用时）：
- opus-4-6 → opus41
- sonnet-4-6 → sonnet45
- sonnet-4-5 → sonnet40

**Legacy Opus 重映射**（firstParty 自动升级）：
- claude-opus-4-20250514 → opus46
- claude-opus-4-1-20250805 → opus46
- claude-opus-4-0 → opus46

### 5.5 上下文窗口

| 条件 | 上下文窗口 |
|------|-----------|
| 默认 | 200,000 tokens |
| 带 `[1m]` 后缀 | 1,000,000 tokens |
| 支持 1M 的模型 | sonnet40+, opus46 |

### 5.6 最大输出 Token

| 模型 | 默认 max_tokens | 上限 |
|------|----------------|------|
| opus-4-6 | 64,000 | 128,000 |
| sonnet-4-6 | 32,000 | 128,000 |
| opus-4-5, sonnet-4-*, haiku-4-* | 32,000 | 64,000 |
| opus-4-1, opus-4 | 32,000 | 32,000 |

### 5.7 废弃模型

| 模型 | firstParty 退役日 | Bedrock 退役日 |
|------|------------------|---------------|
| Claude 3 Opus | 2026-01-05 | 2026-01-15 |
| Claude 3.7 Sonnet | 2026-02-19 | 2026-04-28 |
| Claude 3.5 Haiku | 2026-02-19 | 未废弃 |

### 5.8 提供商系统

| 提供商 | 环境变量触发 | 模型 ID 格式 |
|--------|------------|-------------|
| firstParty | （默认） | `claude-opus-4-6` |
| bedrock | `CLAUDE_CODE_USE_BEDROCK=1` | `us.anthropic.claude-opus-4-6-v1` |
| vertex | `CLAUDE_CODE_USE_VERTEX=1` | `claude-opus-4-6` |
| foundry | `CLAUDE_CODE_USE_FOUNDRY=1` | `claude-opus-4-6` |

---

## 六、认证与 Session 追踪

### 6.1 OAuth Token 生命周期

**获取**：OAuth 2.0 Authorization Code Flow with PKCE (S256)
- 构建授权 URL → 本地 localhost 回调服务器 → Token 交换
- CSRF 防护：state 参数验证

**存储**：
- macOS：Keychain（`security find-generic-password`）
- Linux：`~/.claude/.credentials.json`
- 辅助：`~/.claude.json`（账户信息）

**刷新**：
- 过期判定：当前时间 + 5 分钟缓冲 >= expiresAt
- 401 错误时强制刷新
- Scope 扩展：刷新时可获得新 scope，无需重新登录

### 6.2 多源认证体系（6 种认证源）

| 优先级 | 来源 | 说明 |
|--------|------|------|
| 1 | `ANTHROPIC_AUTH_TOKEN` | 环境变量 |
| 2 | `CLAUDE_CODE_OAUTH_TOKEN` | 环境变量 OAuth token |
| 3 | `CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR` | 文件描述符 |
| 4 | `apiKeyHelper` | 外部密钥获取脚本（SWR 缓存，5 分钟 TTL） |
| 5 | claude.ai OAuth | Secure Storage |
| 6 | macOS Keychain / Config | `/login` 管理的 API Key |

### 6.3 跨进程 Token 刷新锁

```
checkAndRefreshOAuthTokenIfNeeded()
  ├─ 1. 检查 ~/.claude/.credentials.json mtime（跨进程缓存失效）
  ├─ 2. 检查 token 是否过期
  ├─ 3. 异步重新读取 token（另一个进程可能已刷新）
  ├─ 4. 获取 lockfile 锁（最多 5 次重试）
  ├─ 5. 获取锁后 double-check
  ├─ 6. 执行刷新
  ├─ 7. 保存到 Secure Storage
  └─ 8. 释放锁
```

**去重机制**：
- 进程内：`pendingRefreshCheck` Promise 共享
- 跨进程：lockfile + double-check
- 401 去重：`pending401Handlers` Map（同一 failedAccessToken 共享处理）

### 6.4 401 自动恢复流程

```
handleOAuth401Error(failedAccessToken)
  ├─ 去重: pending401Handlers Map
  ├─ clearOAuthTokenCache()
  ├─ 异步重新读取 token
  ├─ 比较 token:
  │   ├─ 不同 → 另一个进程已刷新 → return true
  │   └─ 相同 → 强制刷新
  └─ 获取跨进程锁 → 刷新 → 保存
```

### 6.5 Session Ingress

**端点**：
- v1: `/v1/session_ingress/session/{sessionId}`
- v2 (CCR): `/v1/code/sessions/{sessionId}/teleport-events`

**认证方式**：
- Session Key（`sk-ant-sid` 开头）：Cookie 认证
- JWT：Bearer 认证

**上报消息类型**：TranscriptMessage, SummaryMessage, CustomTitleMessage, AiTitleMessage, LastPromptMessage, TaskSummaryMessage, TagMessage, AttributionSnapshotMessage, ContextCollapseCommitEntry, ContextCollapseSnapshotEntry, SpeculationAcceptMessage。

### 6.6 Beta Tracing（ant-only / allowlisted）

| 数据类型 | 外部用户 | Ant 用户 |
|----------|----------|----------|
| System prompts | ✅ | ✅ |
| Model output | ✅ | ✅ |
| Thinking output | ❌ | ✅ |
| Tool input/result | ✅ | ✅ |

---

## 七、计费与额度系统

### 7.1 费用计算公式

```
总费用 = (input_tokens / 1M) × input_price
       + (output_tokens / 1M) × output_price
       + (cache_read_tokens / 1M) × cache_read_price
       + (cache_creation_tokens / 1M) × cache_write_price
       + web_search_requests × $0.01
```

### 7.2 Token 单价（$/M tokens）

| 价格层级 | Input | Output | 适用模型 |
|---------|-------|--------|---------|
| COST_HAIKU_35 | $0.80 | $4.00 | Haiku 3.5 |
| COST_HAIKU_45 | $1.00 | $5.00 | Haiku 4.5 |
| COST_TIER_3_15 | $3.00 | $15.00 | 所有 Sonnet |
| COST_TIER_5_25 | $5.00 | $25.00 | Opus 4.5, Opus 4.6（标准） |
| COST_TIER_15_75 | $15.00 | $75.00 | Opus 4, Opus 4.1 |
| COST_TIER_30_150 | $30.00 | $150.00 | Opus 4.6（Fast Mode） |

**Cache 定价规律**：Cache Write = Input × 1.25, Cache Read = Input × 0.1

**Fast Mode 加价**：Opus 4.6 Fast Mode 使用 COST_TIER_30_150，是标准价格的 **6 倍**。

### 7.3 额度检查链路

```
1. 启动时: checkQuotaStatus() → 发送最小请求 → 提取响应头
2. 每次 API 响应: extractQuotaStatusFromHeaders(headers)
   ├─ 处理响应头 (processRateLimitHeaders)
   ├─ 提取原始利用率 (extractRawUtilization)
   ├─ 计算新限制 (computeNewLimitsFromHeaders)
   └─ emitStatusChange → 通知所有监听器
3. API 错误 (429): extractQuotaStatusFromError(error)
   └─ 强制设置 status = 'rejected'
```

### 7.4 关键响应头

| 响应头 | 含义 |
|-------|------|
| `anthropic-ratelimit-unified-status` | allowed / allowed_warning / rejected |
| `anthropic-ratelimit-unified-reset` | 重置时间（Unix 时间戳） |
| `anthropic-ratelimit-unified-fallback` | 是否有降级模型可用 |
| `anthropic-ratelimit-unified-overage-status` | 超量额度状态 |
| `anthropic-ratelimit-unified-overage-disabled-reason` | 超量禁用原因 |

### 7.5 OverageDisabledReason（13 种）

| 分类 | 原因 |
|------|------|
| 组织级别 | `org_level_disabled`, `org_level_disabled_until`, `org_service_level_disabled`, `org_service_zero_credit_limit` |
| 席位/层级 | `seat_tier_level_disabled`, `seat_tier_zero_credit_limit` |
| 组成员 | `group_zero_credit_limit` |
| 个人账户 | `member_level_disabled`, `member_zero_credit_limit` |
| 配置/状态 | `overage_not_provisioned`, `out_of_credits`, `no_limits_configured`, `unknown` |

### 7.6 早期预警系统

| 窗口 | 利用率阈值 | 时间进度阈值 | 含义 |
|------|-----------|-------------|------|
| 5小时 | 90% | 72% | 已用 72% 时间但消耗了 90% 配额 |
| 7天 | 75% | 60% | 已用 60% 时间但消耗了 75% 配额 |
| 7天 | 50% | 35% | 已用 35% 时间但消耗了 50% 配额 |
| 7天 | 25% | 15% | 已用 15% 时间但消耗了 25% 配额 |

### 7.7 Extra Usage 计费判定

- Fast Mode → 始终作为 extra usage
- Opus 4.6 + 1m merged → 不算 extra（合并后）
- Opus 4.6 / Sonnet 4.6 → 算 extra usage

---

## 八、API 错误与风控响应

### 8.1 HTTP 状态码处理策略

| 状态码 | 分类 | 重试 | 特殊处理 |
|--------|------|------|----------|
| 400 | prompt_too_long / image_too_large 等 | 不重试（除 max_tokens overflow） | 具体错误描述 |
| 401 | auth_error | 重试（刷新 token） | "Please run /login" |
| 403 | token_revoked | 重试（刷新 token） | "OAuth token revoked" |
| 404 | client_error | 不重试 | 模型不可用 + 降级建议 |
| 429 | rate_limit | 条件重试 | 速率限制消息 |
| 500+ | server_error | 重试 | 指数退避 |
| 529 | server_overload | 重试（最多 3 次后 fallback） | 触发模型降级 |

### 8.2 重试策略参数

| 参数 | 值 |
|------|-----|
| 默认最大重试次数 | 10 次 |
| 基础延迟 | 500ms |
| 最大延迟上限 | 32,000ms |
| 退避策略 | 指数退避 + 抖动 |
| 529 最大重试 | 3 次（之后触发 fallback） |

### 8.3 Model Fallback（模型降级）

**触发条件**：连续 529 错误达到 3 次 + 非自定义 Opus 模型 + 有 fallbackModel 配置

**降级流程**：
1. `consecutive529Errors` 计数器递增
2. 达到阈值 → 抛出 `FallbackTriggeredError`
3. 上层捕获后切换到 fallback model
4. 记录 `tengu_api_opus_fallback_triggered` 事件

### 8.4 Fast Mode Cooldown

**触发条件**：Fast mode 活跃时收到 429 或 529

**决策逻辑**：
1. Overage 被拒绝 → 永久禁用 fast mode
2. 短 Retry-After (< 20s) → 等待后保持 fast mode
3. 长 Retry-After (>= 20s) 或无 → 触发 cooldown

**Cooldown 参数**：
- 默认持续时间：30 分钟
- 最短持续时间：10 分钟
- Cooldown 期间切换到标准速度模型

### 8.5 持久重试模式（Unattended Retry）

| 参数 | 值 |
|------|-----|
| 启用条件 | `CLAUDE_CODE_UNATTENDED_RETRY=1` + feature flag |
| 最大退避 | 5 分钟 |
| 重置上限 | 6 小时 |
| 心跳间隔 | 30 秒 |
| 429 特殊处理 | 等到 `anthropic-ratelimit-unified-reset` 时间 |

### 8.6 错误分类标签（25 种）

aborted, api_timeout, repeated_529, capacity_off_switch, rate_limit, server_overload, prompt_too_long, pdf_too_large, pdf_password_protected, image_too_large, tool_use_mismatch, unexpected_tool_result, duplicate_tool_use_id, invalid_model, credit_balance_low, invalid_api_key, token_revoked, oauth_org_not_allowed, auth_error, bedrock_model_access, server_error, client_error, ssl_cert_error, connection_error, unknown。

### 8.7 用户可见的风控消息

**速率限制**：
- "You've hit your {limit} · resets {time}"
- "You've used {N}% of your {limit} · resets {time}"
- "You're now using extra usage"
- "You're out of extra usage · resets {time}"

**认证错误**：
- "Not logged in · Please run /login"
- "OAuth token revoked · Please run /login"
- "Your account does not have access to Claude Code"

**容量/过载**：
- "Repeated 529 Overloaded errors"
- "Opus is experiencing high load, please use /model to switch to Sonnet"

**Fast Mode**：
- "Fast mode requires a paid subscription"
- "Fast mode has been disabled by your organization"
- "Fast mode disabled · extra usage credits exhausted"

---

## 九、综合风险评估

### 9.1 更新后的风险矩阵

| 维度 | Phase 1 评估 | Phase 2 补充发现 | 更新风险级别 |
|------|-------------|-----------------|-------------|
| 客户端地理检测 | ❌ 不存在 | 无变化 | — |
| 服务端地理屏蔽 | 🟡 中 | 无变化 | 🟡 中 |
| API 提供商识别 | 🟡 中 | 4 种提供商 + Bedrock 跨区域前缀 | 🟡 中 |
| AI 网关指纹识别 | 🟠 较高 | 无变化 | 🟠 较高 |
| 遥测数据上报 | 🟠 较高 | 739 个调用点，30+ 字段，三级架构 | 🔴 高 |
| Feature Flag 远程控制 | 🟠 较高 | 82 个运行时 + 85 个构建时 = 167 个 flag | 🔴 高 |
| 构建时门控 | 未评估 | 85 个 feature() flag，DCE 不可绕过 | 🟢 低（安全性高） |
| 反蒸馏机制 | 未评估 | 四重门控，服务端检测 | 🟢 低（安全性高） |
| 认证体系 | 未评估 | 6 种认证源，跨进程锁，401 自动恢复 | 🟢 低（安全性高） |
| 计费系统 | 未评估 | 6 个价格层级，13 种禁用原因 | 🟡 中 |
| 错误处理/风控 | 未评估 | 10 次重试，529→Fallback，429→Cooldown | 🟡 中 |
| 员工 vs 外部分离 | 🟠 较高 | 编译时 DCE，20 项员工专属功能 | 🟢 低（安全性高） |

### 9.2 新增风险发现

#### 高风险

1. **遥测数据量超预期**：739 个 logEvent 调用点覆盖几乎所有功能模块，1P 事件包含完整 PII（email, account_uuid, organization_uuid, device_id, session_id），磁盘持久化重试确保事件不丢失。

2. **Feature Flag 双层控制**：82 个运行时 GrowthBook flag + 85 个构建时 `feature()` flag = 167 个控制点。GrowthBook flag 可远程实时修改功能行为，构建时 flag 通过 DCE 物理移除代码。

#### 中风险

3. **Fast Mode 6 倍加价**：Opus 4.6 Fast Mode 使用 $30/$150 价格层级，是标准价格的 6 倍。用户可能不了解这一价格差异。

4. **Overage 禁用原因复杂**：13 种 OverageDisabledReason 涵盖组织、席位、组、个人四个级别，用户难以理解为什么被禁用。

#### 低风险（安全性设计良好）

5. **反蒸馏机制**：客户端-服务端分离设计，检测逻辑在服务端，无法通过逆向工程绕过。

6. **构建时门控**：Bun DCE 将员工代码从外部构建中完全移除，运行时无法绕过。

7. **认证体系**：跨进程锁 + double-check + 401 自动恢复，设计健壮。

### 9.3 与 Phase 1 的差异/补充

| Phase 1 发现 | Phase 2 补充 |
|-------------|-------------|
| GrowthBook 远程控制 | 82 个运行时 flag + 85 个构建时 flag，双层体系 |
| 遥测数据上报 | 739 个调用点，三级架构（Datadog/1P/OTel），`_PROTO_*` PII 保护 |
| 员工 vs 普通用户 | 编译时 DCE，20 项员工专属功能，运行时环境变量无效 |
| 模型/提供商识别 | 11 个模型配置，3 个家族，4 种提供商，降级链 |
| 认证流程 | 6 种认证源，跨进程锁，401 自动恢复 |
| 费用/计费 | 6 个价格层级，Fast Mode 6 倍加价，13 种 Overage 禁用原因 |
| 反蒸馏 | 四重门控，服务端检测，辅助机制（Streamlined Transform, Connector Text） |
| 错误处理 | 10 次重试，529→Fallback，429→Cooldown，25 种错误分类 |

---

## 十、结论与建议

### 10.1 核心结论

1. **Claude Code 的安全架构以"服务端决策 + 客户端执行"为核心**。客户端的角色是收集信息（遥测、环境、行为）和执行服务端决策（feature flags、策略限制、速率限制），而非自主做出风控判断。

2. **构建时门控是 Claude Code 最强的安全机制**。通过 Bun 编译时 DCE，员工专属功能在外部构建中物理上不存在。这比运行时检查（可被 patch 绕过）安全得多。

3. **遥测系统是信息收集的核心**。739 个调用点、30+ 元数据字段、三级架构确保了全面的行为追踪。1P 事件包含完整 PII，但通过 `_PROTO_*` 机制限制访问。

4. **反蒸馏机制设计精巧但范围有限**。仅对 firstParty/foundry + CLI 入口的用户生效，Bedrock/Vertex/SDK 用户不受影响。

5. **计费系统复杂但透明**。6 个价格层级、Fast Mode 6 倍加价、13 种 Overage 禁用原因，通过响应头驱动的额度检查确保实时性。

### 10.2 对不同用户群体的影响

| 用户群体 | 主要限制 | 绕过可能性 |
|----------|---------|-----------|
| Pro 订阅者 | Sonnet 默认，Opus 需升级，速率限制 | 低（服务端控制） |
| Max 订阅者 | Opus 默认，Fast Mode 6 倍加价 | 低 |
| API Key 用户 | 按量计费，无速率限制窗口 | 无（本身就是付费模式） |
| Bedrock/Vertex 用户 | 模型可能滞后（sonnet45 默认），无反蒸馏 | 无 |
| 第三方代理/套壳 | 不受反蒸馏影响，但受 API 网关指纹检测 | 中（指纹检测仅上报不阻断） |
| 员工 (ant) | 全功能访问，内部模型，staging 环境 | N/A |

### 10.3 建议关注方向

1. **遥测数据最小化**：739 个调用点收集的数据量巨大，建议关注 `tengu_event_sampling_config` 和 `tengu_frond_boric` flag 的配置变化。
2. **Feature Flag 审计**：167 个 flag 的组合效果难以预测，建议定期审计 flag 配置对功能的影响。
3. **Fast Mode 价格透明度**：6 倍加价可能让用户意外产生高额费用。
4. **Overage 禁用原因可理解性**：13 种原因跨越四个级别，用户难以自行排查。
