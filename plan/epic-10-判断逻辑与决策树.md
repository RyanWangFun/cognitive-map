# 智能信息获取：判断逻辑与决策树

> **关联**: [epic-10-智能信息获取-设计方案.md](./epic-10-智能信息获取-设计方案.md)
>
> **作用**: 本文档是AI执行时的参考手册，提供明确的判断逻辑、决策树和伪代码

---

## 🌲 核心决策树

```
用户提供输入
    ↓
┌─────────────────────────────────────┐
│ Step 0 (隐含): 信息充分性检查       │
└─────────────────────────────────────┘
    ↓
[检查点1] 是否为时效性事件?
    ├─ YES → 触发WebSearch → 继续检查
    └─ NO → 继续检查
    ↓
[检查点2] 用户提供的信息是否完整?
    ├─ NO → 触发WebSearch或WebFetch → 继续检查
    └─ YES → 继续检查
    ↓
[检查点3] 是否包含URL?
    ├─ YES → 触发WebFetch抓取原文 → 继续检查
    └─ NO → 继续分析
    ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
进入正式分析流程 (Step 1-8)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    ↓
[动态检查点4] 分析过程中是否发现知识缺口?
    ├─ YES → 触发WebSearch补充 → 继续分析
    └─ NO → 继续分析
    ↓
完成分析 → 保存文件（包含搜索记录）
```

---

## 📋 检查点1: 时效性检查

### 判断逻辑

```python
def check_timeliness(user_input: str) -> dict:
    """
    检查用户输入是否涉及时效性事件

    Returns:
        {
            "needs_search": bool,
            "reason": str,
            "search_query": str
        }
    """
    # 提取时间信息
    time_patterns = [
        r"202[5-9]年",           # 2025-2029年
        r"20[3-9]\d年",          # 2030年之后
        r"最近|近期|刚刚|今天|昨天|本周|本月",
        r"latest|recent|today|yesterday|this week"
    ]

    # 检查是否包含时间模式
    for pattern in time_patterns:
        if re.search(pattern, user_input):
            # 提取事件主体
            event_subject = extract_main_subject(user_input)

            return {
                "needs_search": True,
                "reason": "时效性事件（超出训练数据范围）",
                "search_query": f"{event_subject} {extract_time_range(user_input)}"
            }

    return {"needs_search": False}
```

### 触发案例

| 用户输入 | 判断结果 | 搜索关键词 |
|---------|---------|-----------|
| "分析2025年10月的安世半导体事件" | ✅ 触发 | "安世半导体 2025年10月" |
| "最近OpenAI发布了什么?" | ✅ 触发 | "OpenAI 最新发布 2025" |
| "今天的AI新闻" | ✅ 触发 | "AI新闻 2025-10-28" |
| "分析Transformer论文(2017)" | ❌ 不触发 | - |
| "讨论系统科学的基本原理" | ❌ 不触发 | - |

---

## 📋 检查点2: 信息完整性检查

### 判断逻辑

```python
def check_information_completeness(user_input: str) -> dict:
    """
    检查用户提供的信息是否完整

    Returns:
        {
            "needs_search": bool,
            "reason": str,
            "search_query": str
        }
    """
    # 字数检查
    word_count = len(user_input)

    # 如果用户已经提供详细内容（>200字），可能不需要搜索
    if word_count > 200:
        return {"needs_search": False}

    # 检查是否包含专有名词
    has_proper_noun = detect_proper_nouns(user_input)

    if word_count < 100 and has_proper_noun:
        # 用户只提供了简短的关键词或事件名称
        proper_nouns = extract_proper_nouns(user_input)

        # 检查AI是否了解这些专有名词
        unknown_nouns = [n for n in proper_nouns if not is_in_knowledge_base(n)]

        if unknown_nouns:
            return {
                "needs_search": True,
                "reason": "信息不完整（用户仅提供关键词）",
                "search_query": f"{' '.join(unknown_nouns)} 是什么 最新进展"
            }

    return {"needs_search": False}
```

### 触发案例

| 用户输入 | 字数 | 判断结果 | 原因 |
|---------|-----|---------|------|
| "分析安世半导体事件" | 9字 | ✅ 触发 | 太简短，需要背景 |
| "分析Nexperia公司" | 11字 | ✅ 触发 | 专有名词，AI不了解 |
| [500字详细新闻摘要] | 500字 | ❌ 不触发 | 信息充分 |
| "讨论系统韧性的概念" | 10字 | ❌ 不触发 | 抽象概念，无需搜索 |

---

## 📋 检查点3: URL检测

### 判断逻辑

```python
def check_url_presence(user_input: str) -> dict:
    """
    检查用户是否提供了URL

    Returns:
        {
            "needs_fetch": bool,
            "reason": str,
            "url": str,
            "tool": str  # "WebFetch" or "mcp__fetch__fetch"
        }
    """
    # URL检测模式
    url_pattern = r'https?://[^\s]+'

    urls = re.findall(url_pattern, user_input)

    if urls:
        return {
            "needs_fetch": True,
            "reason": "用户提供了URL",
            "url": urls[0],  # 取第一个URL
            "tool": "mcp__fetch__fetch"  # 优先使用MCP工具
        }

    return {"needs_fetch": False}
```

