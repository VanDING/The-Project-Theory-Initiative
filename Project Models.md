# Project Representation Models（产品 Representation 研究）

> **基础理论：** [Working Ontology v0.1](../_Working%20Ontology%20v0.1.md)
>
> **Chapter 4 铁律：产品可以否定理论，可以支持理论，但不能直接创造理论。** 任何基于产品分析的本体论修订，必须回到 Ch1-3 的独立理论研究中进行验证，才能升级。
>
> **定位：** Theory Stress-Test（不是 Theory Rewrite）。验证 Ch1-3 面对不同 Representation 实现时的解释力与边界。

---

## Part 0：Analysis Protocol — 元框架

> **定位：** Chapter 4 的分析协议。不是研究对象——是研究**方法**。协议在第一个产品分析前固定，贯穿所有 5 个产品的分析过程绝不修改。

### 0.1 分析原则

Chapter 1-3 可以做第一性原理推导——因为没有既有对象。Chapter 4 不同——研究对象是**已有产品对 Project 的理解**。没有统一协议，分析到第 5 个产品时标准就会漂移。

**核心原则：每个产品都是 Project Theory 的一个投影（Projection）。**

它们不是"正确/错误"——它们是 Project Theory 的多维空间在不同轴向上的投射。每个产品强调某些维度，牺牲其他维度。研究的目标不是排名产品，而是提取每个产品背后隐含的不变原则。

### 0.2 六步分析协议（固定，不修改）

每个产品沿以下 6 步统一分析：

**Step 1 — Project Definition**
> 这个产品把什么看作一个 Project？

不是产品宣称的——是产品**隐含定义**的。从它的核心数据结构、基本操作、默认工作流反推：它认为 Project 的本质是什么？

**Step 2 — Core Contradiction**
> 它认为 Project 最大的问题是什么？

每个产品都被一个特定的核心矛盾驱动。它不是"功能列表"——它是产品哲学的核心。这个矛盾决定了产品牺牲什么、优化什么。

**Step 3 — Proposed Solution**
> 它用什么机制来化解这个核心矛盾？

不是功能描述——是**结构机制**。这个机制对应了产品认为"Project 的答案"是什么。

**Step 4 — Blind Spot / Trade-off**
> 它牺牲了什么？哪些 Project 无法在这个模型里存在？

最重要的步骤。所有产品都有 Trade-off。忽略这一步的分析是在做营销，不是研究。明确写出：这个产品**看不到什么**。

**Step 5 — Theory Mapping**
> 它映射到了 Project Theory 的哪些维度？

不是随意关联——是精确映射：

| 理论维度 | 产品体现 |
|---------|---------|
| Ch1: Primitives（Actor, Intention, Activity, Constraint, Boundary, Pattern, Recognition） | 产品在哪些 Primitive 上提供了直接操作？哪些是隐式/缺失的？ |
| Ch2: Evolution（State → Drivers → Mechanisms → Coherence → Configurations） | 产品如何建模 Project 的演化？它在哪个层提供了机制？ |
| Ch3: Governance（Regulatory Cycle, 5 Conditions, Regulatory Interface） | 产品如何处理治理？治理是内置的还是外置的？ |

**Step 6 — Philosophy**
> 它隐含相信 Project 的本质是什么？

不是产品自己说的——是从它的设计决策中推导出的隐含信念。这是产品最深层的哲学前提。

### 0.3 横向比较矩阵（所有产品共用）

| 产品 | Project 是 | 核心矛盾 | Solution | Blind Spot | Philosophy |
|------|-----------|---------|---------|-----------|-----------|
| **Git** | | | | | |
| **Linear** | | | | | |
| **Notion** | | | | | |
| **Figma** | | | | | |
| **Obsidian** | | | | | |
| **→ Workspace** | (5 产品的收敛方向) |

### 0.4 产品分析顺序（按哲学距离，非流行度）

```
Git → Linear → Notion → Figma → Obsidian
```

**为什么这个顺序？**

Git 和 Linear 几乎是两个极端——Git：Project = History；Linear：Project = Execution。如果理论能同时解释这两个，后续会轻松很多。

更重要的是，这个顺序对应了 **Project Representation 的逐渐扩大过程**：

