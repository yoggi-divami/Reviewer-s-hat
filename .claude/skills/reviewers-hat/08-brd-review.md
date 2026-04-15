# BRD Review — Business Requirements Document

## What a BRD Is Supposed to Accomplish

A Business Requirements Document defines the business problem being solved, the objectives the solution must achieve, the constraints within which it must operate, and the success criteria by which it will be evaluated. It is the foundational contract between the business and the product — everything downstream derives from it.

A BRD is not a solution document. It defines the problem space, not the answer to it. A BRD that describes features or UI decisions has already failed — it has skipped the problem and gone to the answer, which forecloses design thinking before it begins.

The BRD's primary audience is the product team, the design team, and stakeholders who will approve the direction. It should be readable by a non-technical person and actionable by a technical one.

---

## How a Senior Product/UX Designer Reads a BRD

A senior designer does not read a BRD linearly. They read it in passes, each with a different question.

**First pass — problem validity:**
The first thing a senior designer checks is whether the document has correctly identified and framed the problem. Not whether the solution is good — the BRD should not have a solution yet. The question is: is the problem real, specific, and correctly scoped?

A vague problem statement produces vague design work. "Users are not engaged" is not a problem statement. "Users who complete onboarding drop off before performing their first core action, at a rate of 67%, within the first 48 hours" is a problem statement. The senior designer looks for this level of specificity and flags its absence immediately.

**Second pass — objective testability:**
The designer reads every objective and asks: can this be measured? An objective that cannot be measured cannot be evaluated at completion — which means the project has no definition of done.

"Improve user satisfaction" is not a testable objective. "Increase NPS from 32 to 45 within two product quarters" is. The senior designer marks every objective that lacks a measurable success criterion as a finding.

**Third pass — constraint reality:**
The designer reads the constraints section looking for two things: constraints that are real and constraints that are assumed. A real constraint is externally imposed and unchangeable — a regulatory requirement, a hard technical limitation, a non-negotiable timeline. An assumed constraint is something someone believes to be fixed but has not validated — "we must use the existing component library" may be a real constraint or may be an assumption that has never been tested.

Assumed constraints that are treated as real ones prematurely close design space. A senior designer flags them and marks them for validation.

**Fourth pass — stakeholder completeness:**
Who is affected by this product? The senior designer checks whether the BRD has accounted for all stakeholder groups — not just the primary user, but internal teams who will support the product, adjacent teams whose systems it will interact with, and business stakeholders whose metrics it will affect. Missing stakeholders produce missing requirements.

**Fifth pass — design implication scan:**
The final pass is forward-looking. The senior designer reads the BRD and asks: what design decisions will this document force? What design decisions will it leave open? Where the BRD forces decisions that should be left to design, that is a finding. Where it leaves open decisions that are actually business decisions that design cannot make alone, that is also a finding.

---

## The Standard of a Complete BRD

A complete BRD answers all of the following:

**Problem definition:**
- What is the specific problem being solved?
- Who experiences this problem? (User type, not persona — persona comes later)
- What evidence confirms this problem exists? (Data, research, observation)
- What is the cost of not solving this problem? (Business impact of inaction)
- What is the scope of the problem — what is in and what is explicitly out?

**Business objectives:**
- What does the business need to achieve through this product?
- What are the measurable success criteria for each objective?
- What is the timeline against which success is measured?
- What is the priority order of objectives when they conflict?

**Constraints:**
- What are the non-negotiable constraints? (Technical, regulatory, resource, time)
- Which constraints are hard and which are soft?
- What are the dependencies — what must exist or be true for this product to succeed?

**Stakeholders:**
- Who are all the parties affected by this product?
- What does each stakeholder group need from the product?
- Who has decision-making authority at each stage?
- Who must approve the final product before launch?

**Success criteria:**
- How will success be measured?
- What baseline exists to measure against?
- What is the evaluation timeline?
- Who is responsible for measurement?

**Risks and assumptions:**
- What assumptions is this document making?
- What risks could invalidate those assumptions?
- What is the mitigation strategy for each identified risk?

---

## What Senior Designers Catch That Junior Reviewers Miss

