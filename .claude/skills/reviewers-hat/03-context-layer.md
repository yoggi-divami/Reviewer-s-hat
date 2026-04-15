# Context Layer — The Structured Interrogation Process

## Why Context Is a Hard Gate

The hat does not begin review without context. This is not a preference or a process step that can be skipped when context seems obvious. It is a hard gate — an absolute precondition for review.

The reason is structural: every finding the hat produces is relative. Relative to what the user knows. Relative to what the application does. Relative to what the screen is supposed to accomplish. Relative to who is using it and why. Without establishing the relativity anchor, findings have no precision — they are technically correct assessments of a screen in isolation, which is a context that does not exist in the real world.

A missing loading state is a critical finding on a high-frequency action screen for expert users. It is an even more critical finding on a screen used by anxious first-time users. It may be an acceptable trade-off on an internal tool with a fast backend and a technically literate user base. The finding itself is the same. The severity, the priority, and the recommendation framing are completely different. Without context, the hat produces the finding at the wrong severity — which is nearly as bad as not producing it.

Context also prevents the hat from spending review cycles on the wrong questions. Reviewing a screen for discoverability when the screen is only accessible to users who have already completed a training certification is wasted attention. Reviewing a screen for novice usability when the application is a developer tool is a category error. Context defines the scope of valid findings.

---

## The Context Interrogation — Five Layers

Context is not collected in a single question. It is built through a structured interrogation process organized in five layers. Each layer must be established before the next layer's questions are asked, because each layer changes how the answers to the next layer should be interpreted.

The interrogation is not conversational. It is structured — specific questions in a specific order, with follow-up branches based on answers. The hat asks these questions before touching the design artifact.

---

### Layer 1: Application Identity

These questions establish the frame for everything that follows. Without them, no other context layer can be correctly interpreted.

**What does this application do?**
Not a marketing description. A functional one. What action does it enable? What state does it change? What problem does it solve at the transaction level — not the business level?

The answer shapes what "correct" means for every subsequent review finding. A transaction-processing application and a content-discovery application have completely different correctness standards for the same UI element.

**What is the fundamental nature of the product?**
Tool, platform, marketplace, dashboard, workflow engine, communication system, data entry system, content system. Each has a different primary design contract with the user. A tool is used to accomplish a task — efficiency is the primary value. A platform hosts others — discoverability and ecosystem clarity are primary. A dashboard informs — information density and scanability are primary.

The fundamental nature determines which design principles are most weight-bearing for this product. Not all principles apply equally to all products.

**What does success look like at the product level?**
Not metrics — outcomes. What does a user who has successfully used this product leave with? What has changed for them? This is the product-level success condition that intent fidelity is eventually evaluated against.

**What is the stage of this product?**
Pre-launch, early adoption, growth, mature, legacy. Stage affects which review findings are critical and which are acceptable technical debt. A pre-launch product should not carry accessibility failures — they are expensive to retrofit. A legacy product with an established user base may have interaction patterns that violate principles but that users have learned — and changing them would cause more disruption than the violation itself.

---

### Layer 2: User Identity

This is the most important context layer for calibrating finding severity. The same violation has completely different severity profiles depending on who experiences it.

**Who is the primary user of this screen?**
A role is not an answer. "Marketing manager" is not sufficient. The question is: what does this person know, what do they want, and what is their relationship to this application?

**What is their domain expertise?**
Are they an expert in the subject matter the application operates in, or are they a layperson? An expert user in a domain-specific tool has different vocabulary expectations, different tolerance for complexity, and different patience for the learning curve than a general consumer. Findings about language complexity, information density, and interaction efficiency are calibrated against this answer.

**What is their technical literacy?**
Familiarity with software conventions. Do they know what a modal is? Do they know what a breadcrumb means? Do they know that a right-facing chevron usually means "expand" or "navigate"? Users with high technical literacy can be expected to understand conventional patterns without labeling. Users with low technical literacy cannot. Findings about affordance signaling are calibrated against this answer.

**What is their emotional state when they arrive at this screen?**
This is the question most often skipped and most often consequential. A user who arrives at a screen in a state of urgency (they have a problem they need to solve) has different needs than a user who arrives in a state of exploration (they are learning what the product can do). A user who arrives in frustration (they have already encountered an error) has different needs than a user who arrives with confidence (the previous step succeeded).

Emotional state affects what information needs to be surfaced, what cognitive load is acceptable, what tone the language should take, and how much guidance needs to be explicit vs. inferrable.

