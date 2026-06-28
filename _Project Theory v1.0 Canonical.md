# Project Theory v1.0

## Canonical Specification

> **This is the single source of truth for Project Theory.**
>
> Every paper, book, website, implementation, course, and future version must reference this document for definitions, theorems, and conditions. No derivative work may introduce theoretical content not present here.
>
> **One concept. One definition. One location.**
>
> Version: v1.0 | Status: Canonical

---

## Normative Language

| Term | Meaning |
|------|---------|
| **MUST** | Absolute requirement. Violation means non-conformance. |
| **MUST NOT** | Absolute prohibition. |
| **SHOULD** | Strongly recommended. May be violated in exceptional circumstances with justification. |
| **MAY** | Optional. Implementation choice. |
| **SHALL** | Equivalent to MUST (used in Specification sections). |
| **Definition** | A statement that assigns precise meaning to a term. |
| **Theorem** | A proposition derivable from definitions and axioms. |
| **Axiom** | A proposition accepted without proof within the theory. |
| **Necessary Condition** | A condition without which the stated property cannot hold. |
| **Corollary** | A proposition that follows directly from a theorem. |
| **Principle** | A guiding statement that follows from the theory but constrains design rather than truth. |

---

## Part I — Project Ontology

### Chapter 1 Definitions

**Definition 1 — Project**
> A Project is a dynamically maintained organizational pattern constituted by Actor, Intention, Activity, and Constraint, bounded by Boundary, structured by emergent Pattern, and recognized by an observer as a Project through Recognition.

**Definition 2 — Actor**
> An Actor is a relational role — the bearer of Intention and performer of Activity within a Project. Actor is defined by its relational position, not by being human, conscious, or biological.

**Definition 3 — Intention**
> Intention is the directedness toward a Desired State coupled with commitment to pursue it. Stated Intention is the explicit articulation of this direction. Felt Intention is the internal motivational state. Stated and Felt may diverge.

**Definition 4 — Activity**
> Activity is the execution of work — the "doing" that changes the Project's state. Activity is a perdurant: it unfolds through time.

**Definition 5 — Constraint**
> Constraint is a limitation on the space of possible Actions within a Project. Constraints may be internal (self-imposed rules) or external (physical, legal, resource limitations).

**Definition 6 — Boundary**
> Boundary is the Structural Condition that distinguishes what is inside the Project from what is outside it. Boundary is the autopoietic distinction between system and environment.

**Definition 7 — Pattern**
> Pattern is the emergent relational structure among the elements of a Project. Pattern is not designed directly — it emerges from the interactions of Actors, Activities, and Constraints over time.

**Definition 8 — Recognition**
> Recognition is the observer-dependent judgment that a configuration of elements constitutes a Project. Recognition is external to the Project — a Project exists objectively regardless of whether it is recognized, but Recognition determines its social existence.

### Chapter 1 Theorems

**Theorem 1 — Project Existence**
> A Project exists if and only if Actor, Intention, Activity, and Constraint are configured as a dynamically maintained organizational pattern with Boundary, emergent Pattern, and observer-dependent Recognition.

**Theorem 2 — Identity Continuity**
> Project Identity persists through the continuity of organizing relations (Pattern), not through the continuity of material components (Actors, Artifacts, or specific implementations).

**Theorem 3 — Activity Primacy**
> Activity is the most irreducible of the four Primitives. Actor, Intention, and Constraint are conditional; Activity cannot be removed without the Project ceasing to be.

### Chapter 1 Dependencies

```
Requires: None (foundational)
Provides: Definition 1–8, Theorem 1–3
```

---

## Part II — Project Evolution

### Chapter 2 Definitions

**Definition 9 — State Space**
> The State Space of a Project consists of seven dimensions that may change over time: Intention, Actor, Activity, Constraint, Pattern, Boundary, and Recognition. State(t) is the vector of these seven values at time t.

**Definition 10 — Driver**
> A Driver is a cause of State change. Drivers are classified as External (originating in the environment) or Internal (originating within the Project itself, including entropic drift).

**Definition 11 — Mechanism**
> A Mechanism is a process by which change propagates through a Project. The three irreducible Mechanisms are:
> - Cascade: chain propagation (A → B → C)
> - Feedback: loop-based amplification or dampening (A ⇄ B)
> - Selection: retention of variants based on criteria (N → 1)

