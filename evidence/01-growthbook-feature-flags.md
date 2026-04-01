# GrowthBook Feature Flag 清单
# 生成时间: 2026-04-01
# 分析范围: Claude Code 源码全项目静态分析
# 说明: 仅包含通过 GrowthBook API (getFeatureValue/checkGate/checkStatsigFeatureGate/getDynamicConfig) 
#       读取的 Feature Flag，不包含 logEvent 事件名称

## 统计
- 总 Flag 数量: 82
- 通用 Flag: 72
- 员工专属 (ant-only) Flag: 10

## Flag 详情

### tengu_1p_event_batch_config
- 类型: Dynamic Config (JSON)
- 位置: services/analytics/firstPartyEventLogger.ts:87
- 用途: 控制 1P 事件日志的批处理配置
- 控制功能: 批处理延迟、最大批次大小、队列大小、认证跳过、重试次数、API 路径和基础 URL
- 默认值: {} (空对象，使用内置默认值)
- 员工专属: NO
- 引用位置:
  - services/analytics/firstPartyEventLogger.ts:87 — 批处理配置读取
  - services/analytics/firstPartyEventLogger.ts:113 — 基础 URL 覆盖说明

### tengu_amber_flint
- 类型: Boolean Gate
- 位置: utils/agentSwarmsEnabled.ts:39
- 用途: Agent Swarms 功能的 killswitch
- 控制功能: 控制是否允许 Agent Swarms（多代理并行执行）功能
- 默认值: true (启用)
- 员工专属: NO
- 引用位置:
  - utils/agentSwarmsEnabled.ts:22 — 文档说明
  - utils/agentSwarmsEnabled.ts:39 — 功能开关检查

### tengu_amber_json_tools
- 类型: Boolean Gate
- 位置: utils/betas.ts:325
- 用途: 控制是否使用 JSON 格式的工具定义
- 控制功能: 工具 schema 格式选择
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/betas.ts:325 — beta 功能开关

### tengu_amber_prism
- 类型: Boolean Gate
- 位置: utils/messages.ts:188
- 用途: 消息处理相关的功能开关
- 控制功能: 控制消息格式化或处理行为
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/messages.ts:188 — 消息处理逻辑

### tengu_amber_quartz_disabled
- 类型: Boolean Gate (反向逻辑)
- 位置: voice/voiceModeEnabled.ts:21
- 用途: 语音模式的紧急 killswitch
- 控制功能: 当设为 true 时禁用语音模式（反向逻辑）
- 默认值: false (不禁用)
- 员工专属: NO
- 引用位置:
  - voice/voiceModeEnabled.ts:10 — 文档说明
  - voice/voiceModeEnabled.ts:21 — killswitch 检查

### tengu_amber_stoat
- 类型: Boolean Gate
- 位置: tools/AgentTool/builtInAgents.ts:17
- 用途: 控制内置 Agent 的可用性
- 控制功能: 启用或禁用内置 Agent 功能
- 默认值: true (启用)
- 员工专属: NO
- 引用位置:
  - tools/AgentTool/builtInAgents.ts:17 — 内置 Agent 开关

### tengu_amber_wren
- 类型: Dynamic Config
- 位置: tools/FileReadTool/limits.ts:56
- 用途: 文件读取限制配置
- 控制功能: 控制文件读取的大小和行数限制
- 默认值: (内置默认限制)
- 员工专属: NO
- 引用位置:
  - tools/FileReadTool/limits.ts:56 — 读取限制配置

### tengu_ant_model_override
- 类型: Dynamic Config (JSON) — 员工专属
- 位置: utils/model/antModels.ts:39
- 用途: 员工（ant）可用的模型覆盖配置
- 控制功能: 定义 ant 用户可用的特殊模型列表和配置
- 默认值: (无覆盖)
- 员工专属: YES
- 引用位置:
  - utils/model/antModels.ts:32 — 模型启动时更新说明
  - utils/model/antModels.ts:39 — 模型覆盖配置读取
  - main.tsx:2002 — GrowthBook flag 检查
  - main.tsx:2013 — 缓存值检查
  - hooks/useMainLoopModel.ts:17 — 模型解析引用
  - utils/permissions/yoloClassifier.ts:672 — alwaysOnThinking 模型声明

### tengu_attribution_header
- 类型: Boolean Gate
- 位置: constants/system.ts:56
- 用途: 控制 API 请求中的归因头信息
- 控制功能: 是否在 API 请求中添加归因头
- 默认值: true (启用)
- 员工专属: NO
- 引用位置:
  - constants/system.ts:56 — 归因头开关

### tengu_auto_background_agents
- 类型: Boolean Gate
- 位置: tools/AgentTool/AgentTool.tsx:73
- 用途: 控制代理工具是否自动后台运行
- 控制功能: 启用后 Agent 任务自动在后台执行
- 默认值: false
- 员工专属: NO
- 引用位置:
  - tools/AgentTool/AgentTool.tsx:73 — 自动后台执行开关

### tengu_auto_mode_config
- 类型: Dynamic Config (JSON)
- 位置: services/mcp/vscodeSdkMcp.ts:16
- 用途: 自动模式（Auto Mode）的配置
- 控制功能: 控制 Auto Mode 的启用状态（enabled/disabled/opt-in）和相关参数
- 默认值: {} (空配置)
- 员工专属: NO
- 引用位置:
  - services/mcp/vscodeSdkMcp.ts:16 — VSCode SDK MCP 配置
  - main.tsx:1405 — 自动模式 opt-in carousel
  - main.tsx:4286 — circuit breaker 逻辑
  - migrations/resetAutoModeOptInForDefaultOffer.ts:18 — 迁移条件
  - utils/permissions/autoModeState.ts:7 — 状态读取
  - utils/permissions/bypassPermissionsKillswitch.ts:138 — 快速模式 circuit breaker
  - utils/permissions/permissionSetup.ts:1087-1349 — 多处权限配置

### tengu_basalt_3kr
- 类型: Boolean Gate
- 位置: utils/mcpInstructionsDelta.ts:42
- 用途: MCP 指令增量更新功能开关
- 控制功能: 控制 MCP 指令的增量更新机制
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/mcpInstructionsDelta.ts:42 — 增量更新开关

### tengu_birch_trellis
- 类型: Boolean Gate
- 位置: tools/BashTool/bashPermissions.ts:1684
- 用途: Bash 工具权限分类器的功能开关
- 控制功能: 控制 Bash 命令权限分类的增强逻辑
- 默认值: true (启用)
- 员工专属: NO
- 引用位置:
  - tools/BashTool/bashPermissions.ts:1684 — 权限分类器开关

