# Design Patterns — Catalog and Contextual Evaluation

## How Patterns Differ from Principles

A principle is a rule derived from human cognition or behavior — it applies broadly across contexts. A pattern is a repeated solution to a recurring problem — it applies specifically to the context it was designed for.

This distinction is critical for review: a principle violation is always a finding. A pattern violation requires contextual evaluation — is the pattern being violated because it is the wrong pattern for this context, or is it being violated incorrectly within a context where it is the right pattern?

The hat evaluates patterns along three dimensions:
1. **Correctness of pattern selection** — is this the right pattern for this problem?
2. **Correctness of pattern implementation** — is the selected pattern implemented according to its conventions?
3. **Correctness of pattern deviation** — if the pattern is modified, is the modification justified and coherent?

Pattern misselection and pattern misimplementation are different findings requiring different responses. Misselection is an architectural problem. Misimplementation is an execution problem.

---

## 1. Navigation Patterns

Navigation patterns define how users move between states, screens, and sections of the product. The pattern selected must match the structure and depth of the information architecture.

### 1.1 Tab Bar (Bottom Navigation)

**Designed for:** Top-level navigation between 3–5 primary destinations in a mobile application.

**Correctness conditions:**
- 3–5 items maximum. More than 5 creates a bar that is too dense for fast visual parsing. Fewer than 3 rarely justifies a persistent tab bar.
- Each tab represents a distinct top-level destination, not an action
- The active tab is clearly indicated through color and/or icon state change
- Tabs are persistent — visible on every screen within the application
- Tab labels accompany icons (icon-only tab bars require high universality icons)

**Misapplication findings:**
- Used with more than 5 items — architectural problem requiring restructuring
- Used for actions rather than destinations (a "compose" tab that triggers creation, not navigation)
- Not persistent — appearing only on some screens within the navigation level
- Used on desktop at full-width — the pattern is designed for mobile touch navigation, not pointer navigation

**Pattern misimplementation findings:**
- Active state not clearly distinguished from inactive
- Icon-only tabs with low-universality icons
- Unequal tab widths that suggest hierarchy within the tab bar (all tabs should be equal weight)

### 1.2 Side Navigation / Sidebar

**Designed for:** Applications with significant navigation depth and multiple top-level sections, primarily on desktop. Well-suited to products where users navigate frequently between sections.

**Correctness conditions:**
- Appropriate for applications with 5+ navigation items or items requiring text labels
- Navigation items reflect the full scope of the application (not a subset of primary sections)
- Sidebar can collapse to icon-only state on desktop for space efficiency
- Active section is clearly indicated
- Nesting within the sidebar is limited to one level; deeper nesting requires a different navigation pattern

**Misapplication findings:**
- Used for applications with 3 or fewer primary sections — a tab bar or top navigation is more appropriate
- Used on mobile at full sidebar width — mobile sidebar should drawer-pattern (overlays, does not displace content)
- Used for actions, not sections

**Pattern misimplementation findings:**
- Multiple levels of nested navigation creating unclear hierarchy
- Active state not visible at a glance
- Sidebar that cannot be collapsed in an application where screen space is constrained

### 1.3 Breadcrumb Navigation

**Designed for:** Showing the user's current position within a hierarchical information structure, enabling upward navigation through the hierarchy.

