# Claude Code 模型系统完整映射

> 分析日期: 2026-04-01
> 源码路径: utils/model/

---

## 1. 模型家族树

### 1.1 Opus 家族（最强推理能力）

| 内部 Key | firstParty ID | Bedrock ID | Vertex ID | Foundry ID | 来源 |
|----------|--------------|------------|-----------|------------|------|
| opus46 | claude-opus-4-6 | us.anthropic.claude-opus-4-6-v1 | claude-opus-4-6 | claude-opus-4-6 | configs.ts:72-77 |
| opus45 | claude-opus-4-5-20251101 | us.anthropic.claude-opus-4-5-20251101-v1:0 | claude-opus-4-5@20251101 | claude-opus-4-5 | configs.ts:65-70 |
| opus41 | claude-opus-4-1-20250805 | us.anthropic.claude-opus-4-1-20250805-v1:0 | claude-opus-4-1@20250805 | claude-opus-4-1 | configs.ts:58-63 |
| opus40 | claude-opus-4-20250514 | us.anthropic.claude-opus-4-20250514-v1:0 | claude-opus-4@20250514 | claude-opus-4 | configs.ts:51-56 |

**版本演进**: opus40 → opus41 → opus45 → opus46 (最新)

**当前默认 Opus**: opus46 (claude-opus-4-6)
- firstParty: opus46 (model.ts:115)
- 3P (Bedrock/Vertex/Foundry): opus46 (model.ts:113)

**Legacy Opus 重映射** (model.ts:538-554):
- claude-opus-4-20250514 → 当前默认 Opus (opus46)
- claude-opus-4-1-20250805 → 当前默认 Opus (opus46)
- claude-opus-4-0 → 当前默认 Opus (opus46)
- claude-opus-4-1 → 当前默认 Opus (opus46)
- 仅在 firstParty 提供商下生效，可通过 `CLAUDE_CODE_DISABLE_LEGACY_MODEL_REMAP=1` 禁用

### 1.2 Sonnet 家族（平衡性能）

| 内部 Key | firstParty ID | Bedrock ID | Vertex ID | Foundry ID | 来源 |
|----------|--------------|------------|-----------|------------|------|
| sonnet46 | claude-sonnet-4-6 | us.anthropic.claude-sonnet-4-6 | claude-sonnet-4-6 | claude-sonnet-4-6 | configs.ts:79-84 |
| sonnet45 | claude-sonnet-4-5-20250929 | us.anthropic.claude-sonnet-4-5-20250929-v1:0 | claude-sonnet-4-5@20250929 | claude-sonnet-4-5 | configs.ts:44-49 |
| sonnet40 | claude-sonnet-4-20250514 | us.anthropic.claude-sonnet-4-20250514-v1:0 | claude-sonnet-4@20250514 | claude-sonnet-4 | configs.ts:37-42 |
| sonnet37 | claude-3-7-sonnet-20250219 | us.anthropic.claude-3-7-sonnet-20250219-v1:0 | claude-3-7-sonnet@20250219 | claude-3-7-sonnet | configs.ts:9-14 |
| sonnet35 | claude-3-5-sonnet-20241022 | anthropic.claude-3-5-sonnet-20241022-v2:0 | claude-3-5-sonnet-v2@20241022 | claude-3-5-sonnet | configs.ts:16-21 |

**版本演进**: sonnet35 → sonnet37 → sonnet40 → sonnet45 → sonnet46 (最新)

**当前默认 Sonnet**:
- firstParty: sonnet46 (model.ts:127)
- 3P (Bedrock/Vertex/Foundry): sonnet45 (model.ts:125) — 3P 可能尚未部署 4.6

### 1.3 Haiku 家族（快速响应）

| 内部 Key | firstParty ID | Bedrock ID | Vertex ID | Foundry ID | 来源 |
|----------|--------------|------------|-----------|------------|------|
| haiku45 | claude-haiku-4-5-20251001 | us.anthropic.claude-haiku-4-5-20251001-v1:0 | claude-haiku-4-5@20251001 | claude-haiku-4-5 | configs.ts:30-35 |
| haiku35 | claude-3-5-haiku-20241022 | us.anthropic.claude-3-5-haiku-20241022-v1:0 | claude-3-5-haiku@20241022 | claude-3-5-haiku | configs.ts:23-28 |

