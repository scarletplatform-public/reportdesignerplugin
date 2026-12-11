# When the output is wrong

Common mistakes, with the cause and the fix.
Use this when the user reports a wrong result, or when a run you were asked for
looks wrong. `get_layout` warnings catch several of these without a run.

## Numbers

| What you see | Cause | Fix |
| --- | --- | --- |
| Every amount column shows the same number | The columns have no period filter | Place a period function above each column (`place_fields` with `function:...`) |
| A total equals only the first row or column | Plain `SUM` or a plain reference into an expanding group | `add_totals` with the detail cell as `source` |
| A variance compares one month, not the year | It points into an expanding column | Add a total column with `add_totals`; subtract the two totals |
| The grand total counts invoices twice, or one customer only | Summed at the wrong level of a nested group | Subtotal: `source` = detail cell. Grand total: `source` = subtotal cell |
| Income is negative | Credit sign from the accounting system | `set_cells`: append `*-1` to the income measures only |
| Costs show with the opposite sign to the books | `*-1` was put on a cost section too | `set_cells`: remove `*-1` from the cost measures and subtract costs in the result formula |
| The grand total is higher than the blocks you expected add up to | Postings with no project, department or owner form their own block with a blank heading | Ask the user. To leave them out, filter the dimension's id `greaterThan` `0` on the sheet |
| A copied section shows the old section's figures | The copied group kept the source filter | `edit_filters` update with the id from `filtersToReview` |
| A copied total sums the old section | Its `OSRRef` still points at the source row | `add_totals` again; see `totalsStillPointingAtSource` |

## Structure

| What you see | Cause | Fix |
| --- | --- | --- |
| Department names are listed, figures are the whole company | The department group covers only its own row | `edit_group` update with `newSpan` over every row that should repeat |
| Customers in one list, invoices in another | Two groups side by side, not nested | Stretch the customer group over the invoice row |
| Months appear where quarters were wanted | The period group still groups by Period | `edit_group` update with `fields` holding Quarter only |
| This year's quarters, then last year's | No outer Quarter group around the two year columns | Place Quarter in the next free column, then `newSpan` over all three |
| Expanding a column adds nothing | Its period filter covers one period (This Period) | Use a function that covers several (Year to Date) |
| The blank row between blocks appears once | It is outside the outer group | Include it in `newSpan` |
| A heading shows one department on a sheet with several | A dimension query with no group shows the last value | `set_cells` with plain text ("Total") |
| The Total sheet turns into one sheet per department | Its sheet filter is bound to the sheet-per-value parameter | Create a second parameter with `mirror` and bind the sheet filter to it |
| Two prompts for the same selection | The second parameter is not mirrored | `edit_parameters` update with `mirror` |
| A chart shows one point, or the first row only | Its ranges do not hold the expanding group's cell, or lie across a repeating line | `edit_charts` update with `labels` and `series` set to the group's template cells |

## Budget input

