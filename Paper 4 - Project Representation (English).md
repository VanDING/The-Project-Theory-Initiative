# Project Representation: Why No Representation Is the Project

**Paper 4 — Project Theory v1.0 Publication Program**

**Status:** Manuscript — Internal Review Ready

**Canonical Source:** `_Project Theory v1.0 Canonical.md` — all definitions, theorems, and conditions derive from this specification.

**Dependency:** Paper 1 (A Relational Theory of Projects), Paper 2 (Project Evolution), Paper 3 (Governance as a Regulatory Cycle) — assumes the ontology, evolution, and governance frameworks established therein.

---

## Abstract

Projects are routinely conflated with their representations. A Git repository is mistaken for the codebase. A Linear board is mistaken for the work. A Gantt chart is mistaken for the schedule. This paper argues that no representation of a Project is the Project itself. Representations are operational projections—each preserves certain relational dimensions of the Project while necessarily discarding others. This partiality is not a design flaw; it is an ontological inevitability. The paper establishes a formal distinction between Projects (relational structures) and representations (operational projections), and demonstrates through comparative analysis of five widely-used products—Git, Linear, Notion, Figma, and Obsidian—that each product projects the Project onto a distinct subset of a five-dimensional representation space (T-A-K-E-M: Time, Action, Knowledge, Emergence, Meaning). No product covers all dimensions. No product can. The paper further establishes a Representation Iron Law: products may falsify or strengthen Project Theory through empirical stress-testing, but they may not introduce new ontological primitives. Product analysis is evidence; it is not theory construction. The conclusion is that representation diversity is not a market phenomenon to be resolved by better tools—it is a structural consequence of the ontology of Projects. The Project exists independently of every representation used to describe it.

**Keywords:** Project representation, projection principle, T-A-K-E-M space, representation theory, ontological partiality, knowledge representation, Project Theory

---

## 1 Introduction

Ask a software developer what their Project is, and they will show you a Git repository. Ask a project manager, and they will show you a Gantt chart or a Kanban board. Ask a researcher, and they will show you a lab notebook or a grant proposal. Ask a designer, and they will show you a Figma file.

None of these is the Project.

The conflation of Projects with their representations is perhaps the most pervasive category error in the study and practice of Projects. It leads to tool-centric thinking—the belief that improving the tool improves the Project. It leads to representation wars—arguments about which tool is better, as if the tool's completeness determined the Project's quality. It leads to the illusion that if only the right representation could be found, the Project would become fully visible, fully manageable, fully understood.

This paper argues that this illusion is not merely practically unachievable—it is ontologically impossible. No representation can completely capture a Project, because every representation is a projection: a selective mapping that preserves certain relational properties of the Project while necessarily discarding others. This partiality is not a design flaw to be corrected in future tools. It is a structural consequence of the ontology of Projects.

The paper makes five contributions:

1. A formal distinction between Projects (relational structures, as established in [Paper 1]) and representations (operational projections).
2. The Projection Principle: every representation preserves a subset of the Project's relational dimensions while discarding the rest.
3. Empirical demonstration through comparative analysis of five products—Git, Linear, Notion, Figma, Obsidian—that each represents a distinct subset of a five-dimensional space.
4. The Representation Iron Law: products may stress-test theory but may not generate ontology.
5. The conclusion that representation diversity is not a market failure but an ontological necessity.

---

## 2 Representation in Existing Literature

### 2.1 Knowledge Representation

Knowledge representation research [CITATION REQUIRED — Davis, Shrobe, Szolovits; Sowa; Brachman & Levesque] addresses how information about the world can be encoded in formal systems to enable reasoning. The fundamental tension is between expressiveness (how much of reality can be captured) and tractability (how efficiently the representation can be processed). Every knowledge representation formalism makes tradeoffs—first-order logic is expressive but undecidable; description logics are decidable but less expressive; property graphs are intuitive but lack formal semantics.

This tension is directly relevant to Project representation. A Git repository is highly expressive about history but intractable for understanding current work. A Linear board is highly tractable for understanding current work but inexpressive about history. The tradeoff is not between "good" and "bad" representations; it is between which dimensions of the Project are preserved and which are sacrificed.

