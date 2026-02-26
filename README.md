# Cognitive Map

> A problem-driven learning framework that transforms passive information consumption into active knowledge construction. Designed as a Claude Code Skill that analyzes new information through hierarchical problem structures, connects it to existing knowledge networks, and continuously grows a personal cognitive map.

[中文版](#中文说明)

---

## What It Does

When you encounter new information — a research paper, a technical article, industry news — Cognitive Map guides you through a structured analysis that goes far beyond surface understanding. It uncovers *why* something matters, *where* it fits in the broader landscape, and *how* it connects to what you already know.

**The Core Workflow:**

```
Analysis Checklist:
- [ ] 1. Identify the core problem being addressed
- [ ] 2. Analyze problem hierarchy (technical → domain → fundamental)
- [ ] 3. Position in domain landscape (coordinates, context)
- [ ] 4. Identify knowledge lineage (upstream, downstream, lateral)
- [ ] 5. Connect to existing knowledge network
- [ ] 6. Mark exploration boundaries (cross-domain, unexplored areas)
- [ ] 7. Record insights to knowledge base
- [ ] 8. Entity identification and generation
```

## Key Concepts

### Three-Layer Problem Hierarchy

Every piece of information addresses problems at multiple levels:

| Layer | Question | Example (Transformer Paper) |
|-------|----------|-----------------------------|
| **Technical** | What specific challenge is being solved? | How to process sequences in parallel |
| **Domain** | Why is this worth solving? | Model long-range dependencies more effectively |
| **Fundamental** | What universal principle is at play? | How can machines understand language? |

### Knowledge Lineage

For any topic, the system traces:
- **Upstream**: What came before? What limitations led to this?
- **Downstream**: What does this enable? What built upon it?
- **Lateral**: What parallel approaches exist in other domains?

### Five Foundational Pillars

Knowledge is optionally mapped to five foundational disciplines: Systems Science, Physics, Computer Science, Biology, and Psychology — revealing deep cross-domain connections.

## Project Structure

```
cognitive-map/
├── skill/
│   ├── SKILL.md                    # Core skill definition and workflow
│   ├── PROBLEM_ANALYSIS.md         # Problem identification methodology
│   ├── KNOWLEDGE_LINKING.md        # Knowledge connection protocol
│   ├── DOMAIN_POSITIONING.md       # Domain landscape mapping
│   ├── ENTITY_IDENTIFICATION.md    # Entity extraction and generation
│   ├── INFORMATION_RETRIEVAL.md    # Smart information gathering protocol
│   ├── 基石.md                      # Five foundational pillars framework
│   └── templates/
│       ├── inbox-analysis.template.md     # Analysis output template
│       ├── entity-person.template.md      # Person entity template
│       ├── entity-concept.template.md     # Concept entity template
│       └── entity-technology.template.md  # Technology entity template
├── plan/
│   ├── TASK-1.1-Skill结构设计.md           # Skill architecture design
│   ├── TASK-1.2-核心设计哲学.md            # Core design philosophy
│   ├── cognitive-map-flow-refactor-plan.md # Workflow refactoring plan
│   ├── epic-10-判断逻辑与决策树.md         # Decision tree design
│   ├── epic-10-智能信息获取-设计方案.md    # Information retrieval design
│   ├── epic-11-书籍分析方案设计.md         # Book analysis design
│   └── 骨架构建完成总结.md                 # Skeleton build summary
├── 思考prompt/
│   ├── 认知prompt.md               # Cognitive analysis prompt
│   ├── 现象结构分析prompt.md        # Phenomenon structure analysis
│   ├── 底层思考prompt.md            # Deep thinking prompt
│   ├── 笔记连接prompt.md            # Note linking prompt
│   └── 建立认知基石.md              # Building cognitive foundations
├── LICENSE
└── README.md
```

## Design Philosophy

### Problem-Driven, Not Category-Driven

Traditional knowledge management asks: "Where does this belong?"
Cognitive Map asks: "What problem does this solve, and how does it connect to other problems?"

This shift means your knowledge network grows organically around the questions you actually care about, rather than fitting into pre-defined taxonomies.

### Emergent Structure

The cognitive map is not designed upfront — it **emerges** from the accumulation of analyzed information. Over time, patterns reveal themselves: which fundamental problems you keep encountering, which domains you're naturally drawn to, and where unexplored frontiers lie.

### Entity-Based Knowledge Network

Key entities (people, concepts, technologies) are extracted and stored as reusable knowledge nodes. Each entity captures:
- Core definition and significance
- Connections to other entities
- Problem domains it relates to
- Your personal understanding and notes

## How to Use

This framework is designed for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) as a custom Skill:

1. Place the `skill/` directory in your Claude Code skills folder
2. Feed any new information (paper, article, news) to Claude
3. The skill automatically executes the analysis workflow
4. Output: structured analysis saved to your knowledge base with entity cross-references

The `思考prompt/` directory contains standalone thinking prompts that can be used independently for different types of cognitive analysis.

## Tech Stack

- **Platform**: Claude Code (Anthropic)
- **Architecture**: Multi-phase analysis pipeline with entity extraction
- **Output**: Obsidian-compatible Markdown with YAML frontmatter
- **Templates**: Structured templates for analyses and entity types

