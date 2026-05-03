# Literature Review Skill（文献阅读与综述生成）

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-blue)](https://agentskills.io)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](LICENSE)

一个遵循 [Agent Skills](https://agentskills.io) 规范的 Claude Code 技能，提供结构化学术论文阅读与文献综述生成。支持单篇精读、多篇比较、方向综述三种模式。

## 特性

- **三种任务模式**：单篇精读、多篇比较、方向综述，自动识别
- **渐进式信息披露**：轻量元数据触发，详细工作流按需加载
- **保守降级**：材料不足时降级输出而非强行下结论，保证学术诚信
- **证据分级**：三级标注体系（原文事实 / 归纳推断 / 待核验），结论可信度一目了然
- **中英双语**：中文为主，description 含英文关键词提升可发现性
- **结构化输出**：可选 JSON 格式输出（遵循 `output_schema.json`）

## 安装

### Claude Code

将技能目录复制到 skills 文件夹：

```bash
cp -r literature-review/ ~/.claude/skills/literature-review/
```

### 其他兼容 Agent

本技能遵循 [Agent Skills 规范](https://agentskills.io/specification)。将 `SKILL.md` 及 `references/` 目录放入任意兼容 Agent 的 skills 目录即可。

## 环境要求

无需外部依赖。仅使用 Claude Code 内置工具（Read、WebSearch、WebFetch、Bash）。

## 快速开始

安装后，直接向 Agent 提供论文即可：

> "帮我读这篇论文：https://arxiv.org/abs/1706.03762"

或请求综述：

> "写一篇关于注意力机制在 NLP 中应用的文献综述，近 3 年"

## 任务模式

| 模式 | 触发条件 | 输出内容 |
|------|---------|---------|
| **单篇精读** | 提供单篇论文 | 研究问题、核心方法、实验设计、主要结论、局限性、综述定位 |
| **多篇比较** | 提供 ≥2 篇论文 | 统一维度比较表、方法分类、共识/分歧、局限性总结 |
| **方向综述** | 仅提供研究主题 | 研究背景、文献池、研究脉络、代表工作、挑战与趋势 |

## 目录结构

```
literature-review-skill/
├── README.md                       # 本文件（面向人类）
├── LICENSE                         # Apache 2.0
├── specs/                          # SDD 开发产物
│   ├── spec.md                     # 需求规约
│   ├── plan.md                     # 架构设计
│   └── tasks.md                    # 任务拆解
├── examples/                       # 使用示例
│   └── single-paper-example.md     # 单篇精读示例
└── literature-review/              # 技能目录（安装单元）
    ├── SKILL.md                    # 技能清单（Agent 读取）
    └── references/                 # 渐进式披露资源
        ├── core_workflow.md        # 8 步详细工作流
        ├── fallback_strategy.md    # 6 场景降级矩阵
        └── output_schema.json      # JSON 结构化输出 schema
```

## 输出格式

- **自然语言**（默认）：Markdown，含结构化章节、比较表格、证据分级标注
- **JSON**（按需）：遵循 `references/output_schema.json` 的机器可读格式

## 局限性

- 不强制执行 PRISMA/Cochrane 系统综述协议
- 不生成引文网络图或文献计量可视化
- 不代写论文，仅阅读和分析已有文献

## 许可证

Apache 2.0 — 详见 [LICENSE](LICENSE)。

## 贡献

Issue 和 PR 欢迎。本技能遵循 SDD（规约驱动开发），详见 `specs/` 目录。
