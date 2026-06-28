# Project Theory v1.0 — Publication Architecture

> **原则：** 有且只有一个 Canonical Specification。所有其他产物都是这个规范的投影。任何出版物不得引入规范中不存在的理论内容。
>
> **理论已固定。** 不再重开本体论研究、不再重新设计理论、不再发明新原语。已关闭的问题仅在标注"未来研究方向"时提及。

---

## 1. Canonical Specification（规范）

### 定位

**单一真理源。** `_Project Theory v1.0.md`（已存在）是所有其他产物的根。任何理论声明如果在规范中不存在，就不存在。

### 结构

规范应保持当前的 RFC 风格：

```
1. Canonical Vocabulary（规范词汇表）
2. Core Axioms（5 条公理）
3. Theorems（15 条定理，按章组织）
4. Chapter Architecture（依赖图）
5. Boundary Conditions（理论边界）
6. Failure Conditions（证伪条件）
7. Open Questions（6 个保留问题）
8. Version History
9. Closing Statement
```

### 版本规则

```
v1.0   — 当前稳定版（Minor Revision Recommended）
v1.1   — 精化版（解决 Validation Report 中 MEDIUM 级别的 4 个缺陷，不改变实质性 claim）
v1.x   — 小修订（措辞、分类、边界澄清）
v2.0   — 需要外部实证反馈；或发现需修改公理的证伪证据
```

**版本铁律：** 任何版本号变更必须附带 `_Validation Report` 中标注的缺陷的解决记录。不允许随意推进版本。

---

## 2. Academic Paper（学术论文）

### 定位

将 15 条定理压缩为一篇可提交的学术论文。论文不追求完整——追求**可发表的核心论点**。

### 建议结构

```
Title: "Project Theory: A Domain-Independent Ontology of Temporary Organizations"

Abstract: 6 句话。Project 是什么 → 演化 → 治理 → 表征 → AI → 结论。

1. Introduction
   — 现有理论（PMBOK、系统论、控制论）的不足
   — Project Theory 的六个命题

2. Project Ontology（Ch1 压缩为 2 页）
   — 4 Primitives + Boundary + Pattern + Recognition
   — Activity Primacy
   — Identity = Pattern Continuity

3. Project Evolution（Ch2 压缩为 2 页）
   — State Space → Drivers → Mechanisms → Coherence → Configurations
   — Punctuated Equilibrium + V-S-R

4. Project Governance（Ch3 压缩为 2 页）
   — Regulatory Cycle（Sense→Judge→Act）
   — 5 Governability Conditions
   — PM ≠ Project Theory

5. Empirical Validation（Ch4-6 压缩为 2 页）
   — Five-product analysis (Ch4)
   — AI stress-test (Ch5)
   — Workspace derivation (Ch6)

6. Discussion
   — Comparison to existing theories
   — Boundaries and limitations
   — Future research directions

7. References
```

### 论文核心叙事

> 不是"我们发明了一个新的 PM 方法"——是"Project 有一个独立于任何管理方法的跨域本体论结构。我们找到了它，并在 5 个产品 + AI 压力测试中验证了它。"

### 建议投稿目标

- Organization Science
- Academy of Management Review
- MIS Quarterly
- （或更理论的）Philosophy of Management / Systems Research and Behavioral Science

---

## 3. Book（书籍）

### 定位

为"想理解 Project 而不只是管理 Project"的读者写的书。**不是教材——是理论书。** 目标受众：技术领导者、研究者、系统架构师、AI 时代重新思考组织的人。

### 叙事结构

不按六章线性排列。——按认知递进：

```
Part I — The Problem
  Ch 1: Why We Need a Theory of Projects
  Ch 2: What Every Tool Gets Wrong

Part II — The Ontology
  Ch 3: What a Project Is
  Ch 4: The Four Primitives
  Ch 5: Identity, Boundary, Recognition

Part III — The Dynamics
  Ch 6: How Projects Evolve
  Ch 7: Why Projects Don't Fall Apart
  Ch 8: Where Projects End Up

Part IV — The Governance
  Ch 9: Why Projects Need Governance
  Ch 10: The Sense-Judge-Act Cycle
  Ch 11: When Governance Succeeds and Fails

Part V — The Test
  Ch 12: What Five Products Reveal About Projects
  Ch 13: Can AI Break Project Theory?
  Ch 14: What a Workspace Must Become

Part VI — The Implications
  Ch 15: Separating Project Theory from Project Management
  Ch 16: Designing for Projects, Not for Humans
  Epilogue: Every Workspace Is a Consequence of Project Theory
```

