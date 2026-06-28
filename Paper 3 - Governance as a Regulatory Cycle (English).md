# Governance as a Regulatory Cycle: A Relational Theory of Project Governance

**Paper 3 — Project Theory v1.0 Publication Program**

**Status:** Manuscript — Internal Review Ready

**Canonical Source:** `_Project Theory v1.0 Canonical.md` — all definitions, theorems, and conditions derive from this specification.

**Dependency:** Paper 1 (A Relational Theory of Projects), Paper 2 (Project Evolution) — assumes the ontology and evolution frameworks established therein.

---

## Abstract

Project governance is routinely conflated with authority, hierarchy, and management—who decides, who approves, who is accountable. This conflation obscures governance's actual function. This paper proposes a relational theory of Project governance in which governance is theorized as a continuous regulatory cycle—Sense → Judge → Act—that operates not on the Project's direct activities but on the regulatory system that governs those activities. The theory establishes five governability conditions (Observability, Coupling, Understanding, Authority, Learning) that must be satisfied for governance to be possible, and demonstrates that governance failure is precisely the failure of one or more of these conditions. It distinguishes governance from management (which executes decisions within established rules), from control (which corrects deviations from targets), and from authority (which is one implementation mechanism among many, not the function of governance itself). The theory explains why governance persists across radically different organizational forms—from BDFL open-source projects to corporate boards to distributed autonomous organizations—and why the same regulatory cycle appears in biological, cybernetic, and social systems. Governance is not the exercise of power; it is the maintenance of regulatory capacity. The paper concludes that a Project is governable if and only if its regulatory system can sustain the Sense → Judge → Act cycle, and that Project Management's traditional conflation of governance with authority has systematically obscured this distinction.

**Keywords:** Project governance, regulatory cycle, governability conditions, cybernetic governance, Sense-Judge-Act, regulatory capacity, relational governance

---

## 1 Introduction

Every Project must be governed. Yet what "governance" means in the context of Projects remains poorly theorized. The dominant traditions—corporate governance [CITATION REQUIRED], public governance [CITATION REQUIRED], and project governance [CITATION REQUIRED]—treat governance as a structure of authority: boards, steering committees, decision rights, accountability frameworks. Governance is who decides, who approves, who is accountable.

This paper argues that this conflation of governance with authority is a category error. Governance is not authority. Governance is not hierarchy. Governance is not management. Governance is the continual regulation of a Project's dynamics—the process by which the Project's regulatory system is observed, evaluated, and modified to maintain the Project's viability through continuous change.

The distinction matters. If governance is authority, then self-organizing Projects—open-source communities without formal hierarchy, Wikipedia with its distributed editing, markets with no central controller—cannot be governed. Yet they demonstrably are. Something is performing the governance function, even when authority structures are absent. What is it?

The answer proposed here is that governance is a regulatory cycle—Sense → Judge → Act—that operates on the Project's regulatory system: the rules, criteria, and structures that govern how the Project's work is done, evaluated, and modified. This cycle is not unique to Projects. A thermostat performs it. A market performs it through price mechanisms. The immune system performs it through pattern recognition and response. What distinguishes Project governance is not the cycle structure but its object: it regulates the regulatory system itself, not the Project's direct operations.

This reframing resolves several long-standing puzzles in governance research. It explains why governance can exist without formal authority (the cycle is performed by distributed actors). It explains why governance sometimes fails despite strong authority structures (the cycle is broken, not the authority). It explains why the same governance patterns appear across radically different domains (the cycle is domain-independent; only its implementation varies). And it separates governance from management—management executes decisions within established rules; governance determines the rules themselves.

The paper makes five contributions:

1. Governance is theorized as a continuous regulatory cycle rather than episodic decision-making.
2. The Sense → Judge → Act cycle is established as the minimal structure of any governance process.
3. Five governability conditions are identified as necessary and sufficient for governance to be possible.
4. Authority is repositioned as one implementation mechanism of governance, not governance itself.
5. The separation between governance, management, control, and authority is formally established.

---

## 2 Governance in Existing Literature

### 2.1 Corporate and Public Governance

