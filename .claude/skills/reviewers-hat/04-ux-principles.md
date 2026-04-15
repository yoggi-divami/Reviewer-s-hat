# UX Principles — Evaluation Framework

## How UX Principles Differ from UI Principles

UX principles govern behavior, flow, decision-making, and task completion. They operate at the level of what the user experiences over time — across interactions, across states, across the full path from intent to outcome. They are about what happens, not what it looks like.

UI principles govern the visual communication layer — clarity, hierarchy, visual language, affordance signaling. They operate at the level of what the user perceives at a single moment.

The distinction matters because violations often happen at one layer while the symptom appears at the other. A visual hierarchy failure (UI) causes task completion difficulty (UX). A flow architecture failure (UX) causes a screen that no amount of visual design can fix. Reviews that conflate these layers produce findings without causes.

This document covers UX. UI is covered separately.

---

## 1. Nielsen's 10 Usability Heuristics — Deep Application

These are principles, not rules. Each heuristic represents a dimension of usability that can be violated in multiple ways. The review task is not to check a box — it is to understand how this heuristic could be violated in this specific context, and whether it is.

### 1.1 Visibility of System Status

**The principle:** Users should always know what is happening. The system should provide timely, appropriate feedback for all actions and state changes.

**What this looks like in violation:**
- An action is taken with no visible response — no feedback, no loading indicator, nothing. The user cannot tell if their action was registered.
- A process is running with no indication of progress, duration, or stage. The user cannot tell if the system is working or frozen.
- A state has changed but the change is not communicated — a record was saved, a file was deleted, a message was sent — with no confirmation.
- Feedback is present but delayed, arriving after the user has already taken a second action based on the assumption the first one failed.

**What adequate visibility looks like:**
Feedback is immediate (within 100ms of action for direct manipulation, within 1 second for most operations), specific (what changed, not just that something changed), located at or near the point of action, and appropriate to the duration of the operation (a toast for a brief action, a progress bar for a long one).

**Context calibration:** Visibility failures are more severe in high-anxiety contexts (first-time users, error recovery, high-stakes actions) and less severe in expert-user contexts where the user has a strong mental model of system behavior.

**Review questions:**
- For every interactive element: what feedback does the user receive after interacting with it?
- For every process with duration: is progress communicated? Is the estimated duration communicated?
- For every state change: is the change visible without requiring the user to navigate away and return?

### 1.2 Match Between System and the Real World

**The principle:** The system should speak the user's language — using words, phrases, and concepts familiar to the user, not system-oriented terminology. It should follow real-world conventions and make information appear in a natural and logical order.

**What this looks like in violation:**
- Labels and language that reflect the system's internal model rather than the user's mental model ("Submit entity," "Fetch record," "Initialize session")
- Metaphors that are technically accurate but intuitively wrong — a "library" that works nothing like a library, a "folder" that has none of the properties of a folder
- Information presented in database order rather than task order — fields grouped by data structure rather than by the user's workflow
- Error messages in technical language that requires system knowledge to interpret ("Connection refused: ECONNREFUSED 127.0.0.1:3000")

**Review questions:**
- Read every label aloud. Does it sound like something a user would say, or something a developer would say?
- Does the navigation and information structure match how users think about the domain, or how the system is organized internally?
- Are metaphors used accurately — do they behave the way their real-world referents behave?

### 1.3 User Control and Freedom

**The principle:** Users often make mistakes or change their minds. They need clearly marked "emergency exits" — ways to undo actions, cancel processes, and recover from errors without going through extended procedures.

**What this looks like in violation:**
- A destructive action with no undo path — once done, it cannot be undone
- A multi-step process with no way to exit partway through without losing all progress
- A modal or overlay with no way to close except by completing the required action
- An action that cannot be cancelled once initiated, even when the user realizes they made a mistake
- A flow that punishes backtracking — navigating back loses form data or resets state

**What adequate control looks like:**
Every destructive action has a confirmation step and, where possible, an undo window. Every process can be interrupted. Every modal can be dismissed. Every multi-step flow retains data when navigating backward.

**The exception:** Intentional constraint for user protection. A flow that cannot be backtracked because backtracking would create an inconsistent state is a valid exception — but the constraint must be explained, not just enforced.