### 2.2 Models and Information Systems

Model theory in information systems [CITATION REQUIRED — Wand & Weber; Guizzardi] establishes that a model is a selective abstraction of reality, constructed for a specific purpose. A map is not the territory; it preserves spatial relations while discarding elevation, vegetation, and weather. A database schema is not the organization; it preserves structural relations while discarding culture, power dynamics, and tacit knowledge.

Applied to Projects: a work breakdown structure preserves task dependencies while discarding the social dynamics of the team. A risk register preserves quantified uncertainties while discarding the qualitative experience of uncertainty. Every representation abstracts—and abstraction is selection.

### 2.3 Digital Workspaces and CSCW

Computer-Supported Cooperative Work (CSCW) research [CITATION REQUIRED — Schmidt & Bannon; Ackerman] has long recognized that digital representations of work are partial. The "articulation work" required to make representations function—the gap between what the system represents and what actually happens—is not a failure of the system but a feature of work itself. Representations are resources for coordination, not mirrors of reality.

### 2.4 The Missing Distinction

What unifies these traditions is the recognition that representations are partial. What they lack is a theory of WHY representations of Projects must be partial. The answer proposed here is: because Projects are relational structures constituted by seven ontological elements [Paper 1], and any representation must select a subset of these elements and a subset of their relations to represent. The selection is unavoidable; the partiality is ontological, not practical.

---

## 3 Representation as Projection

### 3.1 The Ontological Distinction

A Project, as established in the relational ontology [Paper 1], is a dynamically maintained organizational pattern constituted by Actor, Intention, Activity, and Constraint, bounded by Boundary, structured by emergent Pattern, and recognized by an observer through Recognition. This is what a Project IS.

A representation of a Project is an operational artifact—a plan, a board, a repository, a document, a dashboard—that selectively maps a subset of the Project's ontological elements onto a medium (digital or physical) for a specific purpose (coordination, memory, analysis, communication).

The distinction is ontological, not practical. A representation is not an "imperfect" or "incomplete" version of the Project—as if a better tool could eventually capture the Project fully. A representation is a different kind of thing: it is a projection, and a projection is defined by what it discards as much as by what it preserves.

### 3.2 The Geometry of Projection

Consider a three-dimensional object—a sphere. A photograph of the sphere is a two-dimensional projection. It preserves certain spatial relations (the circular outline, the shading that suggests curvature) while discarding others (depth, the back surface, the interior). No single two-dimensional projection can capture the full three-dimensional object. But multiple projections—from different angles, at different resolutions, in different spectra—can collectively provide a richer understanding than any single projection.

This is the geometry of Project representation. A Project is a multidimensional relational structure. Any representation projects it onto a lower-dimensional space—a Git repository onto a one-dimensional time axis (commit history), a Linear board onto a two-dimensional state-time plane (status over cycles), a Notion workspace onto a networked knowledge space. Each projection preserves some relations and discards others. No projection captures the whole.

### 3.3 The Projection Principle

Formally stated:

> **The Projection Principle.** Every representation R of a Project P is a function f: P → R that maps a subset of P's ontological elements and relations onto a representational medium. The function f is necessarily non-injective and non-surjective with respect to P's full ontological structure. The image of f is the representation; the kernel of f (what is discarded) is the representation's blind spot.

The blind spot is not a defect. It is the price of representation. A representation that attempted to preserve everything would be the Project itself—which is not a representation but the thing represented.

### 3.4 Why Representation Partiality Is Necessary

Representation partiality follows from three structural facts about Projects:

1. **Dimensionality.** A Project's state space has at least seven dimensions [Paper 2]. Human cognitive capacity and computational tractability limit how many dimensions can be simultaneously represented. Selection is unavoidable.

2. **Relational density.** The relations among a Project's elements—who is coordinating with whom, which activities depend on which constraints, how the Pattern is shifting—are too numerous and too dynamic to be exhaustively represented. Every representation must select which relations to make visible.

