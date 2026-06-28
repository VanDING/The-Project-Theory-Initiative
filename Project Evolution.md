# Project Evolution（演化）

> **基础本体：** [Working Ontology v0.1](../_Working%20Ontology%20v0.1.md)
>
> **本章进度：** Part 1 ✓ → Part 2 ✓ → Part 3 ⚠️ → Part 4 ⚠️ → Part 5 ⚠️ → Part 6 ⚠️（6/6 完成）

> **核心命题：Project Evolution 是 Project 在约束条件下，通过持续变化、自我调节与结构重组，在状态空间中形成演化轨迹的过程。**
>
> **核心原则：** 本章不填第一章的 unresolved 空白。独立回答：给定我们已知 Project 是什么，它如何随时间变化？

---

## Part 1：The State Variables of Project Evolution ✓

### 1.1 核心发现

> **Project Evolution 不引入新的本体原语。它描述 Working Ontology 中各个本体论维度如何随时间变化。**

这是 Positive Finding，不是缺乏发现。类比：生物演化不创造新的 DNA 单位，只是已有遗传物质的状态变化。

### 1.2 七个状态变量

所有观察到的项目变化（软件、建筑、科研、创业、开源、组织、创意、长期历史项目 — 8/8 学科）都可以归入 7 个变化维度。它们与 v0.1 本体论元素一一对应：

| # | 状态变量 | 对应 v0.1 元素 | 变化对象 | 跨学科不变性 |
|---|---------|--------------|---------|------------|
| 1 | **ΔIntention** | Intention (Primitive) | 目的、目标、范围 | 8/8 |
| 2 | **ΔActor** | Actor (Primitive) | 参与者构成 | 8/8 |
| 3 | **ΔActivity** | Activity (Primitive) | 做什么、用什么方法 | 8/8 |
| 4 | **ΔConstraint** | Constraint (Primitive) | 限制条件 | 8/8 |
| 5 | **ΔPattern** | Dynamically maintained pattern (Relation) | 部分之间的关系结构 | 8/8 |
| 6 | **ΔBoundary** | Boundary (Structural Condition) | 什么是项目内/外 | 8/8 |
| 7 | **ΔRecognition** | Recognition (Observer-Dependent) | 如何被认知 | 8/8 |

### 1.3 Object Changes vs Relationship Change

| 类别 | 状态变量 | 本体类型 |
|------|---------|---------|
| **Object Changes** | ΔIntention, ΔActor, ΔActivity, ΔConstraint, ΔBoundary | 某个对象的属性变化 |
| **Relationship Change** | ΔPattern | 对象之间关系结构的变化 |

Pattern Change 与其他六个不同——同样的 Actors、同样的 Activities、同样的 Constraints，但组织方式变了（例如治理结构从层级到网络）。这是一个独立的变化维度，不是其他 Object Changes 的派生。

### 1.4 派生变化 vs 根本变化

"预算增加了"、"进度延迟了"、"团队增长了"——这些不是根本变化类型，它们是 7 个状态变量变化的**下游效应**。

| 表面变化 | 根本的状态变量变化 |
|---------|------------------|
| 预算增加 | 通常：ΔIntention（范围扩展）→ ΔActivity（工作量增加）→ ΔConstraint（预算调整） |
| 进度延迟 | 通常：ΔActivity（工作量超出预期）+ ΔConstraint（时间约束被打破） |
| 团队增长 | 通常：ΔIntention（需要更多人）→ ΔActor（新人加入） |

### 1.5 Project Evolution as State Space

> **ΔIntention, ΔActor, ΔActivity, ΔConstraint, ΔPattern, ΔBoundary, ΔRecognition 构成了 Project 演化在任一时刻的状态向量。**

```
Stateₜ = (Intention, Actor, Activity, Constraint, Pattern, Boundary, Recognition)

    ↓  Δ (至少一个维度变化)

Stateₜ₊₁ = (Intention', Actor', Activity', Constraint', Pattern', Boundary', Recognition')
```

这意味着 Project Evolution 第一次可以被表达为**动态系统（Dynamic System）**：固定的状态变量集合 + 状态转换规则。第一章告诉了我们 State 有哪些变量，第二章开始告诉我们 State 如何变化。两者接上了。

---

### 1.6 Reviewer Audit（Part 1）

**Audit 1：7 个"变化范畴"其实是"状态变量" → Accepted。**

研究输出的不是七种变化事件（分类学），而是 Project 在时间中的七个变化维度（系统理论）。标题从 "Categories of Change" 改为 **"State Variables of Project Evolution"**。

**Audit 2：Pattern Change 与其他六个本体类型不同 → Accepted。**

Pattern 是关系，其他是对象。在后续研究变化机制时，Object Changes 和 Relationship Change 可能需要不同的处理方式。当前标注差异但不拆分。

**Audit 3：Boundary Change 与 Intention Change 的边界需要压力测试。**

范围扩大（Scope）同时触及 Intention（目标变大了）和 Boundary（什么算项目内扩大了）。二者在当前 7 个维度中已被区分，但实际案例中它们常协同变化。暂不合并，标记为值得后续观察的张力。

