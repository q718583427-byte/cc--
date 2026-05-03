# 示例：单篇论文精读

## 用户输入

> "帮我读这篇论文：Attention Is All You Need (Vaswani et al., 2017)"

## Agent 行为

### Step 1: 任务识别
技能自动识别为 **单篇精读** 模式：
- 用户提供了一个论文标题 + 作者
- 只有一篇 → 单篇精读模式

### Step 2: 材料盘点
- 输入类型：B（提供了标题/作者，未上传文件）
- 完整度：仅有元数据，无全文
- 操作：使用 WebSearch/WebFetch 从 arXiv 获取全文

### Step 3: 文献获取
- 通过标题在 arXiv 检索
- 获取到全文 PDF
- 使用 Read 工具读取并解析

### Step 4: 结构化抽取
按 11 字段统一模板抽取：

| 字段 | 内容 |
|------|------|
| title | Attention Is All You Need |
| authors | Vaswani A, Shazeer N, Parmar N, et al. |
| year | 2017 |
| source | NeurIPS 2017 |
| research_question | 能否完全用注意力机制替代循环和卷积网络进行序列建模？ |
| core_method | 多头自注意力（Multi-Head Self-Attention）+ 位置编码 |
| dataset | WMT 2014 英德翻译（4.5M 句对）、WMT 2014 英法翻译（36M 句对） |
| evaluation_metrics | BLEU 分数 |
| main_results | 英德 28.4 BLEU，英法 41.8 BLEU，均为当时最优 |
| core_contribution | 提出 Transformer 架构，完全基于注意力机制 |
| limitations | 位置编码方式较为简单；对超长序列的处理未充分验证 |
| role_in_survey | 奠基性工作（classic） |

## 预期输出（节选）

### 研究问题
据《Attention Is All You Need》，该论文旨在探索能否完全抛弃循环和卷积结构，仅依赖注意力机制完成序列到序列的建模任务。

### 核心方法
核心贡献是 **Transformer 架构**，主要由以下组件构成：
- **多头自注意力**（Multi-Head Self-Attention）：并行计算序列中各位置的关联权重
- **位置编码**（Positional Encoding）：为正弦/余弦函数形式，注入序列位置信息
- **前馈网络**（Feed-Forward Network）：逐位置的非线性变换
- **残差连接 + 层归一化**：稳定深层训练

### 实验设计
| 要素 | 详情 |
|------|------|
| 任务 | 机器翻译 |
| 数据集 | WMT 2014 EN-DE / EN-FR |
| 基线 | 当时最优的循环/卷积模型 |
| 评价指标 | BLEU |
| 训练成本 | 基础模型 8×P100 训练 12 小时 |

### 主要结论
1. Transformer 在英德翻译上达到 28.4 BLEU，超过先前最优集成模型 2 BLEU 以上（原文事实）
2. 注意力机制具有良好的可解释性，不同头学习了不同的语法/语义关系（原文事实）
3. Transformer 训练效率显著优于 RNN，因为消除了序列依赖的串行计算（原文事实）

### 局限性
- 自注意力在长序列上的 O(n²) 复杂度未被充分讨论
- 位置编码方案较简单，后续工作对此进行了大量改进

### 综述定位
角色：**奠基性工作**（classic）。该论文是后续 BERT、GPT 等预训练模型的基础架构，属于 NLP 领域里程碑式工作。

## 证据分级标注示例

| 观点 | 证据层级 | 说明 |
|------|---------|------|
| "Transformer 用自注意力替代 RNN" | 原文事实 | 论文明确描述 |
| "Transformer 的训练并行性优于 RNN" | 原文事实 | 论文明确指出并行计算优势 |
| "Transformer 适合作为预训练模型基座" | 归纳推断 | 基于 BERT、GPT 等后续工作归纳 |

## 本例展示了

1. 从自然语言自动识别单篇精读模式
2. 仅有元数据时自动检索全文
3. 11 字段结构化抽取
4. 三级证据标注在输出中的应用
5. 正确的引用格式