### 书籍独有的内容

- **每章开头的场景描写** — 一个具体的 Project 场景作为概念的入口（"1970 年，阿波罗 13 号的氧气罐爆炸了…"）
- **章节间的"桥段"** — 解释为什么从这一章过渡到下一章
- **"What This Means for You"** — 每章末尾的实践推论
- **案例研究** — Linux、Wikipedia、大教堂、阿波罗、创业公司——作为概念的具体化
- **保留讨论语气，消去学术生硬。理论内容来自规范——叙事方式属于书。**

---

## 4. Website（网站）

### 定位

在线知识体系——不是博客，不是文档，是**理论的交互式阅读界面**。

### 信息架构

```
projecttheory.org
├── /                           # 入口：全书一句话 + 六章导航
├── /ontology                   # Ch1: 本体论
│   ├── /primitives             # Actor, Intention, Activity, Constraint
│   ├── /boundary
│   ├── /pattern
│   └── /recognition
├── /evolution                  # Ch2: 演化论
│   ├── /state-space
│   ├── /drivers
│   ├── /mechanisms
│   ├── /coherence
│   └── /configurations
├── /governance                 # Ch3: 治理论
│   ├── /regulatory-cycle
│   ├── /governability
│   └── /evolution
├── /representation             # Ch4: 表征论
│   ├── /t-a-k-e-m
│   └── /products               # Git, Linear, Notion, Figma, Obsidian 交互式对比
├── /ai                         # Ch5: AI
│   ├── /stress-test
│   └── /what-breaks
├── /workspace                  # Ch6: Workspace
│   ├── /conditions
│   └── /responsibilities
├── /spec                       # 规范版本（面向研究者）
├── /validate                   # 交互式验证——"你的 Project 符合这个理论吗？"
├── /glossary                   # 规范词汇表
└── /version                    # 版本历史
```

### 网站独有的交互内容

- **交互式 T-A-K-E-M 空间** — 读者拖动滑块可以看到五个产品的哲学立场
- **"你的 Project 在哪个 Configuration？"** — 交互式诊断工具
- **规范词汇表的超链接覆盖** — 每个术语在首次出现时可点击，跳转到定义
- **依赖图的可视化** — Ch1→Ch6 的推导链作为交互式 SVG

### 网站与规范的关系

- 规范 = `projecttheory.org/spec`（纯文本，面向研究者）
- 网站其余部分 = `projecttheory.org/*`（教育/交互层，面向公众）
- 任何页面的任何理论声明必须链接回规范的对应行

---

## 5. Reference Implementation（参考实现）

### 定位

一个**最小 Workspace**——体现 Ch6 的 5 个不可还原条件。不是产品，是**理论的活体证明**。

### 核心约束

| 条件 | 实现方式 |
|------|---------|
| Enable Change | 所有内容可编辑 |
| Preserve Boundary | 明确 Project 的 scope / membership |
| Preserve Persistence | 不可变的历史记录（Git 式 commit） |
| Represent Activity | Activity 是核心实体（Issue / Task / Event） |
| Provide Criterion | 每个 Judge 操作须关联一个可引用的 Criterion（Goal / Rule / Policy） |

### 参考实现不应包含

- ❌ Kanban 板
- ❌ 日历视图
- ❌ 通知系统
- ❌ 实时协作
- ❌ 权限系统

这些是实现选择，不是理论必然。参考实现不应包含任何 Ch6 §5 未要求的工程特征。

### 参考实现的用途

- **理论证明** — "看，5 个条件确实足够支持一个 Project"
- **教育工具** — 学生可以通过使用来理解理论
- **标准测试** — 任何声称"Project Theory compliant"的产品必须能够映射到这 5 个条件

### 参考实现的命名建议

**"Minerva"** — 罗马智慧女神，与"Project"（向前投射）形成概念对偶。

---

## 6. Course（课程）

### 定位

基于 Project Theory 的 8 周课程。目标：**让学生能够用理论分析任何 Project 系统（工具、组织、方法），而非教他们如何使用特定工具。**