### tengu_bramble_lintel
- 类型: Dynamic Config (数值)
- 位置: services/extractMemories/extractMemories.ts:381
- 用途: 记忆提取的频率控制
- 控制功能: 每隔 N 个符合条件的 turn 才执行一次记忆提取
- 默认值: 1 (每次都提取)
- 员工专属: NO
- 引用位置:
  - services/extractMemories/extractMemories.ts:374 — 频率说明
  - services/extractMemories/extractMemories.ts:381 — 频率读取

### tengu_bridge_poll_interval_config
- 类型: Dynamic Config (JSON)
- 位置: bridge/pollConfig.ts:104
- 用途: Bridge 轮询间隔配置
- 控制功能: 控制 Bridge 连接的轮询频率
- 默认值: (内置默认间隔)
- 员工专属: NO
- 引用位置:
  - bridge/pollConfig.ts:104 — 轮询间隔读取
  - bridge/pollConfigDefaults.ts:36 — 默认值说明
  - bridge/replBridge.ts:1532 — 间隔来源说明
  - cli/remoteIO.ts:179 — 配置来源说明

### tengu_bridge_repl_v2
- 类型: Boolean Gate
- 位置: bridge/bridgeEnabled.ts:128
- 用途: REPL Bridge v2 功能开关
- 控制功能: 启用无环境变量的 Bridge 路径（env-less bridge）
- 默认值: false
- 员工专属: NO
- 引用位置:
  - bridge/bridgeEnabled.ts:120 — 功能说明
  - bridge/bridgeEnabled.ts:128 — 开关读取
  - bridge/initReplBridge.ts:405 — v2 门控说明
  - bridge/initReplBridge.ts:422 — 日志消息
  - bridge/remoteBridgeCore.ts:27 — 门控说明

### tengu_bridge_repl_v2_cse_shim_enabled
- 类型: Boolean Gate
- 位置: bridge/bridgeEnabled.ts:144
- 用途: Bridge v2 的 CSE shim 功能开关
- 控制功能: 启用 Client-Side Encryption shim
- 默认值: false
- 员工专属: NO
- 引用位置:
  - bridge/bridgeEnabled.ts:144 — shim 开关
  - bridge/bridgeMain.ts:168 — mid-session 翻转说明
  - constants/product.ts:56 — Worker 引用

### tengu_bridge_repl_v2_config
- 类型: Dynamic Config (JSON)
- 位置: bridge/envLessBridgeConfig.ts:132
- 用途: Bridge v2 的版本配置
- 控制功能: 控制 Bridge v2 的最低版本要求
- 默认值: {} (无版本限制)
- 员工专属: NO
- 引用位置:
  - bridge/envLessBridgeConfig.ts:132 — 版本配置读取
  - bridge/envLessBridgeConfig.ts:143 — 版本检查说明
  - bridge/initReplBridge.ts:142 — v1 vs v2 版本配置

### tengu_bridge_system_init
- 类型: Boolean Gate
- 位置: hooks/useReplBridge.tsx:291
- 用途: Bridge 系统初始化功能开关
- 控制功能: 控制 Bridge 系统的初始化行为
- 默认值: false
- 员工专属: NO
- 引用位置:
  - hooks/useReplBridge.tsx:291 — 初始化开关

### tengu_ccr_bridge
- 类型: Boolean Gate (Entitlement)
- 位置: bridge/bridgeEnabled.ts:34
- 用途: CCR (Claude Code Remote) Bridge 功能总开关
- 控制功能: 控制是否启用远程 Bridge 连接
- 默认值: false
- 员工专属: NO
- 引用位置:
  - bridge/bridgeEnabled.ts:34 — 缓存读取
  - bridge/bridgeEnabled.ts:53 — 阻塞式检查
  - bridge/bridgeEnabled.ts:81 — 阻塞式检查
  - entrypoints/agentSdkTypes.ts:432 — SDK 跳过门控说明

### tengu_ccr_bridge_multi_session
- 类型: Boolean Gate (Entitlement)
- 位置: bridge/bridgeMain.ts:97
- 用途: CCR Bridge 多会话支持
- 控制功能: 允许同一主机:目录下的多个 Bridge 会话
- 默认值: false
- 员工专属: NO
- 引用位置:
  - bridge/bridgeMain.ts:87 — 多环境说明
  - bridge/bridgeMain.ts:97 — 多会话开关

### tengu_ccr_bundle_seed_enabled
- 类型: Boolean Gate (Entitlement)
- 位置: utils/teleport.tsx:944
- 用途: CCR Bundle Seed 功能开关
- 控制功能: 启用远程会话的 bundle seed 功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/teleport.tsx:944 — bundle seed 开关
  - utils/background/remote/remoteSession.ts:79 — 远程会话检查

### tengu_ccr_mirror
- 类型: Boolean Gate
- 位置: bridge/bridgeEnabled.ts:200
- 用途: CCR Mirror 功能开关
- 控制功能: 启用 CCR 镜像功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - bridge/bridgeEnabled.ts:200 — 镜像开关

### tengu_chair_sermon
- 类型: Boolean Gate
- 位置: utils/messages.ts:2274
- 用途: 消息格式化功能开关
- 控制功能: 控制消息的格式化或渲染行为
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/messages.ts:2274 — 格式化配置
  - utils/messages.ts:2335 — 格式化配置
  - utils/messages.ts:2615 — 门控检查
  - utils/messages.ts:5371 — 门控检查

### tengu_chrome_auto_enable
- 类型: Boolean Gate
- 位置: utils/claudeInChrome/setup.ts:81
- 用途: Claude in Chrome 自动启用开关
- 控制功能: 控制 Claude in Chrome 集成的自动启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/claudeInChrome/setup.ts:81 — 自动启用开关

### tengu_chomp_inflection
- 类型: Boolean Gate
- 位置: services/PromptSuggestion/promptSuggestion.ts:58
- 用途: Prompt 建议功能开关
- 控制功能: 控制智能 Prompt 建议的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/PromptSuggestion/promptSuggestion.ts:58 — 建议功能开关
  - components/Settings/Config.tsx:379 — 设置界面显示

### tengu_cicada_nap_ms
- 类型: Dynamic Config (数值)
- 位置: main.tsx:2344
- 用途: 后台刷新节流时间
- 控制功能: 控制 API 调用的节流间隔（毫秒）
- 默认值: 0 (无节流)
- 员工专属: NO
- 引用位置:
  - main.tsx:2344 — 节流时间读取
  - utils/config.ts:542 — 用途说明

### tengu_cobalt_frost
- 类型: Boolean Gate
- 位置: services/voiceStreamSTT.ts:158
- 用途: 语音识别 Nova 3 模型开关
- 控制功能: 启用 Nova 3 语音识别模型
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/voiceStreamSTT.ts:158 — Nova 3 门控
  - services/voiceStreamSTT.ts:164 — 调试日志

