# Example: a template with lines to type

A payroll budget: one line per employee with a yearly salary, a department
and a comment. The template cannot list the lines beforehand, because the
person adds them: a new hire has no figures and may not be in the ledger. So
the keys are typed beside the figure, and each input cell reads them from its
own row.

The same steps build any list people fill in line by line: planned
investments, new customers, prices per product.

Every call also takes `report` (from `get_report`) and `sheet`. They are left
out of the examples. [budgets.md](../budgets.md) has the rules behind each
step.

## Example layout

Addresses are illustrative. Use the real sheet's addresses.

| Rows | Content | Columns | Content |
| --- | --- | --- | --- |
| 4, 5 | Chosen budget, chosen period | D | Employee number |
| 8 | Column headings | E | Employee name |
| 10 | Lines already stored | F | Department |
| 12 | Heading "New lines" | G | Yearly salary: the input cell |
| 14 to 33 | Twenty empty lines to type | H | Change in percent |
| 35 | Total | I | Comment |
| | | K | Salary after the change: a formula |

Placeholders: `<line table>` is the storage dimension; `<amount>`, `<rate>`
and `<text>` are its value field and two of its other fields; `<employee>`,
`<employeeName>`, `<department>`, `<period>`, `<scenario>`, `<account>` and
`<type>` are dimension fields. All are ids from `find_fields` and from
`ownFields` in `edit_storage`.

## 0. Find what a line is made of

```json
edit_storage { }
```

`ownFields` of the storage dimension lists its value fields and its free
fields: further amounts, texts, from and to periods. Ask the user what a line
holds, and which of it identifies the line. Here the employee, the department,
the period, the budget and a fixed account identify it; the rate and the
comment are stored with it.

## 1. Parameters, one of them hidden

```json
edit_parameters { "action": "create", "name": "Budget", "field": "<scenario>",
  "allowEmpty": false, "multiSelect": false }
edit_parameters { "action": "create", "name": "Budget period", "field": "<period>",
  "prompt": "First period of the budget year", "allowEmpty": false, "multiSelect": false }
edit_parameters { "action": "create", "name": "Type", "field": "<type>",
  "default": "Payroll budget", "hidden": true }
```

A hidden parameter with a default is a fixed value that filters and storage
keys can share: every line of this template gets the same type, and the
person is never asked. Use it when the user wants the lines of this template
kept apart from other figures in the same table.

## 2. The lines already stored

An expanding row lists what was stored earlier, so the person can change it.

```json
place_fields { "items": [
  { "cell": "D10", "field": "<employee>", "group": "row", "parameter": false },
  { "cell": "E10", "field": "<employeeName>", "group": "row", "parameter": false },
  { "cell": "F10", "field": "<department>", "group": "row", "parameter": false },
  { "cell": "G10", "field": "<amount>" },
  { "cell": "H10", "field": "<rate>" },
  { "cell": "I10", "field": "<text>" }
] }
edit_filters { "operations": [
  { "op": "add", "field": "<scenario>", "value": { "parameter": "Budget" } },
  { "op": "add", "field": "<period>", "value": { "parameter": "Budget period" } },
  { "op": "add", "target": "10:10", "field": "<type>", "value": { "parameter": "Type" } }
] }
edit_storage { "action": "set", "cells": ["G10"],
  "dimension": "<line table>", "valueField": "<amount>",
  "keys": [
    { "field": "<employee>" },
    { "field": "<department>" },
    { "field": "<scenario>", "from": { "parameter": "Budget" } },
    { "field": "<period>", "from": { "parameter": "Budget period" } },
    { "field": "<type>", "from": { "parameter": "Type" } },
    { "field": "<account>", "from": { "constant": "9999" } }
  ],
  "values": [
    { "field": "<rate>", "from": { "cell": "H:H" } },
    { "field": "<text>", "from": { "cell": "I:I" } }
  ],
  "ignoreDefault": true }
```

- The employee and the department come from the row group. Leave
  `showBlankRecords` off: this row lists stored lines only.
- The rate and the comment are `values`: stored with the line, read from the
  cells beside the figure on the same generated row.
- The constant is the account every line is stored on. Ask the user for it.

## 3. Empty lines for new entries

Rows 14 to 33 hold no fields. One call gives all twenty input cells storage;
`D:D`, `F:F`, `H:H` and `I:I` make each cell read its own row.

```json
edit_storage { "action": "set", "cells": ["G14:G33"],
  "dimension": "<line table>", "valueField": "<amount>",
  "keys": [
    { "field": "<employee>", "from": { "cell": "D:D" } },
    { "field": "<department>", "from": { "cell": "F:F" } },
    { "field": "<scenario>", "from": { "parameter": "Budget" } },
    { "field": "<period>", "from": { "parameter": "Budget period" } },
    { "field": "<type>", "from": { "parameter": "Type" } },
    { "field": "<account>", "from": { "constant": "9999" } }
  ],
  "values": [
    { "field": "<rate>", "from": { "cell": "H:H" } },
    { "field": "<text>", "from": { "cell": "I:I" } }
  ],
  "storeAlways": false, "ignoreDefault": true }
```

