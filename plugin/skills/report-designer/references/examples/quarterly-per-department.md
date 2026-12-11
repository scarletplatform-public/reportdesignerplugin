# Example: quarterly figures per department

Quarters next to last year's quarters, a block or a sheet per department, and
a Total sheet. The same steps apply to any coarser period (quarter, year) and
any dimension the report should repeat for.

Every call also takes `report` and `sheet`. The example uses Region as the
department; any dimension works the same way (Department, Project).

Run the report only when the user asks, or once to check the finished report
(see "When to run" in SKILL.md). The "What a run shows" lines describe the expected
output; they are not a step to carry out.

## Example layout

| Rows | Content | Columns | Content |
| --- | --- | --- | --- |
| 9 | Department heading | D, E | This year, last year |
| 12, 13 | Quarter heading, year heading | F | Variance D - E |
| 17, 18 | Income accounts, total | G, H | Year total, last year total |
| 19, 20 | Cost of sales, total | I | Variance G - H |
| 22 | Gross profit | | |
| 24, 25 | Operating expenses, total | | |
| 27, 28 | Net profit, blank row | | |

Placeholders: `<quarter>` and `<year>` are attributes under the period
dimension; `<region>` and `<regionName>` the department dimension and its name.

## 1. Starting point

Build the account sections, totals and profit rows as in
[profit-and-loss.md](profit-and-loss.md), steps 1, 3, 4 and 5, with the
amount in D and E only.

## 2. Quarters side by side with last year

Target: Q1 this year, Q1 last year, Q1 variance, then Q2 the same way.

**a. Two period columns.** One for this year, one for last year.

```json
place_fields { "items": [
  { "cell": "D12", "field": "function:<YearToDate>" },
  { "cell": "E12", "field": "function:<LastYearToDate>" }
], "onOccupied": "replace" }
```

**b. Group by quarter, not by month.**

A period is a month. A period column groups by period, so expanding it gives
months. To get quarters the group's field list must hold Quarter and not Period.

```json
place_fields { "items": [
  { "cell": "D12", "field": "<quarter>", "group": "column", "parameter": false },
  { "cell": "E12", "field": "<quarter>", "group": "column", "parameter": false }
], "onOccupied": "replace" }
edit_group { "changes": [
  { "action": "update", "span": "D:D", "expanding": true,
    "fields": [{ "field": "<quarter>", "sort": "ascending" }] },
  { "action": "update", "span": "E:E", "expanding": true,
    "fields": [{ "field": "<quarter>", "sort": "ascending" }] }
] }
```

`fields` is the whole list. Leaving Period out removes it.

What a run shows: you get this year's quarters, then last year's quarters. Right
data, wrong order.

**c. Put a Quarter group around both.** Place Quarter in the next free column,
which creates a group there, then stretch that group over the two year columns.

```json
place_fields { "items": [
  { "cell": "F12", "field": "<quarter>", "group": "column", "parameter": false }
] }
edit_group { "action": "update", "span": "F:F", "newSpan": "D:F" }
```

- The result's `encloses` lists `D:D` and `E:E`. Quarter is now the outer
  group; the two year columns repeat inside each quarter.
- The outer group has no period filter. Year to Date and Last Year to Date stay
  on D and E.
- A group is only kept when its span holds an OSR cell or it has a filter. That
  is why the field is placed in F first and the group stretched afterwards.

What a run shows: same-numbered quarters of the two years sit together.

**d. Headings.** The year above each column, and the quarter with a text
suffix.

```json
place_fields { "items": [
  { "cell": "D13", "field": "<year>", "group": "column", "parameter": false },
  { "cell": "E13", "field": "<year>", "group": "column", "parameter": false }
], "onOccupied": "replace" }
set_cells { "cells": [
  { "cell": "D12", "formula": "=OSRGet(\"<period table>\",\"<quarter>\")&\". Quarter\"" }
] }
```

Take the real `OSRGet(...)` from `get_layout` and append the text. Merge D12:F12
with `edit_range`, then `get_layout` and confirm the three groups still list
Quarter.

A quarter inside a year-to-date interval only holds the months up to the chosen
period. The last quarter can be partial.

## 3. Variance inside each quarter