**Audit 4：Recognition 的 Observer Layer 地位进一步验证。**

Facebook → Meta 的 rebranding：Project 本身没变，Recognition 变了。Recognition 独立于 Structural Layer——它是一个真实的变化维度，但它的变化机制（谁在观察、谁在命名）与 Object/Relationship Changes 完全不同。

**Audit 5：Evolution 不引入新原语，只引入时间 → 这是重要验证。**

第一章 Part 5.5 的审计提出了一个风险：如果每研究一章就要增加新的 Primitive，说明本体定义还不稳定。Part 1 的结果恰恰相反——Evolution 可以完全建立在 Ontology 之上，只是为它引入了时间维度。**这反向验证了 v0.1 的稳定性。**

---

### 1.7 本章留下的 Open Questions

1. **Intention Change 是否是其他变化的主要驱动者？** 在多个案例中它似乎是起点，但不是必然。
2. **Pattern Change 能否独立于 Object Changes 发生？** 同样的 Actors、Activities、Constraints，仅重组关系——这在多大程度上是可能的？
3. **Boundary 与 Intention 的精确边界在哪里？** 需要后续案例的压力测试。
4. **Recognition 的变化机制是什么？** 它与 Observer Layer 的其他概念（Narrative）如何互动？

---

## Part 2：Why Do Projects Evolve? ✓ — The Four Fundamental Drivers

### 2.1 核心发现

> **所有表面变化原因（"需求变了"、"预算减了"、"人走了"）都可以被压缩为 4 个跨学科不变的根本驱动。** 这 4 个驱动不是 v0.1 本体论的一部分——它们是关于变化原因的范畴（动态因果层），与 v0.1（静态本体层）互补。Evolution 不引入新原语，但引入了新的**因果层**。

### 2.2 压缩逻辑：15+ 表面原因 → 4 个根本驱动

| 表面原因 | 根本驱动 |
|---------|---------|
| "客户改变了想法"、"范围自然扩张"、"Pivot"、"愿景漂移" | **目标再思** |
| "市场需求变化"、"法规改变"、"预算被削减"、"新人加入"、"新赞助人" | **环境变化** |
| "发现新信息"、"假设被证伪"、"客户反馈"、"学习" | **差距消解** |
| "架构自然退化"、"技术债务累积"、"协调成本上升"、"治理重组" | **内部漂移** |

### 2.3 四个根本驱动

**Driver 1：差距消解（Discrepancy Resolution）** — 信息层

> 项目与其对现实的表征之间出现不一致，这种不一致被检测并触发调整。

- 核心机制：信息更新、误差检测、负反馈。对控制论。
- 主要影响：ΔIntention（调整目标）、ΔActivity（调整方法）
- 涌现性：部分涌现——差距可自动检测，但需"被识别"

**Driver 2：环境变化（Environmental Change）** — 物理-外层

> 项目的外部条件发生独立于项目的变化。

- 核心机制：边界交换变化、外力作用、Ashby 必要多样性。对物理学。
- 主要影响：ΔActor、ΔConstraint、ΔBoundary
- 涌现性：对项目完全涌现——不需要项目的任何行动

**Driver 3：内部漂移（Internal Drift）** — 物理-内层

> 项目通过自身内部运作产生变化——复杂性、熵、关系结构变化——不需要外部触发。

- 核心机制：内部熵增、自组织、累积效应。对热力学第二定律（Lehman L2 类比）。
- 主要影响：ΔActivity（复杂化）、ΔPattern（关系重组）
- 涌现性：**完全涌现**——不需要任何意图就发生。Projects 变复杂、变混乱、变臃肿，纯粹因为它们在运作。

**Driver 4：目标再思（Goal Reconsideration）** — 意向层

> 项目的意图本身被重新评估——不是因为发现新事实，而是关于价值、优先级、意义的判断改变。

- 核心机制：意志性改变、价值观变化、二阶控制（Beer：关于目标的目标）
- 主要影响：ΔIntention（目标根本改变）、ΔRecognition（重新定义身份）
- 涌现性：不涌现——必须有意图/意志

### 2.4 四个本体层面的对称性

| 驱动 | 层面 | 本体来源 | 内/外源 |
|------|------|---------|---------|
| 差距消解 | 信息（系统-环境关系） | 控制论 | 两者均可 |
| 环境变化 | 物理-外（环境本身） | 物理学 | **严格外源** |
| 内部漂移 | 物理-内（系统本身） | 热力学 | **严格内源** |
| 目标再思 | 意向（系统-自身关系） | 现象学 | 两者均可 |

> 内部漂移不可还原为外部原因。即使在完全不变的环境中，复杂性仍会累积。

### 2.5 跨学科不变性

4/4 驱动在 8/8 学科（软件、建筑、科研、创业、开源、组织、创意、长期历史）中都被报告——强不变项。

### 2.6 本章留下的 Open Questions

1. **4 个驱动是否真的相互独立？** 差距消解可能由环境变化引起，目标再思可能由差距消解引起。
2. **是否存在第 5 个根本驱动？** 候选："随机性"——真正的无原因变化。
3. **驱动是"理想型"还是"现实类型"？** 实际变化常是多个驱动组合。
4. **四个本体层面的对称性**——信息、物理-外、物理-内、意向——是否指向更深的本体论结构？

