# Epic-11: 书籍分析工作流 - 方案设计

> **关联**: [epic-11-书籍分析工作流.md](../dev-logs/epic-11-书籍分析工作流.md)
>
> **作用**: 详细阐述书籍分析的3种方案、使用场景、技术实现和决策依据

---

## 🎯 核心问题

**如何让cognitive-map支持书籍分析？**

### 书籍 vs 文章/论文的本质差异

| 维度 | 文章/论文 | 书籍 |
|-----|----------|------|
| **信息量** | 3000-10000字 | 10万字以上 |
| **结构** | 单一主题、线性论证 | 多章节、多主题、层次深 |
| **阅读方式** | 一次性阅读 | 分次阅读（数天到数周） |
| **知识密度** | 1-3个核心概念 | 数十个概念、多个问题层次 |
| **分析粒度** | 整体分析 | 需要章节级和整体级 |

---

## 💡 三种方案详解

### 方案A: 渐进式分析（推荐）

#### 核心思路
把一本书看作**多个分析对象的集合**，而非单一对象。

#### 工作流示例

**场景**: 阅读《复杂》（Melanie Mitchell著）

```
第1周: 读第1-3章

  Day 1: 读完第1章
  → cognitive-map: "分析《复杂》第1章：蚂蚁的智慧"
  → AI执行Phase 0-Step 8
  → 创建: inbox/2025-10-21-book-复杂-第1章-蚂蚁的智慧.md
  → 提炼entity: "集群智能"

  Day 3: 读完第2章
  → cognitive-map: "分析《复杂》第2章：动力学与混沌"
  → 创建: inbox/2025-10-22-book-复杂-第2章-动力学与混沌.md
  → Step 5自动链接到第1章（发现"涌现"概念的关联）

第2周: 读第4-6章
  → 继续章节分析...

第3周: 读完全书
  → cognitive-map: "总结《复杂》这本书的核心观点"
  → 创建: inbox/2025-10-30-book-复杂-全书总结.md
  → frontmatter链接所有章节分析
  → 整合跨章节的概念连接
```

#### 文件命名规范

**章节级分析**:
```
2025-10-21-book-[书名]-第X章-[章节主题].md

示例:
2025-10-21-book-复杂-第1章-蚂蚁的智慧.md
2025-10-22-book-复杂-第2章-动力学与混沌.md
```

**主题级分析**（当某章包含多个独立主题）:
```
2025-10-23-book-[书名]-[特定概念].md

示例:
2025-10-23-book-复杂-遗传算法.md
2025-10-24-book-复杂-元胞自动机.md
```

**全书总结**:
```
2025-10-30-book-[书名]-全书总结.md

示例:
2025-10-30-book-复杂-全书总结.md
```

#### 优势

1. ✅ **符合阅读节奏**: 人类分章节阅读，分章节分析自然契合
2. ✅ **深度足够**: 每次聚焦单一章节，可以进行深入分析
3. ✅ **知识网络自然生长**:
   - 先建立章节节点
   - 再通过Step 5建立跨章节连接
   - 最后通过全书总结形成整体网络
4. ✅ **灵活性**: 可以在阅读过程中随时调用cognitive-map
5. ✅ **可追溯**: 保留完整的思考过程和阅读轨迹

#### 挑战

1. **深度控制**: 章节分析是否需要完整的Step 1-8？
   - 选项A: 完整分析（适合重要章节）
   - 选项B: 简化分析（跳过某些步骤，如Step 3-4领域定位）
   - 选项C: 可选深度（用户明确指定）

2. **跨章节连接**: 如何自动识别概念的跨章节重复？
   - 第5章提到的"反馈循环"可能在第2章已分析过
   - Step 5的知识链接需要优先匹配同一本书的其他章节

3. **文件组织**: 同一本书的10+个章节分析，会不会让inbox/过于混乱？
   - 当前方案: 全部平铺在inbox/，靠命名规范区分
   - 备选方案: 创建子文件夹（但违背inbox平铺原则）

---

### 方案B: 整书摘要分析

#### 核心思路
基于用户的阅读记忆或读书笔记，对整本书进行一次性整体分析。

#### 适用场景

1. ✅ 用户已经读完整本书
2. ✅ 用户能提供书的核心论点摘要（200-500字）
3. ✅ 用户想快速建立整本书的知识链接

#### 工作流示例