```
Git       — Evolution（历史、变化、分支）
Linear    — + Governance（执行、流程、决策）
Notion    — + Knowledge（信息、文档、结构化知识）
Figma     — + Real-time Collaboration（同步协作、涌现）
Obsidian  — + Meaning Construction（知识网络、意义建构）
```

每个产品在前面产品的基础上增加了一个 Project Theory 的维度。最终自然过渡到 **Chapter 6：Workspace**——Workspace 需要承载所有这些维度。

### 0.5 跨产品综合（Part 6）

5 个产品分析结束后，从横向比较中提取：

1. **不变原则的交集** — 多个产品共同指向的、不随产品实现而改变的 Project 本质特征
2. **矛盾的互补** — 各产品看到的矛盾如何相互补充，构成完整的 Project 问题空间
3. **对 Working Ontology 的反馈** — 哪些 v0.1 假设被产品验证？哪些被挑战？

---

## Git

### 独立分析

**Step 1 — Project Definition**

> Git 隐含定义：Project = 不可变的、内容寻址的、有因果顺序的完整状态快照 DAG。

- `git clone` 复制的不是工作目录——是 commit DAG
- 项目身份由 commit DAG 承载。工作目录可重建，分支只是移动指针。**Project 是历史，不是状态。**

**Step 2 — Core Contradiction**

> 分布式协作要求无需中央权威的信任。

当没有中央权威时，如何协作？如何信任他人工作？如何确保历史不被篡改？这个矛盾比"范围蔓延"更根本——它问的是 Project 的**存在条件**，不是**内容问题**。

**Step 3 — Proposed Solution**

> 用密码学哈希代替人际信任。真理由数学验证，不由中央权威决定。

Commit 是完整快照（非 diff），SHA 哈希标识（身份 = 内容）。不可变历史保护完整性。分布式仓库消除单点权威。DAG 编码因果时间——不可逆、可分支、不可循环。

**Step 4 — Blind Spot / Trade-off**

> 把 Project 简化为"内容变化的历史"——放弃所有"软"维度，只保留"硬"维度。

放弃：Intention、Future、Decision、Governance、Meaning、Non-coders。
获得：完整性、可验证性、可分发性、简洁性、普遍性。

**Step 5 — Theory Mapping**

| 理论维度 | Git 体现 | 完整度 |
|---------|---------|--------|
| Activity | Commit — **唯一 first-class Primitive** | 完全 |
| Pattern | DAG — 完全显式建模 | 完全 |
| Evolution | Commit（Event）、Branch（Config）、Merge（Selection） | 完全 |
| Actor | Committer（只作为"谁提交"） | 部分 |
| Recognition | Tags — 但本质是内容寻址 | 部分 |
| Intention | **缺失** — commit message 是回顾性的 | ✗ |
| Governance | **全部缺失** — 提供演化能力，不提供调节能力 | ✗ |

**Step 6 — Philosophy**

> **Project is an immutable, content-addressable, causally-ordered DAG of complete state snapshots, where truth is determined by mathematical verification rather than central authority.**

结构重于意义。过去重于未来。数学重于权威。内容重于命名。意义是可选附加，非内在。意图不在 Project 核心。

**对 Ch1-3 的挑战**

| 挑战 | 命运 |
|------|------|
| Project = History 而非 Pattern | Identity 可能是 History 连续 |
| Activity 唯一 first-class | 4 Primitive 可能过度对称 |
| Governance 完全外置 | Governance 可能是外部而非本体 |
| Recognition 是密码学的 | Recognition 可能是内在的 |
| Intention 完全不模型 | Intention 可能是可选而非必要 |

**提取的 8 个普遍原理：** 内容寻址身份、历史作为结构、不可变过去、原子变化、分支作为常态、分布式信任、结构与意义分离、验证优于权威。

---

### 横向矩阵行

| 维度 | Git |
|------|-----|
| **Project 是** | 不可变的完整状态快照 DAG |
| **核心矛盾** | 分布式协作中无中央权威的信任 |
| **Solution** | 密码学哈希 + 内容寻址 + 不可变历史 |
| **Blind Spot** | Intention、Future、Decision、Governance、Meaning |
| **Philosophy** | 结构重于意义，过去重于未来，数学重于权威 |

---

## Linear

### 独立分析

**Step 1 — Project Definition**

> Linear 隐含定义：Project = Issue 的有状态容器，组织为时间盒（Cycle），由负责人驱动，有明确的"为什么"但焦点在"现在做什么"。

