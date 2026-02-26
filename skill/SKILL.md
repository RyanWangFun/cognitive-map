---
name: cognitive-map
description: Analyzes new information through a problem-driven approach, identifying hierarchical problem structures (technical → domain → fundamental), connecting to existing knowledge networks, and continuously growing a personal cognitive map. Use when understanding papers, articles, news, or any new topics; when building knowledge connections; or when the user mentions learning, analyzing, or understanding information.
---

# Cognitive Map

A problem-driven learning tool that helps you build and grow your personal knowledge network organically.

## Overview

Cognitive Map transforms passive information consumption into active knowledge construction. It analyzes new information (papers, articles, news) through three core dimensions:

1. **Problem Identification**: Uncover the three-layer problem structure (technical → domain → fundamental)
2. **Knowledge Linking**: Connect new information to your existing knowledge network
3. **Domain Positioning**: Locate knowledge in the broader domain landscape (coordinates, lineage, boundaries)

The result: a continuously growing cognitive map that emerges from your learning journey, rather than being preset.

## Quick Start

**Example: Analyzing a research paper**

Say you're reading the paper "Attention Is All You Need" (the Transformer paper). Here's how Cognitive Map guides your understanding:

**Your request**: "Help me understand this Transformer paper I'm reading."

**Cognitive Map responds with the analysis checklist**:

```
Analysis Checklist:
✓ 1. Core problem: How to process sequences in parallel (vs. sequential RNNs)
✓ 2. Problem hierarchy:
   - Technical: Enable parallel sequence processing
   - Domain: Model long-range dependencies more effectively
   - Fundamental: How can machines understand language?
✓ 3. Domain position: AI > Deep Learning > NLP > Sequence Modeling
✓ 4. Knowledge lineage:
   - Upstream: RNN limitations → LSTM → Seq2Seq + Attention
   - Downstream: BERT, GPT, Vision Transformers
   - Lateral: Graph Neural Networks (alternative structured data approach)
✓ 5. Connections: Links to your existing knowledge on attention mechanisms
✓ 6. Exploration boundaries:
   - Cross-domain: NLP → Computer Vision (ViT)
   - Unexplored: Efficient attention variants, positional encoding improvements
✓ 7. Recorded to: knowledge-base/problems/language-understanding/
```

**Result**: You now understand not just *what* Transformers are, but *why* they matter, where they fit in the field's evolution, and what questions they open up for future exploration.

## Core Workflow

When you encounter new information to understand, follow this workflow:

```
Analysis Checklist:
- [ ] 1. Identify the core problem being addressed
- [ ] 2. Analyze problem hierarchy (technical → domain → fundamental)
- [ ] 3. Position in domain landscape (coordinates, context)
- [ ] 4. Identify knowledge lineage (upstream, downstream, lateral)
- [ ] 5. Connect to existing knowledge network
- [ ] 6. Mark exploration boundaries (cross-domain opportunities, unexplored areas)
- [ ] 7. Record insights to knowledge base
```

### AI执行协议：透明的自主执行

**Phase 0 (隐含): 智能信息获取**

在开始分析之前，AI自动评估信息是否充分：
- 是否为时效性事件（超出训练数据）？
- 用户提供的信息是否完整？
- 是否包含URL需要抓取？

如需搜索/抓取，明确告知用户并记录来源。

📄 完整判断逻辑参见：[INFORMATION_RETRIEVAL.md](./INFORMATION_RETRIEVAL.md)

---

**Phase 1: 启动时显示Checklist**
```
📋 Cognitive Map Analysis Workflow

即将执行：
◯ Step 1-2: 问题识别和分层
◯ Step 3-4: 领域定位和知识脉络
◯ Step 5: Knowledge Linking (半自动)
◯ Step 6: 探索边界
◯ Step 7: 保存到inbox/
◯ Step 8: Entity识别与生成

开始分析...
```

**Phase 2: 执行过程**
AI自主完成所有步骤，不打断用户思考流程。在输出中逐步展示每个阶段的分析结果。

**Phase 3: 保存前验证**
在Step 7之前，自动执行验证检查点（见下文"🔍 自动验证检查点"），发现缺失步骤则主动补充。