### tengu_cobalt_harbor
- 类型: Boolean Gate
- 位置: bridge/bridgeEnabled.ts:187
- 用途: CCR 自动连接功能开关
- 控制功能: 启用后所有会话自动连接到 CCR
- 默认值: false
- 员工专属: NO
- 引用位置:
  - bridge/bridgeEnabled.ts:178 — 功能说明
  - bridge/bridgeEnabled.ts:187 — 开关读取

### tengu_cobalt_lantern
- 类型: Boolean Gate
- 位置: skills/bundled/scheduleRemoteAgents.ts:320
- 用途: GitHub 集成方式选择
- 控制功能: 控制 GitHub 访问的集成方式（web-setup vs GitHub App）
- 默认值: false
- 员工专属: NO
- 引用位置:
  - skills/bundled/scheduleRemoteAgents.ts:320 — 集成方式选择
  - skills/bundled/scheduleRemoteAgents.ts:401 — 远程代理配置
  - utils/background/remote/preconditions.ts:229 — 前置条件检查
  - commands/remote-setup/index.ts:12 — 远程设置检查

### tengu_cobalt_raccoon
- 类型: Boolean Gate
- 位置: services/compact/autoCompact.ts:196
- 用途: 自动压缩增强功能开关
- 控制功能: 控制自动压缩和上下文分析的增强行为
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/compact/autoCompact.ts:196 — 自动压缩开关
  - utils/analyzeContext.ts:1115 — 上下文分析开关
  - components/TokenWarning.tsx:131 — Token 警告行为

### tengu_collage_kaleidoscope
- 类型: Boolean Gate
- 位置: utils/imagePaste.ts:102
- 用途: 原生图片粘贴功能开关
- 控制功能: 启用 macOS NSPasteboard 原生图片读取
- 默认值: true (启用)
- 员工专属: NO
- 引用位置:
  - utils/imagePaste.ts:22 — 功能说明
  - utils/imagePaste.ts:102 — 开关读取
  - utils/imagePaste.ts:134 — 开关读取

### tengu_compact_cache_prefix
- 类型: Boolean Gate
- 位置: services/compact/compact.ts:436
- 用途: 压缩缓存前缀共享功能
- 控制功能: 控制压缩操作是否共享缓存前缀
- 默认值: true (3P 默认启用)
- 员工专属: NO
- 引用位置:
  - services/compact/compact.ts:436 — 缓存前缀读取
  - services/compact/compact.ts:1154 — 3P 默认值说明
  - services/compact/compact.ts:1156 — 缓存前缀读取

### tengu_compact_streaming_retry
- 类型: Boolean Gate
- 位置: services/compact/compact.ts:1252
- 用途: 压缩流式重试功能
- 控制功能: 控制压缩操作失败后的流式重试
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/compact/compact.ts:1252 — 流式重试开关

### tengu_copper_bridge
- 类型: Boolean Gate
- 位置: utils/claudeInChrome/mcpServer.ts:54
- 用途: Claude in Chrome MCP Bridge 功能开关
- 控制功能: 控制 Claude in Chrome 的 MCP 服务器桥接
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/claudeInChrome/mcpServer.ts:54 — MCP Bridge 开关

### tengu_copper_panda
- 类型: Boolean Gate
- 位置: utils/hooks/skillImprovement.ts:178
- 用途: Skill 改进功能开关
- 控制功能: 控制 Skill 自动改进/优化功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/hooks/skillImprovement.ts:178 — Skill 改进开关

### tengu_coral_fern
- 类型: Boolean Gate
- 位置: memdir/memdir.ts:376
- 用途: Memdir 功能开关
- 控制功能: 控制内存目录（memdir）功能的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - memdir/memdir.ts:376 — memdir 功能开关

### tengu_desktop_upsell
- 类型: Dynamic Config (JSON)
- 位置: components/DesktopUpsell/DesktopUpsellStartup.tsx:20
- 用途: 桌面版升级提示配置
- 控制功能: 控制桌面版升级提示的显示和行为
- 默认值: DESKTOP_UPSELL_DEFAULT
- 员工专属: NO
- 引用位置:
  - components/DesktopUpsell/DesktopUpsellStartup.tsx:20 — 升级提示配置

### tengu_destructive_command_warning
- 类型: Boolean Gate
- 位置: components/permissions/BashPermissionRequest/BashPermissionRequest.tsx:274
- 用途: 危险命令警告功能
- 控制功能: 在 Bash/PowerShell 权限请求中显示危险命令警告
- 默认值: false
- 员工专属: NO
- 引用位置:
  - components/permissions/BashPermissionRequest/BashPermissionRequest.tsx:274 — Bash 警告
  - components/permissions/PowerShellPermissionRequest/PowerShellPermissionRequest.tsx:60 — PowerShell 警告

### tengu_disable_keepalive_on_econnreset
- 类型: Boolean Gate
- 位置: services/api/withRetry.ts:222
- 用途: ECONNRESET 错误时禁用 keepalive
- 控制功能: 控制在遇到 ECONNRESET 错误时是否禁用 HTTP keepalive
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/api/withRetry.ts:222 — keepalive 策略

### tengu_disable_streaming_to_non_streaming_fallback
- 类型: Boolean Gate
- 位置: services/api/claude.ts:2472
- 用途: 禁用流式到非流式的回退
- 控制功能: 控制当流式请求失败时是否回退到非流式请求
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/api/claude.ts:2472 — 回退策略开关

### tengu_enable_settings_sync_push
- 类型: Boolean Gate
- 位置: services/settingsSync/index.ts:65
- 用途: 设置同步推送功能开关
- 控制功能: 控制是否允许设置同步推送
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/settingsSync/index.ts:65 — 推送同步开关

### tengu_event_sampling_config
- 类型: Dynamic Config (JSON)
- 位置: services/analytics/firstPartyEventLogger.ts:38
- 用途: 事件采样配置
- 控制功能: 控制各事件类型的采样率（0-1），未配置的事件 100% 记录
- 默认值: {} (无采样)
- 员工专属: NO
- 引用位置:
  - services/analytics/firstPartyEventLogger.ts:38 — 采样配置读取
  - services/analytics/index.ts:128 — 采样说明
  - services/analytics/index.ts:149 — 采样说明

### tengu_explore_agent — 员工专属
- 类型: Boolean Gate
- 位置: tools/AgentTool/built-in/exploreAgent.ts:77
- 用途: Explore Agent 模型配置
- 控制功能: 控制 ant 用户使用 Explore Agent 时的模型选择
- 默认值: (由 getAgentModel() 内部处理)
- 员工专属: YES
- 引用位置:
  - tools/AgentTool/built-in/exploreAgent.ts:77 — 运行时模型检查

