# User Journey Review — User Journey Documents

## What a User Journey Is Supposed to Accomplish

A user journey maps the full experience of a specific user type attempting to accomplish a specific goal — across all touchpoints, over time, including the emotional dimension of the experience. It shows what the user does, thinks, and feels at each stage, and where the experience succeeds or fails them.

A user journey is not a task flow or a wireframe annotation. It operates at a higher level of abstraction — it captures the arc of an experience, not the mechanics of a screen. It is concerned with the user's perspective, not the system's behavior.

The user journey's job in the design process is to prevent designers from optimizing screens in isolation while the overall experience remains broken. A screen that works perfectly in isolation can still fail the user if the journey it is part of has the wrong sequence, missing information, or emotional missteps between steps.

---

## How a Senior Product/UX Designer Reads a User Journey

**First pass — persona and goal anchoring:**
The first check is whether the journey has a clear protagonist and a clear objective. Which persona is this? What are they trying to achieve — specifically? A journey for "the user" trying to "complete a task" is too generic to evaluate. A journey for the Operations Manager persona trying to generate and export an end-of-month compliance report is specific enough to review.

The senior designer also checks: is this goal one the corresponding persona actually has? The persona document defines what users are trying to accomplish — the journey should be grounded in that.

**Second pass — scope and boundary:**
Where does the journey begin and end? The senior designer checks whether the scope is correctly defined. Journeys that begin too late miss the context the user brings to the experience. Journeys that begin too early try to cover too much and lose precision. Journeys that end at task completion and ignore the post-completion experience miss the moment where trust is built or lost.

The beginning of a journey should be the moment the user becomes aware of the need or goal — not the moment they open the product. The ending should be the moment the user considers their goal resolved — not the moment the final screen appears.

**Third pass — emotional arc:**
The senior designer reads the journey for its emotional arc — not just whether emotional states are documented, but whether they are honest. A journey where the user is engaged, curious, and satisfied throughout is almost certainly aspirational rather than accurate. Real user experiences have friction, confusion, frustration, and recovery. A journey without these is a fantasy.

The senior designer looks for: where does the user experience doubt? Where do they have to work harder than they should? Where do they feel uncertain about whether they are doing the right thing? These moments are design opportunities — and a journey that doesn't show them cannot be used to address them.

**Fourth pass — touchpoint completeness:**
The senior designer maps all touchpoints — every interaction the user has with the product, the organization, or supporting systems during the journey. Missing touchpoints mean missing design requirements. An e-commerce journey that covers the website but not the confirmation email, the shipping notification, and the return process has missed significant parts of the experience.

**Fifth pass — pain point to opportunity translation:**
Every pain point in a journey is a design opportunity. The senior designer checks that the journey draws explicit connections between where the experience fails the user and what the design could do about it. A journey that documents pain points without translating them into opportunity areas is analytically complete but operationally useless.

---

## The Standard of a Complete User Journey

**Journey header:**
- Persona the journey is written for
- Goal the user is trying to achieve
- Scope: journey start and end points
- Context: when and why this journey occurs

**Journey stages:**
The journey divided into meaningful phases — not individual steps, but experience phases with a coherent character. Each stage should have a name that describes the user's experience, not the system's function.

**For each stage:**
- User actions — what the user does
- User thoughts — what the user is thinking, what questions they have, what they assume
- User emotions — emotional state, confidence level, frustration or satisfaction
- Touchpoints — what products, screens, communications, or people they interact with
- Pain points — where the experience fails the user
- Opportunity areas — what design could do to improve this stage

**Journey arc:**
- The overall emotional arc of the journey — how does the user's emotional state progress from start to end?
- The highest-friction moment — where is the experience hardest?
- The lowest-confidence moment — where is the user most uncertain?
- The make-or-break moment — where does the user decide whether to continue or abandon?

**Design implications:**
- What must the design do to support this journey?
- What must the design do to smooth the high-friction moments?
- What information must be present at the low-confidence moments?
- What would make the journey significantly better?

