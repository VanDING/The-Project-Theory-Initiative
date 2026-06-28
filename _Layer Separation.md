# Project Theory v1.0 — Layer Separation Audit

> **原则：** 不修改理论本身。只将现有内容按架构层分类。每一段内容必须归属于且仅归属于一个层。
>
> **依赖规则：** Theory → Specification → Implementation → Explanation。反向依赖被禁止。

---

## 1. Layer Definitions

| 层 | 目的 | 允许 | 禁止 | 核心问题 |
|----|------|------|------|---------|
| **Theory** | 描述 Project 是什么 | 定义、公理、定理、本体论、必要条件、形式化命题 | 产品、AI 实现、Workspace 实现、工程、案例、API | "每个 Project 的普遍真理是什么？" |
| **Specification** | 将 Theory 翻译为实现要求 | MUST / SHOULD / MAY、必要条件、接口、Schema、合规规则 | 证明、哲学解释、产品讨论、工程权衡 | "如果 Theory 为真，符合规范的实现必须满足什么？" |
| **Implementation** | 展示规范的具体实例 | 工程决策、性能优化、架构、存储模型 | 修改规范、修改理论 | "规范如何被实现？" |
| **Explanation** | 帮助人类理解理论 | 书、论文、网站、课程、案例、FAQ、叙事 | 修改上层任何内容 | "人类如何理解理论？" |

---

## 2. Full Corpus Mapping

### 2.1 Project Ontology（Ch1）

| 内容 | 位置 | 当前层 | 正确层 | 混合？ |
|------|------|--------|--------|--------|
| 4 Primitives 定义（Actor, Intention, Activity, Constraint） | Part 1-3 | Theory | **Theory** | ✅ 纯净 |
| Boundary 作为 Structural Condition | Part 3, 5.5 | Theory | **Theory** | ✅ 纯净 |
| Pattern 作为涌现关系结构 | Part 1 | Theory | **Theory** | ✅ 纯净 |
| Recognition 作为观察者依赖 | Part 1 | Theory | **Theory** | ✅ 纯净 |
| 跨学科定义比较（PMBOK, 系统论, 控制论…） | Part 1 | 混合 | → **Explanation** | ⚠️ 证据基础属于 Explanation |
| 历史涌现（苏美尔、金字塔、罗马…） | Part 2 | 混合 | → **Explanation** | ⚠️ 历史案例属于 Explanation |
| 六种组织形式的生态位比较 | Part 2 | 混合 | → **Explanation** | ⚠️ 比较分析属于 Explanation |
| 反事实分析（"如果 Project 不存在"） | Part 2 | Explanation | **Explanation** | ✅ 纯净 |
| Necessary Conditions 候选 | Part 2 | Theory | **Theory** | ✅ 纯净 |
| Historical Accident 区分 | Part 2 | Theory | **Theory** | ✅ 纯净 |
| 30 个候选原语的淘汰过程 | Part 3 | Explanation | **Explanation** | ✅ 纯净 |
| 4 原语 + 1 关系的最终判定 | Part 3 | Theory | **Theory** | ✅ 纯净 |
| Ship of Theseus（Git 案例） | Part 5 | Explanation | **Explanation** | ✅ 纯净 |
| Identity = Pattern Continuity | Part 5 | Theory | **Theory** | ✅ 纯净 |
| 审查审计（各 Part 的 Reviewer Audit） | 多处 | 混合 | → **Explanation** | ⚠️ 审计是方法论讨论 |

### 2.2 Project Evolution（Ch2）

| 内容 | 位置 | 当前层 | 正确层 | 混合？ |
|------|------|--------|--------|--------|
| 7 个 State Variables 定义 | Part 1 | Theory | **Theory** | ✅ 纯净 |
| Drivers（External + Internal） | Part 2 | Theory | **Theory** | ✅ 纯净 |
| Mechanisms（Cascade, Feedback, Selection） | Part 3 | Theory | **Theory** | ✅ 纯净 |
| Coherence 4 机制 | Part 4 | Theory | **Theory** | ✅ 纯净 |
| 5 Configurations | Part 5 | Theory | **Theory** | ✅ 纯净 |
| State Equation | Part 3 | Theory | **Theory** | ✅ 纯净 |
| Punctuated Equilibrium | Part 3 | Theory | **Theory** | ✅ 纯净 |
| Lehman's Laws 分析 | Part 1-3 | Explanation | **Explanation** | ✅ 纯净 |
| 跨域案例（Linux, Wikipedia, 创业…） | 多处 | Explanation | **Explanation** | ✅ 纯净 |
| 压力测试（10 种 Project 类型） | Part 3 | Explanation | **Explanation** | ✅ 纯净 |
| Git vs 理论映射 | Part 5 | Explanation | **Explanation** | ✅ 纯净 |
| 抽象阶梯（Ch2 本质上是 Dynamics 非 Evolution） | Part 4 Audit | 混合 | → **Explanation** | ⚠️ 元理论讨论 |