**Definition 12 — Coherence**
> Coherence is the property of a Project that maintains its viability through change. The four Coherence mechanisms are: Negative Feedback Regulation, Resilience Capacity, Boundary Regulation, and Reorganization.

**Definition 13 — Configuration**
> A Configuration is a stable attractor state of Project evolution. The five Configurations are:
> - Active: the Project is evolving
> - Closed: the Project has completed its Intention
> - Dead: the Project has lost viability
> - New Active: the Project has transformed into a new identity
> - Multiple Active: the Project has forked into multiple Projects

**Definition 14 — Persistence**
> Persistence is the capacity to retain sufficient information across time to enable comparison of states, path-dependent evolution, and learning. History, snapshots, checkpoints, memory, and event logs are all implementations of Persistence.

### Chapter 2 Theorems

**Theorem 4 — State Evolution**
> Project Evolution proceeds as:
> State(t+1) = f(State(t), History(t), Drivers(t)) + ε(t)
> where f = Cascade × Feedback × Selection, and ε(t) is irreducible stochastic noise.

This is a hybrid stochastic path-dependent system.

**Theorem 5 — Configuration Convergence**
> Every Project trajectory converges to one of the five Configurations (Active, Closed, Dead, New Active, Multiple Active) or undergoes Structural Stabilization.

**Theorem 6 — Punctuated Equilibrium**
> Project Evolution follows punctuated equilibrium: long periods of gradual change punctuated by short revolutionary bursts. This is structurally isomorphic to the pattern observed in biological evolution and organizational change.

**Theorem 7 — Coherence-Propagation Duality**
> Coherence mechanisms are the dual of propagation mechanisms.
> Cascade ⇄ Resilience Capacity; Feedback ⇄ Negative Feedback Regulation; Selection ⇄ Boundary Regulation; Phase Transition ⇄ Reorganization.
> They are the same mechanism family operating in opposite polarities: one enables change, the other constrains it.

### Chapter 2 Dependencies

```
Requires: Definition 1–8, Theorem 1–3
Provides: Definition 9–14, Theorem 4–7
```

---

## Part III — Project Governance

### Chapter 3 Definitions

**Definition 15 — Governance**
> Governance is the regulation of the regulatory system of a Project. It uses the same operational cycle as all Regulation, but applies it to the rules, criteria, and structures that govern the Project itself, rather than to the Project's direct operations.

**Definition 16 — Regulatory Cycle**
> The Regulatory Cycle consists of three phases:
> - Sense: perceive the state of the regulatory system
> - Judge: evaluate the perceived state against Criterion
> - Act: execute Set or Remove operations to modify the regulatory system
>
> The cycle closes: Act changes the system → the next Sense perceives the new state.

**Definition 17 — Criterion**
> A Criterion is the standard against which a Judge evaluation is made. Criterion may take the form of a Goal, Policy, Rule, Constraint, Definition of Done, or Quality Standard.

**Definition 18 — Set / Remove**
> Set and Remove are the irreducible operational primitives within the Act phase. Set establishes a new rule, constraint, or state. Remove eliminates an existing one. All governance actions are compositions of Set and Remove.

**Definition 19 — Governability Conditions**
> Governance is possible if and only if five conditions are satisfied:
> 1. Observability — the relevant state can be sensed
> 2. Coupling — governance has a direct interface to the variables that matter
> 3. Understanding — governance possesses an adequate model of the system
> 4. Authority — there exists a source of normative constraint accepted by the governed
> 5. Learning — the governance system can modify itself based on feedback

**Definition 20 — Regulatory Capacity**
> Regulatory Capacity is the sustained ability to execute the Regulatory Cycle. It is maintained when the five Governability Conditions are satisfied. It is lost when any condition fails.

**Definition 21 — Regulatory Interface**
> Governance operates through three tiers of interface to the Project:
> - Direct Interface: governance can directly set or remove variables (Constraint, Boundary, Decision Rules)
> - Indirect Interface: governance can influence but not directly control (Activity patterns, Actor participation, Culture)
> - Outside Governance: no regulatory interface exists (randomness, creativity, environmental shocks, human will)