### tengu_fgts
- 类型: Boolean Gate
- 位置: utils/api.ts:202
- 用途: Fine-Grained Tool Schema 功能开关
- 控制功能: 控制工具 schema 的细粒度生成
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/api.ts:138 — 防止 mid-session 翻转说明
  - utils/api.ts:202 — 功能开关
  - utils/toolSchemaCache.ts:6 — 缓存失效触发器

### tengu_frond_boric
- 类型: Dynamic Config (JSON)
- 位置: services/analytics/sinkKillswitch.ts:4
- 用途: 分析 sink 的 killswitch
- 控制功能: 按名称禁用分析 sink（datadog/firstParty），值为 true 时停止该 sink 的所有分发
- 默认值: {} (不禁用任何 sink)
- 员工专属: NO
- 引用位置:
  - services/analytics/sinkKillswitch.ts:4 — killswitch 配置名

### tengu_glacier_2xr
- 类型: Boolean Gate
- 位置: utils/toolSearch.ts:632
- 用途: 工具搜索增强功能开关
- 控制功能: 控制工具搜索的增强行为
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/toolSearch.ts:632 — 工具搜索开关
  - tools/ToolSearchTool/prompt.ts:38 — 搜索 prompt 开关

### tengu_harbor
- 类型: Boolean Gate
- 位置: services/mcp/channelAllowlist.ts:52
- 用途: MCP Channels 功能总开关
- 控制功能: 控制是否启用 MCP Channel 服务器功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/mcp/channelAllowlist.ts:52 — Channel 开关
  - services/mcp/channelNotification.ts:13 — 运行时门控说明
  - services/mcp/channelNotification.ts:178 — 门控顺序说明
  - interactiveHelpers.tsx:251 — 阻塞式门控检查
  - interactiveHelpers.tsx:242 — 门控后读取说明

### tengu_harbor_ledger
- 类型: Dynamic Config (JSON)
- 位置: services/mcp/channelAllowlist.ts:39
- 用途: MCP Channel 允许名单
- 控制功能: 定义允许通过 Channel 通信的 MCP 服务器列表
- 默认值: (空列表)
- 员工专属: NO
- 引用位置:
  - services/mcp/channelAllowlist.ts:39 — 允许名单配置
  - services/mcp/channelPermissions.ts:17 — 安全说明

### tengu_harbor_permissions
- 类型: Boolean Gate
- 位置: services/mcp/channelPermissions.ts:37
- 用途: MCP Channel 权限系统开关
- 控制功能: 控制 Channel 的权限检查系统
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/mcp/channelPermissions.ts:30 — 独立于 tengu_harbor 说明
  - services/mcp/channelPermissions.ts:37 — 权限开关

### tengu_hawthorn_steeple
- 类型: Dynamic Config
- 位置: utils/toolResultStorage.ts:452
- 用途: 工具结果存储的 steeple 配置
- 控制功能: 控制工具结果的存储策略
- 默认值: (内置默认)
- 员工专属: NO
- 引用位置:
  - utils/toolResultStorage.ts:452 — steeple 配置

### tengu_hawthorn_window
- 类型: Dynamic Config (数值)
- 位置: utils/toolResultStorage.ts:423
- 用途: 工具结果持久化窗口大小
- 控制功能: 控制工具结果持久化的窗口大小（token 数）
- 默认值: (内置默认)
- 员工专属: NO
- 引用位置:
  - utils/toolResultStorage.ts:416 — 窗口说明
  - utils/toolResultStorage.ts:423 — 窗口读取
  - constants/toolLimits.ts:46 — 运行时可覆盖说明

### tengu_herring_clock
- 类型: Boolean Gate
- 位置: memdir/teamMemPaths.ts:77
- 用途: 团队记忆路径功能开关
- 控制功能: 控制团队记忆路径的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - memdir/teamMemPaths.ts:77 — 团队记忆路径开关
  - memdir/memdir.ts:503 — memdir 内部引用

### tengu_hive_evidence
- 类型: Boolean Gate
- 位置: tools/AgentTool/builtInAgents.ts:66
- 用途: Hive Evidence 功能开关
- 控制功能: 控制 TodoWrite 和 TaskUpdate 工具的证据收集功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - tools/AgentTool/builtInAgents.ts:66 — Agent 功能开关
  - tools/TaskUpdateTool/TaskUpdateTool.ts:336 — 任务更新证据
  - tools/TodoWriteTool/TodoWriteTool.ts:79 — Todo 证据
  - constants/prompts.ts:393 — prompt 配置

### tengu_immediate_model_command
- 类型: Boolean Gate
- 位置: utils/immediateCommand.ts:13
- 用途: 即时模型切换命令功能
- 控制功能: 控制即时模型切换命令的可用性
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/immediateCommand.ts:13 — 即时命令开关

### tengu_kairos_brief
- 类型: Boolean Gate
- 位置: tools/BriefTool/BriefTool.ts:95
- 用途: Brief Mode 功能开关
- 控制功能: 控制 Brief Mode（简洁模式）工具的可用性
- 默认值: false
- 员工专属: NO
- 引用位置:
  - tools/BriefTool/BriefTool.ts:95 — Brief 工具开关
  - tools/BriefTool/BriefTool.ts:118 — mid-session 禁用说明
  - components/messages/UserPromptMessage.tsx:61 — 布局控制
  - components/Spinner.tsx:77 — Spinner 显示控制

### tengu_kairos_brief_config
- 类型: Dynamic Config (JSON)
- 位置: commands/brief.ts:40
- 用途: Brief Mode 配置
- 控制功能: 控制 Brief Mode 的详细配置参数
- 默认值: {} (空配置)
- 员工专属: NO
- 引用位置:
  - commands/brief.ts:36 — 工具可用性门控说明
  - commands/brief.ts:40 — 配置读取

### tengu_kairos_cron
- 类型: Boolean Gate
- 位置: tools/ScheduleCronTool/prompt.ts:40
- 用途: 定时任务（Cron）功能开关
- 控制功能: 控制定时任务调度功能的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - tools/ScheduleCronTool/prompt.ts:14 — 5分钟刷新窗口说明
  - tools/ScheduleCronTool/prompt.ts:40 — Cron 门控
  - utils/cronScheduler.ts:116 — 停止已运行调度器说明