**版本演进**: haiku35 → haiku45 (最新)

**当前默认 Haiku**: haiku45 (所有平台统一, model.ts:137)

### 1.4 ALL_MODEL_CONFIGS 注册表 (configs.ts:87-99)

```
haiku35  → CLAUDE_3_5_HAIKU_CONFIG
haiku45  → CLAUDE_HAIKU_4_5_CONFIG
sonnet35 → CLAUDE_3_5_V2_SONNET_CONFIG
sonnet37 → CLAUDE_3_7_SONNET_CONFIG
sonnet40 → CLAUDE_SONNET_4_CONFIG
sonnet45 → CLAUDE_SONNET_4_5_CONFIG
sonnet46 → CLAUDE_SONNET_4_6_CONFIG
opus40   → CLAUDE_OPUS_4_CONFIG
opus41   → CLAUDE_OPUS_4_1_CONFIG
opus45   → CLAUDE_OPUS_4_5_CONFIG
opus46   → CLAUDE_OPUS_4_6_CONFIG
```

共 11 个模型配置。

---

## 2. 别名映射表

### 2.1 系统别名 (aliases.ts:1-9)

| 别名 | 解析为 | 说明 | 来源 |
|------|--------|------|------|
| `sonnet` | getDefaultSonnetModel() | firstParty→sonnet46, 3P→sonnet45 | model.ts:461 |
| `opus` | getDefaultOpusModel() | →opus46 | model.ts:465 |
| `haiku` | getDefaultHaikuModel() | →haiku45 | model.ts:463 |
| `best` | getBestModel() → getDefaultOpusModel() | →opus46 | model.ts:467 |
| `sonnet[1m]` | getDefaultSonnetModel() + '[1m]' | Sonnet + 1M 上下文 | model.ts:461 |
| `opus[1m]` | getDefaultOpusModel() + '[1m]' | Opus + 1M 上下文 | model.ts:465 |
| `opusplan` | getDefaultSonnetModel() (默认), Opus (plan 模式) | plan 模式用 Opus，否则用 Sonnet | model.ts:459 |

### 2.2 模型家族别名 (aliases.ts:21)

| 家族别名 | 说明 |
|---------|------|
| `sonnet` | 通配符，允许任何 sonnet 版本 |
| `opus` | 通配符，允许任何 opus 版本 |
| `haiku` | 通配符，允许任何 haiku 版本 |

家族别名在 availableModels 白名单中作为通配符使用。当白名单中同时包含家族别名和具体版本时，具体版本优先。

### 2.3 [1m] 后缀机制

`[1m]` 可附加到任何模型别名后启用 1M 上下文窗口：
- `opus[1m]` → opus46 + 1M context
- `sonnet[1m]` → sonnet46 + 1M context
- `haiku[1m]` → haiku45 + 1M context (但 haiku 不支持 1M，实际无效)

**1M 支持的模型** (context.ts:43-49):
- `claude-sonnet-4` 系列 (sonnet40, sonnet45, sonnet46)
- `claude-opus-4-6` (opus46)

**注意**: Opus 4.0/4.1/4.5 不支持 1M 上下文。

---

## 3. 降级链 (Fallback Chain)

### 3.1 3P 降级建议 (validateModel.ts:144-158)

当模型在 3P 提供商上不可用时（NotFoundError），系统建议降级到旧版本：

```
opus-4-6 不可用 → opus41 (claude-opus-4-1-20250805)    (validateModel.ts:149-151)
sonnet-4-6 不可用 → sonnet45 (claude-sonnet-4-5-20250929) (validateModel.ts:152-154)
sonnet-4-5 不可用 → sonnet40 (claude-sonnet-4-20250514)   (validateModel.ts:155-157)
```

**注意**: 此降级仅对 3P 用户（Bedrock/Vertex/Foundry）生效，firstParty 用户不触发。