3. **Observer-dependence.** Recognition—the judgment that a configuration IS a Project—is observer-dependent [Paper 1]. Different observers care about different aspects of the Project. A funder cares about Constraints and progress toward Intention. A contributor cares about Activity and coordination. A user cares about deliverables and quality. Each observer needs a different projection, optimized for their concerns.

---

## 4 Representation Diversity

### 4.1 Why Different Representations Exist

If representation partiality follows from Project ontology, then representation diversity follows from the plurality of purposes for which Projects are represented. No single purpose requires all dimensions; therefore no single representation serves all purposes. The market for Project tools is not a market competing to find the "best" representation. It is an ecosystem of projections, each optimized for a different subset of dimensions and a different set of purposes.

### 4.2 The Dimensions of Representation

Comparative analysis of five widely-used products reveals that Project representations vary along at least five irreducible dimensions:

**T (Time).** Representations that emphasize history, evolution, and change over time. Git is the paradigmatic example: every commit is a complete snapshot, the DAG encodes causal time, and the Project is its history. Time representations excel at traceability, accountability, and understanding how the present state emerged from past states. They are weak at representing the present state of work or the future direction of the Project.

**A (Action).** Representations that emphasize execution, workflow, and current work. Linear is the paradigmatic example: every issue has a state, an assignee, and a priority; the Cycle structures time into rhythmic iterations. Action representations excel at coordination, visibility, and getting work done. They are weak at representing history, knowledge, or emergence.

**K (Knowledge).** Representations that emphasize information, connection, and structured understanding. Notion is the paradigmatic example: Pages, Databases, and Links form a knowledge graph; Blocks dissolve the boundary between content and structure. Knowledge representations excel at retrieval, organization, and making information findable. They are weak at representing workflow, history, or temporal dynamics.

**E (Emergence).** Representations that emphasize spontaneous order, co-creation, and conditions that enable complex outcomes. Figma is the paradigmatic example: the infinite canvas enables spatial freedom; real-time multiplayer enables synchronous co-creation; Components enable consistency through structure rather than process. Emergence representations excel at creativity, exploration, and enabling outcomes that cannot be pre-specified. They are weak at representing process, governance, or completion.

**M (Meaning).** Representations that emphasize networked thought, subjective understanding, and the construction of insight through connection. Obsidian is the paradigmatic example: Notes and Links form a personal knowledge network; the Graph View reveals emergent structure; local-first plain-text ensures thought ownership. Meaning representations excel at personal understanding, serendipitous discovery, and the long-term development of ideas. They are weak at representing action, coordination, or governance.

### 4.3 The T-A-K-E-M Space

These five dimensions define a representation space. Every Project tool, method, or system occupies a region in this space—strong on some dimensions, weak on others. No tool occupies all dimensions simultaneously. No tool can. The representation space is not an empirical discovery to be validated by surveying more tools; it is a theoretical consequence of the relational ontology. The five dimensions correspond to five irreducible aspects of Projects: what happened (Time), what is happening (Action), what we know (Knowledge), what emerges (Emergence), and what it means (Meaning).

The space may not be complete. Future analysis may reveal additional dimensions. But the principle holds regardless of the number of dimensions: representation diversity is structural, not contingent.

---

## 5 Comparative Evidence

### 5.1 Methodological Note

The following analysis uses five products—Git, Linear, Notion, Figma, and Obsidian—as empirical illustrations of the Projection Principle. The products are not the source of the theory; they are evidence that tests it. The direction of reasoning is: theory → prediction → product analysis confirms or challenges. It is not: product analysis → pattern extraction → theory. This is the Representation Iron Law in methodological form.

### 5.2 Git: Projection onto Time

Git represents a Project as an immutable, content-addressable directed acyclic graph of complete state snapshots [CITATION REQUIRED — Chacon & Straub]. The fundamental operation is the commit—a snapshot of the entire Project state at a moment in time. Identity is derived from content (SHA hash), not assigned. History is sacred—the past cannot be rewritten.

