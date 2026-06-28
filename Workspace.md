# Workspace

> **基础理论：** [Working Ontology v0.1](../_Working%20Ontology%20v0.1.md) | [Ch1 Ontology](../Project%20Ontology.md) | [Ch2 Evolution](../Project%20Evolution.md) | [Ch3 Governance](../Project%20Governance.md) | [Ch4 Representation Models](../Project%20Models.md) | [Ch5 AI Project](../AI%20Project.md)
>
> **Chapter 6 核心问题：If Chapters 1–5 are true, what must a Workspace become?**
>
> **Chapter 6 铁律：Every Workspace proposition must be derivable from Chapters 1–5. No product feature may be introduced solely because it is useful or fashionable.**
>
> Chapter 6 是第一次从理论走向系统设计。每一个设计决策都必须被追溯到前五章的理论依据——否则六章就不是一个完整的可演绎体系。
>
> **本章进度：** Part 1 ✓ → Part 2 ✓ → Part 3 ✓ → Part 4 ✓ → Part 5 ✓ → Part 6 ✓ — Chapter 6 完成。

---

## Part 6：Toward a Universal Workspace ✓

### 6.1 方法：只推导，不发明

> **[Ch1-5 前提] → 如果 Ch1-5 足以解释每一种 Project，那么满足以下必要条件的 Workspace 足以支持每一种 Project 的实现。** 不引入新概念——只从已有理论中提取必然推论。

### 6.2 条件的收集与淘汰

**Step 1 — 收集（Ch6 P1-P5 全部条件）：**

| 来源 | 条件 |
|------|------|
| P1 | Workspace = derived operational environment（非原语） |
| P2 | Represent Activity（显式）；Criterion（Intention/Rule/Policy）；Actor（可推导）；Recognition（外部） |
| P3 | Enable Change；Preserve Boundary；Preserve Persistence |
| P4 | P2 + P3 的全部 = Governance 条件；Authority/Legitimacy（外部） |
| P5 | 5 个工程假设变化（协作基底、时间模型、身份模型、记忆、问责） |

**Step 2 — 移除工程：** GUI/CLI/API/Cloud/Local/DB 等 → **全部移除。** 这些是 Workspace Engineering，不是 Workspace Theory。[P5] 的 5 个工程变化全部属于此层。

**Step 3 — 移除产品特征：** Kanban/Pages/Boards/Folders/Repositories/Whiteboards/Comments/Notifications → **全部移除。** 这些是 Representation 的具体形式，不是 Necessity。

**Step 4 — 必要性测试：** 剩余条件逐一测试。"没有此条件，Workspace 能否仍支持所有 Project？"

| 条件 | 缺失后果 | 判定 |
|------|---------|------|
| Enable Change | 无演化 | **必要** |
| Preserve Boundary | 无内/外 | **必要** |
| Preserve Persistence | 盲演化 | **必要** |
| Represent Activity | 无 State | **必要** |
| Provide Criterion | Judge 无标准 | **必要** |
| Represent Actor | 可推导 | 非必要 |
| Recognition | 始终外部 | 非 Workspace 内条件 |

**最终：5 个不可还原条件。**

### 6.3 5 个不可还原条件

| 条件 | 来源 | Workspace 责任 |
|------|------|--------------|
| **1. Enable Change** | [Ch2] 演化是状态变化 | Enable |
| **2. Preserve Boundary** | [Ch1] Structural Condition | Preserve |
| **3. Preserve Persistence** | [Ch2] 演化是路径依赖 | Preserve |
| **4. Represent Activity** | [Ch1] Activity 是 Primitive | Represent |
| **5. Provide Criterion** | [Ch3] Judge 需评估参照 | Represent |

### 6.4 推导证明：5 个条件 → Ch1-5 全部

