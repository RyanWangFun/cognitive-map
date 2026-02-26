# Cognitive Map 工作流程重构计划

> **创建日期**: 2025-10-21
> **状态**: 待执行
> **目标**: 解决entity识别重复、双向链接混乱、工作区定位不清等核心问题

---

## 问题诊断总结

### 1. 流程层面问题

**问题1.1: Entity识别被触发两次**
- **第一次**: Step 7保存时，AI识别潜在entity并生成"待提炼的概念"清单
- **第二次**: Step 8，AI再次识别是否值得创建entity
- **后果**: 重复劳动，标准不一致，清单未被完整处理，导致部分项目悬空

**问题1.2: Step 5和Step 8职责交叉**
- Step 5（KNOWLEDGE_LINKING.md）职责溢出，包含了"创建新Entity"的建议
- Step 8（ENTITY_IDENTIFICATION.md）应该负责entity全流程，但没有明确分离

**问题1.3: "待提炼的概念"定位不清**
- 既像工作区（生成了清单），又不像工作区（没有被完整处理）
- 作为永久内容区存放entity链接很别扭
- 应该有独立的"相关概念"区域

### 2. 双向链接问题

**问题2.1: 链接逻辑散落**
- KNOWLEDGE_LINKING.md提到链接，但没说怎么建立双向
- ENTITY_IDENTIFICATION.md说要双向链接，但执行不完整
- SKILL.md描述了流程，但与模块文档不一致

**问题2.2: 链接位置混乱**
- Entity链接应该在"相关概念"区域（正文永久内容）
- 不应该在"待提炼的概念"（临时工作区）
- Frontmatter和正文都应该建立维基链接

### 3. 模板问题

**问题3.1: inbox模板缺少"相关概念"section**
- 当前只有"待提炼的概念"
- 缺少正式的entity链接归宿

**问题3.2: 状态转换规则不明确**
- 什么时候从`[ ]`变成`[x]`
- 什么时候从反引号变成维基链接
- 什么时候删除已完成项

---

## 调整方案：方案A（一次性识别与创建）

### 核心原则

1. **Entity识别只在Step 8进行** - 不在保存时预先识别
2. **不使用"待提炼的概念"中间状态** - 识别和创建一次性完成
3. **"相关概念"作为entity链接的永久归宿** - 清晰分离工作区和内容区
4. **双向链接集中在ENTITY模块处理** - KNOWLEDGE_LINKING只负责链接已有知识

---

## 调整计划

### 阶段1: 修改核心流程文档

#### 1.1 修改 `SKILL.md`

**调整Step 5描述**:

```markdown
### Step 5: 知识链接 (半自动)

**目标**: 将新信息与**已有知识网络**建立连接。

**重要**: 此步骤只链接已存在的知识（inbox文件、已有entities），不涉及创建新entity。

AI执行流程:
1. 提取链接种子（核心概念、问题模式等）
2. 搜索知识库（inbox/和entities/）
3. 评估连接质量
4. 生成链接建议卡片
5. 用户确认后，自动执行双向链接

📄 完整方法论，参见 [KNOWLEDGE_LINKING.md](KNOWLEDGE_LINKING.md)
```

**调整Step 7描述**:

```markdown
### Step 7: Auto-save to Knowledge Base

**自动保存机制**: 完成五阶段分析后，系统会自动保存完整的分析结果。

**保存位置**: `$KNOWLEDGE_BASE_PATH/inbox/YYYY-MM-DD-[type]-[topic].md`

**保存内容**:
- 完整的五阶段分析
- 自动生成的标签（领域、支柱、概念）
- 信息源引用
- 空的"相关概念"section（待Step 8填充）

**注意**: 此时不进行entity识别，entity识别在下一步（Step 8）进行。
```

**调整Step 8描述**:

```markdown
### Step 8: Entity识别与生成（AI主动建议）

**自动触发**: 保存到inbox/后，AI会分析是否值得创建entity。

**AI判断标准**（详见 [ENTITY_IDENTIFICATION.md](ENTITY_IDENTIFICATION.md)）:
- ✅ 跨领域连接: 同一概念在2个以上领域出现
- ✅ 五支柱深层原理: 触及核心原理（涌现、反馈、进化等）
- ✅ 重要人物/组织: 领域内有影响力的人物或机构
- ✅ 重复问题模式: 结构相似的问题在多次分析中出现

**工作流程**:
1. AI识别值得提炼的entity → 生成详细建议
2. 用户确认 → AI一次性完成:
   a. 创建/更新entity文件
   b. **在原分析的"相关概念"section添加维基链接**（正文）
   c. 更新原分析的frontmatter `entities`字段
   d. 在entity文件中建立反向链接（frontmatter和正文）
3. AI确认消息 → 显示双向链接状态

**Entity文件结构**:
- frontmatter（元数据、标签、反向链接）
- 概念定义
- 跨领域实例（每个实例链接到inbox分析）
- 深层原理
- 可能的解决模式

**维护原则**: 宁缺毋滥，只创建真正有价值的知识节点。
```