Git's projection preserves history with extraordinary fidelity. Every state change is recorded. Every Actor is associated with their contributions. The causal structure of change is encoded in the DAG. But Git's projection discards almost everything else. Intention appears only in commit messages—optional, retrospective, unstructured. Governance is entirely external—Git provides no mechanism for who can merge, who can approve, what criteria apply. Current work is invisible—the working tree is transient, rebuildable from history. Coordination exists only as the sequence of individual actions.

Git is not a "partial" representation because it is incomplete. It is partial because it chooses to preserve Time at the expense of Action, Knowledge, Emergence, and Meaning. This choice is not a failure. It is precisely what makes Git powerful: by committing fully to one dimension, it achieves integrity, verifiability, and distributability that no multi-dimensional tool could match.

### 5.3 Linear: Projection onto Action

Linear represents a Project as a continuous flow of explicitly-stated, individually-owned, cyclically-paced work [CITATION REQUIRED — Linear Method]. The fundamental operation is the Issue—a work item with state, assignee, priority, and cycle membership. Time is structured into rhythmic Cycles. Coordination is achieved through shared visibility of state.

Linear's projection preserves Action with extraordinary fidelity. Who is doing what, in what state, by when—all are immediately visible. The workflow state machine provides a shared vocabulary for coordination. The Cycle rhythm creates predictable cadence. But Linear's projection discards history beyond the current cycle. Knowledge is fragmented across Issues rather than networked. Emergence is constrained by the workflow structure—exploratory work fits poorly into Issues and Cycles. Meaning is implicit in Issue descriptions rather than constructed through connection.

### 5.4 Notion: Projection onto Knowledge

Notion represents a Project as a graph of connected, typed, freely-organizable knowledge blocks [CITATION REQUIRED — Notion]. The fundamental operation is the Block—a universal atom that can be text, a to-do, a database, an embed. Pages can be documents AND databases simultaneously. Backlinks create bidirectional coherence.

Notion's projection preserves Knowledge with extraordinary flexibility. Any information can be structured, restructured, and connected. The Page-Database duality dissolves the boundary between unstructured documents and structured data. But Notion's projection discards workflow—there is no state machine, no assignment enforcement, no Cycle rhythm. History exists as page revisions but is not central to the representation. Governance is entirely external—permissions are structural, not regulatory.

### 5.5 Figma: Projection onto Emergence

Figma represents a Project as an infinite canvas where multiple actors co-create in real-time through reusable components [CITATION REQUIRED — Figma]. The fundamental operation is the Edit—every modification is immediately visible to all collaborators. There is no save button—only the present state. Components provide consistency through single-source-of-truth propagation.

Figma's projection preserves Emergence with extraordinary fidelity. Complex, coherent visual outcomes arise from the conditions the tool creates—infinite space, real-time presence, component-based consistency—rather than from explicit process. But Figma's projection discards history beyond 30 days. There is no workflow, no task assignment, no notion of completion. Governance is absent—anyone with access can edit anything. Knowledge is embedded in the visual arrangement rather than being explicitly networked.

### 5.6 Obsidian: Projection onto Meaning

Obsidian represents a Project as a personal network of linked notes where meaning emerges from connection [CITATION REQUIRED — Obsidian]. The fundamental operation is the Link—a `[[wikilink]]` that costs almost nothing to create. The Graph View reveals emergent structure. Local-first plain-text ensures thought ownership.

Obsidian's projection preserves Meaning with extraordinary depth. Ideas connect, recombine, and generate new understanding. The thinker owns their thoughts—no proprietary format, no cloud dependency. But Obsidian's projection discards Action entirely—there is no task management, no workflow, no assignment. Collaboration is secondary. Governance is the thinker's own mental process—entirely internalized.

### 5.7 The Pattern Across Products

Across all five products, a consistent pattern emerges. Each product:

1. Selects 1-2 dimensions of the T-A-K-E-M space to represent fully.
2. Achieves extraordinary capability in those dimensions.
3. Sacrifices the remaining dimensions—treating them as external, optional, or invisible.
4. Embodies a philosophy about what a Project fundamentally IS.

