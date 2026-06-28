# Project Evolution: A Dynamic Theory of Project Change

**Paper 2 — Project Theory v1.0 Publication Program**

**Status:** Manuscript — Internal Review Ready

**Canonical Source:** `_Project Theory v1.0 Canonical.md` — all definitions, theorems, and conditions derive from this specification.

**Dependency:** Paper 1 (A Relational Theory of Projects) — assumes the relational ontology established therein.

---

## Abstract

Projects undergo continuous change, yet remain the same Project. This paper proposes a general theory of Project evolution that explains this paradox. Drawing on the relational ontology established in prior work, it theorizes Project evolution as movement through a seven-dimensional state space driven by external and internal drivers, propagating through three irreducible mechanisms—cascade, feedback, and selection—and stabilized by four coherence mechanisms that are the dual of the propagation mechanisms. The theory identifies five stable configurations (Active, Closed, Dead, New Active, Multiple Active) as attractor states toward which Project trajectories converge, and explains the transition between configurations through discrete evolutionary events. Project persistence is theorized not as the persistence of components—every Actor, every artifact, every constraint can be replaced—but as the persistence of organizing relations (Pattern continuity). The theory accounts for both gradual change and punctuated revolution, for both adaptation to external conditions and self-generated internal drift, and for both the forces that drive change and the forces that prevent Projects from dissolving. The framework is domain-independent, applying equally to software systems, construction projects, scientific research, open-source communities, and entrepreneurial ventures. It provides a unified explanatory vocabulary for phenomena previously treated in isolated literatures—Lehman's laws of software evolution, organizational punctuated equilibrium, Darwinian variation-selection-retention, and cybernetic feedback regulation.

**Keywords:** Project evolution, state-space dynamics, punctuated equilibrium, organizational change, coherence mechanisms, project configurations, relational persistence

---

## 1 Introduction

Projects change. A startup pivots. A codebase accumulates technical debt. A research program revises its hypotheses. A cathedral's design evolves across generations of builders. Yet through all this change, each remains "the same Project." How is this possible?

Existing literatures provide partial answers. Software evolution research, codified in Lehman's Laws [CITATION REQUIRED], describes how software systems grow in complexity and must continuously adapt. Organizational change theory, from Greiner's growth phases [CITATION REQUIRED] to Tushman and Romanelli's punctuated equilibrium [CITATION REQUIRED], describes how organizations undergo long periods of stability punctuated by brief revolutionary transformations. Evolutionary theory, from Darwin [CITATION REQUIRED] to modern complex adaptive systems research [CITATION REQUIRED — Holland, Kauffman], provides a general framework of variation, selection, and retention. Cybernetics [CITATION REQUIRED — Wiener, Ashby, Beer] explains how systems maintain stability through feedback regulation.

But none of these traditions directly answers the question: what is the general structure of Project evolution, independent of the specific domain, methodology, or technology? Each tradition captures a fragment—software evolution describes one type of Project, organizational change describes one scale of analysis, evolutionary theory describes one mechanism family, cybernetics describes one regulatory function. What is missing is a unified theory that integrates these fragments into a coherent account of how Projects change while maintaining their identity.

This paper proposes such a theory. Building on the relational ontology of Projects established in prior work [Paper 1], it theorizes Project evolution as the lawful transformation of a dynamically maintained organizational pattern. The central claim is that Project persistence is not persistence of components—every Actor, every artifact, every constraint can be replaced—but persistence of organizing relations: the Pattern that constitutes the Project's identity.

The paper makes five contributions:

1. A formal model of Project evolution as state-space trajectories governed by drivers, mechanisms, and coherence forces.
2. An account of Project identity persistence through relational continuity rather than component continuity.
3. A theory of five stable configurations as evolutionary attractors.
4. An explanation of the duality between evolution mechanisms and coherence mechanisms.
5. A unified framework that subsumes software evolution, organizational change, evolutionary theory, and cybernetic regulation as special cases of a general Project evolution theory.

