# Project Theory v1.0

> **状态：正式规范。** 从 Chapters 1–6 研究整合而来。
>
> **角色：** 本书的规范版本——权威参考。后续所有工作（论文、产品、文档、实现）从此规范衍生。
>
> **原则：** 研究发现 → 整合稳定 → 规范形式化。不混淆这三个阶段。

---

## Canonical Vocabulary（规范词汇表）

### 本体论（Ch1）

| 术语 | 定义 |
|------|------|
| **Actor** | 关系性角色——意图承担者 + 活动执行者。不由"是人类"定义。 |
| **Intention** | 方向 + 承担。Stated Intention（明示）≠ Felt Intention（感受）。 |
| **Activity** | "做"。Perdurant——在时间中展开。唯一被全五产品 first-class 支持的 Primitive。 |
| **Constraint** | 限制条件。可选 Primitive——Obsidian 证明 Project 可零 Constraint 存在。 |
| **Boundary** | Structural Condition——系统与环境的自创生区分。本体层（非操作层）。 |
| **Pattern** | 涌现的关系结构。多形态——DAG/状态机/图/画布/链接网。 |
| **Recognition** | 观察者依赖的判定——"这是 Project"。始终外部——Workspace 被识别，不识别。 |

### 演化（Ch2）

| 术语 | 定义 |
|------|------|
| **State Space** | 7 个变化维度：ΔIntention, ΔActor, ΔActivity, ΔConstraint, ΔPattern, ΔBoundary, ΔRecognition。 |
| **Driver** | 变化原因。External（环境） + Internal（内部漂移/熵增）。 |
| **Mechanism** | 变化传播方式。Cascade（级联传播）、Feedback（正/负反馈调节）、Selection（变异→选择→保留）。 |
| **Coherence** | 演化中维持稳定的 4 个机制：Negative Feedback, Resilience Capacity, Boundary Regulation, Reorganization。 |
| **Configuration** | 5 个稳定终态：Active（演化中）、Closed（完成）、Dead（崩溃）、New Active（转型）、Multiple Active（分叉）。 |

### 治理（Ch3）

| 术语 | 定义 |
|------|------|
| **Regulatory Cycle** | Sense → Judge → Act → Sense。与 Regulation 共用同一循环，但作用于"调节系统本身"。 |
| **Sense** | 感知 Project 状态。 |
| **Judge** | 评估 + 决策。需 Criterion 作为评估标准。 |
| **Act** | 执行 Set/Remove 操作。 |
| **Criterion** | Judge 阶段的评估标准。可以是 Intention、Rule、Policy、Constraint、Definition of Done。 |
| **Set / Remove** | Act 阶段的不可还原操作。所有治理行动 = Set + Remove 的复合。 |
| **Regulatory Capacity** | 治理维持持续调节的能力。5 个条件满足则具备。 |
| **5 Governability Conditions** | Observability、Coupling、Understanding、Authority、Learning。 |

### 表征（Ch4）

| 术语 | 定义 |
|------|------|
| **T-A-K-E-M Space** | 5 维表征空间：Time（Git）、Action（Linear）、Knowledge（Notion）、Emergence（Figma）、Meaning（Obsidian）。 |
| **Projection** | 每个产品选择特定维度进行 Representation——既是能力也是哲学立场。 |

### AI（Ch5）

| 术语 | 定义 |
|------|------|
| **Implementation Substrate** | Project 被实现的物理/计算条件。AI 改变此层，不改变本体论。 |
| **Human Cognitive Threshold** | 人类认知是 Ch1-3 所有动力学的隐含速率限制器——AI 移除此限制器。 |

### Workspace（Ch6）

| 术语 | 定义 |
|------|------|
| **Workspace** | Derived operational environment。非原语——由 Ch1-5 推导。承载 Represent / Enable / Preserve / Permit 四种责任。 |
| **Persistence** | 跨时间保持信息的能力。History / Snapshot / Checkpoint / Memory / Event Log / Vector Store 均为其实现形式。 |

### 废弃别名

| 废弃 | 替换为 |
|------|-------|
| History, Retention, Memory, Temporal Continuity | **Persistence** |
| Evaluation Reference, Standard, Reference Point | **Criterion** |
| Governance Cycle | **Regulatory Cycle** |
| Governance Capacity | **Regulatory Capacity** |
| Human Cognitive Rate-Limiter | **Human Cognitive Threshold** |