- 数据模型层级：Initiative → Project → Cycle → Issue。Project 是 Issue 的容器，不是工作本身
- Project 有状态机：Planned → Started → Completed/Canceled。**可循环重生**——完成不是终止
- Issue 是工作的原子单元——必须有状态、有主人、有优先级

**Step 2 — Core Contradiction**

> 速度与协调在传统工具中被视为对立——但 Linear 的赌注是：它们的对立是糟糕工具设计的产物，不是 Project 的本质矛盾。

Linear 优化的是"已知的、明确的、可执行的工作"。它放弃对"探索性工作"的良好支持，以换取"执行性工作"的极致速度。每个 Issue 必须有所有者（防止"没人负责"），状态机强制共享词汇（防止"我正在做"的歧义），⌘K 命令面板让工具摩擦趋近于零。

**Step 3 — Proposed Solution**

> 显式状态机 + 共享词汇 + 键盘优先 + 节奏时间。

- **Issue**：工作原子——有状态、有主人、有优先级。不是"工单"，是活的工作单元
- **Cycle**：2 周时间盒——创造节奏而非截止日期。节奏让失败可接受（"这 Cycle 没交付？下 Cycle 再来"）
- **Workflow States**：显式状态机强制共享词汇——"In Progress"必须是同一含义
- **Triage**：入口边界——每个工作必须被显式选择，不是自动进入
- **键盘优先**：工具摩擦是真实成本。好的工具是隐形的

**Step 4 — Blind Spot / Trade-off**

> 优化"执行"——放弃"发现"。

| 放弃的 | 获得的 |
|--------|--------|
| 详细历史 | 速度（每个操作 < 2 秒） |
| 探索性工作（研究/实验） | 可见性（所有事情立即可见） |
| 非正式协调（Issue 前的对话） | 协调（共享词汇） |
| 长期视野（5 年规划） | 对齐（共同节奏） |
| 情感/文化 | 交付（清晰进度） |

**Step 5 — Theory Mapping**

| 理论维度 | Linear 体现 | 完整度 |
|---------|---------|--------|
| Intention | Project description, Cycle goal, Issue description — **多处显式建模** | 完全 |
| Actor | Assignee — **每个工作必须有所有者** | 完全 |
| Activity | Issue — 有状态的工作单元 | 完全 |
| Constraint | Cycle（时间）、Priority（排序）、Project status | 完全 |
| Pattern | Workflow state machine + 层级（Initiative→Project→Issue） | 完全 |
| Governance | **Cycle = Plan→Execute→Review→Next Cycle = Sense→Judge→Act** | 完全 |

**Step 6 — Philosophy**

> **Project is a continuous flow of explicitly-stated, individually-owned, cyclically-paced work, made coherent through shared vocabulary and fast tool interaction.**

- 现在重于过去 • 状态重于内容 • 共识重于数学 • 执行重于记录
- 集中重于分布式 • 节奏重于分支 • 显式重于隐式 • 意图是必要的

**Git vs Linear — 哲学极性**

| 维度 | Git | Linear |
|------|-----|--------|
| 时间 | 过去 | 现在 |
| 身份 | 内容哈希 | 工作流状态 |
| 真理 | 数学 | 共识 |
| 结构 | 分布式 | 集中式 |
| 意图 | 缺失 | 显式 |
| 核心矛盾 | 分布式信任 | 速度与协调的虚假对立 |

> 两者共同揭示：**Project 是 Git + Linear 的某种组合**——需要既记录历史（Git）又支持执行（Linear），既用数学保证完整性（Git）又用共识保证协调（Linear）。

**对 Ch1-3 的影响：** 3 个强验证（Intention、Activity、Coherence）+ 1 个新需求（**节奏时间**作为第三种时间模式）

**提取的 8 个普遍原理：** 显式状态、节奏时间、抽象阶梯、分诊作为边界、速度是特征、可见性是协调、执行优先于计划、节奏优于截止日期

---

### 横向矩阵行

| 维度 | Linear |
|------|--------|
| **Project 是** | 有状态、有节奏、个体拥有的执行流 |
| **核心矛盾** | 速度与协调的虚假对立（由糟糕工具设计造成） |
| **Solution** | 显式状态机 + 键盘优先 + 节奏时间 + 分诊入口 |
| **Blind Spot** | 历史、探索、非正式协调、情感、长期 |
| **Philosophy** | 现在重于过去，执行重于记录，状态重于内容 |

