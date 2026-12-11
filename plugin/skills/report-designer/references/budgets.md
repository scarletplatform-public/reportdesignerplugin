# Budgets and other input templates

A budget, a forecast or any other template that people type figures into is an
ordinary report. What makes it a budget is that some of its cells have
storage: what a person types in such a cell of the run output is stored as one
line of a storage dimension, such as the budget transactions. Everything else
(rows, columns, filters, parameters, totals, formatting) is built as for any
report.

Build one only when the user asks for a template to enter figures in. A report
that shows budget figures next to actuals needs no storage: place the budget
measure like any other.

Every call also takes `report` (from `get_report`) and usually `sheet`. They
are left out of the examples here.

## Is the open report a budget?

`get_report` answers it in `budget`:

| Field | Meaning |
| --- | --- |
| `inputCells`, `takesInput` | How many cells store what is typed in them. None: the report is an ordinary report so far, also when the Portal lists it as a budget that is still empty |
| `protectInput` | A run locks every cell that takes no input |
| `license` | This user may design storage. `false`: `edit_storage` is refused with `BUDGET_LICENSE_REQUIRED` |
| `writeBack` | Figures can be stored from Excel. `false`: the template can be built, and the person stores from the Portal |

An older Report Designer returns no `budget`. Then `edit_storage` with a
`sheet` lists the input cells of that sheet.

On a report that takes input, treat the input cells with care: a change to
their keys changes where figures are stored. Read them with `edit_storage`
and `sheet` before you change a layout around them.

## What a budget template consists of

| Part | What it is | Tools |
| --- | --- | --- |
| Parameters | The period, and which budget the figures belong to (a scenario, a budget number, a forecast). Often a department or a project too | `edit_parameters` |
| Reading side | Rows per account, employee or product; columns per period; actuals for reference | `place_fields`, `edit_group`, `edit_filters` |
| Input cells | The cells that take figures, each with storage | `edit_storage` |
| Formulas | Totals, result rows, variance against actuals | `add_totals`, `set_cells` |
| Input help | Input messages, entry rules, notes, a guidance sheet | `edit_validations`, `edit_notes`, `edit_sheets`, `edit_hyperlinks` |
| Report options | What a run locks, line item details, refresh on open | `edit_report_options` |
| Looks | House style, frozen headings, collapsible months | `format_cells`, `edit_sheets`, `edit_outline` |

## Working order

1. `edit_storage` with no action. `storageDimensions` lists what the model can
   store to. None means this model takes no input: say so and stop. Each has
   `requiredKeys` (the fields that identify a line: every one needs a key),
   `optionalKeys` (the other dimensions a line can be stored on) and
   `ownFields` (its value fields and free fields). Many models name no
   required key: the account, the period and the scenario are then among
   `optionalKeys`.
   `reportOptions` shows what a run will lock.
2. Ask the user what the model cannot tell you: which accounts, which
   dimensions the budget is kept on (scenario, department, project), and
   which sign the stored figures have.
3. Create the parameters: the period and the scenario at least.
4. Build the reading side. Put the measure that shows the stored figure in the
   input cell, so figures already stored show when the template is run.
5. Turn on `showBlankRecords` for the groups around the input cells. A new
   budget has nothing stored, so a group that lists only values with figures
   would come out empty and leave nowhere to type. `get_layout` shows
   `showBlankRecords: true` on such a group; an older Report Designer does
   not show the setting, so check it with a run there.
6. `edit_storage` with `action: "set"`: the cells, the dimension, the value
   field and the keys.
