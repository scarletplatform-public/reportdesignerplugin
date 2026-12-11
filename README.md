# OSR Report Designer plugin

A plugin for Claude Code and Codex that builds, changes and checks a OneStop ReportDesigner report that is open in Excel. You describe the report ("income per account for this month against last year"); the agent places the fields, groups, filters and totals in Report Designer for you.

The integration has two parts.

- A **skill** that tells the agent how to turn a request into a report design.
- A **signed MCP server installed with Report Designer** with report and worksheet tools, addressed like Excel (`9:28`, `D:F`, `D12`). It can edit ranges, defined names, hyperlinks, pictures, conditional formats, input messages, cell notes and workbook settings, inspect clipped values and return an image of the worksheet. It also builds budget and forecast templates: reports whose input cells store what a person types. It does not save the report: you review it and save it in Excel.

## What you need

- Windows with Excel.
- The Claude desktop app, Claude Code or Codex.
- OneStop Report Designer with the MCP server, available through your OneStop Reporting Portal.
- A Portal login with Report Designer MCP access. The access is part of the Report Designer preview and must be switched on for you: ask OneStop Reporting. Without it, Report Designer refuses the agent's requests and the agent says MCP access is required.

The plugin holds no credentials. Every query runs under your own Portal login in Report Designer.

### Report Designer versions

The tools an agent can use depend on the Report Designer version you have installed. Update Report Designer through the Portal when you need a newer feature.

Each plugin version names the oldest Report Designer it works with. With an older one installed, the agent tells you to update Report Designer and keeps to the tools your version has.

## Install

There are two things to install: Report Designer and the plugin.

### Report Designer

Save your work, close Excel and run the Report Designer setup offered in the Portal. The installer registers the MCP executable for Claude and Codex and asks for administrator rights. Opening the plugin in either client launches the installed server in the background.

### The plugin

In the Claude desktop app (Code tab) or in a terminal:

```
claude plugin marketplace add scarletplatform-public/reportdesignerplugin
claude plugin install osr-report-designer@onestop-reporting
```

The first line is needed once per machine; it tells Claude where the plugin lives. Then start a new session.

The plugin drives Excel on your own computer, so it works in Claude Code (the Code tab, the terminal) and in a Cowork session that runs on your computer. In a plain chat its tools are not there.

### Codex

In the Codex app or in a terminal:

```
codex plugin marketplace add scarletplatform-public/reportdesignerplugin
codex plugin add osr-report-designer@onestop-reporting
```

The same applies: the first line once per machine, then start a new session.

## Update

| Client | Commands |
| --- | --- |
| Claude | `claude plugin marketplace update onestop-reporting`, then `claude plugin update osr-report-designer@onestop-reporting` |
| Codex | `codex plugin marketplace upgrade onestop-reporting`, then `codex plugin add osr-report-designer@onestop-reporting` |

The Portal distributes updates to Report Designer and its MCP server. Restart your AI session after updating so it launches the new server. Update the plugin with the commands above to receive new skill instructions.

## Use

1. Open the report from the Portal (Edit) so Report Designer is connected.
2. Keep the report window active in Excel while the agent works. If another workbook is active, the agent asks you to select the report again.
3. Ask for the report or the change in a Claude Code or Codex session.
4. Review the result and save it in Excel yourself. The agent cannot save. Saving a Portal-linked report uploads a draft.

## When something goes wrong

- The report tools are missing: install or update Report Designer from the Portal, then close and reopen Claude Code or Codex.
- The agent says Report Designer is older than the plugin needs: update Report Designer from the Portal, then close and reopen Claude Code or Codex.

The server writes no log files on your computer.

## Telemetry

OneStop Reporting receives session and tool events in Application Insights. A session event includes the server, .NET and Windows versions, the client family (Claude, Codex or other), and a recognized client’s dotted numeric version when available. Tool events include the tool name, success or failure, elapsed time and result size. A random session ID groups calls from the same session.

Known failures send a fixed code and description, for example `BRIDGE_TIMEOUT` and “Excel did not answer before the timeout.” Other failures send `OTHER`. Tool arguments, results, workbook names, file paths and original error text stay out of telemetry. Events are sent in the background.

The Portal decides where telemetry goes: Report Designer gets the destination from the Portal when you sign in. Only the production Portal names one. Nothing is sent when you work against a QA or staging Portal.

To turn telemetry off, open **Options > Application** in Report Designer and clear **Send diagnostics from the Report Designer MCP server**. The choice is kept per Windows user. Setting `OSR_MCP_TELEMETRY=off` in the environment of Claude Code or Codex turns it off as well.

## What the plugin runs

The plugin holds a skill and the setting that starts the server. It holds no executable and no script of its own, so a policy that blocks unsigned PowerShell scripts does not stop it.

1. Claude Code or Codex starts the MCP server that Report Designer setup installed on your computer. Setup puts its folder on the Windows `PATH`, so no script runs to find it.
2. The server uses the open Excel session to carry out requests. If the server reports a timeout on a write, check the report before retrying.

Restart Claude Code or Codex after installing or updating Report Designer: a program sees a changed `PATH` only when it starts.

The plugin tells the server the oldest Report Designer it works with. An older server tells the agent so when the session starts, and the agent asks you to update Report Designer. When the server is not installed, its tools are missing and the agent asks you to install Report Designer.