### 触发案例

| 用户输入 | 判断结果 | 工具选择 |
|---------|---------|---------|
| "分析这篇文章 https://example.com/article" | ✅ 触发 | mcp__fetch__fetch |
| "学习 https://arxiv.org/abs/1234.5678" | ✅ 触发 | mcp__fetch__fetch |
| "分析安世半导体事件" | ❌ 不触发 | - |

---

## 📋 检查点4: 动态知识缺口检测（分析中）

### 判断逻辑

```python
def check_knowledge_gap_during_analysis(context: str) -> dict:
    """
    在分析过程中动态检测知识缺口

    Args:
        context: 当前正在分析的上下文

    Returns:
        {
            "needs_search": bool,
            "reason": str,
            "search_query": str,
            "urgency": str  # "critical" | "important" | "optional"
        }
    """
    # 场景1: 需要验证具体数据
    if contains_uncertain_facts(context):
        uncertain_fact = extract_uncertain_fact(context)
        return {
            "needs_search": True,
            "reason": "需要验证具体数据的准确性",
            "search_query": uncertain_fact,
            "urgency": "critical"
        }

    # 场景2: 提到不了解的技术/概念
    if contains_unknown_concept(context):
        unknown_concept = extract_unknown_concept(context)

        # 判断这个概念对分析的重要性
        importance = assess_importance(unknown_concept, context)

        if importance == "critical":
            return {
                "needs_search": True,
                "reason": "关键背景知识缺失",
                "search_query": f"{unknown_concept} 是什么 作用",
                "urgency": "critical"
            }

    # 场景3: Step 3-4中需要补充历史背景
    if in_step_3_or_4() and lacks_historical_context():
        missing_context = identify_missing_context()
        return {
            "needs_search": True,
            "reason": "需要补充历史背景",
            "search_query": missing_context,
            "urgency": "important"
        }

    return {"needs_search": False}
```

### 触发场景

| 分析阶段 | 触发条件 | 搜索查询示例 | 紧急度 |
|---------|---------|------------|--------|
| Step 1-2 | 提到具体数字但不确定 | "安世半导体 70%芯片 欧洲生产" | critical |
| Step 3-4 | 需要历史背景 | "荷兰半导体出口政策 历史" | important |
| Step 3-4 | 提到不了解的技术 | "ASML光刻机 是什么" | critical |
| Step 5 | 发现潜在关联但不确定 | "特里芬难题 供应链" | optional |

### 紧急度判断规则

```python
def assess_urgency(missing_info: str, context: str) -> str:
    """
    判断缺失信息的紧急度
    """
    # Critical: 核心事实、关键数据、主要概念
    if is_core_fact(missing_info) or is_key_concept(missing_info):
        return "critical"

    # Important: 历史背景、上游事件、相关政策
    if is_background_info(missing_info):
        return "important"

    # Optional: 侧面信息、补充材料、跨领域类比
    return "optional"
```

**处理策略**:
- **critical**: 立即暂停分析，搜索后继续
- **important**: 在当前步骤结束前搜索
- **optional**: 仅在有余力时搜索，否则跳过

---

## 🔧 工具选择决策树

```
需要获取信息
    ↓
[判断1] 用户是否提供了URL?
    ├─ YES → 使用 mcp__fetch__fetch 抓取
    │         ↓
    │    [判断] 抓取成功?
    │      ├─ YES → 完成
    │      └─ NO → 降级使用 WebFetch
    │
    └─ NO → 继续判断
        ↓
[判断2] 需要搜索什么类型的内容?
    ├─ 最新新闻/事件 → WebSearch
    │    ↓
    │   找到权威报道的URL → WebFetch抓取全文
    │
    ├─ 具体数据验证 → WebSearch (快速获取数据)
    │
    └─ 背景知识补充 → WebSearch (获取多个来源)
```

---

## 📝 完整执行伪代码

