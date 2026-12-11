# Example: a budget input template

A budget per account and month: last year's actuals for reference, twelve
month columns to type the budget in, a total column and a result row. The same
steps build a balance sheet budget, a sales budget per customer or a
head-count plan: other rows, the same input cells.

Every call also takes `report` (from `get_report`) and `sheet`. They are left
out of the examples.

Build this only when the user asks for a template to enter figures in. A
report that only shows budget figures is an ordinary report: place the budget
measure like any other measure and stop at step 3.
[budgets.md](../budgets.md) has the rules behind each step.

## Example layout

Addresses are illustrative. Use the real sheet's addresses.

| Rows | Content | Columns | Content |
| --- | --- | --- | --- |
| 3, 4 | Chosen scenario, chosen period | B, C | Account code, account name |
| 7 | Column headings | D | Actual last year |
| 10, 11 | Income accounts, Total income | E | One column per month: the input cells |
| 14, 15 | Cost accounts, Total costs | F | Budget total |
| 17 | Result | G | Change against last year |

Placeholders: `<account>`, `<accountName>`, `<period>`, `<scenario>` are
dimension fields; `<actual>` is the ledger amount; `<budget>` is the budget
amount. All are field ids from `find_fields`.

## 0. Find what the model can store

```json
edit_storage { }
find_fields { "search": ["budget", "scenario", "account", "period"] }
```

- `storageDimensions` lists the tables the model can store to. None means this
  model takes no input: say so and stop.
- `ownFields` of a dimension are its value fields and free fields. `<budget>`
  is one of them, and it is also the measure that shows what is already stored.
  Some models have one value field for income and another for costs: ask
  which one each section stores to.
- A budget table usually has a scenario, a budget number or a version that
  keeps one budget apart from another. Ask the user which one the template is
  for, or make it a parameter as below.
- Ask the user which accounts belong in the budget, as for any statement.
  When the model has saved filters for account groups and the user names
  them, attach those instead of typing ranges.

## 1. The reading side

Place the fields. The input cells E10 and E14 hold the budget measure, so the
template shows the figures already stored.

```json
place_fields { "items": [
  { "cell": "B10", "field": "<account>", "group": "row", "parameter": false },
  { "cell": "C10", "field": "<accountName>", "group": "row", "parameter": false },
  { "cell": "D10", "field": "<actual>" },
  { "cell": "E10", "field": "<budget>" },
  { "cell": "B14", "field": "<account>", "group": "row", "parameter": false },
  { "cell": "C14", "field": "<accountName>", "group": "row", "parameter": false },
  { "cell": "D14", "field": "<actual>" },
  { "cell": "E14", "field": "<budget>" },
  { "cell": "D7", "field": "function:<LastYearAll>" },
  { "cell": "E7", "field": "function:<ThisYearAll>" }
] }
```

The person chooses the scenario when running, and the budget column shows only
that scenario:

```json
edit_parameters { "action": "create", "name": "Scenario", "field": "<scenario>",
  "allowEmpty": false, "multiSelect": false }
edit_filters { "operations": [
  { "op": "add", "target": "10:10", "field": "<account>", "value": "3000:3999" },
  { "op": "add", "target": "14:14", "field": "<account>", "value": "4000:7999" },
  { "op": "add", "target": "E:E", "field": "<scenario>", "value": { "parameter": "Scenario" } }
] }
```

Put the scenario filter on the budget column, not on the sheet: the actuals in
column D have no scenario.

## 2. Every account and every month

A new budget has nothing stored, so a group that lists only what has figures
would come out empty and leave nowhere to type. `showBlankRecords` lists every
value the filter selects.

```json
edit_group { "changes": [
  { "action": "update", "span": "E:E", "expanding": true, "showBlankRecords": true },
  { "action": "update", "span": "10:10", "showBlankRecords": true },
  { "action": "update", "span": "14:14", "showBlankRecords": true }
] }
place_fields { "items": [
  { "cell": "E7", "field": "<period>", "group": "column", "parameter": false }
], "onOccupied": "replace" }
```

What a run shows: one row per account in each range and one column per month
of the chosen year, also where nothing is stored yet.

## 3. Totals, result and headings

