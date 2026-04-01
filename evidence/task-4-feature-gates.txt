# 构建时门控机制分析

## 概述

Claude Code 使用三层门控机制：
1. **`feature()` (bun:bundle)** — Bun 编译时 feature flags，通过 `import { feature } from 'bun:bundle'` 引入。在构建时决定代码是否被打包，实现 dead code elimination (DCE)。
2. **`MACRO.*`** — 构建时宏替换，通过 Bun 的 `--define` 注入，包含版本号、包名等常量。
3. **`process.env.USER_TYPE === 'ant'`** — 运行时/构建时双重门控。`USER_TYPE` 通过 Bun `--define` 在构建时替换为字面量，Bun 可将其作为编译时常量进行 DCE。区分 Anthropic 员工(ant)和外部用户。

---

## feature() 调用

- 总数量: 960 处引用，分布在 212 个文件中
- 唯一 feature flag 数量: 85 个

### 完整 Feature Flag 列表

| Flag | 控制的功能 | 公开/员工专属 |
|------|-----------|-------------|
| ABLATION_BASELINE | A/B 测试基线模式，通过 CLAUDE_CODE_ABLATION_BASELINE 环境变量激活 | 员工专属 |
| AGENT_MEMORY_SNAPSHOT | Agent 自动内存快照功能 | 员工专属 |
| AGENT_TRIGGERS | 定时任务/CRON 触发器（ScheduleCronTool） | 员工专属 |
| AGENT_TRIGGERS_REMOTE | 远程触发器工具 | 员工专属 |
| ALLOW_TEST_VERSIONS | 允许安装测试版本 | 员工专属 |
| ANTI_DISTILLATION_CC | 反蒸馏保护（API 请求标记） | 员工专属 |
| AUTO_THEME | 自动主题切换（跟随系统） | 公开 |
| AWAY_SUMMARY | 离开时自动摘要 | 员工专属 |
| BASH_CLASSIFIER | Bash 命令安全分类器 | 员工专属 |
| BG_SESSIONS | 后台会话管理（ps/logs/attach/kill 命令） | 员工专属 |
| BREAK_CACHE_COMMAND | 缓存中断命令 | 员工专属 |
| BRIDGE_MODE | Remote Control / Bridge 模式 | 员工专属 |
| BUDDY | Companion/Buddy 浮动助手 UI | 员工专属 |
| BUILDING_CLAUDE_APPS | Claude Apps 构建模式 | 员工专属 |
| BUILTIN_EXPLORE_PLAN_AGENTS | 内置 Explore/Plan Agent | 员工专属 |
| BYOC_ENVIRONMENT_RUNNER | BYOC 环境运行器 | 员工专属 |
| CACHED_MICROCOMPACT | 缓存微压缩（ant-only） | 员工专属 |
| CCR_AUTO_CONNECT | CCR 自动连接 | 员工专属 |
| CCR_MIRROR | CCR 镜像模式 | 员工专属 |
| CCR_REMOTE_SETUP | CCR 远程设置 | 员工专属 |
| CHICAGO_MCP | Computer Use MCP 服务器 | 员工专属 |
| COMMIT_ATTRIBUTION | Git 提交归属追踪 | 员工专属 |
| COMPACTION_REMINDERS | 压缩提醒 | 员工专属 |
| CONNECTOR_TEXT | Connector Text 块处理 | 员工专属 |
| CONTEXT_COLLAPSE | 上下文折叠/压缩 | 员工专属 |
| COORDINATOR_MODE | Coordinator 协调者模式 | 员工专属 |
| COWORKER_TYPE_TELEMETRY | 协作者类型遥测 | 员工专属 |
| DAEMON | 守护进程模式 | 员工专属 |
| DIRECT_CONNECT | 直连模式 | 员工专属 |
| DOWNLOAD_USER_SETTINGS | 用户设置下载同步 | 员工专属 |
| DUMP_SYSTEM_PROMPT | 系统提示词导出（--dump-system-prompt） | 员工专属 |
| ENHANCED_TELEMETRY_BETA | 增强遥测 Beta | 员工专属 |
| EXPERIMENTAL_SKILL_SEARCH | 实验性技能搜索 | 员工专属 |
| EXTRACT_MEMORIES | 记忆提取功能 | 员工专属 |
| FILE_PERSISTENCE | 文件持久化追踪 | 员工专属 |
| FORK_SUBAGENT | 子 Agent 分叉 | 员工专属 |
| HARD_FAIL | 硬失败模式 | 员工专属 |
| HISTORY_PICKER | 历史选择器 UI | 员工专属 |
| HISTORY_SNIP | 历史消息裁剪 | 员工专属 |
| HOOK_PROMPTS | Hook 提示词 | 员工专属 |
| IS_LIBC_GLIBC | glibc 检测（平台相关） | 公开 |
| IS_LIBC_MUSL | musl 检测（平台相关） | 公开 |
| KAIROS | Kairos 内部代号（会话管理、--session-id、proactive 等） | 员工专属 |
| KAIROS_BRIEF | Brief 布局模式 | 员工专属 |
| KAIROS_CHANNELS | Channels 通知通道 | 员工专属 |
| KAIROS_DREAM | Dream 自动模式 | 员工专属 |
| KAIROS_GITHUB_WEBHOOKS | GitHub Webhook 订阅 | 员工专属 |
| KAIROS_PUSH_NOTIFICATION | 推送通知 | 员工专属 |
| LODESTONE | Lodestone 协议注册 | 员工专属 |
| MCP_RICH_OUTPUT | MCP 富输出 | 员工专属 |
| MCP_SKILLS | MCP 技能发现 | 员工专属 |
| MEMORY_SHAPE_TELEMETRY | 内存形态遥测 | 员工专属 |
| MESSAGE_ACTIONS | 消息操作快捷键 | 员工专属 |
| MONITOR_TOOL | Monitor 监控工具 | 员工专属 |
| NATIVE_CLIENT_ATTESTATION | 原生客户端认证 | 员工专属 |
| NATIVE_CLIPBOARD_IMAGE | 原生剪贴板图片 | 员工专属 |
| NEW_INIT | 新版初始化流程 | 员工专属 |
| OVERFLOW_TEST_TOOL | 溢出测试工具 | 员工专属 |
| PERFETTO_TRACING | Perfetto 性能追踪 | 员工专属 |
| POWERSHELL_AUTO_MODE | PowerShell 自动模式 | 员工专属 |
| PROACTIVE | 主动模式（Proactive） | 员工专属 |
| PROMPT_CACHE_BREAK_DETECTION | Prompt 缓存中断检测 | 员工专属 |
| QUICK_SEARCH | 快速搜索 | 员工专属 |
| REACTIVE_COMPACT | 响应式压缩 | 员工专属 |
| REVIEW_ARTIFACT | 代码审查工件工具 | 员工专属 |
| RUN_SKILL_GENERATOR | 技能生成器运行 | 员工专属 |
| SELF_HOSTED_RUNNER | 自托管运行器 | 员工专属 |
| SHOT_STATS | Shot 统计分布 | 员工专属 |
| SKILL_IMPROVEMENT | 技能改进 | 员工专属 |
| SLOW_OPERATION_LOGGING | 慢操作日志 | 员工专属 |
| SSH_REMOTE | SSH 远程模式 | 员工专属 |
| STREAMLINED_OUTPUT | 精简输出模式 | 员工专属 |
| TEAMMEM | 团队记忆功能 | 员工专属 |
| TEMPLATES | 模板系统（new/list/reply 命令） | 员工专属 |
| TERMINAL_PANEL | 终端面板 | 员工专属 |
| TOKEN_BUDGET | Token 预算追踪 | 员工专属 |
| TORCH | Torch 功能 | 员工专属 |
| TRANSCRIPT_CLASSIFIER | 转录分类器（Auto Mode） | 员工专属 |
| TREE_SITTER_BASH | Tree-sitter Bash 解析 | 员工专属 |
| TREE_SITTER_BASH_SHADOW | Tree-sitter Bash 影子解析 | 员工专属 |
| UDS_INBOX | UDS 收件箱（跨会话消息） | 员工专属 |
| ULTRAPLAN | Ultraplan 超级规划 | 员工专属 |
| ULTRATHINK | 超级思考模式 | 员工专属 |
| UNATTENDED_RETRY | 无人值守重试 | 员工专属 |
| UPLOAD_USER_SETTINGS | 用户设置上传同步 | 员工专属 |
| VERIFICATION_AGENT | 验证 Agent | 员工专属 |
| VOICE_MODE | 语音模式 | 员工专属 |
| WEB_BROWSER_TOOL | Web 浏览器工具面板 | 员工专属 |
| WORKFLOW_SCRIPTS | 工作流脚本工具 | 员工专属 |