**Review questions:**
- What happens when the user clicks "back" from this screen?
- What happens if the user abandons a multi-step process midway?
- Is there a way to undo the most recent action? If not, is there a confirmation before it?
- Are there any flows with no exit except completion?

### 1.4 Consistency and Standards

**The principle:** Users should not have to wonder whether different words, situations, or actions mean the same thing. Platform conventions and internal consistency should be followed.

**Two types of consistency:**

**Internal consistency** — within this product, similar things look and behave the same way. The same component does the same thing everywhere. The same language means the same thing everywhere. The same visual pattern implies the same behavior everywhere.

**External consistency** — with the broader platform and convention ecosystem the product lives in. If this is a web application, it follows web conventions (links look like links, buttons look like buttons, the logo navigates home). If it is a mobile application, it follows the platform conventions (back navigation in the system location, share behavior using the system share sheet).

**What this looks like in violation:**
- The same action labeled differently on different screens ("Save" on one screen, "Apply" on another, "Confirm" on a third — for the same operation)
- The same visual component behaving differently in different contexts without clear justification
- Platform conventions violated without user benefit (a left-pointing arrow that does something other than "go back")
- Inconsistent density, spacing, or visual treatment between screens that are part of the same flow

**Review questions:**
- Is the same action labeled the same way everywhere in the product?
- Does every instance of a component behave the same way?
- Does the product follow the conventions of the platform it runs on?
- Would a user who has learned the product on one screen be surprised by how a similar screen behaves?

### 1.5 Error Prevention

**The principle:** Even better than good error messages is preventing problems from occurring in the first place. Design to eliminate error-prone conditions, or check for them and present users with a confirmation before committing to an action.

**What this looks like in violation:**
- A form with no validation until submission — the user fills out ten fields and only then learns that three are incorrect
- A destructive action available with a single click, with no confirmation, in a position where accidental clicking is likely
- A date picker that allows selection of impossible dates (booking a flight for a date in the past)
- A text field that accepts input that will cause an error on submission, without signaling the problem during input
- Actions that become irreversible without the user being warned before committing

**Prevention strategies the review checks for:**
- Inline validation on inputs with clear error conditions
- Confirmation dialogs for destructive or irreversible actions
- Constraints on inputs that prevent invalid values (rather than accepting them and failing later)
- Smart defaults that reduce the probability of error
- Contextual constraints — making unavailable options visibly unavailable rather than allowing selection followed by an error

**Review questions:**
- What errors can a user make on this screen? For each: does the design prevent the error, or only recover from it?
- Are destructive actions appropriately gated?
- Does validation happen before submission, during input, or only after submission?

### 1.6 Recognition Over Recall

**The principle:** Minimize the user's memory load by making objects, actions, and options visible. The user should not have to remember information from one part of the interface to use it in another.

**What this looks like in violation:**
- A multi-step flow where the user's selections from previous steps are not shown in the current step — they must remember what they chose
- A screen that requires the user to remember a code, a setting, or a value from a previous screen
- Options that are only available through memorized keyboard shortcuts without any visible indication
- A search interface that only shows results — not the query used, making it impossible to refine without remembering
- Icons with no labels, requiring the user to remember what each icon means

**Review questions:**
- Does the user need to remember anything from a previous screen to use this one? If so, is that information surfaced?
- Are all available actions visible, or are some hidden behind memorized interactions?
- Does the current screen provide enough context for the user to know where they are in the product without needing to remember their path?

### 1.7 Flexibility and Efficiency of Use

**The principle:** Accelerators — unseen by novice users — may speed up interaction for expert users. The design should serve both populations.

**What this looks like in violation:**
- A high-frequency task for expert users that has no shortcut and requires the same number of steps as the first time it was performed
- A bulk action that must be performed one record at a time
- A search function with no filtering or sorting — the same cognitive effort regardless of dataset size
- A configuration flow that must be repeated in full to change one option

**What this looks like done well:**
- Keyboard shortcuts for frequent actions (without removing the visible affordance for novice users)
- Bulk operations for common repetitive tasks
- Saved configurations, templates, or presets
- Progressive disclosure that shows basic options by default and advanced options on demand

**Review questions:**
- What are the highest-frequency tasks for this screen's expert users?
- Is there a faster path for those tasks than the standard path?
- Does the presence of efficiency features obscure the standard path for novice users?

