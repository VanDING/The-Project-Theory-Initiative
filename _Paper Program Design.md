# Project Theory v1.0 — Paper Program Design

> **目的：** 设计学术出版体系——不写论文本身。
>
> **规范源：** [_Project Theory v1.0 Canonical.md](./_Project%20Theory%20v1.0%20Canonical.md) — 所有理论权威唯一来源。
>
> **原则：** 每篇论文都是 Canonical 的投影。论文不引入新本体论、原语、公理或定理。理论修改只能通过 Canonical 版本更新。

---

## Part 1 — Publication Philosophy

### 1.1 为什么是多篇论文，不是一篇？

Canonical Specification 包含 26 个定义、5 个公理、18 个定理、5 个必要条件。一篇论文无法承载——压缩会失去精度。多篇论文允许每篇深入一个理论领域，同时通过依赖 DAG 保持整体连贯。

### 1.2 为什么是"投影"而非"摘要"？

论文不是规范的简化版——是从规范的特定角度投射出的独立论证。每篇论文：
- 选择 Canonical 的一个子集作为核心
- 构建自己的叙事弧线
- 有自己的文献对话
- 有自己的贡献声明

但：
- 所有声明追溯到 Canonical
- 不引入 Canonical 中没有的理论内容

### 1.3 Canonical 是唯一规范源

论文是探索性的、解释性的、说服性的。它们服务于学术社区的接受。但 Canonical 是真理——论文不改变真理。如果论文的论证发现理论矛盾，矛盾必须反馈到 Canonical 的版本更新中，而非在论文中"修正"。

### 1.4 出版与建构的分离

研究阶段（Ch1-6）建立理论。出版阶段（本文）投影理论。这两个阶段有不同的成功标准：研究的成功 = 理论的生存能力。出版的成功 = 学术社区的接受。

---

## Part 2 — Publication Dependency Graph

```
Paper 1: Project Ontology
    ├────────────┬────────────┐
    ↓            ↓            ↓
Paper 2:     Paper 3:     (Paper 1 is prerequisite to all)
Evolution    Governance
    │            │
    └─────┬──────┘
          ↓
    Paper 4: Representation & Empirical Validation
          │
          ↓
    Paper 5: AI, Implementation & Workspace
```

**依赖逻辑：**

- Paper 1 是基础——所有后续论文依赖本体论定义
- Paper 2 和 Paper 3 可并行开发（都只依赖 Paper 1）
- Paper 4 需要 Paper 1-3 的理论基础，然后添加 Ch4 的实证验证
- Paper 5 需要全部理论（Paper 1-4）+ Ch5-6 的前瞻性内容

**无循环依赖。**

---

## Part 3 — Contribution Allocation

### 原则

- 每个 Canonical 贡献有且仅有一个"首次发表"的论文
- 后续论文可引用但不重新定义
- 定理不跨论文重复"首次发表"

### 分配表

| Canonical Element | Primary Paper | Role in Paper |
|------------------|---------------|---------------|
| Definition 1–8（本体论七元素） | Paper 1 | 核心定义 |
| Theorem 1–3（存在/身份/Activity 优先性） | Paper 1 | 核心定理 |
| Axiom 1–4（存在/变化/因果/连贯） | Paper 1 | 核心公理 |
| Definition 9–14（演化概念） | Paper 2 | 核心定义 |
| Theorem 4–7（状态演化/配置/P.E./对偶性） | Paper 2 | 核心定理 |
| Definition 15–21（治理概念） | Paper 3 | 核心定义 |
| Theorem 8–11（治理循环/失败/Set-Remove/同构） | Paper 3 | 核心定理 |
| Axiom 5（可治理性） | Paper 3 | 核心公理 |
| Definition 22–23（表征空间/投影原则） | Paper 4 | 核心定义 |
| Principle 1（表征铁律） | Paper 4 | 核心原则 |
| Ch4 五产品实证 | Paper 4 | 验证证据 |
| Definition 24–25（实施基底层/人类认知阈值） | Paper 5 | 核心定义 |
| Theorem 12–15（AI 存活/无新种类/实施变化/PM 身份） | Paper 5 | 核心定理 |
| Definition 26, NC 1–5, Theorem 16–18（Workspace） | Paper 5 | 规范与定理 |

