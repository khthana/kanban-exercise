# Spec 1 — Kanban Board v1 (Board Canvas)

## Problem Statement

A small team (2–15 people) has no shared picture of its work. Nobody can see at a glance which tasks are in which state, who owns what, or what is close to its due date. Status lives in chat messages, spreadsheets, and people's heads, so the same question — "where is this?" — gets asked over and over, and work that is nearly due goes unnoticed until it is late.

## Solution

A web app where work is Cards on a Board, arranged into Columns that represent the stages of the team's workflow. A Card can be dragged between Columns to change its state and dragged within a Column to change its priority. Each Card carries the things the team needs to see without opening anything: its Category, its title, its due date (visibly red once passed), how far its Subtasks have got, and who its Assignees are. Everything else about a Card is edited in a panel that slides in beside the Board.

This first release delivers that Board experience end to end against local storage, so the team can use and judge the product before any server exists. The data layer is shaped like a real API from the start, so adding a backend later does not disturb the interface.

## User Stories

### Board list

1. As a team member, I want to see all of my Boards on one page, so that I can get to the one I need without hunting for it.
2. As a team member, I want to create a Board and give it a name, so that I can start tracking a new area of work.
3. As an Owner, I want to rename my Board, so that its name keeps matching what the team actually works on.
4. As an Owner, I want to delete a Board I own, so that Boards we have finished with stop cluttering my list.
5. As a team member, I want to be asked to confirm before a Board is deleted, so that I cannot destroy a Board's worth of work with one stray click.
6. As a team member, I want each Board to have its own stable URL, so that refreshing, bookmarking, or sharing a link puts me back on the same Board.
7. As a team member, I want a Board name to be rejected when it is empty or over 100 characters, so that every Board stays identifiable.

### Columns

8. As a team member, I want to add a Column to a Board, so that I can model a new stage of our workflow.
9. As a team member, I want to rename a Column, so that our stage names can follow how we actually work.
10. As a team member, I want to delete a Column, so that stages we abandoned stop taking up space.
11. As a team member, I want to be warned that deleting a Column also deletes the Cards on it, so that I do not lose work by accident.
12. As a team member, I want to reorder Columns by dragging them, so that they read left to right in the order work really flows.
13. As a team member, I want to give a Column an Accent from a set of presets, so that I can tell stages apart at a glance.
14. As a team member, I want to give a Column a custom Accent instead of a preset, so that our Board can follow whatever colour convention we already use.
15. As a team member, I want to clear a Column's Accent back to plain grey, so that unimportant stages recede.
16. As a team member, I want to see how many Cards are in each Column, so that I can spot a stage that is piling up.
17. As a team member, I want a Column name to be rejected when it is empty or over 100 characters, so that every stage stays identifiable.
18. As a team member, I want an empty Column to say so, so that I can tell "nothing here" apart from "still loading".

### Cards

19. As a team member, I want to create a Card in a Column by typing just a title, so that capturing a task is fast enough that I actually do it.
20. As a team member, I want a Card's face to show its Category, title, due date, Subtask progress, and Assignees, so that I can read the Board without opening anything.
21. As a team member, I want to open a Card in a panel beside the Board, so that I can edit its detail without losing sight of the Board behind it.
22. As a team member, I want to edit a Card's title, so that I can fix or sharpen it as the work becomes clearer.
23. As a team member, I want to write a description on a Card, so that context lives with the task rather than in a chat thread.
24. As a team member, I want to pick a Card's due date from a calendar, so that I do not have to guess a date format.
25. As a team member, I want to clear a Card's due date, so that a task that is no longer time-boxed stops looking urgent.
26. As a team member, I want an overdue due date to be obviously red, so that late work draws my eye without me checking dates one by one.
27. As a team member, I want a Card with no due date to say "No due date", so that I can tell it apart from one whose date failed to load.
28. As a team member, I want to delete a Card, so that work that was cancelled leaves the Board.
29. As a team member, I want to be asked to confirm before a Card is deleted, so that I do not lose its Subtasks and description by accident.
30. As a team member, I want a Card title to be rejected when it is empty or over 255 characters, so that no Card is unreadable on the Board.
31. As a team member, I want a Card description to be rejected over 5,000 characters, so that one Card cannot become a document.