**Phase 4: 完成后摘要**
显示执行摘要（见下文"📊 执行完成摘要"），提供透明度和可追溯性。

### Step 1-2: Problem Identification and Layering

**Goal**: Uncover the hierarchical problem structure behind any new information through systematic inquiry.

When analyzing new content (paper, article, news), guide your thinking through these phases:

**Phase 1: Surface Understanding**
- What is this information about? What is it trying to accomplish?

**Phase 2: Technical Problem Discovery**
- What specific technical challenge is being addressed?
- What doesn't work with current approaches?
- Output format: "How to [action] [constraint/improvement]?"

**Phase 3: Domain Problem Excavation**
- Why is this technical problem worth solving?
- What broader capabilities would improve?
- Output format: "[Domain] needs to [capability] in order to [impact]"

**Phase 4: Fundamental Problem Revelation**
- What deep principle or universal question is at the root?
- How does this connect to other fields?
- Output format: "At its core, this is about [universal principle]"

**Phase 5: Locate in Five Pillars (Optional)**
- Which pillar(s) does this primarily relate to?
- See 基石.md: 系统科学, 物理学, 计算机科学, 生物学, 心理学

**Critical principle**: Walk through phases sequentially. Don't jump to fundamentals without understanding the technical and domain layers first.

📄 For complete methodology with guiding questions, see [PROBLEM_ANALYSIS.md](PROBLEM_ANALYSIS.md)

### Step 3-4: Domain Positioning and Lineage

**目标**: 将知识点放入领域图景，追溯其脉络，标记探索边界。

**核心任务**:
1. **领域坐标**: 用ASCII树形结构展示知识树位置（必须使用`←`标记当前位置）
2. **知识脉络**: 追溯上游（历史演进）、下游（未来影响）、横向（同期竞争方案）
3. **探索边界**: 区分"已触及"和"潜在"的跨领域连接

**重要格式要求**:
- ✅ **必须使用ASCII树**展示知识树位置，不能用简单列表
- ✅ 至少展示2层深度，包含同级分支
- ✅ 用`←`符号明确标记当前位置

📄 完整方法论、格式规范、示例，参见 [DOMAIN_POSITIONING.md](DOMAIN_POSITIONING.md)

### Step 5: Knowledge Linking (半自动)

**目标**: 将新信息与**已有知识网络**建立连接，从"孤立笔记"升华为"有机网络"。

**重要**: 此步骤只链接已存在的知识（inbox文件、已有entities），**不涉及创建新entity**。

**工作模式**: 采用**半自动模式** - AI识别并建议连接，用户确认后自动执行双向链接。

**AI执行流程**:

1. **提取链接种子** (AI自动)
   - 核心概念（如"涌现"、"认知核心"）
   - 问题模式（如"速度vs准确性"权衡）
   - 关键人物/技术

2. **搜索知识库** (AI自动)
   ```
   使用Grep工具搜索_knowledge-base目录：
   - 搜索范围: $KNOWLEDGE_BASE_PATH
   - 搜索对象: inbox/*.md 和 entities/**/*.md
   - 搜索示例: pattern: "认知核心|cognitive core"
   ```

3. **评估连接质量** (AI判断)
   - ✅ 深层连接（触及本质原理）
   - ✅ 相互启发（双向增强理解）
   - ❌ 避免表面词汇匹配

4. **生成链接建议卡片** (AI呈现)
   ```
   🔗 知识链接建议

   检测到 3 个高质量连接：

   【概念链接】
   📎 entities/concepts/认知核心.md
     - 连接原因: 两者都涉及"系统稳定性vs灵活性"的权衡
     - 相互启发: 认知核心的概念可以帮助理解AI持续学习的挑战

   【模式链接】
   📎 entities/problems/速度-准确性权衡.md
     - 连接原因: 相同的问题模式在不同场景中的体现
     - 相互启发: 不同领域的解决方案如何相互借鉴

   【跨领域链接】
   📎 inbox/2025-10-15-paper-睡眠与记忆巩固.md
     - 连接原因: 生物睡眠机制 → AI持续学习的深层类比
     - 相互启发: 揭示生物学与AI的深层联系

   要建立这些连接吗？
   [A] 全部确认  [S] 选择性确认  [N] 取消
   ```