---

## MACRO. 引用

- 总数量: 141 处引用，分布在 54 个文件中
- 唯一 MACRO 属性: 7 个

### MACRO 属性详情

| 属性 | 用途 | 示例文件 |
|------|------|---------|
| MACRO.VERSION | 版本号字符串，构建时注入 | cli/update.ts, main.tsx, commands/version.ts |
| MACRO.BUILD_TIME | 构建时间戳 | services/api/logging.ts:165, services/analytics/metadata.ts:622 |
| MACRO.PACKAGE_URL | npm 包 URL（@anthropic-ai/claude-code 或内部包名） | cli/update.ts, utils/autoUpdater.ts |
| MACRO.NATIVE_PACKAGE_URL | 原生安装包 URL | utils/nativeInstaller/download.ts |
| MACRO.FEEDBACK_CHANNEL | 反馈渠道字符串（如 Slack channel） | services/api/errors.ts:688, utils/auth.ts |
| MACRO.ISSUES_EXPLAINER | 问题说明链接 | constants/prompts.ts:218, tools/AgentTool/built-in/claudeCodeGuideAgent.ts |
| MACRO.VERSION_CHANGELOG | 版本更新日志 | utils/releaseNotes.ts, utils/logoV2Utils.ts |

### MACRO 声明方式
```typescript
// utils/permissions/filesystem.ts:51
declare const MACRO: { VERSION: string }
```
MACRO 通过 Bun 的 `--define` 在构建时注入为全局常量。