`set_cells`: `=D17-E17` in F17 and the same on each amount row. F is inside the
outer Quarter group, so the variance repeats with every quarter.

## 4. Total columns for the year

Each total names the cell it sums. G takes this year's cell, H last year's:

```json
add_totals { "totals": [
  { "cell": "G17", "source": "D17" },
  { "cell": "H17", "source": "E17" },
  { "cell": "G18", "source": "D18" },
  { "cell": "H18", "source": "E18" }
] }
```

Do this for every amount row. G sums this year's cells across all quarters; H
sums last year's.

With `set_cells`:

- Year labels: `=D13` in G13 and `=E13` in H13. `get_layout` warns that a plain
  formula points into an expanding group. Here that is intended: every
  generated column of D shows the same year.
- Total variance: `=G17-H17` in I17, filled down. This is the year comparison,
  not the per-quarter one in F.

What a run shows: each total covers one year's cells in every quarter block and
not the variance columns.

## 5. One block per department on one sheet

Goal: the whole report block repeated once per department, each with its own
figures.

```json
place_fields { "items": [
  { "cell": "B9", "field": "<region>", "group": "row" }
] }
```

- `parametersCreated` shows whether a Region parameter was created. If the user
  should choose departments at run time and none was created, create one with
  `edit_parameters` and bind the group's filter to it with
  `edit_filters { "target": "9:9", ... "value": { "parameter": "Region" } }`.
- A dimension on its own row is only a list. It does not filter rows outside
  its group.

Stretch the group over everything that should repeat per department:

```json
edit_group { "action": "update", "span": "9:9", "newSpan": "9:28" }
```

- `encloses` lists the account groups. Region is now the outer group.
- Row 28 is blank on purpose: it becomes the gap between departments.

When a run is asked for, use two departments. One department is not a test: a
broken link looks correct with a single value.

```json
run_report { "parameters": { "Period": "201806", "Region": ["North", "South"] } }
```

What a run shows: each block's figures belong to its department.

## 6. One sheet per department

Move the department from a row group to the sheet filter, and let its parameter
create one sheet per value.

```json
edit_group { "action": "delete", "span": "9:28" }
edit_filters { "operations": [
  { "op": "add", "field": "<region>", "value": { "parameter": "Region" } }
] }
edit_parameters { "action": "update", "name": "Region",
  "prompt": "Department (* = all)",
  "sheetPerValue": true, "sheetNameField": "<regionName>" }
```

- No `target` on `edit_filters` means sheet scope.
- Deleting the group leaves the Region query in B9. That is fine now: on a
  sheet filtered to one department it shows that department.
- Sheet per value makes the parameter multi-select and not empty.

What a run shows, with two departments: `generatedSheets` names one sheet per
department, and each sheet's figures are that department's.

## 7. A Total sheet with the same selection

The Total sheet shows the same departments added together. It needs its own
parameter, because the first one makes a sheet per value.

**a. Copy the sheet** with its definitions.

```json
copy_layout { "sheet": "Department", "from": "sheet", "to": "Department" }
```

The result gives `newSheet`. Rename it to Total:

```json
edit_sheets { "action": "rename", "sheet": "<newSheet>", "name": "Total" }
```

The result has `sheets`, the sheet names as they are now.

**b. A second parameter that repeats the first**, without sheet per value.

```json
edit_parameters { "action": "create", "name": "Totals Sheet",
  "field": "<region>", "multiSelect": true, "mirror": "Region" }
```

`mirror` sets the default to `{@Region}` and hides the parameter. The user
picks departments once.

**c. Point the Total sheet at it.** The copy still filters on Region. Read the
sheet filter's id and change its value:

```json
get_layout { "sheet": "Total" }
edit_filters { "sheet": "Total", "operations": [
  { "op": "update", "id": "<sheet filter id>", "value": { "parameter": "Totals Sheet" } }
] }
```

**d. Fix the heading.** B9 on Total would show only the last selected
department. Replace the query with text:

```json
set_cells { "sheet": "Total", "cells": [{ "cell": "B9", "formula": "Total" }] }
```

What a run shows, with two departments: there is one Total sheet with both added
together, one sheet per department, and one department prompt.

Only the department sheet's parameter has sheet per value. If Total also
multiplies into sheets, its filter is still bound to Region.
