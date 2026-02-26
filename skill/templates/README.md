# Cognitive Map 文件模板

> **作用**: 统一管理所有文件格式模板，确保AI执行时能快速索引和使用

---

## 📁 模板列表

### 1. Inbox分析文件模板
**文件**: [inbox-analysis.template.md](./inbox-analysis.template.md)

**用途**: 每次使用cognitive-map分析新信息时，自动生成的分析文件格式

**关键更新**（v2.0 - Epic-10）:
- ✅ 新增 `information_sources` frontmatter字段
- ✅ 统一用词（"Step"而非"阶段"）
- ✅ 完整的8步工作流结构

**使用时机**: Step 7自动保存时

---

### 2. Entity模板

#### 2.1 概念Entity
**文件**: [entity-concept.template.md](./entity-concept.template.md)

**用途**: 创建跨领域核心概念的知识节点

**适用于**:
- 跨领域出现的普遍性概念（如"涌现"、"power-vs-control"）
- 触及五支柱深层原理的概念
- 重复出现的问题模式

**关键section**:
- 跨领域实例
- 深层原理
- 可能的解决模式

---

#### 2.2 人物Entity
**文件**: [entity-person.template.md](./entity-person.template.md)

**用途**: 记录领域内有影响力的人物

**适用于**:
- 学者、思想家、创业者
- 在多次分析中反复提及的人物
- 对领域有重大贡献的人物

**关键section**:
- 核心贡献
- 思想特点
- 相关人物/概念/技术

---

#### 2.3 技术Entity
**文件**: [entity-technology.template.md](./entity-technology.template.md)

**用途**: 记录重要技术及其演化

**适用于**:
- 跨领域应用的技术（如Transformer、CRISPR）
- 有重大影响的技术突破
- 技术演化的关键节点

**关键section**:
- 核心原理
- 应用领域
- 技术演化（上游/下游/横向）
- 局限与挑战

---

## 🔧 使用指南

### Frontmatter字段说明

#### information_sources（Epic-10新增）

**作用**: 记录AI在分析过程中搜索/抓取的所有信息来源

**格式**:
```yaml
information_sources:
  - type: web_search / web_fetch
    query: "搜索关键词"           # web_search时必填
    url: "https://..."          # web_fetch时必填
    triggered_by: "触发原因"      # 必填
    urgency: "critical/important/optional"  # 动态检测时填写
    timestamp: "2025-10-28T14:30:00"       # 必填
    top_results: [...]          # web_search时必填
    tool_used: "工具名称"        # web_fetch时可选
```

**触发原因示例**:
- "时效性检查"
- "信息完整性检查"
- "用户提供URL"
- "关键背景知识缺失"
- "数据验证需求"

**完整规范**: 参见 [INFORMATION_RETRIEVAL.md](../INFORMATION_RETRIEVAL.md)

---

### 双向链接规范

#### Frontmatter层（机器可读）
```yaml
# 在分析文件中
entities:
  - entities/concepts/概念名.md
related:
  - entities/concepts/概念名.md

# 在entity文件中
related:
  - inbox/2025-10-28-xxx.md
```

#### 正文层（人类可读）
```markdown
# 在分析文件的"相关概念"section
## 相关概念 (Identified Entities)

- [[entities/concepts/概念名]] - 概念描述

# 在entity文件的"跨领域实例"section
### 领域名/场景
- **来源**: [[inbox/2025-10-28-xxx.md]]
- **表现**: ...
```

---

## 📊 模板版本历史

### v2.0 (2025-10-28) - Epic-10
- ✅ 新增 `information_sources` 字段
- ✅ 统一用词（Step而非阶段）
- ✅ 创建统一的templates目录
- ✅ 补充完整的entity模板

### v1.0 (2025-10-21) - 初始版本
- 基础的inbox和entity模板
- 分散在 `_knowledge-base/` 目录中

---

## 🔗 相关文档

- **执行逻辑**: [SKILL.md](../SKILL.md) - 主工作流程
- **信息获取**: [INFORMATION_RETRIEVAL.md](../INFORMATION_RETRIEVAL.md) - 搜索判断逻辑
- **Entity识别**: [ENTITY_IDENTIFICATION.md](../ENTITY_IDENTIFICATION.md) - Entity创建指南
- **问题分析**: [PROBLEM_ANALYSIS.md](../PROBLEM_ANALYSIS.md) - Step 1-2方法论
- **领域定位**: [DOMAIN_POSITIONING.md](../DOMAIN_POSITIONING.md) - Step 3-4方法论
- **知识链接**: [KNOWLEDGE_LINKING.md](../KNOWLEDGE_LINKING.md) - Step 5方法论

---

## 💡 最佳实践

### 使用模板时
1. **完整填写frontmatter**: 所有必填字段都要填写
2. **保持格式一致**: 严格遵循模板结构
3. **双向链接**: 确保frontmatter和正文都建立链接
4. **记录来源**: information_sources字段完整记录所有搜索

### 更新模板时
1. **向后兼容**: 新增字段设为可选，不破坏现有文件
2. **更新版本号**: 在README中记录变更
3. **同步更新**: 同时更新相关的方法论文档

---

*模板维护者: cognitive-map Skill*
*最后更新: 2025-10-28 (Epic-10)*