### tengu_kairos_cron_config
- 类型: Dynamic Config (JSON)
- 位置: utils/cronJitterConfig.ts:69
- 用途: 定时任务抖动配置
- 控制功能: 控制定时任务的抖动参数，运维可通过推送此配置应对事故
- 默认值: (内置默认抖动)
- 员工专属: NO
- 引用位置:
  - utils/cronJitterConfig.ts:19 — 刷新频率说明
  - utils/cronJitterConfig.ts:56 — 配置读取
  - utils/cronJitterConfig.ts:69 — 配置名
  - utils/cronTasks.ts:311 — JSON 配置说明
  - utils/cronTasks.ts:411 — 事故应对说明
  - entrypoints/agentSdkTypes.ts:293 — SDK 类型说明

### tengu_kairos_cron_durable
- 类型: Boolean Gate
- 位置: tools/ScheduleCronTool/prompt.ts:58
- 用途: 持久化定时任务功能开关
- 控制功能: 控制定时任务是否持久化存储
- 默认值: false
- 员工专属: NO
- 引用位置:
  - tools/ScheduleCronTool/prompt.ts:58 — 持久化开关

### tengu_keybinding_customization_release
- 类型: Boolean Gate
- 位置: keybindings/loadUserBindings.ts:43
- 用途: 快捷键自定义功能发布开关
- 控制功能: 控制用户自定义快捷键功能的可用性
- 默认值: false
- 员工专属: NO
- 引用位置:
  - keybindings/loadUserBindings.ts:36 — 功能说明
  - keybindings/loadUserBindings.ts:43 — 发布开关

### tengu_lapis_finch
- 类型: Boolean Gate
- 位置: utils/plugins/hintRecommendation.ts:66
- 用途: 插件提示推荐功能开关
- 控制功能: 控制插件安装提示和推荐功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/plugins/hintRecommendation.ts:66 — 推荐开关

### tengu_lodestone_enabled
- 类型: Boolean Gate
- 位置: utils/deepLink/registerProtocol.ts:302
- 用途: Deep Link 注册功能开关
- 控制功能: 控制是否注册自定义 URL 协议（deep link）
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/deepLink/registerProtocol.ts:302 — 注册开关

### tengu_log_datadog_events
- 类型: Boolean Gate
- 位置: services/analytics/sink.ts:20
- 用途: Datadog 事件日志开关
- 控制功能: 控制是否将事件发送到 Datadog
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/analytics/sink.ts:20 — Datadog 门控名
  - services/analytics/sink.ts:39 — 缓存值检查
  - services/analytics/sink.ts:98 — 初始化时读取

### tengu_malort_pedway
- 类型: Boolean Gate
- 位置: utils/computerUse/gates.ts:30
- 用途: Computer Use 功能开关
- 控制功能: 控制 Computer Use（计算机操控）功能的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/computerUse/gates.ts:30 — Computer Use 门控
  - utils/computerUse/wrapper.tsx:16 — 包装器引用
  - services/mcp/client.ts:240 — MCP 客户端引用

### tengu_marble_fox
- 类型: Boolean Gate
- 位置: utils/attachments.ts:3935
- 用途: 附件处理功能开关
- 控制功能: 控制附件处理的增强行为
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/attachments.ts:3935 — 附件处理开关

### tengu_marble_sandcastle
- 类型: Boolean Gate
- 位置: utils/fastMode.ts:91
- 用途: 快速模式功能开关
- 控制功能: 控制快速模式的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/fastMode.ts:91 — 快速模式开关

### tengu_max_version_config
- 类型: Dynamic Config (JSON)
- 位置: utils/autoUpdater.ts:131
- 用途: 自动更新版本限制配置
- 控制功能: 控制自动更新的最大允许版本（kill switch）
- 默认值: {} (无限制)
- 员工专属: NO
- 引用位置:
  - utils/autoUpdater.ts:131 — 版本限制配置
  - services/analytics/growthbook.ts:324 — kill switch 问题说明

### tengu_miraculo_the_bard
- 类型: Boolean Gate
- 位置: main.tsx:2357
- 用途: 后台刷新功能开关
- 控制功能: 控制后台刷新功能的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - main.tsx:2357 — 后台刷新开关

### tengu_moth_copse
- 类型: Boolean Gate
- 位置: utils/claudemd.ts:1146
- 用途: 记忆预取功能开关
- 控制功能: 控制 findRelevantMemories 预取功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/claudemd.ts:1137 — 预取说明
  - utils/claudemd.ts:1146 — 开关读取
  - services/extractMemories/extractMemories.ts:367 — 记忆提取引用
  - utils/attachments.ts:2367 — 附件引用

### tengu_onyx_plover
- 类型: Dynamic Config (JSON)
- 位置: services/autoDream/config.ts:17
- 用途: Auto Dream 功能配置
- 控制功能: 控制 Auto Dream（自动梦境/后台思考）功能的阈值和参数
- 默认值: (内置默认阈值)
- 员工专属: NO
- 引用位置:
  - services/autoDream/config.ts:11 — 显式设置时覆盖说明
  - services/autoDream/config.ts:17 — 配置名
  - services/autoDream/autoDream.ts:69 — 阈值来源说明
  - services/autoDream/autoDream.ts:76 — 配置名

### tengu_otk_slot_v1
- 类型: Boolean Gate
- 位置: services/api/claude.ts:3396
- 用途: OTK Slot v1 功能开关
- 控制功能: 控制 OTK (One-Time Key) Slot v1 功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/api/claude.ts:3396 — OTK Slot 开关
  - query.ts:1196 — 查询引用

### tengu_paper_halyard
- 类型: Boolean Gate
- 位置: utils/claudemd.ts:1159
- 用途: CLAUDE.md 处理增强功能
- 控制功能: 控制 CLAUDE.md 文件处理的增强行为
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/claudemd.ts:1159 — CLAUDE.md 增强
  - utils/attachments.ts:1824 — 附件引用

### tengu_passport_quail
- 类型: Boolean Gate
- 位置: services/extractMemories/extractMemories.ts:536
- 用途: 记忆提取功能开关
- 控制功能: 控制自动记忆提取功能的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/extractMemories/extractMemories.ts:536 — 提取功能开关

### tengu_pebble_leaf_prune
- 类型: Boolean Gate
- 位置: utils/sessionStorage.ts:3731
- 用途: 会话存储修剪功能
- 控制功能: 控制会话存储的修剪/清理行为
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/sessionStorage.ts:3731 — 修剪开关

### tengu_plum_vx3
- 类型: Boolean Gate
- 位置: tools/WebSearchTool/WebSearchTool.ts:263
- 用途: Web 搜索功能开关
- 控制功能: 控制 Web 搜索工具的增强功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - tools/WebSearchTool/WebSearchTool.ts:263 — 搜索开关

### tengu_post_compact_file_restore_success / tengu_post_compact_file_restore_error
- 类型: (事件名，非 Flag)
- 说明: 这两个是 compact 操作后文件恢复的事件名称，不是 Feature Flag