5. **用户确认** (人工决策)
   - **[A] 全部确认**: 接受所有建议的链接
   - **[S] 选择性确认**: 逐个选择要建立的链接
   - **[N] 取消**: 不建立链接

6. **自动执行双向链接** (AI自动)
   确认后，AI自动：
   - 更新当前分析的frontmatter和正文
   - 反向更新所有被链接文件的frontmatter
   - 生成确认消息

**确认消息示例**:
```
✅ 知识链接已建立

已建立 3 个双向连接：
  ✓ entities/concepts/认知核心.md (已更新反向链接)
  ✓ entities/problems/速度-准确性权衡.md (已更新反向链接)
  ✓ inbox/2025-10-15-paper-睡眠与记忆巩固.md (已更新反向链接)

链接类型分布：
  - 概念链接: 2个
  - 模式链接: 1个
  - 跨领域链接: 1个

知识网络正在生长 🌱
```

📄 完整方法论（三类链接、质量标准、建议格式、自动执行流程），参见 [KNOWLEDGE_LINKING.md](KNOWLEDGE_LINKING.md)

### Step 6: Exploration Boundaries

Identify where this learning touches new territory:
- What domain boundaries have you reached?
- What cross-disciplinary connections emerged?
- What related areas remain unexplored?

---

### 🔍 自动验证检查点 (AI必须执行)

**触发时机**: 在Step 7保存之前自动执行

**AI验证清单**:
```
执行检查：
- [ ] Step 1-2完成？ → 输出包含问题层次分析（技术→领域→根本）
- [ ] Step 3-4完成？ → 输出包含领域定位和知识脉络（上游、下游、横向）
- [ ] Step 5完成？ → 执行了Knowledge Linking搜索（Grep命令检索_knowledge-base）
- [ ] Step 6完成？ → 输出包含探索边界分析
```

**AI自动修复机制**:
- 发现步骤缺失 → 显示警告 → 立即补充执行该步骤
- 所有步骤验证通过 → 继续Step 7

**输出示例**:
```
🔍 执行验证检查点

检测状态：
✓ Step 1-2: 问题识别和分层
✓ Step 3-4: 领域定位和知识脉络
⚠ Step 5: Knowledge Linking - 未执行
✓ Step 6: 探索边界

→ 自动补充执行Step 5...
[执行Knowledge Linking搜索...]
✓ Step 5: 已完成 (发现3个潜在连接)

✅ 所有步骤验证通过，准备保存...
```

---

### Step 7: Auto-save to Knowledge Base

**自动保存机制**: 完成五阶段分析后，系统会自动保存完整的分析结果。

**保存位置**: `$KNOWLEDGE_BASE_PATH/inbox/YYYY-MM-DD-[type]-[topic].md`

**文件命名规范**:
- 日期: 当天日期（YYYY-MM-DD）
- 类型: paper, news, book, article, video, podcast, tweet
- 主题: 信息的核心主题（简短、清晰）

**示例**:
```
2025-10-21-paper-nature-选择性氧化.md
2025-10-22-news-openai-gpt5发布.md
2025-10-23-book-复杂-第三章.md
```

**保存内容**:
- 完整的五阶段分析
- 自动生成的标签（领域、支柱、概念）
- 信息源引用
- 空的"相关概念"section

**注意**: 此时不进行entity识别。

**确认消息**: 保存成功后会显示文件路径，你可以随时查看和引用。

---

### Step 8: Entity识别与生成（AI主动建议）

**自动触发**: 保存到inbox/后，AI会分析是否值得创建entity。

**AI判断标准**（详见 [ENTITY_IDENTIFICATION.md](ENTITY_IDENTIFICATION.md)）:
- ✅ **跨领域连接**: 同一概念在2个以上领域出现
- ✅ **五支柱深层原理**: 触及核心原理（涌现、反馈、进化等）
- ✅ **重要人物/组织**: 领域内有影响力的人物或机构
- ✅ **重复问题模式**: 结构相似的问题在多次分析中出现

