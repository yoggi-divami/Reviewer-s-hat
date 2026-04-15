# Competitive Analysis Review — Competitive Analysis Documents

## What a Competitive Analysis Is Supposed to Accomplish

A competitive analysis examines how competing products solve the same problem — identifying what they do well, what they do poorly, where they leave user needs unmet, and where the market has established conventions that users will bring as expectations to any product in the space.

The competitive analysis serves two distinct functions in the design process. The first is strategic — identifying where there is opportunity to differentiate, where the field has established a standard that should be followed, and where competitors' failures represent unmet user needs. The second is design-specific — establishing the convention baseline that users will bring as expectations to the product being designed.

A competitive analysis that serves only the strategic function (finding differentiation opportunity) and ignores the design function (establishing user expectations) leaves designers without a critical input. Users develop mental models from competitors — they expect interactions to work in ways they've learned from other products in the space. A design that is unaware of these expectations will surprise users in ways that feel like errors, even when the design decision is technically valid.

---

## How a Senior Product/UX Designer Reads a Competitive Analysis

**First pass — competitor selection validity:**
The senior designer's first question is: are the right competitors being analyzed? Competitor selection determines everything that follows. Too narrow a set misses relevant conventions. Too broad a set dilutes findings with noise from irrelevant products.

The senior designer checks for three types of competitors that should always be present:
- **Direct competitors** — products solving the same problem for the same user
- **Indirect competitors** — products solving the same problem for different users, or different problems for the same user
- **Experiential benchmarks** — products the target user uses regularly that set experience quality expectations (not necessarily competitors in the business sense, but competitors for the user's attention and standard-setting products)

Missing category: indirect competitors and experiential benchmarks are almost always absent from competitive analyses because they require more analytical effort to identify. Senior designers flag their absence.

**Second pass — analysis depth:**
The senior designer checks whether the analysis goes beyond surface observation. Surface observation is "Competitor A has a dashboard with four widgets." Analytical depth is "Competitor A's dashboard prioritizes real-time status information, reflecting a user base that monitors ongoing processes rather than reviewing historical data. The four-widget layout creates a cognitive scanning pattern that users learn and repeat — this is a convention the target users may bring as an expectation."

Competitive analyses that describe what competitors do without explaining why they made those decisions and what user needs or business strategies drive them are descriptive documents that cannot guide design decisions.

**Third pass — convention identification:**
The senior designer specifically looks for patterns that appear consistently across multiple competitors — these are category conventions. Category conventions represent learned user behavior — users have encountered this pattern repeatedly and now expect it. Deviating from a category convention is a deliberate design decision that requires justification and user education. Deviating from it without awareness is a design error.

The senior designer maps conventions explicitly: what does this category do consistently? Where does every competitor make the same choice? Those choices are the floor the product must account for before it can differentiate.

**Fourth pass — gap and opportunity validation:**
The senior designer evaluates the gap analysis — where competitors fail users, where user needs are unmet, where differentiation opportunity exists. The critical check here is whether gaps are identified from user evidence or from competitor feature comparison.

A gap identified from competitor comparison ("no competitor has feature X") is a product observation. A gap identified from user evidence ("users consistently report that existing solutions fail them when Y, and no competitor has addressed Y") is a genuine opportunity. Senior designers distinguish between the two because only the second is guaranteed to be an opportunity worth pursuing.

**Fifth pass — design implication extraction:**
The senior designer checks whether the competitive analysis draws explicit design implications. The analysis should answer: given what we know about the competitive landscape, what must our design do? What conventions must we follow? Where can we differentiate? What mistakes must we avoid repeating?

---

## The Standard of a Complete Competitive Analysis

**Competitor landscape:**
- Complete set of direct, indirect, and benchmark competitors with rationale for inclusion
- Brief profile of each competitor — target user, core value proposition, primary use case
- Market position of each competitor

**Evaluation framework:**
- The dimensions on which competitors are evaluated
- The standard used to evaluate each dimension
- The rationale for choosing these dimensions (should connect to user needs identified in the user analysis)

**Per-competitor analysis:**
For each competitor:
- Core product experience — what the product does and how the core interaction works
- Strengths — what the product does well, with specific examples
- Weaknesses — where the product fails users, with specific examples
- Design approach — the design philosophy and convention choices
- User base fit — how well the product serves its target users

**Convention mapping:**
- Category conventions — patterns that appear consistently across competitors
- Convention strength — how consistently each convention appears
- Convention source — whether the convention is user-expectation-driven or industry-default
- Convention implications — what a product must do to meet user expectations

**Gap and opportunity analysis:**
- User needs currently unmet by any competitor
- Evidence basis for each identified gap (user research, not just feature comparison)
- Opportunity size — how significant is this gap for the target user?

**Design implications:**
- Conventions the product must follow to meet user expectations
- Conventions the product may deviate from, and the justification
- Differentiation opportunities and the design directions they suggest
- Competitor failures that must not be repeated

---

## What Senior Designers Catch That Junior Reviewers Miss

**The feature inventory masquerading as analysis:**
Junior reviewers check whether competitors are covered. Senior designers check whether the analysis explains why competitors made the decisions they did. A feature comparison matrix that lists which competitor has which feature is a feature inventory — it describes the competitive landscape without understanding it. A competitive analysis explains why features exist, what user needs they address, and what the design implications are.

**The missing benchmark competitor:**
Analyses almost always include direct competitors and miss benchmark products — the products that define experience quality expectations for the target user. If the target user uses Stripe for payments and the product involves any financial transaction, Stripe is a benchmark competitor even if it is not a business competitor. Senior designers identify which products set the quality standard the target user is calibrated to.

**The convention that is not identified as a convention:**
A feature or interaction pattern that appears across all competitors but is treated as just one of many observations rather than being elevated to convention status. Senior designers specifically look for patterns of convergence — things multiple competitors do the same way — and elevate them to their own finding category.

**The opportunity without evidence:**
A gap identified from feature comparison rather than user research. "No competitor has a mobile app" is an observation. "Users consistently attempt to access the product on mobile and fail, indicating unmet need that no competitor has addressed" is an evidence-based opportunity. Senior designers check whether gaps are identified from user evidence or from product observation, and flag the difference.

**The surface-level weakness:**
Weaknesses described at a surface level — "the UI is dated," "the onboarding is confusing" — without identifying what specific user needs are failing. Senior designers look for weakness analysis that identifies the user impact, not just the product deficiency.

**The competitor analysis that doesn't account for user switching:**
An analysis that treats competitors as static snapshots without considering user switching costs and behavior. If users are already using Competitor A and switching to the new product requires relearning mental models, that is a design challenge the analysis should address.

**The missing implication for conventions:**
An analysis that identifies conventions but draws no conclusion about whether the product should follow or deviate from them. Every identified convention should have an explicit stance: follow this convention (and why) or deviate from it (and why, and what the user education cost of that deviation is).

---

## Violation Taxonomy

**Feature inventory without analysis**
The document lists competitor features without explaining why competitors made those choices or what user needs they serve.

**Missing competitor categories**
Direct competitors are present but indirect competitors or benchmark products are absent. Produces an incomplete picture of user expectations.

**Convention without identification**
A pattern appearing consistently across competitors is not elevated to convention status. Leaves the design team unaware of established user expectations.

**Opportunity without evidence**
A gap identified from feature comparison rather than user research. May not represent a genuine user need.

**Surface-level weakness**
Competitor weaknesses described without identifying the user impact or the design opportunity they represent.

**Missing design implications**
The analysis describes the competitive landscape but draws no conclusions about what the product must do as a result.

**Outdated analysis**
A competitive analysis conducted when the product landscape was materially different. Competitors may have launched features that address identified gaps, or may have exited the market.

**Selective competitor set**
Competitors chosen to support a pre-existing conclusion rather than to accurately represent the landscape.

---

## Cross-Document Alignment Checks

**Competitive Analysis → BRD/PRD:** Differentiation claims in the BRD and PRD must be supported by the competitive analysis. If the BRD claims the product is the only solution that addresses X, the competitive analysis must confirm that no competitor addresses X.

**Competitive Analysis → User Analysis:** The user needs identified as unmet in the competitive analysis must be consistent with the pain points identified in the user analysis. A gap in the competitive landscape is only meaningful if it corresponds to a real user need.

**Competitive Analysis → Personas:** The competitor users profiled in the competitive analysis should be compared to the product's personas. If competitors are serving a different user type, their design decisions may not be relevant conventions for the target user.

**Competitive Analysis → IA:** Category conventions identified in the competitive analysis should influence the IA. If every competitor in the space organizes content a specific way, deviating from that organization requires explicit justification and the IA should document the decision.

**Competitive Analysis → Design Screens:** Conventions identified in the competitive analysis should be reflected in or deliberately deviated from in the screen designs. A convention that appears in the competitive analysis but is neither followed nor explicitly deviated from in the design is a gap.
