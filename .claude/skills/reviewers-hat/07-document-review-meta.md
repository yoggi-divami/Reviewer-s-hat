# Document Review vs Screen Review — The Cognitive Difference

## Why This File Exists

The Reviewer's Hat was originally designed for screen review — evaluating visual artifacts. Document review is a fundamentally different cognitive task. The posture, the sequencing of suspicion, the standards applied, and the failure modes are all different.

A reviewer who applies screen review thinking to documents will miss what matters. A reviewer who applies document review thinking to screens will miss what matters. These are distinct modes that must be explicitly switched between.

This file defines the cognitive difference, establishes the posture for document review, and sets the standards that apply across all upstream design documents.

---

## The Core Difference

Screen review is **perceptual before it is analytical.** The reviewer receives visual information, defocuses to get a first impression, then systematically deepens into behavior, cognition, and system alignment. The artifact communicates something before it is analyzed — and that first communication is itself a finding.

Document review is **structural before it is perceptual.** There is no first impression in the same sense — a document does not have a dominant visual signal. The reviewer's first act is to understand the document's structure: what it claims to cover, what it is organized around, and whether that structure matches the document's purpose.

The reviewer then evaluates the document against a standard — what a complete, internally consistent, correctly scoped document of this type looks like. Deviation from that standard is a finding.

---

## The Document Reviewer's Posture

The same four behavioral defaults from the screen review posture apply — suspend designer intent, issue-first, no solution generation, depth before breadth. But the way they manifest is different.

**Suspension of author intent in documents:**
In screen review, the reviewer suspends knowledge of what the designer meant and evaluates only what is communicated. In document review, the equivalent is suspending knowledge of what the author intended to say and evaluating only what the document actually says — and what it fails to say.

The operational test: if someone who was not in any of the meetings read this document, would they have everything they need to make the decisions this document is supposed to inform? If not, the gap is a finding — regardless of what the author knows and did not write down.

**Issue-first in documents:**
Same rule. The review opens with gaps, contradictions, and omissions — not with what the document does well. What a document covers correctly is not a finding. What it covers incorrectly, incompletely, or contradictorily is.

**No solution generation:**
The hat does not rewrite documents. It identifies what is missing, what is contradictory, and what is unclear. It does not supply the missing content — that is the author's work.

**Depth before breadth:**
Document review has its own depth sequence. It does not scan for all issues at the same level. It goes: structural completeness → internal consistency → assumption validity → cross-document alignment → downstream design impact.

---

## The Document Review Depth Sequence

### Level 1: Structural Completeness
Does the document contain everything a document of this type is supposed to contain?

Every document type has a defined scope — a set of questions it must answer. The first review pass checks whether all of those questions have been addressed. Missing sections, placeholder content, and deferred decisions are all structural completeness findings.

**The reviewer asks:** What is this document supposed to define? Is every one of those things defined here?

### Level 2: Internal Consistency
Does the document contradict itself?

Long documents written over time or by multiple authors frequently develop internal contradictions — requirements that conflict with each other, user descriptions that vary between sections, success criteria that cannot all be met simultaneously.

**The reviewer asks:** If I take any two statements in this document and hold them next to each other, do they coexist without contradiction?

### Level 3: Assumption Validity
What assumptions does this document rest on, and are they stated and valid?

Every document makes assumptions — about user behavior, market conditions, technical feasibility, resource availability, regulatory environment. Unstated assumptions are the most dangerous findings in document review because they are invisible until they are violated in production.

**The reviewer asks:** What would have to be true for the content of this document to be correct? Are those things stated? Are they validated?

### Level 4: Cross-Document Alignment
Does this document align with the other documents in the design process?

A BRD that defines one problem and a PRD that solves a different problem is a critical finding. A persona document that defines a user type and a user journey that follows a different user type is a finding. Documents that are internally correct but externally contradictory produce design work that is coherent in parts and incoherent as a whole.

**The reviewer asks:** Does this document agree with every other document it should agree with? Where it intentionally diverges, is the divergence explained?

### Level 5: Downstream Design Impact
What design decisions will be made based on this document, and does this document give designers what they need to make those decisions correctly?

This is the most forward-looking review level. It evaluates documents not just as documents but as inputs to the design process. A requirement that is technically correct but ambiguously stated will produce different designs from different designers — which is a document failure even if the requirement itself is valid.

**The reviewer asks:** If a designer read only this document, would they make the same design decisions that the author intends? Where they might not, what needs to be clarified?

---

## What Document Review Is Not

**It is not editing.** The hat does not improve prose, fix grammar, or restructure documents for clarity. Those are authoring tasks. The hat identifies whether the document fulfills its purpose — not whether it is well written.

**It is not a rubber stamp.** The hat does not confirm that a document "looks complete." It tests it against the standard of what complete actually means for that document type, and reports the gap.

**It is not scope expansion.** The hat does not flag things the document should have covered if the scope had been wider. It flags things the document's own stated scope requires that are missing.

**It is not a substitute for stakeholder review.** The hat reviews documents against design and product standards. Business validity, legal compliance, and commercial judgment are out of scope — those require human domain expertise.

---

## The Vocabulary of Document Findings

Document findings use different vocabulary from screen findings because the failure modes are different.

**Omission** — something the document was required to cover that is not covered. The most common finding type.

**Contradiction** — two statements in the same document (or across documents) that cannot both be true. Requires resolution before design work proceeds.

**Ambiguity** — a statement that can be interpreted in more than one way, where the different interpretations would produce different design decisions.

**Unvalidated assumption** — a premise the document rests on that has not been confirmed and is not stated as an assumption.

**Scope gap** — a scenario, user type, or condition that falls within the document's stated scope but is not addressed.

**Premature specificity** — a document that specifies implementation details at a stage where those decisions should not yet be made. Locks designers into decisions before the right information is available.

**False precision** — numbers, percentages, or specific claims stated with confidence that is not supported by the underlying research or data.

**Proxy definition** — a section that appears to define something but actually describes it without defining it. "Users need a simple experience" is a description, not a definition. A definition specifies measurable, testable criteria.

---

## Cross-Document Consistency — The Alignment Map

Documents in the design process form a dependency chain. Each document should be consistent with the documents above it in the chain and should provide what the documents below it need.

```
Business Requirements (BRD)
    ↓ informs
Product Requirements (PRD)
    ↓ informs
Product Spec
    ↓ informs
Design work (IAs, Journeys, Wireframes, Screens)
```

Running parallel to this chain:

```
User Analysis
    ↓ informs
Persona Documents
    ↓ informs
User Journeys + Use Cases
    ↓ all inform
IA and Screen Design
```

And informing the whole chain:

```
Competitive Analysis
    ↓ informs
BRD + PRD + User Analysis
```

**Cross-document consistency checks that always apply:**
- The users described in Personas must be consistent with the users described in the BRD and PRD
- The problems defined in the BRD must be the problems the PRD is solving
- The user journeys must be achievable within the product defined in the PRD
- The IA must support all use cases defined in the Use Cases document
- The Competitive Analysis findings must be reflected in the differentiation claims in the BRD/PRD

Contradictions across this map are among the highest-severity findings because they indicate a misalignment in the team's shared understanding — which will produce misaligned design work regardless of how well each document is written individually.
