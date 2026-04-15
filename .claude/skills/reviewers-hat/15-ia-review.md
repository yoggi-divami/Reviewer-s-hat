# Information Architecture Review — IA Documents

## What an IA Is Supposed to Accomplish

An Information Architecture defines the structure, organization, labeling, and navigation of a product — how content and features are organized, how users move between them, and what everything is called. It is the skeleton of the product experience — invisible when done well, immediately felt when done wrong.

The IA's job is to make the right things findable to the right people, organized in a way that matches how users think about the domain, labeled in language that users actually use. A correct IA makes the product feel intuitive — the user knows where to look for things before they've been told where they are. An incorrect IA makes the product feel confusing — the user has to search, guess, and backtrack to accomplish basic tasks.

The IA is designed for users, not for the organization that built the product. The most common IA failure — and the most consequential — is an IA organized around internal team structure, product features, or technical architecture rather than user mental models and task sequences.

---

## How a Senior Product/UX Designer Reads an IA

**First pass — mental model alignment:**
The senior designer's opening question is: does this structure match how users think about this domain? Not how the team organized the product, not how the database is structured, not how the company is organized — how users think.

The test is simple in concept: if a user needed to accomplish a specific task, where would they look first? If the answer the IA provides matches the user's first instinct, the IA is aligned. If the user would need to learn the product's organizational logic before they could navigate effectively, the IA is misaligned.

The senior designer tests this against specific tasks derived from the user journeys and use cases — not in the abstract, but with concrete scenarios.

**Second pass — depth and breadth balance:**
Navigation structures can fail in two directions: too broad (many top-level categories with little depth) or too deep (few top-level categories with many nested levels). The senior designer evaluates whether the depth-breadth balance is appropriate for the content and for the frequency of use.

The general principle: items accessed frequently should be as close to the surface as possible. Items that are accessed rarely can tolerate more depth. An IA that buries frequently accessed items deep in the hierarchy to maintain organizational symmetry is optimizing for aesthetics over usability.

**Third pass — labeling clarity:**
The senior designer reads every label in the IA — every navigation item, every section name, every category — and evaluates each against two standards:

Does it use language the user actually uses? Not product jargon, not internal terminology, not feature names — the words a user would use to describe the thing they are looking for.

Does it unambiguously describe what it contains? A label that could mean multiple things, or that requires product knowledge to interpret, is a navigation failure — the user cannot predict what they will find.

**Fourth pass — overlap and gap detection:**
The senior designer looks for two structural problems: overlap (content or features that could logically belong in multiple places, creating navigation uncertainty) and gaps (content or features that have no clear home in the IA).

Overlap means users have to guess where something is. Gaps mean features that exist in the PRD have not been architecturally placed — they exist on paper but have no home in the product structure.

**Fifth pass — navigation path validation:**
The senior designer traces specific user tasks through the IA and verifies that the path from entry point to destination is navigable without requiring knowledge the user doesn't have. This is the IA's equivalent of the screen review's intent transfer test — does the structure successfully guide the user to what they need?

---

## The Standard of a Complete IA

**Structural overview:**
- The full hierarchy of the product — all levels, all sections
- Visual representation (tree diagram, site map, or equivalent) that makes the structure scannable
- Notation for dynamic vs. static sections, authenticated vs. unauthenticated areas, role-specific variations

**Navigation taxonomy:**
- Primary navigation — top-level entry points, their labels, and what they contain
- Secondary navigation — sub-sections within each primary area
- Utility navigation — account, settings, help, notifications (distinct from content navigation)
- Contextual navigation — related content links, cross-links between sections

**Labeling system:**
- All navigation labels with rationale for the terminology chosen
- Alignment between IA labels and language used in user research
- Disambiguation for any labels that might be confused with each other

**Content inventory:**
- What content or features live at each node in the hierarchy
- How content is categorized within sections that contain multiple items
- Metadata and filtering structure for sections with large content volumes

**Role and permission mapping:**
- Which sections are accessible to which user roles
- What users see when they don't have access to a section
- How the IA changes for different user types

