# Example: a Profit and Loss report

A P&L with account sections, four period columns, totals, variance and profit
rows. The same steps build any statement that lists a dimension down the rows
and compares periods across the columns.

Every call also takes `report` (from `get_report`) and `sheet`. They are left
out of the examples.

Run the report only when the user asks, or once to check the finished report
(see "When to run" in SKILL.md). The "What a run shows" lines describe the expected
output; they are not a step to carry out.

## Example layout

Addresses are illustrative. Use the real sheet's addresses.

| Rows | Content | Columns | Content |
| --- | --- | --- | --- |
| 8 | Column headings | B, C | Account code, account name |
| 11, 12 | Income accounts, Total income | D, E | This period, same period last year |
| 13, 14 | Cost of sales, Total cost of sales | F | Variance D - E |
| 15 | Gross profit | G, H | Year to date, last year to date |
| 17, 18 | Operating expenses, Total | I | Variance G - H |
| 20 | Net profit | | |

Placeholders: `<account>`, `<accountName>`, `<amount>`, `<period>` are field
ids from `find_fields`. Period functions are ids such as `function:<name>`.

## 0. Find the fields

Search the model for the account dimension, its name attribute, the amount
measure and the period functions.

```json
find_fields { "search": "account" }
find_fields { "kind": "measure" }
find_fields { "kind": "periodFunction" }
```

- Each row of `fields` follows `columns`: the field id comes first. Period
  functions are listed apart, in `periodFunctions`.
- The result's `accountField` and `periodField` name the model's account and
  period dimensions.
- Attributes carry `parentDimension`. Take the name attribute whose parent is
  the account dimension.
- Several amount measures: ask the user which one is the actual figure.

## 1. An account section

Goal: one row per account, with its name and the amount in four columns.

```json
place_fields { "items": [
  { "cell": "B11", "field": "<account>", "group": "row" },
  { "cell": "C11", "field": "<accountName>", "group": "row" },
  { "cell": "D11", "field": "<amount>" },
  { "cell": "E11", "field": "<amount>" },
  { "cell": "G11", "field": "<amount>" },
  { "cell": "H11", "field": "<amount>" }
] }
```

Read the result:

- `groupsCreated` shows row group `11:11`, expanding. C11 joined it.
- `parametersCreated`: if a parameter appeared that the user did not ask for,
  place that field again with `"parameter": false`.

Which accounts are income is the user's call. Show them what exists:

```json
find_values { "field": "<account>" }
```

Then filter the row group. If `get_layout` already shows a filter on the
account field for `11:11`, use `op: "update"` with its `id` instead of `add`.

```json
edit_filters { "target": "11:11", "operations": [
  { "op": "add", "field": "<account>", "value": "130:270" }
] }
```

What a run shows: one row per account in the range, with its name. All four
amount columns show the same number. That is correct at this point: nothing
tells the columns apart yet.

## 2. Period comparison columns

Goal: each amount column shows its own interval, all worked out from one chosen
period.

```json
place_fields { "items": [
  { "cell": "D8", "field": "function:<ThisPeriod>" },
  { "cell": "E8", "field": "function:<ThisPeriodLastYear>" },
  { "cell": "G8", "field": "function:<YearToDate>" },
  { "cell": "H8", "field": "function:<LastYearToDate>" }
], "onOccupied": "replace" }
```

- Each item creates a consolidated column group (`D:D`, `E:E`, ...) with a
  period filter, and writes the function's name as the heading.
- All four are bound to one period parameter. `placed[].periodParameter` gives
  its name; it is created on the first drop when Auto Parameters is on.
- `onOccupied: "replace"` is needed when the template already has heading text.

A run takes one period; the functions work out the other intervals from it. Do
not pass a range of periods to get a year-to-date figure. When a run is asked
for:

```json
find_values { "field": "<period>" }
run_report { "parameters": { "Period": "201802" } }
```

What a run shows: the four columns differ.

## 3. Totals and the income sign

Label B12 with `set_cells`. Totals:

```json
add_totals { "totals": [
  { "cell": "D12", "source": "D11" },
  { "cell": "E12", "source": "E11" },
  { "cell": "G12", "source": "G11" },
  { "cell": "H12", "source": "H11" }
] }
```

Row 11 becomes many rows when the report runs. `=SUM(OSRRef(D11))` follows
them; `=SUM(D11)` would not. `follows` in the result names the group each total
sums over.

Income comes back negative (credit). To show it positive, take each formula
from `get_layout` and append `*-1`. Formulas are always in English notation,
with a comma between arguments, whatever the user's Excel language.