### 1.8 Aesthetic and Minimalist Design

**The principle:** Every unit of information in a screen competes with every other unit. Every irrelevant or rarely-needed element reduces the relative visibility of relevant information.

**What this looks like in violation:**
- Information present on the screen that is not needed for the user's task on this screen
- Decorative elements that compete visually with functional elements
- A page with multiple elements of equal visual weight, where one should clearly dominate
- Explanatory text that explains things the user already knows, adding length without value
- Navigation options visible in contexts where they are not relevant to the user's current task

**The nuance:** Minimalist does not mean sparse. It means that everything present is earning its place. A dense data screen for expert users may be correctly minimalist — every element of that density is needed. A simple screen cluttered with guidance copy for novice users is not minimalist — the copy may be needed, but if it is all visible simultaneously, the screen is failing.

**Review questions:**
- Is every element on this screen needed for the user's task?
- Does anything on this screen compete with the primary action or primary information?
- What would be lost if any element were removed? If the answer is "nothing," that element is a finding.

### 1.9 Help Users Recognize, Diagnose, and Recover from Errors

**The principle:** Error messages should be expressed in plain language, precisely indicate the problem, and constructively suggest a solution.

**What this looks like in violation:**
- Error codes without explanation ("Error 403")
- Error messages that describe the system state without explaining what the user should do ("Request failed")
- Error messages that assign blame ("You entered an invalid value")
- Error messages that are too generic to be actionable ("Something went wrong. Please try again.")
- Error messages that are technically accurate but cognitively inaccessible to the user type

**What good error messaging looks like:**
- States what happened, in plain language
- States why it happened, if the reason is knowable and useful
- States what the user can do about it, specifically
- Is located at or near the point of error
- Does not disappear until the user has had time to read and act on it

**Review questions:**
- For every action that can fail: what error message does the user see? Is it specific, plain, and actionable?
- Are error messages located at the point of error or only at the top of the screen?
- Is the user told what to do, or only told that something is wrong?

### 1.10 Help and Documentation

**The principle:** Although it is better if the system can be used without documentation, it may be necessary to provide help. Such information should be easy to search, focused on the user's task, list concrete steps to be carried out, and not be too large.

**What this looks like in violation:**
- A complex feature with no accessible explanation
- Help that is generic rather than contextual — the user must navigate to a documentation site to find the specific answer they need
- Tooltips that restate the label rather than adding information ("Name: The name of the item")
- Help content that describes what an element is rather than how to use it

**Context calibration:** The help and documentation heuristic is more important for complex, high-stakes, or infrequently-used features. Routine interactions in a well-designed interface should not require documentation.

---

## 2. Don Norman's Design Principles

### 2.1 Affordances

An affordance is a property of an object that suggests how it should be used. In interfaces, affordances signal possible actions.

**Perceived affordances** are what the user believes they can do with an element based on how it looks. A button with raised appearance affords clicking. A text field affords typing. A slider affords dragging.

**The review question:** Do the interface elements' perceived affordances match their actual affordances? Elements that look interactive but aren't cause false affordance — the user tries to interact and fails. Elements that look static but are interactive cause missed affordance — the user never discovers the interaction.

### 2.2 Signifiers

A signifier is a signal that communicates where and how action should be taken. Affordances make action possible. Signifiers communicate that action is available.

**The review question:** Are all interactive elements explicitly signified? Is the user told — through visual cues — where to click, tap, swipe, or type?

Common signifier failures:
- Clickable text that looks like body copy
- Interactive areas with no hover state, no cursor change, no border or button appearance
- Expandable sections with no expand indicator
- Drag-and-drop interfaces with no indication that dragging is possible

### 2.3 Constraints

Constraints limit the actions available to the user, guiding them toward correct use and preventing incorrect use.

**Physical constraints** in UI: input fields that accept only numbers, date pickers that disable past dates, sliders that cap at a maximum value.

**Logical constraints**: the natural sequence of a workflow that makes certain steps unavailable until prerequisites are complete.

**The review question:** Where user error is possible, are constraints in place to prevent it? Where constraints are in place, are they visible — or do they only manifest when the user attempts the constrained action?

Invisible constraints are nearly as bad as absent constraints. A user who cannot take an action needs to know why.

### 2.4 Mappings

A mapping is the relationship between a control and its effect. Good mappings make the relationship between action and outcome feel natural and require no learning.