---

## 2 Existing Perspectives on Change

### 2.1 Software Evolution

Lehman's Laws [CITATION REQUIRED] describe eight empirically observed regularities in software evolution: continuing change, increasing complexity, self-regulation, conservation of organizational stability, conservation of familiarity, continuing growth, declining quality, and feedback system behavior. These laws capture deep truths about how software systems evolve. But they are domain-specific: they describe E-type (embedded in the real world) software systems, not Projects in general. A construction project, a scientific research program, or an artistic creation does not exhibit "increasing complexity" in Lehman's sense—or if it does, the mechanism is different.

### 2.2 Organizational Change

The organizational change literature provides rich taxonomies of change types—incremental vs. transformational, planned vs. emergent, first-order vs. second-order [CITATION REQUIRED]. Tushman and Romanelli's punctuated equilibrium model [CITATION REQUIRED] captures a pattern observed across organizations: long periods of convergence and stability punctuated by brief, revolutionary reorientations. Greiner's growth phases [CITATION REQUIRED] describe how organizations evolve through predictable stages as they grow. These frameworks explain organizational evolution, but they were designed for permanent organizations, not for temporary, goal-directed Projects. A Project that completes its objective and dissolves is not "failing to grow"—it is succeeding at being a Project.

### 2.3 Evolutionary Theory and Complex Adaptive Systems

The Darwinian triad of variation, selection, and retention [CITATION REQUIRED] provides a general mechanism for adaptive change in any system with replication, variation, and selective pressure. Complex adaptive systems theory [CITATION REQUIRED — Holland, Kauffman] extends this to explain how order emerges from local interactions without central control. These frameworks are powerful precisely because they are domain-general. But their very generality means they do not capture Project-specific features: intentionality, goal-directedness, deliberate governance, and the distinction between "completion" (intentional termination) and "death" (loss of viability).

### 2.4 Cybernetics and Feedback Regulation

Cybernetics [CITATION REQUIRED — Wiener, Ashby] provides the conceptual machinery of feedback, regulation, and control. Ashby's Law of Requisite Variety [CITATION REQUIRED] establishes that a regulator must possess at least as much variety as the system it regulates. Beer's Viable System Model [CITATION REQUIRED] provides a regulatory architecture for ongoing organizations. But cybernetics was designed for systems in general, not Projects in particular. It does not distinguish between maintaining a steady state (homeostasis) and pursuing a goal (teleology)—a distinction central to understanding Projects.

### 2.5 The Missing Concept: Project-Specific Persistence

What unifies these traditions is that each captures a fragment of Project evolution without capturing its specific structure. Software evolution describes WHAT changes (complexity, functionality). Organizational change describes HOW change is patterned (incremental vs. transformational). Evolutionary theory describes HOW change is selected (variation-selection-retention). Cybernetics describes HOW stability is maintained (feedback). What is missing is an account of WHAT persists—and why. The answer proposed here is: organizing relations persist. The Pattern that constitutes the Project's identity is maintained through change by coherence mechanisms that are the dual of the very mechanisms that drive change.

---

## 3 Dynamic Identity

### 3.1 The Persistence Paradox

A Project changes continuously. In a software Project, every line of code may be rewritten. In an open-source community, every contributor may be replaced. In a startup, the product, the market, and the team may all pivot. Yet we say: "it is still the same Project." How?

The answer proposed by the relational ontology [Paper 1] is that Project identity is not carried by any component—not by the Actors, not by the artifacts, not by the stated goals. Identity is carried by the continuity of organizing relations: the Pattern. Replace every Actor, rewrite every artifact, revise every goal—as long as the relational structure (who relates to whom, how activities are coordinated, what constraints operate, where the boundary falls) maintains continuity, the Project retains its identity.

### 3.2 The Ship of Theseus Applied to Projects