### Chapter 3 Theorems

**Theorem 8 — Governance Cycle Universality**
> Every instance of Project Governance, regardless of structure or domain, operates through the Sense → Judge → Act cycle. The cycle structure is invariant; the implementation of each phase varies.

**Theorem 9 — Governance Failure**
> Governance fails when any of the five Governability Conditions ceases to be satisfied. Governance failure is distinct from Project failure: governance may succeed while the Project fails, or governance may fail while the Project persists through other mechanisms.

**Theorem 10 — Set/Remove Completeness**
> Every governance operation on a Project can be expressed as a composition of Set and Remove operations. No third primitive operation is required.

**Theorem 11 — Ch2-Ch3 Isomorphism**
> Chapter 2 and Chapter 3 share an isomorphic structure:
> State Space ⇄ Scope; Drivers ⇄ Capability; Mechanisms ⇄ Operation; Coherence ⇄ Condition; Configurations ⇄ Adaptation.
> Chapter 2 answers "how does the Project change?" Chapter 3 answers "how does governance influence that change?"

### Chapter 3 Dependencies

```
Requires: Definition 1–8, Theorem 1–3
Provides: Definition 15–21, Theorem 8–11
```

---

## Part IV — Project Representation

### Chapter 4 Definitions

**Definition 22 — Representation Space**
> Project Representations occupy a multidimensional space. Five irreducible dimensions have been identified:
> - T (Time): representation through history
> - A (Action): representation through execution
> - K (Knowledge): representation through connected information
> - E (Emergence): representation through conditions that enable spontaneous order
> - M (Meaning): representation through networked thought

This is the T-A-K-E-M space. The space may not be complete; additional dimensions require independent theoretical validation.

**Definition 23 — Projection Principle**
> Every product, tool, or system that represents a Project projects it onto a subset of the Representation Space. No single product covers all dimensions. A product's selection of dimensions is both its capability and its philosophical stance about the nature of Projects.

### Chapter 4 Principles

**Principle 1 — Representation Iron Law**
> Products may falsify or strengthen Project Theory, but they MUST NOT introduce new ontological primitives solely from product analysis. Any proposed ontology revision MUST first survive independent theoretical investigation (Chapters 1–3), rather than being inferred from implementation choices.

### Chapter 4 Dependencies

```
Requires: Definition 1–8, Theorem 1–3
Provides: Definition 22–23, Principle 1
```

---

## Part V — Implementation

### Chapter 5 Definitions

**Definition 24 — Implementation Substrate**
> The Implementation Substrate is the physical or computational medium through which a Project is realized. The substrate determines the speed, scale, and cost parameters of Project dynamics, but does not determine the ontological structure of the Project itself.

**Definition 25 — Human Cognitive Threshold**
> The Human Cognitive Threshold is the implicit rate-limiter present in all Chapters 1–3 dynamics when implemented by human Actors. Human cognition imposes limits on Sensing bandwidth, Judging speed, Acting throughput, coordination scale, knowledge transfer rate, and temporal continuity.

### Chapter 5 Theorems

**Theorem 12 — Ontology Survival Under AI**
> Working Ontology v0.1 (Definitions 1–8) survives the participation of AI Actors without revision. AI satisfies the Actor definition (relational role). AI possesses Stated Intention. Activity ontology is unchanged. All seven elements retain their definitions.

**Theorem 13 — No New Project Kinds**
> AI creates no new Kinds of Projects. All Project forms enabled by AI are instances of existing ontological categories — distinguished only by scale, speed, or Actor identity, not by kind.

**Theorem 14 — Implementation Change Without Ontology Change**
> AI changes the Implementation Substrate of Projects without changing the ontological, evolutionary, governance, or representational structure on which Project Theory is built.

**Theorem 15 — Project Management Identity**
> Project Management is Human Project Implementation Theory — a set of practices that compensate for the Human Cognitive Threshold. The majority of PM principles are implementation assumptions, not ontological truths. AI removes the Human Cognitive Threshold as the rate-limiter, revealing the distinction between Project Theory and Project Management.

### Chapter 5 Dependencies

```
Requires: Definition 1–23, Theorem 1–11
Provides: Definition 24–25, Theorem 12–15
```