---

## USER_TYPE 判断

- 总数量: 357 处引用，分布在 165 个文件中
- `USER_TYPE === 'ant'` 判断: 约 280+ 处
- `USER_TYPE !== 'ant'` 判断: 约 70+ 处

### 关键 USER_TYPE 门控位置

#### 1. 模型能力查询
- **位置**: utils/model/modelCapabilities.ts:47
- **代码**: `if (process.env.USER_TYPE !== 'ant') return false`
- **功能**: 限制模型能力缓存查询仅对 Anthropic 员工开放
- **说明**: 外部用户无法获取模型上下文窗口等详细能力信息

#### 2. Thinking Output 追踪
- **位置**: services/api/logging.ts:746
- **代码**: `if (process.env.USER_TYPE === 'ant') { thinkingOutput = ... }`
- **功能**: 仅员工构建包含 thinking 输出追踪
- **说明**: 外部构建中 thinking 内容不会被记录

#### 3. Prompt Dump（API 请求缓存）
- **位置**: services/api/dumpPrompts.ts:49, :100
- **代码**: `if (process.env.USER_TYPE !== 'ant') return`
- **功能**: 缓存最近 5 个 API 请求，用于 /issue 命令
- **说明**: "ant employees only" 功能

#### 4. Beta Session Tracing
- **位置**: utils/telemetry/betaSessionTracing.ts:90
- **代码**: `if (process.env.USER_TYPE !== 'ant') { return getIsNonInteractiveSession() || ... }`
- **功能**: 外部用户需满足特定条件（SDK/headless 模式或 allowlisted），员工默认启用
- **说明**: 增强遥测追踪

#### 5. Staging URL 访问
- **位置**: utils/model/providers.ts:33
- **代码**: `if (process.env.USER_TYPE === 'ant') { allowedHosts.push('api-staging.anthropic.com') }`
- **功能**: 允许员工连接 staging API 环境
- **说明**: 外部用户只能连接 api.anthropic.com