---

### 2.7 Reviewer Audit（Part 2）⚠️

**Audit 1：层级混用 — Cause / Reaction / Decision → CRITICAL**

四个"驱动"实际混合了三个本体层级：

| 名义驱动 | 实际层级 | 证据 |
|---------|---------|------|
| 环境变化 | **Cause**（变化的来源） | 市场变了、法规变了——这是独立事件 |
| 差距消解 | **Reaction**（系统对变化的处理） | "发现需求变了"——这是信息处理，不是变化本身 |
| 内部漂移 | **Cause**（内源自生成） | 真正的驱动力——系统自己产生变化 |
| 目标再思 | **Decision**（高阶选择） | "CEO 决定不做 ToC 做 Enterprise"——这是决策，不是原因。为什么这么决定？一定还有更深原因 |

→ **"为什么变化"与"如何回应变化"被混入了同一个分类。** 这导致 Driver 分类既有"为什么"（Environment, Internal Drift）又有"如何"（Discrepancy, Goal）。

**Audit 2：Internal Drift 应保留 — 这是最大贡献 → Accepted**

大多数 Project Theory 默认 Project 不会自己变化。Internal Drift 打破了这一假设——Lehman 的熵增类比赋予它坚实的理论基础。即使什么都没发生，复杂度仍会累积。

→ **保留 Internal Drift 作为独立的根本驱动。** 它是 4 个类别中证据最稳固的。

**Audit 3：Discrepancy 与 Goal 属于同一控制回路 → 需要验证**

```
Reality → Perception → Difference → Decision → Action → Reality
```

Difference Detection 和 Goal Reconsideration 都是控制回路的一部分——它们是 Controller 而非 Driver。这意味着它们描述的是**Project 如何回应变化**，而非**为什么发生变化**。

→ **暂不冻结为根本驱动。** 后续 Part 3（How do Projects change?）中验证这一控制回路假说。

**Audit 4：标题暴露了问题 → Accepted**

"Why do Projects evolve?" 的研究如果最后输出 Discrepancy Detection，实际上已经开始回答 "How Projects respond"。真正回答 "Why" 的只有环境变化和内部漂移。

→ **后续应补充一个反事实问题：如果 Project 停止变化，什么必须消失？** 这可能比正面问"为什么变化"更能揭示真正的动因。

**Audit 5：为对称而对称的风险 → Accepted**

4 个驱动 × 4 个本体层面的对称结构过于工整。控制论的经典分层（Environment → Controller → Plant → Feedback）天然产生这种对称性——但这可能是框架本身的投影，而非发现。

→ **不将当前分类宣布为"4 个不可约根本驱动"。**

---

### 2.8 冻结状态

> **Working Classification of Project Evolution Drivers v0.2**
>
> 当前证据支持"存在四类重要驱动因素"（环境变化、内部漂移、差距消解、目标再思），但尚不足以支持"它们就是四个不可约根本驱动"。内部漂移是证据最稳固的独立驱动。差距消解与目标再思可能是同一控制回路的不同节点，而非独立驱动。
>
> 后续 Part 3-6 将对其进行压力测试。如果所有演化机制最终都能回到这四类，它们将自然从 Classification 升级为 irreducible drivers。如果不能，则说明它们是中间层模型。

---

## Part 3：How Do Projects Evolve? — The Four Propagation Mechanisms ⚠️ WORKING

> **状态：Working（非冻结）。** 后续 Part 4-6 持续验证。已在研究过程中开始反向修正 Part 2。

### 3.1 核心发现

> 所有跨学科的"变化如何传播"都可压缩为 3 个根本机制：**Cascade（级联传播）、Feedback（反馈调节）、Selection（选择保留）**。Phase Transition（相变跃迁）可能是由这三者累积后涌现的元模式（Meta Pattern），而非独立机制。

### 3.2 三个根本传播机制

**Mechanism 1：级联传播（Cascading Propagation）**

> 一个状态变量的变化通过因果链触发其他状态变量的变化。A → B → C。

- **跨学科共性：** 软件（代码修改 → 架构影响 → 测试更新）、建筑（设计变更 → 进度 → 成本 → 资源重配）、创业（Pivot → 团队重组 → 产品调整）
- **性质：** 链式、线性传播。描述传播**路径**。

**Mechanism 2：反馈调节（Feedback Regulation）**

> 状态变化通过环路影响自身——正反馈放大变化，负反馈抑制变化。A ⇄ B。

- **跨学科共性：** 控制论核心、Lehman L2（正反馈：复杂性自动累积）、L3（负反馈：自调节稳态）
- **Senge 系统基模：** Limits to Growth、Shifting the Burden、Eroding Goals、Success to the Successful 都在 Project 演化中观察到
- **性质：** 环路、持续调节。描述传播**形状**。

**Mechanism 3：选择保留（Selection Retention）**

> 多个变化变体被选择（根据某种适应度），被选中的被保留为新状态。N → 1。

- **跨学科共性：** Darwin 机制的结构同构——不是隐喻。开源（fork 被社区选择）、创业（商业想法被市场选择）、科研（假设被数据选择）
- **性质：** 概率性（前两个是确定性的）。描述传播**标准**。

