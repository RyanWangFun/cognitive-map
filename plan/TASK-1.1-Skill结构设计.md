# TASK-1.1: Skill最佳实践研究与结构设计

> **完成时间**: 2025-10-20
> **状态**: ✅ 已完成

---

## 一、研究成果总结

### 核心文档研读
研读了Anthropic官方Skill最佳实践文档（1100+行），提炼出以下核心原则：

### 1. 渐进式披露架构 (Progressive Disclosure)

**三层加载机制**:
- **Level 1 (Metadata)**: 启动时加载，仅包含name和description (~100 tokens/skill)
- **Level 2 (SKILL.md)**: Skill被触发时加载主体内容 (<5k tokens)
- **Level 3+ (References)**: 按需加载引用文件，几乎无限扩展

**关键洞察**: 通过文件系统架构实现上下文的按需加载，而非一次性将所有内容塞入context window

### 2. 简洁原则 (Concise is Key)

**核心理念**: Context window是公共资源，必须珍惜每个token

**实践要求**:
- SKILL.md主体保持 **<500行**
- 默认假设Claude已经很聪明，只添加Claude不知道的上下文
- 详细内容拆分到单独文件，从SKILL.md引用

**好例子** (50 tokens):
```markdown
## Extract PDF text
Use pdfplumber for text extraction:
```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
```

**坏例子** (150 tokens): 过度解释PDF是什么、为什么选择这个库等Claude已知的信息

### 3. 命名与描述规范

**命名规范**:
- 使用**动名词形式** (gerund form): "Processing PDFs", "Analyzing Data"
- 避免模糊名称: "Helper", "Utils", "Tools"

**Description字段**:
- **必须包含两部分**: "做什么" + "何时使用"
- **必须用第三人称** (因为会注入system prompt)
- **包含触发关键词**，帮助Claude识别何时应激活该Skill

**好例子**:
```yaml
description: Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
```

### 4. 引用深度限制

**关键原则**: 避免深度嵌套引用

**实践要求**:
- 所有引用文件必须从SKILL.md **直接链接**（一层深）
- 避免 SKILL.md → advanced.md → details.md 的多层嵌套
- 长文件（>100行）需在顶部添加目录

**原因**: Claude在遇到嵌套引用时可能只用`head -100`预览，导致信息不完整

### 5. 工作流模式 (Workflow Pattern)

**适用场景**: 复杂的多步骤任务

**实践方法**:
- 提供清晰的步骤序列
- 使用**checklist**让Claude可以复制并逐项标记完成
- 包含验证步骤，形成"计划→验证→执行→检查"的循环

**模板**:
```markdown
## Workflow name

Copy this checklist and track progress:
```
- [ ] Step 1: Description
- [ ] Step 2: Description
- [ ] Step 3: Description
```

**Step 1: Description**
Details about step 1...