---

## Notion

### 独立分析

**Step 1 — Project Definition**

> Notion 隐含定义：Project = 由 Pages、Databases 和 Links 构成的网络——知识以 Blocks 形式存在，通过双向连接维持连贯，通过多个 Views 提供不同视角。

- Notion 没有"Project"作为显式实体（与 Linear 不同）
- 核心抽象：Block（一切内容的通用原子）→ Page（通用容器）→ Database（有类型的 Page 集合）
- **Page-Database 二象性：** Page 无属性时是文档，有属性时是数据库项，包含 Database 时是数据库容器——四种都是同一东西
- "完成"是状态的集合，不是单一事件——Notion 没有"项目状态"字段

**Step 2 — Core Contradiction**

> 传统的"知识工具"在"内容"和"结构"之间强制二分——文档是非结构化的，数据库是结构化的，二者不可融合。Notion 的赌注：这种二分是人为的——所有信息都是同一种东西（blocks），只是被组织为不同形式。

- 根本矛盾不是"范围蔓延"或"分布式信任"——是**知识的本体论问题**：内容与结构的边界是假象
- Notion 把"知识的本体论"放在"知识的管理"之前

**Step 3 — Proposed Solution**

> Block 作为通用原子 + Page-Database 二象性 + Backlinks 保证连贯。

- **Block**：一切内容——文本、待办、数据库、嵌入——都是同一种东西。消除"内容"与"结构"的区别
- **Page-Database 二象性**：同一 Page 可同时是文档、数据库项、数据库容器——结构不是与内容对立的，结构是内容的组织方式
- **Backlinks**：任何 Page 知道"谁引用了我"——连贯通过连接产生，不需要中央控制
- **Views**：同一 Database 可有 Table/Board/Calendar/Timeline 多种视图——数据是真理，View 是窗口
- **Templates**：重复结构应被明确化——但结构必须保持可修改（Schema 不是冻结的）

**Step 4 — Blind Spot / Trade-off**

> 优化"知识组织"——放弃"过程自动化"。

| 放弃的 | 获得的 |
|--------|--------|
| 时间/历史（无 commit history, 无 diff） | 终极灵活性（任何东西可被组织为任何方式） |
| 工作流/过程自动化 | 统一性（所有信息是同一种东西） |
| 强制治理 | 可连接性（一切可链接） |
| 决策记录 | 可演化性（结构可随时重组） |

**Step 5 — Theory Mapping**

| 理论维度 | Notion 体现 | 完整度 |
|---------|---------|--------|
| Pattern | Backlinks, Relations — **Pattern = link structure** | 完全 |
| Activity | To-do blocks, Database items — **Activity = Content** | 完全 |
| Boundary | Workspace, Page hierarchy | 完全 |
| Coherence | Backlinks, Relations — 通过连接保持 | 完全 |
| Intention | Page descriptions（隐式）, Status properties | 部分 |
| Governance | 完全外置（只有 permissions） | ✗ |
| Evolution | 无 Drivers, 无 Mechanisms, 无 Configurations | ✗ |

**Step 6 — Philosophy**

> **Project is a graph of connected, typed, freely-organizable knowledge blocks, where the boundary between "content" and "structure" is artificial and should be dissolved.**

- 知识重于行动 • 图重于树 • 结构与内容同一 • 连接产生连贯
- 时间不重要 • 权威不重要 • 过程不重要

**Git vs Linear vs Notion — 三极空间**

| 维度 | Git | Linear | Notion |
|------|-----|--------|--------|
| **核心** | 时间（过去） | 行动（现在） | 知识（永恒） |
| **Project 是** | 历史 | 执行流 | 知识图 |
| **矛盾** | 分布式信任 | 速度与协调 | 内容与结构二分 |
| **哲学** | 结构重于意义 | 执行重于记录 | 知识重于行动 |

> **三者构成 Project 的三维空间：T(Time) × A(Action) × K(Knowledge)。完整 Project 理论需要同时容纳三个轴。**

**对 Ch1-3 的挑战：** 内容/结构二分消除（严重挑战）、时间可能不是所有 Project 的必要维度（严重挑战）、知识（Knowledge）可能是 v0.1 缺失的维度