Corporate governance research [CITATION REQUIRED — Berle & Means, Jensen & Meckling, Shleifer & Vishny] centers on the principal-agent problem: how do shareholders (principals) ensure that managers (agents) act in their interests? The answer typically involves boards, audit committees, and incentive structures. Public governance research [CITATION REQUIRED — Ostrom, Fukuyama, Bevir] addresses how collective decisions are made and enforced in polities. Both traditions treat governance as a problem of authority and accountability—who decides, who monitors, who sanctions.

These frameworks are powerful within their domains but do not generalize. An open-source project has no shareholders. A Wikipedia article has no board. A market has no accountability structure. Yet all are governed. Something is performing the governance function without the institutional apparatus that corporate and public governance research assumes.

### 2.2 Cybernetics and Control Theory

Cybernetics [CITATION REQUIRED — Wiener, Ashby, Beer] provides a vocabulary closer to the governance function: regulation, feedback, control, requisite variety. Ashby's Law [CITATION REQUIRED] establishes that a regulator must possess at least as much variety as the system it regulates. Beer's Viable System Model [CITATION REQUIRED] provides a five-subsystem regulatory architecture for ongoing organizations, with System 5 (Policy) serving as the highest governance function—setting identity and ultimate purpose.

Cybernetics captures the regulatory nature of governance but was designed for systems in general, not Projects in particular. It does not distinguish between regulating a Project's operations (management) and regulating the regulatory system (governance). This distinction—between first-order and second-order regulation—is the key to understanding why governance is not management and why it persists even when management structures are absent.

### 2.3 Project Governance

Project governance literature [CITATION REQUIRED — Turner, Müller, Too & Weaver] has largely imported corporate governance frameworks into the Project domain: project boards, steering committees, stage-gate reviews. The underlying assumption is that governance is an oversight function performed by a governing body distinct from the project team.

This assumption breaks down for Projects that lack a distinct governing body. Open-source Projects are governed by their contributors. Wikipedia is governed by its editors. Startups are governed by their founders, who are simultaneously the project team. The governance function exists in these cases, but it is not performed by a separate governance structure. It is performed as a regulatory activity distributed across the Project's Actors.

### 2.4 The Missing Question

What unifies these disparate traditions is that each assumes a particular governance implementation—boards, hierarchies, oversight bodies—and treats that implementation as governance itself. What is missing is an account of the governance function independent of any particular implementation. What does governance DO, regardless of who performs it or how it is structured? And what conditions must be satisfied for that function to be possible?

---

## 3 Governance as Regulation

### 3.1 The Functional Definition

Governance is the regulation of the regulatory system of a Project. Management executes decisions within established rules. Governance determines the rules themselves—and determines how the rules can be changed.

This is a functional definition, not an institutional one. It does not specify WHO performs governance. It does not specify HOW governance is structured. It specifies WHAT governance does: it maintains the regulatory system through which the Project's evolution is governed.

### 3.2 First-Order vs. Second-Order Regulation

A thermostat performs first-order regulation: it senses temperature, compares it to a set point, and activates heating or cooling to reduce the deviation. Management performs first-order regulation on Projects: it senses progress, compares it to the plan, and takes corrective action.

Governance performs second-order regulation: it regulates the regulator. It asks: is the set point correct? Are the criteria for deviation appropriate? Should the regulatory mechanism itself be modified? When a startup pivots from one business model to another, that is governance—the regulatory system (business model, metrics, decision criteria) is being changed. When an open-source project adopts a code of conduct, that is governance—the rules governing contributor behavior are being established. When a research program revises its methodology, that is governance—the criteria for what counts as valid evidence are being modified.

### 3.3 Why Regulation, Not Authority

If governance were authority, then its effectiveness would depend on the strength of the authority structure. But a BDFL (Benevolent Dictator For Life) can govern effectively despite having no formal authority—their governance operates through trust, expertise, and community consent. A corporate board can fail to govern despite having extensive formal authority—their governance fails because they cannot sense what is happening, cannot judge it against appropriate criteria, or cannot act effectively.

Governance effectiveness depends not on authority but on the integrity of the regulatory cycle. If the cycle can operate—if the governor can Sense, Judge, and Act—governance functions. If the cycle breaks, governance fails, regardless of how much formal authority the governor possesses.