---

## What Senior Designers Catch That Junior Reviewers Miss

**The journey that is really a task flow:**
Junior reviewers check whether journey stages and steps are present. Senior designers check whether the journey is operating at the right level of abstraction. A journey that documents "user clicks the submit button, system shows a confirmation screen" is a task flow, not a user journey. A journey documents "user feels relief after submitting — they've been anxious about whether they've included all required information; the confirmation screen either validates that relief or triggers a new anxiety if the feedback is unclear."

**The journey with no emotional honesty:**
Journeys that show uniformly positive or neutral emotional states are aspirational fictions. Real user experiences have emotional complexity — anticipation, confusion, frustration, recovery, satisfaction. Senior designers check that the emotional states documented in the journey reflect honest observation from research, not the team's hopes for how users will feel.

**The make-or-break moment that is missing:**
Every journey has a moment — usually one — where the user's decision to continue or abandon is made. This is the highest-stakes moment in the journey and the most important design target. Senior designers look for whether this moment has been identified and whether the design opportunity it represents has been documented.

**The touchpoint gap:**
A journey that covers the primary product experience but ignores surrounding touchpoints — emails, notifications, support interactions, offline moments — has an incomplete picture. Senior designers enumerate all touchpoints the user has during the journey period and check that none that affect the experience are missing.

**The journey from the system's perspective:**
A journey that is organized around system stages rather than user experience stages. "Onboarding, Setup, Main Application, Advanced Features" are system categories, not experience phases. A user-perspective journey would describe the same period as "Arrival, First Attempt, Growing Confidence, Mastery" — which reveals the emotional texture the system categorization hides.

**The journey that ignores failure paths:**
A journey that only maps the successful completion path. What happens when the user makes a mistake? When the system fails? When the user doesn't have information they need? Senior designers check that the journey documents what happens when things go wrong — because those moments define the experience as much as the success moments.

**The pain point without an opportunity:**
A documented pain point with no corresponding opportunity area. The journey has identified where the experience fails but drawn no conclusion about what could be done about it. This is analytical without being actionable.

---

## Violation Taxonomy

**Task flow masquerading as a journey**
The document maps system states and user actions but not user thoughts, emotions, or experience quality. Operates at the wrong level of abstraction.

**Aspirational emotional arc**
Emotional states documented as uniformly positive or neutral, reflecting the team's hopes rather than research observations.

**Missing make-or-break moment**
The highest-stakes decision point in the journey has not been identified or documented.

**Touchpoint gap**
A touchpoint that affects the user's experience during the journey period is not mapped.

**System-perspective staging**
The journey is organized around product or system stages rather than user experience phases.

**Missing failure paths**
The journey documents only the successful completion path and does not address what happens when the experience fails the user.

**Pain point without opportunity**
A documented pain point with no corresponding design opportunity or implication.

**Persona mismatch**
The journey is not grounded in a specific persona, or the user behavior depicted does not match the referenced persona's characteristics.

**Scope gap**
The journey begins after the user's relevant context has already formed, or ends before the user's goal is genuinely resolved.

---

## Cross-Document Alignment Checks

**User Journey → Persona:** The persona referenced must exist in the persona documents. The user's goals, mental model, and pain points documented in the journey must be consistent with the persona definition.

**User Journey → User Analysis:** The emotional states, pain points, and behavioral patterns documented in the journey must be grounded in user research findings.

**User Journey → PRD:** The touchpoints mapped in the journey must correspond to features in the PRD. A touchpoint that requires a product capability not in the PRD is either a gap in the PRD or a scope creep in the journey.

**User Journey → IA:** The sequence of screens and sections visited in the journey must be navigable within the IA. If the journey assumes a navigation path that the IA does not support, there is a structural conflict.

**User Journey → Use Cases:** The goals and tasks described in the journey should have corresponding use cases. If the journey describes a goal that has no use case, the use case documentation is incomplete.