```json
set_cells { "cells": [
  { "cell": "D11", "formula": "=OSRGet(\"<fact>\",\"<amount>\")*-1" }
] }
```

Do the same for E11, G11, H11. Do not flip the sign on expense sections just
because income was flipped.

What a run shows: income is positive and each total equals the sum of its rows.

## 4. More sections, variance and profit

Cost of sales is step 1 again on row 13 with another account range, and
step 3's totals on row 14. The amount cells on row 13 pick up the column
periods by themselves.

Variance and profit rows are plain Excel formulas, written with
`set_cells`. They are correct because both operands are single cells when the report
runs:

| Cell | Formula | Why plain Excel works |
| --- | --- | --- |
| F11 | `=D11-E11` | Same row, consolidated columns |
| I11 | `=G11-H11` | Same, until step 6 expands G and H |
| D15 | `=D12-D14` | Both are total rows; they do not expand |
| D20 | `=D15-D18` | Gross profit minus total operating expenses |

Net profit is gross profit minus total operating expenses.

## 5. Reuse a section by copying rows

Goal: a new section with the same shape as an existing one, without placing
every field again.

```json
copy_layout { "from": "13:14", "to": "17" }
```

- The destination rows must be empty. Insert rows first with `edit_rows_columns` if
  needed, then `get_layout`.
- `groups[].filtersToReview` shows the copied group still filters on cost of
  sales. Change it:

```json
edit_filters { "target": "17:17", "operations": [
  { "op": "update", "id": "<id from filtersToReview>", "value": "400:499" }
] }
```

- `totalsStillPointingAtSource` lists copied totals that still sum row 13.
  Write them again with `add_totals` (`D18` from `D17`, ...).
- Change the label in B18 with `set_cells`.

Copying the cells with `edit_range` copies the formulas but not the row
group. Always use `copy_layout` for rows or columns that carry a group.

What a run shows: the new section lists operating expenses and its total sums them.

## 6. Year to date, month by month

Expand the two period groups:

```json
edit_group { "changes": [
  { "action": "update", "span": "G:G", "expanding": true },
  { "action": "update", "span": "H:H", "expanding": true }
] }
```

Expanding only adds columns when the filter covers several periods. Year to
Date does. This Period never will.

Replace the static headings so each generated column shows its period:

```json
place_fields { "items": [
  { "cell": "G8", "field": "<period>", "group": "column" },
  { "cell": "H8", "field": "<period>", "group": "column" }
], "onOccupied": "replace" }
```

The heading changes what is shown. The period function still decides which
periods are fetched.

Add a total column after each expanding column:

1. `edit_rows_columns`: insert a column at H. Last Year to Date moves to I.
2. `get_layout` to read the new addresses.
3. Totals for every row that has an amount:

```json
add_totals { "totals": [
  { "cell": "H11", "source": "G11" },
  { "cell": "H12", "source": "G12" }
] }
```

4. Repeat for Last Year to Date: insert a column at J, `get_layout`, total J
   from I.

Repair the variance. It still says `=G11-I11`, which now compares only the
first month of each year. `get_layout` warns about a plain formula that points
into an expanding group. With `set_cells` set it to the two total columns:
`=H11-J11`, on every row.

What a run shows, with a period a few months into the year: one column per month, a
total column after each block, and a variance that equals total minus total.

## 7. Collapsible detail

Goal: the monthly columns can be folded away, leaving the totals.

```json
edit_outline { "changes": [
  { "target": "G:G", "action": "group", "collapsed": true },
  { "target": "I:I", "action": "group", "collapsed": true }
] }
```

- Group the expanding template columns (G and I), not the total columns H and
  J. Each total column stays visible and holds the button for its months.
- `collapsed: true` makes the report open with the months folded. Leave it out
  to open with the months showing.
- This hides columns; it does not change what is fetched.

What a run shows: the two total columns and the variance, with a + above each
total column that unfolds its months.

## 8. Period headings

Two different things are both called Period:

| What | Field | Shows |
| --- | --- | --- |
| Period dimension | `<period>` | The period of that column's filter. In column E it is last year's. |
| Period parameter | `parameter:Period` | The period chosen when running. |

```json
place_fields { "items": [
  { "cell": "D8", "field": "<period>", "group": "column" },
  { "cell": "E8", "field": "<period>", "group": "column" },
  { "cell": "C4", "field": "parameter:Period" }
], "onOccupied": "replace" }
```

To put label and value in one cell, place the parameter first, read its
`formula` from the result, then wrap it:

```json
set_cells { "cells": [
  { "cell": "B4", "formula": "=\"Period: \"&OSRPar(\"Period\")" }
] }
```

Use the expression exactly as `place_fields` returned it, without its leading
`=`.