**The review question:** Do the controls on this screen map naturally to the effects they produce? When a user manipulates a control, do they predict the correct outcome?

Common mapping failures:
- A list of items where the "Move up" and "Move down" buttons are positioned in reverse spatial relationship to the movement they produce
- A zoom control where clicking "+" reduces size and clicking "-" increases it
- A toggle that shows the current state rather than the action that clicking will take ("Sound: On" — does clicking turn sound off, or confirm it is on?)

### 2.5 Feedback

Feedback communicates the result of an action. It closes the loop between what the user did and what the system did in response.

**The review question:** Does every action produce visible feedback? Is the feedback immediate, specific, and proportional to the action?

Feedback dimensions:
- **Timing**: immediate (under 100ms), rapid (under 1 second), or sustained (progress for long operations)
- **Location**: at or near the point of action, not only at the top of the screen
- **Specificity**: what happened, not just that something happened
- **Persistence**: long enough to be read, short enough not to become noise

### 2.6 Conceptual Model

A conceptual model is the design's explanation of how the system works — communicated through its interface, its language, and its behavior.

**The review question:** Does the interface communicate a coherent model of how it works? When the user forms a mental model based on what they see, is that model accurate?

A good conceptual model allows the user to predict system behavior in situations they haven't encountered yet. A poor conceptual model creates constant surprises — the system behaves in ways the user didn't expect, based on what the interface communicated.

---

## 3. Fitts's Law — Interaction Geometry

Fitts's Law describes the relationship between target size, target distance, and the time required to acquire the target. The further away a target is and the smaller it is, the longer it takes to reach it and the more likely it is to be missed.

**Review applications:**

**Primary action target size** — is the primary action target large enough relative to its importance? Buttons for primary actions should be larger than buttons for secondary actions, not merely differently colored.

**Proximity of frequent actions** — are actions the user takes frequently positioned close to where the user's attention and cursor naturally rest? Actions at the top of a long list, or in the far corner of a dense layout, are harder to reach — even if they are visually labeled.

**Destructive action positioning** — are destructive actions positioned away from frequently-used action zones? A "Delete" button immediately adjacent to a "Save" button is a Fitts's Law failure — the spatial proximity makes accidental activation likely.

**Touch target adequacy** — on touch interfaces, minimum target size should be 44×44 points (iOS) or 48×48dp (Material). Smaller touch targets fail accessibility requirements and cause mis-taps.

---

## 4. Hick's Law — Decision Complexity

Hick's Law states that the time to make a decision increases logarithmically with the number of options presented. Every additional option adds cognitive load to the decision.

**Review applications:**

**Option count at decision points** — how many choices is the user facing at any single moment? Is that number justified by the complexity of the decision, or has complexity been created unnecessarily?

**Navigation density** — a navigation menu with twenty items is not categorically wrong — but it requires chunking, grouping, and hierarchy to remain navigable. A flat list of twenty equal-weight options violates Hick's Law.

**Progressive disclosure** — does the interface surface options proportionally to their relevance? Showing all options simultaneously when most are irrelevant to the user's current task increases decision time without adding value.

**Default selection** — where a decision has a correct answer for most users, is a smart default provided? A smart default removes the decision for the majority and preserves choice for those who need it.

---

## 5. Gestalt Principles — Applied to UX Flow

Gestalt principles describe how the human visual system organizes visual information. In UX, they govern how users perceive grouping, sequence, and relationship.

### 5.1 Proximity
Elements that are close together are perceived as related. Elements that are separated are perceived as distinct.

**Review application:** Does the spatial arrangement of elements match their logical relationships? Are elements that belong together grouped together? Are elements that are logically distinct spatially separated?

**Common violation:** A form where the label for a field is spatially closer to the wrong field — the user associates the label with the incorrect input.

### 5.2 Similarity
Elements that look alike are perceived as belonging to the same category or having the same behavior.

**Review application:** Do visually similar elements behave similarly? Are elements with different behaviors visually distinct?

**Common violation:** Buttons and links styled identically — the user cannot distinguish between navigation actions and form actions.

### 5.3 Continuity
The eye follows paths and continues in the direction of the path. Interrupted paths cause confusion; continuous paths guide attention.

**Review application:** Does the intended reading path match the natural path the eye follows? Are users being guided through content in the intended order?