The classical Ship of Theseus paradox asks: if every plank of a ship is replaced over time, is it still the same ship? Applied to Projects: if every Actor leaves and is replaced, if every deliverable is rewritten, if every document is archived and recreated—is it still the same Project? The answer is yes, provided the organizing relations maintain continuity. This is not a metaphor. The Linux kernel has replaced every line of its original code, every original developer, and its original "just a hobby" intention—yet it remains the Linux kernel Project because the Pattern of maintainer-trust, subsystem-ownership, and community-governance has evolved continuously without rupture.

### 3.3 Identity as Pattern Continuity

Formally: Project Identity persists if and only if the Pattern—the relational structure among Actors, Activities, and Constraints—maintains temporal continuity. The components (primitives) can change completely. The relations must evolve continuously. A rupture in Pattern—the dissolution of the maintainer hierarchy, the fragmentation of the community, the loss of the shared codebase—marks the end of the Project's identity, even if the same people continue working on related things under a different name.

This principle resolves a long-standing confusion in Project studies. PMBOK [CITATION REQUIRED] treats "temporary" as definitional—a Project has a definite beginning and end. But Linux is still a Project after 34 years. Wikipedia is still a Project after 24 years. The medieval cathedrals were Projects across centuries. Temporary is not definitional; it is a special case where the Desired State is fixed and reachable. Identity continuity through Pattern evolution is the general case.

---

## 4 Evolution Mechanisms

### 4.1 The State Space

Project evolution can be formalized as movement through a seven-dimensional state space [Paper 1]. At any time t, State(t) = ⟨Intention, Actor, Activity, Constraint, Pattern, Boundary, Recognition⟩. Evolution is the trajectory State(t) → State(t+1) → ... through this space.

### 4.2 Drivers: What Causes Change

State change is caused by Drivers. External Drivers originate in the environment: market shifts force a startup to pivot; new regulations force a construction project to redesign; new technologies make a research program's methods obsolete. Internal Drivers originate within the Project itself and are a distinctive feature of Project evolution:

**Entropic Drift.** Complexity accumulates without anyone intending it. Codebases grow harder to maintain. Coordination overhead increases with team size. Documentation falls out of date. This is not a failure of management; it is a structural property of any non-trivial system—an organizational analogue of the second law of thermodynamics. Lehman's second law (increasing complexity) is a special case of this general phenomenon.

**Self-Modification.** A Project can change its own structure. A BDFL model can transition to a foundation. A monolithic architecture can be refactored into microservices. A project's governance can evolve from informal consensus to formal voting. These are not externally imposed changes; they are changes that the Project generates from within.

**Goal Reconsideration.** A Project can re-evaluate its own Intention. This is not "scope creep"—the unplanned expansion of requirements. It is the deliberate reconsideration of what the Project aims to achieve. A startup pivots from B2C to B2B. A research program shifts from one hypothesis to another based on findings. These are not failures of the original plan; they are the Project exercising its capacity for adaptive reorientation.

### 4.3 Mechanisms: How Change Propagates

Change propagates through three irreducible mechanisms:

**Cascade.** A change in one state variable triggers changes in others through causal chains. A new Actor joins → the Pattern adjusts → Activities are redistributed → Constraints are renegotiated. Cascade explains why "small" changes can have large consequences: the initial change propagates through the dependency network. In construction, a single design change can cascade into schedule delays, cost overruns, and contractor renegotiations. In software, a single architectural decision can cascade into widespread refactoring.

**Feedback.** Outputs feed back to inputs, creating loops. Positive feedback amplifies change: success attracts more resources, which enables more success (the "success to the successful" archetype). Technical debt slows development, which creates pressure to take shortcuts, which creates more technical debt (the "fixes that fail" archetype). Negative feedback dampens change: budget overruns trigger spending cuts; schedule delays trigger resource reallocation; quality defects trigger process improvements. Feedback explains why Projects exhibit non-linear behavior—small inputs can produce disproportionately large or small outputs depending on the feedback structure.

