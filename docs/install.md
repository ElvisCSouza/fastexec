# Install, update and uninstall

[← Documentation](README.md)

## Supported apps

FastExec is a standard MCP server over stdio, so it is not tied to an app or a model. The installer finds these apps
and registers FastExec in each one (keeping your other settings and a backup):

| App | Where FastExec is registered |
|---|---|
| Claude Desktop (including its Code tab) | `claude_desktop_config.json` |
| Claude Code | `~/.claude.json` |
| Codex | `~/.codex/config.toml` |
| OpenCode | `~/.config/opencode/opencode.json` |
| Cursor | `~/.cursor/mcp.json` |
| VS Code (agent mode) | `mcp.json` in the user settings folder |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |
| Antigravity | `~/.gemini/antigravity/mcp_config.json` |
| Grok CLI | `~/.grok/config.toml` |

Any other MCP client works too: point it at `fastexec` (no arguments) as a stdio server. The model behind the app does
not matter: Claude, GPT, Gemini, DeepSeek, Qwen, Grok or a local model all get the same tools.

## Install

### Paste this prompt into Claude Desktop

On a brand-new Windows PC, the quickest way is to let Claude Desktop do it. Install
[Claude Desktop](https://claude.ai/download) and open it once. Then open a **new chat in the Code tab or any other
session that can run commands on your computer**, paste the prompt below and answer its questions. Claude shows you each
command and asks before it changes anything.

````text
You are helping me install FastExec on this brand-new Windows PC. FastExec is a free MCP server from
https://github.com/ElvisCSouza/fastexec. Work step by step. Before each step tell me in one sentence what you are
about to do. Ask me before anything that changes the computer. Never run anything as administrator, never download from
anywhere other than the releases page of that repository, and if anything looks different from what I describe here,
stop and ask me.

STEP 0 - What can you do here?
Check whether you have a tool that can run PowerShell commands on this computer (a terminal, shell or command tool).
If you do not, say so and give me these manual steps instead, then stop:
  1. Open https://github.com/ElvisCSouza/fastexec/releases/latest and download fastexec-setup-windows-amd64.exe and
     SHA256SUMS.
  2. In PowerShell run: (Get-FileHash .\fastexec-setup-windows-amd64.exe -Algorithm SHA256).Hash
     and check that it appears next to that file name in SHA256SUMS.
  3. Double-click the installer, press Install, wait for "FastExec is ready", then quit and reopen Claude Desktop.

STEP 1 - Look at the computer (read only).
Run: $PSVersionTable.PSVersion; [Environment]::OSVersion.Version;
     Test-Path "$env:LOCALAPPDATA\Programs\FastExec\fastexec.exe";
     Test-Path "$env:LOCALAPPDATA\Claude-Data"; Test-Path "$env:APPDATA\Claude"
Tell me what you found. If FastExec is already installed, tell me and ask whether to update it.

STEP 2 - Download and verify.
Show me this script and ask for my OK, then run it:

  $ErrorActionPreference = 'Stop'
  [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
  $base = 'https://github.com/ElvisCSouza/fastexec/releases/latest/download'
  $dir  = Join-Path $env:LOCALAPPDATA 'Programs\FastExec'
  $tmp  = Join-Path $env:TEMP 'fastexec-download'
  New-Item -ItemType Directory -Force $dir, $tmp | Out-Null
  Invoke-WebRequest "$base/fastexec-windows-amd64.exe" -OutFile "$tmp\fastexec.exe" -UseBasicParsing
  Invoke-WebRequest "$base/SHA256SUMS" -OutFile "$tmp\SHA256SUMS" -UseBasicParsing
  $line = Get-Content "$tmp\SHA256SUMS" | Where-Object { $_ -match 'fastexec-windows-amd64\.exe\s*$' } | Select-Object -First 1
  $want = ($line -split '\s+')[0]
  $got  = (Get-FileHash "$tmp\fastexec.exe" -Algorithm SHA256).Hash
  if ($got -ne $want) { throw "SHA256 mismatch: expected $want, got $got" }
  Copy-Item "$tmp\fastexec.exe" "$dir\fastexec.exe" -Force
  "Verified and copied to $dir\fastexec.exe"

If the download fails or the hash does not match, stop, show me the error and do not try another source. If antivirus
blocks the file, tell me; do not disable it.

STEP 3 - Preview.
Run: & "$env:LOCALAPPDATA\Programs\FastExec\fastexec.exe" setup --dry-run
Show me the output and explain in plain words which AI clients FastExec will be registered in. If it finds no client,
tell me (Claude Desktop must have been opened at least once) and stop.

STEP 4 - Register.
Ask for my OK, then run: & "$env:LOCALAPPDATA\Programs\FastExec\fastexec.exe" setup
It keeps my other settings and writes a backup named <file>.fastexec-backup next to each file it changes.

STEP 5 - Check.
Run: & "$env:LOCALAPPDATA\Programs\FastExec\fastexec.exe" doctor
and: & "$env:LOCALAPPDATA\Programs\FastExec\fastexec.exe" exec "echo FastExec works"
Explain every WARN or FAIL in plain words and fix what you safely can (ask first).

STEP 6 - Restart Claude Desktop.
Tell me to quit Claude Desktop completely (right-click its icon in the notification area and choose Quit; closing the
window is not enough) and open it again. Then tell me to start a new chat and ask: "Use the fastexec tool to run echo
hello". If it answers, we are done.

STEP 7 - Optional.
Offer, without doing it unless I say yes: (a) the savings icon: run
& "$env:LOCALAPPDATA\Programs\FastExec\fastexec.exe" tray ; (b) "FastExec-only mode" for Claude Code, which routes every
command and file operation through FastExec: run & "$env:LOCALAPPDATA\Programs\FastExec\fastexec.exe" setup --ui
and I will press Install in the window that opens.

Finish with a short summary of what was installed and where, and how I undo it (run the installer's Undo, or follow the
Uninstall section of docs/install.md in that repository).
````

### Install with the installer (about one minute)

Get the installer for your system from the [Releases](https://github.com/ElvisCSouza/fastexec/releases) page:

| System | File |
|---|---|
| Windows 10/11 (64-bit) | `fastexec-setup-windows-amd64.exe` |
| Linux x86-64 / ARM64 | `fastexec-setup-linux-amd64` / `fastexec-setup-linux-arm64` |
| macOS Intel / Apple silicon | `fastexec-setup-darwin-amd64` / `fastexec-setup-darwin-arm64` |

Check the download against `SHA256SUMS` from the same release:

```powershell
# Windows
(Get-FileHash .\fastexec-setup-windows-amd64.exe -Algorithm SHA256).Hash
```
```sh
# Linux / macOS
sha256sum fastexec-setup-linux-amd64
```

1. Run the installer. On Windows, double-click it. On Linux and macOS run it from a terminal
   (`chmod +x fastexec-setup-*` first).
2. A small window opens on your computer. It talks only to `127.0.0.1` and closes when you press **Close**.
3. Review the options and press **Install**. The window shows every step, a live log and a list of checks.
4. Wait for **"FastExec is ready"**. Then restart your AI clients so they load it.

You do not need administrator rights. Nothing is changed until you press **Install**.

#### What the installer does

| Step | Detail |
|---|---|
| Copies the program | To `%LOCALAPPDATA%\Programs\FastExec` (Windows) or `~/.local/bin` (Linux, macOS), or a folder you choose |
| Registers FastExec | As an MCP server named `fastexec` in every supported client it finds |
| Keeps your settings | Other servers and options in those files are left as they are. A backup named `<file>.fastexec-backup` is written before each change, and a file that is not valid JSON is never touched |
| Checks the result | Starts FastExec the way a client would and runs real requests (`initialize`, `tools/list`, a test command). "Ready" only appears when every required check is green |

You can run the installer again at any time: it only changes what is different. **Undo** removes FastExec from your
clients and restores the options it changed.

#### FastExec-only mode

With this option on (recommended), the installer adds the assistant's own shell and file tools to Claude Code's
deny list (`~/.claude/settings.json`): `Bash`, `PowerShell`, `Monitor`, `Read`, `Edit`, `Write`, `Glob`, `Grep`,
`NotebookEdit` and the terminal panel of Claude Desktop (`mcp__terminal`). Every command and file operation then goes
through FastExec, which means fewer tokens and fewer quoting, encoding and shell-confusion errors.

This applies to Claude Code and to the Code tab of Claude Desktop. Other assistants keep the tools they have. Turn the
option off, or press **Undo**, to allow the built-in tools again.

### Permissions and hooks of Claude Code

Rules written for the native tools do not reach FastExec. A `deny` for `Read(./.env)` or `Bash(git push:*)` in
`~/.claude/settings.json` stops the native `Read` and `Bash`, but not `read_file` and `exec`. FastExec has no rules of its own per
command or per file yet. If a project depends on such rules:

- put `mcp__fastexec__exec` (or another FastExec tool) under `ask` or `deny`: the rule applies to the whole tool;
- or write a `PreToolUse` hook with the matcher `mcp__fastexec__.*`, which receives each call and can refuse it. A hook with the
  matcher `Edit|Write` does not run for FastExec.

The tray icon starts with Windows. `fastexec setup --no-tray` leaves it out.



## Updates

FastExec keeps itself up to date. Once a day (and 10 minutes after it starts) it checks the latest release here. When
there is a newer one it downloads it, waits for a quiet moment (no command or background job running) and swaps the
file. Then it restarts its background process and the tray icon, which shows a short notice: reopen your AI apps to
use every new feature (they keep the version they started with until then).

A release is installed only when:
- `release.txt` carries a valid signature from the FastExec release key (the public half is built into FastExec), so a
  file replaced on GitHub, or by anyone else, is refused;
- the version is newer than yours (never a downgrade);
- the SHA-256 of the downloaded file matches `release.txt`, and the new file starts and reports that version.

The previous file stays next to the new one as `fastexec-old` (`fastexec-old.exe` on Windows); rename it back to undo.

```
fastexec update --check   # is there a newer version?
fastexec update           # install it now
```

`"auto_update"` in the config file: `"install"` (default), `"notify"` (the window shows that a new version exists;
you run `fastexec update`) or `"off"`. Copies you built yourself never update themselves.

## Uninstall

Press **Undo** in the installer, or remove the `fastexec` entry from each client's configuration (the
`.fastexec-backup` files keep the previous versions). Then stop the background process with `fastexec daemon stop`
and delete the program folder. To remove all data as well, delete `~/.fastexec`.

## Requirements

Windows 10/11, Linux or macOS, 64-bit (x86-64 or ARM64). On Windows, PowerShell 7 is used when present and Windows
PowerShell 5.1 otherwise. Edge or Chrome is used for the installer window when present; any other browser works too.


