# Stage bar

> Shows which stage someone is on in a flow that spans several screens.

- Group: Feedback & status
- Lifecycle: wip
- Status: Figma synced
- Version: 1.4.0
- Figma: https://www.figma.com/design/lxQ6QIXGOv5mmx0khh5sJn/?node-id=5625-2247
- Source: `src/components/StageBar`
- Also called: Stage indicator, step bar, segmented progress, step n of n, wizard progress, onboarding progress

## Import

```tsx
import { StageBar } from './components/StageBar' // path relative to src/
```

## Usage rules (USAGE.md)

`import { StageBar } from './components/StageBar'` · Figma: "L3: Stage bar" (5625:2247), segments "L3: base Stage
segment" (5625:2080) · Docs: `#/stage-bar`

Where someone is in a flow of a few stages that **spans several screens**: "Step n of n · Stage" (Label/12) over one
segment per stage.

---

### 1. When to use it

- A flow of **2–5 stages**, each one or more screens: account setup (identity → bank → F&O), a multi-screen form.

Don't use it for:
- **Every step on one screen** (a checklist, a request's journey) → `Steps`.
- **How much of one thing** is done or used → `ProgressBar`.

### 2. States

| Segment | Figma | Look |
|---|---|---|
| before `current` | State = Done | full success (surface/accent/success-default) |
| `current` | State = Current | first half success on the track |
| after `current` | State = To do | track (surface/tertiary) |

`current` runs 1 to `stages` (clamped). There's no "all done" — when the last stage finishes, leave the flow.

### Look

| `look` | When | Look |
|---|---|---|
| `segments` (default) | Most multi-screen flows | One bar segment per stage, as above |
| `numbered` | Onboarding where seeing **how many steps are left** matters (account opening, KYC) | A 24 circle per stage joined by a hairline: done = success disc + check, current = inverted disc + number, to do = track + number; a line turns success once the stage after it is reached |

Pick one look per flow. Not in Figma yet (needs a Look property).

### 3. Content

- **Step text:** "Step 2 of 3" (built in; `stepText` for other languages), content/primary.
- **Stage:** the current stage's name as a short action — *Verify your identity*, *Add your bank account* —
  content/secondary, one line, ellipsis. Leave `stage` out when the screen title already says it.

### 4. Layout

- Goes in the **Actionbar ↓ Content bottom** slot (stays put while the page scrolls) and fills it.
- Brings its own padding: 4 top, 12 bottom, 16 sides. Don't wrap it in a Section or add margins.
- Segments are 4 high, 4 apart, equal width. Not tappable.
- **`hideLabel`**: hides the "Step n of n · Stage" line (screen readers still read it) when the page already says it, e.g. the step in the Actionbar title and the page's heading in the body. Only the bar shows.
- **Sub-steps** (`look="numbered"` only): when a stage spans several pages, pass `substeps` (2–6) and `substep`. The line
  after the current circle (2 thick) fills to the current page's dot, one 6 dot per page (the current one 8 with a
  success-light ring), so the bar moves on every page instead of sitting on a circle and jumping to the next. A line
  after the last circle runs to an 8 end mark on every page (the circles never move); on the last stage it carries the
  dots. The fill grows from the page before when the bar appears (`substepFrom`; pass the previous page's number when
  going back, or `substep` to draw it still). Account opening: PAN · details · nominee in "Verify your identity".
- **`hideSubDots`**: the sub-step line without its dots; it only fills a share per page (3 pages: 25 %, 50 %, 75 %). Use
  it when the bar should read as progress, not as a count of pages. Account opening uses it.

### 5. Accessibility

- The "Step 2 of 3 · Add your bank account" line is plain text, read as is. The segments are decorative
  (`aria-hidden`), so the text is always there — never hide both the step text and the stage.

## Overview

### Where you are across screens

Use the Stage bar in a flow of **2–5 stages** that spans several screens, like account setup: identity → bank → F&O. It reads **Step n of n** and the current stage's name, over one segment per stage. Done stages are green, the current one is half green, the rest are the grey track.

For the list of every step on one screen use **Steps**; for how much of one thing is done use a **Progress bar**.

### Placement

Put it in the **Actionbar ↓ Content bottom** slot, so it stays put while the page scrolls. It fills the slot and brings its own padding (4 top, 12 bottom, 16 sides). Turn the stage name off when the screen title already says it. It isn't tappable.

The text is a plain line (“Step 2 of 3 · Add your bank account”) that screen readers read; the segments are decorative. `stepText` replaces “Step n of n” for other languages.

## Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `stages` | `2 \| 3 \| 4 \| 5` |  | Figma Stages: how many stages the flow has. |
| `current` | `number` |  | Figma Current: the stage the person is on (1 to stages). |
| `stage` | `string` |  | Figma ✏️ Stage: the current stage’s name. Leave out = 👁️ Stage off. |
| `stepText` | `string` | ``Step ${current} of ${stages}`` | The “Step n of n” text, for other languages. |

## Tokens used

- `surface/accent/success-default (done, current half)`
- `surface/tertiary (track)`
- `content/primary (Step n of n)`
- `content/secondary (stage)`
- `Label/12`

## Recent changes

- **1.4.0** (2026-12-29) hideSubDots: sub-steps as a plain fill: hideSubDots: the sub-step line without its dots. It only fills a share per page (3 pages: 25 %, 50 %, 75 %), so the bar reads as progress, not as a count of pages. Account opening uses it. Not in Figma yet: the numbered look and its sub-steps are code first.
- **1.3.0** (2026-12-29) hideLabel: only the bar: hideLabel: hides the “Step n of n · Stage” line (screen readers still read it), for pages that already show the step in the Actionbar title and their own heading in the body. Only the bar shows. Not in Figma yet: the Stage bar needs a 👁️ Label property.
- **1.2.0** (2026-12-29) Sub-steps on the numbered look: substeps / substep: when a stage spans several pages, the line after the current circle fills to the current page, with a dot per page, so the bar moves on every page instead of jumping from circle to circle. A line after the last circle runs to a small end mark (the circles never move); on the last stage it carries the dots. The fill grows from the page before when the bar appears (substepFrom). Not in Figma yet: the numbered Stage bar needs Sub-steps (count, current).
