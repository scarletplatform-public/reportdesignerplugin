# Example: aged receivables, a KPI sheet and chart data

A detail list under a heading row, date buckets, two levels of totals, and how
to feed KPIs and charts. The same steps apply to any master-detail list
(orders per customer, lines per invoice) and any ageing or date-range split.

Every call also takes `report` and `sheet`.

Run the report only when the user asks, or once to check the finished report
(see "When to run" in SKILL.md). The "What a run shows" lines describe the expected
output; they are not a step to carry out.

## Example layout

| Rows | Content | Columns | Content |
| --- | --- | --- | --- |
| 12 | Column headings | B | Customer (row 14), invoice date (row 15) |
| 14 | Customer and its subtotals | C, D, E | Due date, invoice number, reference |
| 15 | One invoice | F, G, H | Overdue, due in 1-30 days, due later |
| 16 | Blank row between customers | I | Total F + G + H |
| 18 | Grand total | | |

Placeholders: `<customer>`, `<invoiceDate>`, `<dueDate>`, `<invoiceNo>`,
`<reference>`, `<amountDue>`, `<status>`, `<entityName>`.

## 1. Invoices under each customer

Goal: one row per customer, with that customer's invoices listed underneath.

```json
place_fields { "items": [
  { "cell": "B14", "field": "<customer>", "group": "row" },
  { "cell": "B15", "field": "<invoiceDate>", "group": "row" },
  { "cell": "C15", "field": "<dueDate>", "group": "row" },
  { "cell": "D15", "field": "<invoiceNo>", "group": "row" },
  { "cell": "E15", "field": "<reference>", "group": "row" },
  { "cell": "F15", "field": "<amountDue>" }
] }
edit_group { "action": "update", "span": "14:14", "newSpan": "14:15" }
```

- `encloses` lists `15:15`. Customer is the outer group, invoices repeat inside
  each customer.
- Fields on nearby rows are not linked until one group covers the other.

What a run shows: each customer's invoices are listed under that customer.

## 2. Status filter and ageing buckets

**a. Sheet filter.** Only open invoices, on the whole sheet.

Which status means "open" depends on the accounting system. Look it up and ask.

```json
find_values { "field": "<status>" }
edit_filters { "operations": [
  { "op": "add", "field": "<status>", "value": "'AUTHORIZED'" }
] }
```

**b. The as-of date parameter.** The due date is a light dimension, so no
parameter is created automatically. Create it:

```json
edit_parameters { "action": "create", "name": "Due Date",
  "field": "<dueDate>", "type": "DatePicker", "prompt": "As of date" }
```

Use the name in the result. Date expressions must spell it exactly, spaces
included.

**c. Three bucket columns.** Each is a consolidated column group with its own
filter on the due date.

T is the chosen date. The buckets must not overlap or leave a gap:

| Column | Meaning | Filter on due date |
| --- | --- | --- |
| F | Overdue, including due on T | `<= T` |
| G | Due in 1 to 30 days | `<= T+30` and `> T` |
| H | Due later | `> T+30` |

```json
place_fields { "items": [
  { "cell": "F12", "field": "<dueDate>", "group": "column", "parameter": false },
  { "cell": "G12", "field": "<dueDate>", "group": "column", "parameter": false },
  { "cell": "H12", "field": "<dueDate>", "group": "column", "parameter": false },
  { "cell": "G15", "field": "<amountDue>" },
  { "cell": "H15", "field": "<amountDue>" }
], "onOccupied": "replace" }

edit_filters { "operations": [
  { "op": "add", "target": "F:F", "field": "<dueDate>", "operator": "lessThanOrEqual",
    "value": { "parameter": "Due Date" } },
  { "op": "add", "target": "G:G", "field": "<dueDate>", "operator": "lessThanOrEqual",
    "value": { "expression": "'{@Due Date.AddDays(30).SqlDate}'" } },
  { "op": "add", "target": "G:G", "field": "<dueDate>", "operator": "greaterThan", "combine": "and",
    "value": { "parameter": "Due Date" } },
  { "op": "add", "target": "H:H", "field": "<dueDate>", "operator": "greaterThan",
    "value": { "expression": "'{@Due Date.AddDays(30).SqlDate}'" } }
] }
```

Each bucket is one amount for the whole interval, so the columns must not
expand. Then replace the date queries in the headings with labels; the groups
stay because they have filters.

```json
edit_group { "changes": [
  { "action": "update", "span": "F:F", "expanding": false },
  { "action": "update", "span": "G:G", "expanding": false },
  { "action": "update", "span": "H:H", "expanding": false }
] }
set_cells { "cells": [
  { "cell": "F12", "formula": "Overdue" },
  { "cell": "G12", "formula": "Due in 1-30 days" },
  { "cell": "H12", "formula": "Due in +30 days" }
] }
```

Date expression rules:

- Single quotes around the whole expression, braces inside, `@` before the
  parameter name.
- `AddDays(30)` moves the date; change the number for other intervals.
- Use `and` when both bounds must hold. `or` would select everything.

**d. A fourth bucket later.** Copy a bucket column, then change its filters.

```json
copy_layout { "from": "G:G", "to": "I" }
```

The destination column must be empty. Then update the copied filters with the
ids in `filtersToReview`.

What a run shows, with a date: invoices due on T, T+1, T+30 and T+31 each land in
exactly one bucket.

## 3. Subtotals, totals and the total column

There are two levels. A subtotal per customer sums the invoice cell. The grand
total sums the customer subtotal.