## License

MIT

---

<a name="中文说明"></a>

## 中文说明

> 一个问题驱动的学习框架，将被动的信息消费转化为主动的知识建构。作为 Claude Code Skill 设计，通过层级化问题结构分析新信息，将其连接至已有知识网络，持续生长个人认知地图。

## 功能概述

当你遇到新信息 —— 研究论文、技术文章、行业新闻 —— Cognitive Map 引导你进行结构化分析，远超表层理解。它揭示某件事*为什么*重要、它在更广阔图景中*处于什么位置*、以及它与你已有知识*如何关联*。

**核心工作流：**

```
分析清单：
- [ ] 1. 识别核心问题
- [ ] 2. 分析问题层级（技术 → 领域 → 根本）
- [ ] 3. 领域图景定位（坐标、上下文）
- [ ] 4. 知识脉络追溯（上游、下游、横向）
- [ ] 5. 连接已有知识网络
- [ ] 6. 标记探索边界（跨领域机会、未探索区域）
- [ ] 7. 记录洞察到知识库
- [ ] 8. 实体识别与生成
```

## 核心概念

### 三层问题层级

每一条信息都在多个层面解决问题：

| 层级 | 核心问题 | 示例（Transformer 论文） |
|------|----------|--------------------------|
| **技术层** | 具体解决什么挑战？ | 如何并行处理序列 |
| **领域层** | 为什么值得解决？ | 更有效地建模长距离依赖 |
| **根本层** | 涉及什么普遍原则？ | 机器如何理解语言？ |

### 知识脉络

对任何主题，系统追溯：
- **上游**：之前有什么？什么局限性导致了它的出现？
- **下游**：它催生了什么？什么建立在它之上？
- **横向**：其他领域存在什么平行方法？

### 五大基石学科

知识可选择性地映射到五个基石学科：系统科学、物理学、计算机科学、生物学和心理学 —— 揭示深层跨领域关联。

## 项目结构

```
cognitive-map/
├── skill/
│   ├── SKILL.md                    # 核心 Skill 定义与工作流
│   ├── PROBLEM_ANALYSIS.md         # 问题识别方法论
│   ├── KNOWLEDGE_LINKING.md        # 知识连接协议
│   ├── DOMAIN_POSITIONING.md       # 领域图景映射
│   ├── ENTITY_IDENTIFICATION.md    # 实体提取与生成
│   ├── INFORMATION_RETRIEVAL.md    # 智能信息获取协议
│   ├── 基石.md                      # 五大基石学科框架
│   └── templates/
│       ├── inbox-analysis.template.md     # 分析输出模板
│       ├── entity-person.template.md      # 人物实体模板
│       ├── entity-concept.template.md     # 概念实体模板
│       └── entity-technology.template.md  # 技术实体模板
├── plan/
│   ├── TASK-1.1-Skill结构设计.md           # Skill 架构设计
│   ├── TASK-1.2-核心设计哲学.md            # 核心设计哲学
│   ├── cognitive-map-flow-refactor-plan.md # 工作流重构方案
│   ├── epic-10-判断逻辑与决策树.md         # 决策树设计
│   ├── epic-10-智能信息获取-设计方案.md    # 信息获取设计
│   ├── epic-11-书籍分析方案设计.md         # 书籍分析方案
│   └── 骨架构建完成总结.md                 # 骨架构建总结
├── 思考prompt/
│   ├── 认知prompt.md               # 认知分析提示词
│   ├── 现象结构分析prompt.md        # 现象结构分析
│   ├── 底层思考prompt.md            # 底层思考提示词
│   ├── 笔记连接prompt.md            # 笔记连接提示词
│   └── 建立认知基石.md              # 建立认知基石
├── LICENSE
└── README.md
```

## 设计哲学

### 问题驱动，而非分类驱动

传统知识管理的问题是："这属于哪里？"
Cognitive Map 的问题是："这解决了什么问题，它与其他问题如何关联？"

这一转变意味着你的知识网络围绕你真正关心的问题有机生长，而非被塞入预设的分类体系。

### 涌现式结构

认知地图不是预先设计的 —— 它从分析信息的积累中**涌现**。随着时间推移，模式自然显现：你反复遇到的根本问题、你自然倾向的领域、以及未探索的前沿在哪里。

### 基于实体的知识网络

关键实体（人物、概念、技术）被提取并存储为可复用的知识节点。每个实体记录：
- 核心定义与重要性
- 与其他实体的连接
- 关联的问题领域
- 你的个人理解和笔记

## 使用方式

本框架设计用于 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 的自定义 Skill 功能：

1. 将 `skill/` 目录放入 Claude Code 的 skills 文件夹
2. 向 Claude 提供任何新信息（论文、文章、新闻）
3. Skill 自动执行分析工作流
4. 输出：结构化分析保存至知识库，并带有实体交叉引用

`思考prompt/` 目录包含独立的思维提示词，可单独用于不同类型的认知分析。

## 技术栈

- **平台**: Claude Code (Anthropic)
- **架构**: 多阶段分析管线 + 实体提取
- **输出格式**: Obsidian 兼容 Markdown + YAML frontmatter
- **模板系统**: 结构化模板（分析模板 + 实体类型模板）

## 开源协议

MIT