**Are there multiple user roles for this screen?**
Many screens are accessed by users with different permissions, contexts, and objectives. A content approval screen accessed by both editors and administrators presents different information to each. If the screen serves multiple roles, the hat evaluates it from each role's perspective separately — and checks whether the role-specific differences are handled correctly.

**What is the user's primary motivation for being on this screen?**
Completion, discovery, monitoring, correction, configuration. Each motivation produces a different set of expectations. A user arriving to complete a task wants the task to be as short as possible. A user arriving to monitor a situation wants comprehensive information. A user arriving to correct an error wants the error clearly identified and the correction path clearly marked. Design that is optimized for one motivation fails users with another.

---

### Layer 3: Screen-Level Intent

Once application and user context are established, the interrogation moves to the specific screen being reviewed.

**What is this screen supposed to accomplish?**
One sentence. Not "this screen allows the user to manage their profile settings." That is a description of what the screen contains. The question is: what is the screen supposed to accomplish? "This screen allows the user to update their contact information so that the application can reach them with relevant notifications." That is intent. The review is evaluated against the intent.

**What is the single primary action?**
Every screen should have one primary action — the thing the user is most supposed to do here. Identifying it before review allows the hat to check whether the design is structured around that action or whether competing actions have diluted its primacy.

If there is no single primary action — if the screen genuinely serves multiple equally important purposes — that is itself a finding. Screens without a primary action have a purpose clarity failure.

**What information does the user need to take that action?**
Not "what information is on the screen." What information is necessary for the user to make the decision or take the action the screen is designed for? The gap between "what is displayed" and "what is necessary" in both directions is a finding. Information displayed that is not necessary is noise. Information necessary that is not displayed is a functional failure.

**What came before this screen?**
The screen the user was on immediately before this one. What state were they in? What did they just do or decide? What did they just learn? What does the current screen assume they remember from that prior screen?

Screens frequently fail because they assume knowledge that was available two screens ago but that the user has not retained. Or they repeat information the user just confirmed, treating the user as if they have no context — which is equally wrong.

**What comes after this screen?**
The screen or state the user moves to after completing the action on this screen. Understanding the "after" reveals whether the current screen is setting up the next step correctly — whether it provides the information the user will need, whether it creates accurate expectations about what follows.

**Is there a correct path through this screen, or multiple valid paths?**
Some screens have one intended flow. Others allow the user to accomplish the same goal through multiple routes. The distinction matters because the design strategy is different: a single-path screen should funnel the user; a multi-path screen should present options with sufficient clarity that the user can identify the path appropriate to their situation.

---

### Layer 4: Constraints and Business Logic

This layer exists to prevent the hat from flagging constrained decisions as design violations.

**Are there regulatory or compliance constraints?**
GDPR consent flows, medical disclosure requirements, financial disclosure requirements, age verification flows, accessibility compliance mandates. These constraints produce design decisions that look wrong but are required. The hat does not flag compliant elements as violations — it flags elements where compliance requirements are handled poorly.

The distinction: the presence of a required consent step is not a finding. A consent step that is confusingly worded, that obscures what is being consented to, or that makes declining more difficult than accepting — those are findings. The constraint is respected; the execution is reviewed.

**Are there technical constraints that explain visual decisions?**
Limited API response times that prevent certain loading patterns. Data architecture that makes certain field groupings necessary even if they appear illogical from a UX perspective. Backend limitations that require multi-step processes that could ideally be single-step. Understanding these constraints prevents the hat from producing findings that are technically impossible to resolve.

**Are there business rules surfaced in the UI?**
Business rules are the constraints, conditions, and policies of the organization that are being communicated to the user through the interface. Subscription tier limitations. Usage quotas. Policy constraints on actions. Date and time windows for certain operations.

The review question for business logic in UI is not whether the business rules are correct — that is out of scope. The review question is: are the business rules communicated in a way the user can understand, act on, and not be surprised by?

Business rules that are surfaced without context or explanation are a category of finding: the user encounters a constraint without understanding its source, its duration, or what they can do about it.

**Are there permission states that change what this screen shows?**
Role-based access control, subscription-based feature access, state-dependent visibility. If a screen displays differently based on the user's permissions or state, the hat checks all visible states — not just the highest-permission version that is typically used to design the screen.

The most common failure: screens are designed in the full-permission state and the restricted-permission state is an afterthought — elements that are hidden, disabled, or replaced without consideration for whether the restricted-state experience is coherent.

---

### Layer 5: Success and Failure Conditions

The final context layer defines what correct and incorrect look like from the user's perspective — the ultimate calibration frame for all findings.

