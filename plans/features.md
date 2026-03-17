# canopy/table — Feature Plan: Sortable Table with Pagination

## Priority: MEDIUM
## Effort: 1-2 weeks

## Context

canopy/table already has the right architecture: 6 modules (Table, Column, Sort, Filter, Pagination, Selection) with 2,240 lines of tests. The headless-ui package has a complementary `Ui.Table` with ARIA grid + keyboard nav.

The problem: **5 stubs** prevent the package from being production-ready, and the two packages (canopy/table + Ui.Table) aren't integrated.

---

## Phase 1: Fix All Stubs (Days 1-3)

### Table.can — 3 Stub Handlers

- [ ] **Line 218-219: SelectAll handler** — Wire to `Selection.selectAll` with list of currently visible row IDs from the processed ViewData
- [ ] **Line 227-228: RangeSelect handler** — Wire to `Selection.rangeSelect` passing the visible row ID list and the clicked row ID
- [ ] **Line 241-242: ReorderColumn handler** — Implement column position swap in State's column order list

### Table/Column.can — 2 No-Op Functions

- [ ] **Line 231-232: `sortable`** — Set the column's sortFn to default `String.compare` on the accessor result (or appropriate comparison for column type)
- [ ] **Line 253-254: `filterable`** — Set the column's filterFn to default case-insensitive substring match on accessor result

### Tests for Fixed Stubs

- [ ] Test SelectAll selects all visible rows (not filtered-out rows)
- [ ] Test SelectAll respects SelectionMode (no-op in SingleSelect/NoSelect)
- [ ] Test RangeSelect with shift-click between anchor and target
- [ ] Test ReorderColumn swaps position correctly
- [ ] Test `sortable` enables default string sort
- [ ] Test `filterable` enables default substring filter

---

## Phase 2: Integrate Ui.Table ARIA (Days 4-5)

The data processing (canopy/table) and keyboard/ARIA layer (Ui.Table) should work together seamlessly.

- [ ] Add `Table.ariaAttrs` helper that generates full ARIA grid attributes for a processed `ViewData`
- [ ] Add `Table.keyboardConfig` that produces a `Ui.Table.Config` from a `Table.Config` (bridge function)
- [ ] Document the recommended pattern for combining both in a single view function
- [ ] Ensure sort state syncs: clicking a Ui.Table sort header updates Table.State sort, and vice versa

---

## Phase 3: Missing Features (Week 2)

### Export (Day 1)

- [ ] `Table.Export.toCsv : List (AnyColumn row msg) -> List row -> String` — Respects visible columns, handles escaping
- [ ] `Table.Export.toJson : List (AnyColumn row msg) -> List row -> Json.Value` — Array of objects with column IDs as keys

### Column Visibility Toggle (Day 2)

- [ ] `Table.toggleColumnVisibility : ColumnId -> State -> State`
- [ ] `Table.visibleColumns : State -> List ColumnId`
- [ ] Track hidden columns in State (currently only Column has `hidden` flag, but it's not dynamic)

### Server-Side Mode Improvements (Day 3)

- [ ] Add `Table.ServerMsg` type: `SortRequested ColumnId SortDirection | PageRequested Int | FilterRequested ColumnId String | GlobalSearchRequested String`
- [ ] `Table.toServerMsg : Msg -> Maybe ServerMsg` — Extract server-actionable messages
- [ ] Document server-side pattern: user handles ServerMsg, fetches from API, passes pre-sorted/filtered data to view

### Sticky Header (Day 4)

- [ ] `Table.stickyHeaderAttrs : List (Html.Attribute msg)` — CSS attributes for sticky header behavior
- [ ] Works with both client-side and server-side modes

### Virtual Rows for Large Datasets (Day 5)

- [ ] Integration point with canopy/virtual-list: `Table.virtualizedProcess` that returns `VirtualList.Config` compatible data
- [ ] Only render rows in the visible viewport
- [ ] Pagination disabled when virtualization is active (infinite scroll instead)

---

## Definition of Done

- [ ] All 5 stubs fixed with real implementations
- [ ] Ui.Table integration documented and tested
- [ ] CSV/JSON export
- [ ] Dynamic column visibility toggle
- [ ] Server-side mode with typed messages
- [ ] Virtual row integration point with canopy/virtual-list
- [ ] All tests pass, zero warnings