#### 6. GrowthBook 特性覆盖
- **位置**: services/analytics/growthbook.ts:173, :212, :249, :274 等
- **功能**: 员工可通过环境变量覆盖 GrowthBook feature flags 进行测试
- **说明**: 外部用户无法使用 env override 测试特性

#### 7. 模型选择
- **位置**: utils/model/model.ts:180, :400, :485, :558
- **功能**: 员工可使用内部模型代号（codename）
- **说明**: 外部构建中模型代号被 DCE 移除

#### 8. 内部模型列表
- **位置**: utils/model/antModels.ts:35, :45, :54
- **代码**: `if (process.env.USER_TYPE !== 'ant') { ... }`
- **功能**: 加载仅限员工的模型列表

#### 9. Fault Injection（故障注入）
- **位置**: bridge/replBridge.ts:330
- **代码**: `process.env.USER_TYPE === 'ant' ? wrapApiForFaultInjection(rawApi) : rawApi`
- **功能**: 员工构建中 API 调用可注入故障用于测试

#### 10. Mock Rate Limits
- **位置**: services/mockRateLimits.ts:104, :253, :281 等
- **代码**: `if (process.env.USER_TYPE !== 'ant') { ... }`
- **功能**: 员工可模拟速率限制进行测试

#### 11. Agent Tool 可见性
- **位置**: constants/tools.ts:41
- **代码**: `...(process.env.USER_TYPE === 'ant' ? [] : [AGENT_TOOL_NAME])`
- **功能**: 外部用户的工具黑名单包含 AGENT_TOOL_NAME（但实际通过 feature gate 控制）

#### 12. 内部 Beta Header
- **位置**: constants/betas.ts:30
- **代码**: `process.env.USER_TYPE === 'ant' ? 'cli-internal-2026-02-09' : ''`
- **功能**: 员工构建发送内部 beta header

#### 13. OAuth 配置
- **位置**: constants/oauth.ts:7, :119
- **功能**: 员工使用不同的 OAuth 配置

#### 14. Undercover 模式
- **位置**: utils/undercover.ts:29, :40, :81
- **功能**: 员工可启用 undercover 模式（模拟外部用户体验）
- **说明**: 用于 dogfooding 测试

#### 15. 权限系统差异
- **位置**: utils/permissions/yoloClassifier.ts:72, :159
- **代码**: `if (process.env.USER_TYPE !== 'ant') return true`
- **功能**: 员工有更细粒度的权限分类器

#### 16. 内部命令
- `/tag` 命令: commands/tag/index.ts:7 — `isEnabled: () => process.env.USER_TYPE === 'ant'`
- `/version` 详细版: commands/version.ts:17 — `isEnabled: () => process.env.USER_TYPE === 'ant'`
- `/files` 命令: commands/files/index.ts:7 — `isEnabled: () => process.env.USER_TYPE === 'ant'`
- `/bridge-kick` 命令: commands/bridge-kick.ts:195 — `isEnabled: () => process.env.USER_TYPE === 'ant'`
- `/thinkback-play` 命令: commands/thinkback-play/thinkback-play.ts:12

#### 17. 内部 Skills
- skills/bundled/remember.ts:5 — `if (process.env.USER_TYPE !== 'ant')`
- skills/bundled/verify.ts:13 — `if (process.env.USER_TYPE !== 'ant')`
- skills/bundled/loremIpsum.ts:235 — `if (process.env.USER_TYPE !== 'ant')`
- skills/bundled/stuck.ts:62 — `if (process.env.USER_TYPE !== 'ant')`
- skills/bundled/debug.ts:16 — `process.env.USER_TYPE === 'ant'`
- skills/bundled/skillify.ts:159 — `if (process.env.USER_TYPE !== 'ant')`

#### 18. 全屏模式
- **位置**: utils/fullscreen.ts:128
- **代码**: `return process.env.USER_TYPE === 'ant'`
- **功能**: 全屏环境检测仅对员工开放