### 课程结构

```
Week 1 — What Is a Project?
  Ch1 核心：7 元素，4 Primitives

Week 2 — How Projects Evolve
  Ch2 核心：State → Drivers → Mechanisms → Configurations

Week 3 — Why Projects Need Governance
  Ch3 核心：Regulatory Cycle, 5 Conditions

Week 4 — How Products Understand Projects
  Ch4 核心：T-A-K-E-M 分析 Git / Linear / Notion

Week 5 — Midterm: Analyze a Product
  学生选择一个产品，用 Ch1-4 框架分析它

Week 6 — Can AI Break Project Theory?
  Ch5 核心：Stress-test, What Breaks, PM ≠ PT

Week 7 — What a Workspace Must Be
  Ch6 核心：5 Conditions, 4 Responsibilities

Week 8 — Final: Design a Workspace
  学生设计一个满足 5 个条件的 Workspace 原型
```

### 课程原则

- **不教工具。教理论。**
- **每节课有一个"历史 Project"作为入口**（金字塔、阿波罗、Linux、维基百科）
- **所有作业 = 应用理论分析现有系统**，不创造新理论

---

## 7. Research Program（研究计划）

### 定位

将 Validation Report 中的开放问题和剩余缺陷转化为可执行的未来研究方向。**不修改 v1.0——但规划 v1.1 和 v2.0 的路径。**

### v1.1（Minor Revision — 12 个月内）

**目标：** 解决 Validation Report 中的 MEDIUM 级别缺陷。

| 任务 | 类型 |
|------|------|
| "dynamically maintained" 的操作化定义 | 定义精化 |
| Pattern = Emergent Property；Recognition = Observer-Dependent Property 的重新分类 | 分类修正 |
| 自指 Project 的边界说明 | 边界澄清 |
| T1.3 和 T2.3 降级为推论 | 结构精化 |
| Constraint 和 Recognition 标记为"非必要原生概念" | 标注 |

### v1.2（Empirical — 24 个月内）

**目标：** 获得独立的外部实证验证。

| 任务 | 方法 |
|------|------|
| 5 个 Workspace 条件的充分性检验 | 构建 Minerva 参考实现，在真实 Project 中使用 |
| 81% PM 法则崩塌的实证测量 | 对 100+ PM 实践进行 AI 压力测试，统计存活率 |
| 跨域映射的严格性检验 | 在 3+ 非软件域（建筑、科研、军事）中进行案例研究 |
| Ch5 的预测验证 | AI-native Project 的实际行为是否遵循 Ch5 的预测 |

### v2.0（Major — 36+ 个月）

**触发条件：** 外部实证反馈累积到需要修改公理的程度。

**可能的 v2.0 方向：**

- 形式化：将公理和定理转化为范畴论或类型论的形式化表达
- 模拟：构建 Project 演化的 agent-based 模型，验证 Ch2 的动力学
- 数学化：将 State Equation 转化为可计算的偏微分方程或 Markov 过程
- 跨文化：测试非西方 Project 传统（中国的长城、日本的寺院建造、伊斯兰的科学传统）是否在理论内
- 新原语？仅在实证要求且经 Ch4 Iron Law 验证时才考虑

### 永远开放的研究问题

| 问题 | 来源 |
|------|------|
| Felt Intention 的必要性 | Ch5 §1 |
| Intention 是否拆分为 Direction + Commitment | Ch1 §3 审计 |
| Criterion vs 更广义的 Evaluation Frame | Ch6 §4 审计 |
| Boundary 的本体论/操作层区分 | Ch1 vs Ch2 |
| Governance Artifacts 的归属 | Ch3 §6 |
| 自指 Project 的建模 | 本 Validation §3 |

---

## 8. API / Schema（数据规范）

### 定位

如果 Project Theory 是一个理论，那么能操作 Project Theory 概念的 API 和 Schema 就是对理论的工程实现接口。**这不是产品——是互操作性标准。**

### 核心实体（从 Ch1 七元素映射）