### tengu_prompt_cache_1h_config
- 类型: Dynamic Config (JSON)
- 位置: services/api/claude.ts:421
- 用途: Prompt 缓存 1 小时配置
- 控制功能: 控制 Prompt 缓存的 1 小时窗口配置
- 默认值: {} (空配置)
- 员工专属: NO
- 引用位置:
  - services/api/claude.ts:421 — 缓存配置

### tengu_quartz_lantern
- 类型: Boolean Gate
- 位置: tools/FileEditTool/FileEditTool.ts:548
- 用途: 文件编辑差异计算功能
- 控制功能: 控制文件编辑工具的差异计算和显示
- 默认值: false
- 员工专属: NO
- 引用位置:
  - tools/FileEditTool/FileEditTool.ts:548 — 编辑差异开关
  - tools/FileWriteTool/FileWriteTool.ts:347 — 写入差异开关

### tengu_quiet_fern
- 类型: Boolean Gate
- 位置: services/mcp/vscodeSdkMcp.ts:91
- 用途: VSCode SDK 静默模式开关
- 控制功能: 控制 VSCode SDK MCP 的静默行为
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/mcp/vscodeSdkMcp.ts:91 — 静默模式开关

### tengu_read_dedup_killswitch
- 类型: Boolean Gate
- 位置: tools/FileReadTool/FileReadTool.ts:537
- 用途: 文件读取去重 killswitch
- 控制功能: 禁用文件读取的去重功能
- 默认值: false (不去重)
- 员工专属: NO
- 引用位置:
  - tools/FileReadTool/FileReadTool.ts:537 — 去重 killswitch

### tengu_remote_backend
- 类型: Boolean Gate
- 位置: main.tsx:3414
- 用途: 远程 TUI 后端功能开关
- 控制功能: 控制远程 TUI 后端的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - main.tsx:3414 — 远程 TUI 开关

### tengu_sandbox_disabled_commands
- 类型: Dynamic Config (JSON)
- 位置: tools/BashTool/shouldUseSandbox.ts:27
- 用途: 沙箱禁用命令配置
- 控制功能: 定义在沙箱中禁用的命令和子字符串列表
- 默认值: { commands: [], substrings: [] }
- 员工专属: NO
- 引用位置:
  - tools/BashTool/shouldUseSandbox.ts:27 — 禁用命令配置
  - tools/BashTool/BashTool.tsx:342 — 配置说明

### tengu_satin_quoll
- 类型: Dynamic Config (JSON)
- 位置: utils/toolResultStorage.ts:43
- 用途: 工具结果持久化阈值覆盖
- 控制功能: 控制工具结果持久化的阈值（包括 mcp_tool 的 token 限制）
- 默认值: {} (使用内置阈值)
- 员工专属: NO
- 引用位置:
  - utils/toolResultStorage.ts:43 — 阈值覆盖标志
  - utils/toolResultStorage.ts:61 — 安全说明
  - utils/mcpValidation.ts:21 — MCP 工具 token 限制
  - utils/mcpValidation.ts:37 — 配置读取

### tengu_scratch
- 类型: Boolean Gate
- 位置: coordinator/coordinatorMode.ts:26
- 用途: Scratch Pad 功能开关
- 控制功能: 控制协调器模式和文件系统权限的 Scratch Pad 功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - coordinator/coordinatorMode.ts:26 — 协调器模式开关
  - utils/permissions/filesystem.ts:296 — 功能说明
  - utils/permissions/filesystem.ts:299 — 文件系统权限开关

### tengu_sessions_elevated_auth_enforcement
- 类型: Boolean Gate (Security)
- 位置: bridge/trustedDevice.ts:33
- 用途: 会话增强认证强制执行
- 控制功能: 控制是否强制执行增强认证（受信任设备检查）
- 默认值: false
- 员工专属: NO
- 引用位置:
  - bridge/trustedDevice.ts:33 — 受信任设备门控
  - bridge/bridgeApi.ts:33 — API 引用
  - main.tsx:2289 — 自门控说明

### tengu_session_memory
- 类型: Boolean Gate
- 位置: services/SessionMemory/sessionMemory.ts:81
- 用途: 会话记忆功能开关
- 控制功能: 控制会话记忆（Session Memory）功能的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/SessionMemory/sessionMemory.ts:81 — 会话记忆开关
  - services/compact/sessionMemoryCompact.ts:413 — 压缩引用

### tengu_slate_heron
- 类型: Dynamic Config
- 位置: services/compact/timeBasedMCConfig.ts:40
- 用途: 基于时间的微压缩配置
- 控制功能: 控制基于时间的微压缩（Micro Compact）参数
- 默认值: (内置默认)
- 员工专属: NO
- 引用位置:
  - services/compact/timeBasedMCConfig.ts:40 — 时间配置

### tengu_slate_prism
- 类型: Boolean Gate
- 位置: cli/print.ts:2906
- 用途: 输出格式化增强功能
- 控制功能: 控制输出格式化的增强行为
- 默认值: true (cli/print.ts), false (utils/betas.ts)
- 员工专属: NO
- 引用位置:
  - cli/print.ts:2906 — 输出格式化开关
  - utils/betas.ts:295 — beta 功能开关

### tengu_slate_thimble
- 类型: Boolean Gate
- 位置: memdir/paths.ts:75
- 用途: 非交互式提取功能开关
- 控制功能: 控制非交互式提取的端到端行为
- 默认值: false
- 员工专属: NO
- 引用位置:
  - cli/print.ts:966 — 非交互式提取说明
  - memdir/paths.ts:75 — 提取开关

### tengu_slim_subagent_claudemd
- 类型: Boolean Gate
- 位置: tools/AgentTool/runAgent.ts:393
- 用途: 子代理精简 CLAUDE.md 功能
- 控制功能: 控制 subagent 是否加载精简版 CLAUDE.md（killswitch，默认启用精简）
- 默认值: true (启用精简)
- 员工专属: NO
- 引用位置:
  - tools/AgentTool/loadAgentsDir.ts:131 — 34M+ Explore spawns 说明
  - tools/AgentTool/runAgent.ts:389 — killswitch 说明
  - tools/AgentTool/runAgent.ts:393 — 开关读取

### tengu_sm_compact
- 类型: Boolean Gate
- 位置: services/compact/sessionMemoryCompact.ts:417
- 用途: 会话记忆压缩功能开关
- 控制功能: 控制会话记忆的压缩功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/compact/sessionMemoryCompact.ts:417 — 压缩开关

### tengu_sm_compact_config
- 类型: Dynamic Config (JSON)
- 位置: services/compact/sessionMemoryCompact.ts:111
- 用途: 会话记忆压缩配置
- 控制功能: 控制会话记忆压缩的详细参数
- 默认值: {} (空配置)
- 员工专属: NO
- 引用位置:
  - services/compact/sessionMemoryCompact.ts:111 — 压缩配置

