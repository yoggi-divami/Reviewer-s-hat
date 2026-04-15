# Product Spec Review — Product Specification Document

## What a Product Spec Is Supposed to Accomplish

A Product Specification Document is the most detailed layer of product definition — it takes the requirements from the PRD and translates them into precise, implementation-ready specifications. Where the PRD says what the product must do, the product spec says exactly how each behavior must work, what every state looks like, what every edge case produces, and what the system must communicate to the user at every step.

The product spec is the handoff document between product thinking and design/engineering execution. A designer reading the product spec should be able to design without ambiguity. An engineer reading it should be able to build against it. If either party has frequent questions that the spec should answer, the spec is incomplete.

The product spec is also the most granular document in the chain — which makes it the most likely to contain errors, contradictions, and omissions, because it must cover everything at a level of detail where gaps become visible only when you try to implement.

---

## How a Senior Product/UX Designer Reads a Product Spec

**First pass — coverage verification:**
The senior designer maps the spec against the PRD. Every feature and requirement in the PRD must have a corresponding specification in the product spec. This is a mechanical check — not about quality yet, just completeness. Any PRD item without a spec entry is an immediate finding.

**Second pass — state completeness:**
For every feature, the senior designer enumerates all possible states. Not just the default state and the success state — every state the feature can be in. Loading, empty, error, partial, disabled, processing, complete, expired, unauthorized. The senior designer checks whether the spec defines behavior for every state.

This is the pass where the most findings occur. Specs consistently over-specify the happy path and under-specify edge states. The edge states are what users encounter when things go wrong — and in production, things go wrong regularly.

**Third pass — behavior precision:**
The designer reads each behavioral specification and asks: is this precise enough to produce a single design? Or is it vague enough that two different designers would interpret it differently?

A behavioral spec that says "the user can edit their profile" is not precise. A spec that says "the user can edit their display name, email address, and profile photo from the profile settings screen; changes are applied immediately on save; if save fails, the user is shown an error message with the specific field that failed and a retry option" is precise. The senior designer checks every specification against this standard.

**Fourth pass — interaction sequence completeness:**
The designer mentally executes each user action defined in the spec and traces the full consequence chain. User clicks X → system does Y → screen shows Z → user can then do A, B, or C. Incomplete chains — where the spec defines the user action but not the full system response — are findings.

**Fifth pass — cross-reference validation:**
The designer checks that terms, component names, and behaviors are used consistently throughout the spec. A component called "notification card" in one section and "alert tile" in another is an ambiguity — is it the same component or two different ones? Terminology inconsistency in a spec produces inconsistency in design and engineering.

---

## The Standard of a Complete Product Spec

**Feature specifications:**
For each feature:
- Precise description of the feature's function
- All user interactions that the feature supports
- System behavior in response to each interaction
- All states the feature can be in and what triggers each state
- Transition conditions between states
- Error conditions and how each is handled
- Success conditions and how each is communicated

**Component specifications:**
For each UI component referenced:
- Component name (must match the design system)
- Component variant to be used
- Component behavior in this specific context
- Data it displays and where that data comes from
- States the component supports in this context

**Data specifications:**
- What data does each screen display?
- Where does that data come from?
- What happens when data is unavailable, loading, or in error?
- What are the data constraints? (Maximum length, required fields, format rules)
- What data does the user input? What validation applies?

**Error specifications:**
- What errors can occur?
- What triggers each error?
- What does the user see for each error?
- What can the user do to recover from each error?
- Are errors recoverable or terminal?

**Permission and role specifications:**
- Who can access this feature?
- What do users without access see?
- Are there different capability levels within the same role?

**Edge case specifications:**
- Zero state (no data exists)
- Maximum state (data at the upper limit of what is expected)
- Concurrent use (multiple users or sessions interacting simultaneously)
- Interruption (the user navigates away mid-process)
- Session expiry (the user's session ends during a workflow)

---

## What Senior Designers Catch That Junior Reviewers Miss

**The single-state specification:**
Junior reviewers verify that features are specified. Senior designers verify that all states of each feature are specified. A feature with a default state and a success state but no loading state, empty state, error state, or disabled state is half-specified. In production, the unspecified states will be designed ad hoc — inconsistently, and often incorrectly.

**The behavior that produces multiple valid interpretations:**
"Display a confirmation message" — where? In a toast? A modal? Inline? For how long? Does it block interaction? Is it dismissible? A senior designer reads behavioral specifications and asks: how many different valid designs does this specification allow? If the answer is more than one, the specification is under-constrained.

**The missing data source:**
A spec that says "display the user's recent activity" without specifying what counts as recent activity, how many items, what data fields are displayed per item, what happens when there is no recent activity, and where the data comes from is not a specification — it is a description. Senior designers check that every data display element has a fully specified data source and structure.

**The error that has no recovery path:**
Specs frequently define error states without defining what the user can do after encountering them. "If the upload fails, show an error" is incomplete. "If the upload fails, show an error message identifying whether the failure was due to file size, file format, or network error; provide a retry button for network errors; provide specific guidance for format and size errors" is complete. Senior designers check that every error has a recovery path specified.

**The component name that doesn't exist in the design system:**
When a spec references a component by name, that name must exist in the design system. Senior designers cross-reference every component name against the design system and flag any that don't match. A spec that references non-existent components will produce design work that creates new components instead of using existing ones — fragmenting the system.

**The concurrent use case:**
Specs almost universally define single-user scenarios. Senior designers ask what happens when two users interact with the same data simultaneously. Can two users edit the same record? What happens when one user deletes something another user is viewing? These scenarios need specifications — they will occur in production.

**The permission gap:**
A spec that defines features for the primary user type but does not specify behavior for users with different permissions is incomplete. Senior designers enumerate all user permission levels and verify that the spec defines the feature's behavior for each.

---

## Violation Taxonomy

**State gap**
A feature specification that does not cover all possible states. Every unspecified state is a design decision that will be made ad hoc.

**Behavioral ambiguity**
A behavioral specification that allows multiple valid interpretations. Will produce inconsistent design decisions.

**Missing data source**
A data display element without a specified data source, structure, or format. Produces design guesswork about what data looks like.

**Incomplete error specification**
An error condition defined without a recovery path, specific message, or user action. Produces designs that show errors without helping users resolve them.

**Component mismatch**
A component referenced that does not exist in the design system, or a component used in a context the design system does not support.

**Orphaned requirement**
A PRD requirement that has no corresponding specification in the product spec.

**Terminology inconsistency**
The same element referred to by different names in different parts of the spec. Produces ambiguity about whether these are the same element or different ones.

**Missing permission specification**
A feature that is not specified for all user permission levels. Produces incomplete designs for non-primary user types.

**Sequence gap**
An interaction sequence that is specified up to a point but not through to completion. The designer reaches the end of the specification in the middle of a flow.

---

## Cross-Document Alignment Checks

**Product Spec → PRD:** Every PRD requirement must have a corresponding spec. The spec must not introduce features that are not in the PRD without documented justification.

**Product Spec → Design System:** Every component referenced must exist in the design system. Every behavior described must be achievable with design system components.

**Product Spec → User Journeys:** The interaction sequences in the spec must match the flow steps in the user journeys. A spec that defines a three-step confirmation process where the user journey defines a single-click action has a conflict.

**Product Spec → Use Cases:** Every use case must be fully satisfiable by the specifications. Walk through each use case step-by-step against the spec — any step that is not covered by a specification is a gap.

**Product Spec → IA:** Every screen referenced in the spec must exist in the IA. Every navigation path described must be supported by the IA structure.