### Labels and Category

32. As a team member, I want to create a Label with a name and a colour on a Board, so that we can classify Cards in our own vocabulary.
33. As a team member, I want to rename a Label, so that our vocabulary can be corrected in one place instead of Card by Card.
34. As a team member, I want to change a Label's colour, so that our colour convention can be adjusted after the fact.
35. As a team member, I want a Label I created to be offered on every Card of that Board, so that I do not retype the same classification over and over.
36. As a team member, I want to attach several Labels to one Card, so that work that spans concerns can be described honestly.
37. As a team member, I want to detach a Label from a Card, so that a misclassification can be undone.
38. As a team member, I want to mark one of a Card's attached Labels as its Category, so that the Board shows the single classification that matters most for that Card.
39. As a team member, I want the Category to appear prominently on the Card face while the other Labels stay in the panel, so that the Board stays scannable instead of turning into a wall of tags.
40. As a team member, I want to change which Label is a Card's Category, so that the headline classification can follow the work as it changes.
41. As a team member, I want to clear a Card's Category, so that a Card can be un-classified without detaching its Labels.
42. As a team member, I want a Card's colour to follow its Category's colour, so that there is only ever one colour to keep in step and no way for the two to disagree.
43. As a team member, I want editing a Label's colour to re-colour every Card that uses it as Category, so that a change of convention takes effect everywhere at once.
44. As a team member, I want a Card with no Category to fall back to a neutral grey rather than nothing, so that it still looks deliberate.

### Assignees

45. As a team member, I want to assign one or more members of the Board to a Card, so that responsibility is explicit rather than assumed.
46. As a team member, I want to unassign someone from a Card, so that handovers are reflected on the Board.
47. As a team member, I want to see Assignees' avatars on the Card face, so that I can see who owns what while scanning the Board.
48. As a team member, I want a Card with many Assignees to show the first few and a "+N" for the rest, so that a crowded Card does not push its title out of the way.

### Subtasks

49. As a team member, I want to add Subtasks to a Card, so that a big task can be broken into steps I can tick off.
50. As a team member, I want to tick a Subtask done and untick it again, so that the Card reflects real progress and mistakes are recoverable.
51. As a team member, I want to rename a Subtask, so that steps can be corrected without deleting and retyping.
52. As a team member, I want to reorder Subtasks, so that they read in the order they will actually be done.
53. As a team member, I want to delete a Subtask, so that steps that turned out to be unnecessary go away.
54. As a team member, I want to see progress as done-over-total on the Card face, so that I can judge how far along a task is without opening it.
55. As a team member, I want progress to be shown as one mark per Subtask on small Cards, so that I can see the shape of the work at a glance.
56. As a team member, I want progress to collapse into a single bar once there are many Subtasks, so that the indicator never overflows the Card.
57. As a team member, I want the progress count to turn green when every Subtask is done, so that finished work is obvious.
58. As a team member, I want to be stopped from adding more than 20 Subtasks to one Card, so that a Card does not quietly become a project.
59. As a team member, I want a Subtask title to be rejected when it is empty or over 100 characters, so that every step stays readable.

### Drag and drop

60. As a team member, I want to drag a Card to another Column, so that changing a task's state is one gesture rather than a form.
61. As a team member, I want to drag a Card up and down within its Column, so that the order expresses what we will pick up next.
62. As a team member, I want the Card to visibly lift and follow my cursor while dragging, so that I can tell what I am carrying and where it will land.
63. As a team member, I want a Card's position to survive a page refresh, so that the Board is a record I can trust rather than a temporary arrangement.
64. As a team member, I want to move a Card using the keyboard, so that the Board is usable without a mouse.

### Responsiveness and failure

65. As a team member, I want the Board to react the instant I act rather than after a round trip, so that arranging work feels direct.
66. As a team member, I want a change that fails to be visibly undone and explained in a banner, so that I am never left believing something was saved when it was not.
67. As a developer, I want a switch that forces every operation to fail, so that I can prove rollback and error reporting work before a real server exists.

