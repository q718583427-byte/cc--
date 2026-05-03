# 任务拆解：Literature Review 技能 GitHub 发布

## 阶段一：Git 仓库初始化

### T-1.1: 创建仓库脚手架
- 按目标结构创建所有子目录
- 复制现有文件到 `literature-review/` 子目录
- 创建 `.gitignore`
- **状态**: ✅ 已完成

### T-1.2: 创建 LICENSE
- Apache 2.0 全文，版权标注 ZYJ 2026
- **状态**: ✅ 已完成

### T-1.3: 初始提交
- git init → git add → git commit
- 建立基线
- **状态**: ✅ 已完成

## 阶段二：SKILL.md Frontmatter 增强

### T-2.1: 重写 description
- 中文为主，末尾追加英文关键词
- **状态**: ✅ 已完成

### T-2.2: 添加标准字段
- license: Apache-2.0
- compatibility（无外部依赖）
- metadata（author, version, updated）
- **状态**: ✅ 已完成

## 阶段三：SKILL.md 正文优化

### T-3.1: 删除 CAJ 引用
- 默认规则中删除"CAJ/CNKI 文档解析失败时遵循 fail-closed"
- 工具使用中删除 CAJ 相关描述
- **状态**: ✅ 已完成

### T-3.2: 添加"何时不用"章节
- 5 条边界条件
- 放在"参考文件"之前
- **状态**: ✅ 已完成

## 阶段四：References 清理

### T-4.1: 更新 core_workflow.md
- 删除 CAJ/CNKI 解析相关工具行
- 修正工具名称为 Claude Code 格式
- **状态**: ✅ 已完成

### T-4.2: 审查 fallback_strategy.md
- 确认不需要修改（PDF 解析失败场景通用，非 CAJ 专属）
- **状态**: ✅ 已完成

## 阶段五：新建文件

### T-5.1: 创建 README.md
- 中文优先，Badge、特性、安装、快速开始、目录结构
- **状态**: ✅ 已完成

### T-5.2: 创建 examples/single-paper-example.md
- 完整演练示例，含证据分级标注
- **状态**: ✅ 已完成

## 阶段六：SDD 产物

### T-6.1: 编写 specs/spec.md
- 9 项功能需求 + 5 项非功能需求 + 5 个用例 + 验收标准
- **状态**: ✅ 已完成

### T-6.2: 编写 specs/plan.md
- 架构概述 + 5 项设计决策 + 风险登记册
- **状态**: ✅ 已完成

### T-6.3: 编写 specs/tasks.md
- 本文件
- **状态**: ✅ 已完成

## 阶段七：验证与发布

### T-7.1: Frontmatter 合规检查
- [ ] name 匹配父目录名（literature-review）
- [ ] description ≤ 1024 字符
- [ ] compatibility ≤ 500 字符
- [ ] license 字段存在

### T-7.2: 全量 diff 复核
- [ ] git diff main...feat/body 确认所有改动符合预期

### T-7.3: 合并与推送
- [ ] 合并 feat/body → main
- [ ] 推送到 GitHub

## 依赖关系

```
阶段一 ──┬── 阶段二 ── 阶段三 ── 阶段四
         │
         ├── 阶段五
         │
         └── 阶段六
                  │
                  ▼
              阶段七（依赖所有）
```
