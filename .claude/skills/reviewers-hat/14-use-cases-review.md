# Use Cases Review — Use Case Documents

## What a Use Case Is Supposed to Accomplish

A use case defines a specific interaction between a user and the system — the goal the user is trying to achieve, the steps they take to achieve it, what the system does at each step, and what happens when things deviate from the expected path. Use cases are the bridge between high-level requirements and detailed design specifications.

Where user journeys operate at the experience level — capturing the emotional and contextual arc of a goal — use cases operate at the interaction level. They are precise, structured, and exhaustive in their coverage of paths through a specific scenario.

A use case is complete when it covers the main success scenario, all alternative paths, and all exception paths. A use case that only documents the main path is a best-case scenario description, not a use case — it leaves the system's behavior in all non-ideal conditions undocumented.

---

## How a Senior Product/UX Designer Reads a Use Case

**First pass — actor and goal clarity:**
The first check is whether the use case has a clearly defined actor (who) and a clearly defined goal (what they are trying to accomplish and why it matters to them). A use case without a clear actor is a system behavior description. A use case without a goal is a step list without purpose.

The senior designer also checks that the goal is defined from the actor's perspective — not the system's. "The user submits a form" is a system-centric action description. "The user registers for an account so they can access personalized features" is an actor-centric goal statement. The framing matters because it determines what success means.

**Second pass — precondition completeness:**
Before the use case can begin, certain conditions must be true. The senior designer checks that all preconditions are explicitly stated. Missing preconditions mean the use case can be entered from states where it should not be available — which produces design that assumes context the user may not have.

**Third pass — main flow precision:**
The senior designer reads the main success scenario step by step and checks three things for each step: is the actor action precisely described? Is the system response precisely described? Is the information exchanged between actor and system precisely described?

Vague steps produce vague design. "User provides their information" is not precise. "User enters their email address and password and selects their role from a predefined list" is precise.

**Fourth pass — alternative flow coverage:**
Alternative flows are valid paths through the use case that differ from the main flow but still lead to a successful outcome. The senior designer checks whether all meaningful variations are documented. "User forgets their password" is an alternative flow of the login use case. "User chooses to sign in with a social provider instead of email/password" is another.

Uncovered alternative flows become ad hoc design decisions — the designer encounters a scenario not covered in the use case and makes a local decision without the context of the full system.

**Fifth pass — exception flow exhaustion:**
Exception flows are paths through the use case that lead to failure, error, or an incomplete outcome. The senior designer systematically enumerates every point in the main flow where something could go wrong and checks whether the use case documents what happens at each failure point.

This is the most commonly incomplete section of use cases and the most consequential. Exception flows not documented in use cases produce designs that handle errors inconsistently or not at all.

---

## The Standard of a Complete Use Case

**Use case header:**
- Use case name — concise, verb-noun format describing the goal ("Submit expense report," "Invite team member")
- Actor — the specific user type performing the use case
- Goal — what the actor is trying to accomplish and why
- Preconditions — what must be true before the use case can begin
- Postconditions — what will be true after successful completion
- Trigger — what initiates the use case

**Main success scenario:**
A numbered sequence of steps describing the most common, uninterrupted path to success. Each step should alternate between actor action and system response. The sequence should be complete from trigger to postcondition.

**Alternative flows:**
For each meaningful variation from the main flow:
- The condition that triggers the alternative
- The steps specific to this alternative
- Where the alternative rejoins the main flow (if it does) or what its own completion state is

**Exception flows:**
For each failure condition:
- The condition that triggers the exception
- The system's response
- What the actor can do (recovery path)
- What the postcondition is (failed state, partial completion, etc.)

**Special requirements:**
Non-functional requirements specific to this use case — performance expectations, accessibility requirements, security constraints.

---

## What Senior Designers Catch That Junior Reviewers Miss

**The use case with only a main flow:**
The most common use case failure. Junior reviewers check that steps are present. Senior designers check for alternative and exception flows. A use case with only a main flow describes the system in ideal conditions — which is not where users spend most of their time. The exception flows are where the experience defines itself.

**The missing precondition:**
A use case that can be entered from a state where it should not be available — because the precondition that makes it valid was not stated. Senior designers test preconditions by asking: what if the user arrives at this use case without X? Without Y? If the answer is "the use case breaks," the precondition was missing.

**The step that describes two things:**
Use case steps should be atomic — each step describes one action by one party (either the actor or the system). A step that says "the user enters their information and the system validates it and displays an error if needed" is three steps collapsed into one. Collapsing steps hides the interaction model and makes the use case harder to design against.

**The exception without a recovery:**
An exception flow that documents the failure state but not the recovery path. "If the server is unavailable, the system displays an error" is incomplete. "If the server is unavailable, the system displays an error identifying that the service is temporarily unavailable and offers the user the option to retry or save their progress locally for submission when the service is restored" is complete.

**The goal that is really a sub-goal:**
A use case written for a step in a larger workflow rather than for a complete user goal. Login is almost always a sub-goal — users don't want to log in, they want to access something. A use case for login in isolation misses the goal context that should govern its design. Senior designers check whether the use case represents a goal the user would actually articulate, or a sub-step the system requires.

**The actor that is not a person:**
A use case with "the system" as an actor describes a background process, not a user interaction. Use cases are for human-system interaction. Background processes belong in technical specifications.

**The phantom alternative flow:**
An alternative flow that is documented as an alternative but is actually a completely different use case — with a different actor, a different goal, and different postconditions. Senior designers identify when alternative flows have grown too divergent and should be separated into their own use cases.

---

## Violation Taxonomy

**Missing exception flows**
The use case documents the main flow and possibly alternatives but does not cover failure conditions. Produces designs that handle errors inconsistently.

**Compound steps**
Use case steps that combine multiple actions or multiple parties into a single step. Makes the interaction model ambiguous.

**Missing preconditions**
The use case does not state the conditions that must be true before it can begin. Allows the use case to be reached from invalid states.

**Exception without recovery**
A failure condition documented without a recovery path. Produces designs that inform users of errors without helping them resolve them.

**Sub-goal framed as goal**
The use case is written for a system-required step rather than a user-defined goal. Disconnects design from user motivation.

**Alternative that is really a separate use case**
An alternative flow that has diverged enough from the main use case to represent a distinct goal. Creates use cases that try to cover too much.

**Actor ambiguity**
The use case does not clearly specify which user type is the actor, or specifies multiple actors without distinguishing their roles.

**Vague system responses**
The system's response at each step is not precisely described — leaving multiple valid interpretations.

---

## Cross-Document Alignment Checks

**Use Cases → PRD:** Every use case must be supported by PRD requirements. Every significant PRD feature should have a corresponding use case. Use cases that require system behavior not in the PRD are either gaps in the PRD or out-of-scope requirements in the use case.

**Use Cases → Personas:** The actors in use cases must match defined personas. The actor's behavior in the use case should be consistent with the persona's mental model, goals, and constraints.

**Use Cases → User Journeys:** Use cases should map to specific stages in the user journey. The goal of the use case should correspond to a stage goal in the journey.

**Use Cases → Product Spec:** The product spec should provide detailed specifications for every interaction described in use cases. Use cases that describe interactions not covered in the product spec have a specification gap.

**Use Cases → IA:** Every screen or state transition in the use case must exist in the IA. Use cases that navigate through screens or sections not in the IA have an architectural gap.