### tengu_sm_config
- 类型: Dynamic Config (JSON)
- 位置: services/SessionMemory/sessionMemory.ts:90
- 用途: 会话记忆配置
- 控制功能: 控制会话记忆功能的详细参数
- 默认值: {} (空配置)
- 员工专属: NO
- 引用位置:
  - services/SessionMemory/sessionMemory.ts:90 — 记忆配置

### tengu_startup_perf
- 类型: Boolean Gate
- 位置: utils/startupProfiler.ts:191
- 用途: 启动性能分析开关
- 控制功能: 控制启动性能分析的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/startupProfiler.ts:191 — 性能分析开关
  - main.tsx:2734 — 慢连接器影响说明

### tengu_strap_foyer
- 类型: Boolean Gate
- 位置: services/settingsSync/index.ts:163
- 用途: 设置同步下载功能开关
- 控制功能: 控制是否允许设置同步下载
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/settingsSync/index.ts:163 — 下载同步开关

### tengu_streaming_tool_execution2
- 类型: Boolean Gate
- 位置: query/config.ts:34
- 用途: 流式工具执行 v2 功能开关
- 控制功能: 控制工具执行的流式处理（第二版）
- 默认值: false
- 员工专属: NO
- 引用位置:
  - query/config.ts:34 — 流式执行开关

### tengu_surreal_dali
- 类型: Boolean Gate
- 位置: tools/RemoteTriggerTool/RemoteTriggerTool.ts:59
- 用途: 远程触发工具功能开关
- 控制功能: 控制远程触发工具的增强功能
- 默认值: false
- 员工专属: NO
- 引用位置:
  - tools/RemoteTriggerTool/RemoteTriggerTool.ts:59 — 远程触发开关
  - skills/bundled/scheduleRemoteAgents.ts:333 — 远程代理引用

### tengu_terminal_panel
- 类型: Boolean Gate
- 位置: hooks/useGlobalKeybindings.tsx:212
- 用途: 终端面板功能开关
- 控制功能: 控制终端面板（Terminal Panel）的显示和交互
- 默认值: false
- 员工专属: NO
- 引用位置:
  - hooks/useGlobalKeybindings.tsx:212 — 全局快捷键引用
  - screens/REPL.tsx:1173 — REPL 终端侧边栏
  - components/Settings/Config.tsx:458 — 设置界面
  - components/PromptInput/PromptInputHelpMenu.tsx:132 — 帮助菜单

### tengu_terminal_sidebar
- 类型: Boolean Gate
- 位置: screens/REPL.tsx:1173
- 用途: 终端侧边栏功能开关
- 控制功能: 控制终端侧边栏的显示
- 默认值: false
- 员工专属: NO
- 引用位置:
  - screens/REPL.tsx:1173 — 侧边栏开关
  - components/Settings/Config.tsx:458 — 设置界面

### tengu_thinkback
- 类型: Boolean Gate
- 位置: commands/thinkback/index.ts:9
- 用途: Thinkback 命令功能开关
- 控制功能: 控制 /thinkback 和 /thinkback-play 命令的可用性
- 默认值: false
- 员工专属: NO
- 引用位置:
  - commands/thinkback/index.ts:9 — thinkback 开关
  - commands/thinkback-play/index.ts:11 — thinkback-play 开关

### tengu_tide_elm
- 类型: Dynamic Config (字符串)
- 位置: services/tips/tipRegistry.ts:522
- 用途: 提示系统 Tide Elm 实验
- 控制功能: 控制提示显示的策略变体
- 默认值: 'off'
- 员工专属: NO
- 引用位置:
  - services/tips/tipRegistry.ts:522 — 实验配置
  - services/tips/tipRegistry.ts:539 — 配置名

### tengu_timber_lark
- 类型: Dynamic Config (字符串)
- 位置: services/tips/tipRegistry.ts:573
- 用途: 提示系统 Timber Lark 实验
- 控制功能: 控制提示显示的策略变体
- 默认值: 'off'
- 员工专属: NO
- 引用位置:
  - services/tips/tipRegistry.ts:573 — 实验配置
  - services/tips/tipRegistry.ts:584 — 配置名

### tengu_tool_pear
- 类型: Boolean Gate
- 位置: utils/betas.ts:320
- 用途: 工具增强功能开关
- 控制功能: 控制工具 schema 的增强行为，影响工具 schema 缓存
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/betas.ts:320 — beta 功能开关
  - utils/api.ts:155 — API 引用
  - utils/toolSchemaCache.ts:6 — 缓存失效触发器
  - Tool.ts:470 — 工具说明引用

### tengu_trace_lantern
- 类型: Boolean Gate
- 位置: utils/telemetry/betaSessionTracing.ts:93
- 用途: Beta 会话追踪功能开关
- 控制功能: 控制 Beta 会话追踪遥测的启用
- 默认值: false
- 员工专属: NO
- 引用位置:
  - utils/telemetry/betaSessionTracing.ts:9 — 功能说明
  - utils/telemetry/betaSessionTracing.ts:76 — 白名单说明
  - utils/telemetry/betaSessionTracing.ts:93 — 开关读取

### tengu_turtle_carbon
- 类型: Boolean Gate
- 位置: utils/thinking.ts:23
- 用途: 思考模式功能开关
- 控制功能: 控制模型思考（thinking）模式的启用
- 默认值: true (启用)
- 员工专属: NO
- 引用位置:
  - utils/thinking.ts:23 — 思考模式开关

### tengu_ultraplan_model
- 类型: Dynamic Config (字符串/模型配置)
- 位置: commands/ultraplan.tsx:33
- 用途: Ultraplan 命令的模型选择
- 控制功能: 控制 /ultraplan 命令使用的模型
- 默认值: ALL_MODEL_CONFIGS.opus46.firstParty (Opus 4.6)
- 员工专属: NO
- 引用位置:
  - commands/ultraplan.tsx:33 — 模型配置

### tengu_vscode_cc_auth
- 类型: Boolean Gate
- 位置: services/mcp/vscodeSdkMcp.ts:96
- 用途: VSCode SDK CC 认证开关
- 控制功能: 控制 VSCode SDK 的 Claude Code 认证方式
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/mcp/vscodeSdkMcp.ts:96 — CC 认证开关

### tengu_vscode_onboarding
- 类型: Boolean Gate
- 位置: services/mcp/vscodeSdkMcp.ts:87
- 用途: VSCode SDK 引导流程开关
- 控制功能: 控制 VSCode SDK 的引导流程
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/mcp/vscodeSdkMcp.ts:87 — 引导开关

