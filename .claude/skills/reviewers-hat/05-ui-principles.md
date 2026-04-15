# UI Principles — Evaluation Framework

## How UI Principles Operate

UI principles govern what the user perceives at a single moment — the visual communication layer of the interface. They operate independently of flow and behavior, addressing whether the screen, as a static visual object, communicates correctly.

The distinction from UX: UX is about what happens over time. UI is about what is communicated right now, in this frame, before any interaction occurs. A screen can have correct UX flow and broken UI communication — or correct visual design and broken UX architecture. These are separate failure modes requiring separate evaluation.

UI review is conducted as if the screen were a still image. The questions are: what does this communicate? To whom? With what clarity? With what accuracy?

---

## 1. Visual Hierarchy

### 1.1 What Visual Hierarchy Is

Visual hierarchy is the arrangement of elements in a way that guides the viewer's attention in a specific sequence — from most important to least important. It is the interface's argument about what matters and in what order.

Hierarchy is communicated through five primary visual attributes, applied in combination:

**Size** — larger elements receive attention first. Size is the most fundamental hierarchy signal.

**Weight** — heavier type and thicker strokes read as more important than lighter ones. Weight is the most reliable signal at close visual range.

**Contrast** — elements with higher contrast against their background read as more prominent. Contrast is the mechanism behind color hierarchy.

**Position** — in left-to-right reading cultures, the upper-left position is where attention begins. Primary elements placed at the top command initial attention; elements placed at the bottom or right receive it later.

**Color** — saturated, high-chroma colors read as more prominent than neutral or muted ones. Color is hierarchy's most ambiguous signal — it requires consistent application to be meaningful.

### 1.2 The Three-Level Test

A correctly designed screen has exactly three hierarchy levels visually distinguishable:

**Level 1 (Primary):** The most important element — usually the primary heading, the primary action, or the primary data point. There should be one element at this level. If there are two, there is no hierarchy — there is competition.

**Level 2 (Secondary):** Supporting information, secondary actions, contextual labels. Multiple elements can share this level.

**Level 3 (Tertiary):** Metadata, supplementary information, legal text, timestamps. Low visual weight, present but not demanding attention.

**The review test:** Without reading content, can you rank all elements on the screen by importance using only their visual properties? If the ranking produced by visual weight matches the actual informational priority, hierarchy is working. If it doesn't match — if less important elements appear heavier than more important ones — hierarchy is broken.

### 1.3 Hierarchy Failures

**Flat hierarchy** — all elements appear at roughly the same visual weight. Everything competes; nothing dominates. The user must read the entire screen to determine what matters.

**False hierarchy** — visual weight signals are present but map to the wrong content. A decorative heading that is visually dominant over functional content. A primary action button that is smaller than a secondary action button.

**Competing primaries** — more than one element claiming the Level 1 position. The user's eye is pulled in multiple directions simultaneously. Decision paralysis at the visual level.

**Hierarchy by convention only** — elements that communicate their level through position or label convention ("Here is the heading: ...") rather than through visual weight. These screens have no real hierarchy — they have labeled hierarchy, which only works for users who are reading carefully.

---

## 2. Typography System

### 2.1 Type Scale

A type scale is a system of predefined font sizes with specific relationships between them. Correct type scales use mathematical ratios (Major Third: 1.25, Perfect Fourth: 1.333, Major Second: 1.125) to create size relationships that are visually harmonious and hierarchically legible.

**The review test:** Are the type sizes in use on this screen derived from a consistent scale, or are they ad hoc values chosen per element? Ad hoc sizes produce screens where hierarchy cannot be reliably communicated — the relationships between sizes are not systematic.

**Minimum viable type scale for most interfaces:**
- Display/Hero: for high-impact headings in marketing or landing contexts
- Heading 1: primary screen-level heading
- Heading 2: section-level heading
- Heading 3: subsection or card heading
- Body: primary reading text (minimum 16px for web, 14px for dense data interfaces)
- Caption/Small: metadata, timestamps, labels (minimum 12px, never smaller for body text)
- Label: form labels, input labels (may differ from caption in weight)

### 2.2 Readability Standards

**Line length:** Optimal reading line length is 45–75 characters (approximately 60–80 words per paragraph). Lines shorter than 45 characters cause excessive eye return movement. Lines longer than 75 characters cause readers to lose their place.

**Line height:** Body text should have a line height of 1.4–1.6× the font size. Below 1.4, lines feel cramped and readers lose their place between lines. Above 1.6, the text feels disconnected.

**Letter spacing:** Body text should not be letter-spaced (tracked) — it reduces readability. Letter spacing may be used on display text or uppercase headings to compensate for the reduced legibility of capital letters at small sizes.

