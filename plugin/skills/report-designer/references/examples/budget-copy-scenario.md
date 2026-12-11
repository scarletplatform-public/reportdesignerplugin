# Example: a template that copies figures into a budget

"Copy last year's actuals to next year's budget." "Copy this scenario to a
new scenario." Such a template does not ask the person to type: it reads
figures from one place, and saving the run output stores them in another.
The person can still change a figure before saving.

It works through one option. A cell with `storeAlways: true` is stored on
every save, whether or not anything was typed in it. Build this only when the
user asks for a template that copies or generates a budget, and tell them what
saving does.

Every call also takes `report` (from `get_report`) and `sheet`. They are left
out of the examples. [budgets.md](../budgets.md) has the rules behind each
step.

## A. One scenario to another

The input cell reads the budget of the scenario to copy from, and its storage
key names the scenario to copy to.

### Example layout

| Rows | Content | Columns | Content |
| --- | --- | --- | --- |
| 4, 5 | From and to scenario | B, C | Account code, account name |
| 8 | Period headings | D | One column per chosen period: read from, stored to |
| 10 | Accounts | F | Total |
| 12 | Total | | |

### A1. Two parameters on one field

```json
edit_parameters { "action": "create", "name": "From scenario", "field": "<scenario>",
  "prompt": "FROM scenario", "allowEmpty": false, "multiSelect": false }
edit_parameters { "action": "create", "name": "To scenario", "field": "<scenario>",
  "prompt": "TO scenario", "allowEmpty": false, "multiSelect": false }
edit_parameters { "action": "create", "name": "Period", "field": "<period>",
  "prompt": "Periods to copy", "allowEmpty": false }
```

### A2. Read from the first scenario

```json
place_fields { "items": [
  { "cell": "B10", "field": "<account>", "group": "row", "parameter": false },
  { "cell": "C10", "field": "<accountName>", "group": "row", "parameter": false },
  { "cell": "D8", "field": "<period>", "group": "column", "parameter": false },
  { "cell": "D10", "field": "<budget>" }
] }
edit_filters { "operations": [
  { "op": "add", "target": "D:D", "field": "<period>", "value": { "parameter": "Period" } },
  { "op": "add", "target": "D:D", "field": "<scenario>", "value": { "parameter": "From scenario" } },
  { "op": "add", "target": "10:10", "field": "<budget>", "operator": "notEqual", "value": "0" }
] }
```

The last filter lists only the accounts that have figures to copy. Leave
`showBlankRecords` off here: there is nothing to type on an empty line.

### A3. Store to the second scenario

```json
edit_storage { "action": "set", "cells": ["D10"],
  "dimension": "<storage dimension>", "valueField": "<budget>",
  "keys": [
    { "field": "<account>" },
    { "field": "<period>" },
    { "field": "<scenario>", "from": { "parameter": "To scenario" } }
  ],
  "storeAlways": true, "ignoreDefault": true }
```

- The column is filtered on the from scenario, the key is the to scenario:
  what the cell shows is stored on the other scenario.
- `ignoreDefault: true` leaves a zero out instead of storing a line for it.
- The account and the period are inherited, so every generated cell stores on
  its own line.

### A4. Say what the template will do

Put the sentence on the sheet, so the person sees it before saving:

```json
set_cells { "cells": [ { "cell": "B5",
  "formula": "=\"Figures from scenario \"&OSRPar(\"From scenario\")&\" are stored to scenario \"&OSRPar(\"To scenario\")" } ] }
```

## B. Actuals to next year's budget

Actuals are not in the storage dimension, so the input cell cannot hold their
query and store somewhere else. A second column repeats each actual figure
and stores it, with next year's period as its key.

### Example layout

| Rows | Content | Columns | Content |
| --- | --- | --- | --- |
| 8 | Period headings | B, C | Account code, account name |
| 9 | Next year's period, above the store column | D | Actuals, one column per chosen period |
| 10 | Accounts | F | The same figures, stored: one column per chosen period |
| 12 | Total | H | What the target scenario holds now |

### B1. Two period columns over the same periods

```json
place_fields { "items": [
  { "cell": "B10", "field": "<account>", "group": "row", "parameter": false },
  { "cell": "C10", "field": "<accountName>", "group": "row", "parameter": false },
  { "cell": "D8", "field": "<period>", "group": "column", "parameter": false },
  { "cell": "F8", "field": "<period>", "group": "column", "parameter": false },
  { "cell": "D10", "field": "<actual>" }
] }
edit_filters { "operations": [
  { "op": "add", "target": "D:D", "field": "<period>", "value": { "parameter": "Period" } },
  { "op": "add", "target": "F:F", "field": "<period>", "value": { "parameter": "Period" } }
] }
```

### B2. Repeat the figure and name its new period

```json
set_cells { "cells": [
  { "cell": "F9", "formula": "=F8+100" },
  { "cell": "F10", "formula": "=OSRRef(D10,0)" }
] }
```

- `=OSRRef(D10,0)` shows, in each generated cell, the figure D10 shows on the
  same account and period. With no second argument, and inside `SUM`, an
  `OSRRef` is the whole generated range instead: that is `add_totals`.
- F9 turns the period of its column into the same period next year. `+100`
  fits a period id written as year and month (202403 becomes 202503). Look at
  the real ids with `find_values` on the period field first, and ask the user
  when they have another form.
- Flip the sign in D10 when income should be stored positive
  (`=-OSRGet(...)`): F10 repeats what D10 shows.

### B3. Store it

```json
edit_storage { "action": "set", "cells": ["F10"],
  "dimension": "<storage dimension>", "valueField": "<budget>",
  "keys": [
    { "field": "<account>" },
    { "field": "<period>", "from": { "cell": "9:9" } },
    { "field": "<scenario>", "from": { "parameter": "To scenario" } }
  ],
  "storeAlways": true, "ignoreDefault": true }
```

- `9:9` reads row 9 in the cell's own column: each generated column stores to
  the period in its own heading, not to the period it was read from.
- The period key does not come from the column group, and that is right
  here. There is no `STORAGE_NOT_PER_LINE` warning, because the key is read
  from a cell inside the group.

The store columns only repeat column D. Hide them when the user wants a clean
sheet: `format_cells { "target": "F:F", "hiddenColumns": true }`. Hidden
cells are stored all the same.

## A check sheet

A person who has saved wants to see that it worked. Give the template a
second sheet that reads the target back: an ordinary report sheet with the to
scenario as a filter.

```json
edit_sheets { "action": "add", "name": "Check" }
place_fields { "sheet": "Check", "items": [
  { "cell": "B10", "field": "<account>", "group": "row", "parameter": false },
  { "cell": "D8", "field": "<period>", "group": "column", "parameter": false },
  { "cell": "D10", "field": "<budget>" } ] }
edit_filters { "sheet": "Check", "operations": [
  { "op": "add", "target": "D:D", "field": "<scenario>", "value": { "parameter": "To scenario" } },
  { "op": "add", "target": "D:D", "field": "<period>",
    "value": { "expression": "{PeriodCalc.GetPeriod(@Period).AddYears(1)}" } } ] }
```

The period filter is for variant B, where the figures land a year later. For
variant A filter on `{ "parameter": "Period" }`.

## Hand over

Run once to check, then tell the user:

- Saving the run output stores every figure in the store cells to the target
  scenario, also when nothing was typed. Running alone stores nothing.
- Figures already on the target for the same account and period are replaced.
- A figure can be changed in the store cells before saving.
- The check sheet shows what the target holds after the template is run
  again.
- Storing from Excel needs write-back switched on in the Portal.