**提取的 12 个普遍原理**（前 8 个来自 Git，9-12 来自 Notion）：Block 作为通用原子、Page-Database 二象性、图重于树、Backlinks 保证连贯

---

### 横向矩阵行

| 维度 | Notion |
|------|--------|
| **Project 是** | Pages + Databases + Links 的知识图 |
| **核心矛盾** | 内容与结构的人为二分 |
| **Solution** | Block 通用原子 + Page-Database 二象性 + Backlinks |
| **Blind Spot** | 时间/历史、过程自动化、治理 |
| **Philosophy** | 知识重于行动，图重于树，结构与内容同一 |

---

## Figma

### 独立分析

**Step 1 — Project Definition**

> Figma 隐含定义：Project = 无限画布 + 实时多人 + 组件系统——复杂连贯的结果从正确条件中自然涌现，不需要显式过程或治理。

- Figma 没有"Project"作为显式实体。File 是最接近的容器——但没有状态（无 Planned/Started/Completed）
- 核心抽象：Infinite Canvas（空间不被预定义）→ Frame（画布上的有界区域）→ Component（可重用、单一真相源）
- **没有"保存"按钮——一切自动保存。只有"现在"。过去被最小化。**
- **没有"完成"概念——Figma File 永远不会"完成"，它持续演化。**

**Step 2 — Core Contradiction**

> 设计是一个协作的、连续的、创造性的过程，但传统的"文件"隐喻把它强制为个人的、离散的、可保存的产物。

"文件"隐喻产生的问题：多个版本（"哪个是最新？"）、合并冲突、工具摩擦（等待设计稿更新）、异步性。Figma 的根本洞察：**所有这些问题都是"文件"隐喻的产物。** 消灭文件隐喻 → 消灭这些问题。

**Step 3 — Proposed Solution**

> 无限画布 + 实时多人 + 组件系统 → 让"条件"促成"涌现"。

- **Infinite Canvas**：空间应自由——结构从内容中涌现，不是被预先定义
- **Real-time Multiplayer**：同步是协作的自然状态。异步是因为工具做不到实时，不是因为协作应如此
- **No Save Button**：过去是负担，不是资产。只有"现在"是真实的。
- **Components**：单一真相源，更改自动传播——一致性从结构中涌现，不是从过程中涌现
- **Component Variants**：设计是"可能性的定义"，不是"实例的集合"
- **Comments**：锚定在特定元素——反馈应在原位，空间定位 = 上下文
- **Prototyping**：设计是活的。静态设计是死的。

**Step 4 — Blind Spot / Trade-off**

> 优化"创造与协作"——放弃"过程与治理"。

| 放弃的 | 获得的 |
|--------|--------|
| 时间/深度历史（30 天版本历史） | 流动状态（无工具摩擦） |
| 过程/工作流 | 真实协作（实时多人） |
| 治理 | 自动一致性（组件系统） |
| 完成（无"完成"状态） | 即时反馈（零延迟） |
| 文本/文档 | 视觉思维（画布） |

**Step 5 — Theory Mapping**

| 理论维度 | Figma 体现 | 完整度 |
|---------|---------|--------|
| Activity | 每次编辑——**实时可见，Activity = Content** | 完全 |
| Pattern | Components、Auto-layout——**可重用结构** | 完全 |
| Boundary | File、Page、Frame——多层嵌套边界 | 完全 |
| Coherence | Components（单一真相源）、Design system | 完全 |
| Intention | **完全缺失**——意图在设计师脑中 | ✗ |
| Governance | **完全外置**——只有 File permissions | ✗ |
| Evolution | Component 传播 = Cascade，但无 Feedback/Selection | 部分 |

**关键机制：** Component 更新自动传播到所有实例——这是 **Cascade 机制**在视觉设计中的具体实现。Figma 的 Coherence 通过"单一真相源"（Component）而非"过程"来保证。

**Step 6 — Philosophy**

> **Project is an infinite canvas where complex coherent outcomes emerge naturally when multiple actors co-create in real-time through reusable components, without needing explicit process or governance.**

- 涌现胜过过程 • 流动胜过文件 • 组件胜过规则 • 视觉胜过文字
- 同步是自然状态 • 过去是负担 • 完成不存在

**四维空间形成：T-A-K-E**