```
5 个条件 ──→ Ch1 Ontology（Activity 直接，其他可推导）
5 个条件 ──→ Ch2 Evolution（Change + Boundary + Persistence → 全 5 层）
5 个条件 ──→ Ch3 Governance（Activity + Evaluation Ref → Sense/Judge；Change → Act）
5 个条件 ──→ Ch4 Representation（Activity 承载；Eval Ref 提供维度锚点）
5 个条件 ──→ Ch5 AI（不变——AI 只改变工程层）
```

> **无需第 6 个条件。5 个条件足以推导 Ch1-5 的全部操作需求。**

### 6.5 Workspace 的四个理论责任

```
Represent  — 承载理论对象的表示（Activity, Criterion）
Enable     — 使演化可能（Change）
Preserve   — 保持连续性（Boundary, Persistence）
Permit     — 不阻碍（Governance, Feedback, Selection...）
```

### 6.6 三层边界

```
Project Theory (Ch1-5)    — 描述 Project 是什么、如何演化、如何治理
    ↓ 推导
Workspace Theory (Ch6)    — 5 个必要条件的操作环境
    ↓ 工程化
Workspace Engineering     — GUI/API/DB/Cloud...（实现选择）
```

### 6.7 六章闭合

> **[全书最终定理] → If Chapters 1–5 are sufficient to explain every Project, then a Workspace satisfying these 5 conditions — Enable Change, Preserve Boundary, Preserve Persistence, Represent Activity, Provide Criterion — is sufficient to support every Project implementation.**
>
> **Project Theory 不创造 Workspace。它推导 Workspace。Workspace 不创造新理论。它实现已有理论。**
>
> ```
> Ch1: Ontology       → Workspace: Represent
> Ch2: Evolution      → Workspace: Enable
> Ch3: Governance     → Workspace: Enable Regulation
> Ch4: Representation → Workspace: Accommodate
> Ch5: AI             → Workspace: Extend (substrate)
> Ch6: Workspace      → 5 irreducible conditions (derived, not invented)
> ```

### 6.8 全书闭合

> **Every Workspace is a consequence of Project Theory, not an alternative to it.**
>
> 全书六章的核心方向反转：不是 Workspace → Project，而是 Project → Workspace。Workspace 不需要定义自己——它只是被 Project Theory 推导出来的操作环境。
>
> ```
> Ch1: Ontology       — defines
> Ch2: Evolution      — changes
> Ch3: Governance     — regulates
> Ch4: Representation — represents
> Ch5: AI             — implements (substrate)
> Ch6: Workspace      — operationalizes
> ```

---

## Part 0：Chapter 6 的研究框架

### 0.1 理论前提（来自 Ch1-5）

Chapter 6 建立在以下已确立的命题之上：

| 章 | 核心命题 | Chapter 6 的推导起点 |
|----|---------|-------------------|
| **Ch1** | Project = 4 Primitives + Boundary + Pattern + Recognition | Workspace 必须承载这些元素 |
| **Ch2** | Evolution = State → Drivers → Mechanisms → Coherence → Configurations | Workspace 必须支持演化动力学 |
| **Ch3** | Governance = Sense→Judge→Act 循环 + 5 条件 + Regulatory Capacity | Workspace 必须使治理可操作 |
| **Ch4** | Project Representations 占据 T-A-K-E-M 多维空间 | Workspace 必须容纳多维 Representation |
| **Ch5** | AI 改变 Implementation substrate，不改变 Ontology | Workspace 必须是以 Computation 为基底的，非 Human-cognition 为限的 |

### 0.2 六个 Part：从理论推导到系统设计

```
Part 1 — Workspace as Project Carrier
          从 Ch1 推导：Workspace 必须承载什么？
Part 2 — Workspace as Evolution Medium
          从 Ch2 推导：Workspace 必须支持什么演化能力？
Part 3 — Workspace as Governance Platform
          从 Ch3 推导：Workspace 必须使什么治理操作成为可能？
Part 4 — Workspace as Representation Space
          从 Ch4 推导：Workspace 必须容纳哪些维度？
Part 5 — Native vs Emergent Capabilities
          哪些能力必须一开始存在，哪些随演化生长？
Part 6 — What Is a Workspace?
          综合定义与设计原则
```