---

## Part 4 — Individual Paper Definitions

### Paper 1 — Project Ontology

| 维度 | 内容 |
|------|------|
| **标题** | "What Is a Project? A Domain-Independent Ontology of Temporary Organizations" |
| **核心问题** | Project 在本体论上是什么——独立于任何管理方法或行业？ |
| **学术空白** | PMBOK 定义 Project 以操作为目标（"临时性努力"）——缺乏跨域本体论。系统论/控制论提供框架但对 Project 不够具体。需要：一个可证伪的、跨域的 Project 本体论。 |
| **主要贡献** | Project 的七元素本体论结构。Activity Primacy 定理。Identity = Pattern Continuity 定理。 |
| **Canonical 引用** | D1–8, T1–3, A1–4 |
| **目标受众** | 组织理论、管理科学、系统论 |
| **预估长度** | 8–10 页（期刊格式） |
| **先行论文** | 无（基础论文） |
| **开启的后续论文** | Paper 2, 3, 4, 5 |

---

### Paper 2 — Project Evolution

| 维度 | 内容 |
|------|------|
| **标题** | "How Projects Evolve: A State-Space Theory of Project Dynamics" |
| **核心问题** | Project 如何随时间变化？变化的机制、模式与终态是什么？ |
| **学术空白** | 现有演化理论（Lehman's Laws, 组织生命周期）是领域特定的。需要：一个跨域的 Project 演化框架。 |
| **主要贡献** | 七变量状态空间。Driver-Mechanism-Coherence-Configuration 五层框架。State Evolution 方程。Punctuated Equilibrium 定理。Coherence-Propagation 对偶性。 |
| **Canonical 引用** | D9–14, T4–7 |
| **目标受众** | 软件演化、组织理论、复杂系统 |
| **预估长度** | 10–12 页 |
| **先行论文** | Paper 1 |
| **开启的后续论文** | Paper 4, 5 |

---

### Paper 3 — Project Governance

| 维度 | 内容 |
|------|------|
| **标题** | "Governing Projects: A Regulatory Theory of Project Governance" |
| **核心问题** | Project 的治理如何运作——不是如何管理、不是如何控制，而是如何调节？ |
| **学术空白** | 治理文献（Ostrom, Williamson, Beer）提供一般原则但对 Project 不够具体。PM 文献混淆管理、控制与治理。需要：一个区分治理与管理、适用于人类和 AI Actor 的 Project 治理理论。 |
| **主要贡献** | Sense→Judge→Act 治理循环。五个可治理性条件。Set/Remove 操作完全性。治理与演化的同构（Ch2-Ch3 镜像）。治理 ≠ 管理（治理调节规则，管理执行决策）。 |
| **Canonical 引用** | D15–21, T8–11, A5 |
| **目标受众** | 治理研究、组织理论、控制论 |
| **预估长度** | 10–12 页 |
| **先行论文** | Paper 1 |
| **开启的后续论文** | Paper 4, 5 |

---

### Paper 4 — Representation & Empirical Validation

| 维度 | 内容 |
|------|------|
| **标题** | "How Products Represent Projects: A Five-Dimensional Space of Project Representation" |
| **核心问题** | 现有产品如何理解 Project？它们的哲学选择揭示了 Project 的哪些不可还原维度？理论面对产品经验时的存活情况如何？ |
| **学术空白** | 产品分析通常基于用户研究或商业比较——缺乏理论驱动的、跨产品的本体论分析。 |
| **主要贡献** | T-A-K-E-M 五维表征空间。Projection Principle（每个产品选择特定维度）。五产品（Git, Linear, Notion, Figma, Obsidian）的结构化分析。表征铁律（产品不能创造理论）。20 个跨产品不变原则。理论面对产品时的验证/挑战记录。 |
| **Canonical 引用** | D22–23, P1 |
| **目标受众** | HCI、CSCW、软件工程、设计研究 |
| **预估长度** | 12–14 页 |
| **先行论文** | Paper 1, 2, 3 |
| **开启的后续论文** | Paper 5 |