---

## Core Axioms（核心公理）

**Axiom 1 — Existence**

> ∃ Project P such that P = ⟨Actor, Intention, Activity, Constraint, Boundary, Pattern, Recognition⟩.

Project 以 4 Primitives + Boundary + Pattern + Recognition 的动态组织模式存在。

**Axiom 2 — Change**

> ∀ Projects P, State(P, t₁) ≠ State(P, t₂) for some t₂ > t₁ in all non-degenerate cases.

Project 的状态随时间变化。

**Axiom 3 — Causation**

> State change is caused by Drivers (External or Internal).

状态变化有可识别的驱动——外部环境变化或内部漂移。

**Axiom 4 — Coherence**

> Project maintains sufficient coherence through change to preserve Identity.

Project 在变化中保持核心连贯性——Identity 通过组织关系（Pattern）的连续性而非物质成分的连续性保持。

**Axiom 5 — Governability**

> Governance is possible iff 5 conditions (Observability, Coupling, Understanding, Authority, Learning) are satisfied.

治理的可能性由 5 个条件决定。

---

## Theorems（全书定理）

### Ch1 — Project Ontology

**Theorem 1.1 (Project Existence):**
> A Project exists iff 4 Primitives (Actor, Intention, Activity, Constraint) are configured as a dynamically maintained organizational pattern with Boundary (Structural Condition), emergent Pattern, and observer-dependent Recognition.

**Theorem 1.2 (Identity Continuity):**
> Project Identity persists through continuity of organizing relations (Pattern), not through continuity of material components (Actors, Artifacts).

**Theorem 1.3 (Activity Primacy):**
> Activity is the most irreducible of the 4 Primitives. Actor, Intention, and Constraint can be conditional; Activity cannot be removed without Project ceasing to exist.

---

### Ch2 — Project Evolution

**Theorem 2.1 (State Evolution):**
> Project Evolution proceeds as State(t+1) = f(State(t), History(t), Drivers(t)) + ε(t), where f = Cascade × Feedback × Selection.

演化是 7 维状态空间中由 3 个传播机制组合驱动的轨迹。

**Theorem 2.2 (Configurations):**
> Every Project trajectory converges to one of 5 Configurations — Active, Closed, Dead, New Active, Multiple Active — or undergoes Structural Stabilization.

**Theorem 2.3 (Punctuated Equilibrium):**
> Project evolution follows punctuated equilibrium: long periods of gradual change punctuated by short revolutionary bursts. This pattern is structurally isomorphic to Gould & Eldredge's biological punctuated equilibrium and Tushman & Romanelli's organizational evolution.

**Theorem 2.4 (Coherence-Propagation Duality):**
> Coherence mechanisms (Ch2 §4) are the dual of propagation mechanisms (Ch2 §3). Cascade ↔ Buffering; Feedback ↔ Negative Feedback; Selection ↔ Boundary Regulation; Phase Transition ↔ Reorganization. They are the same mechanism family operating in opposite polarities.

---

### Ch3 — Project Governance

**Theorem 3.1 (Regulatory Cycle):**
> Governance operates through a regulatory cycle: Sense → Judge → Act → Sense. It uses the same cycle structure as all Regulation, but applies it to a different object — the regulatory system itself.

**Theorem 3.2 (Regulatory Capacity):**
> Governance success requires maintenance of Regulatory Capacity — the sustained ability to execute the governance cycle. Failure to maintain any of the 5 governability conditions results in governance failure.

**Theorem 3.3 (Governance ≠ Project Theory):**
> Governance does not introduce new ontological primitives. It is a meta-layer operating on existing v0.1 elements. Set and Remove are the irreducible operations within the Act phase of the regulatory cycle.

**Theorem 3.4 (Ch2-Ch3 Mirror Structure):**
> Chapter 2 and Chapter 3 share an isomorphic structure: State Space ↔ Scope; Drivers ↔ Capability; Mechanisms ↔ Operation; Coherence ↔ Condition; Configurations ↔ Adaptation. Ch2 answers "how does the Project change?" Ch3 answers "how does governance influence that change?"