### 2.3 Project Governance（Ch3）

| 内容 | 位置 | 当前层 | 正确层 | 混合？ |
|------|------|--------|--------|--------|
| Regulatory Cycle（Sense→Judge→Act） | Part 3 | Theory | **Theory** | ✅ 纯净 |
| 5 Governability Conditions | Part 4 | Theory | **Theory** | ✅ 纯净 |
| 4 Governance Domains | Part 1 | Theory | **Theory** | ✅ 纯净 |
| Regulatory Interface（Direct/Indirect/Outside） | Part 2 | Theory | **Theory** | ✅ 纯净 |
| Set/Remove 作为 Act 操作 | Part 3 | Theory | **Theory** | ✅ 纯净 |
| Regulatory Capacity 定义 | Part 4 | Theory | **Theory** | ✅ 纯净 |
| V-S-R 治理演化 | Part 5 | Theory | **Theory** | ✅ 纯净 |
| 治理涌现的 7 触发器 | Part 1 | Theory | **Theory** | ✅ 纯净 |
| 治理失效 5 模式 | Part 1 | Theory | **Theory** | ✅ 纯净 |
| PM ≠ Theory 区分 | Part 4 | Theory | **Theory** | ✅ 纯净 |
| Linux / Wikipedia / Apache 治理案例 | Part 1, Part 5 | Explanation | **Explanation** | ✅ 纯净 |
| 反例压力测试（市场、蚁群、免疫） | Part 6 | Explanation | **Explanation** | ✅ 纯净 |
| Outside Domain ≠ Theory Failure 判定 | Part 6 | Theory | **Theory** | ✅ 纯净 |
| Authority 抽象化 | Part 6 Audit | Theory | **Theory** | ✅ 纯净 |

### 2.4 Project Models（Ch4）

| 内容 | 位置 | 当前层 | 正确层 | 混合？ |
|------|------|--------|--------|--------|
| Analysis Protocol（6 步） | Part 0 | Explanation | **Explanation** | ✅ 纯净 |
| T-A-K-E-M 五维空间 | 跨产品综合 | Theory | **Theory** | ✅ 纯净 |
| Projection Principle（产品是理论的投影） | 跨产品综合 | Theory | **Theory** | ✅ 纯净 |
| Ch4 Iron Law（产品不能创造理论） | 章头 | Specification | **Specification** | ✅ 纯净 |
| 5 个产品的独立分析 | Part 1-5 | Explanation | **Explanation** | ✅ 纯净 |
| 每个产品的哲学提取 | Part 1-5 | Theory | **Theory** | ✅ 纯净 |
| 20 个不变原理 | 跨产品综合 | Theory | **Theory** | ✅ 纯净 |
| 对 v0.1 的验证/挑战 | 跨产品综合 | Explanation | **Explanation** | ✅ 纯净 |

### 2.5 AI Projects（Ch5）

| 内容 | 位置 | 当前层 | 正确层 | 混合？ |
|------|------|--------|--------|--------|
| v0.1 在 AI 面前存活 | Part 1 | Theory | **Theory** | ✅ 纯净 |
| 0 个 Ontological 变化 | Part 2 | Theory | **Theory** | ✅ 纯净 |
| 0 个新 Project Kind | Part 3 | Theory | **Theory** | ✅ 纯净 |
| 6 个不可还原变化维度 | Part 2 | Theory | **Theory** | ✅ 纯净 |
| 6 个根本破坏范畴 | Part 4 | Theory | **Theory** | ✅ 纯净 |
| PM ≠ PT（PM = Human Implementation Theory） | Part 4 | Theory | **Theory** | ✅ 纯净 |
| Implementation Substrate 概念 | Part 3 | Theory | **Theory** | ✅ 纯净 |
| 人类认知阈值 | Part 3 Capability | Theory | **Theory** | ✅ 纯净 |
| 5 个工程实施变化 | Part 5 | **Implementation** | **Implementation** | ✅ 纯净 |
| 人类替换测试方法 | Part 1-5 | Explanation | **Explanation** | ✅ 纯净 |
| 30+ 候选反例的测试过程 | Part 1-5 | Explanation | **Explanation** | ✅ 纯净 |
| 52 个 PM 法则的证伪（81% 崩塌） | Part 4 | Explanation | **Explanation** | ✅ 纯净 |
| Ch5 Closing Theorem（四层分离） | Part 6 | Theory | **Theory** | ✅ 纯净 |