---

### Paper 5 — AI, Implementation & Workspace

| 维度 | 内容 |
|------|------|
| **标题** | "Project Theory Under AI: Ontology, Implementation, and the Workspace" |
| **核心问题** | AI 是否改变 Project 的本体论？如果理论存活，它对实施和 Workspace 意味着什么？ |
| **学术空白** | AI 与项目管理的文献主要关注"AI 工具如何改善 PM"——缺乏对"AI 是否改变 Project 本身"的本体论检验。 |
| **主要贡献** | 本体论在 AI 下存活（Theorem 12）。PM ≠ Project Theory——PM 是人类实施理论（Theorem 15）。AI 改变实施基底层而非本体论（Theorem 14）。Workspace 的五个不可还原必要条件。实施变化五层次：协作基底层、时间模型、身份模型、记忆模型、问责模型。 |
| **Canonical 引用** | D24–26, T12–18, NC1–5 |
| **目标受众** | AI 研究、HCI、软件工程（AI-native 工具）、组织理论 |
| **预估长度** | 12–14 页 |
| **先行论文** | Paper 1, 2, 3, 4 |
| **开启的后续论文** | 无（此论文之后 → 书籍/实证验证） |

---

## Part 5 — Canonical Mapping

### 5.1 Definition → Paper 映射

| Canonical | Paper | Section |
|-----------|-------|---------|
| D1–8（本体论） | P1 | §2–3 |
| D9–14（演化） | P2 | §2–3 |
| D15–21（治理） | P3 | §2–3 |
| D22–23（表征） | P4 | §2–3 |
| D24–25（实施） | P5 | §2 |
| D26（Workspace） | P5 | §5 |

### 5.2 Theorem → Paper 映射

| Canonical | Paper |
|-----------|-------|
| T1–3 | P1 |
| T4–7 | P2 |
| T8–11 | P3 |
| T12–15 | P5 §3–4 |
| T16–18 | P5 §5–6 |

### 5.3 Necessary Condition → Paper 映射

| Canonical | Paper |
|-----------|-------|
| NC1–5 | P5 §5 |

### 5.4 覆盖完整性

- 26/26 定义 → 有论文归属 ✅
- 18/18 定理 → 有论文归属 ✅
- 5/5 必要条件 → 有论文归属 ✅
- 5/5 公理 → 有论文归属（A1–4 → P1, A5 → P3）✅
- 1/1 原则 → 有论文归属（P1 → P4）✅

---

## Part 6 — Novelty Preservation

### 6.1 Paper 1 揭示什么

- Project 的七元素本体论结构
- Activity Primacy 定理
- Identity = Pattern Continuity 定理
- 区分 Project 与其他组织形式的标准

### 6.2 Paper 1 有意延后什么

- Project 如何演化（→ P2）
- Project 如何被治理（→ P3）
- 产品如何理解 Project（→ P4）
- AI 的影响（→ P5）
- Workspace 的条件（→ P5）

### 6.3 为什么 Paper 1 不应耗尽理论

Paper 1 建立"Project 是什么"。如果它同时回答"Project 如何变化"和"Project 如何被治理"，它会变成 PMBOK 式的概括——每部分只有一段深度的总结。

分开后，每篇论文可以：
- 与自己的文献领域对话（P2 与软件演化，P3 与治理理论，P4 与 HCI）
- 建立独立的学术贡献——这对 tenure/引用至关重要
- 由领域专家评审——增加接受概率

---

## Part 7 — Writing Constraints

### 7.1 论文可以做什么