**Correctness conditions:**
- Appropriate when the hierarchy has 3 or more levels
- Each breadcrumb item represents a navigable level the user has passed through
- The current level is shown but not linked (it is the user's current location)
- Breadcrumbs reflect the information hierarchy, not the user's navigation history

**Misapplication findings:**
- Used in a flat structure with 2 or fewer levels — adds navigation complexity without benefit
- Used as a substitute for primary navigation
- Breadcrumbs that reflect navigation history rather than information hierarchy (creating different breadcrumbs for the same page depending on how the user arrived)

### 1.4 Hamburger Menu

**Designed for:** Concealing navigation on space-constrained screens where the navigation does not need to be persistently visible.

**Correctness conditions:**
- Appropriate on mobile when 5+ navigation items cannot fit in a tab bar
- Used when navigation frequency is low (users spend most time in one section)
- Always accompanied by a visible label or clear cultural recognition of the icon

**Misapplication findings:**
- Used on desktop without space constraints — hides navigation that should be visible
- Used when navigation frequency is high — users should not have to open the menu repeatedly to access frequent destinations
- Used for applications with 3 or fewer items — tab bar or top navigation is appropriate

### 1.5 Stepper / Progress Navigation

**Designed for:** Multi-step linear processes where the user must complete steps in sequence and the total number of steps is finite and knowable.

**Correctness conditions:**
- Step count is visible (user knows how many steps total)
- Completed steps are visually distinguished from current and upcoming steps
- Navigation between completed steps is possible (the user can go back)
- Step labels communicate what each step accomplishes, not just what order it occupies

**Misapplication findings:**
- Used for non-linear processes where steps can be completed in any order
- Step count not communicated — user cannot tell how long the process is
- Used for a process with more than 7 steps — cognitive overhead of tracking step position increases to the point of distraction
- Steps labeled by number only ("Step 1, Step 2") without communicating content

---

## 2. Input and Form Patterns

### 2.1 Single-Page Form

**Designed for:** Short forms (fewer than 7 fields) where all fields are related to a single task and the cognitive overhead of the full form is low.

**Correctness conditions:**
- All fields are visible simultaneously
- Related fields are visually grouped
- Required vs. optional fields are clearly distinguished
- Inline validation is present for fields with clear correctness criteria

**Misapplication findings:**
- Used for forms with many unrelated sections — multi-section forms should use progressive disclosure or multi-step patterns
- Used for high-cognitive-overhead forms where seeing all fields simultaneously is overwhelming

### 2.2 Multi-Step Form

**Designed for:** Long or complex forms where grouping questions by category and presenting them sequentially reduces cognitive load.

**Correctness conditions:**
- Each step has a coherent logical group of related fields
- Step count and current position are communicated
- Progress is saved between steps (navigating back does not clear earlier fields)
- The user can review all entered data before final submission

**Misapplication findings:**
- Used for forms with 3 or fewer fields — the multi-step overhead is not warranted
- Steps that don't group logically — arbitrary divisions that don't help the user
- No back navigation or data loss on back navigation

### 2.3 Inline Validation

**Designed for:** Forms where individual fields have clear correctness criteria that can be evaluated before submission.

**Correctness conditions:**
- Validation triggers at the right moment — typically on blur (when the user leaves the field), not on keystroke (too aggressive) and not only on submission (too late)
- Error messages are specific — "Enter a valid email address" not "Invalid input"
- Error messages are located at the field, not at the top of the form
- Success state is indicated for fields where successful input is not obvious (password strength, username availability)

**Misapplication findings:**
- Validation on every keystroke — triggers errors before the user has finished typing
- Validation only on submission — the user fills out the entire form before learning about errors
- Generic error messages that don't tell the user what to correct

### 2.4 Progressive Disclosure in Forms

**Designed for:** Forms where some fields are only relevant based on earlier selections, and showing all fields simultaneously would create confusion about relevance.

**Correctness conditions:**
- Conditional fields appear only when the condition that makes them relevant is true
- The appearance/disappearance of conditional fields is smooth and understandable — the user is not confused about where new fields came from
- The final structure of the form can be reasonably predicted from the initial state

**Misapplication findings:**
- Conditions that are not obvious — the user cannot predict which fields will appear based on their selections
- Conditional fields that appear with a delay, making the user uncertain whether the form has updated

---

## 3. Data Display Patterns

### 3.1 Table

**Designed for:** Displaying structured data with multiple attributes per item, where comparison across items is a primary use case.

**Correctness conditions:**
- Column headers accurately describe the data in each column
- Columns are ordered by importance or frequency of reference
- Sortable columns are indicated and functional
- Tables have a defined behavior for long cell content (truncation, wrapping, expansion)
- Row hover states are present to help users track which row they are reading
- Tables at narrow widths adapt (horizontal scroll, card view, or priority column collapsing)

**Misapplication findings:**
- Used when comparison across items is not the primary use case — a list or card layout is more appropriate for single-attribute browsing
- Used for small datasets (fewer than 5 items) where a list would be sufficient
- Fixed-width columns on responsive surfaces — breaks on smaller screens

### 3.2 Card Layout

**Designed for:** Displaying items where each item has multiple attributes and visual browsing is the primary use case (as opposed to comparison).

**Correctness conditions:**
- Cards have a clear visual hierarchy within the card (primary information, secondary information, action)
- Cards are consistent in structure across all items in the collection
- Cards have a defined behavior for variable content lengths
- Cards indicate interactivity (hover states, cursor changes)

**Misapplication findings:**
- Used where comparison across many attributes is the primary task — a table is more appropriate
- Inconsistent card structure where some cards have elements others don't — creates visual disorder and user uncertainty

### 3.3 List

**Designed for:** Displaying items where the primary attribute is text and the use case is scanning and selection.

**Correctness conditions:**
- List items are visually separated (through spacing, rules, or background alternation)
- Selected state is clearly communicated
- Long lists have filtering, sorting, or search functionality
- List items communicate their interactivity

**Misapplication findings:**
- Used for rich multi-attribute items where a card would be more appropriate
- Used without search or filtering for long lists — cognitive overhead of visual scanning becomes excessive

### 3.4 Empty State

**The finding:** Empty states are among the most important and most neglected design elements. They are frequently the first thing a new user sees and the most critical moment for communicating what the product is for.

**Correctness conditions for an empty state:**
- Communicates why the state is empty (no data yet, no results for this filter, no items added)
- Communicates what the user can do about it (with a direct call to action where appropriate)
- Uses language that matches the emotional context (a new user's empty state should be encouraging; a filtered empty state should be neutral)
- Is not just a blank space with no message

**Types of empty states and their requirements:**

**First-time empty state:** The user has no data because they haven't created any yet. Must communicate the value of creating data and provide a direct path to creating it.

**Filtered empty state:** The user's current filters return no results. Must communicate that results exist but are filtered out, and provide a path to adjust or clear filters.

**Error empty state:** Data failed to load. Must communicate that something went wrong (without assigning blame) and provide a recovery path.

**Genuinely empty state:** There is no data and there cannot be, given the user's permissions or situation. Must communicate this clearly without implying the user can do something about it.

### 3.5 Loading State

**Correctness conditions:**
- Content areas that will load data show a loading indicator immediately, before data arrives
- Loading indicators are proportional to the scope of the loading (a spinner for a small component, a skeleton for a full page)
- Loading indicators communicate that the system is working, not frozen
- Long-loading states (more than 3 seconds) show progress or an estimated duration

**Skeleton screens vs. spinners:**
Skeleton screens (placeholder layouts that match the structure of incoming content) are superior to generic spinners for two reasons: they set expectations about what content is coming, and they reduce perceived loading time by giving the user something to orient to while waiting. They are appropriate when the structure of content is knowable before the content itself arrives.

Spinners are appropriate for small, contained loading contexts where skeleton structure would be disproportionate.

---

## 4. Feedback and Notification Patterns

Each notification pattern has a severity and persistence contract. Using a pattern outside its contract creates confusion about urgency and importance.

### 4.1 Toast / Snackbar

**Contract:** Temporary (3–5 seconds), low-to-medium urgency, confirmation of a completed action.

**Appropriate use:** "File saved," "Message sent," "Settings updated" — confirmations of user-initiated actions with positive or neutral outcomes.

**Misapplication:**
- Used for errors that require action — toasts disappear, and an error requiring user action must persist until addressed
- Used for complex messages that require more reading time than the display duration
- Multiple simultaneous toasts — creates a stack of notifications that overwhelm the user
- Used for destructive action confirmations where the user should have the ability to undo — the "undo" action in a toast is appropriate, but requires a longer duration

### 4.2 Modal Dialog

**Contract:** Persistent, high urgency, requires user decision before proceeding.

**Appropriate use:** Destructive action confirmations. Critical errors that block workflow. Required decisions that cannot be made in the background.

**Misapplication:**
- Used for low-urgency notifications that could be an inline message or toast
- Used for complex flows that require scrolling — the modal container is not designed for long-form content
- Used too frequently — each modal interrupts the user's workflow. Overuse trains users to dismiss modals without reading them.
- Dismissible by clicking outside for a non-dismissible operation — if the operation requires a decision, the modal should only be dismissible by making the decision

### 4.3 Inline Alert / Banner

**Contract:** Persistent, medium urgency, contextual to the current screen or section.

**Appropriate use:** Form-level validation summaries. Section-level notifications that affect the current context. Persistent warnings that the user should be aware of but that don't block action.

**Misapplication:**
- Used for transient feedback that should be a toast
- Used for page-level announcements that affect the entire application — a system banner at the top of the viewport is more appropriate

### 4.4 Badge / Indicator

**Contract:** Non-intrusive, persistent, numeric count of items requiring attention.

**Appropriate use:** Unread message counts. Pending action counts. New item indicators.

**Misapplication:**
- Used for counts that exceed 99 without a "99+" display pattern — three-digit numbers do not fit the badge format
- Used for counts that are not actionable — a badge implies there is something to do; a badge for a non-actionable count creates anxiety without providing a resolution path
- Not updating in real time when the underlying count changes

---

## 5. Confirmation and Destructive Action Patterns

### 5.1 Confirmation Before Destruction

**The principle:** The severity of the confirmation gate should be proportional to the cost of the action.

**Reversible actions (can be undone):** Inline undo within a toast is sufficient. No separate confirmation required.

**Moderate-consequence actions (recoverable with effort):** A confirmation dialog with clear description of what will happen and distinct "Confirm" and "Cancel" buttons.

**High-consequence actions (difficult or impossible to recover):** A confirmation dialog that requires the user to actively demonstrate understanding — typing the name of what will be deleted, or explicitly confirming a specific consequence.

**Review findings:**
- Destructive actions without any confirmation gate — critical finding
- Confirmation dialogs that use the same visual style for "Confirm" and "Cancel" — the user must read carefully to distinguish action from cancellation
- Confirmation dialogs where the destructive action button is the default (focused) button
- "Are you sure?" confirmations without describing what will happen — the user is confirming their intent to proceed, not their understanding of the consequences

### 5.2 Undo Over Confirmation

Where possible, undo is preferable to confirmation as a safety mechanism. A confirmation asks the user to pause and think before acting. Undo allows the user to act immediately and reverse if necessary. Undo has a lower cognitive overhead and a lower friction cost.

**Appropriate undo contexts:** Archiving, moving, removing from a list, sending (with a brief undo window), configuration changes.

**Confirmation remains appropriate when:** The action cannot be reversed (permanent deletion from a database with no recycle bin), the action affects others (sending an email, publishing content to a public audience), or the action has immediate external effects (a payment, a physical world trigger).

---

## 6. Search and Filter Patterns

### 6.1 Keyword Search

**Designed for:** Finding a specific item or set of items by text content when the user knows what they are looking for.

**Correctness conditions:**
- The search query is visible and editable after submission
- Results indicate what was searched for ("Showing results for 'invoice template'")
- Empty results distinguish between "no results exist" and "your query didn't match" (and suggest corrections for the latter)
- Search is accessible from a consistent, predictable location

### 6.2 Faceted Filter

**Designed for:** Browsing and narrowing a dataset by multiple attributes simultaneously when the user doesn't know exactly what they're looking for.

**Correctness conditions:**
- Active filters are visible and individually removable
- A "clear all" option is available when multiple filters are active
- Filter options show counts (how many results will remain if this filter is applied)
- Filters update results in real time or on explicit application, consistently — not a mix of both

**Misapplication findings:**
- Faceted filter on a small dataset (fewer than 20 items) — the overhead of filter UI is not warranted
- Filters that are not visible when applied — the user cannot tell what is filtering their results

### 6.3 Sort

**Designed for:** Reordering a visible dataset by a specific attribute when the user wants to find items at the extremes (newest, oldest, highest-rated, lowest-priced).

**Correctness conditions:**
- Current sort order is clearly indicated
- Sort direction (ascending/descending) is controllable and indicated
- Sort persists across pagination — the user on page 2 sees page 2 of the sorted dataset, not an unsorted second page

---

## 7. Onboarding Patterns

### 7.1 Empty State Onboarding

**Designed for:** Communicating value and guiding action at the moment the user first encounters an empty state.

This is the most contextually appropriate onboarding pattern — it appears at the exact moment the user needs guidance, in the exact location where action should be taken.

**Correctness conditions:**
- Communicates what this space will contain and why it is valuable
- Provides a direct action to begin populating the space
- Disappears once the user has taken action (does not persist as a persistent overlay)

### 7.2 Coach Marks / Tooltips

**Designed for:** Highlighting specific features or interactions that the user may not discover independently.

**Correctness conditions:**
- Appear at the point of relevance — not in a general "tour" disconnected from the user's current task
- Dismissible — the user can close them without completing the guided action
- Not more than 3–4 in sequence — longer sequences lose the user's attention

**Misapplication findings:**
- Coach marks that appear before the user has any context for what they're being coached on
- Non-dismissible coach marks that block the interface until completion
- Coach marks for features that are self-evident from good design — onboarding is a substitute for clarity, not a supplement to it

### 7.3 Interactive Walkthrough

**Designed for:** Complex products where the user must complete a specific setup or configuration before the product has value.

**The onboarding standard:** Onboarding should be as short as possible while being as clear as necessary. Every step in an onboarding flow should answer the question: "Would the user be able to get value from the product without completing this step?" If yes, remove the step.

---

## 8. Pattern Violation vs. Principle Violation — Classification Guide

The review must distinguish between these two finding types because they have different causes and different resolution strategies.

**Pattern violation:** The wrong pattern was selected for the problem, or the correct pattern was implemented incorrectly.
- Resolution: change the pattern selection (architectural) or correct the implementation (execution)

**Principle violation:** The design violates a fundamental rule of human cognition or perception.
- Resolution: change the design decision that violates the principle — the pattern used is not the issue

**Both simultaneously:** A pattern selected correctly but implemented in a way that violates a principle.
- Resolution: correct the implementation while preserving the pattern selection

**Example:**
A dropdown used for navigation (pattern misapplication) + the dropdown has no selected state indicator (principle violation — visibility of system status).
- Finding 1: navigation pattern misapplication — replace dropdown with appropriate navigation component
- Finding 2: within the existing implementation, the selected state is not communicated — this is a finding regardless of whether the pattern is changed
