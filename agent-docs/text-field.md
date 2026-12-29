# Input field & text box

> Fields let people enter text — a single line (input field) or several lines with a character counter (text box).

- Group: Input & control
- Lifecycle: wip
- Status: Figma synced
- Version: 1.8.1
- Figma: https://www.figma.com/design/lxQ6QIXGOv5mmx0khh5sJn/?node-id=4543-66091
- Source: `src/components/TextField`
- Also called: Text input, text field, textarea, form field

## Import

```tsx
import { TextField } from './components/TextField' // path relative to src/
```

## Overview

### States come from the input

Figma draws six states. Default, Typing (dark border, blue caret) and Typed happen on their own as people type, and Disabled is for fields that can't be used yet. Design Error and Success yourself, with helper text that says what to do — try a quantity of 0 or a price outside the band above.

Figma draws six states. In code, Typing is focus (dark border, blue caret), Typed is simply having a value, and Disabled is the disabled attribute. Only Error and Success are set by you with `status` — try a quantity of 0 or a price outside the band above.

### Text box counter

A text box (isInputBox) with a character limit shows “n/max” under it. Typing past the limit is allowed but switches to the Error state with “Character limit reached”.

With `multiline` and `maxLength` the text box shows “n/max”. Typing past the limit is allowed but switches to the error state with “Character limit reached”, as in Figma.

## Do / Don't

### Always show a label

- ✅ **Do:** A visible label stays when people start typing.
- ❌ **Don't:** Rely on the placeholder as the label — it disappears on input.

### Explain errors

- ✅ **Do:** Say what went wrong and how to fix it.
- ❌ **Don't:** Show a red border with no message.

## Options (tree)

Input field — Single line or text box

- **Type** — How much text
  - `field` — One line: quantity, PAN, search.
  - `multiline` — A text box with a character counter.
- **Status** — Feedback below the input
  - `default` — Helper text explains the field.
  - `success` — The value checks out.
  - `error` — Say what went wrong and how to fix it.
  - `disabled`
- **Extras** — Optional parts
  - `required` — Marks the label.
  - `iconLeft / iconRight` — 16px icons inside the field.

## Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `label / required` | `string / boolean` |  | Figma Label and the red * (also sets required). |
| `placeholder / value / onChange` | `input props` |  | Standard input (or textarea) props pass through. |
| `helperText` | `ReactNode` |  | Figma Helper text row. |
| `helperIcon` | `boolean` | `true` | Field: the ⓘ before neutral helper text. |
| `status` | `'error' \| 'success'` |  | Figma State=Error / Success: red border + ⚠ message, or ✓ message. |
| `disabled` | `boolean` | `false` | Figma State=Disabled. |
| `iconLeft / iconRight` | `ReactNode` |  | Field: Figma 16px icon slots. |
| `multiline` | `boolean` | `false` | Figma isInputBox: multi-line text box. |
| `maxLength` | `number` |  | Text box: shows the counter; over the limit → error. |
| `limitMessage` | `string` | `'Character limit reached'` | Text box: message when over the limit. |

## Tokens used

- `surface/primary · disabled`
- `border/light · dark · accent/error-default`
- `content/primary · secondary · tertiary · disabled`
- `content/accent/error-default · success-default · discover-default`
- `Label/12`
- `Description/12 · 14`
- `radius/12`
- `shadow/elevation-low`
- `icon-size/14 · 16`

## Recent changes

- **1.8.1** (2026-12-29) Helper message comes in: An error or success message under the field fades and drops in (medium, standard easing) instead of appearing at once; a new status replays it. Reduced motion: no movement.
- **1.8.0** (2026-12-29) Success message: filled tick, Label text: status="success": the message is Label/12 (was Description/12) with a filled check circle (was the outline), so a confirmation such as "Auto-fetched for Rohan Mehta" reads clearly. Error and the neutral hint are unchanged. Figma: the input field’s Success state needs the filled check_circle and Label/12 for its message.
- **1.7.0** (2026-12-29) Floating label (V2, testing): labelStyle="floating" (V2, testing): one box, the label inside it as the placeholder; on focus or once typed it shrinks onto the top border. The helper text sits in a grey strip under the box. Saves the label row. Fields only (not the text box). TextFieldLabelStyleContext sets the default label style for every TextField inside it (a prototype switches a whole flow); a field’s own labelStyle wins. Not in Figma yet: the input field needs a Label style property (Stacked · Floating).