```json
add_totals { "totals": [
  { "cell": "D11", "source": "D10" }, { "cell": "E11", "source": "E10" },
  { "cell": "D15", "source": "D14" }, { "cell": "E15", "source": "E14" },
  { "cell": "F10", "source": "E10" }, { "cell": "F11", "source": "E11" },
  { "cell": "F14", "source": "E14" }, { "cell": "F15", "source": "E15" }
] }
```

Labels, the result row (`=D11-D15`, `=E11-E15`, `=F11-F15`) and the change
column (`=F10-D10`) are plain formulas written with `set_cells`. Show the
chosen scenario and period with `place_fields` and `parameter:Scenario`,
`parameter:<Period>`.

Signs: ledger income comes back negative, so flip the actuals of the income
section (`*-1` on D10). Do not flip an input cell: what the person types is
what is stored. Ask the user which sign their budget uses when the stored
figures do not show it.

## 4. Make the cells take input

```json
edit_storage { "sheet": "Sheet1", "cells": ["E10", "E14"] }
```

`inherits` lists what each cell gets from its groups: the account from its row
group and the period from its column group. Those are the keys that tell one
input cell from another. The scenario is the same for the whole run, so it
comes from the parameter.

```json
edit_storage { "action": "set", "cells": ["E10", "E14"],
  "dimension": "<storage dimension>", "valueField": "<budget>",
  "keys": [
    { "field": "<account>" },
    { "field": "<period>" },
    { "field": "<scenario>", "from": { "parameter": "Scenario" } }
  ],
  "history": { "measure": "<actual>", "name": "Actuals" } }
```

Read the result:

- `cells[].storage` is the mapping each cell now has.
- `STORAGE_NOT_PER_LINE` means a cell sits in an expanding group but none of
  its keys comes from that group: every generated row or column would be
  stored on one line. Add the key the message names.
- `NOT_INHERITED` means the cell sits in no group that lists that field. The
  message lists what the cell does inherit.

`history` is optional. With it, a person who opens line item details on an
input cell sees the actuals of the same period this year and last year beside
what they type.

When the income and the cost section store to different value fields, make
two calls, one per section.

## 5. Help, options and format

```json
edit_validations { "changes": [
  { "ranges": ["E10", "E14"], "promptTitle": "Budget", "prompt": "The amount for this account and month" } ] }
edit_report_options { "forceRefresh": true,
  "description": "Budget per account and month for the chosen scenario, with last year's actuals." }
edit_sheets { "action": "settings", "sheet": "Sheet1", "settings": { "frozenRows": 7, "frozenColumns": 3 } }
```

- An input message on the template cell tells the person what to type.
- `forceRefresh` makes the template run again each time it is opened, so it
  shows what is stored now. Turn it on when the user wants that.
- Format in the house style as for any report, give the input cells a fill
  of their own (`fill: "accent"` on E10 and E14) and make the month columns
  collapsible under the total (`edit_outline` on `E:E`).

`protectInput` is on from the start: in the run output E10 and E14 and the
cells they generate are open, and every other cell is locked. Nothing needs
to be unlocked here.

## 6. A budget per department or project

The budget is kept per department when the department is one of its keys.
Make it a parameter, filter the sheet on it and store it with every figure:

```json
edit_parameters { "action": "create", "name": "Department", "field": "<department>",
  "allowEmpty": false, "multiSelect": false, "attachTo": "Sheet1" }
edit_storage { "action": "set", "cells": ["E10", "E14"],
  "dimension": "<storage dimension>", "valueField": "<budget>",
  "keys": [
    { "field": "<account>" },
    { "field": "<period>" },
    { "field": "<scenario>", "from": { "parameter": "Scenario" } },
    { "field": "<department>", "from": { "parameter": "Department" } }
  ] }
```

- The sheet filter makes the actuals and the stored budget those of the
  chosen department; the key stores what is typed on that department.
- A single-select parameter: the figures of one run go to one department.
- For one block per department on one sheet, put the department in an outer
  row group instead and leave its key `"inherited"`.

## 7. Say what happens next

Run once with one period to check, as [Saving](../../SKILL.md#saving)
describes. Then tell the user:

- The input cells are E10 and E14 on the template; a run turns them into one
  cell per account and month.
- Figures are typed and stored by the person in the run output. No tool here
  types or stores them.
- Storing from Excel needs write-back switched on in the Portal. Where it is
  off, the Run pane shows no button to save the figures.

What a run shows: the stored budget per account and month for the chosen
scenario, empty where nothing is stored, with last year's actuals beside it.