```python
def cognitive_map_analysis(user_input: str):
    """
    Cognitive Map 完整分析流程（包含智能信息获取）
    """
    # ============================================
    # Phase 0 (隐含): 信息充分性检查
    # ============================================

    information_sources = []  # 记录所有信息来源

    # 检查点1: 时效性
    timeliness_check = check_timeliness(user_input)
    if timeliness_check["needs_search"]:
        print("📡 信息充分性检查：检测到时效性事件")
        print(f"正在搜索最新信息...\n- 搜索关键词: {timeliness_check['search_query']}")

        search_results = WebSearch(timeliness_check["search_query"])
        information_sources.append({
            "type": "web_search",
            "triggered_by": "时效性检查",
            "query": timeliness_check["search_query"],
            "results": search_results
        })

        print(f"✓ 搜索完成，发现 {len(search_results)} 个相关结果")

    # 检查点2: 信息完整性
    completeness_check = check_information_completeness(user_input)
    if completeness_check["needs_search"]:
        print("📡 信息充分性检查：用户提供信息不完整")
        print(f"正在搜索背景信息...\n- 搜索关键词: {completeness_check['search_query']}")

        search_results = WebSearch(completeness_check["search_query"])
        information_sources.append({
            "type": "web_search",
            "triggered_by": "信息完整性检查",
            "query": completeness_check["search_query"],
            "results": search_results
        })

        print(f"✓ 搜索完成，已补充背景信息")

    # 检查点3: URL检测
    url_check = check_url_presence(user_input)
    if url_check["needs_fetch"]:
        print("📡 检测到URL，正在抓取原文...")

        article_content = mcp__fetch__fetch(url_check["url"])
        information_sources.append({
            "type": "web_fetch",
            "triggered_by": "用户提供URL",
            "url": url_check["url"],
            "fetched_at": datetime.now().isoformat()
        })

        print(f"✓ 原文抓取完成")

    # ============================================
    # Phase 1-3: 正式分析流程
    # ============================================

    print("\n📋 Cognitive Map Analysis Workflow\n")
    print("即将执行：")
    print("◯ Step 1-2: 问题识别和分层")
    print("◯ Step 3-4: 领域定位和知识脉络")
    print("◯ Step 5: Knowledge Linking")
    print("...\n")

    # Step 1-2: 问题识别和分层
    analysis = step_1_2_problem_identification(user_input, information_sources)

    # Step 3-4: 领域定位和知识脉络
    analysis = step_3_4_domain_positioning(analysis)

    # 检查点4: 动态知识缺口检测
    gap_check = check_knowledge_gap_during_analysis(analysis)
    if gap_check["needs_search"] and gap_check["urgency"] in ["critical", "important"]:
        print(f"\n📡 分析中检测到知识缺口：{gap_check['reason']}")
        print(f"正在补充信息...\n- 搜索关键词: {gap_check['search_query']}")

        search_results = WebSearch(gap_check["search_query"])
        information_sources.append({
            "type": "web_search",
            "triggered_by": gap_check["reason"],
            "query": gap_check["search_query"],
            "urgency": gap_check["urgency"],
            "results": search_results
        })

        print(f"✓ 信息补充完成，继续分析\n")

    # Step 5-8: 继续完成分析
    analysis = step_5_knowledge_linking(analysis)
    analysis = step_6_exploration_boundaries(analysis)

    # ============================================
    # Step 7: 保存（包含搜索记录）
    # ============================================

    save_analysis_with_sources(analysis, information_sources)

    # ============================================
    # Step 8: Entity识别
    # ============================================

    suggest_entities(analysis)

    # 完成
    print("\n✅ Cognitive Map Analysis 完成")
    print_execution_summary(information_sources)
```

---

## 🎯 关键实现要点

### 1. 搜索时机的透明化

每次触发搜索时，必须向用户明确说明：
```python
print("📡 信息充分性检查：检测到 [触发原因]")
print("正在搜索最新信息...")
print(f"- 搜索关键词: {search_query}")
print(f"- 信息来源: {tool_name}")
print(f"\n✓ 搜索完成，发现 {count} 个相关结果，已整合到分析中。")
```

### 2. 搜索结果的结构化记录

所有搜索必须记录在 `information_sources` 列表中：
```python
information_sources = [
    {
        "type": "web_search",           # 或 "web_fetch"
        "triggered_by": "时效性检查",    # 触发原因
        "query": "安世半导体 2025",      # 搜索关键词
        "urgency": "critical",           # 仅动态检测时有
        "results": [...]                 # 搜索结果
    }
]
```

### 3. 多来源信息的整合

当有多个搜索结果时：
- 优先使用权威来源（主流媒体、官方文件、学术论文）
- 多个来源一致时，增加信心
- 多个来源冲突时，标注"存在不同说法"并列出各方观点

### 4. 搜索失败的处理

如果搜索未找到有价值信息：
```python
if not search_results or len(search_results) == 0:
    print("⚠️ 搜索结果有限，将基于已有信息进行分析")
    print("（分析可能不完整，建议用户补充更多背景信息）")
```

---

## 🔍 判断逻辑自检清单

在实际执行时，AI应该自问：

**Phase 0启动时**:
- [ ] 用户提到的事件是2025年之后的吗？
- [ ] 用户只提供了不到100字的描述吗？
- [ ] 用户提供了URL吗？

**分析过程中**:
- [ ] 我正在写一个具体数字，但不确定是否准确？
- [ ] 我提到了一个技术/概念，但不确定它是什么？
- [ ] 我正在描述历史背景，但信息有缺口？

**如果任何一项为"是"，考虑触发搜索**

---

*判断逻辑版本: v1.0*
*创建日期: 2025-10-28*