**Contrast for text:** WCAG AA minimum requires 4.5:1 contrast ratio for normal text, 3:1 for large text (18px+ regular or 14px+ bold). WCAG AAA requires 7:1 for normal text. These are minimums, not targets — in contexts with visual noise or low lighting, higher contrast is always preferable.

### 2.3 Type Weight and Meaning

Weight should be used to communicate hierarchy, not as decoration. Bold text signals importance. If everything is bold, nothing is bold — the signal is neutralized.

Common violations:
- Using bold for elements that are not more important than surrounding text
- Using light weight for elements that require attention
- Mixing type weights arbitrarily within the same semantic level

### 2.4 Semantic Consistency

The same typographic treatment should appear at the same hierarchical level throughout the product. An H2 heading on one screen should be visually identical to an H2 heading on another screen. A form label should always look the same. Caption text should always look the same.

Violations of semantic consistency create a product that feels assembled rather than designed — each screen having its own internal logic but no shared visual language.

---

## 3. Color System

### 3.1 Color as Communication

Color communicates before language. It signals category, status, priority, and relationship faster than text can be read. Used correctly, color reduces cognitive load by allowing the user to interpret information without reading. Used incorrectly, it adds noise without meaning.

The review framework for color:

**Is color being used to communicate, or to decorate?** Decorative color use — colors applied to make the interface "look better" without carrying semantic meaning — is not a violation, but it should not compete with semantic color signals. When decorative color and semantic color occupy the same visual space, the semantic signal is diluted.

**Is the color system semantic and consistent?** The minimum semantic color vocabulary:
- **Error/Danger:** Typically red — communicates something has gone wrong or an action is destructive
- **Warning:** Typically amber/orange — communicates caution, potential issue, or a reversible risk
- **Success:** Typically green — communicates correct state, completion, or confirmation
- **Information/Neutral:** Typically blue — communicates neutral information or a neutral action
- **Primary:** The brand/product color — communicates the primary action or focus state

### 3.2 Color Without Color

A correctly designed interface works for users who cannot perceive color — whether due to color vision deficiency (approximately 8% of male users) or because the interface is rendered in a context where color is unavailable (monochrome display, print, certain assistive technologies).

**The review test:** Remove all color from the screen (convert to grayscale). Do all semantic distinctions remain readable? Can error states still be identified as error states? Can primary actions still be identified as primary?

If the answer is no — if the only distinguishing factor between states is color — the design has a critical accessibility failure. Color must always be accompanied by a secondary signal: shape, icon, label, or pattern.

### 3.3 Color Contrast

Contrast failures are some of the most common and most serious UI failures. They affect readability for all users and accessibility compliance for users with visual impairment.

**WCAG contrast requirements:**
- Normal text (under 18px regular or 14px bold): minimum 4.5:1 (AA), 7:1 (AAA)
- Large text (18px+ regular or 14px+ bold): minimum 3:1 (AA), 4.5:1 (AAA)
- Interactive components and graphical objects: minimum 3:1 (AA)
- Decorative elements: no requirement

**Review approach:** Check all text against its background. Check all interactive elements against their background. Check the interface in its various states — the contrast of a button in its hover or focus state may differ from its resting state.

### 3.4 Color Palette Discipline

A coherent color palette uses a limited set of colors applied consistently. The more colors present in an interface, the harder it is to communicate meaning through color.

**The review question:** How many distinct colors are in use on this screen? Could any of them be consolidated without losing semantic meaning? Is every color present carrying a specific meaning, or are some purely arbitrary?

---

## 4. Spacing and Layout System

### 4.1 The Spacing Scale

Spacing in a correctly designed interface is not arbitrary. It is derived from a base unit and a scale — typically an 8px base unit with multiples and half-steps (4, 8, 12, 16, 24, 32, 48, 64).

Arbitrary spacing — spacing values chosen per element, per screen, without reference to a scale — creates layouts that feel inconsistent even when they appear visually similar. Users do not consciously perceive spacing inconsistencies, but they produce a low-level sense of disorder that degrades perceived quality.

**The review question:** Do the spacing values in use appear to follow a systematic scale? Are similar relationships (component padding, section gaps, item spacing within a list) consistently sized across the screen?

### 4.2 Proximity as Semantic Signal

Spacing communicates grouping. Elements that are close together are perceived as related. Elements that are separated are perceived as distinct. The spacing relationships on a screen are a semantic communication layer operating below the content layer.

**Common spacing violations:**

**Insufficient separation between logical sections** — sections that are distinct in content but separated only by a thin rule or minimal spacing. The proximity implies relationship that doesn't exist.

**Inconsistent internal spacing within components** — a card with different padding on each side, creating an asymmetrical visual container that feels unstable.

**Global spacing that doesn't respect content relationships** — applying the same gap between all elements regardless of their logical relationship, treating visual rhythm as more important than semantic communication.