7. Totals and other formulas, then input help, then formatting.
8. Run once to check, as for any report. Then tell the user what
   [the tools cannot do](#what-the-tools-cannot-do).

## Keys

A key says which stored line a figure belongs to. Give one for every dimension
that tells one input cell from another, and one for each dimension that is
the same for the whole run.

| The value comes from | `from` |
| --- | --- |
| The row or column group the cell sits in: the account of its row, the period of its column | `"inherited"`, the default |
| Another field of those groups | `{ "inherited": "<field>" }` |
| What the person chose when running: the scenario, the department | `{ "parameter": "Scenario" }` |
| One cell, the same for every input cell | `{ "cell": "C3" }` |
| A cell on the input cell's own row: a key typed beside the figure | `{ "cell": "D:D" }` |
| A cell in the input cell's own column: a heading row that holds the period | `{ "cell": "9:9" }` |
| A fixed value | `{ "constant": "9999" }` |

`values` takes the same sources. They are stored with the line but do not
identify it: a comment, a rate, a second amount.

`{ "factor": "D:D" }` is addressed like `cell`. It stores the typed figure
multiplied by that cell: a quantity that is stored as an amount through a
price.

`cells` takes addresses and ranges, up to 200 cells in one call. With `D:D`
and `9:9` one call sets a whole block: each cell reads its own row or column.

```json
edit_storage { "action": "set", "cells": ["G12:G61"],
  "dimension": "<storage dimension>", "valueField": "<amount>",
  "keys": [ { "field": "<employee>", "from": { "cell": "D:D" } },
            { "field": "<period>", "from": { "parameter": "Budget period" } },
            { "field": "<scenario>", "from": { "parameter": "Budget" } },
            { "field": "<account>", "from": { "constant": "9999" } } ],
  "values": [ { "field": "<text field>", "from": { "cell": "I:I" } } ] }
```

- Give a key for every field in `requiredKeys`. `STORAGE_KEY_MISSING` in the
  warnings names the ones a call left out: without them, figures that differ
  only in those fields land on one line.
- From `optionalKeys`, give a key for each dimension that tells one line of
  this budget from another: the account and the period nearly always, and
  the scenario when the model has one. Which further dimensions a budget is
  kept on (department, project) is the user's call. Ask; do not guess.
- A dimension with no key is stored empty. Two cells that differ only in
  such a dimension store to the same line.
- A storage dimension often has several value fields, such as one for income
  and one for costs, or an amount and a quantity. `ownFields` lists them.
  Ask which one each section stores to.
- `STORAGE_NOT_PER_LINE` in the warnings: a cell sits in an expanding group
  but no key comes from it, so every generated row or column would be stored
  on one line. Add the key the message names, or read the key from a cell of
  that row or column.
- `NOT_INHERITED`: the cell sits in no group that lists that field. The
  message says what it does inherit.
- `get_layout` shows `storage` on every cell that has it. A cell source shows
  as it is stored: `$D12` for `D:D` on row 12, `G$9` for `9:9` in column G.

## What an input cell holds

| The cell holds | It stores | Use it for |
| --- | --- | --- |
| The query of the value field (`place_fields`) | What the person types over the stored figure | An ordinary budget or forecast |
| Nothing | What the person types | A line with no figure to show first, or a key the template cannot list |
| A plain formula | What the formula shows | A figure worked out from other input, such as salary times a rate |
| `=OSRRef(D16,0)` | The figure another cell shows on the same generated line | Copying figures, with `storeAlways: true` |

Put the query in the cell first, then add the storage. `STORAGE_BEFORE_EXTRAS`
means the cell's query already has its own filter, saved filter or drill-to:
add the storage first and those after.

## Storage options

| Option | Starts | What it does |
| --- | --- | --- |
| `storeAlways` | Off on a cell with a query, on on one without | Stores the cell on every save, also when its figure was not changed |
| `deleteWhenEmpty` | On | An emptied cell deletes its stored line. Off keeps the line |
| `ignoreDefault` | Off | A cell left at zero is not stored, and a stored line whose cell is set to zero is deleted |
| `exclude` | `none` | `row`, `column` or `both`: column A of the cell's row, or row 1 of its column, can switch storing off for it |
| `history` | None | A measure whose figures the person sees for reference when opening line item details on the cell. `includeCurrentYear: false` shows last year and the year before |

`storeAlways: true` is what makes a template copy figures: each run and save
stores every such cell, whether or not anything was typed. Use it only when
the user asks for a template that copies or generates a budget.

## What the person can type in

A run protects the output of a template that has storage.

| Cell | In the run output |
| --- | --- |
| Has storage | Open |
| Has storage and holds several stored lines, or line item details | Locked. The person changes it through its details |
| Is read by a `{ "cell": ... }` source and holds no formula | Open in the Portal |
| Has a dropdown list (`edit_validations` with `type: "list"`) | Open in the Portal |
| Any other cell | Locked |

- Every sheet of the workbook is protected in the run output, also a sheet
  with no input cells. An older Report Designer leaves a sheet that has no
  fields on it protected after the return to design: when a tool then fails
  on that sheet, ask the user to unprotect it (Review > Unprotect Sheet) or
  to update Report Designer.
- An input cell that holds a formula is open too, and typing in it replaces
  the formula for that run.
- In a run inside Excel, the cells a `{ "cell": ... }` source reads are
  locked. A template whose keys are typed beside the figure is filled in in
  the Portal.
- `read_cells` with `show: "appearance"` marks an unlocked cell with
  `locked: false`.

- That is the report option `protectInput`, which starts on. Leave it on.
- Open any other cell people should type in with
  `format_cells { "locked": false }`: a growth rate or a price that formulas
  use. In the Portal such a cell is open. In a run inside Excel it stays
  locked while `protectInput` is on.
- With `protectInput` off, a run in Excel locks nothing by itself: only cells
  unlocked on the template are open there, so unlock the input cells too.
  Switch it off only when the user asks.
- `locked` and `hideFormula` do nothing on a report with no storage.

## Report options

`edit_report_options` with only `report` reads them.

| Option | Starts | For a budget |
| --- | --- | --- |
| `protectInput` | On | Only the input cells can be typed in |
| `addDetails` | On | The person may break an input cell down into line item details |
| `forceRefresh` | Off | The report runs again each time it is opened, so it shows what is stored now. Turn it on when the user wants that |
| `description` | Empty | The text the Portal shows with the template: say what it stores and where |

## Period columns

A budget column is an expanding period group whose filter covers the periods
to type in. Bind it to the period parameter with a period function, or with
an expression when no function fits.

| The columns should be | Filter value |
| --- | --- |
| The periods the person chose | `{ "parameter": "Period" }` |
| A range the model has a function for: this year, the last 12 months | `{ "periodFunction": "<function>", "parameter": "Period" }`. Find functions with `find_fields` and `kind: "periodFunction"` |
| The 12 periods after the chosen one | `{ "expression": "{PeriodCalc.GetPeriod(@Period).Add(1).Extend(11)}" }` |
| The same period next year | `{ "expression": "{PeriodCalc.GetPeriod(@Period).AddYears(1)}" }` |
| From the next period to the end of the year | `{ "expression": "{PeriodCalc.GetPeriod(@Period).Add(1)}:{PeriodCalc.GetPeriod(@Period).YearEnd}" }` |

Write the parameter name in an expression exactly as it is, spaces included.
An expression is not checked until the report runs, so run once with one
period and read the column headings before you call the template ready.

The scenario filter belongs on the budget columns, not on the sheet, when the
sheet also shows actuals: actuals have no scenario.

## Patterns

Read the example closest to the request before building.

| The user asks for | Pattern | Example |
| --- | --- | --- |
| A budget per account and month | Expanding account rows, expanding period columns, storage with inherited keys | [budget-input.md](examples/budget-input.md) |
| The same per department or project | One more parameter, used as a filter and as a key | [Budget 6](examples/budget-input.md#6-a-budget-per-department-or-project) |
| A balance sheet budget | The same with balance accounts | budget-input.md |
| A rolling forecast | Actuals for the past periods, input for the coming ones, in two period groups | [budget-rolling-forecast.md](examples/budget-rolling-forecast.md) |
| "Copy last year's actuals to next year's budget", "copy this scenario to a new one" | Cells that repeat a figure and store it always, with a from and a to | [budget-copy-scenario.md](examples/budget-copy-scenario.md) |
| A payroll budget, a list of investments, any list of lines the person types | Fixed rows, keys and texts typed beside the figure | [budget-input-lines.md](examples/budget-input-lines.md) |
| A code or a text per company, product or user | A text value field, one input cell per listed row | [Lines 6](examples/budget-input-lines.md#6-a-text-or-a-code-per-row) |
| A sales budget in quantities | Quantity typed, amount stored through a price | [Lines 7](examples/budget-input-lines.md#7-a-quantity-stored-as-an-amount) |

## Input help

- **Input message.** `edit_validations` with `promptTitle` and `prompt` shows
  a message while the cell is selected: what the cell expects, in which
  format. Use it on input cells and on keys typed beside them.
- **Entry rule.** `type: "whole"`, `"decimal"`, `"textLength"`, `"list"` or
  `"custom"` restricts what can be typed. `errorStyle: "warning"` lets the
  person keep an unusual figure.
- **Reading rules.** `edit_validations` with no `changes` lists one entry per
  rule. Excel cannot list rules on a protected sheet, which run output is:
  pass a `range` of at most 2000 cells there, or read them on the template.
- **Note.** `edit_notes` puts a remark on a label or a heading. A note is
  refused on an input cell (`NOTE_ON_INPUT_CELL`): give that cell an input
  message.
- **Guidance sheet.** Many templates have a second sheet that explains how to
  fill them in: `edit_sheets` with `action: "add"`, texts with `set_cells`,
  links with `edit_hyperlinks`. Add one when the user asks for instructions.
- **Check sheet.** A template that copies figures often has a sheet that
  reads back what the target holds, so the person can run it again and see
  the result: an ordinary report sheet with the target scenario as its
  filter.

```json
edit_validations { "changes": [
  { "ranges": ["D12:D61"], "promptTitle": "Employee", "prompt": "The employee number" },
  { "ranges": ["I12:I61"], "promptTitle": "Start", "prompt": "First period, as YYYYMM" },
  { "ranges": ["K12:K61"], "type": "decimal", "operator": "between", "value": 0, "secondValue": 100,
    "errorStyle": "warning", "error": "A percentage between 0 and 100" } ] }
```

## Formatting

Format in the house style, as for any report. On a budget also:

- Give the input cells a fill of their own, so people see where to type. The
  house style has none for this: `fill: "accent"` unless the user names a
  color. Say in your summary which cells are input cells.
- Freeze the heading rows and the label columns
  (`edit_sheets { "action": "settings", "settings": { "frozenRows": 7, "frozenColumns": 3 } }`):
  a budget is wide.
- Make the period columns collapsible under their total (`edit_outline`).
- A negative-figure highlight (`edit_conditional_formats`) only on request.

## Before you hand it over

1. `get_layout`: no `STORAGE_NOT_PER_LINE`, and `validation` is valid.
2. `run_report` once with one period. Read the headings and a few input
   cells with `read_cells`: the rows and columns to type in are there, also
   where nothing is stored yet.
3. Tell the user:
   - which cells are input cells, and which other cells are open;
   - that figures are typed and stored by the person in the run output, and
     that no tool here types or stores them;
   - that storing from Excel needs write-back switched on in the Portal;
   - that a template with `storeAlways` stores on every save, also when
     nothing was typed.

## What the tools cannot do

- Use `edit_validations`, `edit_notes`, the `D:D` and `9:9` sources or the
  budget options of `edit_report_options` on a Report Designer that is older
  than these instructions. When the server does not list those tools, or
  `edit_storage` refuses a `D:D` source, tell the user to update Report
  Designer from the Portal. Until then, set the storage of each row in its
  own call with a `{ "cell": "D12" }` source.
- Make two groups on exactly the same rows or columns. List the fields of
  both in one group.
- Type or store a figure, or show that storing works. A run shows the
  template and its locks; the person tries the storing.
- Switch on write-back, or set up who budgets what (assignments and
  workflows). Those are in the Portal.
- Change a shared expression set, such as the account groups a system budget
  uses. Attach the saved filter as it is, or write account ranges.
- Add line item details to a cell. The person does that in the run output
  when `addDetails` is on.

## Errors

| Error | Meaning | Do |
| --- | --- | --- |
| `BUDGET_LICENSE_REQUIRED` | The user's Report Designer has no Budget license | Tell the user. The tools cannot change it |
| `STORAGE_INCOMPLETE` | `set` got a dimension without a value field or keys | Pass `dimension`, `valueField` and `keys` together |
| `NOT_INHERITED` | An inherited key names a field no group around the cell lists | Place the field in a group around the cell, or use another source |
| `UNKNOWN_PARAMETER` | A key names a parameter the report does not have | Create it with `edit_parameters` first |
| `STORAGE_KEY_MISSING` (warning) | The call gave no key for a field the storage dimension identifies a line by | `edit_storage` set again with a key for each field the warning names |
| `INVALID_TARGET` on `edit_storage` | A source is not one cell, one column or one row, or a cell reads itself | `C3`, `D:D` or `9:9` |
| `TOO_MANY_CELLS` | More than 200 cells in one call | Split the cells over several calls |
| `STORAGE_BEFORE_EXTRAS` | The cell's query has its own filter, saved filter or drill-to | Take that off, change the storage, put it back |
| `NO_STORAGE` | `clear`, or options alone, on a cell with no storage | Read the storage cells with `edit_storage` and `sheet` |
| `NOTE_ON_INPUT_CELL` | A note on a cell that takes input | Use an input message, or put the note on a label |
| `INVALID_VALIDATION` | A rule lacks what its type needs | `any` needs `prompt`; `between` needs `value` and `secondValue`; `list` needs `values` |
| `EXCEL_BUSY` on `edit_validations` (an older server: `BRIDGE_FAILURE` with `0x800A03EC`) | Excel has Data Validation switched off: the focus is in a pane or a dialog, or a cell is being edited | Ask the user to click a cell of the sheet, then try again. Other tools keep working meanwhile |