### 3.3 Phase Transition —— 机制还是元模式？

> **Phase Transition 可能是 Meta Pattern（元模式），不是独立机制。**

水结冰的 mechanism 不是"相变"——是分子排列。相变是排列变化后**出现的整体现象**。同样，Project 突然 Pivot 的 mechanism 是 Cascade × Feedback × Selection 累积到临界后表现出的跳变行为。

→ Phase Transition 保留为描述性概念，标注为"可能由 3 个机制累积涌现的元模式"，不列为独立机制。后续 Part 4-6 验证。

### 3.4 状态-转移方程

```
State(t+1) = f(State(t), History(t), Drivers(t)) + Stochastic_Noise
```

其中 State 是 7 维向量，f 是 3 个机制（Cascade × Feedback × Selection）的组合运算，History 是完整历史（路径依赖——非 Markov），Drivers 是 Part 2 的驱动分类，Noise 是随机扰动。

> **Hybrid Stochastic Path-Dependent System** ——混合随机路径依赖系统。不是确定性的，不是纯 Markov 的。

History 的加入解释了为什么两个状态相同的 Project 可以完全不同——技术债、组织文化、信任积累全部是 History。

### 3.5 间断平衡作为元模式

```
长期稳态（漂移累积 + 反馈维持）
    ↓ 临界突破（Cascade × Selection 累积）
短促革命（级联 + 选择 + 相变表现）
    ↓ 新模式稳定
长期稳态（在新基础上继续漂移）
```

Gould & Eldredge（生物学）、Tushman & Romanelli（组织理论）独立发现同一模式——Project Evolution 遵循同一结构。

### 3.6 对 Part 2 的反向修正

Part 3 的机制分析反向照亮了 Part 2 的层级混用问题：

| Part 2 候选驱动 | Part 3 判定 |
|----------------|------------|
| 差距消解（Discrepancy Resolution） | = Feedback Regulation 的运作——不是独立驱动，是机制 |
| 目标再思（Goal Reconsideration） | = Selection + Feedback 的组合——是机制层现象，不是独立驱动 |
| 环境变化 | → 可能是真正驱动（External） |
| 内部漂移 | → 可能是真正驱动（Internal） |

> **Part 2 的自然收敛方向：4 个候选驱动 → 2 个真正驱动（External + Internal）。** 不立即修改 Part 2，由后续 Part 4-6 继续验证。

### 3.7 没有"主变量"

Part 1 的 7 个状态变量不存在固定的因果层级。在 External 驱动下，Constraint 是起点（环境 → 约束 → 意图 → 活动）；在 Internal 驱动下，Activity 是起点（累积 → 复杂度 → 约束紧张 → 意图调整）。**因果方向是条件性的——由哪个驱动主导决定。**

### 3.8 Open Questions

1. **Phase Transition 是否确实是 Cascade × Feedback × Selection 的涌现行为？** 还是存在独立的相变机制？
2. **Selection 的选择压力（selection pressure）在 Project 中是什么？** 市场反馈？用户 adoption？社区共识？管理者判断？——可能因项目类型而异
3. **3 个机制是否真的"根本"？** 能否进一步压缩？Cascade 是否只是 Feedback 的无环特例？
4. **State Equation 能否形式化为可计算的模型？** 7 维状态空间 + 路径依赖 + 随机性——计算可行性待验证
5. **History 的形式化**——哪些历史信息对 State(t+1) 是因果相关的？

---

## Part 4：How Do Projects Remain Coherent? — Coherence Mechanisms ⚠️ WORKING

> **状态：Working（非冻结）。** 后续 Part 5-6 验证。已识别理论与生物学隐喻的距离风险。

### 4.1 核心发现

> **演化与连贯是同一套机制在两个方向上的运作。** 传播机制（Part 3）和连贯维持机制（Part 4）是对偶关系——一个是"变化如何扩散"，一个是"扩散如何不毁掉系统"。

| Part 3 传播 | Part 4 连贯 | 关系 |
|-----------|-----------|------|
| Cascade（A→B→C） | Buffering → **Resilience Capacity** | 阻止链式传播 |
| Feedback（正/负） | Negative Feedback Regulation | 同一机制的负向极 |
| Selection（N→1） | Boundary **Regulation** | 限定可选变体 |
| Phase Transition（跳变） | **Reorganization** | 临界后重组 |

### 4.2 四个连贯维持机制

**Mechanism 1：负反馈调节（Negative Feedback Regulation）**

> 检测偏差 → 纠偏 → 回到可行状态。项目的"体温调节"。

- Allostasis 而非 Homeostasis：项目不是维持固定状态，而是维持**持续演化能力**
- 生命体征（被调节的变量）：Intention 稳定、Actor 持续、Activity 可执行、Constraint 可承受、Pattern 完整、Boundary 清晰、Recognition 持续

**Mechanism 2：缓冲与冗余 → Resilience Capacity**

> 系统保留备用能力以吸收冲击。*审计建议：提升为 Resilience Capacity，Buffer / Redundancy / Slack / Grace Period 为其实现形式。*