```
用户: "我读完了《复杂》，这本书主要讨论复杂系统的共同特征：
涌现、自组织、反馈循环、适应性...[用户提供200-500字摘要]"

AI Phase 0:
  → 检查书籍信息（搜索书评、豆瓣评分等）
  → 补充作者背景、出版信息

AI Step 1-8:
  → 完整分析（基于用户摘要）
  → 创建: inbox/2025-10-30-book-复杂.md
```

#### 优势

1. ✅ **一次性完成**: 单次对话即可完成分析
2. ✅ **宏观视角**: 强制用户提炼核心观点
3. ✅ **适合快速回顾**: 读完书后建立知识框架

#### 局限

1. ⚠️ **无法覆盖细节**: 书中的所有概念无法在一次分析中全部提炼
2. ⚠️ **依赖摘要质量**: 用户摘要不准确会影响分析质量
3. ⚠️ **难以提炼多个entity**: 一次分析难以识别书中的所有值得提炼的概念
4. ⚠️ **缺少阅读过程记录**: 无法追溯思考过程

---

### 方案C: AI辅助阅读（未来考虑）

#### 核心思路
用户未读书，但想通过AI快速获取书的核心内容。

#### 适用场景

1. ✅ 决定是否要读这本书（预览）
2. ✅ 了解书的核心论点（快速学习）
3. ✅ 补充背景知识（辅助阅读其他资料）

#### 工作流示例

```
用户: "帮我分析《复杂》这本书的核心内容"

AI Phase 0:
  → WebSearch找书籍简介、章节目录
  → WebSearch找高质量书评、读书笔记
  → 整合多个来源

AI Step 1-8:
  → 基于搜索结果进行分析
  → 创建: inbox/2025-10-30-book-复杂-AI摘要.md
  → 标注: 基于二手信息，建议阅读原书
```

#### 优势

1. ✅ **快速获取概览**: 无需阅读原书即可了解核心内容
2. ✅ **辅助决策**: 帮助判断是否值得深入阅读

#### 局限

1. ⚠️ **二手信息**: 依赖书评、简介等，非原文
2. ⚠️ **可能有偏差**: 不同书评可能有不同解读
3. ⚠️ **缺少深度**: 无法替代真正阅读原书

#### 实现挑战

1. 如何找到高质量的书评/读书笔记？
2. 如何整合多个来源的不同解读？
3. 如何明确标注"这是AI摘要，建议阅读原书"？

---

## 🔧 技术实现要点

### 1. 智能信息获取适配

#### Phase 0检查点的书籍场景判断

**检查点1: 时效性检查**
```python
if "book" in user_input or "书" in user_input:
    # 提取书名和出版年份
    book_name, pub_year = extract_book_info(user_input)

    if pub_year >= 2025:
        # 新书，触发WebSearch找最新书评
        trigger_search(f"{book_name} 书评 2025")
    else:
        # 经典书籍，不触发时效性检查
        pass
```

**检查点2: 信息完整性检查**
```python
if user_provides_only_book_name():
    # 用户只提供书名，触发搜索找简介
    trigger_search(f"{book_name} 简介 豆瓣")
    # 搜索章节目录
    trigger_search(f"{book_name} 目录")
elif user_provides_chapter_summary(length > 200):
    # 用户提供详细章节摘要，不触发
    pass
```

**检查点3: URL检测**
```python
if url.contains("douban.com/book"):
    # 豆瓣书籍链接
    trigger_fetch(url)
elif url.contains("goodreads.com"):
    # Goodreads链接
    trigger_fetch(url)
```

#### 书籍信息源优先级

| 来源 | 优先级 | 信息类型 |
|-----|--------|---------|
| 豆瓣读书 | 高 | 简介、目录、评分、书评 |
| Goodreads | 高 | 英文书籍信息 |
| Amazon | 中 | 书籍详情、目录 |
| 知乎读书 | 中 | 中文书籍讨论 |
| 出版社官网 | 低 | 官方简介 |

---

### 2. 文件命名与元数据

#### Frontmatter设计（方案A：章节分析）

```yaml
---
source_type: book
book_title: 复杂
book_author: Melanie Mitchell
book_pub_year: 2009
chapter: 1
chapter_title: 蚂蚁的智慧
created: 2025-10-21
information_sources:
  - type: web_search
    query: "复杂 Melanie Mitchell 豆瓣"
    triggered_by: "信息完整性检查"
tags:
  - 复杂系统
  - 涌现
  - 集群智能
related_pillars:
  - 系统科学
  - 生物学
entities:
  - concepts/集群智能
related:
  - inbox/2025-10-22-book-复杂-第2章-动力学与混沌.md
---
```

#### Frontmatter设计（全书总结）

