# Setting up Report Designer

The report tools come from the MCP server that Report Designer setup installs. The AI app starts it by name from the Windows `PATH`. The plugin runs no check of its own: what the session shows tells which case applies.

- The `osr-report-designer` tools are missing: the AI app could not start the server. Report Designer is not installed, the installed one is from before setup added the server to the `PATH`, or the app was started before Report Designer was installed or updated. Ask the user to save their work, close Excel and install or update Report Designer from the OneStop Reporting Portal, then close and reopen the AI app. A repair or reinstall restores a missing executable.
- The server's instructions begin with "Report Designer … is older than this plugin needs": the sentence gives both versions. The server still works, but the skill describes tools or inputs it does not have. Ask the user to save their work, close Excel and update Report Designer from the OneStop Reporting Portal, then close and reopen the AI app. Until then use only the tools and inputs the installed server lists.
- The tools are there: ask the user to open the report with **Edit** in the Portal and call `get_report` to check the connected workbook.
- If the installed server lacks a feature needed for the request, direct the user to the Report Designer update in the Portal. The available tools and the capabilities returned by `get_report` reflect the user's installed version.
- `MCP_ACCESS_DENIED` from `get_report` means Report Designer refused the agent: the user is not signed in, or their Portal login has no Report Designer MCP access. The access is part of the Report Designer preview, and OneStop Reporting switches it on. Tell the user; installing or signing in again does not grant it.
- `REPORT_NOT_ACTIVE` means the report is open but another workbook is active. Ask the user to select the report window.

## When the setup fails with error 2755

**"Error 2755. Server returned unexpected error 3 attempting to install package
…\AppData\Roaming\OneStop Reporting\…\OSR_ReportDesigner_Setup.x64.msi"**, with
exit code 1602, means the setup's own copy of the MSI disappeared before
Windows Installer could open it. This happens on managed laptops. The
prerequisites (VC++ 2010, VSTO runtime) have usually installed by then. Do not
run the setup again. Unpack the MSI to a folder outside the user profile and
install it directly, using the path where the user saved the setup.

```powershell
Start-Process "<setup path>" -ArgumentList '/extract:"C:\osr-msi"' -Wait
Start-Process msiexec.exe -ArgumentList '/i "C:\osr-msi\OSR_ReportDesigner_Setup.x64.msi" /l*v "C:\osr-msi\install.log"' -Wait -PassThru
```

Use `OSR_ReportDesigner_Setup.msi` instead of the `.x64.msi` when Office is
32-bit: `(Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Office\ClickToRun\Configuration').Platform`
is `x86`. The MSI also asks for administrator rights; the user answers it.
Exit code 0 and `Installation completed successfully` in the log mean it
worked; otherwise search the log for `Return value 3` for the cause. Ask the
user to close and reopen the AI app, confirm that the report tools are there,
then tell the user they can delete `C:\osr-msi`. If the setup closed before you saw the error, look in the
Application event log (source `MsiInstaller`).