- 跨学科共性：多个 Maintainer、多个 Mirror、多个 Funding Source ——核心是**冗余（Redundancy）**，Buffer 只是一种实现

**Mechanism 3：边界维持 → Boundary Regulation**

> 系统主动维持自身与环境、自身与他者的区分。*审计建议：此为对边界进行 Governance 的操作，非 Boundary 本身。更名为 Boundary Regulation。*

- 不同于第一章的 Boundary（Structural Condition）——这里是**维持边界的一类操作**（Code Review、Merge Policy、Contributor Guide），不是边界本身

**Mechanism 4：自组织恢复 → Reorganization**

> 扰动后重组。*审计建议：不所有 Project 都 self-organize（NASA、军队、建筑）。更名为 Reorganization——可中央完成也可分布完成。*

### 4.3 项目稳态：Allostasis

> Project 从来不是保持一个状态——它保持的是**持续演化能力**。Linux 不保持 Kernel Architecture、不保持 Maintainer、不保持 Version。它保持的是继续演化的能力。这是 Allostasis（通过变化达到稳定），而非 Homeostasis（通过不变达到稳定）。

### 4.4 三种连贯能力（Holling）

| 层级 | 能力 | 时间尺度 | 机制 |
|------|------|---------|------|
| 韧性（Resilience） | 吸收扰动，保持核心功能 | 短期 | 缓冲、负反馈 |
| 适应性（Adaptability） | 调整匹配新条件 | 中期 | 学习、增量变化 |
| 可转型性（Transformability） | 根本重组，继续存在 | 长期 | 重构、转型 |

三者嵌套运作——同时需要。

### 4.5 崩溃的 4 种机制

| 崩溃方式 | 本质 |
|---------|------|
| **级联失控** | 正反馈失控，指数恶化——传播机制反噬 |
| **反馈失效** | 负反馈断裂，问题在沉默中累积——连贯机制失灵 |
| **选择失败** | 变体多样性耗尽，无适应路径 |
| **边界崩溃** | self/non-self 区分消失，身份溶解 |

### 4.6 健康漂移 vs 病态漂移

```
健康漂移 = 漂移率 < 调节率
病态漂移 = 漂移率 > 调节率
```

Lehman L2（复杂性自动累积）不是病态——它是漂移本身。**是否病态取决于是否有对等的 Refactoring（调节）在运作。**

### 4.7 Fork / Split / Transform / End

当演化不能在当前身份内继续时：

| 结果 | 触发条件 |
|------|---------|
| **Fork** | 内部不可调和差异，子群有独立资源 |
| **Split** | 规模超协调极限 |
| **Transform** | 身份改变但可行性保留 |
| **End** | 可行性丧失（Completion 或 Collapse） |

### 4.8 自适应循环（Holling Panarchy）

```
Exploitation（执行）→ Conservation（保持连贯）→ Release（危机/转折）→ Reorganization（重组/转型）→ 循环
```

在 Project 演化中完整再现——结构同构，非隐喻。

---

### 4.9 Reviewer Audit（Part 4）⚠️

**Audit 1：理论自我生成风险 → HIGH**

Part 4 开始从已有理论推导新理论，而非从现象提炼。Boundary Maintenance、Buffering、Self-organizing Recovery 等概念源于系统论/生物学框架的内在逻辑，而非 Project 现象的直接观察。

→ **警惕过度依赖生物学隐喻。** Project 不是 Organism。机制是结构同构，不是类比。

**Audit 2：Boundary 再次膨胀 → Accepted**

Boundary Maintenance 的实质是 Governance 操作（Code Review、Merge Policy、Contributor Guide）。Boundary 只是结果。如果继续叫 "Boundary Maintenance"，Boundary 会重新长成万能解释器。

→ **更名为 Boundary Regulation。** 强调它是维持边界的一类操作，不是边界本身。

**Audit 3：Buffering 过于生物学 → Accepted**

Project 中真正跨领域不变的并非 Buffer，而是 Redundancy（多个 Maintainer、多个 Mirror、多个 Reviewer）。Buffer 只是一种实现。

→ **提升为 Resilience Capacity。** Buffer、Redundancy、Slack、Grace Period 为其实现形式。

**Audit 4：Self-organizing Recovery 不普适 → Accepted**

NASA、军队、建筑项目的恢复靠中央规划，不靠自组织。Recovery 是真，Self-organizing 不是不变量。

→ **更名为 Reorganization。** 可中央完成也可分布完成。

**Audit 5：第二章本质上是 Dynamics 而非 Evolution**

Part 1-4 形成的结构（State → Drivers → Mechanisms → Coherence）描述的实际上是项目的**运动规律**，而非狭义的演化。但当前保留 "Evolution" 命名——等 6 个 Part 全部完成后，再判断是保留 Evolution 还是升级为 Project Dynamics。

---

### 4.10 Open Questions

