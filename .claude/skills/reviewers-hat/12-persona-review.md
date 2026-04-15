# Persona Review — Persona Documents

## What a Persona Document Is Supposed to Accomplish

A persona is a named, specific representation of a user type — built from research and used as a design decision tool. Its job is to make the abstract user concrete enough that the design team can ask "what would this person do?" and get a useful answer.

A persona is not a demographic profile. It is not a marketing segment. It is not a fictional character invented to give the team something to refer to. It is a research synthesis tool — the distillation of behavioral patterns, goals, mental models, and contextual factors observed across a segment of real users into a single representative archetype.

The failure mode that senior designers watch for most closely: personas that were created to seem user-centered rather than to be used as design tools. These personas are rich in detail, have names and photos, and are mounted on walls — and are never consulted during design decisions.

---

## How a Senior Product/UX Designer Reads a Persona Document

**First pass — research grounding:**
The first question is always: where did this persona come from? Every persona attribute should be traceable to research findings. A persona whose characteristics were invented by the product team, derived from assumptions, or copied from a template without research validation is a fabrication — and designing against a fabricated persona produces design decisions that are coherent with a fiction.

The senior designer looks for explicit research citations — "based on interviews with 12 enterprise administrators" — and for the absence of such citations, which is itself a finding.

**Second pass — behavioral definition:**
A persona is correctly defined by behavior, not by demographics. Age, gender, and job title are demographic attributes. Goals, behaviors, mental models, decision patterns, and contexts of use are behavioral attributes. The senior designer checks the ratio of behavioral to demographic content.

A persona that is primarily demographic — 35-year-old marketing manager, lives in a metro area, uses a smartphone — is not a design tool. It does not tell the designer how this person makes decisions, what they prioritize, how they think about the problem domain, or what they will do when they encounter the product.

**Third pass — goal hierarchy:**
The senior designer checks that goals are defined at the right level of abstraction. Personas must have goals at three levels:

- **Immediate goals** — what they are trying to accomplish in this specific interaction (complete a task, find specific information, resolve a problem)
- **End goals** — what they are trying to achieve with the product overall (be more efficient, reduce a specific type of error, manage a team more effectively)
- **Life goals** — the broader context that motivates their engagement (career advancement, business success, professional credibility)

Design decisions are made at the immediate goal level. They are validated at the end goal level. They are made meaningful at the life goal level. Personas that only define immediate goals produce designs that are technically correct but experientially flat.

**Fourth pass — pain point specificity:**
The senior designer checks whether pain points are specific enough to inform design decisions. "Frustrated by complex tools" is not a pain point — it is a description of a category. "Loses significant time each week manually reconciling data across two systems that do not integrate, causing end-of-month reporting to be a high-stress period" is a pain point — it is specific, contextual, and directly actionable.

**Fifth pass — usability as a design tool:**
The final check is whether this persona can actually be used during design decisions. The senior designer asks: if a designer holds up two possible design solutions and asks "which would this persona prefer and why?" — does the persona document provide enough information to answer that question? If it doesn't, the persona is decoration.

---

## The Standard of a Complete Persona Document

**Research foundation:**
- What research methods produced this persona?
- How many users does this persona represent?
- What criteria define membership in this segment?
- When was the research conducted?

**Identity and context:**
- Name and representative image (for human connection — not demographic description)
- Role and organizational context
- Context of use — where, when, and how they engage with products in this category
- Technical literacy and domain expertise level

**Goals — three levels:**
- Immediate interaction goals
- Product-level end goals
- Broader life or professional goals

**Behaviors:**
- How they currently accomplish the tasks this product addresses
- What tools they use and how
- What workarounds they have developed
- Frequency and intensity of engagement with this problem domain

**Mental model:**
- How they think about the problem domain
- What terminology they use
- What analogies they make to familiar experiences
- What expectations they bring from prior products

**Pain points:**
- Specific, contextualized frustrations with current approaches
- What causes errors, delays, or failures in their current workflow
- What they have tried that has not worked