### 0.3 铁律执行机制

每个 Part 的每个命题必须标注其推导来源：

> **[ChX §Y] → 推论：...**

如果一个命题无法被标注推导来源，它必须被标记为 ⚠️ SPECULATIVE，不进 Theory。

---

## Part 1：What Is a Workspace? ✓

### 1.1 核心结论

> **A Workspace is the derived operational environment in which the ontological elements (Chapter 1), evolutionary mechanisms (Chapter 2), governance operations (Chapter 3), and representations (Chapter 4) of a Project are instantiated, manipulated, and coordinated. It introduces no new ontological primitives; it operationalizes the existing theory.**
>
> **[Ch1-4] → Workspace 不是 v0.1 的新原语——不是 Primitive，不是 Mechanism，不是 Operation，不是 Representation。它是 derived construct——建立在 Ch1-4 之上的派生构造，是使理论可操作的 operational environment。**

**本体论地位：[Ch1-5] →**

```
Ch1: Primitive      — 构成元素
Ch2: Mechanism      — 演化机制
Ch3: Operation      — 治理操作
Ch4: Representation — 表征维度
Ch6: Derived Operational Environment — 操作环境（派生构造）
```

### 1.2 理论定位

**"Space" vs "Environment"：[审计] →**

> Workspace 不是"位置"——是"使操作能够发生的环境"。Git Repository 不是空间——是操作环境。实验室既是空间也是环境。**Environment 比 Space 更抽象、更稳定。**

**Workspace 在理论中的位置：[审计修订] →**

Workspace 不是 Representation 的子集。它建立在 Ch1-4 之上——容纳 Representation，也容纳 Governance、Evolution、Interaction、Execution、Feedback。

```
Project Theory
├── Ch1: Ontology
├── Ch2: Evolution
├── Ch3: Governance
└── Ch4: Representation
        ↓
    Ch6: Workspace（derived operational environment — 建立在全部四章之上）
```

> **[Ch4 审计] → Workspace contains Representation, but is not reducible to Representation.**

### 1.3 必要性

| 关系 | 判定 | 来源 |
|------|------|------|
| Project → Workspace（必要？） | **否** | [Ch1] Project 本体不要求环境 |
| Workspace → Project（必要？） | **否** | 空 Workspace 可独立存在 |
| 实践上 | **几乎总是共存** | [Ch2] Coherence、[Ch3] Governance、[Ch1] Recognition 需操作环境 |

> **Workspace 与 Project 正交——本体论上独立，实践上共生。**

### 1.4 最终定义

> **[Ch1-5 来源标注] A Workspace is the derived operational environment in which:**
> - **[Ch1] the ontological elements（Actor, Intention, Activity, Constraint, Boundary, Pattern, Recognition）are instantiated**
> - **[Ch2] the evolutionary mechanisms（State Space, Drivers, Mechanisms, Coherence, Configurations）are operated**
> - **[Ch3] the governance operations（Sense→Judge→Act cycle, 5 conditions）are executed**
> - **[Ch4] the representations（T-A-K-E-M dimensions）are manipulated and coordinated**
>
> **It introduces no new ontological primitives; it operationalizes the existing theory.**
>
> **不是软件类别——是 Theory Object。** 实验室、医院、施工现场、Git Repo、办公桌——全都是 Workspace。

---

## Part 2：What Must Every Workspace Represent? ✓

### 2.1 核心问题

> **[Ch1 推导] → 哪些理论对象可以被 Workspace 表示？哪些必须？哪些永远不能？** 不做价值判断，不做能力分级——只回答"能表示、不能表示、如何表示"的结构性问题。

### 2.2 表示矩阵（从 Ch1 独立推导，不依赖 Ch4 产品经验）

