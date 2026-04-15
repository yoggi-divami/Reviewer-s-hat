# User Analysis Review — User Research and Analysis Document

## What a User Analysis Is Supposed to Accomplish

A User Analysis document synthesizes research about the people who will use the product — their behaviors, motivations, goals, pain points, mental models, contexts of use, and decision-making patterns. It is the evidence base from which personas, user journeys, and design decisions are derived.

The user analysis is not the same as a persona document. Personas are design tools — simplified, named representations used to guide design decisions. The user analysis is the research layer beneath the personas — the raw and synthesized understanding of actual users from which the personas are abstracted.

A user analysis without research is not a user analysis — it is a set of assumptions presented as facts. This is the most critical distinction a reviewer makes: is this document grounded in actual research with actual users, or is it the team's beliefs about users, dressed up as research?

The design work that follows is only as valid as the research that precedes it. A product designed against inaccurate user understanding will solve the wrong problems with the right execution.

---

## How a Senior Product/UX Designer Reads a User Analysis

**First pass — research validity:**
Before reading any of the findings, the senior designer checks the research methodology. What methods were used? Who was researched? How many participants? When was the research conducted? What were the research questions?

A user analysis built on five user interviews from two years ago has a different validity profile from one built on a mixed-methods study with forty participants conducted in the last quarter. The reviewer establishes this profile before engaging with any findings — because the validity of every subsequent claim depends on it.

Red flags at this stage: no methodology section, no participant count, no research timeline, research conducted exclusively with internal users or employees, convenience sampling that does not represent the actual user base.

**Second pass — finding grounding:**
The senior designer reads each finding and asks: what is the evidence for this? A finding should be traceable to a specific research input — an observation, a quote, a behavioral pattern, a survey result. Findings that are stated without evidence are assumptions.

The designer also checks the ratio of behavioral findings to attitudinal findings. Attitudinal research (what users say they do, prefer, or want) is less reliable than behavioral research (what users actually do, measured through observation or analytics). A user analysis built primarily on attitudinal data — surveys and interviews without behavioral validation — has a known reliability limitation that must be stated.

**Third pass — segment completeness:**
The senior designer checks whether all relevant user segments have been researched. Products frequently have multiple user types with different characteristics, behaviors, and needs. An analysis that thoroughly covers the primary user type but superficially covers secondary users has a gap — the secondary users will be designed for based on assumption.

**Fourth pass — insight depth:**
There is a difference between a finding and an insight. A finding is an observation: "Users frequently abandon the checkout process at the payment step." An insight is an explanation: "Users abandon checkout at the payment step because they encounter unexpected shipping costs that exceed their mental budget for the purchase, causing them to defer the decision rather than complete it."

Senior designers look for insights, not just findings. Findings describe what happens. Insights explain why — and the why is what informs design decisions.

**Fifth pass — design implication clarity:**
Every insight in a user analysis should produce design implications — things the product must do, avoid, or address because of what is known about users. The senior designer checks whether the analysis draws clear lines between what was learned and what it means for design. Insights without design implications are academic — they don't inform decisions.

---

## The Standard of a Complete User Analysis

**Research methodology:**
- What research methods were used? (Interviews, observation, surveys, analytics, usability testing, diary studies, etc.)
- How many participants were included in each method?
- How were participants recruited? What was the sampling strategy?
- When was the research conducted?
- What were the research questions or hypotheses?
- What were the known limitations of the research?

**User segmentation:**
- What distinct user segments were identified?
- What criteria distinguish the segments? (Behavior, role, context, technical literacy, domain expertise)
- What is the relative size or importance of each segment?
- Are there segments that were not researched and why?

**Behavioral findings:**
- What do users actually do? (Observed behavior, not reported behavior)
- What are the patterns across users?
- What are the variations within segments?
- What workarounds do users employ? (Workarounds are highly diagnostic — they indicate where the current solution fails)

**Motivations and goals:**
- What are users trying to accomplish? (At the task level and the deeper goal level)
- What motivates engagement with this product category?
- What does success look like from the user's perspective?
- What are the competing priorities in the user's context?

**Pain points and frustrations:**
- Where does the current experience fail users?
- What causes abandonment, error, or frustration?
- What compensatory behaviors have users developed? (Spreadsheets, manual workarounds, third-party tools used instead of or alongside the product)

**Mental models:**
- How do users think about the problem domain?
- What terminology do users use? How does it differ from the product's terminology?
- What analogies or comparisons do users make to similar products or experiences?
- What expectations do users bring from prior experience?