#### 1.2 修改 `KNOWLEDGE_LINKING.md`

**删除以下内容**:
- Step 5中的"建议行动: 创建新Entity"
- 所有关于entity创建的描述
- "与Workflow的集成"中Step 8之后的流程

**修改"半自动链接建议机制"section**:

```markdown
## 半自动链接建议机制

知识链接采用**半自动模式**：AI识别并建议连接，用户确认后自动执行双向链接。

**重要**: 此机制只处理**链接已有知识**，不涉及创建新entity。

### AI触发时机

1. **完成五阶段分析后** - 自动执行提取种子+搜索
2. **发现2个以上相关分析时** - 主动提示建立概念/模式链接
3. **识别跨领域类比时** - 提示可能的cross-domain链接

**注意**: 如果搜索发现相关概念尚未提炼为entity，AI会记录这个观察，但**不在此步骤建议创建entity**。Entity的识别和创建统一在Step 8进行。
```

**添加新section**:

```markdown
## 与Entity识别的关系

**清晰分工**:
- **知识链接（Step 5）**: 链接到已存在的inbox文件和entities
- **Entity识别（Step 8）**: 识别并创建新的entity，建立双向链接

**协同工作**:
- 在Step 5搜索时，AI可能发现某个概念在多个分析中出现，但尚未提炼为entity
- AI会记录这个观察："这个概念[X]在3个分析中都出现了，可能值得提炼为entity"
- 但**不在此时建议创建**，而是在Step 8统一处理
```

#### 1.3 修改 `ENTITY_IDENTIFICATION.md`

**添加"工作流程定位"section**:

```markdown
## 工作流程定位

Entity识别与生成是整个cognitive-map workflow的**最后一步**（Step 8），在以下步骤完成后触发：

1. ✅ 五阶段问题识别（Step 1-2）
2. ✅ 领域定位与知识脉络（Step 3-4）
3. ✅ 知识链接（Step 5）- 链接到已有知识
4. ✅ 探索边界（Step 6）
5. ✅ 自动保存到inbox/（Step 7）
6. ← **当前步骤**: Entity识别与生成（Step 8）

**核心职责**:
- 识别值得提炼为独立知识节点的概念/人物/技术/问题
- 创建或更新entity文件
- **建立完整的双向链接**（frontmatter + 正文）
```

**修改"Entity生成流程"section**:

```markdown
## Entity生成流程

### 用户确认后的执行步骤

当用户确认创建entity后，AI执行以下步骤：

#### 1. 检查是否已存在
```bash
检查 _knowledge-base/entities/[category]/[name].md 是否存在
```

#### 2. 创建/更新Entity文件

**新建Entity**:
- 使用对应的模板（.template.md）
- 填充frontmatter
- 填充跨领域实例、深层原理等内容
- 保存文件

**更新现有Entity**:
- 读取现有文件
- 在"跨领域实例"section追加新实例
- 更新`last_updated`和frontmatter的`related`数组
- 保存文件

#### 3. 建立双向链接

这是**最关键**的步骤，需要在两个层面建立链接：

##### 3.1 更新原始分析文件

**A. Frontmatter层（机器可读）**:
```yaml
entities:
  - concepts/power-vs-control  # 添加entity路径
related:
  - entities/concepts/power-vs-control.md  # 添加完整路径
```

**B. 正文层（人类可读）**:
在"相关概念"section添加维基链接：
```markdown
## 相关概念 (Identified Entities)

- [[entities/concepts/power-vs-control]] - 力量与控制的张力
```

**重要**:
- "相关概念"section是entity链接的**永久归宿**
- 使用维基链接格式`[[entities/concepts/xxx]]`
- 如果section不存在，AI应自动创建

##### 3.2 更新Entity文件（反向链接）

**A. Frontmatter层**:
```yaml
related:
  - inbox/2025-10-21-article-xxx.md  # 添加原始分析的路径
```

**B. 正文层**:
在"跨领域实例"section中：
```markdown
### [领域名称]
- **来源**: [[inbox/2025-10-21-article-xxx]]
- **表现**: [具体说明]
- **突破/挑战**: [具体说明]
```

#### 4. 确认消息

```
✅ Entity已创建: _knowledge-base/entities/concepts/power-vs-control.md

双向链接已建立:
  ✓ 原始分析 frontmatter: entities + related
  ✓ 原始分析"相关概念": 维基链接
  ✓ Entity frontmatter: related
  ✓ Entity"跨领域实例": 来源链接

已记录的跨领域连接:
  - 化学（选择性氧化）
  - AI（对齐问题）
```
```

**删除所有关于"待提炼的概念"的描述**。

### 阶段2: 修改模板文件