| 理论对象 [Ch1] | 能否在 Workspace 中表示？ | 如何表示 | 推导来源 |
|--------------|----------------------|---------|---------|
| **Activity** | ✅ 可 Explicit | 直接记录/显示 | [Ch1] Activity 是 Perdurant——在时间中展开，可被观察和记录 |
| **Actor** | ✅ 可 Explicit | 直接列出/标注 | [Ch1] Actor 是 Endurant——持续存在，可被命名和归属 |
| **Intention** | ⚠️ Partial | Stated 可显式，Felt 不可 | [Ch1] Stated/Felt 区分——Stated Intention 可被记录，Felt 不可 |
| **Constraint** | ✅ 可 Explicit/External | 可设规则/可引用外部 | [Ch1] Constraint 是 Relational Property——可被声明 |
| **Boundary** | ✅ 可 Explicit | 可划定范围/成员 | [Ch1] Boundary 是 Structural Condition——被 Workspace 本身实例化 |
| **Pattern** | ⚠️ Derived | 可从 Activity+Actor 关系推导 | [Ch1] Pattern 是 emergent relation structure——不直接"表示"，而是"涌现后可见" |
| **Recognition** | ❌ Never Directly | 不可——存在于 Observer，不在 Workspace 内 | [Ch1] Recognition 是 observer-dependent——观察者判断，非 Workspace 内属性 |

### 2.3 关键发现

> **[Ch1 §Recognition] → Recognition is never directly representable in a Workspace, because it exists in the observer rather than in the Project itself. A Workspace can support Recognition by providing information to observers, but it cannot contain or generate Recognition.**

这是本节最核心的发现——与 Ch1 完全一致。Recognition 是观察者依赖的，Workspace 不能"识别"——只能被识别。

### 2.4 重要澄清：Exist ≠ Represented

| 关系 | 判定 | 来源 |
|------|------|------|
| Activity 对 Project 必须存在 | ✅ 是 | [Ch1] Activity 是 Primitive |
| Workspace 必须表示 Activity？ | **否** — 可存在但不被表示 | [Ch1] Project ≠ Workspace 表示。施工现场的 Activity 在发生，但 Workspace 可以不记录 |
| Actor 可从 Activity 推导？ | **部分** — 活跃 Actor 可推导，非活跃（Owner/Reviewer）不可 | [Ch1] Actor 是 Endurant，可存在于 Project 中而无当前 Activity |
| Boundary 可从 Activity+Actor 推导？ | **否** — [Ch1] Boundary 是 Structural Condition，独立于 Activity 和 Actor 的存在 | [Ch1] 空 Repository 有 Boundary 而无 Activity |

### 2.5 最终原则

> **[Ch1 推导] → (a) Activity 和 Actor 可被 Explicit 表示；(b) Intention 只能 Partial 表示（Stated 可，Felt 不可）；(c) Pattern 是 Derived——从 Activity+Actor 关系中涌现后可见，非直接表示；(d) Recognition 永远不可在 Workspace 中直接表示——它存在于观察者；(e) Boundary 和 Constraint 可被 Explicit 或 External 表示。**
>
> **Part 3 将回答表示的程度问题（L1-L4）——这是 Capability 问题，不是 Ontology 问题。**

---

## Part 3：What Must Every Workspace Support? ✓

### 3.1 核心结论

> **[Ch2 推导] → Workspace 必须支持 3 个不可还原的演化能力：Change（使能）、Boundary（保持）、History（保持）。** 其他 Ch2 演化能力可从这 3 个推导，或由 Project/环境负责。Workspace 是演化发生的环境——不是演化的行动者。

### 3.2 3 个不可还原能力（来自 Ch1+Ch2）

> **[审计] → Workspace 的必要支持能力来自 Ch1+Ch2，不是纯 Ch2。** Workspace 是 Ch1-5 的工程投影——Boundary 来自 Ch1（Structural Condition），Change 和 Persistence 来自 Ch2。这比单章推导更一致。