- ✅ 解释 Canonical 中的定义、定理和必要条件
- ✅ 从 Canonical 推导 corollaries
- ✅ 与现有理论比较
- ✅ 提供案例和示例（从 Appendix A-B 中选取）
- ✅ 讨论实践意义
- ✅ 提出未来研究方向

### 7.2 论文不能做什么

- ❌ 重定义 Canonical 中的已有概念
- ❌ 添加新的原语、公理或定理
- ❌ 修改必要条件
- ❌ 引入未在 Canonical 中验证的新理论声明
- ❌ 将论文的内容作为规范——规范始终是 Canonical

### 7.3 如果论文发现理论矛盾

矛盾 → 记录在论文的 Discussion/Future Work 中 → 反馈到下一个 Canonical 版本更新流程。论文本身不"修正"理论。

---

## Part 8 — Citation Strategy

### 8.1 内部引用

| 规则 | 说明 |
|------|------|
| 论文间的依赖 | "As established in [Paper 1]..." |
| Canonical 引用 | 所有论文引用 `Project Theory v1.0 Canonical Specification` |
| 不引用研究章节 | Ch1-6 的研究文档是内部工作——不对外引用。外部引用对象是 Canonical。 |

### 8.2 外部文献定位

| 论文 | 对话的文献 |
|------|----------|
| **P1** | PMBOK, Lundin & Söderholm（临时组织）, 系统论（von Bertalanffy）, 控制论（Wiener, Ashby）, 过程哲学（Whitehead） |
| **P2** | Lehman's Laws, 组织生命周期（Greiner, Adizes）, 间断平衡（Gould & Eldredge, Tushman & Romanelli）, 复杂适应系统（Holland, Kauffman） |
| **P3** | Ostrom（公共资源治理）, Beer（VSM）, Luhmann（组织决策）, Williamson（治理机制）, 代理理论 |
| **P4** | CSCW, HCI, 设计理论, Conway's Law, 工具哲学（Heidegger, Ihde） |
| **P5** | AI 与工作、自主系统、人机协作、算法治理、AI 安全 |

### 8.3 Literature Review 分布

- 不在每篇论文中重复完整的文献综述
- P1 承担"Project 是什么"的文献综述
- P2-5 各自承担自己领域的专项文献综述
- Canonical 的 Reference Mapping（Appendix D）是文献定位的起点

---

## Part 9 — Publication Roadmap

```
Phase 1 — Foundational
  Paper 1: Project Ontology
  Target: Organization Science / AMR
    
Phase 2 — Parallel Theoretical
  Paper 2: Evolution ──┐
  Paper 3: Governance ─┘ (可同时投稿，不同期刊/不同审稿人)
  Targets: Software Evolution journals, Governance journals

Phase 3 — Empirical Bridge
  Paper 4: Representation & Empirical Validation
  Target: HCI / CSCW / Design Studies

Phase 4 — Forward-Looking
  Paper 5: AI, Implementation & Workspace
  Target: AI & Society / MIS Quarterly

Phase 5 — Derivative Works
  Book (integrates all five papers + narrative + cases)
  Website (interactive T-A-K-E-M, diagnostic tools)
  Reference Implementation (Minerva)
  Course

Phase 6 — Future Versions
  v1.1 (minor: definition refinements from paper feedback)
  v1.2 (empirical: Paper 4–5 feedback + independent validation)
  v2.0 (major: if falsification evidence emerges)
```

### 路线图理由

- **P1 必须先完成：** 所有后续论文依赖本体论基础。P1 被接受后，P2 和 P3 可以引用已发表的定义和定理。
- **P2/P3 可并行：** 两篇论文依赖 P1 但不互相依赖。可以同时投稿、不竞争同一期刊空间。
- **P4 在 P1-P3 之后：** 需要全部理论基础来支撑实证验证。
- **P5 最后：** 最具推测性和前瞻性。需要前三篇论文的学术合法性来支撑其 credibity。

