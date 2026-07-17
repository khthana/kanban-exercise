---
version: alpha
name: Kanban Board Design System
description: Two-layer visual system — an "editorial" board canvas (columns, cards, list view) and a plain utility chrome (auth, board list, profile, side panel, dialogs) — surveyed from the current src/ implementation.
colors:
  primary: "#3b82f6"
  primary-hover: "#2563eb"
  ink: "oklch(0.27 0.02 265)"
  ink-soft: "oklch(0.50 0.02 265)"
  ink-faint: "oklch(0.62 0.015 265)"
  line: "oklch(0.92 0.006 265)"
  board-bg: "oklch(0.995 0.002 265)"
  surface: "#ffffff"
  surface-sunken: "#f8fafc"
  surface-hover: "#f1f5f9"
  neutral: "#e2e8f0"
  neutral-text: "#64748b"
  neutral-faint: "#94a3b8"
  border: "#cbd5e1"
  success: "#16a34a"
  success-text: "#15803d"
  success-surface: "#f0fdf4"
  success-border: "#bbf7d0"
  error: "#dc2626"
  error-surface: "#fef2f2"
  error-border: "#fecaca"
  warning-text: "#92400e"
  warning-surface: "#fef3c7"
  warning-border: "#fbbf24"
  star: "#f59e0b"
  overdue: "oklch(0.54 0.16 22)"
  complete: "oklch(0.58 0.12 155)"
  track: "oklch(0.91 0.006 265)"
typography:
  headline-lg:
    fontFamily: "IBM Plex Sans Thai"
    fontSize: 1.15rem
    fontWeight: 700
    letterSpacing: -0.01em
  display:
    fontFamily: system-ui
    fontSize: 1.5rem
    fontWeight: 700
  card-title:
    fontFamily: "IBM Plex Sans Thai"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.005em
  panel-title:
    fontFamily: system-ui
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.4
  label-category:
    fontFamily: "IBM Plex Sans Thai"
    fontSize: 10.5px
    fontWeight: 600
    letterSpacing: 0.07em
  label-field:
    fontFamily: system-ui
    fontSize: 0.75rem
    fontWeight: 600
    letterSpacing: 0.05em
  body-md:
    fontFamily: system-ui
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.5
  caption:
    fontFamily: "IBM Plex Sans Thai"
    fontSize: 12px
    fontWeight: 500
  count:
    fontFamily: "IBM Plex Sans Thai"
    fontSize: 11.5px
    fontWeight: 600
  button-label:
    fontFamily: system-ui
    fontSize: 0.875rem
    fontWeight: 500
rounded:
  none: 0px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 10px
  2xl: 12px
  card: 15px
  panel-corner: 16px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  base: 16px
  lg: 20px
  xl: 24px
  2xl: 32px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "#ffffff"
    typography: "{typography.button-label}"
    rounded: "{rounded.md}"
    padding: "0.375rem 0.875rem"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
  button-secondary:
    backgroundColor: transparent
    textColor: "{colors.neutral-text}"
    typography: "{typography.button-label}"
    rounded: "{rounded.md}"
  button-secondary-hover:
    backgroundColor: "{colors.neutral}"
  button-danger:
    backgroundColor: transparent
    textColor: "{colors.error}"
    borderColor: "{colors.error-border}"
    typography: "{typography.button-label}"
    rounded: "{rounded.md}"
  button-danger-hover:
    backgroundColor: "{colors.error-surface}"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.border}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "0.5rem 0.75rem"
  input-focus:
    borderColor: "{colors.primary}"
  card:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.line}"
    rounded: "{rounded.card}"
    padding: "14px 15px"
  panel:
    backgroundColor: "{colors.surface}"
    width: 380px
  dialog:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.2xl}"
    width: 420px
  chip-pill:
    backgroundColor: "{colors.neutral}"
    textColor: "#1e293b"
    typography: "{typography.button-label}"
    rounded: "{rounded.full}"
    padding: "0.2rem 0.6rem"
  avatar:
    backgroundColor: "{colors.primary}"
    textColor: "#ffffff"
    rounded: "{rounded.full}"
    size: 34px
---

# DESIGN.md

## Overview

This is a Kanban board SPA that carries **two distinct visual layers**, and the split is intentional
and consistent rather than accidental drift:

1. **The board canvas** — columns, cards, and List view (`Card.jsx`, `Column.jsx`, `ListView.jsx`,
   `ListRow.jsx`, `TopBar.jsx`) — follows an **"Editorial"** identity (see
   [ADR-0002](docs/adr/0002-card-editorial-model.md) and
   [requirement/card_ui_spec.md](requirement/card_ui_spec.md)): type-forward, generous whitespace,
   low-chroma OKLCH neutrals, Thai-first typography (IBM Plex Sans Thai), and a single user-chosen
   accent color per card/column that themes a dot, a label, and a progress fill. It should feel calm,
   editorial, and content-first — closer to a well-typeset document than a SaaS dashboard.