#### 2.1 修改 `_knowledge-base/inbox/.template.md`

**删除**:
```markdown
## 待提炼的概念 (AI自动识别)

- [ ] `concepts/[概念名]` - [简短说明]
```

**添加**（在"关键洞察"之后）:
```markdown
---

## 相关概念 (Identified Entities)

> 本分析提炼出的可复用知识节点

<!-- AI在Step 8创建entity后会自动填充此区域 -->

---
```

**最终结构**:
```markdown
---
[frontmatter]
---

# [标题]

## 阶段1-5: [五阶段分析]

## 知识链接

## 探索边界

## 关键洞察

## 相关概念 (Identified Entities)
<!-- Step 8填充 -->

---

*由 cognitive-map Skill 自动生成*
```

#### 2.2 Entity模板文件（无需修改）

`_knowledge-base/entities/concepts/.template.md`等文件已经符合要求，无需调整。

### 阶段3: 修改AI操作协议

#### 3.1 在 `ENTITY_IDENTIFICATION.md` 添加"AI执行清单"

```markdown
## AI执行清单（Step 8）

当用户确认创建entity后，AI必须按顺序执行以下操作：

### 执行前检查
- [ ] 确认原始分析文件已保存到inbox/
- [ ] 确认原始分析文件有"相关概念"section（如没有则创建）

### 创建/更新Entity
- [ ] 检查entity是否已存在
- [ ] 如新建：使用模板创建文件
- [ ] 如更新：读取现有文件并追加实例
- [ ] 填充所有必需字段（概念定义、跨领域实例、深层原理）
- [ ] 保存entity文件

### 建立双向链接
- [ ] **原始分析 frontmatter**: 添加到`entities`和`related`数组
- [ ] **原始分析正文**: 在"相关概念"section添加维基链接`[[entities/xxx/yyy]]`
- [ ] **Entity frontmatter**: 添加到`related`数组
- [ ] **Entity正文**: 在"跨领域实例"中添加来源链接`[[inbox/xxx]]`

### 确认与通知
- [ ] 生成确认消息，列出所有建立的链接
- [ ] 确认frontmatter和正文的链接都已创建

### 常见错误预防
- ❌ 不要在"待提炼的概念"中操作（该section已不存在）
- ❌ 不要只更新frontmatter而忘记正文
- ❌ 不要只更新原始分析而忘记entity
- ✅ 确保双向链接在两个文件的两个层面都建立
```

---

## 执行顺序

### 优先级1: 核心流程文档（立即执行）
1. `SKILL.md` - 调整Step 5/7/8描述
2. `KNOWLEDGE_LINKING.md` - 删除entity创建相关内容，明确分工
3. `ENTITY_IDENTIFICATION.md` - 添加完整的双向链接流程和AI执行清单

### 优先级2: 模板文件（立即执行）
4. `_knowledge-base/inbox/.template.md` - 删除"待提炼的概念"，添加"相关概念"

### 优先级3: 测试与验证（修改完成后）
5. 用一篇新文章测试完整流程
6. 验证双向链接是否在frontmatter和正文都建立
7. 验证"相关概念"section是否正确填充

---

## 验证标准

### 流程验证
- ✅ Entity识别只在Step 8触发一次
- ✅ 不存在"待提炼的概念"section
- ✅ "相关概念"section作为entity链接的归宿

### 链接验证
执行`grep -r "entities/concepts/xxx" _knowledge-base/`应返回：
- 原始分析的frontmatter（`entities:`和`related:`）
- 原始分析的正文（`## 相关概念`）
- Entity的frontmatter（`related:`）
- Entity的正文（`## 跨领域实例`）

### 文档一致性验证
- ✅ SKILL.md、KNOWLEDGE_LINKING.md、ENTITY_IDENTIFICATION.md描述一致
- ✅ 模板文件与流程描述匹配
- ✅ 没有矛盾或重复的职责描述

---

## 遗留问题处理

### 已存在的inbox文件

对于已经生成的包含"待提炼的概念"的文件：
- **选项A**: 手动迁移到"相关概念"（如果entity已创建）
- **选项B**: 保持不变，作为旧版本（推荐）
- **选项C**: 批量迁移脚本（如需要可开发）

### 已创建但链接不完整的entities

可能需要：
- 检查已有entities的反向链接是否完整
- 补充缺失的正文维基链接
- 统一frontmatter格式

---

## 预期效果

调整完成后：

1. **流程清晰**: 每个步骤职责明确，无重复
2. **链接完整**: 双向链接在frontmatter和正文都建立
3. **结构清晰**: 工作区（临时）和内容区（永久）清晰分离
4. **易于维护**: entity的来源可追溯，关系可查询
5. **符合直觉**: "相关概念"直接展示entity链接，用户体验更好

---

*制定人: Claude*
*制定日期: 2025-10-21*
*基于: Ryan的深度分析与诊断*