1. **4 个连贯机制是否是真正不可约的？** 还是可进一步压缩？
2. **Boundary Regulation 与 Governance 的边界在哪里？** 第一章的 Boundary（Structural Condition）与这里的 Boundary Regulation（操作层）如何衔接？
3. **Reorganization 与 Part 3 的 Phase Transition 是什么关系？** Phase Transition 是否就是 Reorganization 的"临界面"？
4. **Fork/Split/Transform/End 的判别是否可操作化？** 能否在事前识别"必须 Fork"的信号？
5. **Adaptive Cycle 在 Project 中是否普遍成立？** 有无反例？

---

## Part 5：What Are the Possible Evolutionary Configurations? ⚠️ WORKING

> **状态：Working（非冻结）。** 审计后已修订：Persistence 提升为 Evolution Condition、Institution 替换为 Structural Stabilization、Event 与 Configuration 分离。

### 5.1 核心发现

> **所有演化结果都不是新增元素，而是同一本体论元素（4 原语 + Boundary + Pattern + Recognition）的不同稳定配置。** Evolution 不创造新本体——它只改变 Configuration。

### 5.2 Event vs Configuration 分离

Part 5 已发现 6 个候选结果，但在严格审计后发现它们实际混合了两层：

| 候选结果 | 实际层级 | 本质 |
|---------|---------|------|
| Persistence | **Evolution Condition** | 持续演化能力本身——不是终点，是"仍在演化中"的元状态 |
| Fork | **Event** | 一个 Project 分裂为多个的过渡事件 |
| Completion | **Event** | 从 Active 到 Closed 的过渡事件 |
| Collapse | **Event** | 从 Active 到 Dead 的过渡事件 |
| Transformation | **Event** | 从一种 Active Configuration 到另一种的过渡事件 |

**真正的稳定 Configuration（状态）是这些事件过后的"落脚点"：**

| Configuration | 定义 | 对应事件 |
|--------------|------|---------|
| **Active** | Project 正在演化中，4 原语全部活跃 | Persistence（是能力，不是状态） |
| **Closed** | Intention 实现，Activity 停止，Boundary 关闭 | Completion |
| **Dead** | 可行性丧失，4 原语退化，Boundary 消解 | Collapse |
| **New Active** | 身份改变后的新 Project | Transformation |
| **Multiple Active** | 一个 Project 分裂为多个独立 Project | Fork |
| **Structurally Stabilized** | 某些行为被 Rule Encoding 固化 | Institutionalization 的底层机制 |

### 5.3 5 个稳定 Configuration（修订后）

**Configuration 1：Active（活跃态）**

> Project 正常演化中。4 原语都处于活跃状态，Dynamics 关系自维持。这是默认状态——大多数 Project 在不被外力打断时自然处于 Active。

- 不是 Outcome，是 Evolution 正在进行的 Configuration。
- Chapter 1 的 Emergence 事件的结果 = 进入 Active Configuration。

**Configuration 2：Closed（关闭态）**

> Intention 实现，Activity 停止，Actor 解散，Boundary 关闭。Project 以"完成"的方式结束。

- Chapter 1 Completion 事件的结果。
- 不可逆——已完成的项目无法"未完成"。
- Identity 保留在记忆/记录中。

**Configuration 3：Dead（死亡态）**

> 可行性丧失——Actor 解散、Intention 丧失、Activity 停止、Boundary 消解。Project 以"崩溃"的方式终结。

- Chapter 1 Collapse 事件的结果。
- 最难恢复——资源/主体已失。
- 但可通过"复活"重新进入 Active（罕见）。

**Configuration 4：New Active（新活跃态）**

> Project 通过 Transformation 事件进入的新的 Active Configuration。Identity 改变但可行性保留。

- Chapter 1 Transformation 事件的结果。
- 与原来的 Active 的区别：新的 Intention、新的 Pattern、新的 Boundary——"同一个 Project"的判断可能已断裂。

**Configuration 5：Multiple Active（多重活跃态）**

> 一个 Project 通过 Fork 事件分裂为多个独立 Active Project。共享前身历史，但各自独立演化。

- 不是"结束"——是"分裂为更多 Active"。
- 每个子 Project 可能走向它自己的 Configuration（Closed, Dead, New Active...）。

### 5.4 Structural Stabilization（Rule Encoding）

> 某些 Project 行为被固化为规则，不再依赖于特定 Actor 的意图。这不是一个独立的 Configuration，而是**发生在任何 Configuration 上的固化过程**。

- 本质：Intention 从"某个 Actor 想要"变成"规则是这样写的"
- 可以在 Active 中发生（开源社区的 Code Review 规范）
- 可以在 Closed 后残留（IBM PC 标准在 IBM 退出后继续存在）
- **不建议用 "Institution" 命名**——Institution 是复合概念，混合了 Norm、Routine、Organization

### 5.5 Persistence 的重新定位

> **Persistence 不是 Outcome，不是 Configuration——它是 Evolution Condition（演化条件）。**

Persistence = Project 仍然在 Active 中，仍具有演化能力。Linux 今天 Active，明天可能 Fork，后天可能 Dead——Persistence 是"当前仍在演化中"的元描述，不是"到达了某个终点"。

它更像所有 Configuration 之外的**通用基底**：
```
Persistence（仍在演化中）
    ├── Active（正常演化）
    ├→ Fork → Multiple Active
    ├→ Transformation → New Active
    ├→ Completion → Closed
    └→ Collapse → Dead
```