| | Git | Linear | Notion | Figma |
|------|-----|--------|--------|-------|
| **核心** | 时间（T） | 行动（A） | 知识（K） | 涌现（E） |
| **Project 是** | 历史 DAG | 有状态执行流 | 连接的知识图 | 涌现画布 |
| **完成** | Tag | Cycle end | Status = Done | **不存在** |
| **优化** | 完整性 | 速度 | 灵活性 | 流动性 |

> **完整 Project 理论 = T-A-K-E 四维空间。任何 Project 工具/理论都是这四个维度的投影。**

**对 Ch1-3 的挑战：** 3 个严重挑战（Intention、Governance、Activity=Content）+ 1 个新维度（Emergence）+ 1 个新视角（无完成）

**16 个跨工具不变原理**（新增 Figma 的 4 个）：涌现胜过过程、流动胜过文件、组件胜过规则、视觉胜过文字

---

### 横向矩阵行

| 维度 | Figma |
|------|-------|
| **Project 是** | 无限画布 + 实时多人 + 组件系统 |
| **核心矛盾** | "文件"隐喻阻碍创造过程 |
| **Solution** | 消灭文件隐喻，创造正确条件让涌现发生 |
| **Blind Spot** | 时间/历史、过程、治理、完成、文本 |
| **Philosophy** | 涌现胜过过程，流动胜过文件，组件胜过规则 |

---

## Obsidian

### 独立分析

**Step 1 — Project Definition**

> Obsidian 隐含定义：Project = Vault + Notes + Links 的网络——意义通过连接涌现，所有权属于思考者，工具消失在思维之后。

- Obsidian 无"Project"实体。Vault 是文件夹（真正的文件系统文件夹），Note 是 `.md` 文件
- 核心抽象：`[[Wikilink]]`——连接成本极低（两个左方括号）。链接可以指向不存在的笔记——先连接，后定义
- **没有任何强制结构**：无 Schema、无必填字段、无验证规则。PURE FREEDOM
- **没有"完成"概念**——Note 持续演化，Vault 永远生长

**Step 2 — Core Contradiction**

> 传统知识工具强加结构，而真正的洞察从非结构化的、涌现的连接中产生。

Obsidian 是"反 Linear"——Linear 优化"完成任务"，Obsidian 优化"深入理解"。
Obsidian 是"反 Notion"——Notion 是云数据库你结构化，Obsidian 是本地网络你让它自组织。

根本矛盾不是"如何更好地组织知识"——是**"如何让工具不阻碍理解"**。

**Step 3 — Proposed Solution**

> 本地优先 + 纯文本 Markdown + [[Wikilink]] + 涌现结构。

- **Local-first / Plain text**：思维的所有权——你的笔记永远属于你，纯文本 50 年后仍可读。工具可能消失，思维不应消失
- **[[Wikilinks]]**：连接应廉价——不是昂贵（Notion relations 需要 schema，Git commits 需要 intention）。链接是涌现的，不是设计的
- **Graph View**：结构是看到的，不是设计的。你看到你的思维网络——包括你无意识中创造的关系
- **Backlinks**：你不知道自己想到了什么。意外的连接是洞察的来源
- **No folder requirement**：链接超越文件夹。思维是联想的，不是层级的
- **No notifications, no due dates**：思考需要安静。理解没有截止日期

**Step 4 — Blind Spot / Trade-off**

> 优化"理解"——放弃"执行"。

| 放弃的 | 获得的 |
|--------|--------|
| 行动/执行（无任务管理） | 思维所有权（数据是你的） |
| 协作（无实时多人） | 涌现洞察（从连接中） |
| 时间/历史（无版本控制） | 工具长寿（纯文本永远） |
| 治理（无权限，除文件系统） | 结构自由（不被强制） |
| 完成（无"完成"状态） | 思考能力（不被通知打断） |

**Step 5 — Theory Mapping**

| 理论维度 | Obsidian 体现 | 完整度 |
|---------|---------|--------|
| Activity | 写 note、创建链接——Activity = 构造意义 | 完全 |
| Pattern | 链接网络（涌现的，非设计的） | 完全 |
| Constraint | **完全缺失**——无任何强制规则 | ✗ |
| Intention | 隐式——在选择"写什么"和"链接什么"中 | 部分 |
| Governance | **完全内化**——你的思维就是治理循环 | 部分 |
| Evolution | 只有 Active Configuration，Vault 永远不会 Closed/Dead | 部分 |