**Entry points and landing states:**
- What the user sees at each top-level entry point
- What the landing state of each section is (what is shown by default)
- How the IA handles users who arrive via direct links rather than navigating from the home state

---

## What Senior Designers Catch That Junior Reviewers Miss

**The organization-reflecting IA:**
The most common and most serious IA failure. The product is organized around internal teams, departments, or product feature names rather than user tasks and mental models. "Finance Tools," "Operations Center," and "Admin Dashboard" are organization-reflecting labels. "Manage Budgets," "Track Shipments," and "Configure Your Account" are user-task-reflecting labels. Senior designers identify which type they are reading immediately.

**The label that requires product knowledge:**
A navigation label that users can only understand if they already know the product. "Canvas," "Hub," "Workspace" — all terms used by various products to describe different things. A label that requires a user to learn a product-specific meaning before they can navigate is a labeling failure.

**The depth-frequency mismatch:**
The most frequently accessed feature buried three levels deep because it doesn't fit neatly into the first or second level categories. Senior designers always check frequency of use against depth of placement. High-frequency items at high depth is an IA failure regardless of how well-organized the rest of the structure is.

**The overlap that creates guessing:**
A feature that could logically be placed in multiple sections, with no clear principle guiding where it actually lives. "Notifications" under "Account Settings" or under "Communications"? If the user has to guess, the IA has not made the decision clearly enough. Senior designers identify overlapping categories and check whether the IA resolves the overlap explicitly.

**The missing section for a PRD feature:**
A feature that is in the PRD but has no section in the IA. It exists as a product requirement but has not been given a home in the product structure. Senior designers cross-reference the IA against the PRD and flag unplaced features.

**The single-entry assumption:**
An IA designed for users who always enter through the home state and navigate forward from there. Real users enter products through many paths — direct links, search results, email notifications, browser history. Senior designers check whether the IA works for users who arrive at any point in the structure, not just those who navigate from the beginning.

**The role-insensitive structure:**
An IA that does not account for different user roles having different navigation needs. A product used by both contributors and administrators may need different primary navigation for each role. An IA that applies the same structure to both, with items that only administrators can access mixed with items contributors use frequently, creates a navigation experience that works poorly for both.

**The escalating depth problem:**
An IA that appears manageable at the top two levels but reveals excessive depth at the third and fourth levels. Senior designers look at the full hierarchy, not just the first two levels. An IA that requires four navigation decisions to reach a frequently-used feature has a depth problem regardless of how clean the top level looks.

---

## Violation Taxonomy

**Organization-centric structure**
The IA is organized around internal product or business structure rather than user mental models and task sequences.

**Label requiring product knowledge**
A navigation label that users cannot interpret without prior knowledge of the product's terminology.

**Depth-frequency mismatch**
A high-frequency feature placed at an inappropriate depth in the hierarchy.

**Category overlap**
Two or more sections in the IA that could logically contain the same content, without a clear principle resolving where things belong.

**Unplaced feature**
A PRD feature with no corresponding location in the IA.

**Role-insensitive structure**
An IA that applies the same structure to all user roles regardless of their different access needs and task priorities.

**Entry point gap**
The IA is designed only for users who enter from the home state and does not account for users who arrive through direct links or other non-linear paths.

**Labeling inconsistency**
Similar types of content labeled differently in different sections without a meaningful distinction between them.

---

## Cross-Document Alignment Checks

**IA → PRD:** Every feature in the PRD must have a location in the IA. The IA must support everything the PRD defines.

**IA → User Journeys:** Every navigation path described in the user journeys must be executable in the IA. Journey stages that require navigating to sections that don't exist in the IA have a structural gap.

**IA → Use Cases:** Every screen or section referenced in use cases must exist in the IA. Every navigation transition described in use cases must be supported by the IA structure.

**IA → Personas:** The IA's primary navigation should reflect the task priorities of the primary persona. If the primary persona's most frequent task is buried deep in the hierarchy while less frequent tasks are at the surface, the IA is not aligned with the persona's needs.

**IA → Design Screens:** Every screen in the design must have a home in the IA. Every path between screens must correspond to a navigation relationship in the IA.