2. **The app chrome** — the auth screen, board list, profile page, the card side panel, and every modal
   dialog (`AuthPage`, `BoardListPage`, `ProfilePage`, `CardPanel`, `InviteDialog`) — is a plain,
   fast-to-build utility surface: `system-ui` system font, a Tailwind-slate-and-blue palette, small
   rounded corners, and generic `rgba(0,0,0,…)` shadows. It should feel unremarkable and get out of the
   way; it is not trying to carry brand personality.

The seam between the two is literal and enforced at the CSS root: the board canvas inherits
`font-family: var(--font)` (IBM Plex Sans Thai) from `body`, while every chrome surface listed above
re-declares `font-family: system-ui, sans-serif` on its own wrapper. New UI should pick a side
deliberately rather than blend the two.

## Colors

- **Primary (`#3b82f6`, hover `#2563eb`):** the one interactive brand color. Used exclusively for
  primary buttons, links, and focus rings across every chrome surface (forms, dialogs, dropdowns). The
  board canvas does not use it — accents there come from user-chosen category/column colors instead.
- **Ink (`oklch(0.27 0.02 265)` / `-soft` `0.50` / `-faint` `0.62`):** the neutral text scale for the
  editorial board canvas — title, secondary (due date), and tertiary (counts, muted) text respectively.
- **Line (`oklch(0.92 0.006 265)`) / Board bg (`oklch(0.995 0.002 265)`):** hairline borders/dividers
  and the page background on the board canvas.
- **Neutral (`#e2e8f0`) / Neutral text (`#64748b`) / Neutral faint (`#94a3b8`) / Border (`#cbd5e1`):**
  the chrome-layer equivalent of the ink scale — used for input borders, secondary text, disabled/ghost
  icon buttons, and the default (un-accented) column/chip background.
- **Success (`#16a34a` family) / Error (`#dc2626` family) / Warning (`#92400e` family):** status-banner
  and inline-validation colors, each as a `text` / `surface` / `border` triple (e.g. the card-completion
  banner is `success-text` on `success-surface` with a `success-border` outline; the op-error banner
  under `TopBar` is the `error` triple; the dev "force-fail" banner is the `warning` triple).
