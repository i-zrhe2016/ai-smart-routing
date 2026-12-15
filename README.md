# Codex Smart Routing

面向 Magpie 的 Codex 智能模型路由配置，根据任务复杂度和风险分配模型与推理强度，兼顾成本、质量和返工次数。

## 方案一：Codex 路由表

| 任务 | 模型 | 推理强度 |
| --- | --- | --- |
| 代码阅读、信息提取、文档生成 | GPT-6 Luna | High |
| 简单修改、测试、低风险执行 | GPT-6 Luna | Max |
| 日常功能开发、UI、API（默认） | GPT-6.2 Sol | Medium |
| 需求分析、规划、排障、性能优化 | GPT-6.2 Sol | High |
| 深度审查、复杂重构、反复失败的问题 | GPT-6.2 Sol | XHigh |
| 核心架构、高风险技术决策 | GPT-6.3 Astra | Medium |
| 极复杂工程问题、疑难问题升级 | GPT-6.3 Astra | High |

分类器：`codex/gpt-6.2-sol`。

GPT-6.3 Astra 已替换 GPT-6.2 Astra；Sol 保持 6.2，Luna 保持原版本。

## 使用方法

1. 按需获取 [Codex](routing.json)、[Claude](claude-routing.json)、[DeepSeek + Claude](deepseek-claude-routing.json) 或 [Astra + Sol Medium](astra-sol-medium-routing.json) 配置。
2. 核对 Magpie 中可用的模型 ID 和推理强度。
3. 在支持 routing-group JSON 的 Magpie 版本中导入配置，测试各类任务的实际路由结果。

## 设计原则（方案一、二）

- 优化任务成功完成的总成本，而非仅追求最低 Token 单价。
- 默认建议 Sol Medium；将明确的低风险任务交给 Luna，关键规划和复杂问题使用更强模型。
- 减少不必要的模型切换，避免潜在的缓存失效和重复上下文成本。
- 失败后升级模型，但必须由客户端或用户提供失败上下文；此 JSON 本身不实现自动重试或验证机制。
- 涉及生产环境、权限、安全或不可逆操作时，不应仅依据任务名称降低推理强度。

## 参考资料

