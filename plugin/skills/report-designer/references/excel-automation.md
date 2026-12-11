# Excel worksheet operations

Use `edit_conditional_formats` for data bars, icon sets, duplicates, formula rules and value comparisons. `edit_pictures` takes image data and a cell anchor. `edit_hyperlinks` supports a web address and a separate location. `edit_names` lists workbook or sheet names. `edit_sheets` with action `settings` controls sheet visibility, pane freezes, zoom, gridlines, filtering and print setup. `edit_validations` is Data > Data Validation: an input message shown while a cell is selected, and rules for what may be typed (whole or decimal numbers, a text length, a dropdown list, a formula). `edit_notes` adds, changes and removes cell notes. Call either with no `changes` to read what a sheet has. `format_cells` with `locked` and `hideFormula` sets cell protection, which matters in the protected run output of a budget template: see [budgets.md](budgets.md#what-the-person-can-type-in).

When someone says a number looks wrong, use `read_cells` for its value and formula, `inspect_report_display` for widths and clipped numbers, and `get_report_snapshot` for a picture of the active worksheet. A pending `run_report` can be resumed with the same `jobId`. Pass a sheet and range to read output from that run. Where the installed add-in supports it, `read_cells` with `includeSource: true` traces a generated range back to the template. Pass `view: "template"` and the original sheet name to inspect the source while the preview is open. Use `show: "appearance"` to read the displayed text and formatting, including for blanks and merged cells.

`read_cells` with `show: "appearance"` reports `"mixed"` for bold, italic or font color when the characters of one cell are formatted differently.

## Not in the tools

There is no general access to Excel's object model, and no tool saves, closes or opens a workbook or runs a macro. When the user wants a worksheet feature the tools above do not cover, tell them where to find it in Excel instead of looking for another way to reach it.