### Presentation

68. As a Thai-speaking team member, I want due dates written in Thai with Buddhist-era years, so that dates read naturally to me.
69. As a team member, I want Thai and Latin text to sit together cleanly on a Card, so that mixed-language titles do not look broken.

## Implementation Decisions

These were settled in a grilling session against `Product-Spec.md`, `design.md`, and `kanban screen.png`; see `docs/v1-plan.md` for the decision log.

### Framing

- `design.md` and `kanban screen.png` were surveyed from a reference implementation that is **not in this repo** — the current `src/` is the stock Vite scaffold. They are the **visual target**; code structure is ours to choose. `design.md`'s file-by-file references are descriptive, not binding.
- This spec covers **v1 only: the Board experience without authentication**. The full product in `Product-Spec.md` is larger; see Out of Scope.

### Persistence and the data seam

- Persistence for v1 is browser local storage, reached only through an **async, API-shaped adapter**. Every read and write is asynchronous and returns the same shape a HTTP API would. No component touches storage directly.
- Server state is held by **TanStack Query**. Every mutation is optimistic, applying to the cache immediately and rolling back on failure. This is the single mechanism — no component keeps its own copy of Board data.
- The adapter simulates latency and exposes a **force-fail switch** so rollback and the error banner are exercisable before a server exists. Without it the rollback path could never run, since local storage effectively never fails.
- Replacing the adapter with an HTTP client is the whole of the backend migration. Components and queries are expected not to change.

### Ordering

- Cards and Columns carry a fractional `position` float; a move writes the midpoint between the new neighbours' positions, so one drag is one field write and one field rollback. Columns are renormalised when a gap gets too small. Recorded in the fractional-position ordering ADR under `docs/adr/`.
- Positions are opaque ordering keys — never displayed, never assumed contiguous, always sorted on explicitly.

### Domain model

- Vocabulary is fixed by `CONTEXT.md` and used throughout: Board, Column, Card, Label, **Category**, **Accent**, Subtask, Assignee, Owner, Member.
- **Labels are board-scoped**: each Board owns a shared pool. Editing a Label changes it on every Card of that Board at once.
- **A Card's Accent is its Category's colour.** There is no separate card-colour field to keep in sync. A Column's Accent is set directly on the Column and is unrelated to Labels.
- Deleting a Label removes it from every Card on the Board; Cards that had it as Category fall back to no Category and the neutral Accent. No orphan colour is retained.
- One hex is stored per Accent. Every derived shade (wash, chip, count, progress fill) is computed at render time with CSS `color-mix()`. Never store a second shade. When an Accent is unset, fall back to the documented neutral pair.

### Membership without authentication

- Each Board is seeded with 3–5 members so that multi-Assignee and the avatar overflow are real and testable.
- The implicit current user is the first seeded member, who is also the Owner of every Board.
- Members come from the adapter like any other data, so wiring them to a real user table later is an adapter change.

### Interface and libraries

- Routing via `react-router`: a board-list route and a per-Board route, so Boards are deep-linkable and a refresh returns to the same Board. Chosen now because the deferred login redirect is a routing concern.
- Drag and drop via `@dnd-kit`, used for Cards within a Column, Cards across Columns, and Column reordering. Chosen because it renders a drag overlay separate from the source element — which is what `design.md`'s drag treatment (heavier shadow plus a 2° rotate) requires — and because it supports keyboard dragging.
- Validation limits are enforced in the domain layer, not in individual form components, so the same rule cannot drift between the panel and an inline editor.

### Presentation