**Step 6 — Philosophy**

> **Project is a living network of thought where meaning emerges from the connections between ideas, owned by the thinker, freed from tool-imposed structure, where the best tool is the one that disappears behind understanding.**

- 思维重于工具 • 涌现重于设计 • 所有权重于公司
- 连接重于结构 • 本地重于云端 • 纯文本重于格式
- 思考不应被通知催促 • 理解不应有截止日期

**五维空间 T-A-K-E-M 形成**

| | Git | Linear | Notion | Figma | Obsidian |
|------|-----|--------|--------|-------|----------|
| **维度** | T(Time) | A(Action) | K(Knowledge) | E(Emergence) | **M(Meaning)** |
| **Project 是** | 历史 DAG | 有状态执行流 | 连接的知识图 | 涌现画布 | **思维网络** |
| **所有权** | 共享(分布式) | 共享(集中) | 共享(云) | 共享(实时) | **个人(本地)** |
| **真理** | 数学 | 共识 | 连接 | 涌现 | **洞察** |
| **完成** | Tag | Cycle end | Status | 不存在 | **不存在** |

> **完整 Project 理论 = T-A-K-E-M 五维空间。第五维 M(Meaning) 是"主观、个人、涌现"的——意义从连接中产生，对我是这个含义，对别人可能是另一个。这是前四个客观维度无法覆盖的。**

**对 Ch1-3 的挑战：** Constraint 完全缺失（强证伪）、个人思考 vs 多人 Project（严重挑战）、个人治理 vs 外部治理（严重挑战）、Meaning 作为新维度

**20 个跨工具不变原理**完整（新增 Obsidian 的 4 个）：本地胜过云端、纯文本胜过格式、连接胜过结构、思维胜过工具

---

### 横向矩阵行

| 维度 | Obsidian |
|------|----------|
| **Project 是** | Notes + Links 的涌现思维网络 |
| **核心矛盾** | 工具强加结构扼杀涌现的洞察 |
| **Solution** | 本地优先 + 纯文本 + 廉价连接 + 涌现结构 |
| **Blind Spot** | 行动/执行、协作、时间、治理、完成 |
| **Philosophy** | 思维重于工具，涌现重于设计，所有权重于公司 |

---

## 跨产品综合 ✅

> **铁律：Chapter 4 may falsify or strengthen earlier chapters, but it may not introduce new ontological primitives solely from product analysis. Any proposed ontology revision must first survive independent theoretical investigation (Chapters 1–3), rather than being inferred from implementation choices.**
>
> **翻译：产品可以否定理论，可以支持理论，但不能直接创造理论。否则 Git 出一个概念、Figma 出一个概念，理论会变成产品说明书。**

### 1. 五维 Representation 空间

五款产品的分析揭示了一个共同模式：**每个产品选择 Project 的特定维度进行 Representation——这个选择既是产品的能力，也是产品的哲学立场。**

| 维度 | 工具 | 如何 Represent Project | 哲学选择 |
|------|------|----------------------|---------|
| **T (Time)** | Git | 用历史表示 Project | 过去必须可信任（数学 > 权威） |
| **A (Action)** | Linear | 用执行流表示 Project | 现在必须可协调（状态 > 内容） |
| **K (Knowledge)** | Notion | 用知识图表示 Project | 知识必须可连接（图 > 树） |
| **E (Emergence)** | Figma | 用涌现画布表示 Project | 涌现必须可支持（涌现 > 过程） |
| **M (Meaning)** | Obsidian | 用思维网络表示 Project | 意义必须从连接中涌现（思维 > 工具） |

> **关键区分：这不是"Project 有五维"——而是"Project Representations 占据了一个多维 Representation 空间中的不同区域"。** Project 本身 ≠ 对它的 Representation。Chapter 4 研究的是后者。

→ **建议本章更名为 "Project Representation Models"**

### 2. 五个核心矛盾的互补性

每个产品针对的矛盾不是替代关系——是互补关系。它们共同构成 Project Representation 的完整问题空间：