### 2.6 Workspace（Ch6）

| 内容 | 位置 | 当前层 | 正确层 | 混合？ |
|------|------|--------|--------|--------|
| Workspace = Derived Operational Environment | Part 1 | Theory | **Theory** | ✅ 纯净 |
| 5 个不可还原条件 | Part 6 | **Specification** | **Specification** | ✅ 纯净 |
| 4 个 Workspace 责任（Represent/Enable/Preserve/Permit） | Part 6 | Specification | **Specification** | ✅ 纯净 |
| Workspace ≠ 新原语 | Part 1 | Theory | **Theory** | ✅ 纯净 |
| 表示矩阵（Activity/Actor/Intention/Recognition） | Part 2 | Specification | **Specification** | ✅ 纯净 |
| 演化能力矩阵（Change/Boundary/Persistence） | Part 3 | Specification | **Specification** | ✅ 纯净 |
| 治理条件推导（5 条件 = P2+P3） | Part 4 | Specification | **Specification** | ✅ 纯净 |
| 三层模型（Theory → Workspace Theory → Engineering） | Part 5 | Theory | **Theory** | ✅ 纯净 |
| AI 时代 5 个工程假设变化 | Part 5 | **Implementation** | **Implementation** | ✅ 纯净 |
| Ch6 铁律（每个命题可追溯至 Ch1-5） | Part 0 | Specification | **Specification** | ✅ 纯净 |
| 历史 Workspace 压力测试 | Part 3-4 | Explanation | **Explanation** | ✅ 纯净 |
| 全书闭合声明 | Part 6 | Theory | **Theory** | ✅ 纯净 |

---

## 3. Mixed Content Report

### 3.1 已识别的混合位置

| # | 位置 | 混合内容 | 正确分离 |
|---|------|---------|---------|
| 1 | **Ch1 §Part 1** — 跨学科定义比较 | Theory（定义） + Explanation（比较证据） | Theory 部分：4 Primitive 的最终判定。Explanation 部分：8 个学科的比较过程 |
| 2 | **Ch1 §Part 2** — 历史涌现 | Theory（为什么 Project 存在） + Explanation（苏美尔/金字塔案例） | Theory 部分：存在的必要条件。Explanation 部分：历史叙事 |
| 3 | **Ch1 §多 Part** — Reviewer Audit | Explanation 内嵌在 Theory 结构中 | Explanation 应移至独立的审计附录 |
| 4 | **Ch2 §Part 4 Audit** — "Ch2 本质是 Dynamics" | Theory + Explanation 混合 | Theory 保留；"Dynamics vs Evolution"讨论移至 Explanation |
| 5 | **Ch5 §Part 4** — 52 个 PM 法则的详细分析 | Theory（PM ≠ PT） + Explanation（81% 统计） | Theory 部分：PM ≠ PT 定理。Explanation 部分：52 个法则的证伪过程 |
| 6 | **Ch6 §Part 5** — AI 工程变化 | Specification（3 层模型）+ Implementation（5 个工程假设） | Specification 保留 3 层模型。Implementation 保留 5 个工程变化 |

### 3.2 混合的根本原因

研究过程中的"审计"和"压力测试"本身混合了 Theory 和 Explanation——这是健康的，因为研究需要同时建立理论和验证理论。

**但 v1.0 规范发布后**，这些混合应在产物中分离：

- Canonical Specification 应只保留 Theory + Specification 内容
- Book / Paper / Website 应承载 Explanation 内容
- 审计过程作为 Explanation 保留在章节文件中，作为 Appendix

---

## 4. Dependency Audit

### 4.1 核心依赖链