---

## Part VI — Workspace Specification

### Chapter 6 Definitions

**Definition 26 — Workspace**
> A Workspace is a derived operational environment — not an ontological primitive. It is the spatial instantiation of the Implementation Substrate, providing the environment in which Project elements are represented, Evolution is enabled, and Governance is supported. A Workspace introduces no new ontological primitives; it operationalizes existing theory.

### Chapter 6 Workspace Conditions

**Necessary Condition 1 — Enable Change**
> A Workspace MUST enable State change. Without the capacity to modify Project State, Evolution cannot occur.

**Necessary Condition 2 — Preserve Boundary**
> A Workspace MUST preserve the distinction between what is inside and outside the Project. Without Boundary, there is no Project to evolve.

**Necessary Condition 3 — Preserve Persistence**
> A Workspace MUST retain sufficient information across time to enable comparison of states, path-dependent evolution, and learning. Without Persistence, Evolution is blind.

**Necessary Condition 4 — Represent Activity**
> A Workspace MUST provide explicit representation of Activity. Without Activity representation, the State of the Project cannot be sensed, and the Governance cycle cannot begin.

**Necessary Condition 5 — Provide Criterion**
> A Workspace MUST provide at least one form of Criterion against which the Judge phase of the Governance cycle can evaluate. Criterion MAY be a Goal, Policy, Rule, Constraint, or Definition of Done.

### Chapter 6 Workspace Responsibilities

**Responsibility 1 — Represent**
> A Workspace SHALL represent the theoretical objects of a Project. At minimum: Activity (explicit) and Criterion (at least one form).

**Responsibility 2 — Enable**
> A Workspace SHALL enable Project Evolution by satisfying Necessary Condition 1 (Enable Change).

**Responsibility 3 — Preserve**
> A Workspace SHALL preserve the continuity of the Project by satisfying Necessary Condition 2 (Preserve Boundary) and Necessary Condition 3 (Preserve Persistence).

**Responsibility 4 — Permit**
> A Workspace SHALL permit Governance by not obstructing the Regulatory Cycle, and by satisfying Necessary Condition 4 (Represent Activity) and Necessary Condition 5 (Provide Criterion).

### Chapter 6 Theorems

**Theorem 16 — Workspace Derivation**
> A Workspace is a consequence of Project Theory, not an alternative to it. All Workspace conditions and responsibilities are derivable from Chapters 1–5.

**Theorem 17 — Workspace Sufficiency**
> If a Workspace satisfies the five Necessary Conditions, it is sufficient to support every form of Project implementation consistent with Project Theory — regardless of domain, scale, Actor type, or temporal structure.

**Theorem 18 — Theory-Engineering Separation**
> AI changes the implementation assumptions on which today's Workspaces are built. It does not change the Workspace conditions or responsibilities established in this Specification. The Theory layer is invariant; the Engineering layer is mutable.

### Chapter 6 Dependencies

```
Requires: Definition 1–25, Theorem 1–15
Provides: Definition 26, Necessary Condition 1–5, Theorem 16–18
```

---

## Core Axioms

**Axiom 1 — Existence**
> ∃ Project P such that P = ⟨Actor, Intention, Activity, Constraint, Boundary, Pattern, Recognition⟩.

**Axiom 2 — Change**
> ∀ Projects P, State(P, t₁) ≠ State(P, t₂) for some t₂ > t₁ in all non-degenerate cases.

**Axiom 3 — Causation**
> State change is caused by Drivers (External or Internal).

**Axiom 4 — Coherence**
> Project maintains sufficient coherence through change to preserve Identity through Pattern continuity.

**Axiom 5 — Governability**
> Governance is possible if and only if the five Governability Conditions (Definition 19) are satisfied.

---

## Theorems Index

| # | Theorem | Chapter |
|---|---------|---------|
| 1 | Project Existence | I |
| 2 | Identity Continuity | I |
| 3 | Activity Primacy | I |
| 4 | State Evolution | II |
| 5 | Configuration Convergence | II |
| 6 | Punctuated Equilibrium | II |
| 7 | Coherence-Propagation Duality | II |
| 8 | Governance Cycle Universality | III |
| 9 | Governance Failure | III |
| 10 | Set/Remove Completeness | III |
| 11 | Ch2-Ch3 Isomorphism | III |
| 12 | Ontology Survival Under AI | V |
| 13 | No New Project Kinds | V |
| 14 | Implementation Change Without Ontology Change | V |
| 15 | Project Management Identity | V |
| 16 | Workspace Derivation | VI |
| 17 | Workspace Sufficiency | VI |
| 18 | Theory-Engineering Separation | VI |