| What you see | Cause | Fix |
| --- | --- | --- |
| A new budget lists no accounts, or no months, to type in | The groups list only values that have stored figures | `edit_group` update with `showBlankRecords: true` on the row group and the column group around the input cells |
| Every row or column would store on the same line (`STORAGE_NOT_PER_LINE`) | The input cell sits in an expanding group, but no storage key comes from it | `edit_storage` set with a key for that group's field |
| The person cannot store what they typed: the Run pane has no button for it | Write-back from Excel is switched off in the Portal | The tools cannot change this. Tell the user to have it switched on in the Portal |
| `NOT_INHERITED` | The input cell sits in no group that lists that field | Place the field in a row or column group around the cell, or give the key another source such as `{parameter}` |
| `STORAGE_BEFORE_EXTRAS` | Storage cannot yet be added to, or removed from, a cell whose query has its own filter, saved filter or drill-to | Take that off, change the storage, then put it back |
| The person cannot type in a cell they should | A run locks every cell that has no storage | Give the cell storage if its figure is to be stored. Otherwise `format_cells` with `locked: false`; such a cell is open in the Portal, and in Excel only with `protectInput` off |
| An input cell is locked and has a dashed border and a note | It holds several stored lines, or line item details | The person changes it through its details. To type in it directly, add the keys that tell its stored lines apart |
| Lines typed on different rows end up on one stored line | The key was read from one fixed cell (`"C3"`) | `edit_storage` set with `{ "cell": "D:D" }`, so each input cell reads its own row |
| Every period column stores to the same period | The period key comes from a parameter or one cell | Leave the period key `"inherited"` from the column group, or read it from a heading row with `{ "cell": "9:9" }` |
| Saving stores figures nobody typed | `storeAlways` is on, which a cell with no query starts with | `edit_storage` set with `storeAlways: false`, unless the template is meant to copy figures |
| The forecast columns show the wrong periods, or none | The period expression does not say what was meant, or misspells the parameter | Run with one period, read the headings, and correct the expression: see [Period columns](budgets.md#period-columns) |
| The template opens with old figures | It shows its last run | `edit_report_options` with `forceRefresh: true` |
| `STORAGE_KEY_MISSING` in the warnings | The storage dimension identifies a line by a field the call gave no key for | `edit_storage` set again with a key for each field the warning names; `requiredKeys` in `edit_storage` with no action lists them |
| `edit_validations` lists no rules on run output | Excel cannot list rules on a protected sheet | Pass a `range` of at most 2000 cells, or read the rules on the template |
| `NOTE_ON_INPUT_CELL` | Report Designer writes its own note on an input cell after a run | Use an input message (`edit_validations`), or put the note on a label |
| `INVALID_VALIDATION` | A rule lacks what its type needs | `any` needs `prompt`; `between` needs `value` and `secondValue`; `list` needs `values` |

## Tool errors

| Error | Meaning | Do |
| --- | --- | --- |
| `DESIGN_MODE_REQUIRED` | The report is not connected in design mode. Run output alone does not cause this: tools restore the template themselves | `get_report`: its `mode` and `note` say what is wrong |
| `BRIDGE_TIMEOUT` | Excel did not answer within 120 seconds: a dialog may be open, or Report Designer is busy. The message names the windows Excel has open | Ask the user to answer the dialog. Then `get_layout` before any retry |
| `RUN_TIMEOUT` | The run did not finish in `timeoutSeconds`. The message names the windows Excel has open | Ask the user to look at Excel. `get_report` shows the mode |
| `BAD_REPORT_HANDLE` | The value is not a handle from `get_report`. The message lists the handles given so far | Use a listed handle, or `get_report` with no arguments |
| `BAD_NUMBER_FORMAT` | Excel refused the format code | Write it in US notation: `,` for thousands, `.` for decimals, English color names |
| `NO_REPORT` | No connected report is open | Ask the user to open and connect it. Do not call again until they have |
| `WORKBOOK_NOT_FOUND`, `EXCEL_INSTANCE_CHANGED` | Excel did not list the workbook: it was busy, the workbook was closed or Excel restarted | `get_report` with no arguments, then repeat the call with the handle it returns |
| `REPORT_NOT_ACTIVE` | Another workbook is active in Excel, so Report Designer cannot serve the report | Ask the user to select the report window, then repeat the call with the same handle |
| `NOT_A_REPORT` | The active workbook is not a Report Designer report | Ask the user to open the report from the Portal with Edit |
| `MCP_ACCESS_DENIED` | The signed-in Portal user has no Report Designer MCP access, or Report Designer is not signed in | Tell the user. The access is switched on by OneStop Reporting; signing in again does not grant it |
| `RUNTIME_BUSY` | A run is in progress: one the user started in the Run pane, or an earlier `run_report` | Wait for it. For your own run, call `run_report` with its `jobId` |
| `DEFINITION_INVALID` | Report Designer could not build the report definition, for example an `OSRRef` points at a deleted cell. The message names the cell | Tell the user the message, then `get_layout` to see what was kept. Fix the formula it names with `set_cells`, or ask the user to |
| `READ_REQUIRED` | This report has not been read yet in this session | `get_report` or `get_layout`, then the edit |
| `STALE_REVISION` | The user or another edit changed the layout since it was last read | `get_layout`, check the change is still right, then repeat it |
| `TARGET_OCCUPIED` on `place_fields` | The cell has text, a formula or a mapping | Repeat with `onOccupied: "replace"` if the content may go |
| `TARGET_OCCUPIED` on `copy_layout` | Destination rows or columns are not empty | Insert rows or columns with `edit_rows_columns`, then `get_layout` |
| `FORMULA_NOT_ALLOWED` | `set_cells` does not write a formula that calls a function it does not allow. Nothing was written | Leave that formula out. If the user asked for it, they type it in Excel themselves |
| `MERGED_CELL` | The address is inside a merged range | Use the top-left cell named in the error |
| `CELL_AFTER_GROUP_NOT_EMPTY` on `edit_charts` | The cell after the expanding group holds something, usually a total, and the chart would plot it | Give the chart helper rows or columns inside the same expanding group, with an empty cell after it |
| `RANGE_SHOWS_NOTHING` on `edit_charts` | Every cell of the labels or of a series is empty on the template, and Excel does not keep such a range | Make the first cell show something in design mode: a field, or a formula that falls back to a text or 0 and not to `""` |
| `TWO_DIRECTIONS` on `edit_charts` | The cell is in an expanding row group and an expanding column group | Chart data where one of the two is consolidated (`edit_group` with `expanding: false`) |
| `PIE_ONE_SERIES` on `edit_charts` | A pie chart draws one series, so the change was refused and the chart left as it was | Pass one series, or another chart type |
| `RANGE_MISMATCH` on `edit_charts` | A series and the labels do not have the same number of cells in the same direction | Pass ranges of the same length, or the template cells of the same expanding group |
| `GROUP_NOT_KEPT` | A group needs an OSR cell in its span or a filter. The layout is left as it was unless the message says the change was saved | Place a field in the span first. If the span already holds OSR cells, stop and tell the user: it is a tool fault |
| `GROUP_NOT_FOUND`, `AMBIGUOUS_GROUP` | `span` must be the group's exact current span | Take the span from `get_layout` |
| `GROUP_OVERLAP` | Two groups may nest but not share a span or overlap partly | Make the outer span cover the inner one completely and be larger |
| `PERIOD_PARAMETER_AMBIGUOUS` | The report has several period parameters | Pass `parameter` on the period-function item |
| `PARAMETER_IN_USE` | Filters still use the parameter | Rebind them, or delete with `removeUses: true` |
| `savable: false` from `run_report` | The run failed, or the output shows error values, listed in `errorCells` | Fix the cause on the template (`IFERROR` around a division that can be by zero; rewrite a formula that shows `#REF!`), then run again. Do not call the report ready to save until it passes |
| `outputError` in a `run_report` result | The run finished, but reading the `sheet` or `range` you asked for failed | Read the output with `read_cells`, or call `run_report` with the `jobId` and another sheet or range |
| `KPI_MISSING` or `DRILL_TO_MISSING` in `validation` | A cell uses a KPI or a drill-to that no longer exists | Place another KPI or clear the cell; detach the drill-to with `edit_drill_to`. Then run again |
| `WRONG_PLACE` | The item is of a kind that does not go there: a saved filter in a cell, a KPI as a filter, a drill-to on a group. Nothing was changed | Use the tool the message names. Do not try the same item in another tool |
| `SAVED_FILTER_OVERLAP` | The saved filter filters a dimension that the same sheet, group or cell already filters itself. It was taken off again | Remove the ordinary filter on that dimension first, or attach the saved filter to a scope that has none. Ask the user which of the two should apply |
| `SAVED_FILTER_NOT_FOUND`, `DRILL_TO_NOT_FOUND` | The name is not in the model or the report | `find_fields` with `kind: "savedFilter"`; `edit_drill_to` with no action |
| `CHECK_FAILED` in `validation` | The KPIs, drill-tos or saved filters of a sheet could not be checked, so the report counts as not valid | Tell the user the message. Report Designer may be older than the plugin needs |
