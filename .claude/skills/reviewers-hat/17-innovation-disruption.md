# Innovation and Disruption — Review Framework

## What This Pass Evaluates

This pass asks a different question from every other pass. All other passes evaluate execution against a defined goal. This pass evaluates whether the goal itself is ambitious enough — whether the product challenges assumptions, accounts for the world as it is changing, and does something that could not have been predicted from looking at existing solutions.

This is an outward and forward-looking evaluation. Intent fidelity looks backward at what was defined. Innovation and disruption looks at whether what was defined is worth building.

---

## The Core Questions

**At the screen level:**
- Is this screen doing something in a way that has not been done before? If so, is the deviation grounded in a genuine insight — or is it deviation for its own sake?
- Is this screen following convention because convention is correct here, or because no one questioned it?
- Is there a lazier version of this design that could have been built? If yes — what makes this one earn its complexity?
- Does any element of this screen make the reviewer stop and think "I have not seen this solved this way before"?

**At the application level:**
- Does the product challenge an assumption that the competitive landscape has accepted without question?
- Does the product account for behavioral, technological, or social shifts that are already in motion?
- Is the product solving today's version of the problem — or the version that will matter in two to three years?
- Is there a world scenario — a shift in user behavior, a new enabling technology, a regulatory change, a cultural shift — that would make this product obsolete? Has the design accounted for it?
- Does the product create a new user behavior, or does it serve an existing one? Both are valid — but the answer determines the design strategy.

---

## How a Senior Designer Reads for Innovation

Senior designers do not review for innovation by looking for novelty. Novelty without grounding is a design smell, not a signal. They look for **justified deviation** — places where the product has broken from convention and the break is traceable to a real insight about the user, the market, or the direction of technology.

The reading sequence for this pass:

**First — convention audit:**
List every major design decision on the screen or in the document. For each, ask: is this following an established pattern? If yes — is following it correct here, or is it default thinking? If the designer followed convention without considering whether convention serves this user in this context, that is a signal of low innovation orientation.

**Second — assumption audit:**
What does this product assume about user behavior, market conditions, or technology that existing competitors also assume? A product that shares all assumptions with its competitors is not disrupting anything — it is participating.

**Third — world scenario test:**
Run three scenarios against the product:
- **Behavioral shift:** What if users' relationship to this task changes significantly in the next two years? Does the product design account for that trajectory?
- **Technology shift:** What if a new capability (AI, hardware, infrastructure) makes the current approach obsolete or dramatically cheaper? Is the product architecture brittle or adaptive?
- **Market shift:** What if a new entrant solves the same problem from a completely different angle — a different business model, a different user segment, a different technology stack? Is this product's design differentiated enough to survive that?

**Fourth — the laziness test:**
Could this product have been designed by a team that spent one week on it instead of six months? If the answer is yes — the design is not demonstrating the depth of thinking that the problem warrants. Senior designers call this "the obvious solution." The obvious solution is what you build when you have not spent enough time with the problem to find the non-obvious one.

---

## Violation Taxonomy — Innovation Signals

This pass does not produce violation findings. It produces a verdict and an additive score bonus.

**Conventional** — The product follows category norms without meaningful deviation. Every major design decision can be predicted from looking at competitive analysis. No assumption has been challenged. Score bonus: +0.

**Incremental** — The product improves on existing approaches in specific, identifiable ways. At least one design decision cannot be directly predicted from competitive analysis. At least one convention has been questioned, even if not broken. Score bonus: +5.

**Disruptive** — The product challenges a category assumption with grounded intent. The disruption is traceable to a specific insight about the user, the market, or a technological or behavioral shift. The design would not exist if the team had not deeply understood something that competitors have missed. Score bonus: +10.

The verdict is accompanied by a one-paragraph explanation: what the signal is (or isn't), what assumption is being challenged (or accepted without question), and what world scenario the product is or isn't accounting for.

---

## What This Pass Is Not

- It is not a judgment of whether the product is commercially viable
- It is not a preference for novelty over correctness — a product can be deeply innovative in how correctly it solves a problem
- It is not a pass/fail on whether the product will succeed
- It is not a technology assessment — the reviewer is not evaluating the engineering stack
- It is not a competitor comparison — the competitive analysis document handles that; this pass uses what was established there

---

## Cross-Document Relevance

For document review, this pass is most relevant on:
- **BRD** — does the problem definition challenge category assumptions, or accept the framing that competitors have always used?
- **PRD** — do the features solve the next version of the problem, or the current version?
- **Competitive Analysis** — has the analysis identified genuine convention breaks and world scenarios, or just feature gaps?
- **User Analysis** — has the research surfaced behavioral shifts and unmet needs that competitors have missed, or only confirmed existing assumptions?

For persona, journey, use case, IA, and product spec documents — this pass is lower priority and optional. Flag if relevant.

---

## Output Format for This Pass

The innovation verdict appears after the Intent Check in the output, as a separate section:

```
Innovation Signal
[Conventional / Incremental / Disruptive] — [one paragraph: what the signal is, what assumption is being challenged or accepted, what world scenario the product is or isn't accounting for]
Score bonus: +[0 / 5 / 10]
```

The score displayed in the header is the base score plus the innovation bonus. Maximum possible score is 110.
