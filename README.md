# canopy/table

Headless data table with declarative column definitions, sorting, filtering, pagination, row selection, expandable rows, and accessibility support.

## Overview

This package provides all the state management and logic for data tables while letting you control all rendering. It follows the headless UI pattern inspired by TanStack Table and elm-sortable-table's principle that Config (containing functions) should never be stored in your Model.

## Features

- **Sorting**: Single and multi-column sorting with custom comparators
- **Filtering**: Per-column filters and global search
- **Pagination**: Page navigation, configurable page sizes, page number generation with ellipsis
- **Row Selection**: Single-select, multi-select, and range-select (Shift+click)
- **Expandable Rows**: Track which rows are expanded for detail views
- **Server-Side Mode**: Delegates sorting/filtering/pagination to your API
- **Accessibility**: ARIA sort attributes for column headers

## Modules

| Module | Purpose |
|--------|---------|
| `Table` | Core TEA integration: state, config, update, process pipeline |
| `Table.Column` | Column definitions and builder functions |
| `Table.Sort` | Sort state and multi-column sorting logic |
| `Table.Filter` | Filter state, column filters, and global search |
| `Table.Pagination` | Pagination state, page calculation, page numbers |
| `Table.Selection` | Row selection: single, multi, range, select-all |

## Quick Start

```canopy
import Table
import Table.Column
import Table.Pagination
import Table.Selection exposing (SelectionMode(..))
import Table.Sort exposing (SortDirection(..))


-- Define columns
columns =
    [ Table.Column.textColumn { id = "name", header = "Name", accessor = .name }
        |> Table.Column.sortableWith (\a b -> compare a.name b.name)
        |> Table.Column.filterableWith
            { filter = \q row -> String.contains q row.name
            , placeholder = "Filter..."
            }
    , Table.Column.intColumn { id = "age", header = "Age", accessor = .age }
        |> Table.Column.sortableWith (\a b -> compare a.age b.age)
    ]


-- Config (contains functions, do NOT store in Model)
config =
    { columns = columns
    , toId = .id
    , toMsg = TableMsg
    , pageSizeOptions = Table.Pagination.defaultPageSizeOptions
    , serverSide = False
    }


-- In your Model
type alias Model =
    { tableState : Table.State
    , data : List MyRow
    }


-- In your update
update msg model =
    case msg of
        TableMsg tableMsg ->
            { model | tableState = Table.update tableMsg model.tableState }


-- In your view
view model =
    let
        viewData = Table.process config model.tableState model.data
    in
    -- Render viewData.rows, viewData.paginationInfo, etc.
```

## Key Design Principles

1. **User owns data**: The table never copies or stores your data
2. **User owns rendering**: The package produces structured data; you provide all HTML
3. **No functions in Model**: Config contains functions and must not be stored in Model; State contains only serializable data
4. **Client-side and server-side**: Client-side mode applies sorting/filtering/pagination in pure Canopy; server-side mode lets you translate table state into API requests

## Dependencies

- `canopy/core` 1.0.0
- `canopy/html` 1.0.0