**AI建议格式（详细解释模式）**:
```
📌 Entity建议

我发现这次分析揭示了一个值得深入记录的[类型]：

名称: [entity名称]
类型: [concept/person/technology...]

为什么值得记录:
[2-3句话说明重要性]

跨领域连接:
- [领域1]: [如何体现]
- [领域2]: [如何体现]

深层原理: [普遍原理]
价值: [如何帮助理解未来问题]

建议创建: entities/[category]/[name].md

要创建吗？[Y/N]
```

**工作流程**:
1. AI识别值得提炼的entity → 生成详细建议
2. 用户确认 → AI一次性完成:
   a. 创建/更新entity文件
   b. 更新原分析的frontmatter（`entities`和`related`字段）
   c. 在原分析的"相关概念"section添加维基链接
   d. 在entity文件中建立反向链接（frontmatter和正文）
3. AI确认消息 → 显示双向链接状态

**Entity文件结构**:
- frontmatter（元数据、标签、反向链接）
- 概念定义
- 跨领域实例（每个实例链接到inbox分析）
- 深层原理
- 可能的解决模式

**维护原则**: 宁缺毋滥，只创建真正有价值的知识节点

---

### 📊 执行完成摘要 (AI自动生成)

**触发时机**: 所有步骤完成后（包括Step 8的Entity创建）

**AI必须输出**:
```
✅ Cognitive Map Analysis 完成

执行摘要：
✓ Step 1-2: 问题识别和分层 (5个阶段完成)
✓ Step 3-4: 领域定位和知识脉络
✓ Step 5: Knowledge Linking (发现3个连接，用户确认2个)
✓ Step 6: 探索边界
✓ Step 7: 已保存 → inbox/2025-10-22-paper-XXX.md
✓ Step 8: Entity识别 (建议1个concept，已创建)

知识网络状态：
- 新增分析: 1篇
- 建立连接: 2个双向链接
- 新增entity: 1个
- 总体增长: +1 node, +2 edges

知识网络正在生长 🌱
```

**摘要内容必须包含**:
1. 所有步骤的执行状态（✓完成 / ⚠补充执行 / ⊗跳过）
2. 关键数据（连接数、entity数、保存路径）
3. 知识网络增长情况

---

## Cognitive Framework: The Five Pillars

The Five Pillars provide the initial scaffold for your cognitive map. They act as the "trunk" of your knowledge tree, continuously enriched through each learning session.

📄 See [基石.md](基石.md) for the complete Five Pillars framework

## Knowledge Base Organization

**位置**: `$KNOWLEDGE_BASE_PATH/`

Knowledge base采用双层结构，支持知识的有机生长：

### 📥 inbox/ - 分析层（自动生成）

**作用**: 存储每次分析的完整记录
- ✅ 自动保存，按时间生长
- ✅ 保留完整思考过程
- ✅ 可追溯、可检索

### 📚 entities/ - 提炼层（AI建议+人工确认）

**作用**: 提炼可复用的知识节点
- 🤖 AI主动识别跨领域概念
- 👤 人工确认后创建
- 🔗 聚合多个分析的连接

**分类**:
- `people/` - 重要人物
- `organizations/` - 组织机构
- `concepts/` - 核心概念（涌现、第一性原理等）
- `technologies/` - 关键技术
- `problems/` - 共同问题模式
- `fields/` - 领域知识
- `events/` - 重大事件

📄 详见 `$KNOWLEDGE_BASE_PATH/CLAUDE.md`

## Design Philosophy

**Bottom-up exploration, top-down emergence**

Traditional learning imposes a preset path. Cognitive Map starts from problems you care about and lets domain structures emerge naturally from your explorations.

- Start specific (individual papers, problems)
- Build connections through use
- Watch patterns and structures emerge
- Grow from interest, not obligation

---

*Version: 0.1.0 (MVP - Minimal Viable Product)*
*Development: C.O.D.E. methodology | See: dev-logs/epic-01-skill主文件构建.md*