- A cell with no query starts with `storeAlways` on. Turn it off here: only
  the lines the person typed are stored.
- The result shows each cell's mapping: `$D14` for G14, `$D15` for G15.
- Rows that hold no fields do not repeat. Give the person enough of them, and
  say how many there are.

## 4. Open the cells beside the figure

The input cells open by themselves. The cells they read (D, F, H, I) hold no
formula, so the Portal opens them too. Unlock them on the template as well,
so they are open wherever the option `protectInput` leaves the choice to the
template:

```json
format_cells { "formats": [
  { "target": "D14:F33", "locked": false, "fill": "accent" },
  { "target": "G14:I33", "locked": false, "fill": "accent" } ] }
```

A template with typed lines is filled in in the Portal. In a run inside Excel
only the input cells in column G are open while `protectInput` is on.

## 5. Formulas and input help

```json
set_cells { "cells": [
  { "cell": "K14", "formula": "=IF(ISBLANK(G14),\"\",G14*(1+H14/100))" },
  { "cell": "G35", "formula": "=SUM(G14:G33)" } ] }
edit_range { "action": "fillDown", "range": "K14:K33" }
add_totals { "totals": [ { "cell": "G11", "source": "G10" } ] }
edit_validations { "changes": [
  { "ranges": ["D14:D33"], "promptTitle": "Employee", "prompt": "The employee number" },
  { "ranges": ["F14:F33"], "promptTitle": "Department", "prompt": "The department number" },
  { "ranges": ["G14:G33"], "type": "decimal", "operator": "greaterThanOrEqual", "value": 0,
    "promptTitle": "Yearly salary", "prompt": "Amount for the whole year",
    "errorStyle": "warning", "error": "A salary is normally positive" },
  { "ranges": ["H14:H33"], "type": "decimal", "operator": "between", "value": -100, "secondValue": 100,
    "promptTitle": "Change", "prompt": "Percent, for example 3.5" } ] }
```

- Rows 14 to 33 do not expand, so a plain `SUM` over them is right. The
  stored lines in row 10 do expand: their total is `add_totals`.
- A formula cell can have storage too: it stores what the formula shows.
  To store the salary after the change instead of the typed one, put the
  storage on K14:K33 and read the typed salary as a value.
- An input message is the place to say what a key looks like. A note
  (`edit_notes`) fits a heading, not an input cell.

A second sheet that lists the employees of the ledger helps the person find
the numbers: an ordinary report sheet with the employee and the name in an
expanding row. Link to it from the heading with `edit_hyperlinks`.

## 6. A text or a code per row

Some templates store no amount at all: a customer number per company, a
product group per product. The rows come from the model, and the input cell
holds the attribute it stores.

```json
edit_storage { }
place_fields { "items": [
  { "cell": "B6", "field": "<company>", "group": "row", "parameter": false },
  { "cell": "C6", "field": "<companyName>", "group": "row", "parameter": false },
  { "cell": "G6", "field": "<customerNumber>" }
] }
edit_group { "changes": [ { "action": "update", "span": "6:6", "showBlankRecords": true } ] }
edit_storage { "action": "set", "cells": ["G6"],
  "dimension": "<extension table>", "valueField": "<stored customer number>",
  "keys": [ { "field": "<company>" } ],
  "ignoreDefault": true }
```

- `storageDimensions` shows which extension table takes the text and what
  its value fields are called. The cell shows the attribute that reads the
  same text back.
- One key, inherited from the row group: one stored text per company.
- For a sheet of the rows that still lack a value, filter the row group on
  the attribute: `"value": "NULL"`.
- List the fields of both tables in one group. Two groups on exactly the
  same rows cannot be made from the tools.

## 7. A quantity stored as an amount

A sales budget is typed in pieces and stored as money. Two ways, depending
on what the storage dimension has:

The dimension stores the quantity and takes a price with it:

```json
edit_storage { "action": "set", "cells": ["I15"],
  "dimension": "<storage dimension>", "valueField": "<quantity>",
  "keys": [
    { "field": "<product>" }, { "field": "<period>" },
    { "field": "<scenario>", "from": { "parameter": "Scenario" } },
    { "field": "<price>", "from": { "inherited": "<product price>" } }
  ] }
```

`{ "inherited": "<product price>" }` takes the price the product has in its
row group and stores it in another field of the line.

The dimension stores only an amount:

```json
edit_storage { "action": "set", "cells": ["I15"],
  "dimension": "<storage dimension>", "valueField": "<quantity>",
  "keys": [
    { "field": "<product>" }, { "field": "<period>" },
    { "field": "<scenario>", "from": { "parameter": "Scenario" } },
    { "field": "<amount>", "from": { "factor": "G:G" } }
  ] }
```

`factor` stores the typed quantity multiplied by the price in column G of
the same row. Ask the user which price applies when the model has several.

## 8. Hand over

Run once to check, then tell the user:

- Column G takes the figures. Rows 14 to 33 are for new lines: the employee
  number and the department are typed beside the salary.
- A line is stored when its salary is typed. A new line appears among the
  stored lines the next time the template is run.
- Figures are typed and stored in the run output, in the Portal. No tool
  here types or stores them.