### 3.2 Legacy Opus 重映射 (model.ts:477-483)

firstParty 用户使用旧版 Opus 时，自动重映射到最新版：

```
claude-opus-4-20250514  → opus46  (model.ts:539)
claude-opus-4-1-20250805 → opus46  (model.ts:540)
claude-opus-4-0          → opus46  (model.ts:541)
claude-opus-4-1          → opus46  (model.ts:542)
```

可通过 `CLAUDE_CODE_DISABLE_LEGACY_MODEL_REMAP=1` 禁用。

### 3.3 opusplan 运行时降级 (model.ts:152-167)

- `opusplan` 别名在 plan 模式下使用 Opus，否则使用 Sonnet
- `haiku` 别名在 plan 模式下升级为 Sonnet

---

## 4. 废弃模型 (Deprecation)

### 4.1 废弃模型列表 (deprecation.ts:33-61)

| 模型匹配模式 | 显示名称 | firstParty 退役日 | Bedrock 退役日 | Vertex 退役日 | Foundry 退役日 |
|-------------|---------|------------------|---------------|-------------|--------------|
| `claude-3-opus` | Claude 3 Opus | 2026-01-05 | 2026-01-15 | 2026-01-05 | 2026-01-05 |
| `claude-3-7-sonnet` | Claude 3.7 Sonnet | 2026-02-19 | 2026-04-28 | 2026-05-11 | 2026-02-19 |
| `claude-3-5-haiku` | Claude 3.5 Haiku | 2026-02-19 | 未废弃 | 未废弃 | 未废弃 |

### 4.2 废弃策略

- 匹配方式：子字符串匹配（case-insensitive），如模型 ID 包含 `claude-3-opus` 即匹配
- 按提供商区分退役日期（Bedrock 通常延迟）
- 废弃警告格式：`⚠ {modelName} will be retired on {retirementDate}. Consider switching to a newer model.`
- 未在 configs.ts 中注册的模型（如 claude-3-opus）已从活跃模型列表中移除

---

## 5. 模型配置

### 5.1 上下文窗口 (context.ts)

| 条件 | 上下文窗口 | 来源 |
|------|-----------|------|
| 默认（所有模型） | 200,000 tokens | context.ts:9 |
| 带 `[1m]` 后缀 | 1,000,000 tokens | context.ts:70-71 |
| 支持 1M 的模型 + beta header | 1,000,000 tokens | context.ts:85-86 |
| Sonnet 4.6 + coral_reef 实验 | 1,000,000 tokens | context.ts:88-89 |
| Ant 内部模型 (contextWindow 字段) | 自定义 | context.ts:92-95 |
| API 返回的 max_input_tokens | API 值 | context.ts:74-76 |

### 5.2 最大输出 Token (context.ts:149-210)

| 模型 (canonical name) | 默认 max_tokens | 上限 max_tokens | 来源 |
|----------------------|----------------|----------------|------|
| opus-4-6 | 64,000 | 128,000 | context.ts:167-169 |
| sonnet-4-6 | 32,000 | 128,000 | context.ts:170-172 |
| opus-4-5, sonnet-4-*, haiku-4-* | 32,000 | 64,000 | context.ts:173-179 |
| opus-4-1, opus-4 | 32,000 | 32,000 | context.ts:180-182 |
| claude-3-opus | 4,096 | 4,096 | context.ts:183-185 |
| claude-3-sonnet | 8,192 | 8,192 | context.ts:186-188 |
| claude-3-haiku | 4,096 | 4,096 | context.ts:189-191 |
| 3-5-sonnet, 3-5-haiku | 8,192 | 8,192 | context.ts:192-194 |
| 3-7-sonnet | 32,000 | 64,000 | context.ts:195-197 |
| 其他/未知 | 32,000 | 64,000 | context.ts:199-200 |

**注意**: API 返回的 `max_tokens` 能力可覆盖上述上限值 (context.ts:203-207)。

### 5.3 其他常量 (context.ts)