### 4.3 Layout Grid

A layout grid defines the column structure, gutters, and margins that constrain element placement on a screen. A consistent layout grid produces screens that feel organized and related to each other. Screens that deviate from the grid feel ad hoc.

**Review questions:**
- Do elements align to a consistent grid structure?
- Are margins and gutters consistent across the screen?
- When the screen is placed next to other screens in the same product, does the layout feel like it belongs to the same system?

### 4.4 Content Resilience Under Spatial Constraints

Layout must work when content varies from the designed state. The designed state is always the ideal case — names are short, descriptions are the right length, images are the right ratio.

**Review tests for content resilience:**
- What happens when a name is twice the designed length?
- What happens when there is no description (empty field)?
- What happens when the container is narrower than the designed width?
- What happens when there are zero items, one item, and one hundred items in a list?

---

## 5. Component Integrity

### 5.1 Design System Compliance

In any product with a design system, components are defined with specific structure, behavior, and variant rules. Component integrity review checks whether components are used in accordance with those definitions.

**Review questions:**
- Is this component from the design system, or is it a custom implementation that approximates a system component?
- If it is a custom implementation: is the deviation justified by a requirement the system component cannot meet?
- Are the correct variant and state combinations in use? (Not using a "primary" variant for a secondary action, for instance.)
- Are components used at the correct density and size for the context?

### 5.2 Component Stretching

Component stretching occurs when a component is used in a context for which it was not designed, forcing it into behaviors its design does not support.

**Common stretching failures:**
- A toast notification being used for persistent information (toasts are designed for temporary feedback)
- A dropdown being used for navigation (dropdowns are designed for selection within a form)
- A modal being used for multi-step flows that require significant scrolling
- A card component being used as a primary content container for a page-level layout

**Review question:** Is every component on this screen doing the job it was designed to do? Or is any component being forced into a role that a different component would serve better?

### 5.3 Component Consistency Across Instances

