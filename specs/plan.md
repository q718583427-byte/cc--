# 实施方案：Literature Review 技能

## 架构概述

技能采用**三层渐进式信息披露架构**，遵循 Agent Skills 规范：

```
Tier 1（始终加载）: SKILL.md frontmatter → name + description
Tier 2（触发时加载）: SKILL.md 正文 → 工作流、规则、参考文件调度表
Tier 3（按需加载）: references/*.md, output_schema.json
```

## 设计决策

### 决策 1: 中文优先 + 英文关键词
**选择**：所有教学文本以中文为主要语言，description 中包含英文触发关键词。
**理由**：目标用户以中文为主，英文关键词确保国际 Agent 平台也能正确触发。

### 决策 2: 目录分离
**选择**：仓库根目录 `literature-review-skill` ≠ 技能目录 `literature-review`。
**理由**：agentskills.io 要求 SKILL.md 的 `name` 匹配父目录名。仓库级文件（README、specs、examples）不进技能运行时命名空间。

### 决策 3: 运行时轻量
**选择**：技能目录仅含 SKILL.md + references/。README、specs、examples 放仓库级。
**理由**：Agent 加载技能时只应该触碰运行时需要的文件。SDD 产物和人类文档不应消耗上下文。

### 决策 4: 证据分级作为核心差异点
**选择**：三级证据标注系统（原文事实 / 归纳推断 / 待核验）作为首位输出特性。
**理由**：这是技能区别于"让 LLM 直接总结"的关键差异。通过使证据来源显式和可审计，解决 LLM 生成综述的核心风险（伪造事实）。

### 决策 5: 保守降级（Fail-Closed）
**选择**：材料不足时默认降级输出质量而非伪造内容。
**理由**：学术诚信。降级但诚实的输出（"摘要级解读，未完成全文核验"）比自信但伪造的输出更有价值。

## 组件交互

```
用户输入
    │
    ▼
SKILL.md（任务检测）
    │
    ├──→ 单篇精读 → [读论文，抽 12 字段，证据分级标注，输出]
    │
    ├──→ 多篇比较 → [core_workflow.md Steps 3-8]
    │                    ├──→ fallback_strategy.md（失败时）
    │                    └──→ output_schema.json（JSON 请求时）
    │
    └──→ 方向综述 → [建池，分类，生成综述]
                         └──→ 断点确认（长版模式）
```

## 文件依赖图

```
SKILL.md
├── references/core_workflow.md（任务复杂时加载）
├── references/fallback_strategy.md（降级时加载）
└── references/output_schema.json（JSON 请求时加载）
```

## 风险登记册

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|---------|
| description 触发过广 | 中 | 低 | "何时不用"章节 + 具体触发短语 |
| 无全文时强行下结论 | 中 | 高 | 保守降级矩阵 + 证据分级强制执行 |
| 技能被误用于代写论文 | 低 | 高 | "何时不用"明确声明只读不写 |

## 迁移路径

从现有技能 `C:\Users\ZYJ\.claude\skills\literature-review\` 迁移：

1. 创建仓库脚手架，将 SKILL.md + references/ 移入 `literature-review/` 子目录
2. 增强 frontmatter（添加 license、compatibility、metadata）
3. 正文优化（添加"何时不用"、清理 CAJ 引用）
4. 新建 README、examples/、specs/
5. 验证后推送 GitHub