```yaml
---
source_type: book_summary
book_title: 复杂
book_author: Melanie Mitchell
book_pub_year: 2009
created: 2025-10-30
chapter_analyses:
  - inbox/2025-10-21-book-复杂-第1章-蚂蚁的智慧.md
  - inbox/2025-10-22-book-复杂-第2章-动力学与混沌.md
  - inbox/2025-10-23-book-复杂-第3章-遗传算法.md
  # ... 所有章节
tags:
  - 复杂系统
  - 系统科学
related_pillars:
  - 系统科学
entities:
  - concepts/涌现
  - concepts/自组织
  - concepts/反馈循环
---
```

---

### 3. 章节间知识链接策略

#### Step 5: Knowledge Linking的书籍优化

**优先匹配同一本书**:
```python
def knowledge_linking_for_books(current_analysis):
    # 提取当前分析的书名
    book_title = current_analysis.frontmatter.book_title

    # Step 1: 搜索同一本书的其他章节
    same_book_chapters = grep_search(
        pattern=f"book_title: {book_title}",
        path="_knowledge-base/inbox/"
    )

    # Step 2: 在同书章节中搜索核心概念
    for concept in extract_concepts(current_analysis):
        matches = search_in_files(
            concept,
            files=same_book_chapters
        )
        if matches:
            suggest_link(matches, priority="high")

    # Step 3: 再搜索其他entity
    general_matches = grep_search(
        pattern=concept,
        path="_knowledge-base/entities/"
    )
    suggest_link(general_matches, priority="medium")
```

**全书总结的自动链接**:
```python
def create_book_summary(book_title):
    # 自动找到所有章节分析
    chapters = find_all_chapters(book_title)

    # 在frontmatter中列出所有章节
    frontmatter.chapter_analyses = chapters

    # 提取跨章节的核心概念
    cross_chapter_concepts = extract_common_concepts(chapters)

    # 建议创建entity
    for concept in cross_chapter_concepts:
        suggest_entity(concept)
```

---

## 📊 方案对比表

| 维度 | 方案A: 渐进式 | 方案B: 整书摘要 | 方案C: AI辅助 |
|-----|-------------|---------------|-------------|
| **适用场景** | 正在读书 | 已读完书 | 未读书 |
| **分析深度** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **知识网络** | 自然生长 | 一次性建立 | 初步框架 |
| **时间投入** | 分散（随阅读） | 集中（1次对话） | 最少（1次） |
| **信息来源** | 用户阅读+AI搜索 | 用户摘要+AI搜索 | AI搜索为主 |
| **entity提炼** | 多次、深入 | 一次、宏观 | 困难 |
| **可追溯性** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **实现难度** | 中 | 低 | 高 |

---

## 🎯 推荐方案

**优先实现**: **方案A（渐进式分析）**

**理由**:
1. ✅ 最符合实际阅读场景
2. ✅ 分析深度和质量最高
3. ✅ 知识网络生长最自然
4. ✅ 实现难度适中

**后续考虑**: 方案B作为补充（支持已读完书的快速总结）

**暂不实现**: 方案C（依赖外部书评质量，技术挑战大）

---

## ❓ 待Ryan澄清的问题

### 问题1: 使用场景优先级
**你最常遇到的场景是？**
- [ ] A: 正在读书，想分析当前章节（渐进式）
- [ ] B: 已读完书，想做整体总结（整书摘要）
- [ ] C: 未读书，想让AI提取核心内容（AI辅助）

### 问题2: 分析深度偏好
**对于章节级分析，你期望的深度是？**
- [ ] A: 完整分析（Step 1-8全执行，深入但耗时）
- [ ] B: 简化分析（跳过某些步骤，如领域定位）
- [ ] C: 可选深度（重要章节完整分析，其他章节简化）

### 问题3: 文件组织偏好
**同一本书的多个章节分析，你希望如何组织？**
- [ ] A: 全部平铺在inbox/（靠命名规范区分）
- [ ] B: 创建子文件夹inbox/books/[书名]/
- [ ] C: 使用tag组织（不改变文件结构）

### 问题4: 命名规范偏好
**你更喜欢哪种章节命名方式？**
- [ ] A: `2025-10-21-book-复杂-第1章-蚂蚁的智慧.md`（详细）
- [ ] B: `2025-10-21-book-复杂-ch01.md`（简洁）
- [ ] C: `2025-10-21-book-复杂-涌现概念.md`（主题导向）

---

*方案设计版本: v1.0*
*创建日期: 2025-10-28*
*等待Ryan反馈后进入实施阶段*