---

### Ch4 — Project Representation

**Theorem 4.1 (Representation Space):**
> Project Representations occupy a T-A-K-E-M multidimensional space. Time (Git), Action (Linear), Knowledge (Notion), Emergence (Figma), Meaning (Obsidian). No single product covers all dimensions. Each product is a projection of Project Theory onto selected dimensions.

**Theorem 4.2 (Chapter 4 Iron Law):**
> Products may falsify or strengthen earlier chapters, but may not introduce new ontological primitives solely from product analysis. Any proposed ontology revision must first survive independent theoretical investigation (Ch1-3), rather than being inferred from implementation choices.

---

### Ch5 — AI Projects

**Theorem 5.1 (Ontology Survival):**
> Working Ontology v0.1 survives AI participation without revision. AI satisfies the Actor definition (relational role). AI possesses Stated Intention. Activity ontology remains unchanged. All 7 elements retain their definitions.

**Theorem 5.2 (No New Kinds):**
> AI creates no new Kinds of Projects. All 35 candidate AI-enabled Project forms reduce to existing Ch1-3 ontological categories. AI extends the realizability space (extension), not the kind space (intension).

**Theorem 5.3 (Implementation Substrate Change):**
> AI changes the implementation substrate of Projects without changing the ontological, evolutionary, governance, or representational structure on which Project Theory is built.

**Theorem 5.4 (PM ≠ Project Theory):**
> Project Management is revealed to be Human Project Implementation Theory — a set of practices compensating for human cognitive limits. AI removes the Human Cognitive Threshold as the implicit rate-limiter. The theory was always complete; it was just too expensive to fully realize.

**Theorem 5.5 (No Independent AI Project Theory Required):**
> The theoretical framework established in Chapters 1–4 is sufficient to explain both human and AI Projects. What AI requires is not new theory, but new engineering — a re-foundation of Project practice on computational rather than human cognitive constraints.

---

### Ch6 — Workspace

**Theorem 6.1 (Workspace Derivation):**
> A Workspace is a derived operational environment — not an ontological primitive. It is the spatial instantiation of the Implementation Substrate. It introduces no new primitives; it operationalizes existing theory.

**Theorem 6.2 (Four Workspace Responsibilities):**
> Workspace theory defines four irreducible responsibilities: Represent (P2), Enable (P3), Preserve (P3/P4), Permit (P4). These are the theoretical identity of a Workspace — not functional modules.

**Theorem 6.3 (Universal Workspace Conditions):**
> A Workspace supports every Project implementation iff it satisfies 5 conditions:
> - Enable Change [Ch2]
> - Preserve Boundary [Ch1]
> - Preserve Persistence [Ch2]
> - Represent Activity [Ch1]
> - Provide Criterion [Ch3]

**Theorem 6.4 (Ch6 Closing):**
> Every Workspace is a consequence of Project Theory, not an alternative to it. Ch1 defines → Ch2 changes → Ch3 regulates → Ch4 represents → Ch5 implements → Ch6 operationalizes. The entire six-chapter architecture forms a closed derivational system.

---

## Chapter Architecture（章节架构）

```
Ch1: Ontology       — defines    (what a Project is)
Ch2: Evolution      — changes    (how Projects change)
Ch3: Governance     — regulates  (how change is governed)
Ch4: Representation — represents (how Projects are represented)
Ch5: AI             — implements (how AI changes the substrate)
Ch6: Workspace      — operationalizes (the derived operational environment)
```

### 核心依赖链

```
Ch1 (4 Primitives + Boundary + Pattern + Recognition)
  ├→ Ch2 (State Space → Drivers → Mechanisms → Coherence → Configurations)
  │     └→ Ch6 (Enable Change, Preserve Boundary, Preserve Persistence)
  ├→ Ch3 (Sense → Judge → Act Cycle, 5 Conditions, Regulatory Capacity)
  │     └→ Ch6 (Represent Activity, Provide Criterion, Permit Governance)
  ├→ Ch4 (T-A-K-E-M Space, Projection Principle, Iron Law)
  │     └→ Ch6 (Accommodate multi-dimensional representation)
  ├→ Ch5 (v0.1 Survival, No New Kinds, Implementation Substrate Change, PM ≠ PT)
  │     └→ Ch6 (Workspace Theory unchanged; Workspace Engineering changed)
  └→ Ch6 (Universal Workspace — 5 Conditions → Supports every Project implementation)
```