---

## 4 The Regulatory Cycle

### 4.1 Sense, Judge, Act

The minimal structure of any governance process is a three-phase regulatory cycle:

**Sense.** The governor perceives the state of the regulatory system. What rules are in place? How are they being applied? What are their effects? Sensing requires observability—the relevant state must be accessible to the governor. A board that receives only curated reports has impaired sensing. A BDFL who reads every patch has complete sensing of code quality but may have no sensing of community morale.

**Judge.** The governor evaluates the perceived state against criteria. Are the current rules adequate? Should they be modified? Are there discrepancies between stated criteria and actual outcomes? Judging requires criteria—a Criterion against which the state is evaluated. A Criterion may be a goal, a policy, a rule, a quality standard, or a definition of done. Without a Criterion, judging is arbitrary. With a wrong Criterion, judging systematically produces wrong decisions—the Goodhart's Law problem: when a measure becomes a target, it ceases to be a good measure.

**Act.** The governor executes operations to modify the regulatory system. The irreducible operations are Set and Remove. Set establishes a new rule, constraint, or state. Remove eliminates an existing one. All governance actions—approve, reject, modify, delegate, escalate—are compositions of Set and Remove. Act requires coupling—the governor must have a direct interface to the variables that need to change. A board that can vote but cannot implement its decisions has impaired acting.

### 4.2 Cycle Closure

The cycle closes: Act changes the regulatory system → the next Sense perceives the new state → the cycle repeats. Without closure, governance is one-shot—a constitution written once and never revisited, a rule established and never evaluated. Closure enables learning: the governor sees the effects of its actions and adjusts.

Closure can break in multiple ways. Sense can break if observability is lost—the governor can no longer see what is happening. Judge can break if criteria become incoherent or contested. Act can break if coupling is lost—the governor's decisions no longer affect the system. When any phase breaks, governance fails, even if the other two phases continue to operate.

### 4.3 Universality of the Cycle

The Sense → Judge → Act cycle is not an invention of Project Theory. It is the same cycle that appears in cybernetic regulation [CITATION REQUIRED — Wiener], in the OODA loop [CITATION REQUIRED — Boyd], in the PDCA cycle [CITATION REQUIRED — Deming], in biological homeostasis [CITATION REQUIRED — Cannon], and in adaptive governance [CITATION REQUIRED — Folke]. What distinguishes Project governance is not the existence of the cycle but its object: it is applied to the regulatory system rather than to the regulated system.

This explains why the cycle appears universally despite radically different implementations. A thermostat implements Sense with a bimetallic strip, Judge with a mechanical comparator, and Act with a switch. A corporate board implements Sense with reports, Judge with deliberation, and Act with voting. The implementation differs; the cycle structure is invariant.

---

## 5 Conditions of Governability

### 5.1 The Five Conditions

Governance is possible if and only if five conditions are satisfied. These are not features of good governance; they are prerequisites for governance to exist at all.

**Observability.** The relevant state of the regulatory system must be accessible to the governor. Without observability, sensing is impossible. Observability can fail through information overload (too much data, no synthesis), information poverty (not enough data), information distortion (filtered or curated reports), or information irrelevance (measuring the wrong things).

**Coupling.** The governor must have a direct interface to the variables that matter. Without coupling, acting is impossible—the governor's decisions have no effect on the system. Coupling can fail through structural decoupling (the governor lacks authority over the relevant domain), through implementation failure (decisions are made but not executed), or through resistance (the governed refuse to comply).

**Understanding.** The governor must possess an adequate model of the regulatory system. Without understanding, judging is impossible—the governor cannot evaluate whether a given state is desirable or whether a proposed action will produce the intended effect. Understanding can fail through model inadequacy (the governor's model is wrong), through complexity exceeding cognitive capacity, or through environmental change (the system has changed faster than the governor's model has updated).

**Authority.** There must exist a source of normative constraint accepted by the governed. Without authority, the governor's actions, even when coupled, are ignored or resisted. Authority can derive from multiple sources: formal position, expertise, tradition, law, contract, consensus, or performance. The key is not the source but the acceptance: authority exists when the governed accept the governor's right to govern. This is why BDFLs can govern without formal authority—their governance is accepted—while some formally authorized boards cannot.

