# Kanban Board

A Kanban board app for small teams (2–15 people) to see which work is in which state, who owns it, and what is due soon. Work is represented as cards that move across columns on a board.

## Language

**Board**:
A single workspace containing columns and the cards on them, owned by the person who created it. The unit that members are invited to.
_Avoid_: Project, workspace

**Column**:
A named, ordered section of a board holding cards; a card's column is its status.
_Avoid_: List, lane, stage, swimlane

**Card**:
One piece of work. Lives in exactly one column at a time.
_Avoid_: Task, ticket, issue, item

**Label**:
A named, coloured tag belonging to a board's shared pool, attachable to many cards on that board. Editing a label's name or colour changes it everywhere on that board at once.
_Avoid_: Tag, chip

**Category**:
The one label on a card designated as its primary one. A card has at most one category, chosen from the labels already attached to it. Shown on the card face; the other labels are managed in the card panel only.
_Avoid_: Primary label, main label, card type

**Accent**:
The single colour that themes a card or column. A card's accent *is* its category's colour — there is no separate card-colour concept. A column's accent is chosen directly on the column and is unrelated to labels. Every other shade (wash, chip, count, progress fill) is derived from that one colour at render time.
_Avoid_: Card colour, theme colour, highlight

**Subtask**:
A checklist entry on a card, done or not done. Progress is expressed as done-over-total on the card face.
_Avoid_: Checklist item, todo, step

**Assignee**:
A member of the board made responsible for a card. A card may have several.
_Avoid_: Owner, member (on a card)

**Owner**:
The user who created a board. The only role that can delete it.
_Avoid_: Admin, creator

**Member**:
A user invited to a board who is not its owner. Owner and member are the only two roles.
_Avoid_: Collaborator, guest, user (when a board role is meant)