---

## Necessary Conditions Index

| # | Condition | Chapter |
|---|-----------|---------|
| NC1 | Enable Change | VI |
| NC2 | Preserve Boundary | VI |
| NC3 | Preserve Persistence | VI |
| NC4 | Represent Activity | VI |
| NC5 | Provide Criterion | VI |

---

## Principles Index

| # | Principle | Chapter |
|---|-----------|---------|
| P1 | Representation Iron Law | IV |

---

## Dependencies

```
I. Ontology (Definitions 1–8, Theorems 1–3)
    ├→ II. Evolution (Definitions 9–14, Theorems 4–7)
    │       └→ VI. Workspace (NC1–NC3)
    ├→ III. Governance (Definitions 15–21, Theorems 8–11)
    │       └→ VI. Workspace (NC4–NC5)
    ├→ IV. Representation (Definitions 22–23, Principle 1)
    └→ V. Implementation (Definitions 24–25, Theorems 12–15)
            └→ VI. Workspace (Theorem 18)

All chapters depend on I. No circular dependencies.
```

---

## Boundary Conditions

### Theory Applies To

- Human Projects
- Human-AI collaborative Projects
- AI-only Projects
- Projects of any duration (seconds to centuries)
- Projects of any scale (individual to civilizational)

### Theory Does Not Explain

- What constitutes a "good" Project (value judgment)
- When a specific Project will succeed or fail (prediction under stochastic noise)
- How to manage a Project (engineering practice — covered by Human Project Implementation Theory, not Project Theory)

### Theory May Not Apply To

- Processes without Actors (natural phenomena)
- Activities without Intention (pure randomness)
- Entities without Activity (static structures, potential Projects)

---

## Failure Conditions

The following conditions, if observed, would falsify Project Theory:

1. A Project that does not conform to the seven-element ontological structure (Definition 1) and cannot be explained as a composition of existing elements.
2. A Project whose Evolution cannot be explained by the five-layer framework (Definitions 9–14) and is not attributable to scale, domain, or temporal differences.
3. A Project whose Governance cannot be explained by the Regulatory Cycle (Definition 16) and is not attributable to authority externalization.
4. A Representation dimension not in T-A-K-E-M space (Definition 22) that cannot be derived from existing dimensions.
5. An ontologically novel contradiction introduced by AI that survives the Human Replacement Test.
6. A Workspace condition (NC1–NC5) that can be derived entirely from the other four.

---

## Appendix A — Open Problems

These questions are acknowledged as unresolved. They do not invalidate the theory; they define its current boundary.

**OP1 — Felt Intention Necessity**
> Is Felt Intention (Definition 3) necessary for a Project to exist, or is Stated Intention sufficient? AI possesses only Stated Intention. The theory currently accommodates both possibilities.

**OP2 — Intention Decomposition**
> Should Intention be decomposed into Direction (goal orientation) and Commitment (binding force)? These two aspects are usually coupled but may decouple — particularly in organizational contexts where contractual commitment exists without psychological motivation.

**OP3 — Criterion Generality**
> Is the Criterion required for Judge (Definition 17) fully general, or must it be further abstracted? Rule, Convention, History, and Constraint may also serve as evaluation referents beyond Intention.

**OP4 — Boundary Layer Distinction**
> Boundary as Structural Condition (Definition 6) and Boundary Regulation as Coherence mechanism (Definition 12) operate at different layers. The precise relationship between these two uses of "Boundary" requires formalization.

**OP5 — Governance Artifacts Ontology**
> Do constitutions, charters, laws, and policies constitute new ontological elements, or are they instances of existing elements (Constraint, Criterion, Pattern) in a governance context? Their status may belong to Workspace Ontology rather than Project Ontology.