---

## Acceptance Criteria

| 标准 | 状态 |
|------|------|
| 每个 Canonical 贡献有唯一的论文归属 | ✅ |
| 每篇论文有独立的贡献 | ✅ |
| 无循环论文依赖 | ✅ |
| 无论文依赖未发表的理论 | ✅ |
| Canonical 是唯一规范源 | ✅ |
| 未来论文可不依赖本设计文档独立生成 | ✅ |

---

> **本设计文档是出版物体系的蓝图——不是论文本身。五篇论文从 Canonical 投影理论。每篇与各自的学术领域对话。所有论文追溯至同一规范源。Canonical 不变——论文是它的投影。**

---

# Phase 2 — Workspace Theory Program

> **目的：** 将 Canonical 的 Ch6（Workspace Specification）扩展为一个独立的四篇论文序列，研究如何将 Project Theory 推导出的必要条件转化为工程实现。
>
> **与前五篇的关系：** Papers 1–5 建立了 Project Theory 的理论支柱。Papers 6–9 研究理论的工程操作化——Workspace 作为衍生操作环境的具体形态。
>
> **原则：** 同 Phase 1——不引入新本体论、不修改 Canonical、每篇论文是 Canonical 的投影。

---

## Part 2 — Publication Dependency Graph (Phase 2)

```
Paper 6: Universal Workspace (理论基础)
    ↓
Paper 7: Representation Conditions (表征必要条件)
    ↓
Paper 8: Workspace Engineering (工程实现)
    ↓
Paper 9: Reference Implementation (参考实现与验证)
```

**依赖逻辑：**

- Paper 6 建立 Workspace 的理论基础——5 个不可还原条件、4 个理论责任、Workspace 作为衍生操作环境的定位。
- Paper 7 将 Workspace 的表示维度具体化——从理论条件到表征设计。
- Paper 8 将 5 个条件转化为工程约束——从表征设计到实现架构。
- Paper 9 通过参考实现（Minerva）验证全链条——从实现回到理论验证。

---

## Part 4 — Individual Paper Definitions (Phase 2)

### Paper 6 — Universal Workspace

| 维度 | 内容 |
|------|------|
| **标题** | "Toward a Universal Workspace: Five Necessary Conditions for Supporting Every Project" |
| **核心问题** | 什么使一个工作空间能够忠实支持任何类型的项目——独立于领域、规模、主体类型或时间结构？ |
| **学术空白** | 当前的工作空间研究以产品为中心——研究特定工具如何支持特定工作流。缺失的是对工作空间必须满足的通用条件的形式化推导。 |
| **主要贡献** | Workspace 作为衍生操作环境的定义（非新原语）。5 个不可还原必要条件（Enable Change, Preserve Boundary, Preserve Persistence, Represent Activity, Provide Criterion）。4 个理论责任（Represent, Enable, Preserve, Permit）。Workspace 与 Project 的本体论独立性证明。 |
| **Canonical 引用** | D26, NC1–5, T16–18 |
| **先行论文** | Paper 1（本体论基础）, Paper 2（演化）, Paper 3（治理） |
| **开启的后续论文** | Paper 7 |

---

### Paper 7 — Representation Conditions

| 维度 | 内容 |
|------|------|
| **标题** | "What a Workspace Must Represent: The Representation Conditions of Project Work" |
| **核心问题** | 哪些理论对象必须被 Workspace 显式表示？哪些可被推导？哪些必须保持外部？ |
| **学术空白** | 现有工具设计以功能为中心——添加看板、日历、时间线等功能，而不问哪些表示是本体论上必要的。 |
| **主要贡献** | Activity 必须被显式表示（唯一不可推导的表示元素）。Intention 的条件性表示（Stated 可显式，Felt 不可）。Recognition 始终外部——Workspace 不识别，它被识别。表示忠实性的四层模型（L1–L4）。从 Ch1–3 的完整推导链。 |
| **Canonical 引用** | D1–8, NC4–5, T1–3 |
| **先行论文** | Paper 6 |
| **开启的后续论文** | Paper 8 |