### 5.6 Configuration 间的转换

```
                    ┌────── Active ──────┐
                    ↓        ↓           ↓
              Multiple     New         Closed
              Active      Active         ↓
                           ↓            Dead
                          Closed        ↑
                           ↓        (复活？罕见)
                          Dead
```

关键转换属性：
- **Active → Closed/Dead**：不可逆（事件已发生）
- **Active → New Active → Active**：可循环（可多次 Transformation）
- **Active → Multiple Active**：不可合并（两个 Project 本体论上为二）
- **Dead → Active**：理论上可（复活），实际上罕见

### 5.7 结构签名

| Configuration | Intention | Actor | Activity | Boundary | Identity |
|-------------|-----------|-------|----------|----------|---------|
| **Active** | 活跃、可演化 | 参与中 | 执行中 | 清晰 | "这是一个 Project" |
| **Closed** | 已实现 | 已解散 | 已停止 | 已关闭 | 保留在历史中 |
| **Dead** | 已丧失 | 已解散 | 已停止 | 已消解 | 消失 |
| **New Active** | 新意图 | 部分保留 | 重组 | 新边界 | 新身份 |
| **Multiple Active** | 多份、各自独立 | 分家 | 并行 | 多个 | 多个 |

### 5.8 对 Chapter 1 的修订

Chapter 1 有 4 个 Events：Emergence, Transformation, Completion, Collapse。Part 5 验证了这 4 个事件的完整性——**无需增加新事件**。Fork 是 Transformation 的一种（身份分裂型转化）。Persistence 是 Evolution Condition，不是事件。

但 Part 5 明确了 Events 的"落脚点"——每个事件指向一个 Configuration。这是 Chapter 1 未明示但隐含的结构：

```
Emergence     → Active Configuration
Transformation → New Active Configuration
Completion    → Closed Configuration
Collapse      → Dead Configuration
Fork          → Multiple Active Configuration
```

### 5.9 Configuration → Event → Evolution 三层分离

Evolution 不是单一事件，不是单一状态。它是 **Configuration 在时间中的连续演化轨迹（Trajectory）**。

```
Layer 1: Configuration（Project 在某一时刻的存在形态）
    Active / Closed / Dead / New Active / Multiple Active

Layer 2: Event（Configuration 之间的过渡）
    Emergence / Fork / Transformation / Completion / Collapse

Layer 3: Evolution（Configuration 序列构成的轨迹）
    Active → Fork → Multiple Active → Transformation → Active → Completion → Closed
```

> **Evolution = 一条由 Events 连接的 Configuration 序列。Configuration 只是演化在某一时刻的切面（snapshot），Event 是切面之间的跃迁，Evolution 是切面序列本身。**

**例子——Linux 的演化轨迹：**
```
Active（Linus 的个人项目）
    ↓ Fork
Multiple Active（各发行版并行）
    ↓ Transformation（社区化）
Active（Linux Kernel 社区项目，至今）
```

**例子——一个创业公司的轨迹：**
```
Active（初创）
    ↓ Transformation（Pivot）
New Active（新方向）
    ↓ Completion（被收购）
Closed
```

**例子——一座大教堂的轨迹：**
```
Active（开始建造）
    ↓（暂停—资金断裂）
Active（恢复建造）
    ↓ Completion
Closed（完工）
    ↓ Structural Stabilization（成为教区礼拜场所，规则固化）
（已不再是 Active Project——但固化的规则继续存在）
```

### 5.11 第二章层级结构（最终版）

```
Project Evolution
├── Part 1: State Space（7 个状态变量 — 什么在变）
├── Part 2: Drivers（2-4 个根本驱动 — 为什么变）
├── Part 3: Mechanisms（3 个传播机制 — 如何变）
├── Part 4: Coherence（4 个连贯机制 — 如何不变散）
└── Part 5: Configurations & Trajectory（5 个配置 + 3 层分离 — 变到哪里去）
```

> **每一层都不新增本体元素——只是同一套元素在不同维度上的表现。**

### 5.12 Open Questions

1. **Active → Dead 的精确阈值在哪里？** 何时从"濒死 Active"变为"已死 Dead"？
2. **复活（Dead → Active）的条件可操作化？** 记忆保留 + 新 Actor + 资源——但多大概率？
3. **Multiple Active 的子 Project 之间是"同一 Project 的不同版本"还是"不同 Project"？** Ship of Theseus 的 Fork 版本。
4. **Structural Stabilization 是否能发生在 Closed/Dead 状态？** IBM PC 标准在 IBM 退出后继续——固化可以不依赖原 Project 的 Active 状态。
5. **Active 是否是唯一的"正常"状态？** New Active 就是 Active——只是换了一个 Intention。是否需要区分 Active 和 New Active？

---

## Part 6：A Universal Theory of Project Evolution ⚠️ WORKING

> **状态：Working（非冻结）。** 审计后已修订：Axioms → Dimensions、v0.1 不扩展、核心命题确立。

### 6.1 核心命题

> **Project Evolution 是 Project 在约束条件下，通过持续变化、自我调节与结构重组，在状态空间中形成演化轨迹的过程。**

