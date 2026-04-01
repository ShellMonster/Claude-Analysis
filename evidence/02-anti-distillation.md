# Anti-distillation 反蒸馏机制分析

## 代码位置
- 注入点: services/api/claude.ts:272-331 (getExtraBodyParams 函数)
- 反蒸馏注入: services/api/claude.ts:301-313
- API 调用注入: services/api/claude.ts:1557, 1723 (extraBodyParams 展开到请求体)
- 检测逻辑: 服务端检测（API 端），客户端仅注入参数
- 上报点: 无独立上报逻辑（通过 API 请求本身传递，服务端负责检测）

## 注入机制

### 函数名: getExtraBodyParams
- 位置: services/api/claude.ts:272
- 签名: `export function getExtraBodyParams(betaHeaders?: string[]): JsonObject`

### 返回值内容
函数返回一个 JSON 对象，包含以下可能的字段：
1. **用户自定义参数**: 从 `CLAUDE_CODE_EXTRA_BODY` 环境变量解析的 JSON 对象
2. **anti_distillation**: `['fake_tools']` — 反蒸馏标记数组
3. **anthropic_beta**: beta headers 数组（合并用户自定义和传入的 betaHeaders）

### 触发条件（三重门控）
注入 `anti_distillation: ['fake_tools']` 需要同时满足以下所有条件：

```typescript
// 条件1: GrowthBook feature flag 开启
feature('ANTI_DISTILLATION_CC') === true

// 条件2: CLI 入口点（非 SDK/VSCode 等）
process.env.CLAUDE_CODE_ENTRYPOINT === 'cli'

// 条件3: 仅限第一方 API（firstParty 或 foundry）
shouldIncludeFirstPartyOnlyBetas() === true
// 即: getAPIProvider() === 'firstParty' || getAPIProvider() === 'foundry'
// 且: !isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS)

// 条件4: GrowthBook 实验分组开启
getFeatureValue_CACHED_MAY_BE_STALE('tengu_anti_distill_fake_tool_injection', false) === true
```

### 注入方式
`getExtraBodyParams()` 的返回值通过展开运算符注入到 API 请求体中：
- services/api/claude.ts:1723 — `...extraBodyParams`（主请求构建）
- services/api/claude.ts:562 — `...getExtraBodyParams()`（API key 验证请求）
- services/tokenEstimation.ts:309 — `...getExtraBodyParams()`（token 估算）

## fakeToolDefinition

### 重要发现：客户端源码中不存在 fakeToolDefinition
在本次源码逆向中，**未找到名为 `fakeToolDefinition` 的函数或变量定义**。

搜索范围：
- 全项目 `*.ts` 文件: 无匹配
- 全项目 `*.js` 文件: 无匹配
- 搜索关键词: `fakeToolDefinition`, `fake_tool`, `fakeTool`

### 实际存在的机制
源码中的反蒸馏机制**不使用客户端定义的 fake tool**。相反，它通过以下方式工作：

1. **客户端发送信号**: `anti_distillation: ['fake_tools']` 作为请求体参数
2. **服务端注入 fake tools**: API 服务端收到此信号后，在 prompt 中注入虚假的 tool 定义
3. **服务端检测**: 如果模型响应中使用了这些 fake tools，说明该模型可能是通过蒸馏获得的

这种设计意味着：
- fake tool 的具体定义在**服务端**，不在客户端源码中
- 客户端仅负责发送 opt-in 信号
- 检测逻辑完全在服务端执行

## 检测逻辑

### 检测方式
服务端检测（客户端无检测逻辑）。工作原理推测：

1. API 服务端收到带有 `anti_distillation: ['fake_tools']` 的请求
2. 服务端在 system prompt 或 tools 列表中注入一个或多个**虚假的 tool 定义**
3. 这些 fake tools 的名称和描述是精心设计的，正常使用中不应被调用
4. 如果模型响应中包含对这些 fake tools 的调用，说明：
   - 该模型可能在训练数据中见过类似的 tool 使用模式
   - 存在蒸馏/套壳的可能性

### 判断标准
- 客户端源码中**不包含**判断标准
- 所有检测逻辑在 Anthropic API 服务端
- 客户端仅负责 opt-in 信号发送