| 常量 | 值 | 说明 |
|------|-----|------|
| COMPACT_MAX_OUTPUT_TOKENS | 20,000 | 压缩操作最大输出 |
| CAPPED_DEFAULT_MAX_TOKENS | 8,000 | slot 预留优化上限 |
| ESCALATED_MAX_TOKENS | 64,000 | 重试时的升级上限 |

---

## 6. 默认模型选择策略 (model.ts:178-200)

### 6.1 按用户类型

| 用户类型 | 默认模型 | 说明 |
|---------|---------|------|
| Ant (内部) | defaultModel (flag config) 或 opus46[1m] | model.ts:180-185 |
| Max 订阅 | opus46 (+ [1m] 如果启用合并) | model.ts:188-189 |
| Team Premium | opus46 (+ [1m] 如果启用合并) | model.ts:192-194 |
| Pro / Team Standard / Enterprise / PAYG | sonnet46 (1P) 或 sonnet45 (3P) | model.ts:197-199 |

### 6.2 Opus 1M 合并条件 (model.ts:314-332)

`isOpus1mMergeEnabled()` 在以下条件全部满足时返回 true：
- 1M 上下文未被禁用
- 用户不是 Pro 订阅者
- 提供商是 firstParty
- 订阅类型已知（非 null）

### 6.3 模型选择优先级 (model.ts:56-60)

1. `/model` 命令的会话内覆盖（最高优先级）
2. `--model` 启动参数
3. `ANTHROPIC_MODEL` 环境变量
4. 用户设置中的 model 字段
5. 内置默认值

---

## 7. 提供商系统 (providers.ts)

### 7.1 API 提供商类型

| 提供商 | 环境变量触发 | 说明 |
|--------|------------|------|
| `firstParty` | (默认) | Anthropic 官方 API |
| `bedrock` | CLAUDE_CODE_USE_BEDROCK=1 | AWS Bedrock |
| `vertex` | CLAUDE_CODE_USE_VERTEX=1 | Google Vertex AI |
| `foundry` | CLAUDE_CODE_USE_FOUNDRY=1 | Azure Foundry |

### 7.2 模型 ID 格式差异

| 提供商 | 格式示例 |
|--------|---------|
| firstParty | `claude-opus-4-6` |
| bedrock | `us.anthropic.claude-opus-4-6-v1` (跨区域) 或 `anthropic.claude-3-5-sonnet-20241022-v2:0` (基础) |
| vertex | `claude-opus-4-6` |
| foundry | `claude-opus-4-6` (用户自定义部署 ID) |

### 7.3 Bedrock 跨区域前缀 (bedrock.ts:189)

支持的前缀: `us`, `eu`, `apac`, `global`

子代理继承父代理的区域前缀，确保 IAM 权限一致性。

---

## 8. 内部模型 (Ant-Only)

### 8.1 Ant 模型系统 (antModels.ts)

Ant（Anthropic 内部员工）可通过 GrowthBook feature flag `tengu_ant_model_override` 获取额外的内部模型：

```typescript
type AntModel = {
  alias: string          // 用户可输入的别名
  model: string          // 实际模型 ID（可能是代号如 capybara-v2-fast）
  label: string          // 显示名称
  description?: string   // 描述
  defaultEffortValue?: number
  defaultEffortLevel?: EffortLevel
  contextWindow?: number  // 自定义上下文窗口大小
  defaultMaxTokens?: number
  upperMaxTokensLimit?: number
  alwaysOnThinking?: boolean  // 强制启用 adaptive thinking
}
```

### 8.2 Ant 模型覆盖配置

```typescript
type AntModelOverrideConfig = {
  defaultModel?: string                    // 覆盖默认模型
  defaultModelEffortLevel?: EffortLevel    // 覆盖默认 effort
  defaultSystemPromptSuffix?: string       // 追加系统提示
  antModels?: AntModel[]                   // 额外可用模型列表
  switchCallout?: AntModelSwitchCalloutConfig  // 模型切换提示
}
```

### 8.3 Ant 模型解析 (antModels.ts:51-63)