五个展开：
- **变化什么** — State Space（P1，7 状态变量）
- **为什么变化** — Drivers（P2，External + Internal）
- **如何变化** — Mechanisms（P3，Cascade × Feedback × Selection）
- **为什么没有瓦解** — Coherence（P4，4 机制）
- **最终形成什么** — Configurations（P5，5 配置 + 3 层分离）

前五个 Part 都是这一个命题的展开——不是 5 个独立理论，而是 1 个演化过程的 5 个分析维度。

### 6.2 解释链

```
State Space ──→ Drivers ──→ Mechanisms ──→ Coherence ──→ Configurations
   (什么在变)     (为什么变)     (如何传播)      (如何不散)      (变到哪去)
```

> Driver 不直接决定 Configuration——必须经过 Mechanism。Mechanism 也不直接决定 Outcome——还必须经过 Coherence。

### 6.3 四个不可还原维度

> **不是公理——是不可还原的分析维度（Irreducible Dimensions）。** 它们是演化理论必须触及的 4 个前提性视角。

| 维度 | 定义 | 如果缺失 |
|------|------|---------|
| **Existence（存在）** | Project 有结构、有边界、可被识别 | 无研究对象 |
| **Change（变化）** | Project 的状态随时间改变 | 无演化 |
| **Causation（因果）** | 状态变化有可识别的驱动 | 无 Driver、无解释链 |
| **Coherence（连贯）** | Project 在变化中保持核心连贯性 | 变化 = 瓦解 |

> 这四个维度不来自同一分析层级——Existence 是本体论的，Change 是过程的，Causation 是解释的，Coherence 是稳定性的。它们不是公理体系，是任何 Project 演化理论都必须正视的 4 个不可回避的面向。

### 6.4 元分类：Best Candidate, Not Final

> **受约束的动态系统（Constrained Dynamic System）是当前最兼容的元分类框架——但不宣称 Project IS a CDS。**

CDS 也能解释细胞、生态、经济、大脑——它太一般。Project 有 CDS 不具备的特殊性（意图性、意志性、社会建构性）。

### 6.5 v0.1 不扩展

> Coherence 和 Configurations 属于 **Evolution Theory**，不属于 **Ontology**。第一章告诉我们 Project 由什么组成，第二章告诉我们这些组成如何运动。两者不混层。

### 6.6 形式化示意

```
Evolution(π) = {S(t) | t ∈ [0, T]}
S(t+1) = f(S(t), H(t), D(t)) + ε(t)
其中 f = Cascade × Feedback × Selection
    D = External + Internal
连贯 = 4 机制    Configurations = 5 + Structural Stabilization
```

### 6.7 理论边界

**解释：** 涌现、演化、连贯、崩溃、转化、Fork、持续、间断平衡、适应性循环、路径依赖。
**不解释：** 为什么 Project 存在（Ch1）、预测特定 Configuration（概率而非确定）、什么是"好"Project（价值判断）、如何管理 Project（实践）。

### 6.8 Open Questions

1. **4 个维度是否可进一步压缩？** Change 和 Causation 是否无法相互还原？
2. **CDS 元分类是否太宽？** 是否需要为 Project 定制的更窄分类？
3. **预测力的边界？** 给定初始条件，对最终 Configuration 的预测精度上限是什么？

### 6.9 第二章完成状态

```
Project Evolution
├── P1 ✓  State Space      — 什么在变
├── P2 ✓  Drivers v0.2     — 为什么变
├── P3 ⚠️  Mechanisms       — 如何变
├── P4 ⚠️  Coherence        — 如何不散
├── P5 ⚠️  Configurations   — 变到哪去
└── P6 ⚠️  Universal Theory — 统一命题
```

> **核心命题：Project Evolution 是 Project 在约束条件下，通过持续变化、自我调节与结构重组，在状态空间中形成演化轨迹的过程。**

---

## 1. Definition（定义）
如何定义 Project 的"演化"和"成长"？演化的单位是什么？

## 2. Necessity（存在原因）
为什么 Project 需要演化？如果不演化会发生什么？

## 3. Essential Properties（本质属性）
Project 能够持续演化的必要条件是什么？哪些属性使演化成为可能？

## 4. Evolution（演化）
Project 如何成长？长期 Project 为什么能够持续？
- 规模增长路径
- 复杂度增长路径
- 生命周期各阶段的转折点

## 5. Existing Models（现有理论）
- 复杂适应系统理论
- 组织生命周期理论
- 软件熵与 Lehman's Laws
- 生物学隐喻（生长、代谢、死亡）

## 6. Practical Manifestation（现实体现）
- Linux Kernel：持续 30+ 年的 Project
- Wikipedia：开放式持续 Project
- 大型基建项目（英法海底隧道等）
- 失败演化的典型案例

## 7. Contradictions（矛盾）
- "Scope Creep"是演化的病态还是自然特征？
- 如何区分"健康的演化"与"失去控制的膨胀"？
- 为什么有些 Project 应该死亡却被强行维持？

## 8. AI Era Changes（AI改变了什么）
AI 是否改变了 Project 演化的速度和方向？

## 9. Implications（产品启示）
Workspace 如何支持 Project 的自然演化？