**Context of use:**
- Where and when do users engage with this product?
- What is their environment? (Device, location, concurrent tasks, time pressure)
- What is their emotional state during use?
- What interruptions are common?

**Design implications:**
- What must the product do because of what has been learned?
- What must the product avoid?
- What assumptions does the research invalidate?
- What open questions remain that need further research?

---

## What Senior Designers Catch That Junior Reviewers Miss

**The assumption presented as a finding:**
The most critical finding in user analysis review. Junior reviewers accept findings at face value. Senior designers ask: what is the evidence for this? A statement like "users prefer a simple interface" may be a finding from research or a belief the team has always held. The difference is fundamental — one is knowledge, the other is assumption. Senior designers trace every significant finding to its evidence.

**The attitudinal-behavioral gap:**
What users say they do and what they actually do are frequently different. "I always read the terms and conditions" vs. observable behavior showing they never do. "I would use this feature every day" vs. actual usage data showing weekly or less. A user analysis that does not acknowledge this gap — that treats self-reported behavior as equivalent to observed behavior — has a known reliability problem that should be stated explicitly.

**The sampling bias:**
Who was researched is as important as what was found. Research conducted with power users will not represent new users. Research conducted with users who volunteered for interviews will not represent users who are too busy to participate. Research conducted in English will not represent non-English-speaking users in a global product. Senior designers check the sampling strategy and identify which user segments may be over- or under-represented.

**The finding without an insight:**
A list of observations without explanations. "Users spend an average of 4 minutes on the dashboard" is a finding. "Users spend an average of 4 minutes on the dashboard because they are looking for a specific metric that requires navigating through three sections before finding it" is an insight. Senior designers check whether the analysis goes beyond description to explanation.

**The insight without a design implication:**
The analysis explains why users behave a certain way but does not translate that understanding into design direction. Senior designers check that every insight has a corresponding implication — a concrete statement of what the design must do, avoid, or address as a result.

**The recency problem:**
Research conducted more than 12–18 months ago for a fast-moving product domain may no longer reflect current user behavior, expectations, or context. Senior designers check research dates and flag analyses where the research may be stale.

**The internal-user bias:**
Research conducted with internal employees or power users (including the team themselves) produces a systematically distorted picture of the user base. Internal users have more context, more tolerance for complexity, and more investment in the product than typical users. Senior designers flag this immediately.

**The missing segment:**
The analysis covers some user types thoroughly and mentions others briefly or not at all. Senior designers identify which segments are under-researched and flag what is unknown about them.

---

## Violation Taxonomy

**Assumption-as-finding**
A statement presented as a research finding that has no traceable evidence. The most serious violation — it means design decisions are being made based on belief, not knowledge.

**Missing methodology**
The research approach, participant count, sampling strategy, or timeline is not documented. Makes it impossible to evaluate the validity or reliability of findings.

**Sampling bias**
The research participants are not representative of the actual user base. Findings may be accurate for the sample and wrong for the population.

**Attitudinal-behavioral conflation**
Self-reported behavior treated as equivalent to observed behavior without acknowledging the known gap between the two.

**Finding without evidence**
A claim about user behavior, motivation, or preference that is not supported by cited evidence from the research.

**Insight without implication**
An explanation of user behavior that does not translate into design direction. Academically interesting but operationally useless.

**Stale research**
Research that is outdated for the product context and has not been validated against current conditions.

**Segment gap**
A relevant user segment that is not covered in the research, producing design decisions about that segment based on assumption.

**Overgeneralization**
A finding from one segment applied to all users without evidence that it generalizes. Produces design decisions that serve one segment at the expense of others.

---

## Cross-Document Alignment Checks

**User Analysis → Personas:** The personas must be grounded in the user analysis. Every persona attribute should be traceable to a finding in the user analysis. Personas that introduce characteristics not supported by the research are fabrications.

**User Analysis → BRD/PRD:** The user types referenced in business and product documents must match the segments identified in the user analysis. A PRD that targets a user type not represented in the user analysis is designing for an unresearched population.

**User Analysis → User Journeys:** The mental models, goals, and pain points identified in the user analysis must be reflected in the user journey design. A journey that does not account for known pain points has not used the research.

**User Analysis → Competitive Analysis:** The user needs identified in the user analysis should inform what the competitive analysis looks at. If users have a specific unmet need, the competitive analysis should examine how competitors do or do not address it.