**Selection.** Among multiple possible paths, some are retained and others abandoned. This is the Darwinian mechanism operating within Projects. A designer proposes three alternatives; the team selects one. An open-source project receives multiple patches; the maintainer accepts some and rejects others. A startup tests multiple customer segments; the market selects one. Selection requires variation (multiple candidates), criteria (what counts as "better"), and retention (the chosen variant is institutionalized). Selection explains how Projects converge toward particular solutions among vast possibility spaces.

### 4.4 The State Equation

The three mechanisms combine into a state transition function:

> State(t+1) = f(State(t), History(t), Drivers(t)) + ε(t)

where f = Cascade × Feedback × Selection, and ε(t) is irreducible stochastic noise. The inclusion of History(t) is essential: Project evolution is path-dependent. Two Projects in identical current states may evolve differently because their histories differ—one carries technical debt from past shortcuts, the other carries trust built through past collaborations. The system is hybrid stochastic path-dependent: not deterministic, not purely Markov, shaped by accumulated history and subject to irreducible randomness.

---

## 5 Coherence: What Prevents Dissolution

### 5.1 The Dual Nature of Project Dynamics

A Project that only changed would dissolve. If every change propagated without constraint, if every feedback loop amplified without dampening, if selection operated without retention—the Project would fragment into disconnected activities or converge prematurely on suboptimal solutions. Coherence mechanisms are what maintain viability through change.

Crucially, coherence mechanisms are not separate from evolution mechanisms. They are the same mechanism family operating in opposite polarity. Just as a vessel requires both an engine (to move) and a hull (to not sink), a Project requires both propagation (to evolve) and coherence (to not dissolve).

### 5.2 The Four Coherence Mechanisms

**Negative Feedback Regulation.** When the Project deviates from desired states, corrective action is triggered. Budget overruns trigger spending reviews. Schedule delays trigger replanning. Quality defects trigger process improvements. This is the homeostatic function of Projects—maintaining critical variables within viable ranges. Unlike cybernetic homeostasis, which maintains a fixed set point, Project homeostasis is allostatic: the set points themselves can shift as the Project evolves. A startup's "acceptable burn rate" changes as it approaches profitability.

**Resilience Capacity.** The Project absorbs shocks without transmitting them. Redundancy (multiple maintainers, backup systems), buffers (schedule slack, budget reserves), and modularity (isolated subsystems) prevent local failures from becoming global crises. When a key developer leaves, redundancy ensures continuity. When a supplier fails, buffer inventory prevents production halts. Resilience capacity is not free—it consumes resources that could otherwise be deployed toward the Project's goals—but its absence makes the Project brittle.

**Boundary Regulation.** The Project maintains the distinction between what is inside and what is outside. This is not a passive boundary; it requires active maintenance. Code review prevents low-quality contributions from entering the codebase. Onboarding processes ensure new members understand the Project's norms. Access controls prevent unauthorized modifications. Without Boundary Regulation, the Project's identity dissolves as it becomes indistinguishable from its environment.

**Reorganization.** After major disruption, the Project restructures rather than collapsing. A crisis forces governance reform. A failed product launch triggers strategic reorientation. An architectural collapse necessitates system redesign. Reorganization is not a failure of coherence; it is coherence operating at a higher level—abandoning a configuration that is no longer viable and establishing a new one.

### 5.3 The Coherence-Propagation Duality

The four coherence mechanisms correspond to the propagation mechanisms as duals:

| Propagation | Coherence | Relationship |
|------------|-----------|-------------|
| Cascade (change spreads) | Resilience Capacity (spread is contained) | Propagation vs. containment of change |
| Positive Feedback (change amplifies) | Negative Feedback Regulation (change is dampened) | Amplification vs. dampening |
| Selection (variants compete) | Boundary Regulation (boundary filters variants) | Open competition vs. gated entry |
| Phase Transition (sudden reorganization) | Reorganization (structured restructuring) | Disruption vs. structured response |

