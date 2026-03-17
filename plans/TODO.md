# canopy/table — TODO

## Status: Incomplete (v1.0.0)

Data table with sorting, filtering, pagination, selection. However, several handlers are stubs.

---

## Critical: Fix Stubs

- [ ] **Table.can line 218-219**: `SelectAll` handler is a no-op — implement to select all visible rows
- [ ] **Table.can line 227-228**: `RangeSelect rowId` handler is a no-op — implement Shift+click range selection using Selection module
- [ ] **Table.can line 241-242**: `ReorderColumn colId newIndex` handler is a no-op — implement column reorder

---

## Critical: Fix No-Op Functions

- [ ] **Table/Column.can line 231-232**: `sortable` function returns column unchanged — implement to set default string comparison sort
- [ ] **Table/Column.can line 253-254**: `filterable` function returns column unchanged — implement to set default string filter

---

## Features to Add

- [ ] Column resizing via drag
- [ ] Column visibility toggle (show/hide columns)
- [ ] Row expansion (expandable row details)
- [ ] Fixed/sticky columns (horizontal scroll with frozen columns)
- [ ] Cell editing — inline edit mode
- [ ] Export to CSV/JSON
- [ ] Virtualized rows for large datasets (integrate with canopy/virtual-list)
- [ ] Column grouping / nested headers
- [ ] Row grouping / tree data

---

## Test Improvements

- [ ] Good coverage (6 test files, 1:1) — add regression tests for all fixed stubs
- [ ] Add integration tests for sort + filter + paginate pipeline
- [ ] Add tests for selection with SelectAll and RangeSelect once implemented