### tengu_vscode_review_upsell
- 类型: Boolean Gate
- 位置: services/mcp/vscodeSdkMcp.ts:84
- 用途: VSCode SDK Review 推介开关
- 控制功能: 控制 VSCode SDK 中代码审查功能的推介
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/mcp/vscodeSdkMcp.ts:84 — Review 推介开关

### tengu_willow_mode
- 类型: Dynamic Config (字符串)
- 位置: screens/REPL.tsx:3293
- 用途: Willow 模式配置
- 控制功能: 控制对话上下文加载策略（off/其他模式）
- 默认值: 'off'
- 员工专属: NO
- 引用位置:
  - screens/REPL.tsx:3293 — Willow 模式读取
  - screens/REPL.tsx:3949 — Willow 模式读取

### tengu_agent_list_attach
- 类型: Boolean Gate
- 位置: tools/AgentTool/prompt.ts:63
- 用途: Agent 列表附加功能
- 控制功能: 控制 Agent 列表是否附加到 prompt
- 默认值: false
- 员工专属: NO
- 引用位置:
  - tools/AgentTool/prompt.ts:63 — 列表附加开关

### tengu_anti_distill_fake_tool_injection
- 类型: Boolean Gate
- 位置: services/api/claude.ts:307
- 用途: 反蒸馏假工具注入
- 控制功能: 控制是否注入假工具定义以防止模型蒸馏
- 默认值: false
- 员工专属: NO
- 引用位置:
  - services/api/claude.ts:307 — 假工具注入开关

### tengu_tern_alloy
- 类型: Dynamic Config (字符串)
- 位置: services/tips/tipRegistry.ts:551
- 用途: 提示系统 Tern Alloy 实验
- 控制功能: 控制提示显示的策略变体
- 默认值: 'off'
- 员工专属: NO
- 引用位置:
  - services/tips/tipRegistry.ts:551 — 实验配置
  - services/tips/tipRegistry.ts:561 — 配置名

## 员工专属 (ant-only) Flag 汇总

以下 Flag 仅在 USER_TYPE === 'ant' 时有效或专门为员工设计：

1. **tengu_ant_model_override** — 员工模型覆盖配置
2. **tengu_explore_agent** — Explore Agent 模型选择（ant 运行时检查）
3. **tengu_kairos_cron** — 定时任务功能（注释中提到 ant-only 相关）
4. **tengu_kairos_cron_durable** — 持久化定时任务
5. **tengu_kairos_cron_config** — 定时任务抖动配置
6. **tengu_scratch** — Scratch Pad（协调器模式，可能 ant 优先）
7. **tengu_thinkback** — Thinkback 命令（可能 ant 优先）
8. **tengu_bridge_system_init** — Bridge 系统初始化
9. **tengu_cobalt_harbor** — CCR 自动连接
10. **tengu_ccr_mirror** — CCR 镜像功能

注：GrowthBook 的 env 覆盖（CLAUDE_INTERNAL_FC_OVERRIDES）和 config 覆盖（/config Gates tab）
仅对 ant 用户可用（代码中检查 process.env.USER_TYPE === 'ant'）。

## 用户属性

Flag 评估时使用的属性（来自 services/analytics/growthbook.ts GrowthBookUserAttributes）：

| 属性名 | 类型 | 说明 |
|--------|------|------|
| id | string | 用户设备 ID（deviceId），用于 GrowthBook 哈希分配 |
| sessionId | string | 当前会话 ID |
| deviceID | string | 设备 ID（与 id 相同） |
| platform | 'win32' \| 'darwin' \| 'linux' | 操作系统平台 |
| apiBaseUrlHost | string? | ANTHROPIC_BASE_URL 的主机名（非 api.anthropic.com 时） |
| organizationUUID | string? | 组织 UUID（OAuth 登录时） |
| accountUUID | string? | 账户 UUID（OAuth 登录时） |
| userType | string? | 用户类型（如 'ant' 表示员工） |
| subscriptionType | string? | 订阅类型（如 'pro', 'max'） |
| rateLimitTier | string? | 速率限制层级 |
| firstTokenTime | number? | 首次 token 时间（Unix 时间戳） |
| email | string? | 用户邮箱（ant 用户从 OAuth 配置获取） |
| appVersion | string? | 应用版本号 |
| github | GitHubActionsMetadata? | GitHub Actions 元数据（CI/CD 环境） |

### 缓存键属性（cacheKeyAttributes）
- id — 用户设备 ID
- organizationUUID — 组织 UUID（登录不同组织时重新获取）

### 刷新间隔
- 外部用户: 6 小时
- 员工 (ant): 20 分钟

## Flag 分类统计

### 按功能域分类

| 域 | Flag 数量 | 代表性 Flag |
|----|-----------|-------------|
| 分析/遥测 | 5 | tengu_frond_boric, tengu_log_datadog_events, tengu_event_sampling_config, tengu_1p_event_batch_config, tengu_startup_perf |
| Bridge/远程 | 12 | tengu_ccr_bridge, tengu_bridge_repl_v2, tengu_cobalt_harbor, tengu_ccr_mirror 等 |
| MCP/Channel | 5 | tengu_harbor, tengu_harbor_ledger, tengu_harbor_permissions, tengu_malort_pedway |
| 工具系统 | 10 | tengu_tool_pear, tengu_fgts, tengu_sandbox_disabled_commands, tengu_amber_wren 等 |
| Agent/多代理 | 6 | tengu_amber_stoat, tengu_hive_evidence, tengu_auto_background_agents, tengu_slim_subagent_claudemd |
| 压缩/记忆 | 8 | tengu_session_memory, tengu_sm_compact, tengu_compact_cache_prefix, tengu_moth_copse 等 |
| API/模型 | 6 | tengu_ant_model_override, tengu_streaming_tool_execution2, tengu_disable_streaming_to_non_streaming_fallback |
| UI/交互 | 8 | tengu_terminal_panel, tengu_terminal_sidebar, tengu_willow_mode, tengu_kairos_brief 等 |
| 安全/权限 | 4 | tengu_sessions_elevated_auth_enforcement, tengu_destructive_command_warning, tengu_attribution_header |
| 设置/同步 | 3 | tengu_enable_settings_sync_push, tengu_strap_foyer, tengu_keybinding_customization_release |
| 定时任务 | 3 | tengu_kairos_cron, tengu_kairos_cron_durable, tengu_kairos_cron_config |
| 实验/A-B测试 | 3 | tengu_tide_elm, tengu_tern_alloy, tengu_timber_lark |
| 其他 | 9 | tengu_lodestone_enabled, tengu_collage_kaleidoscope, tengu_trace_lantern 等 |
