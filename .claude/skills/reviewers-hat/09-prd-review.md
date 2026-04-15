# PRD Review — Product Requirements Document

## What a PRD Is Supposed to Accomplish

A Product Requirements Document translates business requirements into product requirements. Where the BRD defines the problem, the PRD defines what the product must do to solve that problem — the scope, the features, the functional requirements, and the non-functional requirements that constrain how those features must work.

The PRD is the primary working document for the design team. It is what designers use to understand what they are designing and why. A PRD that is incomplete, ambiguous, or internally contradictory produces exactly the same kind of design work — incomplete, ambiguous, and contradictory.

The PRD's job is to be a complete enough specification that the design team can make design decisions without needing to ask the product manager for clarification at every step. If the design team is frequently returning to the PM for clarification on things that should be in the PRD, the PRD is incomplete.

---

## How a Senior Product/UX Designer Reads a PRD

**First pass — scope coherence:**
The senior designer's opening question is: does the scope of this PRD match the problem defined in the BRD? Not whether it is larger or smaller — whether it is coherent with the original intent. A PRD that has expanded scope without explanation, or that has narrowed scope without acknowledging what has been deferred, has lost its grounding.

The designer also checks whether the scope is internally coherent — does the set of features described form a complete, consistent user experience, or are there gaps between features that would leave users stranded in the middle of a workflow?

**Second pass — requirement quality:**
Every requirement is evaluated against the SMART standard — Specific, Measurable, Achievable, Relevant, Time-bound. A requirement that fails any of these criteria is not an actionable requirement.

The senior designer also distinguishes between functional requirements (what the product must do) and non-functional requirements (how the product must do it — performance, security, accessibility, reliability). Both must be present. A PRD that covers only functional requirements has left half the specification incomplete.

**Third pass — user scenario coverage:**
The senior designer reads the PRD and mentally walks through user scenarios. For each feature defined, they ask: who uses this, when, why, and what happens before and after? If the PRD cannot answer these questions, the feature is not fully specified.

This pass catches features that are defined in isolation without considering how they connect to each other — which produces designs that are internally correct but experientially disconnected.

**Fourth pass — edge case accounting:**
Every feature has edge cases — conditions that are rare but possible, and that the product must handle. The senior designer reads each feature and asks: what happens at the boundaries? What happens when the user has no data? When the user has too much data? When the action fails? When the user is not authorized?

Edge cases that are not in the PRD will not be designed for — they will be encountered in QA or production as bugs, which is significantly more expensive than designing for them upfront.

**Fifth pass — design constraint identification:**
The senior designer reads the PRD for implicit design constraints — requirements that, while stated as product requirements, actually constrain design decisions. These need to be surfaced and examined. Are they genuine constraints or assumed ones? Do they close design space that should remain open?

---

## The Standard of a Complete PRD

**Product vision and context:**
- What is this product trying to achieve, in one or two sentences?
- How does it connect to the business requirements in the BRD?
- What is explicitly out of scope for this version?

**User definition:**
- Who are the primary users of this product?
- Who are the secondary users?
- What are their goals, contexts, and constraints? (At a functional level — detailed personas come separately)

**Feature scope:**
- What features are included in this version?
- For each feature: what does it do, for whom, and under what conditions?
- What features have been considered and explicitly deferred? (Deferred features are as important as included ones — they prevent scope creep during design)

**Functional requirements:**
For each feature, a complete functional specification covering:
- What the user can do
- What the system must do in response
- What conditions trigger what behaviors
- What the success state looks like
- What the failure state looks like and how it is handled

**Non-functional requirements:**
- Performance requirements (response time, load capacity)
- Security requirements (authentication, authorization, data handling)
- Accessibility requirements (compliance standard — WCAG AA minimum)
- Compatibility requirements (browsers, devices, operating systems)
- Reliability requirements (uptime, error rate tolerance)

**Acceptance criteria:**
- For each requirement: what must be true for this requirement to be considered met?
- Who validates acceptance?
- What is the process for resolving disputes about acceptance?

**Dependencies and assumptions:**
- What must be true or exist for this product to function?
- What other systems, teams, or products does this depend on?
- What assumptions is this PRD making that have not been validated?

---

## What Senior Designers Catch That Junior Reviewers Miss

