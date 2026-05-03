---
name: literature-review
description: 用于学术论文精读、多篇论文比较、研究方向综述和结构化文献综述输出。支持自动识别任务模式，按证据分级标注结论可信度。Use when reviewing academic papers, comparing studies, or generating literature review summaries.
license: Apache-2.0
compatibility: Designed for Claude Code and compatible agent-skill clients. Uses built-in file, web, and shell tools only; no external runtime dependency.
metadata:
  author: ZYJ
  version: "1.0.0"
  updated: "2026-05-03"
---

# 文献阅读与综述生成

## 任务模式（自动识别）

| 模式 | 触发条件 | 默认输出 |
|------|---------|---------|
| **单篇精读** | 提供单篇论文 | 研究问题、核心方法、实验设计、主要结论、局限性、综述定位 |
| **多篇比较** | 提供 ≥2 篇论文 | 统一维度比较表 + 方法分类 + 共识/分歧 + 局限性总结 |
| **方向综述** | 仅给主题/种子论文 | 研究背景、文献池、研究脉络、代表工作、挑战与趋势、后续方向 |

## 默认规则

1. **材料优先** — 用户提供的材料为主，联网检索仅作补充。学术检索优先（Google Scholar/Semantic Scholar/arXiv），失败时说明原因并提示用户补充，不降级到通用网页搜索。
2. **自动补全** — 缺失槽位自动推断，不将可推断项当作必须追问项。只有信息缺失真正阻塞执行时才追问。
3. **保守降级** — 材料不足时优先降级输出，不强行下结论。无全文时降级为"摘要级解读"并显式标注。
4. **证据分级** — 输出必须显式区分：原文事实、跨文献归纳、待核验内容。后续方向建议以启发式口径表达。

## 输入槽位

用户可直接提供论文/主题，系统自动识别任务。也可显式指定槽位精确控制输出：

`papers`/`topic`, `year_range`, `must_include`, `exclude`, `focus_dimensions`, `citation_mode`(默认 GB/T+APA 近似格式), `target_length`(short/standard/long), `organization_mode`(classification/timeline/hybrid), `language`(默认跟随用户), `source_scope`, `output_form`

## 长度控制

| 模式 | 字数 | 行为 |
|------|------|------|
| short | ≤5,000字 | 一次生成 |
| standard | 5,000–12,000字 | 直接完成，必要时分段 |
| long | >12,000字 | 先输出"待补充清单"，用户确认后再生成 |

## 引用格式

正文用 `[序号]` 标注，文末列参考文献。默认 GB/T 7714(中文) + APA(英文) 近似格式。示例：
```
[1] Zhang W, Li H. Attention Is All You Need[C]. NeurIPS, 2017: 5998-6008.
[2] 王明, 李华. 基于深度学习的文本分类综述[J]. 计算机学报, 2021, 44(5): 1–20.
```

## 边界要求

- 不伪造论文、引用、实验数据或结论
- 未读到全文时不实验细节做确定性断言
- 不把跨文献归纳表述成单篇原文事实
- 不承诺覆盖某方向全部核心文献
- 综述不得只是堆砌摘要，必须按分类/时间演进/混合方式重组

## 工具使用

- **Read** — 读取 PDF/文本文件
- **WebSearch** — 学术检索建池补全文献（仅补充，不替代用户材料）
- **WebFetch** — 获取论文全文/详细摘要
- **Bash** — PDF 文本提取等辅助任务

## 何时不用

以下场景不适合使用本技能：
- **非学术文档**（新闻、博客、社交媒体帖子）→ 使用通用阅读即可
- **要求撰写论文**而非综述已有文献 → 本技能用于阅读和分析现有论文，不代写论文
- **PRISMA/Cochrane 标准系统综述** → 本技能提供结构化综述但不强制执行系统综述协议
- **引文网络分析或文献计量可视化** → 本技能不生成引文图或网络图
- **单篇短文章**（<1000 字）且无学术结构 → 可能不是学术论文

## 参考文件

详细工作流和降级策略见 references/ 目录。以下场景自动读取对应文件：

| 场景 | 读取文件 |
|------|---------|
| 主题型任务/多篇比较/长综述分阶段 | [core_workflow.md](references/core_workflow.md) |
| 材料不足/主题过宽/PDF解析失败/付费墙 | [fallback_strategy.md](references/fallback_strategy.md) |
| 用户要求 JSON/结构化/机器可读输出 | [output_schema.json](references/output_schema.json) |