**Common violation:** A two-column layout where the reading order is ambiguous — does the user read across or down?

### 5.4 Closure
The eye completes incomplete shapes and fills in gaps. Deliberately incomplete forms can create anticipation.

**Review application:** Are incomplete UI elements (cards with partial content, progress bars, pagination indicators) creating appropriate anticipation or inappropriate confusion?

### 5.5 Figure/Ground
The eye separates the primary subject (figure) from the background (ground). Primary content should be clearly distinguishable from supporting context.

**Review application:** Is the primary content clearly distinguished from the surface it appears on? Are foreground and background clearly separated?

**Common violation:** Low contrast between content and background, causing the figure/ground relationship to collapse and reducing readability.

---

## 6. Cognitive Load Theory — Applied to UX

Cognitive load theory distinguishes between types of mental effort and their impact on comprehension and performance.

### 6.1 Intrinsic Load
The cognitive effort inherent to the task itself — the complexity of what the user is trying to accomplish. This cannot be reduced by design; it is the nature of the problem.

**Review application:** Is the intrinsic load of this task well-understood? Is the design calibrated to the actual complexity of the task — not more demanding, not falsely simplifying?

### 6.2 Extraneous Load
The cognitive effort introduced by poor design — unnecessary steps, confusing layouts, ambiguous labels, poor visual hierarchy. This is entirely within the design's control and should be minimized.

**Review application:** What cognitive effort on this screen is being created by the design, not by the task? Every instance of extraneous load is a finding.

Extraneous load sources:
- Labels that require interpretation
- Visual hierarchy that doesn't match information hierarchy
- Inconsistent patterns that require the user to relearn conventions
- Missing feedback that makes the user uncertain about system state
- Multiple equally-weighted elements that require the user to determine priority

### 6.3 Germane Load
The cognitive effort that builds useful mental models — learning that transfers to future interactions. Not all cognitive effort is waste. Some is investment.

**Review application:** Is the design creating productive cognitive load — the kind that helps users build understanding they can use elsewhere? Or is it creating unproductive load — the kind that only serves this interaction and transfers nowhere?

---

## 7. Mental Model Alignment

### 7.1 What a Mental Model Is
A mental model is the user's internal representation of how the system works — built from prior experience with similar systems, from the current interface's design language, and from the feedback received during use. Users interact with the system based on this model, not based on how the system actually works.

### 7.2 Review Application
The review question is: does the interface reinforce an accurate mental model, or does it create an inaccurate one?

Mental model failures manifest as:
- **Surprise** — the user expects one outcome and receives another
- **Confusion** — the user cannot predict what will happen before taking an action
- **Failed inference** — the user tries to apply knowledge from a similar system and it doesn't transfer

### 7.3 Convention Violations as Mental Model Failures
When an interface violates platform conventions or widely-established UX patterns, it creates mental model failures by default — the user's model is built from those conventions, and the violation contradicts the model.

Convention violations require explicit justification. The review question is: does the benefit of this deviation outweigh the mental model disruption it creates?

---

## 8. Task Flow Integrity

### 8.1 The Critical Path
For every screen, there is a critical path — the sequence of actions the user must take to accomplish the screen's primary purpose. Task flow integrity checks whether the critical path is the shortest path, and whether everything else on the screen gets out of its way.

**Review questions:**
- Count the steps from arriving at this screen to completing the primary action. Is each step necessary?
- Are there steps that could be eliminated through smart defaults, progressive disclosure, or automation?
- Is the critical path unobstructed — does the visual hierarchy, action positioning, and label clarity all support rapid completion?

### 8.2 Decision Point Overhead
Every decision point in a flow adds cognitive overhead. Not all decision points are avoidable — some decisions must be made by the user. But decision points that exist because the system hasn't made a choice that it could make are design failures.

**Review question:** For each decision point in this flow — is this a decision the user should make, or one that the system could make on their behalf (through a smart default, a rule, or a learned preference)?

### 8.3 Flow Interruption
A flow interruption is anything that breaks the user's path from intent to completion — an unexpected screen, an unexplained requirement, a mandatory step that appears irrelevant to the user's goal.

**Review question:** Is there anything in this flow that would cause a user to stop and wonder if they are doing the right thing, on the right path, or if they have made a mistake?