---

### Paper 8 — Workspace Engineering

| 维度 | 内容 |
|------|------|
| **标题** | "Engineering the Universal Workspace: From Theory to Implementation" |
| **核心问题** | 如何将 5 个理论必要条件转化为工程约束——而不引入新原语或产品特征？ |
| **学术空白** | 软件架构研究提供了设计模式和架构风格，但缺乏从本体论推导出工程约束的方法论。 |
| **主要贡献** | 从 Workspace 条件到工程约束的映射。三层架构模型（Theory → Specification → Engineering）。AI 时代 5 个工程假设变化（协作基底层、时间模型、身份模型、记忆模型、问责模型）。Workspace 的"最小架构"——满足 5 个条件的最简实现。 |
| **Canonical 引用** | NC1–5, D24–26, T16–18 |
| **先行论文** | Paper 7 |
| **开启的后续论文** | Paper 9 |

---

### Paper 9 — Reference Implementation

| 维度 | 内容 |
|------|------|
| **标题** | "Minerva: A Reference Implementation of the Universal Workspace" |
| **核心问题** | 满足 5 个必要条件的最简 Workspace 是什么样的——作为理论的活体证明？ |
| **学术空白** | 参考实现作为理论验证方法在计算机科学中常见（编程语言标准、协议标准），但尚未应用于组织理论。 |
| **主要贡献** | Minerva 的架构与设计——满足 5 个条件的最简 Workspace。每个条件的工程表达。对"符合 Project Theory "的 Workspace 的合规性标准。从实现反馈到理论的验证闭环。 |
| **Canonical 引用** | NC1–5, D26, T17–18 |
| **先行论文** | Paper 8 |
| **开启的后续论文** | 无（Phase 2 终篇——后续为 Book、Website、Course） |

---

## Part 5 — Canonical Mapping (Phase 2)

| Canonical | Paper |
|-----------|-------|
| D26 (Workspace) | P6 |
| NC1–5 (5 条件) | P6, P7, P8, P9 |
| T16–18 (Workspace 定理) | P6, P8 |
| D1–8 (本体论) | P7 |
| D24–25 (实施基底层) | P8 |

---

## Part 9 — Full Publication Roadmap (Updated)

```
Phase 1 — Project Theory Program (Completed)
  Paper 1: Project Ontology               ✅
  Paper 2: Project Evolution              ✅
  Paper 3: Project Governance             ✅
  Paper 4: Project Representation         ✅
  Paper 5: AI & Implementation            ✅

Phase 2 — Workspace Theory Program
  Paper 6: Universal Workspace            ⬜
  Paper 7: Representation Conditions      ⬜
  Paper 8: Workspace Engineering           ⬜
  Paper 9: Reference Implementation        ⬜

Phase 3 — Derivative Works
  Book (integrates all nine papers + narrative + cases)
  Website (interactive T-A-K-E-M, diagnostic tools)
  Reference Implementation (Minerva — built, not just described)
  Course

Phase 4 — Future Versions
  v1.1 (minor: definition refinements from paper feedback)
  v1.2 (empirical: Paper 5–9 feedback + independent validation)
  v2.0 (major: if falsification evidence emerges)
```

---

## Acceptance Criteria (Updated)

| 标准 | Phase 1 | Phase 2 |
|------|---------|---------|
| 每个 Canonical 贡献有唯一的论文归属 | ✅ | ✅ |
| 每篇论文有独立的贡献 | ✅ | ✅ |
| 无循环论文依赖 | ✅ | ✅ |
| 无论文依赖未发表的理论 | ✅ | ✅ |
| Canonical 是唯一规范源 | ✅ | ✅ |

---

> **本设计文档是出版物体系的蓝图。Phase 1（Papers 1–5）完成。Phase 2（Papers 6–9）设计就绪。**