```json
add_totals { "totals": [
  { "cell": "F14", "source": "F15" },
  { "cell": "G14", "source": "G15" },
  { "cell": "H14", "source": "H15" },
  { "cell": "F18", "source": "F14" },
  { "cell": "G18", "source": "G14" },
  { "cell": "H18", "source": "H14" }
] }
```

`follows[].level` says which one you got: "subtotal per outer value" for row
14, "total over the whole expansion" for row 18.

The total across the three buckets is plain Excel, because the bucket columns
do not expand: `=F14+G14+H14` in I14, and the same on rows 15 and 18.

What a run shows: a customer's subtotal equals its invoices; the grand total equals
the subtotals; the Total column equals the three buckets.

## 4. A gap between customers and collapsible invoices

1. `edit_rows_columns`: insert a row after 15.
2. `get_layout`: the grand total has moved down a row.
3. Include the blank row in the outer group, or it will not repeat:

```json
edit_group { "action": "update", "span": "14:15", "newSpan": "14:16" }
```

4. Make the invoice row collapsible, with the button on the customer row
   above it:

```json
edit_outline { "summaryRows": "above", "changes": [
  { "target": "15:15", "action": "group", "collapsed": true }
] }
```

## 5. Headings: the chosen date and the company

Both are single values, so neither gets a group.

```json
place_fields { "items": [
  { "cell": "C5", "field": "parameter:Due Date" },
  { "cell": "B3", "field": "<entityName>", "group": "none" }
], "onOccupied": "replace" }
```

`group: "none"` is for a single value in a heading. Do not type the company
name as text.

## 6. A KPI sheet

A package is several report sheets in one workbook.

- **Start a blank sheet:** `edit_sheets { "action": "add", "name": "KPI" }`.
- **Copy a sheet inside the same report:** `copy_layout` with `from: "sheet"`,
  then `edit_sheets` with `action: "rename"` to name the copy.
- **Bring a sheet in from another report workbook:** not available through the
  tools. Ask the user to do it in Excel: sheet tab > OneStop Reporting >
  Copy, then Paste as new in the target workbook. Then `get_report` and
  `get_layout`.

**A period heading with its own filter.** Place the field with no group, then
filter that one cell.

```json
place_fields { "items": [
  { "cell": "C3", "field": "<periodStart>", "group": "none" }
] }
edit_filters { "target": "C3", "operations": [
  { "op": "add", "field": "<period>", "value": { "parameter": "Period" } }
] }
```

A single cell can carry its own filter. Without it the date has no period to
belong to.

**KPI values from another sheet.** Plain Excel formulas, written with
`set_cells`:

| Source cell | Formula on the KPI sheet |
| --- | --- |
| Fixed position | `=INDIRECT("Total!B7")` |
| Sheet name with a space | `=INDIRECT("'Total 1'!B7")` |
| Position moves when groups expand | Name the cell with `edit_names`, scope = its sheet, then `=INDIRECT("Total!YTDincome")` |

Percentage change is `(this - last) / last`, with the brackets.

## 7. Data for charts

Rules:

1. The chart's data must be on the same sheet as the chart.
2. The data may expand in one direction only. `edit_charts` refuses a cell
   that sits in an expanding row group and an expanding column group.
3. Leave the cell after the expanding group empty in every series and label
   row. `edit_charts` adds that cell to each range, which is what lets the
   chart grow with the expansion, and refuses when it holds something.
4. Helper rows may be hidden: `edit_charts` makes the chart plot hidden rows
   and columns.
5. Charts can look different in the Portal. Tell the user to upload and run it
   there; this cannot be checked from Excel.

Example: net profit per month, this year against last year.

```json
place_fields { "items": [
  { "cell": "B32", "field": "<account>", "group": "row", "parameter": false },
  { "cell": "R29", "field": "function:<YearToDate>" },
  { "cell": "T29", "field": "function:<LastYearToDate>" },
  { "cell": "R32", "field": "<amount>" },
  { "cell": "T32", "field": "<amount>" }
] }
edit_filters { "target": "32:32", "operations": [
  { "op": "add", "field": "<account>", "value": "130:499" }
] }
edit_group { "action": "update", "span": "32:32", "expanding": false }
set_cells { "cells": [
  { "cell": "B32", "formula": "Net Profit" },
  { "cell": "R32", "formula": "=OSRGet(\"<fact>\",\"<amount>\")*-1" },
  { "cell": "T32", "formula": "=OSRGet(\"<fact>\",\"<amount>\")*-1" }
] }
place_fields { "items": [
  { "cell": "R29", "field": "<period>", "group": "column" },
  { "cell": "T29", "field": "<period>", "group": "column" }
], "onOccupied": "replace" }
edit_group { "changes": [
  { "action": "update", "span": "R:R", "expanding": true },
  { "action": "update", "span": "T:T", "expanding": true }
] }
```

- The account row stays consolidated: one net-profit line. Only the columns
  expand.
- Writing "Net Profit" over the account query keeps the row group and its
  filter.
- Columns S and U are left empty for rule 3.

Then the chart. Pass the template cells; the tool makes the ranges `R29:S29`,
`R32:S32` and `T32:U32`:

```json
edit_charts { "changes": [
  { "action": "add", "type": "column", "title": "Net profit per month", "at": "B4:J20",
    "labels": "R29",
    "series": [ { "values": "R32", "name": "This year" },
                { "values": "T32", "name": "Last year" } ] } ] }
```

What a run shows: the chart shows one pair of columns per month.