This pattern is not a market segmentation strategy. It is the Projection Principle in operation. The products are not competing to be the best representation of Projects. They are different projections—each valid, each partial, each optimized for a different purpose. The question is not "which tool is best?" but "which dimensions does this Project need represented, for which purpose, at what fidelity?"

---

## 6 Historical Validation

### 6.1 Representation Diversity Before Software

The diversity of Project representations is not a consequence of software. It appears throughout history, in Projects that long predate digital tools. This historical evidence confirms that representation partiality follows from Project ontology, not from software design.

**Linux Kernel (1991–present).** The Linux Project is represented through multiple media simultaneously: kernel mailing list archives (Time), maintainer hierarchy and patch submission guidelines (Action), kernel documentation (Knowledge), the emergent community structure (Emergence), and the shared identity of "the Linux community" (Meaning). No single representation captures the Project; the Project exists across all of them.

**Apollo Program (1961–1972).** Apollo was represented through mission plans and checklists (Action), engineering documentation and technical reports (Knowledge), the physical spacecraft and launch infrastructure (Emergence—the conditions that made the outcome possible), and the national narrative of "landing a man on the moon" (Meaning). The representations were distributed across media, organizations, and purposes—and the Project was none of them individually.

**Wikipedia (2001–present).** Wikipedia is represented through article revision histories (Time), the editing interface and community policies (Action), the interlinked knowledge graph of articles (Knowledge), the emergent norms and governance structures (Emergence), and the mission of "free knowledge for everyone" (Meaning). Each representation captures a different aspect; the Project is their intersection.

**Medieval Cathedrals (12th–16th centuries).** Cathedral construction Projects were represented through architectural plans and drawings (Action, Knowledge), the physical building as it emerged (Emergence), the liturgical and theological purpose (Meaning), and the institutional continuity of the Church across generations of builders (Time). The representations spanned centuries, media, and institutions—and no single representation contained the Project.

### 6.2 The Invariant

The invariant across all historical cases is that Projects are always represented through multiple, partial, complementary representations. No historical Project has ever been fully captured by a single representation. This is not because historical tools were primitive. It is because representation partiality is an ontological property of Projects, not a technological limitation.

---

## 7 The Representation Iron Law

### 7.1 Statement

The analysis of the five products and four historical cases converges on a principle that constrains the relationship between representations and theory:

> **The Representation Iron Law.** Products may falsify or strengthen Project Theory through empirical stress-testing, but they may not introduce new ontological primitives. If a product appears to reveal a new dimension of Project representation, that dimension must survive independent theoretical validation—derivable from the relational ontology or established through the same irreducibility and cross-domain tests as the existing elements—before it can be incorporated into the ontology.

### 7.2 Rationale

The Iron Law prevents a specific category error: mistaking a representation choice for an ontological discovery. If Git makes history first-class, does that mean Time is an ontological primitive of Projects—or that Git has chosen to represent Projects through Time? The answer matters. If every product's design choices were treated as ontological discoveries, the ontology would expand without bound, and contradictory "primitives" from different products would accumulate without resolution.

The Iron Law establishes the correct direction of reasoning: theory → representation → product, not product → pattern → theory. Products are empirical stress-tests of theory. They are not the source of theory. This is the same relationship that holds between physics and engineering: a bridge may test the principles of mechanics, but no bridge design introduces new laws of physics.

### 7.3 Implications for T-A-K-E-M

The T-A-K-E-M space is subject to the Iron Law. The five dimensions were identified through comparative product analysis, but they are not "derived from" the products. They are theoretical constructs that organize the observed diversity of representations. If a sixth product appeared to reveal a sixth dimension, that dimension would need to survive: (a) derivation from the relational ontology, (b) irreducibility testing (can it be reduced to a combination of existing dimensions?), and (c) cross-domain validation (does it appear in non-software, historical, and AI-native Projects?). Only then could it be incorporated.

---

## 8 Implications

### 8.1 For Project Management

