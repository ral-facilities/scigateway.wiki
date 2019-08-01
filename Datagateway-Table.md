## Table UI code overview

As can be seen in `src/App.tsx`, the top level of the App various table components on different routes e.g. `stc/table/investigationTable.component.tsx`. These are the configured tables, which are described below.

### Configured tables

Configured tables essentially handle defining what columns are required for that specific table view, as well as specifying the details panel and actions that the table might need. They need to supply any cellContentRenderers (found in `src/table/cellRenderers/cellContentRenderers`), which handle converting raw data values to the values that the table will display (e.g. converting from an integer to a string with bytes calculated and units added, or rendering a link instead of plain text), and supply any filter components, which should be a function that takes a label (what the column displays as a label) and dataKey (the property name of the value found in the object returned from the API) and returns some JSX that creates a filter found in `src/table/columnnFilters` and supplies it with the Redux function to trigger filter changes.

Additionally, they are connected components and so need to be hooked up to the Redux store and so trigger rerenders upon changes to the sort and filter states, as well as pass down action dispatching functions to their child components that are not Redux aware.

They each use the generic `src/table/table.component.tsx` component, which is described below

### Generic table

The generic table component is what handles taking the column definitions given to it and generating the columns required. It also handles the styling for the table. The table uses both the `react-virtualized` and `material-ui` libraries to create the table, with `react-virtualized` controlling the overall height and width of the table and columns and also handling DOM virtualization, whereas `material-ui` handles the UI side of things using it's `TableCell` component.

The table needs to hold references to the `react-virtualized` `Table` component as well as the current opened details panel - this is so that it can calculate the correct heights for the rows when rows are expanded/contracted. Otherwise, we just use the `AutoSizer` and `ColumnSizer` components to auto size our table, and go through defining the columns we want.