```
Project {
  id: URI
  actors: [Actor]
  intention: Intention
  activities: [Activity]
  constraints: [Constraint]
  boundary: Boundary
  pattern: Pattern
  recognition: Recognition
}

Actor {
  id: URI
  role: Role
  statedIntention: Intention?
}

Activity {
  id: URI
  type: ActivityType
  actor: Actor
  timestamp: DateTime
  state: State
}

Intention {
  id: URI
  stated: Statement
  criterion: Criterion?
}

Constraint {
  id: URI
  type: ConstraintType  // budget, deadline, regulation...
  value: Value
}

Boundary {
  id: URI
  inclusions: [URI]
  exclusions: [URI]
}

Pattern {
  id: URI
  relations: [Relation]
  emergent: Boolean  // designed or emerged
}

Recognition {
  id: URI
  observer: Actor
  judgment: "is-a-project" | "is-not-a-project"
  timestamp: DateTime
}
```

### 演化事件（从 Ch2 映射）

```
EvolutionEvent {
  id: URI
  project: Project
  type: EventType  // emergence, transformation, completion, collapse, fork
  fromConfiguration: Configuration
  toConfiguration: Configuration
  timestamp: DateTime
  driver: DriverType?
}
```

### 治理操作（从 Ch3 映射）

```
GovernanceAction {
  id: URI
  project: Project
  phase: "sense" | "judge" | "act"
  operation: "set" | "remove"
  target: URI  // the ontological element being modified
  criterion: Criterion?  // for Judge phase
  actor: Actor
  timestamp: DateTime
}
```

### 设计原则

- 每个实体映射到规范中的一个概念
- 不引入规范中不存在的字段
- Schema 是理论的工程投影 —— 不创造理论
- Schema 是互操作性标准 —— 不依赖特定产品

---

## 9. 产物关系总图

```
                 _Project Theory v1.0.md（规范）
                 （单一真理源）
                      │
        ┌─────────────┼─────────────┬─────────────┬─────────────┐
        ↓             ↓             ↓             ↓             ↓
   Academic        Book         Website       Reference      API/Schema
   Paper           (12-14      (交互式        Implementation  (互操作性
   (8-10 页，      章，15-     知识体系)      (Minerva)       标准)
    可发表)        20 万字)                    (5 条件活体
                                              证明)
        │             │             │             │             │
        └─────────────┴─────────────┴─────────────┴─────────────┘
                                    │
                              Course（8 周）
                          （理论教育，非工具培训）
                                    │
                          Research Program
                    （v1.1 → v1.2 → v2.0）
```

### 衍生规则

- **规范**是唯一真理源
- **论文** = 规范中最核心的 8 页
- **书** = 规范 + 叙事 + 案例
- **网站** = 规范 + 交互 + 教育
- **参考实现** = 规范中 Ch6 的 5 个条件的最小工程实现
- **Schema** = 规范中所有实体的数据映射
- **课程** = 规范的教育性重组
- **研究计划** = 规范的未来路径（不修改当前规范）

**任何产物不得引入规范中不存在的理论声明。**

---

## 10. 命名体系

### 理论名称

**Project Theory** — 永远不叫 "Project Management Theory"。PM 是它的子集（Human Project Implementation Theory）。

### 核心概念的大小写

```
规范术语永远保持 Capitalized：
  Actor, Intention, Activity, Constraint
  Boundary, Pattern, Recognition
  State Space, Driver, Mechanism, Coherence, Configuration
  Sense, Judge, Act, Regulatory Cycle, Regulatory Capacity
  Criterion, Set, Remove
  T-A-K-E-M Space
  Implementation Substrate, Human Cognitive Threshold
  Workspace, Persistence

废弃别名永远不 Capitalize：
  history, retention, memory
  evaluation reference, standard, reference point
  governance cycle, governance capacity
```

### 版本号语义

```
v1.0     — 初始稳定规范
v1.x     — 小修订（措辞、分类、边界）
v2.0     — 需要修改公理或定理的证伪证据
vMajor.  — 公理变更
  Minor  — 定义精化、定理调整
    Patch — 错误修正、措辞
```

---

## 最终架构声明

> **Project Theory v1.0 exists in exactly one canonical form — the Specification. Every other artifact is a projection. The Specification is the root of a derivational tree that produces papers, books, websites, implementations, courses, and future research — all from one coherent theoretical source, without divergence.**
>
> **The architecture is designed so that the theory can survive its authors: anyone who reads the Specification can regenerate every derivative artifact. The theory is not defined by its publications. The publications are defined by the theory.**