**Learning.** The governance system must be capable of modifying itself based on feedback. Without learning, governance cannot improve—it repeats the same errors, applies the same criteria to changed circumstances, and fails to adapt. Learning requires that the cycle close (Act → Sense feedback), that history be retained (Persistence), and that criteria be revisable (governance can modify its own Criterion).

### 5.2 Governance Failure

Governance fails when any of the five conditions ceases to be satisfied. The failure modes are specific and diagnosable:

- **Observability failure**: the governor cannot see. Information is absent, distorted, or overwhelming.
- **Coupling failure**: the governor cannot act. Decisions have no effect on the system.
- **Understanding failure**: the governor judges incorrectly. The model is wrong, the criteria are inappropriate.
- **Authority failure**: the governor is not accepted. Actions are resisted, ignored, or circumvented.
- **Learning failure**: the governor cannot improve. Errors repeat, adaptation stalls.

Crucially, governance failure is distinct from Project failure. A Project can succeed (achieve its Intention) despite governance failure—if the regulatory system happens to be adequate without modification. A Project can fail despite governance success—if the environment makes success impossible regardless of how well the Project is governed. This distinction prevents the common error of attributing all Project failures to governance failures.

---

## 6 Authority and Governance

### 6.1 Authority Is Implementation, Not Function

The conflation of governance with authority is the single largest obstacle to a general theory of governance. Authority is one mechanism by which the governance function can be implemented, but it is not the function itself.

Consider the variety of mechanisms by which governance can achieve compliance with its regulatory actions:

- **Authority**: the governor has the recognized right to decide, and the governed accept this right.
- **Incentives**: the governor structures rewards and penalties such that compliance is in the governed's self-interest.
- **Trust**: the governed comply because they believe in the governor's competence or good intentions.
- **Tradition**: the governed comply because "this is how it has always been done."
- **Consensus**: the governed comply because they participated in the decision.
- **Automation**: compliance is enforced by systems rather than by human acceptance—a smart contract, a CI/CD pipeline, an access control list.

Each of these mechanisms can achieve the same governance function—modifying the regulatory system—through different compliance pathways. Authority is one pathway. It is not the only one, and it is not always the most effective one.

This is why the five governability conditions specify "Authority" as a condition—there must be SOME source of normative constraint—rather than specifying a particular authority structure. A market achieves normative constraint through price incentives, not through anyone's authority. An immune system achieves it through chemical signals, not through anyone's authority. A DAO achieves it through smart contracts, not through anyone's authority. The function is the same; the mechanism varies.

### 6.2 Governance Survives Authority Change

If governance were identical to authority, then changing the authority structure would change governance. But governance persists through authority changes. When Linux moved from Linus's sole BDFL authority to a distributed maintainer model, the governance function—sensing code quality, judging patches against criteria, acting to accept or reject—continued. What changed was who performed the function and how, not whether the function was performed.

When a startup transitions from founder governance to board governance, the governance function continues—sensing market conditions, judging strategy against criteria, acting to reallocate resources. The authority structure changes; the regulatory cycle persists. This is possible precisely because governance is a function, not a structure. Structures can change; functions can persist as long as the conditions for their operation are maintained.

### 6.3 Governance Without Authority

The strongest test of this claim is governance without any identifiable authority at all. Wikipedia's content governance operates through emergent norms, community consensus, and algorithmic enforcement—there is no single authority governing Wikipedia's content. Markets govern resource allocation without any governor. Open-source projects govern code quality through peer review without any single authority figure. In each case, the Sense → Judge → Act cycle operates—but it is distributed across multiple actors, and the "authority" is not a person or structure but the process itself.

This does not mean authority is irrelevant. In Projects where decisions are contested, stakes are high, or coordination is complex, explicit authority structures reduce the cost of governance. But authority is a tool of governance, not governance itself. It is an implementation choice, not an ontological necessity.

---

## 7 Implications

### 7.1 For Project Management