## 相关反蒸馏机制

### 1. Streamlined Transform（蒸馏抵抗输出格式）
- 文件: utils/streamlinedTransform.ts:1-9
- 描述: "distillation-resistant" 输出格式
- 功能: 对 SDK 输出进行转换，保留文本消息但汇总 tool 调用（仅保留计数），省略 thinking 内容
- 目的: 使 SDK 输出不适合用于蒸馏训练数据

### 2. Connector Text Summarization（连接器文本摘要）
- 文件: utils/betas.ts:279-298
- 描述: "server-side connector-text summarization (anti-distillation)"
- 功能: API 在 tool 调用之间缓冲 assistant 文本，生成摘要并附带签名
- 条件: 仅限 ant 用户（Anthropic 内部），需要 firstParty + GrowthBook feature `tengu_slate_prism`
- 目的: 通过摘要替换原始文本，减少可用于蒸馏的高质量训练数据

## 遥测上报

### 是否上报: 间接上报
- **无独立上报事件**: 没有专门的 `reportAntiDistill` 或类似遥测事件
- **通过 API 请求传递**: `anti_distillation` 参数随每次 API 请求发送到服务端
- **服务端负责检测和记录**: 检测结果由 API 服务端处理
- **Prompt Cache Break Detection**: services/api/promptCacheBreakDetection.ts 中会记录 `extraBodyParams` 的哈希值变化（包括 `anti_distillation` 字段），用于检测缓存失效，但这不是专门的反蒸馏上报

### 相关遥测
- `extraBodyHash` (promptCacheBreakDetection.ts:59-61): 哈希 getExtraBodyParams() 的返回值，用于检测参数变化导致的缓存失效
- `extraBodyChanged` (promptCacheBreakDetection.ts:83): 标记 extraBodyParams 是否发生变化

## 结论

### 是否用于反蒸馏: YES
该机制**明确用于反蒸馏**，代码注释直接标注为 "Anti-distillation"。

### 机制总结
1. **客户端角色**: 仅发送 opt-in 信号 `anti_distillation: ['fake_tools']`
2. **服务端角色**: 注入 fake tools 并检测模型是否调用它们
3. **设计哲学**: 检测逻辑完全在服务端，客户端无法被逆向工程绕过

### 对非官方模型用户的影响
- **第一方用户 (firstParty/foundry)**: 如果 GrowthBook feature flag 开启，请求会携带反蒸馏信号
- **Bedrock 用户**: 不受影响（`shouldIncludeFirstPartyOnlyBetas()` 返回 false）
- **第三方代理/套壳用户**: 不受直接影响，因为：
  1. 反蒸馏信号仅在 firstParty/foundry 渠道发送
  2. fake tool 注入和检测在服务端
  3. 第三方代理不会收到 fake tools
- **SDK 用户**: 不受影响（`CLAUDE_CODE_ENTRYPOINT !== 'cli'`）

### 架构图
```
客户端 (Claude Code CLI)
  │
  ├─ getExtraBodyParams()
  │    ├─ 条件检查: ANTI_DISTILLATION_CC feature flag
  │    ├─ 条件检查: CLI 入口点
  │    ├─ 条件检查: firstParty/foundry provider
  │    ├─ 条件检查: tengu_anti_distill_fake_tool_injection GrowthBook flag
  │    └─ 注入: anti_distillation: ['fake_tools']
  │
  └─ API 请求 (包含 anti_distillation 参数)
       │
       ▼
服务端 (Anthropic API)
  │
  ├─ 读取 anti_distillation 参数
  ├─ 注入 fake tool 定义到 prompt
  ├─ 模型生成响应
  ├─ 检测是否调用了 fake tools
  └─ 记录检测结果（服务端逻辑，客户端不可见）
```

### 补充发现
- `feature()` 函数来自 `bun:bundle`（编译时注入的 bundle），不在源码中定义
- `getFeatureValue_CACHED_MAY_BE_STALE()` 来自 GrowthBook A/B 测试框架，值由服务端下发
- 反蒸馏机制是**渐进式推出**的，通过 GrowthBook feature flag 控制，可以按用户分组灰度发布