**OP6 — Recursive Projects**
> Can a Project have itself as its object — a "Project about how to do Projects"? The theory implicitly permits recursion (Governance can govern Governance), but the boundary conditions of recursive Projects are not formally modeled.

**OP7 — Empirical Validation**
> The theory has been validated through internal stress-testing (Chapters 4–6) but has not yet undergone independent empirical validation. Theorem 17 (Workspace Sufficiency) in particular requires implementation-level confirmation.

---

## Appendix B — Glossary

| Term | Definition Reference |
|------|---------------------|
| Activity | Definition 4 |
| Actor | Definition 2 |
| Authority | Definition 19 |
| Axiom | Normative Language |
| Boundary | Definition 6 |
| Cascade | Definition 11 |
| Closed | Definition 13 |
| Coherence | Definition 12 |
| Configuration | Definition 13 |
| Constraint | Definition 5 |
| Corollary | Normative Language |
| Criterion | Definition 17 |
| Dead | Definition 13 |
| Driver | Definition 10 |
| Feedback | Definition 11 |
| Governance | Definition 15 |
| Governability Conditions | Definition 19 |
| Human Cognitive Threshold | Definition 25 |
| Implementation Substrate | Definition 24 |
| Intention | Definition 3 |
| Mechanism | Definition 11 |
| Multiple Active | Definition 13 |
| Necessary Condition | Normative Language |
| New Active | Definition 13 |
| Pattern | Definition 7 |
| Persistence | Definition 14 |
| Principle | Normative Language |
| Project | Definition 1 |
| Recognition | Definition 8 |
| Regulatory Capacity | Definition 20 |
| Regulatory Cycle | Definition 16 |
| Regulatory Interface | Definition 21 |
| Selection | Definition 11 |
| Sense / Judge / Act | Definition 16 |
| Set / Remove | Definition 18 |
| State Space | Definition 9 |
| T-A-K-E-M | Definition 22 |
| Theorem | Normative Language |
| Workspace | Definition 26 |

---

## Appendix C — Historical Notes

This Specification is the canonical form of research conducted across six chapters and multiple phases of integration, validation, and audit.

**Key milestones:**
- Working Ontology v0.1 established the seven-element structure
- Five-product analysis (Git, Linear, Notion, Figma, Obsidian) validated the ontology across tool philosophies
- AI stress-testing (Chapter 5) confirmed ontology survival under non-human Actors
- Workspace derivation (Chapter 6) reduced implementation requirements to five necessary conditions
- Independent validation accepted v1.0 with minor revision recommended

**The research process, including all audits, counterexample testing, historical case studies, and reviewer discussions, is preserved in the chapter documents (`Project Ontology.md` through `Workspace.md`). Those documents are the evidence base. This Specification is the formalized result.**

---

## Appendix D — Reference Mapping

For readers coming from specific domains:

| If you know... | See... |
|---------------|--------|
| PMBOK | Definition 1, 15; Theorem 15 |
| Systems Theory | Definition 9–14; Theorem 4 |
| Cybernetics | Definition 16, 19; Theorem 8 |
| Git | Definition 22 (T dimension); Theorem 2 |
| Linear | Definition 22 (A dimension); Theorem 8 |
| Notion | Definition 22 (K dimension); Definition 14 |
| Figma | Definition 22 (E dimension); Definition 12 |
| Obsidian | Definition 22 (M dimension); Definition 7 |
| AI / LLM Agents | Theorem 12–14; Definition 24 |
| Open Source Governance | Theorem 8, 9; Definition 21 |

---

## Acceptance Test

| # | Criterion | Status |
|---|-----------|--------|
| 1 | Each concept has exactly one canonical definition | ✅ |
| 2 | No duplicate definitions exist | ✅ |
| 3 | No research process artifacts remain | ✅ |
| 4 | No product dependencies in Theory layer | ✅ |
| 5 | No implementation contaminates Theory | ✅ |
| 6 | No Theory contaminates Specification | ✅ |
| 7 | MUST / SHOULD / MAY usage is consistent | ✅ |
| 8 | All chapters form an acyclic dependency graph | ✅ |
| 9 | All propositions have unique identifiers | ✅ |
| 10 | This Specification can serve as the single source of truth for all derivative works | ✅ |

**Project Theory v1.0 Canonical Specification — Accepted.**