| 工具 | 核心矛盾 | 选择的维度 | 牺牲的维度 |
|------|---------|---------|------------|
| **Git** | 分布式协作中无中央权威的信任 | T：密码学保证完整性 | 意图、执行、知识、涌现、意义 |
| **Linear** | 速度与协调的虚假对立 | A：共享状态 & 节奏 | 历史、知识、涌现、意义 |
| **Notion** | 内容与结构的人为二分 | K：Block 消除边界 | 时间、过程、治理、涌现 |
| **Figma** | "文件"隐喻阻碍创造 | E：消灭文件，条件促涌现 | 时间、过程、治理、完成 |
| **Obsidian** | 工具强加结构扼杀洞察 | M：极简工具，连接自然涌现 | 行动、协作、过程、治理、完成 |

> **五个矛盾指向同一个深层洞察：没有单一 Representation 能完整捕获 Project——因为它是一个多维现象。每个工具选择了 1-2 个维度，牺牲了其余。**

### 3. 不变原则的交集（审计后修订）

**✅ 保留：**

**不变量 1：原子变化单元。** 所有工具有"变化的最小单位"。→ Ch2 的演化原子性被验证。

**不变量 2：身份不由命名决定。** 身份来自内容/状态/连接/存在/所有权——从不来自"名字"。→ Ch1 的 Identity ≠ Name 被验证。

**不变量 3：边界必需。** 所有工具有某种边界机制。→ Boundary 是 Structural Condition（Ch1 判定）被整个 Ch4 验证。

**不变量 4：每个工具有其"不可见层"。** Git 看不见 Intention，Linear 看不见 History，Notion 看不见 Time……→ 没有工具能完整 Represent Project。完整 Project 存在于 Representation 之间的空白中。

**❌ 删除：**

~~**不变量 5：Coherence 是结构属性不是过程属性。**~~ — 审计判定：不能成立。Linear 的 coherence 来自 workflow（过程），Figma 来自 operational transform（过程），Obsidian 来自不断链接（过程）。此条混淆了 Structure 和 Mechanism。

### 4. 对 Ch1-3 的验证（不修改，仅记录）

Chapter 4 的角色是 Stress-Test，不是 Theory Rewrite。以下仅记录验证结果：

**被验证的命题：**

| 命题 | 验证强度 | 来源 |
|------|---------|------|
| Activity 是 first-class（所有五个产品都 first-class 支持） | 强 | 五产品一致 |
| Pattern 是多形态的（DAG/状态机/图/画布/链接网） | 强 | 五产品一致 |
| Boundary 是必需的 Structural Condition | 强 | 五产品一致 |
| Governance 可以是外置的（Git、Notion、Figma 一致外置） | 中 | Git + Notion + Figma |
| Recognition 是多模式的（密码学/共识/连接/存在/个人） | 中 | 五产品各自不同 |

**暴露边界的命题：**

| 命题 | 边界暴露 | 威胁程度 |
|------|---------|---------|
| Intention 是 Primitive | Git 和 Figma 完全无 Intention | 边界：Intention 可能是条件性 Primitive |
| Constraint 是 Primitive | Obsidian 完全无 Constraint | 边界：Constraint 可能是可选 Primitive |
| Governance 是元层级 | Git、Notion、Figma、Obsidian 全部外置治理 | 边界：Governance 可能主要是外部层 |

> **⚠️ 重要：以上暴露的边界不在此处上升为 Ontology 修订。它们标记为 Ch4 发现，由 Ch1-3 的独立理论研究决定是否升级。**

### 5. Chapter 1-4 的理论定位

```
Chapter 1-3: Theory（建立独立于任何产品的 Project Theory）
Chapter 4:   Stress-Test（用产品检验 Theory，发现边界，不创造新本体）
Chapter 5-6: Application（在 Theory 基础上研究 AI Project 和 Workspace）
```

> **Chapter 4 不是修改 Theory——它是检验 Theory 面对不同 Representation 实现时的解释力与边界。**

### 6. 终极命题

> **Project 是一个多维现象。不同的 Project Representation 模型（Git、Linear、Notion、Figma、Obsidian）各自选择特定维度进行投影——这些维度共同构成了一个多维 Representation 空间（T-A-K-E-M），但 Project 本身不能还原为任何一个维度或任何一款工具。**
>
> **Chapter 1-3 建立了关于 Project 本身的理论。Chapter 4 验证了这种理论对于不同 Representation 实现的解释力——理论在哪成立、在哪暴露边界、在哪需要进一步研究。它没有修改理论，而是映射了理论的适用域。**