**Step 2: Description**
Details about step 2...
```

### 6. 评估驱动开发

**核心理念**: 先创建evaluations，再写extensive documentation

**流程**:
1. 识别gaps: 在没有Skill的情况下运行Claude，记录失败点
2. 创建evaluations: 构建3个测试场景
3. 建立baseline: 测量无Skill时的表现
4. 写最小指令: 创建刚好能通过evaluation的内容
5. 迭代改进: 基于实际使用观察来优化

---

## 二、认知地图Skill结构设计

### 设计思考：从第一性原理出发

**Y需求本质**:
项目要解决的根本问题是：从"被动的、碎片化的、容易遗忘的学习模式"转变为"主动的、网络化的、可持续生长的认知构建模式"

**关键洞察**:
- 不是构建一个庞大的预设知识图谱（这会违背"有机生长"原则）
- 而是构建一个**可持续使用的工具**，在每次使用中自然扩展知识网络
- 工具的核心价值在于"问题驱动"的分析框架，而非预装的知识量

### 确定的结构方案

#### 1. SKILL.md (主文件，<500行)

**YAML Frontmatter**:
```yaml
---
name: Problem-Driven Information Understanding
description: Analyzes new information (papers, articles, news) through problem-driven approach, identifies core problems and their hierarchical structure, links to existing knowledge network, and continuously grows personal cognitive map. Use when the user wants to understand new information, learn from papers/articles, or build knowledge connections.
---
```

**主体内容章节**:
1. **Quick Start** - 演示基本使用方式（简洁示例）
2. **Core Workflow** - 问题驱动分析的核心流程（带checklist）
3. **Problem Analysis** - 问题识别与分层的核心方法（可引用PROBLEM_ANALYSIS.md获取详细指南）
4. **Knowledge Linking** - 如何识别与已有知识的连接点（引用KNOWLEDGE_LINKING.md）
5. **Cognitive Framework** - 五支柱认知脚手架说明（引用基石.md）
6. **Knowledge Base** - 如何使用和扩展knowledge-base目录

#### 2. 功能模块文件 (一层引用)

这些文件从SKILL.md直接链接，按需加载：

**PROBLEM_ANALYSIS.md**
- 问题识别方法论
- 三层问题树结构（技术问题 → 领域问题 → 根本问题）
- 如何判断问题的深层意义

**KNOWLEDGE_LINKING.md**
- 知识连接识别方法
- 如何找到新信息与已有知识的连接点
- 如何强化知识网络的链接

**基石.md** (已存在)
- 五支柱认知框架
- 作为初始认知脚手架
- 提供冷启动的基础结构

**后续Epic添加**:
- IMPACT_ANALYSIS.md - 影响分析指南
- BLINDSPOT_DETECTION.md - 认知盲区检测方法

#### 3. knowledge-base/ 目录

**组织原则**:
- **第一层**: 以"问题"为组织维度
- **第二层**: 按需展开的"概念"详解

**增长模式**:
- 骨架（五支柱） + 动态生成 + 持续积累
- 避免预构建庞大知识图谱
- 在每次使用中有机生长

**目录结构示例**:
```
knowledge-base/
├── problems/
│   ├── 根本问题A/
│   │   ├── overview.md
│   │   └── concepts/
│   │       ├── 概念1.md
│   │       └── 概念2.md
│   └── 根本问题B/
└── connections/
    └── 跨领域连接记录.md
```

---

## 三、执行策略：骨架优先、迭代验证

### 核心原则

**遵循Unix Philosophy**:
- 每个组件做一件事并做好
- 模块化、可组合
- 小而美，逐步演化

**遵循敏捷原则**:
- 最小可用产品（MVP）优先
- 通过实际使用来验证假设
- 拥抱变化，持续迭代

### 第一阶段：构建最小骨架

**交付物**:
1. SKILL.md - 包含基本框架和核心workflow
2. PROBLEM_ANALYSIS.md - 问题分析方法论
3. 基石.md - 利用已有的五支柱框架

**验证方式**:
- 用真实的论文/文章测试
- 观察Claude如何使用Skill
- 识别缺失的功能或不清晰的指令

### 后续阶段：按需扩展

**根据实际使用反馈**:
- 添加KNOWLEDGE_LINKING.md（如果发现连接识别不够清晰）
- 添加IMPACT_ANALYSIS.md（如果需要影响分析功能）
- 添加BLINDSPOT_DETECTION.md（如果需要盲区检测）
- 调整workflow（如果发现步骤不够清晰或有遗漏）

**迭代循环**:
1. 使用Skill处理实际任务
2. 观察Claude的行为和效果
3. 识别问题和改进点
4. 更新Skill内容
5. 再次测试验证

---

## 四、关键决策记录

### 决策1: 采用渐进式披露架构
**理由**: 符合Anthropic官方最佳实践，能够在保持灵活性的同时最小化token消耗

### 决策2: 骨架优先而非完美预设
**理由**:
- 避免过度设计（YAGNI原则）
- 真实使用才能暴露真实需求
- 符合"有机生长"的项目原则

### 决策3: 问题为第一层组织维度
**理由**:
- 直接服务于"问题驱动学习"的Y需求
- 打破传统"概念驱动"的学习模式
- 符合PROJECT_VISION.md中的核心原则P1

### 决策4: 一层深引用限制
**理由**:
- 确保Claude能完整读取引用文件
- 避免信息遗漏
- 保持架构清晰简单

---

## 五、下一步行动

✅ **TASK-1.1 完成**: Skill结构设计已明确

**接下来**:
- [ ] TASK-1.2: 编写Skill的name和description（YAML frontmatter）
- [ ] TASK-1.3: 设计Skill的工作流程和主要章节
- [ ] TASK-1.4: 编写"快速开始"示例
- [ ] TASK-1.5: 创建knowledge-base目录结构
- [ ] TASK-1.6: 测试Skill在Claude Code中的激活和基本功能
