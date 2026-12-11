# Example: a rolling forecast

Actuals for the last twelve months, and next to them the coming twelve months
to type a forecast in. The person chooses the last period with actuals; both
blocks move with it. The same steps build a three-month forecast or a
forecast for the rest of the year: only the two period filters change.

Every call also takes `report` (from `get_report`) and `sheet`. They are left
out of the examples. [budgets.md](../budgets.md) has the rules behind each
step, and [budget-input.md](budget-input.md) the plain budget this builds on.

## Example layout

Addresses are illustrative. Use the real sheet's addresses.

| Rows | Content | Columns | Content |
| --- | --- | --- | --- |
| 4, 5 | Chosen forecast, chosen period | B, C | Account code, account name |
| 6 | Period headings | D | Actuals, one column per past month |
| 8, 9 | Income accounts, Total income | E | Total actuals |
| 11, 12 | Cost accounts, Total costs | F | Forecast, one column per coming month: the input cells |
| 14 | Result | G | Total forecast |
| | | H | Forecast against actuals |

Placeholders: `<account>`, `<accountName>`, `<period>`, `<scenario>` are
dimension fields; `<actual>` is the ledger amount; `<forecast>` is the value
field of the storage dimension. All are field ids from `find_fields`.

## 0. Find what the model has

```json
edit_storage { }
find_fields { "search": ["account", "period", "scenario", "amount"] }
find_fields { "kind": "periodFunction" }
```

- No `storageDimensions`: this model takes no input. Say so and stop.
- Look among the period functions for one that covers the twelve months up to
  the chosen period. Its name differs per model. When there is none, use an
  expression as in step 2.
- Ask the user which scenario, budget number or forecast version the figures
  go to, and which accounts belong in each section.

## 1. Parameters and fields

One period parameter anchors both blocks. Create it yourself, so the period
fields below do not each make their own.

```json
edit_parameters { "action": "create", "name": "Period", "field": "<period>",
  "prompt": "Last period with actuals", "allowEmpty": false, "multiSelect": false }
edit_parameters { "action": "create", "name": "Forecast", "field": "<scenario>",
  "prompt": "Forecast", "allowEmpty": false, "multiSelect": false }
place_fields { "items": [
  { "cell": "B8", "field": "<account>", "group": "row", "parameter": false },
  { "cell": "C8", "field": "<accountName>", "group": "row", "parameter": false },
  { "cell": "D6", "field": "<period>", "group": "column", "parameter": false },
  { "cell": "F6", "field": "<period>", "group": "column", "parameter": false },
  { "cell": "D8", "field": "<actual>" },
  { "cell": "F8", "field": "<forecast>" },
  { "cell": "B4", "field": "parameter:Forecast" },
  { "cell": "B5", "field": "parameter:Period" }
] }
```

## 2. Two period blocks

Column D is the past, column F the future. Both read the same parameter.

```json
edit_filters { "operations": [
  { "op": "add", "target": "8:8", "field": "<account>", "value": "3000:3999" },
  { "op": "add", "target": "D:D", "value": { "periodFunction": "<Last12Months>", "parameter": "Period" } },
  { "op": "add", "target": "F:F", "field": "<period>",
    "value": { "expression": "{PeriodCalc.GetPeriod(@Period).Add(1).Extend(11)}" } },
  { "op": "add", "target": "F:F", "field": "<scenario>", "value": { "parameter": "Forecast" } }
] }
edit_group { "changes": [
  { "action": "update", "span": "D:D", "expanding": true },
  { "action": "update", "span": "F:F", "expanding": true, "showBlankRecords": true },
  { "action": "update", "span": "8:8", "showBlankRecords": true }
] }
```

- `.Add(1).Extend(11)` is the period after the chosen one and the eleven that
  follow. For three months write `.Extend(2)`; for the rest of the year
  `{PeriodCalc.GetPeriod(@Period).Add(1)}:{PeriodCalc.GetPeriod(@Period).YearEnd}`.
- The parameter name in an expression must match exactly, spaces included.
- The scenario filter goes on column F only: the actuals have no scenario.
- `showBlankRecords` on the forecast columns and on the account rows: the
  months ahead and the accounts are listed before anything is stored.

## 3. Totals and the result

```json
add_totals { "totals": [
  { "cell": "E8", "source": "D8" }, { "cell": "G8", "source": "F8" },
  { "cell": "D9", "source": "D8" }, { "cell": "E9", "source": "E8" },
  { "cell": "F9", "source": "F8" }, { "cell": "G9", "source": "G8" }
] }
set_cells { "cells": [
  { "cell": "B9", "text": "Total income" },
  { "cell": "H8", "formula": "=IFERROR(G8-E8,0)" },
  { "cell": "H9", "formula": "=IFERROR(G9-E9,0)" }
] }
```

Income comes back negative from the ledger: flip the actuals in D8 with
`set_cells` (`=IFERROR(-OSRGet(...),0)`, as the formula `place_fields`
returned, with the sign in front). Do not flip F8: what the person types is
what is stored.

## 4. Storage

```json
edit_storage { "action": "set", "cells": ["F8"],
  "dimension": "<storage dimension>", "valueField": "<forecast>",
  "keys": [
    { "field": "<account>" },
    { "field": "<period>" },
    { "field": "<scenario>", "from": { "parameter": "Forecast" } }
  ],
  "history": { "measure": "<actual>", "name": "Actuals" } }
```

The account comes from the row group and the period from the forecast column
group F:F, so each generated cell stores on its own line.

## 5. The other sections

Copy the finished section, then change what differs.

```json
copy_layout { "from": "8:9", "to": "11" }
get_layout { }
edit_filters { "operations": [
  { "op": "update", "target": "11:11", "id": "<id from get_layout>", "value": "4000:7999" } ] }
edit_storage { "sheet": "Sheet1" }
```

- The copied group keeps the source filter: change it, and the labels.
- `storageCells` in the last answer must list F11. If it does not, set the
  storage on F11 as in step 4.
- When costs store to another value field than income, `set` F11 again with
  that `valueField`.
- The result row is plain subtraction between the section totals:
  `=E9-E12`, `=G9-G12`.

When the model has saved filters for the account groups and the user names
them, attach one per section instead of a range:
`{ "op": "attach", "target": "8:8", "savedFilter": "savedFilter:<Set>.<Income>" }`.

## 6. Format and hand over

- House style, an input fill on F8 and F11, and number formats on D8:H14.
- `edit_outline`: group `D:D` and `F:F`, so each block folds under its total.
  `collapsed: true` on `D:D` when the user wants the forecast in view first.
- `edit_sheets` settings with `frozenRows: 6` and `frozenColumns: 3`.
- `edit_report_options { "forceRefresh": true }` when the user wants the
  template to show what is stored each time it is opened.

Run once with one period and read row 6: twelve past periods ending with the
chosen one, then twelve periods starting with the next. Then tell the user
which cells take input and that storing needs write-back in the Portal.

What a run shows: actuals per account for the last twelve months, the stored
forecast for the next twelve, empty where nothing is stored, and the
difference between the two totals.