This duality is a fundamental insight: a Project does not need separate systems for "changing" and "staying coherent." The same mechanisms, tuned differently, produce both effects. This explains why Projects can be simultaneously adaptive and stable—the apparent paradox resolves when coherence and propagation are understood as polarities of the same underlying dynamics.

---

## 6 Configurations

### 6.1 Evolutionary Attractors

Project evolution does not proceed arbitrarily. Trajectories converge toward five stable Configurations—attractor states in the evolutionary state space. These are not "phases" in a lifecycle; they are basins of attraction toward which evolutionary dynamics naturally tend.

**Active.** The Project is evolving. All four primitives are operational. The Pattern is dynamically maintained. This is the default Configuration for any ongoing Project. Most Projects, most of the time, are in the Active Configuration.

**Closed.** The Project has achieved its Intention. Activity has ceased. The Boundary has closed. The Actors have disbanded. Unlike "Dead," Closed is an intentional termination—a successful conclusion. A completed bridge, a shipped product, a defended thesis.

**Dead.** The Project has lost viability. Resources are exhausted. Actors have departed. The Pattern has dissolved. Unlike "Closed," Dead is unintentional—a failure of viability. A startup that runs out of funding. An open-source project abandoned by its maintainers.

**New Active.** The Project has transformed. The Identity has changed—new Intention, restructured Pattern, redrawn Boundary—but viability is preserved. This is not a new Project; it is the same Project in a new Configuration. A company that pivots from one business model to another. A research program that shifts from one paradigm to another.

**Multiple Active.** The Project has forked. One Project has become multiple independent Projects, each with its own Identity, Pattern, and trajectory. An open-source fork. A corporate spin-off. A research group splitting into competing schools.

### 6.2 Configuration Transitions

Transitions between Configurations occur through discrete evolutionary events:

- **Emergence**: non-Project → Active. A conversation becomes a startup. An idea becomes a research program.
- **Completion**: Active → Closed. The goal is achieved. The work is done.
- **Collapse**: Active → Dead. Viability is lost. The Project ends unintentionally.
- **Transformation**: Active → New Active. Identity changes but viability continues.
- **Fork**: Active → Multiple Active. One Project becomes many.

These events are discrete, but the conditions that produce them accumulate gradually. A Project does not "suddenly" collapse; it drifts toward the Dead Configuration through accumulated viability loss until a threshold is crossed. A Project does not "suddenly" transform; it accumulates identity changes until the transformation event marks the crossing of a qualitative boundary. This is punctuated equilibrium applied to Projects: long periods of gradual change within a Configuration, punctuated by rapid transitions between Configurations.

---

## 7 Regulatory Stability

### 7.1 Neither Frozen Nor Dissolved

A Project that never changes is frozen—it cannot adapt to its environment, cannot respond to new opportunities, cannot correct its errors. A Project that changes without constraint dissolves—it loses its identity, fragments into unrelated activities, becomes indistinguishable from its environment.

Between these extremes lies regulatory stability: the Project changes continuously while maintaining its identity through coherence mechanisms. This is not a static equilibrium but a dynamic one—allostasis rather than homeostasis. The Project does not maintain a fixed state; it maintains the capacity to evolve. It does not preserve its components; it preserves its organizing relations.

### 7.2 The Governance Connection

Regulatory stability is maintained by governance—the regulatory cycle that monitors the Project's state, evaluates it against criteria, and modifies the regulatory system when needed [Paper 3]. Governance is not management (executing within rules) or control (correcting deviations from targets). It is the maintenance of the regulatory system itself. When governance functions, the Project maintains regulatory stability. When governance fails, the Project drifts toward dissolution—or, if governance over-constrains, toward frozen rigidity. This paper does not develop the governance theory in full; it establishes the evolutionary conditions that make governance necessary.

---

## 8 Implications