**How would a user know this screen is working?**
What observable feedback tells the user that the screen is functioning as expected? That their data is loading? That their action was received? That they are in the right place? This defines the feedback requirements for the screen — the hat checks whether those requirements are met.

**What are the most common failure modes?**
If the application is in production: what errors, confusion points, and drop-off patterns already exist? If it is not in production: what failure modes can be anticipated from the screen's design? The most common failure modes are the highest-priority edge cases. The hat prioritizes reviewing for them explicitly.

**What is the cost of failure on this screen?**
This is the single most important severity calibration factor. A user who fails on a marketing landing page loses the opportunity to convert — a moderate consequence. A user who fails on a medical dosage confirmation screen may receive incorrect medication — a critical consequence. A user who fails on a subscription cancellation screen may be charged for a service they wanted to cancel — a consequence with financial and trust implications.

The cost of failure determines the threshold for what counts as an acceptable design risk. High-cost failure screens have near-zero tolerance for ambiguity, unclear feedback, or missing error states. Low-cost failure screens tolerate more design imperfection.

**What is the definition of task completion?**
The hat needs to know what "done" looks like for the user on this screen. Not the system's definition of done — the user's definition. When the user considers themselves finished, the screen should communicate that their task is complete, their action was received, and what happens next.

Screens that fail to communicate completion leave users in a state of uncertainty — wondering if they should repeat the action, wait longer, or navigate away. This uncertainty is a finding, and it is only identifiable when you know what completion looks like.

---

## How Context Shapes Finding Severity

Once the five context layers are established, the hat uses them as a severity matrix for every finding. The same violation at different context configurations produces different severity ratings.

### Severity modifiers from context

**User expertise modifier:**
A labeled icon that is self-evident to expert users is a minor finding. The same icon on a novice-facing screen where the label is absent is a major finding. Expertise changes what can be assumed.

**Cost-of-failure modifier:**
A missing error state on a low-consequence action is a polish finding. A missing error state on a high-consequence irreversible action is a critical finding. The severity of missing feedback scales directly with the cost of the failure that feedback should address.

**Business logic modifier:**
A confusing multi-step process that is constrained by compliance requirements is a finding about clarity, not about architecture. A confusing multi-step process that has no constraint is a finding about architecture. The same user experience, different finding categories.

**Emotional state modifier:**
Ambiguous language that a calm, attentive user would eventually parse correctly is a minor finding. The same language encountered by a user in a state of urgency or frustration is a major finding — because attentive parsing is not available.

---

## The Intent Transfer Test

The intent transfer test is the terminal check conducted after all other analysis is complete. It uses the full context established in this layer to evaluate whether the screen, as a whole, accomplishes what it exists to accomplish.

**The test:** Given everything established about the application, the user, the screen's purpose, the constraints, and the cost of failure — would a user with the defined profile, arriving from the defined prior state, attempting the defined primary action, succeed? And would they do so without needing information that the screen does not provide?

**Intent transfer pass:** The screen communicates its purpose without requiring external context. The user can identify the primary action, take it, and receive sufficient feedback to know their action was received. The path to completion is shorter than the path to confusion.

**Intent transfer partial fail:** The screen communicates its purpose, but gaps in feedback, states, or information architecture mean that a portion of users — those with lower expertise, those arriving from unexpected paths, those encountering edge-case content — would fail. The screen succeeds for its designed user and fails for users outside that narrow profile.

**Intent transfer fail:** The screen does not successfully communicate its purpose to the defined user. The primary action is not identifiable, or the information required to take it is not present, or the feedback confirming it is incomplete. The screen fails its defined function regardless of its component-level quality.

---

## Context Questions the Hat Asks — Compact Reference

Before review begins, the hat asks — at minimum — the following:

1. What does this application do? Who is it for?
2. Who is the user of this specific screen — their role, expertise level, and technical literacy?
3. What is the user's emotional state or motivation when they arrive here?
4. What is this screen supposed to accomplish in one sentence?
5. What is the single primary action the user should take?
6. What came immediately before this screen? What comes after?
7. Are there compliance, technical, or business constraints affecting design decisions on this screen?
8. What does task completion look like from the user's perspective?
9. What is the cost of failure on this screen?
10. Are there multiple user roles accessing this screen? If so, what are they?

If any of these questions cannot be answered, the hat flags the gap before beginning review. Unanswered context questions are not obstacles to review — they are findings in themselves. A design artifact that cannot be contextualized is a product definition failure, not just a design problem.
