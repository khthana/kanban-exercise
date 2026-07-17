# Kanban Board — v1 Plan

Agreed in the `/grill-with-docs` session of 2026-07-17. Sources: `Product-Spec.md` (requirements), `design.md` (visual target), `kanban screen.png` (visual target).

## Framing

`design.md` and the screenshot were surveyed from a reference implementation that is **not in this repo** — `src/` is the stock Vite scaffold. They are treated as a **visual target**; code structure is ours to choose. `design.md`'s file-by-file references (`Card.jsx`, `domain/colors.js`, …) are descriptive, not binding.

## Decisions

| # | Decision | Choice |
|---|---|---|
| 1 | design.md's status | Visual target; structural latitude |
| 2 | v1 slice | Frontend-first; localStorage behind an async API-shaped seam |
| 3 | Screens | Board canvas + CardPanel + board list. Auth/profile/invite deferred |
| 4 | Label scope | Board-scoped shared pool |
| 5 | List view | Out of v1 |
| 6 | Members (no auth yet) | 3–5 seeded fake members per board |
| 7 | Language | English chrome + Thai Buddhist-era dates; no i18n framework |
| 8 | Drag & drop | `@dnd-kit` |
| 9 | Ordering | Fractional `position` float — see [ADR](adr/0001-fractional-position-ordering.md) |
| 10 | Optimistic update | Full optimistic + rollback, plus a dev force-fail toggle |
| 11 | Routing | `react-router` (`/boards`, `/board/:id`) |
| 12 | State layer | TanStack Query |

## Deferred to v2 (with the backend)

Signup/login/logout + JWT, profile page, board invites, **feature 6 (seeing teammates' changes — inherently multi-user; becomes a `refetchInterval` once an API exists)**, Node + PostgreSQL, list view.

## Facts to honour (not decisions — taken verbatim from the sources)

**Validation** (`Product-Spec.md`): board/column name non-empty ≤100 chars; card title non-empty ≤255; card description ≤5000; subtask title non-empty ≤100, max 20 per card. (Password ≥8 + confirmation match — v2, with auth.)

**Card face** (screenshot): category chip (7px dot + uppercase label), title, due date, progress, assignee avatars. Everything else lives in the CardPanel.

**Progress** (`design.md`): one 11×4px segment per subtask when total ≤ 8; a single 64px mini-bar when total > 8. Always paired with a `{done}/{total}` count that turns `--complete` green when finished. The 8-segment cap exists so the indicator never overflows a 300px column.

**Accent derivation** (`design.md`): store one hex; derive every shade with CSS `color-mix()` at render time. Never store a second shade. Fall back to the neutral pair (`#cbd5e1` / `#64748b`, chip `#e2e8f0`) when unset.

**Layout** (`design.md`): columns fixed 300px in a horizontally scrolling row; CardPanel right-docked 380px; dialogs centered 420px; card radius 15px; column radius 16px.

**The two-layer seam** (`design.md`): board canvas = IBM Plex Sans Thai + OKLCH-tinted shadows; chrome = `system-ui` + `rgba(0,0,0,…)` shadows. New UI picks a side deliberately.

**Overdue**: due dates in the past render in `--due-overdue` red. Confirmed by the screenshot (11 มิ.ย. red; 14–15 มิ.ย. not).

## Domain edges — proposed defaults

- **Deleting a label that is some card's category**: the label is removed from every card on the board, and any card that had it as its category falls back to no category (neutral accent). No orphan accent is kept.
- **The implicit current user in an auth-less v1**: the first seeded member, who is also every board's owner ("Terry" in the screenshot).

## Open: ADR numbering

`design.md` links `docs/adr/0001-column-accent-model.md` and `0002-card-editorial-model.md` by name; slot 0001 is currently taken by fractional-position-ordering, so those links dangle. Either renumber ours to 0003 and write those two ADRs to match, or repoint design.md's links.

## Build order

1. Domain + seam: types, validation, localStorage adapter (async, latency, force-fail), TanStack Query wiring, seed data.
2. Board list: `/boards`, board CRUD.
3. Board canvas: columns + cards read-only, matching the screenshot exactly (accent, typography, radii, shadows).
4. Drag & drop: card-within-column, card-across-columns, column reorder — with the fractional-position model and rollback.
5. CardPanel: title, description, due date, labels + category, assignees, subtasks.
6. Column CRUD + colour; card create/delete; validation surfaces.
