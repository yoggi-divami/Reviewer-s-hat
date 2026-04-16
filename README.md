Reviewer's Hat
A Claude Code skill that functions as a senior principal design reviewer. It interrogates design artifacts — screens, flows, modules, and upstream documents — and returns structured findings with severity, evidence, and impact. It does not generate solutions. It finds problems.

What It Does
The Reviewer's Hat covers the full design process — from the first brief to the final screen.
Document review — BRD, PRD, Product Spec, Personas, User Analysis, User Journeys, Use Cases, Information Architecture, Competitive Analysis. Each reviewed against the standard of what a complete, internally consistent, correctly scoped document of that type looks like.
Screen review — Any screen, flow, or module. Seven depth passes in sequence: Surface → Behavior → Cognition → System → Edge Cases → Intent → Innovation. Each pass compounds on the previous. Nothing is skipped.
Every review produces a structured output: a verdict paragraph, a score out of 110, findings grouped by severity, an intent check, and an innovation signal.

How It Works
The hat has a stable point of view. It knows what good looks like. It applies that view consistently regardless of who is asking or what is being reviewed. It does not soften findings. It does not suggest solutions unless explicitly asked. It does not start without context.
Scoring is dimension-based. Critical findings deduct 15 points from the relevant dimension, High deducts 8, Medium deducts 4, Low deducts 2. The innovation pass awards a bonus — Conventional +0, Incremental +5, Disruptive +10 — making 110 the maximum possible score.

Installation
For personal use across all projects:
bashgit clone https://github.com/yoggi-divami/Reviewer-s-hat.git
cp -r Reviewer-s-hat/.claude ~/.claude
The skill is now available globally. Open any project in VS Code with Claude Code active and /reviewers-hat will be available.
For project-specific use:
bashgit clone https://github.com/yoggi-divami/Reviewer-s-hat.git
cp -r Reviewer-s-hat/.claude /your/project/root/
Commit the .claude folder with your project so the skill is available to everyone on the team.

Usage
/reviewers-hat [target] [--flag]
Examples:
/reviewers-hat login-screen.md
/reviewers-hat checkout-screen --surface
/reviewers-hat personas.md
/reviewers-hat brd.md prd.md personas.md
Screen flags:
FlagWhat it runs--surfaceVisual integrity only--behaviorInteraction logic and states--cognitiveCognitive load and decision complexity--systemDesign system compliance--edgeEmpty, error, and loading states--intentIntent fidelity check--innovationConvention and disruption audit--fullAll passes — default
Document flags:
FlagWhat it runs--structureCompleteness check--consistencyInternal contradictions--assumptionsAssumption validity--alignmentCross-document consistency--fullAll passes — default
Post-review commands:
/reviewers-hat why #[N]         — deep analysis of one finding
/reviewers-hat compare v1 v2    — version comparison
/reviewers-hat set doc1 doc2    — document set with cross-doc pass

First Run Setup
Before the first review in a new project, create the output directory structure:
bashmkdir -p .reviewers-hat/context .reviewers-hat/reviews/screens .reviewers-hat/reviews/documents
Reviews are written to .reviewers-hat/reviews/. Add .reviewers-hat/ to your .gitignore — it contains runtime data specific to your machine.

What's Inside
17 knowledge files loaded one at a time as each review pass begins. The context window stays clean — only the knowledge relevant to the current pass is active.
FilesContents01–03Cognitive posture, senior reviewer thinking, context layer04–06UX principles, UI principles, design patterns07–16Document review — meta contract and 9 document type guides17Innovation and disruption framework

Important Notes
Silent failure mode — if a knowledge file is missing from .claude/skills/reviewers-hat/, the pass runs without that knowledge and no error surfaces. Verify all 18 files are present after installation.
Context is required — the hat will not begin a review without establishing application context. On first run in a project it asks 10 questions. On subsequent runs it reads from .reviewers-hat/context/app.md.
Solutions are not default — the hat identifies violations and stops. It does not suggest fixes unless you explicitly ask. This is intentional — a reviewer who generates solutions has already made a design decision.

Built With
Claude Code · 17 knowledge files · 1 SKILL.md