- The **two-layer seam in `design.md` is binding**: the Board canvas uses IBM Plex Sans Thai and OKLCH-tinted shadows; chrome surfaces (panel, dialogs, board list) use `system-ui` and plain `rgba(0,0,0,…)` shadows. New UI picks a side deliberately. A shadow referencing `oklch(...)` is the canvas fingerprint.
- Chrome copy is English; dates are Thai with Buddhist-era years. `kanban screen.png` is internally inconsistent here — it shows English chrome but a Thai `ไม่มีกำหนด` empty state — and the resolution is `No due date`. No i18n framework in v1; strings are collected in one place so one can be added later.
- Progress is one 11×4px segment per Subtask up to 8, then a single 64px mini-bar. The cap exists so the indicator cannot overflow a 300px Column.
- Fixed dimensions from `design.md` are honoured: Columns 300px in a horizontally scrolling row, panel 380px right-docked, dialogs 420px centred, Card radius 15px, Column radius 16px.

## Testing Decisions

**What makes a good test here:** it drives the app the way a user does and asserts what a user could observe. It never reaches into component internals, never asserts on a hook's return value, and never asserts that a particular function was called. A test that would break under a pure refactor is a bad test.

**The seam — there is exactly one.** Tests exercise the domain and query layer through the **async adapter that sits under TanStack Query**, substituting an in-memory fake for the local-storage implementation. This is the highest seam available and every mutation the product offers already passes through it by design, so no second seam is needed. It is also the seam that will be replaced by HTTP later, which means these tests survive the backend migration unchanged.

**What gets tested:**

- **Ordering** — the fractional-position model is the highest-risk area and gets the most attention: moving a Card within a Column, across Columns, and to either end; reordering Columns; that ordering survives a reload; and that renormalisation triggers on a collapsed gap and preserves the visible order. Order is asserted as the observable sequence of Cards, never as specific position values.
- **Optimistic behaviour** — with the force-fail switch on: the change appears immediately, is reverted on failure, and an error is surfaced. This is the reason the switch exists.
- **Domain rules** — every validation limit at its boundary (100 / 255 / 5,000 / 100 / 20 Subtasks); that deleting a Label clears the Category of Cards that used it; that a Card's Accent follows its Category and a Category-less Card gets the neutral fallback; that the progress indicator switches from segments to mini-bar above 8 Subtasks.
- **Not tested at this level:** exact colours, spacing, and shadows. Those are `design.md`'s job and are verified by eye against `kanban screen.png`.

**Prior art:** none — this repo has no tests and no test runner. Vitest is proposed since the project is already on Vite. The first slice of work establishes the harness, so it is a deliverable of this spec rather than an assumption.

## Out of Scope

Deferred to v2, when a backend exists:

- **Authentication** — signup, login, logout, JWT, and the redirect-to-login rule from `Product-Spec.md` §1. v1 has a seeded implicit user instead.
- **Profile page** — display name, email, password change.
- **Board invitations** — `Product-Spec.md` §2. Members are seeded in v1.
- **Seeing teammates' changes** (`Product-Spec.md` §6) — inherently multi-user, so it cannot be meaningfully built or judged without real users on a real server. It becomes a refetch interval once an API exists.
- **The server itself** — Node, PostgreSQL, the HTTP API, schema and migrations.

Deliberately dropped from v1 scope:

- **List view** — described in detail by `design.md` but absent from `Product-Spec.md`'s required features. It reuses this same model, so it is cheap to add later and expensive to keep in step now.

Already excluded by `Product-Spec.md` and unchanged here: notifications and email, Card comments and attachments, calendar/timeline/report views, granular roles beyond Owner and Member, and native mobile apps.

## Further Notes

- **`design.md` links two ADRs that do not exist**: `docs/adr/0001-column-accent-model.md` and `0002-card-editorial-model.md`. Slot 0001 is currently held by the fractional-position ordering ADR, so those links dangle. Unresolved: either renumber and write the two referenced ADRs, or repoint the links. Not decided as a side effect of this spec.
- **The screenshot confirms the overdue rule.** It shows `11 มิ.ย. 2569` in red while `14 มิ.ย.` and `15 มิ.ย.` are not, which places its capture around 12–13 June 2026 and matches `Product-Spec.md` §4. No contradiction between the sources here.
- **`design.md` describes a `requirement/card_ui_spec.md`** that is not in this repo. Where its content matters, `design.md` already restates it — notably that the shipped fixed-width 300px Column layout deliberately diverges from that document's fluid artboard.
