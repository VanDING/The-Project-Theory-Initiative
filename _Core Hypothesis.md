# Core Hypothesis（核心假说）⏸️ 已归档

> **当前理论以 [Working Ontology v0.1](./_Working%20Ontology%20v0.1.md) 为准。** 本文档为假说演化档案，供追溯 Part 1-5 的理论建构过程。

---

## Hypothesis Statement

### 描述层（原假设，Part 1-2 形成）
> **Project 是一个在约束条件下，朝目标状态持续演化的过程。**

### 本体层（Part 3-4 精炼）
> **Project = Actor(s) + Intention + Activity + Constraint，在稳定关系中自维持地朝向目标演化。**

### ⏸️ 冻结层（Part 5.5 审计后输出为 Working Ontology v0.1）

> 见 [`_Working Ontology v0.1.md`](./_Working%20Ontology%20v0.1.md)

**审计后关键修订：**
- Identity 消除为独立概念 → Dynamics Continuity + Recognition
- Project Dynamics 降级 → "dynamically maintained pattern"（描述性用语）
- Boundary 独立为 Structural Condition（第三种本体类别）
- Change Condition 新增（Project 必须指向状态改变）
- Intention 标记为 Tentative（可能需拆分为 Direction + Commitment）

---

## Core Model

```
                     Feedback
                        ↑
                        │
    Current State ──→ Change ──→ Desired State
                        │
                   Constraint
```


### 五个要素

| 要素 | 定义 | 说明 |
|------|------|------|
| **Current State** | 系统的当前状态 | 起点。可测量，可描述。 |
| **Desired State** | 期望到达的目标状态 | 可固定（一次性的）或可移动（持续的）。 |
| **Change** | 从 Current 到 Desired 的转换 | 工作的实质。速度、方向、可逆性因领域而异。 |
| **Constraint** | 限制 Change 路径的条件 | 时间、成本、资源、规则、物理法则、社会规范等。 |
| **Feedback** | 测量偏差并调整 Change 的环路 | 使演化不脱离目标方向。可以是人的判断，也可以是自动机制。 |

### 三个衍生概念

| 概念 | 来源 | 定义 |
|------|------|------|
| **Boundary** | 从 Constraint 衍生 | 定义"这个 Project 管什么，不管什么"。是 Project 在 State 空间中的域。 |
| **Purpose** | 从 Desired State 衍生 | 定义"为什么要到达那里"。是方向性本身。 |
| **Identity** | 从环本身衍生 | 定义"这个环是什么"——即使环上的参数都在变，Identity 保持它是同一个 Project。 |

---

## What This Model Claims

1. Project 的本体不是 Task、Timeline、Deliverable 中的任何一个
2. Task 是 Change 的一种组织方式——并非本体
3. Timeline 是 Constraint 在时间轴上的特例——并非本体
4. Deliverable 是 Desired State 的检查点——并非本体
5. **Project 的本体是五要素构成的演化环**

---

## What This Model Explains

- **一次性项目（建筑、制造）：** Desired State 固定，Evolution 有收敛点 → 经典项目管理适用。
- **持续性项目（Linux、Wikipedia）：** Desired State 移动，Evolution 持续 → Temporality 不再是经验特征，但 Boundary 和 Identity 仍存在。
- **运营（Operations）：** Current State ≈ Desired State，Change 速率趋近零 → 是环仍在转的极限情况。这解释了为什么 Project vs Operations 的边界总是模糊。
- **目标漂移：** Desired State 本身是演化变量 → 指向 Identity 的关键性——当 Desired State 改变时，什么保持了"同一个项目"的同一性？

---

## Open Questions（待验证）

1. **Identity 的承载：** 当 State、Desired、Constraint 都可以变，什么维持 Identity？是名称？是社区？是文件（README、Charter）？
2. **最小必要条件：** 五个要素中去掉哪一个，环就断了？Feedback 可以内隐吗（如单人项目）？Constraint 可以完全不存在吗？
3. **层级嵌套：** Project 的环如何嵌套在更大系统的环中？子 Project 的 Desired State 是父 Project 的 Change 吗？
4. **环的终止：** 什么条件下这个环会停止运转？完成了 Desired State？Desired State 被放弃？Identity 消亡？
5. **多主体：** 当多个 Agent（人的、AI 的）同时站在环的不同位置上，谁测量？谁干预？谁拥有环？

---

## Candidate Invariants（候选不变量）

| 候选 | 来源 | 待验证的问题 |
|------|------|-----------|
| **Record（记录）** | Part 2 历史研究 | 是否是 Project 持续存在的必要条件？还是仅大型 Project 需要？ |
| **Boundary（边界）** | Part 3 审计、Part 5 强化 | 是否独立承担 Identity 维持功能？Part 5 新疑：Boundary 可能是 **Structural Constraint**（Dynamics 成立的条件）——第三种本体类型，不是 Primitive 也不是 Emergent |
| **Stability（稳定性）** | Part 4 涌现研究 | 是否是新核心概念——Project 可能不是 Object 而是 Stable Configuration？多长时间、多强的耦合算"稳定"？ |
| **Identity Gradient** | Part 4 审计 | Identity 不是 Boolean，是连续变量。从弱到强的梯度如何描述？ |
| **Primitive Coupling** | Part 4 审计 | 区分 Project 与 Organization 的真变量可能不是 Strength 而是 Coupling（原语间耦合度） |
| **Scale / Threshold**（新增） | Part 5 审计 | Session 也有 Dynamics，为什么不是 Project？Dynamics 有持续性阈值——当前理论无法解释 |

## 元方法论

| 维度 | 定义 |
|------|------|
| **Existence Test** | 移除 X，Project 是否还存在？ |
| **Identity Test**（Part 3 新增） | 移除 X，Project Identity 是否仍然持续？ |
| **Recognition Layers**（Part 4 新增） | Physical Emergence → Relational Stabilization → Social Recognition —— 区分"本体存在"与"被识别" |

---

## Pressure Test Plan（压力测试计划）

| 章节 | 测试内容 |
|------|---------|
| **Project Ontology** | **✅ 完成。Part 5.5 Audit 通过。Working Ontology v0.1 输出。** 理论已从"Project 是什么"转向"Project 如何运作"。核心待解决：Dynamics 分解、Intention 拆分、Boundary 形式化、Change Condition、Scale/Threshold、可证伪性收紧。 |
| **Project Evolution** | 这个环如何放大？如何不崩塌？Intention 如何在演化中保持 Identity？Record 与 Boundary 是否是演化持续的必要条件？Stability 如何跨越时间？ |
| **Project Evolution** | 这个环如何放大？如何不崩塌？Intention 如何在演化中保持 Identity？Record 与 Boundary 是否是演化持续的必要条件？ |
| **Project Evolution** | 这个环如何放大？如何不崩塌？环的 Identity 如何跨越时间保持？Record 是否是演化持续的必要条件？ |
| **Project Governance** | 谁站在环上？治理是 Feedback 环路的制度化吗？Decision 是 Desired State 的设定吗？ |
| **Project Models** | Linear/Notion/Git/Obsidian/Figma 各自在这个环上强调了哪些节点？忽略了哪些？它们如何处理 Record？ |
| **AI Project** | Agent 进入环后，Current State 的测量、Change 的执行、Feedback 的产生——哪些节点发生变化？ |
| **Workspace** | Workspace 是否就是这个环的承载空间？还是它更接近 Persistent Record？ |