| 能力 | Workspace 接口 | 来源 | 如果缺失 |
|------|--------------|------|---------|
| **Change** | **Enable** | [Ch2] 演化是状态变化 | 无演化——Workspace 变墓碑 |
| **Boundary** | **Preserve** | [Ch1] Structural Condition | 无内/外——Workspace 变宇宙 |
| **Persistence** | **Preserve** | [Ch2] 演化需要跨时间比较状态 | 盲演化——无 Feedback, 无 Learning, 无路径依赖 |

> **[审计 → History 的压力测试] → "History" 可能不是最根本的。** 恒温器没有完整 History——只有 Current / Target / Difference，仍可 Feedback。AI Agent 只有 Working Memory，仍可 Selection 和 Learning。真正必要的是 **"retain sufficient information to compare states across time"——Persistence（持续信息保持）**。History（完整事件日志）是 Persistence 的一种实现——Snapshot、Checkpoint、Vector Store 也是。**Persistence 的抽象层级更高，涵盖所有实现。**

### 3.3 Workspace 责任地图（统一动词体系）

| 责任 | 含义 | 能力 |
|------|------|------|
| **Enable** | 没有它就无法发生 | Change |
| **Preserve** | 保持连续性与完整性 | Boundary, Persistence |
| **Permit** | 不阻止即可 | Feedback, Selection, Fork |
| **Outside Scope** | 不属于 Workspace | Cascade, Coherence, Reorganization, Internal Drift, External Drivers, Config Transition, Transformation, Collapse, Adaptation |

### 3.4 核心原则

> **Workspace 是演化发生的环境——不是演化的行动者。** [Ch1: Project 不创造 Actor] [Ch2: Evolution 不创造 Project] [Ch3: Governance 不创造 Evolution] [Ch6: Workspace 不创造 Evolution——它使演化可能]。Workspace 越少做越好——它只需 Enable Change + Preserve Boundary/Persistence + Permit 其余。

### 3.5 最终定理

> **[Ch1+Ch2 推导] → A Workspace supports Project Evolution if and only if it (a) Enables Change；(b) Preserves Boundary；(c) Preserves Persistence（retain sufficient information to compare states across time）。** Workspace 不需做其他事——其他演化能力可从这 3 个推导，或由 Project/环境负责。**Workspace 是演化的 substrate——不是演化的 actor。**

---

## Part 4：What Must Every Workspace Govern? ✓

### 4.1 核心结论

> **[P2+P3 推导] → Workspace 必须支持的治理条件 = 5 个：Change（P3, Enable）、Boundary（P3, Preserve）、Persistence（P3, Preserve）、Activity 表示（P2）、Intention 表示（P2, Stated）。** 所有 Ch3 治理能力（Sense→Judge→Act、5 Conditions、4 Domains）可从这 5 个推导——不需要新原语。

### 4.2 推导链：P2+P3 → Ch3 全部

```
[P2] Activity 表示  ──→ Sense（State 可被观察）
[P2] Criterion ──→ Judge（评估参照可获得）⚠️
[P3] Change          ──→ Act（Set/Remove 可执行）
[P3] Boundary        ──→ 治理有范围
[P3] Persistence     ──→ Governance History, Learning

全部 5 个 ──→ Governance becomes implementable
全部 5 个 ──→ 5 Governability Conditions 满足
```

> ⚠️ **[审计开放 → Part 6 压力测试] Judge 真正需要的可能是更抽象的"Criterion"——Rule、Convention、History、Constraint、Policy 都可作为评估参照。Intention 是其中一种形式，但可能过窄。**

### 4.3 Workspace 四种理论职责

Ch6 P2-P4 已自然形成 Workspace 的四种责任——非功能、非模块，而是理论身份：

| 职责 | 来源 | 含义 |
|------|------|------|
| **Represent** | P2 | Workspace 承载理论对象的表示 |
| **Enable** | P3 | Workspace 使演化可能 |
| **Preserve** | P3/P4 | Workspace 保持连续性与边界 |
| **Permit** | P4 | Workspace 不阻碍治理发生 |