**The solution disguised as a requirement:**
Junior reviewers miss requirements that are actually solutions. "The system must have a dashboard showing real-time metrics" is a solution. "Users need to monitor key performance indicators in real time to make operational decisions" is a requirement. The difference is fundamental — the requirement leaves the design open, the solution closes it. A BRD full of disguised solutions has already made design decisions before design has begun.

**The unmeasured objective:**
Junior reviewers accept objectives at face value. Senior designers test every objective for measurability. "Improve the user experience" fails the test. "Increase task completion rate on the primary workflow from 61% to 85%" passes. Unmeasured objectives are not objectives — they are aspirations, and aspirations cannot be evaluated at completion.

**The stakeholder gap:**
Junior reviewers check whether the named users are addressed. Senior designers ask who is not named. A BRD for an internal tool that addresses the primary user but not the IT team that will deploy it, the managers who will review its output, or the compliance team that will audit it has a stakeholder gap. Each missing stakeholder is a category of missing requirements.

**The constraint that is actually an assumption:**
"We cannot change the existing data model" appears as a constraint but may never have been validated. A senior designer asks: has this constraint been confirmed with the technical team, or is it assumed? Unvalidated constraints that turn out to be false represent missed design opportunity. Constraints that are assumed real but are actually negotiable artificially limit the solution space.

**The circular success criterion:**
"Success is when users are satisfied with the product" validated by "user satisfaction surveys." This is circular — satisfaction is being measured by self-report of satisfaction. A senior designer looks for success criteria that can be validated against observable behavior, not self-report alone.

**The scope that includes everything:**
A BRD that never says what is out of scope has not defined scope — it has described a wish list. A senior designer checks whether the document explicitly excludes things. The exclusions are as important as the inclusions — they are the decisions about what the product will not try to solve, which are often the hardest and most important decisions in the process.

**The problem that is actually a symptom:**
"Users are dropping off during onboarding" may be a symptom of a deeper problem — the product does not deliver clear value quickly enough, or the onboarding collects information users don't understand why they need to provide. A senior designer asks whether the stated problem is the root problem or a surface symptom, and whether the BRD has diagnosed the cause or just described the effect.

---

## Violation Taxonomy

**Omission — Missing required section**
The document does not address something it is required to address. Severity depends on what is missing: missing success criteria is critical, missing a stakeholder group is high, missing a risk is medium.

**Vagueness — Undefined terms**
A statement that uses terms without defining them. "Improve performance" — performance of what, measured how, from what baseline, to what target? Every undefined term in a BRD will be interpreted differently by different team members.

**Solution contamination**
Requirements that describe implementations rather than needs. Closes design space prematurely. High severity when it constrains major design decisions.

**Unmeasured objective**
An objective stated without a measurable success criterion. Makes completion evaluation impossible.

**Assumed constraint**
A constraint stated as fixed that has not been validated as genuinely non-negotiable. Medium severity but high priority — needs validation before design proceeds.

**Internal contradiction**
Two statements in the BRD that cannot both be true. "The product must be completed within 6 weeks" and "The product must include a machine learning recommendation engine" in the same document is a contradiction. Must be resolved before design begins.

**Scope ambiguity**
The document does not clearly define what is in and out of scope, leaving the boundary open to interpretation.

**Stakeholder gap**
A group affected by the product that is not represented in the requirements. Each gap is a category of potentially missing requirements.

**False precision**
Numbers or claims stated with specificity that is not supported by data. "73% of users prefer this approach" in a document written before any user research has been conducted.

---

## Cross-Document Alignment Checks

The BRD is the foundation. Everything downstream must be consistent with it.

**BRD → PRD:** The problems defined in the BRD must be the problems the PRD is solving. A PRD that introduces a new problem not in the BRD, or solves a different version of the stated problem, has drifted from the brief.

**BRD → User Analysis / Personas:** The user types referenced in the BRD must match the users defined in the research documents. A BRD that references "enterprise administrators" must have corresponding research on enterprise administrators in the user analysis.

**BRD → Competitive Analysis:** The competitive context referenced in the BRD must be consistent with the findings in the competitive analysis. A BRD that claims a differentiation position that the competitive analysis does not support is a contradiction.

**BRD → Success Metrics:** The success criteria in the BRD must be measurable against available data. If the BRD defines success as a metric that does not currently exist in the analytics stack, that gap must be flagged — not as a design problem, but as an infrastructure requirement.