**The feature without a user:**
Junior reviewers check whether features are described. Senior designers check whether each feature has a clear user, a clear goal, and a clear scenario. A feature that exists without a named user type doing a specific thing for a specific reason is a feature that will be designed incorrectly — because there is no frame to design against.

**The requirement written as a solution:**
"The user can filter results using a dropdown menu" is a solution. "The user can narrow a large result set to find specific items efficiently" is a requirement. The dropdown is one possible solution — it may or may not be the right one. When requirements specify solutions, they remove the design question before it can be properly asked.

**The missing unhappy path:**
PRDs almost universally describe happy paths — the user does what they are supposed to do, the system responds correctly, everyone succeeds. Senior designers look for the unhappy paths: what happens when the user does the wrong thing, the system fails, the data is missing, the permission is absent? A PRD that covers only happy paths has specified half a product.

**The non-functional requirement that has been forgotten:**
Performance, accessibility, security, and reliability requirements are frequently omitted from PRDs — treated as implementation concerns rather than product requirements. A senior designer treats their absence as a finding, not as an assumption that they will be addressed later. Later is often too late.

**The scope that has silently grown:**
Between the BRD and the PRD, scope frequently expands — features are added because they seem related, stakeholders request additions, the team identifies things that "should obviously be included." A senior designer compares the PRD scope to the BRD scope and flags expansions that have no documented justification. Undocumented scope expansion is a risk signal.

**The requirement that conflicts with another:**
In long PRDs with many requirements, contradictions develop. "The system must respond within 500ms" and "The system must run a full data validation check on every submission" may be contradictory depending on the data complexity. "Users must be able to export all their data" and "Users must not be able to access other users' data" may conflict in certain data architecture configurations. Senior designers cross-reference requirements for logical conflicts.

**The acceptance criterion that is not a criterion:**
"The feature is complete when it works correctly" is not an acceptance criterion. It is a tautology. A real acceptance criterion specifies what observable, testable state constitutes completion. Senior designers test every acceptance criterion for testability and flag the ones that are statements of intent rather than definitions of done.

**The priority that is everything:**
A PRD where every feature is marked as high priority has no priorities — it has a wish list with no trade-off logic. Senior designers look for explicit priority ordering with documented rationale. When everything is equally important, nothing can be cut when the timeline compresses — which it always does.

---

## Violation Taxonomy

**Scope drift**
The PRD scope cannot be directly traced to the BRD problem definition. New scope has been introduced without explanation, or original scope has been narrowed without acknowledgment.

**Solutionized requirement**
A requirement that specifies an implementation rather than a need. Closes design space prematurely.

**Incomplete feature specification**
A feature is named and briefly described but not fully specified — no user context, no conditions, no failure handling, no success definition.

**Missing unhappy path**
A feature specification that covers only the successful scenario and does not address failure, edge cases, or error states.

**Missing non-functional requirements**
Performance, accessibility, security, or reliability requirements are absent. Not an oversight — a gap that will produce products that fail these dimensions.

**Untestable acceptance criterion**
An acceptance criterion that cannot be validated through observation or testing. Produces disagreement at completion about whether requirements have been met.

**Internal conflict**
Two requirements that cannot both be met simultaneously under the same conditions. Must be resolved before design begins.

**Unstated assumption**
A premise the PRD depends on that has not been stated. When the assumption fails, the requirement it supports fails with it.

**Priority ambiguity**
Features are not prioritized, or all features carry the same priority level, making trade-off decisions impossible.

---

## Cross-Document Alignment Checks

**PRD → BRD:** Every feature in the PRD must be traceable to a business requirement in the BRD. Features that cannot be traced to a BRD requirement are scope creep — they may be valid, but they need a documented business justification.

**PRD → Personas:** The user types referenced in the PRD must exist as defined personas. If the PRD introduces a user type that the persona documents don't cover, either the persona documents need to be updated or the user type in the PRD is not validated.

**PRD → User Journeys:** The features in the PRD must support the user journeys. A journey that requires a capability not in the PRD is a gap. A feature in the PRD that no user journey uses is a scope question.

**PRD → Use Cases:** Every use case must be satisfiable by the features in the PRD. If a use case requires a behavior that no PRD requirement covers, the requirement is missing.

**PRD → IA:** The information architecture must be able to surface all features defined in the PRD. A feature that has no home in the IA has not been architecturally placed — it exists on paper but not in the product structure.