---

## Boundary Conditions（理论的边界）

### 理论适用

- ✅ 人类 Project
- ✅ 人-AI 协作 Project
- ✅ AI-only Project
- ✅ 短期与长期 Project
- ✅ 小型与大规模 Project

### 理论不解释

- 什么是"好"Project（价值判断——非理论对象）
- 特定 Project 何时成功或失败（预测问题——受随机性约束）
- 如何管理 Project（工程实践——非理论对象。Ch5 §4 证明 PM ≠ PT）

### 理论在以下情况可能不适用

- 无 Actor 的"Project"（无主体的自然过程）
- 无 Intention 的"Project"（纯随机活动——但 Ch5 §1 证明 AI 可提供 Stated Intention）
- 无 Activity 的"Project"（静态实体）

---

## Failure Conditions（证伪条件）

以下条件若出现，将证伪该理论：

1. **发现一个 Project 不符合 v0.1 的 7 元素结构** ——且无法通过已有概念的组合解释
2. **发现一个 Project 的演化不能由 Ch2 的 5 层框架解释** ——且非因规模或 Domain 差异
3. **发现一个 Project 的治理不能由 Ch3 的 Regulatory Cycle 解释** ——且非因 Authority 外部化
4. **发现一个新的表征维度不在 T-A-K-E-M 空间中** ——且无法通过已有维度的组合推导
5. **发现一个 AI 引入的本体论新矛盾** ——且人类替换测试后仍成立（Ch5 §5 已测试 15 个候选 → 0 存活）
6. **发现一个 Workspace 条件可被进一步压缩** ——5 个条件中的任何一个可从其他 4 个推导出来

---

## Open Questions（保留的开放问题）

1. **Felt Intention 的必要性** — AI 只有 Stated Intention。若 Felt 非必要，Project 的"人类特殊性"被削去。（Ch5 §1）
2. **Intention 是否应拆分为 Direction + Commitment** — 心理意向 vs 社会约束。（Ch1 §3 审计）
3. **Judge 需要的是 Criterion 还是更广义的 Evaluation Frame** — Rule、Convention、History 等是否都可作为评估参照？（Ch6 §4 审计 → Part 6 保留）
4. **Boundary 的本体层/操作层区分** — Structural Condition vs Boundary Regulation。（Ch1 vs Ch2）
5. **Governance Artifacts 的本体论地位** — 法律、章程、政策属于 Project Ontology 还是 Workspace Ontology？（Ch3 §6）
6. **Regulatory Capacity 的独立定义** — 是否需独立于 Governance 循环的可操作化度量？（Ch3 §4-6）

---

## Version History（版本轨迹）

| 版本 | 来源 | 核心变化 |
|------|------|---------|
| **v0.1** | Ch1 §5.5 Audit | 4 Primitives + Boundary + Pattern + Recognition。Identity 消除为独立概念。Dynamics 降级为描述性用语。 |
| **v1.0** | Ch1–6 全部研究 + Phase A–G 整合 | 术语统一（22 规范术语）。5 公理 + 15 定理。六章闭合。Ch2-Ch3 镜像结构确立。PM ≠ PT 定理。Universal Workspace Conditions。 |

---

## 全书闭合

> **Project Theory v1.0** is a six-chapter derivational system. Every theorem in Chapters 2–6 is derived from the ontology in Chapter 1. Every concept in Chapter 6 is a consequence of Chapters 1–5, not an alternative to them.
>
> The theory describes what a Project IS — not how it should be managed. It defines the invariant structure of Projects across human, AI, and mixed implementations. It separates ontology from implementation, theory from practice, and Project Theory from Project Management.
>
> **A Project is a dynamically maintained organizational pattern constituted by Actor, Intention, Activity, and Constraint, bounded by Boundary, structured by emergent Pattern, and recognized by an observer. Evolution changes its configuration. Governance regulates its evolution. Representation projects its dimensions. AI changes its implementation substrate. Workspace operationalizes its theory.**