#### 19. 调试功能
- **位置**: utils/debug.ts:65, :111, :259
- **功能**: 员工默认启用调试模式，外部用户需手动开启

#### 20. 计划模式 V2
- **位置**: utils/planModeV2.ts:52
- **代码**: `if (process.env.USER_TYPE === 'ant') return true`
- **功能**: 员工默认启用 Plan Mode V2

---

## 员工专属功能 (ant-only) 汇总

### 1. 模型能力查询
- 位置: utils/model/modelCapabilities.ts:47
- 说明: 查询模型上下文窗口、能力等详细信息
- 是否可绕过: NO — 构建时 DCE，代码不存在于外部构建中

### 2. Prompt Dump / API 请求缓存
- 位置: services/api/dumpPrompts.ts:49, :100
- 说明: 缓存最近 API 请求用于调试
- 是否可绕过: NO — 构建时 DCE

### 3. Staging 环境访问
- 位置: utils/model/providers.ts:33
- 说明: 连接 api-staging.anthropic.com
- 是否可绕过: NO — 构建时 DCE，allowedHosts 数组中不包含 staging URL

### 4. 内部模型代号
- 位置: utils/model/model.ts, utils/model/antModels.ts
- 说明: 使用内部模型名称（如 codename）
- 是否可绕过: NO — 构建时 DCE，模型代号字符串被移除

### 5. Fault Injection
- 位置: bridge/replBridge.ts:330
- 说明: API 故障注入测试
- 是否可绕过: NO — 构建时 DCE

### 6. Mock Rate Limits
- 位置: services/mockRateLimits.ts
- 说明: 模拟速率限制
- 是否可绕过: NO — 构建时 DCE

### 7. GrowthBook 环境变量覆盖
- 位置: services/analytics/growthbook.ts:173
- 说明: 通过环境变量覆盖 feature flags
- 是否可绕过: NO — 构建时 DCE

### 8. 内部 Beta Header
- 位置: constants/betas.ts:30
- 说明: 发送 cli-internal beta header
- 是否可绕过: NO — 构建时 DCE

### 9. Undercover 模式
- 位置: utils/undercover.ts
- 说明: 模拟外部用户体验
- 是否可绕过: NO — 构建时 DCE

### 10. Thinking Output 追踪
- 位置: services/api/logging.ts:746
- 说明: 记录 thinking 输出内容
- 是否可绕过: NO — 构建时 DCE

### 11. 内部命令集
- 位置: commands/tag, commands/version, commands/files, commands/bridge-kick, commands/thinkback-play
- 说明: 仅员工可见的 CLI 命令
- 是否可绕过: NO — 构建时 DCE

### 12. 内部 Skills
- 位置: skills/bundled/remember.ts, verify.ts, loremIpsum.ts, stuck.ts, debug.ts, skillify.ts
- 说明: 仅员工可用的内置技能
- 是否可绕过: NO — 构建时 DCE

### 13. Kairos 会话管理
- 位置: bridge/bridgeMain.ts, screens/REPL.tsx
- 说明: --session-id 参数、会话恢复等高级会话管理
- 是否可绕过: NO — feature('KAIROS') 构建时门控

### 14. Coordinator 协调者模式
- 位置: coordinator/coordinatorMode.ts, tools.ts
- 说明: 多 Agent 协调模式
- 是否可绕过: NO — feature('COORDINATOR_MODE') 构建时门控

### 15. Voice Mode 语音模式
- 位置: hooks/useVoiceIntegration.tsx, screens/REPL.tsx
- 说明: 语音输入/输出
- 是否可绕过: NO — feature('VOICE_MODE') 构建时门控

### 16. Buddy/Companion 助手
- 位置: buddy/ 目录
- 说明: 浮动助手 UI
- 是否可绕过: NO — feature('BUDDY') 构建时门控

### 17. Ultraplan 超级规划
- 位置: screens/REPL.tsx:2037-2038
- 说明: 高级规划模式
- 是否可绕过: NO — feature('ULTRAPLAN') 构建时门控