> **Workspace 不创造任何理论。Workspace 只是 Ch1–5 的工程投影。** 四种职责统一于此原则。

### 4.4 Ch1-6 递归结构

```
Ch1: Ontology   ──→ Workspace: Represent
Ch2: Evolution  ──→ Workspace: Enable
Ch3: Governance ──→ Workspace: Enable Regulation
Ch5: AI         ──→ Workspace: Extend (substrate change)
```

### 4.5 最终定理

> **[P2+P3 推导] → A Workspace supports Governance if and only if it (a) Enables Change；(b) Preserves Boundary；(c) Preserves Persistence；(d) Represents Activity；(e) Provides Criterion (Intention is one form; Rule, Policy, Constraint may suffice — open for Part 6).** Workspace 不闭合 Cycle——它使 Cycle 可实现。**Workspace 是治理发生的环境——不是治理的行动者。**

---

## Part 5：What Changes in the AI Era? ✓

### 5.1 核心结论

> **[Ch5 → Ch6 工程翻译] → AI 不改变 Workspace Theory（P1-P4 的 4 个责任不变）。它改变 Workspace 的 5 个工程实施假设。** 24 个基于人类认知的 Workspace 假设中——11 个失效，13 个需扩展，0 个完全存活。

### 5.2 5 个根本工程变化

| 类别 | 变化 | 现状 | AI 后 |
|------|------|------|-------|
| **1. 协作基底** | 人 + AI 多模态接口 | GUI（为人类设计） | API/CLI + GUI 双基底 |
| **2. 时间模型** | 持续 + 节律混合 | 人类工作时间 | 24/7 持续计算 |
| **3. 身份模型** | 多对多代理身份 | 一个账户 = 一个人 | 一身份多实例 / 多身份一实例 |
| **4. 记忆与持久性** | 持久 + 智能摘要 | 人类遗忘 → 需提醒 | 自动完整历史 |
| **5. 问责模型** | 多主体分布式问责 | 人类单独负责 | 人+AI 分布式（Who proposed/executed/verified/accepted/owns?） |

### 5.3 三层模型

```
Project Theory (Ch1-5)          ← 不变 [Ch5 已确立]
Workspace Theory (Ch6 P1-P4)    ← 不变 [4 个责任]
Workspace Engineering (Ch6 P5)  ← 改变 [5 个假设失效]
```

### 5.4 Ch5 → Ch6 工程映射

| Ch5 破坏范畴 | Ch6 P5 工程翻译 |
|------------|---------------|
| 协调成本崩溃 | 协作基底 |
| 时间 | 时间模型 |
| 自我修改 + 边界流动性 | 身份模型 |
| 知识 | 记忆与持久性 |
| 决策 + 失败 | 所有权与问责 |

### 5.5 Ch5-Ch6 结构对称

```
Ch5: AI does not change Project Theory.
Ch6: AI does not change Workspace Theory.
```

> ⚠️ **[审计开放] → 两项可进一步抽象的候选：** (a) Ownership → **Accountability Model** — Workspace 需记录的不是"谁拥有"，而是完整的问责链（Who proposed/executed/verified/accepted/owns?）。这对应 Ch3 Governance Trace + Persistence 的闭环。(b) Identity → **Presence** — 真正的深层变化可能是从 "logged-in human" 到 "persistent computational presence"（持续计算存在），而非仅身份映射。Part 6 最终压力测试检验。

### 5.6 最终定理

> **[Ch5 → Ch6] → AI does not change Workspace theory. It changes the implementation assumptions on which today's Workspaces were built.** Workspace Theory 的 4 个责任不变——但履行方式必须改变以适应人 + AI 共同参与者。**5 个工程类别是 Ch5 "AI 改变实现基底"的 Workspace 工程翻译。**