Project Management practice conflates governance with management in ways that produce characteristic dysfunctions. Steering committees that "govern" by reviewing progress reports are performing management (sensing progress against plan) while neglecting governance (evaluating whether the plan itself is still appropriate). PMOs that enforce methodology compliance are performing administration, not governance. The theory provides a diagnostic vocabulary: if the Sense → Judge → Act cycle is operating on the Project's regulatory system, governance is present. If it is operating on the Project's operations, it is management. If it is not operating at all, the Project is ungoverned.

### 7.2 For Organizational Design

The five governability conditions provide a diagnostic framework for organizational governance failures. When a board makes systematically poor decisions, the failure is likely an Understanding failure (the board's model of the business is wrong) or an Observability failure (the board is receiving filtered information). When management ignores board directives, the failure is a Coupling failure (the board's decisions have no effect) or an Authority failure (management does not accept the board's right to govern). Diagnosing the specific condition that has failed enables targeted intervention rather than structural reorganization.

### 7.3 For Digital and Distributed Organizations

Distributed organizations—open-source communities, DAOs, remote-first companies—struggle with governance precisely because they lack the traditional authority structures that corporate governance assumes. The theory suggests that authority is not the obstacle; the obstacle is maintaining the five governability conditions without the institutional scaffolding that co-located organizations provide. Observability is harder when work is distributed. Coupling is harder when decisions are asynchronous. Authority is harder when legitimacy is not reinforced by physical presence. The governance function can be performed in distributed organizations—but the conditions for its operation must be deliberately maintained.

### 7.4 For Autonomous Systems

As AI Agents become capable of performing governance functions—sensing project state, judging against criteria, executing Set/Remove operations—the theory provides a framework for evaluating whether AI governance satisfies the five governability conditions. An AI that can Sense and Act but cannot be held accountable (Authority failure) or cannot explain its judgments (Understanding failure from the perspective of human stakeholders) is not a viable governor, regardless of its technical capability. The conditions are independent of the governor's substrate; they apply equally to human and AI governors.

---

## 8 Limitations

This paper presents a theoretical framework. The five governability conditions are derived from the relational ontology and the regulatory cycle; they have not been independently empirically validated. Case studies of governance failure could test the framework by examining whether observed governance failures correspond to specific condition failures.

The theory's claim that the Sense → Judge → Act cycle is the minimal structure of governance rests on the claim that no governance process can function with fewer than three phases. While this claim is logically defensible (sensing without judging is surveillance, judging without sensing is prejudice, sensing and judging without acting is impotence), empirical investigation of edge cases—fully automated governance, emergent governance in self-organizing systems—may reveal alternative structures.

The theory's separation of governance from authority may be challenged by governance systems where authority and governance are so deeply intertwined that separating them analytically appears to dissolve the phenomenon. Constitutional governance, for example, is governance OF authority—it regulates who has authority and how authority can be exercised. Whether this constitutes a distinct category or an instance of the general regulatory cycle applied to authority structures requires further theoretical development.

---

## 9 Conclusion

This paper has proposed a relational theory of Project governance. The central claim is that governance is not authority, not hierarchy, not management—it is the continual regulation of a Project's dynamics through the Sense → Judge → Act regulatory cycle, operating on the regulatory system that governs the Project's activities.

Governance is possible if and only if five conditions are satisfied: Observability (the relevant state can be sensed), Coupling (the governor has a direct interface to the variables that matter), Understanding (the governor possesses an adequate model), Authority (there exists a source of normative constraint), and Learning (the governance system can modify itself based on feedback). Governance failure is the failure of one or more of these conditions.

Authority is one implementation mechanism among many for achieving the governance function. Governance persists through authority changes, operates without formal authority in self-organizing systems, and follows the same regulatory cycle regardless of whether the governor is a BDFL, a board, a market, or an AI agent.

This framework resolves the long-standing conflation of governance with authority in Project studies. It provides a diagnostic vocabulary for governance failures. It explains why governance appears in systems without formal authority structures. And it establishes the governance pillar of Project Theory, complementing the ontological pillar [Paper 1] and the evolutionary pillar [Paper 2].

> Governance is not the exercise of power. It is the maintenance of regulatory capacity—the ability of a Project to observe, evaluate, and modify its own regulatory system so that it can continue to evolve without losing coherence.

---

## Figures

**Figure 1 — Governance as Regulation**
> Description: A layered diagram distinguishing two levels of regulation. The lower level shows a thermostat regulating temperature (first-order regulation). The upper level shows a hand adjusting the thermostat's set point (second-order regulation—governance). Labels: "Management = regulating the system. Governance = regulating the regulator." Below, a Project-level version: a project manager tracking progress against plan (management), and a governance body evaluating whether the plan itself should change (governance).

**Figure 2 — The Sense → Judge → Act Cycle**
> Description: A circular diagram with three phases—Sense, Judge, Act—connected by arrows forming a closed loop. Each phase is annotated: Sense (perceive regulatory system state), Judge (evaluate against Criterion), Act (execute Set/Remove operations). The loop closure is shown by an arrow from Act back to Sense. An outer ring shows the five Governability Conditions as prerequisites: Observability enables Sense; Understanding enables Judge; Coupling and Authority enable Act; Learning is enabled by the closed loop.

**Figure 3 — Governability Conditions**
> Description: A radar/spider diagram with five axes (Observability, Coupling, Understanding, Authority, Learning). Three overlaid polygons show: (1) Full governability—all five conditions satisfied, a large, balanced shape. (2) Partial governability—Coupling and Authority present but Observability, Understanding, and Learning compromised, a distorted shape. (3) Governance failure—all five conditions collapsed, a near-zero shape. Annotation: "Governance is possible only when all five conditions are satisfied. The shape of the polygon represents the governance system's capacity."

**Figure 4 — Governance Versus Authority**
> Description: A Venn diagram or table distinguishing three concepts. Left circle: Authority (who has the right to decide). Right circle: Management (who executes decisions). Center (encompassing both): Governance (who regulates the regulatory system). Below, a spectrum showing different implementations of the governance function: from BDFL (authority-based) to Market (incentive-based) to Immune System (signal-based). Caption: "Authority is one implementation of governance, not governance itself. The governance function persists across different implementation mechanisms."

---

## References

[CITATION REQUIRED — Paper 1: A Relational Theory of Projects]
[CITATION REQUIRED — Paper 2: Project Evolution: A Dynamic Theory of Project Change]
[CITATION REQUIRED — Berle, A. & Means, G. The Modern Corporation and Private Property.]
[CITATION REQUIRED — Jensen, M. & Meckling, W. Theory of the Firm: Managerial Behavior, Agency Costs and Ownership Structure.]
[CITATION REQUIRED — Shleifer, A. & Vishny, R. A Survey of Corporate Governance.]
[CITATION REQUIRED — Ostrom, E. Governing the Commons: The Evolution of Institutions for Collective Action.]
[CITATION REQUIRED — Fukuyama, F. What Is Governance?]
[CITATION REQUIRED — Bevir, M. Governance: A Very Short Introduction.]
[CITATION REQUIRED — Wiener, N. Cybernetics: Or Control and Communication in the Animal and the Machine.]
[CITATION REQUIRED — Ashby, W.R. An Introduction to Cybernetics.]
[CITATION REQUIRED — Beer, S. Brain of the Firm.]
[CITATION REQUIRED — Boyd, J. Patterns of Conflict. (OODA Loop)]
[CITATION REQUIRED — Deming, W.E. Out of the Crisis. (PDCA Cycle)]
[CITATION REQUIRED — Cannon, W.B. The Wisdom of the Body. (Homeostasis)]
[CITATION REQUIRED — Folke, C. et al. Adaptive Governance of Social-Ecological Systems.]
[CITATION REQUIRED — Turner, J.R. & Müller, R. On the Nature of the Project as a Temporary Organization.]
[CITATION REQUIRED — Too, E.G. & Weaver, P. The Management of Project Management: A Conceptual Framework for Project Governance.]
[CITATION REQUIRED — Goodhart, C.A.E. Problems of Monetary Management: The U.K. Experience. (Goodhart's Law)]
[CITATION REQUIRED — Luhmann, N. Organization and Decision.]

---

> **English is authoritative. The Canonical Specification (`_Project Theory v1.0 Canonical.md`) remains the ultimate authority for all definitions and theorems.**