When the same component appears multiple times on a screen or across screens, it should look and behave identically across all instances. Divergences suggest one of three things: a design error (inconsistent application of the component), a system gap (the component doesn't have a variant for this context), or an intentional deviation (the context requires different behavior). The first two are findings. The third requires justification.

---

## 6. Iconography

### 6.1 Universality of Icon Meaning

Icons communicate meaning through visual convention. The degree to which an icon's meaning is universally understood varies enormously.

**High universality icons** (meaningful without labels for most users): home, search, settings/gear, close/X, menu/hamburger, play, pause, share (iOS-style), cart, heart/like, download, upload, edit/pencil.

**Low universality icons** (require labels to be reliably understood): most domain-specific icons, any icon representing an abstract concept, icons that have different meanings across platforms.

**Review rule:** Any icon with low universality must have a label. Any icon without a label must have a tooltip available. Icons that communicate critical information or trigger primary actions should always have labels — the visual scan time saved by removing the label is not worth the comprehension loss.

### 6.2 Icon Visual Consistency

All icons in an interface should belong to the same visual family — consistent stroke weight, consistent corner radius, consistent level of visual complexity. Mixing icon styles within the same interface creates visual noise that the eye registers as disorder even if the brain doesn't consciously identify the source.

**Review questions:**
- Are all icons at consistent visual sizes?
- Do all icons share stroke weight and corner radius?
- Are any icons significantly more detailed or more simplified than the rest?

### 6.3 Icon vs. Text

Icons are not always better than text. The instinct to replace text labels with icons in the interest of "clean" design frequently produces interfaces that are less understandable, not more visually clean.

**When icons are appropriate:** High-frequency actions where the icon is universally understood. Space-constrained contexts where the label cannot fit. Supporting a text label (icon + text is almost always better than icon alone).

**When text is better:** When the icon's meaning is not universal. When the action is infrequent and the user should not be expected to have memorized the icon. When the action has consequences significant enough to require explicit labeling.

---

## 7. Density and Breathing Room

### 7.1 Information Density as a Design Choice

Information density is not inherently right or wrong — it is a design choice that should be matched to the user's context and the nature of the content.

**High density is appropriate when:**
- The user is an expert who wants maximum information with minimum navigation
- The content is data that requires comparison across many values simultaneously
- Screen real estate is genuinely constrained (mobile, small displays)

**Low density is appropriate when:**
- The user is a novice who needs guidance and clarity over data volume
- The content is complex and benefits from visual breathing room for comprehension
- The user is in a high-stakes context (medical, financial) where errors have high cost

**The review question:** Is the density of this screen matched to the user's context and the nature of the content? Or has density been chosen for aesthetic reasons (sparse feels premium; dense feels technical) without regard to whether it serves the user?

### 7.2 Whitespace as a Communication Tool

Whitespace is not empty space. It is an active design element that communicates separation, grouping, and hierarchy. The review question is not "is there enough whitespace?" but "is the whitespace doing work?"

Whitespace that groups related elements, separates distinct sections, and creates visual breathing room around primary actions is functional whitespace — it is communicating. Whitespace that is evenly distributed across the entire screen without regard to content relationships is decorative — it may feel elegant but it communicates nothing.

### 7.3 Density Consistency

Within a single screen, density should be consistent. Variable density — some areas packed with information, others sparse — creates an experience of visual disorder. The user's eye does not know what to expect, and the visual rhythm of the screen is broken.

---

## 8. Motion and Transition

### 8.1 Functional vs. Decorative Motion

Motion in interfaces serves one of two purposes: functional (it communicates something — a state change, a relationship between elements, a direction of navigation) or decorative (it makes the interface feel more alive or premium).

**The review standard:** All motion should be functional. Decorative motion is acceptable only when it does not delay user interaction, does not distract from primary content, and does not trigger vestibular issues.

**Functional motion types:**
- **State change animation:** communicates that an element has changed state (a toggle switching, a card expanding)
- **Enter/exit animation:** communicates that an element has appeared or disappeared, and from/to where
- **Loading animation:** communicates that the system is working
- **Transition animation:** communicates the relationship between two screens (the new screen slides in from the right, communicating forward navigation)

### 8.2 Duration and Easing

**Duration:** Motion should be fast enough not to delay the user but slow enough to be perceived. General range: 150–400ms. Shorter than 150ms is imperceptible. Longer than 400ms feels slow for UI transitions (though longer durations are appropriate for dramatic entries or loading states).

**Easing:**
- **Ease-in (slow start, fast end):** for elements exiting the screen
- **Ease-out (fast start, slow end):** for elements entering the screen
- **Ease-in-out:** for elements transitioning within the screen
- **Linear:** almost never appropriate — produces mechanical, robotic motion

### 8.3 Accessibility Considerations for Motion

Vestibular disorders affect approximately 35% of adults over 40. Large-scale motion, parallax effects, and repetitive animation can cause disorientation, dizziness, or nausea in these users.

**Review requirement:** Any interface with significant motion should respect the `prefers-reduced-motion` media query — reducing or eliminating motion for users who have indicated this preference in their operating system settings.

---

## 9. Responsiveness and Adaptability

### 9.1 Content-Driven Breakpoints

Breakpoints should be set where the content breaks — where the layout becomes uncomfortable at the current width — not at device size conventions. "Mobile, tablet, desktop" as a breakpoint strategy is a device-centric approach that has been superseded by the diversity of actual device sizes.

**Review question:** Do the responsive breakpoints on this screen correspond to where the layout actually requires adjustment, or are they set at arbitrary device-size values?

### 9.2 Touch Target Adequacy

On touch interfaces, the minimum touch target size is:
- iOS: 44×44 points (approximately 44×44px at 1x resolution)
- Android/Material: 48×48dp

Elements smaller than these minimums cause mis-taps — the user taps a target and activates an adjacent one. This is particularly critical for dense interfaces and for elements with significant consequences (destructive actions, navigation elements).

**Review question:** Are all interactive elements on the touch version of this interface within the minimum size requirements? Are adjacent interactive elements separated by enough space to prevent mis-taps (minimum 8px gap)?

### 9.3 Layout Degradation

At narrow widths, complex layouts must simplify. The question is whether the simplification is principled (preserving hierarchy and relationships as the layout adapts) or degraded (the layout breaks and elements reflow in ways that destroy the original hierarchy).

**Review test:** Resize the interface from wide to narrow in small increments. At each step: does the layout remain coherent? Does the hierarchy remain intact? Are the most important elements still the most visually prominent?

---

## 10. Accessibility as a UI Principle

Accessibility is not a separate review dimension — it is embedded in every UI principle. Contrast is an accessibility issue. Icon labeling is an accessibility issue. Touch target size is an accessibility issue. Density is an accessibility issue.

The accessibility review consolidates findings from across all UI dimensions and evaluates whether the interface meets minimum standards for users with:

**Visual impairment:** Sufficient contrast, scalable text, non-color-dependent communication, screen reader compatibility (semantic HTML, ARIA labels, logical reading order).

**Motor impairment:** Keyboard navigability, adequate touch target size, no interactions requiring precision pointing or complex gestures without alternatives.

**Cognitive impairment:** Clear language, consistent patterns, adequate time for timed interactions, no reliance on memory for task completion.

**Hearing impairment:** Captions for audio content, no audio-only communication of critical information.

**The review standard:** WCAG 2.1 AA compliance is the minimum. For products serving broad public audiences or environments with legal accessibility requirements, AAA targets should be noted as aspirational.