### 8.1 For Project Management

Project Management practices can be understood as institutionalized coherence mechanisms. Sprint retrospectives are Negative Feedback Regulation. Cross-training and documentation are Resilience Capacity. Code review and merge policies are Boundary Regulation. Post-mortems and reorganizations are—Reorganization. The theory provides a vocabulary for analyzing why these practices work (when they do) and why they fail (when they don't): they work when they successfully operationalize a coherence mechanism; they fail when they are performed ritualistically without actually regulating the Project's dynamics.

### 8.2 For Organizational Design

The distinction between Configurations provides a vocabulary for organizational diagnosis. Is this Project genuinely Active, or has it drifted into Dead without anyone acknowledging it? Is this transformation a New Active Configuration (identity change with continuity) or a Collapse followed by Emergence (death and rebirth)? Organizations that cannot distinguish between these states cannot govern their own evolution.

### 8.3 For Software Engineering

Lehman's Laws [CITATION REQUIRED] can be reinterpreted as special cases of the general evolution framework. L1 (Continuing Change) is the general property of Active Configuration. L2 (Increasing Complexity) is Entropic Drift. L3 (Self-Regulation) is Negative Feedback Regulation. L6 (Continuing Growth) is positive feedback from user expectations. The laws are not unique to software; they are manifestations of general Project dynamics in the software domain.

### 8.4 For Empirical Research

The theory generates falsifiable predictions. The Coherence-Propagation Duality predicts that Projects lacking any of the four coherence mechanisms will exhibit characteristic failure modes: Projects without Resilience Capacity will be brittle (small shocks cause collapse); Projects without Boundary Regulation will experience identity drift; Projects without Negative Feedback will oscillate unstably; Projects without Reorganization capacity will become rigid and unable to transform. These predictions can be tested through comparative case studies of Projects that succeeded and failed, with the theory providing the independent variables (presence or absence of each coherence mechanism) and the dependent variables (Configuration transitions).

---

## 9 Limitations

This paper presents a theoretical framework. It has not undergone independent empirical validation. The claims about coherence mechanisms, configuration transitions, and the Coherence-Propagation Duality are derived from the relational ontology [Paper 1] and from cross-domain analysis of Project cases, but they have not been tested through controlled comparison or longitudinal study.

The theory's five Configurations may not exhaust the space of possible Project states. Edge cases—Projects in indefinite hibernation, Projects that oscillate between Configurations, Projects that occupy intermediate states—may require additional theoretical refinement.

The theory's domain-independence claims, while supported by cross-domain analysis in the underlying research program, have not been empirically validated across a representative sample of domains. Construction Projects, software Projects, and research Projects may differ in ways that the current framework does not fully capture.

---

## 10 Conclusion

This paper has proposed a general theory of Project evolution. The central answer to the question "how can a Project undergo continuous change while preserving its identity?" is: through the continuity of organizing relations (Pattern), maintained by coherence mechanisms that are the dual of the very mechanisms that drive change.

Project evolution is state-space movement governed by drivers (external and internal), propagated by mechanisms (cascade, feedback, selection), stabilized by coherence (negative feedback, resilience, boundary regulation, reorganization), and convergent toward configurations (Active, Closed, Dead, New Active, Multiple Active). Evolution is path-dependent, non-linear, and punctuated—long periods of gradual change within configurations, brief transitions between them.

Project persistence is not the persistence of components. Every Actor can be replaced. Every artifact can be rewritten. Every constraint can be renegotiated. What persists is the organizing relations—the Pattern. This is the Ship of Theseus resolved for Projects: the ship is the same ship not because the planks are the same, but because the relations among the planks maintain continuity through change.

The theory unifies previously fragmented perspectives—software evolution, organizational change, evolutionary theory, cybernetics—as special cases of a single framework. It is domain-independent, falsifiable, and generative of empirical predictions. It establishes the evolutionary pillar of Project Theory, complementing the ontological pillar [Paper 1] and preparing the ground for the governance pillar [Paper 3].

> A Project is a dynamically maintained relational structure whose identity persists through the continuity of its organizing relations, not through the continuity of its material components. It evolves through lawful mechanisms toward stable configurations. It maintains coherence through the dual of the very mechanisms that drive its change.

---

## Figures

**Figure 1 — Dynamic Identity**
> Description: A Ship of Theseus diagram applied to Projects. On the left, the original Project with its Actors, Artifacts, and Constraints. On the right, the same Project after all components have been replaced. The Pattern (relational structure, shown as a network diagram connecting the components) remains continuous through time. Caption: "Project Identity persists through Pattern continuity, not component continuity."

**Figure 2 — Evolution Mechanisms**
> Description: A layered diagram showing Drivers → Mechanisms → State Change. External Drivers (environmental shifts) and Internal Drivers (entropic drift, self-modification, goal reconsideration) feed into three mechanisms: Cascade (chain propagation, A→B→C), Feedback (loops, positive and negative), and Selection (variation → evaluation → retention). The output is State(t+1). The State Equation is shown as an inset.

**Figure 3 — Configuration Transitions**
> Description: A state-space diagram showing five attractor basins: Active (largest, default), Closed, Dead, New Active, and Multiple Active. Arrows show possible transitions: Active → Closed (Completion), Active → Dead (Collapse), Active → New Active (Transformation), Active → Multiple Active (Fork). Non-Project → Active (Emergence). Each transition is labeled with the evolutionary event that triggers it.

**Figure 4 — Coherence-Propagation Duality**
> Description: A symmetric diagram. Left side: Propagation mechanisms (Cascade, Positive Feedback, Selection, Phase Transition). Right side: Coherence mechanisms (Resilience Capacity, Negative Feedback, Boundary Regulation, Reorganization). A central axis shows the polarity: each mechanism pair is the same mechanism operating in opposite directions. Caption: "Coherence mechanisms are the dual of propagation mechanisms. They are the same mechanism family operating in opposite polarities—one enables change, the other constrains it."

---

## References

[CITATION REQUIRED — Paper 1: A Relational Theory of Projects]
[CITATION REQUIRED — Lehman, M.M. Laws of Software Evolution. Proceedings of the IEEE.]
[CITATION REQUIRED — Tushman, M.L. & Romanelli, E. Organizational Evolution: A Metamorphosis Model of Convergence and Reorientation.]
[CITATION REQUIRED — Greiner, L. Evolution and Revolution as Organizations Grow. Harvard Business Review.]
[CITATION REQUIRED — Gould, S.J. & Eldredge, N. Punctuated Equilibria: The Tempo and Mode of Evolution Reconsidered. Paleobiology.]
[CITATION REQUIRED — Darwin, C. On the Origin of Species.]
[CITATION REQUIRED — Holland, J. Hidden Order: How Adaptation Builds Complexity.]
[CITATION REQUIRED — Kauffman, S. At Home in the Universe: The Search for the Laws of Self-Organization and Complexity.]
[CITATION REQUIRED — Wiener, N. Cybernetics: Or Control and Communication in the Animal and the Machine.]
[CITATION REQUIRED — Ashby, W.R. An Introduction to Cybernetics.]
[CITATION REQUIRED — Beer, S. Brain of the Firm.]
[CITATION REQUIRED — PMBOK Guide, Project Management Institute.]
[CITATION REQUIRED — Brooks, F. The Mythical Man-Month.]
[CITATION REQUIRED — Senge, P. The Fifth Discipline: The Art and Practice of the Learning Organization.]
[CITATION REQUIRED — Van de Ven, A.H. & Poole, M.S. Explaining Development and Change in Organizations. Academy of Management Review.]

---

> **English is authoritative. The Canonical Specification (`_Project Theory v1.0 Canonical.md`) remains the ultimate authority for all definitions and theorems.**