**Motivations:**
- What drives engagement with this product category
- What success looks like from their perspective
- What they are trying to avoid as much as what they are trying to achieve

**Constraints:**
- Time constraints
- Technical constraints (device limitations, connectivity, system limitations)
- Organizational constraints (approval processes, role limitations, compliance requirements)
- Knowledge constraints (what they don't know that affects their behavior)

**Design implications:**
- What this persona requires from the design
- What this persona cannot tolerate in the design
- What this persona will not notice or care about
- What this persona will need help with

---

## What Senior Designers Catch That Junior Reviewers Miss

**The demographic persona:**
The most common persona failure. A persona defined primarily by age, gender, location, and job title is a marketing segment, not a design tool. Senior designers check the ratio of behavioral to demographic content. A correctly specified persona is primarily behavioral — the demographics are context, not definition.

**The superhuman persona:**
A persona that is simultaneously an expert user, a novice user, the primary buyer, the end user, and the technical administrator. Real users have defined roles and expertise levels. A persona that covers all of them is a catch-all that prevents design trade-offs — because every design decision can be justified by some attribute of the persona.

**The painless persona:**
A persona with vague or absent pain points. "Wants things to be easier" is not a pain point. It is a universal human preference. A persona without specific, contextual pain points cannot guide design toward solving the right problems.

**The aspirational persona:**
A persona that describes who the team wishes the users were, rather than who the research shows them to be. Senior designers test this by asking: does this persona have any characteristics that would make the design harder? Real users have limitations, constraints, and behaviors that complicate design. A persona with no complicating characteristics has been idealized.

**The persona that is really two personas:**
Some personas attempt to cover a segment that is actually two distinct segments with different behaviors and goals. The senior designer looks for internal contradictions in the persona — "is technically sophisticated" and "needs step-by-step guidance for basic tasks" in the same persona. Contradictions often signal that the persona is trying to cover two user types.

**The persona with no design implications:**
A persona document that ends with the persona description but draws no design conclusions. The persona exists but does not connect to design decisions. Senior designers check that every persona has explicit implications — what it requires, what it cannot tolerate.

**The persona that is never wrong:**
A persona whose constraints and limitations are not defined. What can this user not do? What do they not know? What will confuse them? A persona without limitations is not a real user — real users have gaps in knowledge, time, and capability that design must account for.

---

## Violation Taxonomy

**Fabricated persona**
A persona created without traceable research basis. May be coherent and detailed but represents the team's assumptions rather than observed user reality.

**Demographic definition**
A persona defined primarily by demographic attributes rather than behavioral ones. Not useful as a design tool.

**Vague pain points**
Pain points stated at a level of abstraction that does not inform design decisions. "Wants things to be simpler" is not actionable.

**Goal gap**
A persona missing one or more levels of the goal hierarchy. Immediate goals without end goals or life goals produce design decisions that are task-correct but experientially meaningless.

**Superhuman persona**
A persona that simultaneously represents multiple distinct user types. Prevents trade-off decisions.

**Aspirational persona**
A persona that represents the team's ideal user rather than research-based user reality.

**Missing design implications**
A persona that ends with description and draws no design conclusions.

**Contradictory attributes**
A persona with internal inconsistencies that indicate it is covering multiple distinct user segments.

---

## Cross-Document Alignment Checks

**Personas → User Analysis:** Every persona attribute must be traceable to the user analysis. Personas introduce nothing that the research did not find.

**Personas → BRD/PRD:** The user types referenced in business and product documents must have corresponding personas. If the PRD targets a user type that has no persona, design decisions for that user type are being made without a research-grounded tool.

**Personas → User Journeys:** Each user journey must be authored from the perspective of a specific persona. The persona's goals, mental model, and pain points must be visible in the journey's design.

**Personas → Use Cases:** Use cases should reference the persona who performs them. The persona's constraints and mental model should influence how the use case is written.