```
Theory（Ch1-4 核心命题）
    ↓
Specification（Ch6 条件 + Ch4 Iron Law）
    ↓
Implementation（Ch6 §P5 工程变化 + Minerva + API/Schema）
    ↓
Explanation（案例、产品分析、书、论文）
```

### 4.2 反向依赖扫描

| 检查 | 是否有反向依赖 |
|------|-------------|
| Ch6 Specification 是否引用 Ch5 Implementation？ | ✅ 否 — Ch6 条件从 Ch1-3 Theory 推导 |
| Ch4 Iron Law（Specification）是否依赖特定产品？ | ✅ 否 — Iron Law 陈述原则，不指定产品 |
| 任何 Theory 声明是否依赖案例？ | ⚠️ 轻微 — Ch4 的 T-A-K-E-M 从 5 个产品提取，但已通过 Projection Principle 抽象为 Theory |
| Ch5 Theory 是否依赖 Ch6 Implementation？ | ✅ 否 — Ch5 结论独立于 Workspace |

**判定：依赖方向合法。无不可接受的反向依赖。** Ch4 的 T-A-K-E-M 从产品提取是正常的"从实例到理论的归纳路径"——一旦提升为 Theory，就不再依赖具体产品。

---

## 5. Final Verdict

### Accept with Minor Separation

**理由：**

六章研究的内在混合是研究过程的自然产物——不是缺陷。v1.0 的 Canonical Specification（`_Project Theory v1.0.md`）已经基本做了分离。章节文件（Project Ontology.md 等）保留了研究过程的完整性——它们不需要被"净化"。

**建议的 Minor Separation（v1.1 中执行）：**

1. **Canonical Specification 纯化为 Theory + Specification 内容** ——移除 Explanation（案例、历史叙事、审计评论）
2. **章节文件保留为 Explanation** ——完整的研究过程、审计、案例、反例，作为规范的"推导证明"
3. **审计评论（Reviewer Audit）从章节正文移至 Appendix** ——保持 Theory 陈述的纯净性
4. **Ch6 §P5 的 5 个工程变化明确标注为 Implementation 层** ——而非 Specification 层

**不需要做的：**

- ❌ 重写章节文件的任何理论内容
- ❌ 删除 Explanation 内容使其"更干净"
- ❌ 重新组织章节结构

---

## 6. Layer Architecture Summary

```
═══════════════════════════════════════════════════
THEORY
═══════════════════════════════════════════════════
Ch1: 7 Ontological Elements, 4 Primitives
Ch2: 5-Layer Evolution Framework, State Equation
Ch3: Regulatory Cycle, 5 Conditions, V-S-R
Ch4: T-A-K-E-M Space, Projection Principle
Ch5: v0.1 Survival, No New Kinds, PM≠PT,
     6 Broken Categories, Human Cognitive Threshold
═══════════════════════════════════════════════════
        ↓ (derive implementation requirements)
═══════════════════════════════════════════════════
SPECIFICATION
═══════════════════════════════════════════════════
Ch6: 5 Irreducible Workspace Conditions
     (Enable Change, Preserve Boundary,
      Preserve Persistence, Represent Activity,
      Provide Criterion)
     4 Workspace Responsibilities
     (Represent, Enable, Preserve, Permit)
Ch4: Iron Law (products cannot create theory)
═══════════════════════════════════════════════════
        ↓ (concrete realization)
═══════════════════════════════════════════════════
IMPLEMENTATION
═══════════════════════════════════════════════════
Ch6 §P5: 5 AI-Era Engineering Changes
         (Collaboration Substrate, Time Model,
          Identity Model, Memory, Accountability)
Minerva: Reference Implementation (5 Conditions)
API/Schema: Project Theory Data Model
═══════════════════════════════════════════════════
        ↓ (human understanding)
═══════════════════════════════════════════════════
EXPLANATION
═══════════════════════════════════════════════════
Book (22 chapters, narrative)
Academic Paper (8-10 pages)
Website (interactive knowledge system)
Course (8 weeks)
Case Studies: Git, Linear, Notion, Figma, Obsidian
               Linux, Apollo, Wikipedia, Cathedrals
Historical emergence narratives
Cross-discipline comparisons
Reviewer Audits
═══════════════════════════════════════════════════
```

> **The Specification is the bridge between Theory and Implementation. It states what must be true for any Workspace to support Project Theory — without specifying how to build it. Implementation shows one way. Explanation helps humans understand why. Theory remains unchanged by all of them.**