Project Management practice has historically treated certain representations—Gantt charts, work breakdown structures, risk registers—as "the Project" rather than as projections of the Project. The consequence is that when the representation diverges from reality—as it always does—the response is to update the representation rather than to question whether the representation captures the right dimensions. The theory suggests a different approach: for any given Project purpose, ask which dimensions need to be represented at what fidelity, select representations accordingly, and treat the divergence between representations as information about what is being missed, not as noise to be eliminated.

### 8.2 For Tool Design

The theory challenges the ambition of "unified" or "complete" Project tools. A tool that attempted to represent all dimensions simultaneously would suffer from the dimensionality problem: each dimension requires different primitives, different interaction models, different temporal structures. The result would be a tool that does everything poorly rather than one thing well. The better strategy is: choose which dimensions to represent, optimize ruthlessly for those, and provide clean interfaces to other tools that represent the remaining dimensions. A Project's representation is not a single tool; it is an ecosystem of complementary projections.

### 8.3 For Knowledge Systems

The distinction between Knowledge (K) and Meaning (M) dimensions has particular significance for knowledge management. Notion represents Knowledge—structured, connected, retrievable information. Obsidian represents Meaning—the subjective construction of understanding through networked thought. The difference is not that one tool is "better for knowledge work." It is that Knowledge and Meaning are different dimensions of Projects, requiring different representational primitives. Knowledge can be shared; Meaning is personal. Knowledge can be structured; Meaning emerges. A Project that only represents Knowledge will accumulate information without generating insight. A Project that only represents Meaning will generate insight that cannot be shared.

### 8.4 For Empirical Research

The theory generates falsifiable predictions. If representation diversity follows from Project ontology, then (a) any new Project tool will occupy a specific region in the T-A-K-E-M space, (b) its strengths and weaknesses will be predictable from its dimensional profile, and (c) it will not achieve excellence in dimensions it does not represent. If a tool achieves excellence in a dimension it does not represent, the dimensional model is challenged. If a tool successfully represents all dimensions simultaneously, the Projection Principle is challenged.

---

## 9 Limitations

This paper presents a theoretical framework with illustrative empirical evidence. The five-product analysis demonstrates the Projection Principle but does not exhaustively test it. A systematic survey of Project tools across domains—including enterprise tools (Jira, Asana, Monday.com), specialized tools (CAD, BIM, laboratory information systems), and AI-native tools (Claude Code, Cursor, Devin)—would strengthen or constrain the claims about T-A-K-E-M completeness.

The historical validation is illustrative rather than systematic. A rigorous historical study of representation diversity across civilizations and eras would test the claim that representation partiality is an invariant property of Projects rather than a feature of digital tools.

The T-A-K-E-M space is proposed as having five dimensions. The Iron Law requires that claims of additional dimensions survive independent theoretical validation. The possibility that T-A-K-E-M is incomplete is acknowledged and encoded in the framework itself.

---

## 10 Conclusion

This paper has argued that no representation of a Project is the Project itself. Representations are projections—operational artifacts that selectively preserve certain relational dimensions of the Project while necessarily discarding others. This partiality is not a design flaw to be corrected; it is a structural consequence of the ontology of Projects.

The paper has established the Projection Principle: every representation is a function that maps a subset of a Project's ontological elements onto a representational medium, and the function's kernel—what is discarded—is the representation's blind spot. Through comparative analysis of five products (Git, Linear, Notion, Figma, Obsidian) and four historical cases (Linux, Apollo, Wikipedia, cathedrals), it has demonstrated that representation diversity is not a market phenomenon but an ontological necessity.

The Representation Iron Law establishes the correct direction of reasoning: products are evidence that tests theory; they are not the source of theory. The T-A-K-E-M space is a theoretical construct that organizes the observed diversity of representations, not an empirical finding derived from surveying tools.

The conclusion is that the Project exists independently of every representation used to describe it. To mistake a Git repository, a Linear board, a Notion workspace, a Figma file, or an Obsidian vault for the Project is to mistake the map for the territory, the photograph for the person, the projection for the thing projected.

