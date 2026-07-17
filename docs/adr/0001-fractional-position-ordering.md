# Card and column ordering uses fractional positions

Cards and columns each carry a `position` float rather than a contiguous integer index. Moving an item assigns it the midpoint of its new neighbours' positions (dropped between `2.0` and `3.0` → `2.5`), so a move writes exactly one field on one row instead of reindexing every sibling.

This exists to serve the spec's optimistic-update requirement ("หน้าจอควรตอบสนองทันที ... ถ้าบังเอิญพลาดค่อยถอยกลับ"): a one-field move is a one-field rollback, whereas a contiguous index would make a single drag a multi-row write that has to be unwound as a unit if the API call fails. It also maps directly onto a `double precision` column when the localStorage seam is replaced with PostgreSQL.

## Consequences

Repeatedly inserting into the same gap halves it each time and exhausts float precision after roughly 50 consecutive midpoints. Columns must therefore be renormalised (positions rewritten as `1.0, 2.0, 3.0, …`) when a gap falls below a threshold. Positions are opaque ordering keys, not indices — never display them, never assume they are contiguous, and always sort by them explicitly rather than relying on storage order.