### 18. Computer Use MCP
- 位置: services/mcp/client.ts, services/mcp/config.ts
- 说明: 计算机使用 MCP 服务器
- 是否可绕过: NO — feature('CHICAGO_MCP') 构建时门控

### 19. Background Sessions 后台会话
- 位置: utils/concurrentSessions.ts, entrypoints/cli.tsx:185
- 说明: 后台会话管理（ps/logs/attach/kill）
- 是否可绕过: NO — feature('BG_SESSIONS') 构建时门控

### 20. Bridge/Remote Control
- 位置: bridge/ 目录
- 说明: Remote Control 远程控制模式
- 是否可绕过: NO — feature('BRIDGE_MODE') 构建时门控

---

## 公开功能

### 1. 版本显示
- 位置: commands/version.ts, main.tsx
- 说明: 显示当前版本号（MACRO.VERSION）

### 2. 自动更新
- 位置: utils/autoUpdater.ts, cli/update.ts
- 说明: 检查和执行自动更新

### 3. 反馈提交
- 位置: components/Feedback.tsx
- 说明: 提交 bug 反馈（使用 MACRO.FEEDBACK_CHANNEL）

### 4. 基础工具集
- 说明: Bash, FileEdit, FileRead, FileWrite, Glob, Grep 等基础工具

### 5. MCP 连接
- 说明: 基础 MCP 服务器连接功能

### 6. 主题选择
- 位置: components/ThemePicker.tsx
- 说明: 基础主题选择（AUTO_THEME 为公开 feature flag）

### 7. 平台检测
- 位置: utils/envDynamic.ts
- 说明: IS_LIBC_MUSL / IS_LIBC_GLIBC 平台检测

---

## 可绕过性评估

### feature() 门控
- **绕过难度**: 极高（几乎不可能）
- **原因**: `feature()` 是 Bun 编译时函数，在构建阶段通过 dead code elimination 将未启用的代码完全移除。外部构建中这些代码**物理上不存在**。
- **唯一可能**: 重新从源码构建，修改 Bun 构建配置启用所有 feature flags。但这需要：
  1. 获取完整源码
  2. 配置正确的 Bun 构建环境
  3. 知道每个 feature flag 的启用条件

### MACRO.* 门控
- **绕过难度**: 极高
- **原因**: MACRO 通过 Bun `--define` 在构建时替换为字面量值。运行时无法修改。
- **唯一可能**: 修改构建配置重新构建

### USER_TYPE === 'ant' 门控
- **绕过难度**: 极高
- **原因**: `process.env.USER_TYPE` 通过 Bun `--define` 在构建时替换为字符串字面量（'ant' 或其他值）。Bun 编译器将其视为编译时常量进行 DCE。
- **注意**: 代码注释明确指出这是构建时常量：
  - `constants/prompts.ts:617`: "DCE: `process.env.USER_TYPE === 'ant'` is build-time --define"
  - `components/MemoryUsageIndicator.tsx:8`: "USER_TYPE is a build-time constant"
  - `utils/undercover.ts:18`: "All code paths are gated on process.env.USER_TYPE === 'ant'. Since USER_TYPE is a build-time --define"
- **运行时设置 `USER_TYPE=ant` 环境变量无效** — 因为代码中的 `process.env.USER_TYPE` 已被替换为字面量字符串。

### 总结

| 门控类型 | 机制 | 可绕过 | 绕过方式 |
|---------|------|--------|---------|
| feature('X') | Bun 编译时 DCE | NO | 需重新构建 |
| MACRO.X | Bun --define 注入 | NO | 需重新构建 |
| USER_TYPE === 'ant' | Bun --define + DCE | NO | 需重新构建 |
| 运行时环境变量 | 无 | N/A | 不适用 |

**核心结论**: Claude Code 的门控机制是**编译时**的，不是运行时的。所有员工专属功能在外部构建中通过 dead code elimination 被完全移除，无法通过设置环境变量、修改配置文件或运行时 patch 来绕过。唯一的方式是从源码重新构建并启用所有 feature flags。
