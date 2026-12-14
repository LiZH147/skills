---
name: environment-variable-hygiene
description: Safely inspect, set, and restore environment variables across platforms. Use for Codex, Claude Code, Pi, IDEs, build and test tools, project scripts, and diagnosing variables that affect other processes.
---

# Environment variable hygiene

Use this skill whenever a task reads or changes environment variables. This includes AI coding agents such as Codex, Claude Code, and Pi, IDEs, terminals, plugins, hooks, project launch scripts, build and test configuration, and diagnosing why one tool affects another program.

## Choose the right scope

Prefer a command or process scope for temporary settings. Child processes usually inherit the environment of the process that launches them, so a setting around a build or test command can affect that command and its children without changing unrelated applications.

- Use command or process scope for one-off runs, debugging, builds, and tests.
- Use user scope only when the requested behavior should persist for the current account.
- Use machine scope only when the requested behavior must apply to all users.

Before changing a variable, read its current value in the relevant scopes. Preserve unrelated values, especially when editing `PATH`. Avoid overwriting existing content blindly. For temporary changes, save the original value and restore it on success, failure, or interruption.

Do not store temporary test settings in persistent user or machine configuration. Do not use persistent commands for one-off values. When persistent configuration is explicitly requested, explain its scope, limit the change to the named variable, and retain a way to restore the previous value.

## Isolate build and test environments

In a POSIX shell, put a temporary variable before the command. It is passed to that command and its child processes:

```sh
TOOL_SETTING='temporary value' python -m pytest
```

In PowerShell, `$env:NAME` changes the current PowerShell process environment. Put the command inside `try` and restore the original value in `finally`:

```powershell
$oldValue = [Environment]::GetEnvironmentVariable('TOOL_SETTING', 'Process')

try {
    $env:TOOL_SETTING = 'temporary value'

    # Run the actual build, test, or launch command here.
    # Child processes inherit TOOL_SETTING.
}
finally {
    if ($null -eq $oldValue) {
        Remove-Item Env:TOOL_SETTING -ErrorAction SilentlyContinue
    } else {
        $env:TOOL_SETTING = $oldValue
    }
}
```

In `cmd.exe`, use `set NAME=value` in the command session that launches the target command. Avoid commands that persist a value when a process-local setting is sufficient.

For build tools, AI coding agents, or commands launched by an IDE, set variables in the process that actually launches the command. Apply the same scope rules to Codex, Claude Code, Pi, plugins, hooks, and IDE terminals. Do not assume how a particular tool manages its environment. When using a tool's project-level or per-command environment settings, verify their scope. Give concurrent projects or tests separate data directories when they write mutable state. Keep debug arguments limited to the commands that need them.

## Use portable paths

Do not put a specific computer's user name, drive letter, project path, or application install location in a reusable skill, script, or command template. Construct paths according to their purpose:

- Derive project files from the project root or the script's own location.
- Derive temporary files from the system temporary directory, such as PowerShell's `$env:TEMP` or POSIX `mktemp -d`.
- Use operating-system-provided variables or standard APIs for user data directories.
- Join path components with the language's path utilities, such as PowerShell's `Join-Path` or Python's `pathlib`.

Example:

```powershell
$testDataFolder = Join-Path $env:TEMP ('tool-test-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $testDataFolder -Force | Out-Null
```

If a specific computer path is needed in a diagnostic note, keep it out of reusable commands. Use variables or clear placeholders for values the user must supply.

## Diagnose unexpected effects

When a build, test, or application changes another program's behavior:

1. Read only relevant variables and inspect process, user, and machine scopes. Do not dump the full environment into logs because it may contain tokens or other secrets.
2. Check the affected application's launch arguments and log timestamps, along with project scripts, `.env` files, and launcher, IDE, plugin, hook, or shell configuration.
3. Determine whether the variable controls a search path, runtime location, data directory, or arguments passed to child processes. Similar names can control different things.
4. Remove or change a value only after confirming that it is stale and related to the failure. Record its original value and a restore method. A path name or timing correlation alone does not prove which tool wrote it.
5. Fully restart the affected application and confirm that its new process has the intended value and the failure is resolved.

Changing a persistent setting does not update the environment block already held by a running terminal, desktop shell, or application. Launch the target from a clean environment or restart the process that continues to pass the old environment. Distinguish stored values from values inherited by existing processes.

Codex, Claude Code, Pi, and other agents or IDEs may inherit the launcher's environment and pass it to shells, hooks, or child processes. Trace the actual process chain and inspect the launcher, project configuration, hooks, and shell configuration. Do not assume an agent wrote a persistent variable just because the issue appeared after using it.

## WebView2 case

On Windows, `WEBVIEW2_USER_DATA_FOLDER` selects the root for WebView2 browser data such as cookies, local storage, and caches. A user-scoped value affects subsequently launched WebView2 applications and may make unrelated apps share a project test profile. For temporary tests, use a process-scoped value and construct a distinct folder for the test or application.

`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` passes browser arguments to WebView2 applications launched from that environment. Keep flags such as `--disable-gpu` or remote debugging options limited to the test process that needs them.

The WebView2 runtime installation is selected separately. Inspect the actual `msedgewebview2.exe` executable path and version to identify the runtime. Inspect its `--user-data-dir=` command-line value to identify the active data directory.

This skill came from a diagnosis where a user-scoped `WEBVIEW2_USER_DATA_FOLDER` pointed to a project test directory, and `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` added debugging arguments to WebView2 processes. Two desktop applications showed tiny windows, and one logged WebView2 creation failures. After removing the temporary user-scope settings and starting CC-Switch in a clean environment, it used its own data directory and a newer WebView2 runtime. The tool or action that originally wrote the settings was not confirmed.

After restarting a WebView2 application, check its data directory, runtime version, window size, and newest log entries. Back up an application profile before resetting it, and restore the backup if the reset does not help.

Exiting and restarting the Clash Verge frontend may also restart its managed proxy core and briefly interrupt connectivity. Verify the core and proxy status afterward. Do not terminate `verge-mihomo.exe` independently unless that is part of the authorized repair.

For the Chinese version, see [SKILL.zh-CN.md](SKILL.zh-CN.md).