> Every representation of a Project is a projection. No projection is the Project. The Project exists in the space between its representations—in the relational structure that no single representation can fully capture, but that every representation partially reveals.

---

## Figures

**Figure 1 — Project Versus Representation**
> Description: A diagram showing the distinction. Left: a geometric shape labeled "Project: 7-dimensional relational structure" with labels for the seven ontological elements (Actor, Intention, Activity, Constraint, Boundary, Pattern, Recognition). Right: a projection of the shape onto a 2D plane, labeled "Representation: partial projection." Arrows indicate the mapping from Project to representation, with annotations showing which dimensions are preserved and which are discarded. Caption: "A representation is a projection. It preserves some dimensions of the Project while necessarily discarding others."

**Figure 2 — The Projection Principle**
> Description: The same geometric shape (the Project) with multiple projections onto different planes, each capturing different aspects. One projection preserves the outline (Time), one preserves the internal structure (Action), one preserves the labels (Knowledge), one preserves the surface texture (Emergence), one preserves the shadow (Meaning). Caption: "Multiple representations, each capturing different dimensions. No single representation captures the whole."

**Figure 3 — Comparative Representation Space**
> Description: A five-axis radar chart showing the T-A-K-E-M dimensions. Five data points (Git, Linear, Notion, Figma, Obsidian) are plotted, each showing high values on 1-2 dimensions and low values on the others. Git peaks at T. Linear peaks at A. Notion peaks at K. Figma peaks at E. Obsidian peaks at M. Annotation: "Each product represents a different subset of the T-A-K-E-M space. No product covers all dimensions."

**Figure 4 — Historical Validation**
> Description: Four panels showing historical Projects: Linux (kernel mailing list archive + maintainer hierarchy), Apollo (mission control boards + engineering documents), Wikipedia (revision history + community policies), Cathedral (architectural plans + physical building). Each panel annotates which T-A-K-E-M dimensions are represented by which artifact. Caption: "Representation diversity predates software. It is an ontological property of Projects, not a technological limitation."

---

## References

[CITATION REQUIRED — Paper 1: A Relational Theory of Projects]
[CITATION REQUIRED — Paper 2: Project Evolution: A Dynamic Theory of Project Change]
[CITATION REQUIRED — Paper 3: Governance as a Regulatory Cycle]
[CITATION REQUIRED — Davis, R., Shrobe, H., & Szolovits, P. What Is a Knowledge Representation? AI Magazine.]
[CITATION REQUIRED — Sowa, J.F. Knowledge Representation: Logical, Philosophical, and Computational Foundations.]
[CITATION REQUIRED — Brachman, R. & Levesque, H. Knowledge Representation and Reasoning.]
[CITATION REQUIRED — Wand, Y. & Weber, R. On the Deep Structure of Information Systems. Information Systems Journal.]
[CITATION REQUIRED — Guizzardi, G. Ontological Foundations for Structural Conceptual Models.]
[CITATION REQUIRED — Schmidt, K. & Bannon, L. Taking CSCW Seriously. Computer Supported Cooperative Work.]
[CITATION REQUIRED — Ackerman, M.S. The Intellectual Challenge of CSCW. Human-Computer Interaction.]
[CITATION REQUIRED — Chacon, S. & Straub, B. Pro Git.]
[CITATION REQUIRED — Linear Method. Linear.]
[CITATION REQUIRED — Notion. Notion.]
[CITATION REQUIRED — Figma. Figma.]
[CITATION REQUIRED — Obsidian. Obsidian.]
[CITATION REQUIRED — Raymond, E.S. The Cathedral and the Bazaar. (Linux)]
[CITATION REQUIRED — Murray, C. & Cox, C.B. Apollo: The Race to the Moon.]
[CITATION REQUIRED — Wikipedia. Wikipedia.]
[CITATION REQUIRED — Scott, R.A. The Gothic Enterprise: A Guide to Understanding the Medieval Cathedral.]

---

> **English is authoritative. The Canonical Specification (`_Project Theory v1.0 Canonical.md`) remains the ultimate authority for all definitions and theorems.**