- [OpenAI Model selection](https://developers.openai.com/api/docs/guides/model-selection)：推荐从 Sol Medium 开始评估多数 API 工作流，并建议多数 Codex 任务从 Sol 开始。
- [OpenAI GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra)：官方 API 支持 `medium`、`high` 等推理档位。
- [OpenAI GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna)：官方 API 支持 `high`、`xhigh` 和 `max` 等推理档位。
- [Reddit: Specialist model workflow](https://www.reddit.com/r/codex/comments/1y37fwm/)：用户分享 Luna Max 执行、Sol 开发与审查、Astra 高风险验收的工作流。
- [Reddit: Model recommendations](https://www.reddit.com/r/codex/comments/1y0cizk/)：用户分享按任务选择模型的经验。
- [Reddit: How to use Astra more efficiently](https://www.reddit.com/r/codex/comments/1wg90ai/)：用户分享规划与执行分离的策略。

社区经验不是严格对照实验，也不代表普遍共识。

## 兼容性

本仓库是配置示例，不是独立路由程序。官方 API 支持的推理档位不等同于 Magpie 实际支持的模型 ID、分类器和导入格式；尚未在实际 Magpie 环境中验证。成本收益及分类器升级效果尚无统一实测数据。

## 方案二：Claude 版本

配置文件：[claude-routing.json](claude-routing.json)。与原 Codex 配置独立，可按需导入。

| 任务 | 模型 | 推理强度 |
| --- | --- | --- |
| 只读、文档 | Haiku 5.5 | Medium |
| 简单修改、测试 | Haiku 5.5 | High |
| 日常开发（首选） | Sonnet 5.5 | Medium |
| 复杂开发、排障 | Sonnet 5.5 | High |
| 规划、架构 | Opus 5.5 | Medium |
| 深度审查、复杂重构 | Opus 5.5 | High |
| 极复杂任务升级 | Fable 5.2 | High |

分类器：`claude/claude-haiku-5-5`。

模型 ID、推理档位和 Fable 可用性均需在实际 Magpie 环境核对；此配置仅通过 JSON 结构检查，未验证实际调用、分类准确率或成本收益。不支持的模型应移除并调整对应规则。参考 [Claude 官方模型文档](https://platform.claude.com/docs/en/models/overview)。

## 方案三：DeepSeek + Claude 混合路由

配置文件：[deepseek-claude-routing.json](deepseek-claude-routing.json)。

采用固定的任务领域分工，而非根据复杂度、风险或失败状态升降级。两个模型均固定使用 High 推理档位。

| 任务领域 | 负责模型 |
| --- | --- |
| 前端开发、界面实现、UI/UX、布局、交互、视觉设计 | Claude Sonnet 5.5 High |
| 产品规划、创意构思、设计方案、品牌与创意文案等审美和创意相关的非代码任务 | Claude Sonnet 5.5 High |
| 后端开发、API、数据库、业务逻辑、算法、系统架构与技术方案 | DeepSeek V4.1 Flash High |
| 运维、自动化、测试、代码审查、排障、性能优化、安全、信息搜索与事实整理 | DeepSeek V4.1 Flash High |

分类器：`deepseek/deepseek-flash`。

### 路由原则

- 按当前请求的主要交付目标选择模型；前端开发即使需要写代码也交给 Claude。
- 全栈混合任务以主要交付目标为准：界面、交互或设计为主选 Claude；服务端、数据或技术实现为主选 DeepSeek。
- 不明确或其他未覆盖任务默认选择 DeepSeek。
- 不按复杂度、风险、失败次数或任务阶段升降级；同一领域的简单任务与复杂任务使用同一模型。模型选择不会替代必要的测试、审查或人工确认。
- 配置仅提供分类意图，不自动拆分全栈任务、不自动重试、不在同一请求内切换模型；默认与混合任务规则仍取决于分类器实际表现。

例如，“重做首页并实现响应式布局”选择 Claude；“规划产品界面和设计风格”选择 Claude；“设计数据库结构、实现 API 或修复后端故障”选择 DeepSeek，即使后端问题复杂或此前修复失败也不改变分工。

参考：[Magpie 意图路由](https://usemagpie.ai/docs/zh/intent)、[DeepSeek API 文档](https://api-docs.deepseek.com/)、[Claude 模型概览](https://platform.claude.com/docs/en/models/overview)。导入前核对本地 Magpie 的供应商前缀、模型 ID 和推理档位；实际调用、分类准确率和成本收益尚未验证。跨供应商路由可能影响缓存命中率，敏感代码和数据须符合两个供应商的数据治理要求。

## 方案四：Astra + Sol 双模型 Medium 路由

配置文件：[astra-sol-medium-routing.json](astra-sol-medium-routing.json)。

仅在以下两个执行模型之间按任务复杂度、风险及不确定性选择，推理强度均固定为 Medium。

| 任务 | 模型 | 推理强度 |
| --- | --- | --- |
| 常规开发、代码阅读、文档、测试、配置修改、普通排障（默认） | GPT-6.2 Sol | Medium |
| 核心架构、复杂排障、深度审查、大规模重构、高风险技术决策、复杂性能优化 | GPT-6.3 Astra | Medium |

分类器：`codex/gpt-6.2-sol`（沿用方案一的分类器设置）。

- 默认 Sol Medium，仅在任务确实复杂、高风险或具有较高不确定性时选择 Astra Medium。
- 不使用 Luna，不使用 High、XHigh 或 Max 等其他执行档位。
- 已有失败上下文可作为复杂度判断依据，但本配置不实现自动重试、自动降级或请求内切换。
- 导入前核对 Magpie 的模型 ID 和推理档位；分类器实际推理档位由 Magpie 决定，未验证真实调用或分类准确率。