- **Complete (`oklch(0.58 0.12 155)`) / Overdue (`oklch(0.54 0.16 22)`) / Track (`oklch(0.91 0.006 265)`):**
  status accents scoped to the board canvas only — the done-badge/green count, the red overdue due-date,
  and the empty progress-bar track. Deliberately separate from the chrome-layer `success`/`error` so the
  canvas keeps its own quieter palette (OKLCH low-chroma vs. the chrome's saturated Tailwind reds/greens).
- **Star (`#f59e0b`):** the single accent used for the "set as category" ★ toggle in `LabelPicker`.
- **Card/column accent (unbounded, user-chosen):** not a fixed palette — any hex a user picks via the
  shared `ColorPicker`. Eight pastel presets ship by default (`domain/colors.js` `PRESET_COLORS`:
  `#fca5a5 #fdba74 #fde047 #86efac #67e8f9 #93c5fd #c4b5fd #f9a8d4`), plus a custom picker and (for
  columns) a clear-to-neutral option. All derived shades (`text`, column wash, chip, count) are computed
  in the browser with CSS `color-mix()` from that one hex — there is no server-stored shade table.

## Typography

Two families, one per layer, both loaded from Google Fonts (`IBM+Plex+Sans+Thai` +
`IBM+Plex+Sans`, weights 400/500/600/700) — **IBM Plex Sans Thai** is required because the product is
Thai-first and must render Thai and Latin script cleanly side by side (e.g. due dates like
"15 มิ.ย. 2569").

- **Board canvas (`IBM Plex Sans Thai`):** `headline-lg` (TopBar board name, 1.15rem/700/-0.01em) →
  `card-title` (16px/600/1.3, the hero of the card) → `label-category` (10.5px/600, uppercase, 0.07em
  tracking — the category dot's label) → `caption`/`count` (12px–11.5px/500–600 — due dates and
  checklist counts).
- **Chrome (`system-ui`):** `display` (1.5rem/700 — the Auth page's "Kanban Board" heading) →
  `panel-title` (1rem/600 — CardPanel/InviteDialog headers) → `body-md` (0.875rem/400 — inputs,
  textareas, list rows) → `label-field` (0.75rem/600, uppercase, 0.05em tracking — the small "CATEGORY
  ASSIGNEES DUE DATE"-style field headers repeated across `CardPanel`, `DueDateField`, `LabelPicker`,
  `InviteDialog`).
- `label-category` and `label-field` look similar (both small/bold/uppercase) but are **not
  interchangeable**: `label-category` only labels a card's category dot on the canvas; `label-field`
  only labels a form section inside chrome surfaces.

## Layout

- **Board canvas:** columns are **fixed-width (300px)** flex items (`flex-shrink: 0`) in a horizontally
  scrolling row (`overflow-x: auto`), not the fluid `flex: 1` columns described in the original
  [card_ui_spec.md §5.1](requirement/card_ui_spec.md) artboard reference — that artboard is a starting
  point, the shipped layout diverges from it here. Board padding is `1.25rem 1.5rem`; the column row gap
  is `1rem`; cards inside a column stack with `0.5rem` gap inside `0.75rem` column padding.
- **Spacing scale:** an approximate 4px-halfstep/8px-base scale is used throughout (`4px 8px 12px 16px
  20px 24px 32px`), expressed inconsistently as `rem` in chrome CSS and `px` in canvas CSS — both resolve
  to the same physical scale at the browser's default `16px` root.
- **Side panel:** `CardPanel` is a **fixed-width (380px), full-height, right-docked** panel (not a
  centered modal) — it pushes in from the edge rather than overlaying the center, so the board stays
  partially visible behind it.
- **Dialogs:** `InviteDialog` (and the delete-confirmation flows) are **centered, fixed-width (420px)**
  overlays on a `rgba(0,0,0,0.4)` scrim — the one place true modal-dialog conventions are used.
- **List view:** reuses the same column-per-section model as the board, but stacked vertically as
  `<section>`s with sticky headers instead of side-by-side columns — see Elevation & Depth below.

## Elevation & Depth

Depth is conveyed differently on each layer:

- **Board canvas:** almost flat. Cards sit on a faintly tinted or accent-washed column background
  (`color-mix(in srgb, var(--accent) 12%, white)`) separated mostly by **hairline borders** (`--line`)
  and very soft, OKLCH-tinted shadows: resting `--card-shadow` (`0 1px 2px oklch(.4 .03 265/.06), 0 1px
  1px oklch(.4 .03 265/.04)`), hover-lift `--card-shadow-hover` (`0 4px 12px oklch(.4 .03 265/.10)` +
  `translateY(-1px)`, 120ms ease), and a heavier drag-overlay shadow (`0 8px 24px oklch(.4 .03 265/.18)`
  + 2° rotate) while a card is being dragged.
- **Chrome:** floating surfaces (the `CardPanel` slide-in, `InviteDialog`, the `TopBar` user dropdown,
  `Toast`) use plain, un-tinted `rgba(0,0,0,…)` shadows instead of OKLCH ones — `-4px 0 16px
  rgba(0,0,0,.08)` for the panel, `0 8px 32px rgba(0,0,0,.18)` for dialogs, `0 4px 12px rgba(0,0,0,.1)`
  for dropdowns/toasts. This is the clearest fingerprint for telling which layer a given surface belongs
  to — if a shadow references `oklch(...)`, it's canvas; if it's `rgba(0,0,0,...)`, it's chrome.
- **List view's sticky section headers** (`position: sticky; top: 0; background: var(--board-bg)`) use
  no shadow at all — they rely on opaque background + z-index to stay legible while cards scroll under
  them, not on elevation.

## Shapes

- **Corner radius scale:** `4px` (icon buttons, small clear/close controls) → `6px` (the default for
  almost every chrome input, button, and small card/list item) → `8px` (board-list items, accented
  column buttons) → `10px` (the dashed "+ Add column" affordance and its inline form) → `12px` (dialogs,
  the Auth/Profile cards) → `15px` (**the card itself** — a deliberately larger radius that sets cards
  apart as the canvas's primary object) → `16px` (the column container) → `full`/`9999px`/`50%` (chips,
  pills, avatars, dots, color swatches).
- **Circles** are used narrowly and consistently: avatars, the category dot, progress-segment end-caps
  are not circular (they're `2px`-radius bars), the done-badge (✓), and color-swatch buttons.
- **Dashed borders** (`2px dashed`) mark "add new" affordances — currently only the "+ Add column"
  button — as visually distinct from solid-bordered existing content.
- Nothing in the codebase uses a sharp (`0px`) radius except the `CardPanel` root itself, which is a
  full-bleed edge-docked panel rather than a floating card.

## Components

- **Buttons.** Three variants, all sharing one shape (`rounded.md`, `button-label` typography):
  **primary** (solid `#3b82f6`→`#2563eb` on hover, white text — the single "commit" action per form),
  **secondary/ghost** (transparent → `neutral` background on hover, `neutral-text` color — Cancel
  buttons, icon buttons), and **danger** (transparent with a `error-border` outline → `error-surface` on
  hover — only used for "Delete card"). Disabled state is a flat `opacity: 0.6` + `cursor: not-allowed`,
  no color change.
- **Chips.** Two shapes for two purposes: the **category chip** (a 7px dot + uppercase `label-category`
  text, no background, colored by the card's accent) identifies a card's category inline; the **pill
  chip** (`rounded.full`, solid background, dark text) is used for the column name badge, the List-view
  section header, and member-role badges (`owner`/`member`) — the same shape, three different contexts.
- **Lists.** Rows share one pattern: `padding` + `hover:{background: surface-sunken}` + a `rounded.md`
  hit-area, seen in `ListRow`, subtask rows, board-list items, and dialog member rows. No dividers by
  default — hover state alone separates rows.
- **Input fields.** Text inputs and textareas share `border: 1px solid {colors.border}`, `rounded.md`,
  and a focus treatment that's **inconsistent across the codebase**: some use `border-color: primary`
  only (`AuthPage`), some add a `box-shadow` ring (`AuthPage`, `ProfilePage`: `0 0 0 3px
  rgba(59,130,246,.15)`), and most others use a plain `outline: 2px solid primary` (`LabelPicker`,
  `InviteDialog`, `ColumnComposer`, `DueDateField`). All three achieve the same intent (a blue focus
  indicator) via different CSS.
- **Checkboxes.** The only checkbox in the product — the subtask "done" toggle in `CardPanel` — is a
  bare, unstyled native `<input type="checkbox">`. There is no custom checkbox component.
- **Avatars.** A single circular initial-avatar component (`common/Avatar.jsx`, sizes `sm`/`md`/`lg` =
  28/34/42px) plus an overlap-stacked variant (`common/AvatarStack.jsx`, default 24px, `-7px` overlap,
  `2px` white ring, `+N` overflow chip) used for card/list-row assignees (max 3 shown) and the `TopBar`
  member list.
- **Progress indicator.** Not a generic progress bar — `domain/progress.js` renders **segments** (one
  `11×4px` pill per subtask, filled with the card's accent) when `total ≤ 8`, or a single **64px
  mini-bar** with a proportional accent fill when `total > 8`, always paired with a `{done}/{total}`
  count that turns `complete` green when finished. Shared verbatim by `Card`, `ListRow`, and
  `CardPanel`.
- **Not present:** there is no dedicated Tooltip component (native `title` attributes only, where used)
  and no radio-button component anywhere in the product today.

## Do's and Don'ts

- Do derive a card or column's accent shades (`text`, wash, chip, count) with CSS `color-mix()` at
  render time from the one stored hex — never precompute or store a second shade value
  ([ADR-0001](docs/adr/0001-column-accent-model.md), [ADR-0002](docs/adr/0002-card-editorial-model.md)).
- Do fall back to the neutral pair (`solid: #cbd5e1`, `text: #64748b`, or chip `#e2e8f0`) whenever an
  accent is unset — never render an accent-dependent element (dot, chip, progress fill) with no color.
- Do reuse the shared `common/ColorPicker` + `domain/colors.js` `PRESET_COLORS` for any new
  color-picking UI instead of inventing a new swatch list.
- Do keep the board canvas (`Column`, `Card`, `ListView`, `ListRow`, `TopBar`) on the inherited
  `var(--font)` (IBM Plex Sans Thai) and keep every panel/dialog/standalone page on an explicit
  `system-ui` — don't let one layer's typography leak into the other.
- Do cap the segmented progress indicator at 8 segments (`SEG_MAX` in `domain/progress.js`) and switch
  to the mini-bar beyond that — it exists specifically so the indicator never overflows a 300px column.
- Don't hardcode `#dc2626`/`#16a34a`/red-orange hex values for status text on the board canvas — use the
  canvas's own `--complete`/`--due-overdue`/`--track` custom properties so Card, ListRow, and CardPanel
  can't visually drift apart from each other.
- Don't add a second per-card or per-column color field — the category label's color *is* the accent;
  there is intentionally no separate "card color" concept to keep in sync.
- Don't restyle the subtask checkbox into a custom control without also deciding whether every other
  checkbox in the product (there are none yet) should match — right now "native, unstyled" is the
  de facto standard by omission, not a considered choice worth quietly overriding in one place.