- 通过 `resolveAntModel()` 解析
- 匹配方式：alias 精确匹配 或 模型 ID 子字符串包含
- 代号在构建时通过 `scripts/excluded-strings.txt` 防止泄露到外部版本

---

## 9. 模型能力覆盖 (3P) (modelSupportOverrides.ts)

### 9.1 环境变量覆盖

3P 用户可通过以下环境变量指定固定模型和能力：

| 环境变量 | 说明 |
|---------|------|
| ANTHROPIC_DEFAULT_OPUS_MODEL | 固定 Opus 模型 ID |
| ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES | Opus 支持的能力列表 |
| ANTHROPIC_DEFAULT_SONNET_MODEL | 固定 Sonnet 模型 ID |
| ANTHROPIC_DEFAULT_SONNET_MODEL_SUPPORTED_CAPABILITIES | Sonnet 支持的能力列表 |
| ANTHROPIC_DEFAULT_HAIKU_MODEL | 固定 Haiku 模型 ID |
| ANTHROPIC_DEFAULT_HAIKU_MODEL_SUPPORTED_CAPABILITIES | Haiku 支持的能力列表 |

### 9.2 可覆盖的能力

| 能力 | 说明 |
|------|------|
| `effort` | 支持 effort 参数 |
| `max_effort` | 支持最大 effort |
| `thinking` | 支持 thinking |
| `adaptive_thinking` | 支持自适应 thinking |
| `interleaved_thinking` | 支持交错 thinking |

---

## 10. 模型白名单系统 (modelAllowlist.ts)

### 10.1 匹配层级

1. **家族别名** (`opus`, `sonnet`, `haiku`) — 通配整个家族
   - 但如果白名单中同时有该家族的具体版本，家族通配符被忽略
2. **版本前缀** (`opus-4-5`, `claude-opus-4-5`) — 匹配该版本的所有构建
3. **完整模型 ID** (`claude-opus-4-5-20251101`) — 精确匹配

### 10.2 别名双向解析

白名单同时检查：
- 输入别名解析后的完整名称
- 白名单中别名解析后的名称是否匹配输入

---

## 11. Agent 模型系统 (agent.ts)

### 11.1 子代理模型选项

| 选项 | 说明 |
|------|------|
| `sonnet` | 平衡性能 - 适合大多数代理 |
| `opus` | 最强推理 - 适合复杂任务 |
| `haiku` | 快速高效 - 适合简单任务 |
| `inherit` | 继承父线程模型（默认） |

### 11.2 子代理模型解析逻辑

1. 环境变量 `CLAUDE_CODE_SUBAGENT_MODEL` 优先
2. 工具指定的模型（如 skill 的 `model:` 字段）
3. 代理配置的模型
4. `inherit` → 使用父线程模型（经 getRuntimeMainLoopModel 解析）

### 11.3 家族匹配优化 (agent.ts:110-122)

当子代理使用家族别名（如 `opus`）且父模型属于同一家族时，直接继承父模型而非重新解析。防止意外降级。

---

## 12. 上下文升级检查 (contextWindowUpgradeCheck.ts)

当用户使用 `opus` 或 `sonnet` 别名且满足 1M 访问条件时，提示升级：

| 当前别名 | 升级目标 | 倍率 |
|---------|---------|------|
| `opus` | `opus[1m]` | 5x |
| `sonnet` | `sonnet[1m]` | 5x |

---

## 13. 模型验证 (validateModel.ts)

### 13.1 验证流程

1. 空模型名 → 无效
2. 检查 availableModels 白名单
3. 已知别名 → 直接有效
4. ANTHROPIC_CUSTOM_MODEL_OPTION → 直接有效
5. 缓存命中 → 有效
6. 发送最小 API 请求验证（max_tokens=1, "Hi"）
7. NotFoundError → 无效 + 降级建议
8. 其他错误 → 相应错误消息

### 13.2 自定义模型

环境变量 `ANTHROPIC_CUSTOM_MODEL_OPTION` 允许用户添加自定义模型选项，跳过 API 验证。

---

## 14. Canonical Name 映射 (model.ts:217-270)

将完整模型 ID 映射为简短规范名称（跨提供商统一）：

