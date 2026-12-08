# Presentation Designer · 可编辑 PPT / HTML / 多场景设计

![GitHub stars](https://img.shields.io/github/stars/VictoriaZ0508/presentation-designer-skill?style=flat-square)
![License](https://img.shields.io/github/license/VictoriaZ0508/presentation-designer-skill?style=flat-square)
![Agent Skill](https://img.shields.io/badge/Skill-Agent-172B4D?style=flat-square)
![PowerPoint Workflow](https://img.shields.io/badge/PPTX-Workflow-D95B30?style=flat-square)
![HTML Workflow](https://img.shields.io/badge/HTML-Workflow-2563EB?style=flat-square)
![User Confirmation](https://img.shields.io/badge/Workflow-User_Confirmation-23795D?style=flat-square)

> 🌏 **English: [README.en.md](./README.en.md)**

一个面向 **Claude、Codex、WorkBuddy、豆包等 Agent 使用场景**的演示文稿设计工作流。将零散想法、文档、数据和已有 PPT，整理为适合受众的叙事与视觉方案，再由具备相应工具的 Agent 制作 **可编辑 `.pptx`、HTML 或两种格式**。

**先问清需求，再确认方案；发现问题，确认后修正。**

由 [Victoria](https://github.com/VictoriaZ0508) 维护。所有协作规则以 [SKILL.md](./SKILL.md) 为准；本页用于介绍与安装，不改变 Skill 的执行规则。

> **当前版本：工作流规范。** 仓库已提供核心规则、场景指南、质量检查与平台适配说明。文件生成、动画、交互和预览依赖执行平台的工具；当前发布版本尚未内置独立生成引擎或模板库。下方徽章表示工作流目标，不代表每个平台均已实测。

**[快速开始](#快速开始) · [设计方向](#设计方向展示) · [使用流程](#使用流程) · [平台支持](#平台支持与适配) · [协作规则](#始终保留的协作规则)**

## 设计方向展示

按场景选择视觉方向，用户自定义始终优先。以下为本项目制作的**排版示意图**，内容和数据为虚构示例，用于说明视觉方向；不代表当前仓库已内置对应模板或保证一键复现。

### A · 澄明商务

浅色背景、清晰层级、重点数字。适合工作汇报、项目汇报、商业汇报与方案展示。

![澄明商务排版示意：汇报封面与关键指标](./readme-business.svg)

### B · 墨色叙事

暖纸色、克制的强调色、留白与观点表达。适合演讲、产品介绍与产品发布。

![墨色叙事排版示意：产品封面与方案对比](./readme-editorial.svg)

### C · 青绿课堂

柔和配色、步骤分解、练习与反馈。适合培训课件和教学课件。

![青绿课堂排版示意：教学封面与课堂练习](./readme-classroom.svg)

## 快速开始

### 1. 获取完整文件

在仓库页面选择 **Code → Download ZIP**，解压后保留所有文件的相对位置；也可以执行：

```bash
git clone https://github.com/VictoriaZ0508/presentation-designer-skill.git
```

### 2. 交给支持的 Agent

在支持自定义 Skill 的平台中导入完整文件夹。其他平台按 [平台适配说明](./platform-adapters.md) 配置；仅下载仓库不会自动安装到所有平台。

也可以把下面这段话发给具有文件访问能力的 Agent：

```text
请读取 presentation-designer-skill 文件夹中的 SKILL.md、
scenario-design.md 和 quality-review.md，按这些规则协助我制作演示文稿。
先检查你能否生成可编辑 PPTX、HTML 和预览，再说明可用的交付方式。
请保留所有用户确认要求。
```

### 3. 开始第一次制作

```text
请使用 Presentation Designer，基于我上传的材料制作项目汇报。
受众是管理层，希望共 10 页，需要可编辑 PPTX 和 HTML。
先给我逐页大纲与视觉方向，等我确认后再生成。
```

没有确定页数也可以直接描述主题，Skill 会先询问；受众由用户确定，缺少关键信息时先补充，不会擅自决定。

## 能做什么

| 能力 | 工作方式 |
| --- | --- |
| 🧭 多场景切换 | 用户指定场景时按要求执行；未指定时根据主题和受众匹配 |
| 📝 多种输入 | 接收想法、文字记录、文档、表格数据和已有 PPT；具体解析能力取决于平台 |
| 🎨 内容与视觉设计 | 先梳理叙事，再提出标题、配色、字体层级、图表与图片方案 |
| 🏷 品牌与自定义 | 支持用户提供 Logo、模板、字体与品牌色；自定义要求优先 |
| 📊 视觉表达 | 根据场景使用 SVG、图片、图表；动画、交互和响应式效果按需求与工具能力实现 |
| 📁 双格式工作流 | 按需交付可编辑 `.pptx`、HTML 或两者，保持内容与视觉系统一致 |
| 🔍 全面质量检查 | 检查事实、逻辑、文字、图表、版式、文件与实际渲染，先列问题再等待修正授权 |

## 适用场景

| 场景 | 重点 |
| --- | --- |
| 工作汇报 / 项目汇报 | 结果、进度、风险、负责人和下一步 |
| 培训课件 / 教学课件 | 学习目标、概念、示例、练习与回顾 |
| 产品发布 / 产品介绍 | 受众需求、产品价值、体验、证据与行动 |
| 演讲 | 开场、核心观点、故事与收束 |
| 商业汇报 / 方案展示 | 问题、建议、价值、取舍与决策请求 |
| 融资复盘 | 目标、执行、结果、经验与展望 |
| 行业研究 / 趋势报告 | 来源、证据、变化、影响与不确定性 |

详细的结构与信息密度建议见 [scenario-design.md](./scenario-design.md)。这些是可调整的设计指导，不是固定页数或强制版式。

## 使用流程

1. **需求澄清**：确认主题、受众、页数、材料、语言、用途与交付格式，补齐关键信息。
2. **材料核对**：优先使用用户材料；需要搜索时先询问；信息有冲突时标明并由用户决定。
3. **叙事与大纲**：明确核心信息，形成逐页结构，根据场景调整深度与密度。
4. **设计提案**：提出标题风格、配色、字体、图片和图表方向，优先使用用户品牌要求。
5. **用户确认**：确认大纲与设计后再生成，除非用户明确表示本次无需确认。
6. **制作交付**：使用当前平台可用工具制作用户要求的格式，并检查实际效果。
7. **质量审查**：列出问题位置、影响和建议，等待用户确认后执行修正。

完整执行流程见 [SKILL.md](./SKILL.md)，检查维度见 [quality-review.md](./quality-review.md)。

## 始终保留的协作规则

| 决策点 | 规则 |
| --- | --- |
| 受众与页数 | 受众由用户确定；未给页数先询问。用户要求推荐时，提出建议并获得认可 |
| 信息不足 | 影响内容、受众、范围或交付的缺失信息，先提问补充 |
| 生成前 | 每次先确认大纲与设计；只有用户明确豁免时才跳过生成确认 |
| 联网搜索 | 根据主题判断是否需要，搜索前询问用户 |
| 来源冲突 | 标出差异，请用户决定；不捏造数据、事实、引用或来源 |
| 标题与视觉 | 用户自定义优先；未说明的设计选择按主题、受众与场景匹配 |
| 演讲备注 | 只有用户提出时生成 |
| 修改已有 PPT | 先确认修改内容与范围，获得确认后再修改 |
| 发现问题 | 先列问题和建议，等用户确认后再修正，包括明显错误 |
| 能力与原文件 | 如实说明工具限制；未获覆盖授权时保留原文件，另存输出 |

## PPTX 与 HTML

| 格式 | 适合用途 | 实现要求 |
| --- | --- | --- |
| 可编辑 `.pptx` | PowerPoint 中继续修改、协作与常规演示 | 在可行范围内保留文字、形状和图表的原生编辑能力，并实际检查 |
| HTML | 浏览器展示、动画、交互图表与不同屏幕查看 | 由平台工具实现并检查导航、资源加载和所需交互 |
| 同时交付 | 同一内容在两种场景使用 | 保持叙事与视觉一致，说明无法对应的格式差异 |

HTML 动画和交互不会自动变成 PowerPoint 的等价功能。不能生成或检查某项能力时，先说明限制并提供可行方案。

## 平台支持与适配

下表是接入方式与能力检查要求，**不等于已在每个平台完成安装和出片测试**。

| 平台 | 接入方式 | 使用前检查 |
| --- | --- | --- |
| Claude / Claude Code | 在支持自定义 Skills 的入口导入完整文件夹 | 文件读取、PPTX/HTML 生成、预览与输出权限 |
| Codex | 通过可用的 Skill 安装方式导入文件夹 | 运行环境、文件生成和预览工具 |
| WorkBuddy | 按当前版本的 Skill 或自定义 Agent 入口配置 | 企业配置与工具权限是否允许 |
| 豆包及其他 Agent | 若支持，导入 Skill；否则在支持自定义指令与知识文件时配置规则 | 是否能执行工作流并生成真实文件，不能只依据模型名称判断 |

平台差异只影响工具实现，不应改变你的确认、证据和审查规则。完整说明见 [platform-adapters.md](./platform-adapters.md)。

<details>
<summary><strong>Codex 可选显示配置</strong></summary>

当前仓库的 `openai.yaml` 位于根目录。若安装方式需要 Codex 显示配置，在安装后的 Skill 文件夹创建 `agents/`，将 `openai.yaml` 复制到 `agents/openai.yaml`；保留根目录的 `icon.svg`。配置中的 `./icon.svg` 相对于 Skill 根目录解析。其他平台可以忽略此可选配置。

</details>

## 示例请求

**工作汇报**

```text
基于这份 Excel 和项目记录，做一份面向部门负责人的 8 页工作汇报。
重点是进度、风险与需要支持的事项。先让我确认大纲和视觉方向。
```

**培训课件**

```text
把这份 SOP 整理成新员工培训课件，共 12 页。
包含步骤说明、案例与练习，不需要演讲备注。先给我方案确认。
```

**品牌化产品介绍**

```text
为业务客户制作一份 10 页产品介绍，使用我上传的 Logo、字体和品牌色。
需要 PPTX 与 HTML。先核对素材，再给出设计提案。
```

**已有 PPT 审查**

```text
请检查这份 PPT 的内容、逻辑和排版。
先列出问题、所在页与建议，等我确认后再修正。
```

## 目录说明

当前仓库采用平铺结构，以下文件都位于根目录。安装时保留相对路径。

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](./SKILL.md) | 核心工作流与用户确认规则 |
| [scenario-design.md](./scenario-design.md) | 各场景的叙事、密度与视觉指导 |
| [quality-review.md](./quality-review.md) | 内容、设计、文件与渲染检查清单 |
| [platform-adapters.md](./platform-adapters.md) | Claude、Codex、WorkBuddy、豆包等平台适配说明 |
| [openai.yaml](./openai.yaml) / [icon.svg](./icon.svg) | 可选显示配置与图标 |
| [README.md](./README.md) / [README.en.md](./README.en.md) | 中文首页与英文介绍 |
| [readme-business.svg](./readme-business.svg) / [readme-editorial.svg](./readme-editorial.svg) / [readme-classroom.svg](./readme-classroom.svg) | 首页排版示意图，不参与 Skill 执行 |
| [LICENSE](./LICENSE) | MIT 许可证 |

## 参考与许可

本页的信息组织参考 [Guizang PPT Skill](https://github.com/op7418/guizang-ppt-skill) 的项目展示方式。这里的介绍、协作规则与排版示意为本项目内容，没有导入参考项目的模板、代码或工作流规则。

本项目沿用 [MIT License](./LICENSE)。