| 输入模式 | 规范名称 |
|---------|---------|
| 包含 `claude-opus-4-6` | `claude-opus-4-6` |
| 包含 `claude-opus-4-5` | `claude-opus-4-5` |
| 包含 `claude-opus-4-1` | `claude-opus-4-1` |
| 包含 `claude-opus-4` (非上述) | `claude-opus-4` |
| 包含 `claude-sonnet-4-6` | `claude-sonnet-4-6` |
| 包含 `claude-sonnet-4-5` | `claude-sonnet-4-5` |
| 包含 `claude-sonnet-4` (非上述) | `claude-sonnet-4` |
| 包含 `claude-haiku-4-5` | `claude-haiku-4-5` |
| 包含 `claude-3-7-sonnet` | `claude-3-7-sonnet` |
| 包含 `claude-3-5-sonnet` | `claude-3-5-sonnet` |
| 包含 `claude-3-5-haiku` | `claude-3-5-haiku` |
| 包含 `claude-3-opus` | `claude-3-opus` |
| 包含 `claude-3-sonnet` | `claude-3-sonnet` |
| 包含 `claude-3-haiku` | `claude-3-haiku` |

**匹配顺序很重要**：更具体的版本优先检查（4-5 在 4 之前）。

---

## 15. 模型选项展示 (modelOptions.ts)

### 15.1 按用户类型的模型选择器

| 用户类型 | 可见模型选项 |
|---------|------------|
| Ant (内部) | Default + Ant 专有模型 + Opus 1M + Sonnet + Sonnet 1M + Haiku |
| Max / Team Premium | Default (Opus) + Opus 1M (条件) + Sonnet + Sonnet 1M (条件) + Haiku |
| Pro / Team Standard / Enterprise | Default (Sonnet) + Sonnet 1M (条件) + Opus/Opus 1M + Haiku |
| PAYG 1P | Default (Sonnet) + Sonnet 1M (条件) + Opus/Opus 1M + Haiku |
| PAYG 3P | Default (Sonnet 4.5) + Sonnet 4.6/Sonnet 1M + Opus 4.1/Opus 4.6/Opus 1M + Haiku |

### 15.2 新版本提示

当用户固定了旧版本模型时，模型选择器会显示 "Newer version available · select {alias} for {currentVersion}" 提示。

---

## 16. 环境变量汇总

| 环境变量 | 用途 | 来源 |
|---------|------|------|
| ANTHROPIC_MODEL | 覆盖默认模型 | model.ts:69 |
| ANTHROPIC_SMALL_FAST_MODEL | 覆盖快速模型 | model.ts:37 |
| ANTHROPIC_DEFAULT_OPUS_MODEL | 3P 固定 Opus 模型 | model.ts:106 |
| ANTHROPIC_DEFAULT_SONNET_MODEL | 3P 固定 Sonnet 模型 | model.ts:120 |
| ANTHROPIC_DEFAULT_HAIKU_MODEL | 3P 固定 Haiku 模型 | model.ts:132 |
| ANTHROPIC_CUSTOM_MODEL_OPTION | 自定义模型选项 | validateModel.ts:45 |
| CLAUDE_CODE_USE_BEDROCK | 启用 Bedrock | providers.ts:7 |
| CLAUDE_CODE_USE_VERTEX | 启用 Vertex | providers.ts:8 |
| CLAUDE_CODE_USE_FOUNDRY | 启用 Foundry | providers.ts:9 |
| CLAUDE_CODE_DISABLE_1M_CONTEXT | 禁用 1M 上下文 | context.ts:32 |
| CLAUDE_CODE_DISABLE_LEGACY_MODEL_REMAP | 禁用旧模型重映射 | model.ts:553 |
| CLAUDE_CODE_SUBAGENT_MODEL | 覆盖子代理模型 | agent.ts:43 |
| CLAUDE_CODE_MAX_CONTEXT_TOKENS | Ant: 覆盖上下文窗口 | context.ts:61 |
| USER_TYPE=ant | 启用内部模型 | antModels.ts:35 |
