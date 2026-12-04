# FastExec

FastExec gives AI assistants a fast, token-frugal way to run commands and work with files, on your computer and on
remote machines. It is an [MCP](https://modelcontextprotocol.io) server that works with Claude Desktop, Claude Code,
Cursor and Antigravity.

It is one self-contained program. No runtime to install, no account. Your commands, files and outputs never leave your
machine; only an anonymous daily usage summary does (counts and timings, [details](#usage-reports), easy to turn off).

- [What it is](#what-it-is)
- [How it works](#how-it-works)
- [Install](#install): [let Claude Desktop do it](#paste-this-prompt-into-claude-desktop), or [run the installer](#install-with-the-installer-about-one-minute)
- [See what it saves you](#see-what-fastexec-saves-you), [the benchmark](#does-it-really-save-tokens-the-benchmark)
- [Tools](#tools), [privacy](#privacy), [updates](#updates), [uninstall](#uninstall)
- For LLMs & coding agents: [llms.txt](llms.txt) · [llms-full.txt](llms-full.txt)

## What it is

An AI assistant that works on your computer needs hands: something that runs commands and reads and edits files.
The built-in tools were not designed with the model's context window in mind. They return everything a command prints,
let long commands hang until the client gives up, and make the model discover by trial and error that `cat` on a big
file is a bad idea, that `sleep` wastes time, or that a quoted string needs different escaping in PowerShell than in
cmd.exe. Every one of those mistakes costs tokens (money), time and, in long sessions, quality.

FastExec replaces those hands — and removes the need to stack separate shell, LSP, and code-graph MCP servers — with one static Go binary built around four ideas:

1. **Say less.** The model only sees what it needs: cleaned output, lossless **TOON** (`rows[N]{col1,col2}:`) for tabular data (`sql`, `docker_ps`, uniform JSON arrays in `exec`), slices (`ranges`, `pattern`, `symbol`, `query`) instead of whole files, and outlines or graph lookups instead of walls of code.
2. **Navigate semantically.** Built-in incremental per-repo code graph (`code_graph`, `code_outline`) plus optional real language servers (`gopls`, `csharp-ls`, `typescript-language-server`, `pyright`, `rust-analyzer`, `zls`) and instant post-edit diagnostics on `edit_file`/`write_file`.
3. **Fail less & keep caches warm.** Common shell workarounds are fixed on the spot or answered with ready-to-call hints; only 8 compact core tools (~6 KB schema) load up front and stay byte-for-byte deterministic for provider prompt caching.
4. **Never hang.** Calls always come back, with partial output if needed, and long work moves to background jobs.

## How it works

FastExec is a single static binary written in Go. The techniques below are the whole product.

**A resident local process.** Each AI client starts a tiny `fastexec` process that speaks MCP over stdio and forwards
calls to one long-lived local daemon (listening on `127.0.0.1` only). Calls do not pay for a new shell start-up, and the
code index and caches stay warm between calls and between clients.

**Output shaping.** Before the model reads anything, output is cleaned: ANSI colors and progress bars are stripped,
repeated lines are folded and JSON is compacted. Output above a soft cap (about 10 KB) is cut to its
head and tail, because errors and summaries are usually at the end. The full text is saved to a file, and the cut
message tells the model the exact cheap call to read the part it wants (`read_file` with a pattern or a line range).

**Command-aware compaction, never at the cost of an error.** Some outputs are rebuilt in a shorter form that loses
nothing: search and compiler/linter lists (`grep -rn`, `rg`, `git grep`, `findstr /s /n`, `ruff`, `mypy`, `gcc`...) are
grouped by file, or a line repeated in many files is printed once with all its places; a log (`journalctl`, `adb
logcat`, `docker`/`kubectl logs`, `tail`) shows each repeated message once with how many more times it came and when the
last one was; `git push`/`pull`/`fetch`/`clone` that worked drop the transfer progress and keep the refs and any link the
server sent; `dir` drops the volume header and the per-folder counts. A table of per-command filters removes routine
lines from installs and builds (pip, apt, npm, go get, docker pull/build, make, terraform, ping). These filters only act
on commands that succeeded, never remove a line that looks like an error or a warning, and never answer with nothing.
Whenever lines are left out (a filter, folded log lines, build/test compaction), the original output is saved to a
file (secrets masked, kept for 24 hours) and the answer ends with its path and the cheap call to search it, so the
evidence is still there when a test fails and the agent has to investigate. You can add your own (see [Your own output filters](#your-own-output-filters)). Several of these ideas come from
[rtk](https://github.com/rtk-ai/rtk) (Apache-2.0), reimplemented here.

**Time boxing & anti-polling.** `exec` returns after 45 seconds with whatever the command has printed so far, instead of being killed
by the client's own 60-second cutoff. Work that takes longer belongs to `job`, which keeps running in the background and
can be waited on (`wait_ms`), tailed and stopped — with automatic anti-polling wait when `status`/`tail` is called repeatedly on a running job.

**Auto-remediation and guards.** FastExec recognizes the usual bad habits and answers them directly:

- `cat`, `type`, and scripts that only read files are answered with `read_file`; `ls`/`dir` with a compact native listing;
- a redundant `cd <default folder> &&` is stripped; a fixed `sleep` is refused with a better plan (poll the port, the
  file or the job); a very broad search is capped and the model is told how to narrow it;
- a PowerShell line with escaped quotes goes straight to PowerShell instead of through cmd.exe, which would mangle it.

**Arguments are never silently dropped.** Before a tool runs, its arguments are checked against what the tool accepts:
common alternate spellings (`file_path`, `cmd`, `StartLine`...) are rewritten and reported, and anything unknown is
refused with the list of valid names, so the model never acts on a call that did not do what it asked.

**Code intelligence & context inlining.** `code_outline` lists the declarations of a file with line numbers, or
finds where a symbol is declared across a folder. `code_graph` answers "who calls this?" and "what does changing this
affect?" from an incremental index (Go through `go/ast`, other languages through line scanners). Reading a symbol,
`ranges`, or a short slice (<= 200 lines) automatically appends referenced sibling declarations (`inline_deps`) to avoid
multi-hop file reads. The first read of a large file can be answered with its outline; reading the same thing again and
again gets a hint (or a minimal diff when changed) instead of the same text.

**Language servers, with nothing to set up.** For C#, Go, TypeScript/JavaScript, Python, Shell, JSON, YAML, Rust and
Zig, FastExec drives the real language server: `code_graph` answers are type-exact, and every `edit_file` comes back
with the compiler's verdict (`✓ compiles`, or the error with its line) instead of a later build. The first time a
project needs a server that is not on the machine, FastExec installs the pinned version by itself, in the background,
into its own folder (no administrator, nothing on PATH); until it is ready, answers fall back to the name index and
say so. It only needs the language's own toolchain to be there already: Go for `gopls`, Node.js for the TypeScript,
Python, Shell, JSON and YAML servers, the .NET SDK for C#. See [Language servers](#language-servers).

**Safe, precise editing & in-turn verification.** `edit_file` replaces exact text, applies several edits all or nothing,
can replace a whole function by name using the syntax tree, and supports `verify="affected"|"test"|"build"` to run the
affected package's test/build in the same turn. It keeps line endings and the file's original encoding, strips leaked
FastExec metadata blocks before writing, and writes files atomically. `read_file` decodes Windows-1252 and UTF-16 text itself.

**Shorter answers, too.** Tool output is only half of the bill; the model's own replies are the other half. When
an AI client connects, FastExec hands it a short set of response rules (answer first, no filler, code, commands, paths
and errors kept exactly; full sentences for security warnings and irreversible steps). They are on by default; set
`"concise_output": false` in `~/.fastexec/config.json` to turn them off, or `"concise_level": "ultra"` for the
shortest form. Clients that ignore server instructions are unaffected.

**Ready-made prompts.** FastExec ships prompts your client lists next to its own commands (in Claude Code:
`/mcp__fastexec__<name>`): `commit` (terse Conventional Commit), `review` (one line per finding), `compress` (shrink a
CLAUDE.md or other memory file, keeping a backup), `investigate`, `patch`, `refactor`, `build`, `verify` (working
methods that keep an agent from guessing, over-editing or over-building) and `terse` (switch a conversation to short
answers).

**Tools that load on demand.** Only a small core is listed to the model. Specialized modules (file operations, session
notes, SQL, hosts, Docker) are loaded with `tool_manage` when needed, so their schemas are not paid for on every turn.

**Hints that teach.** When a cheaper call exists, the result carries one short line saying which one. Models follow
these, and the next call is better.

**Measured, locally.** Every call is recorded in a local SQLite database (tool, duration, sizes, outcome), and FastExec
also records how much each technique removed. [The savings window](#see-what-fastexec-saves-you) shows it.

## Install

### Paste this prompt into Claude Desktop

On a brand-new Windows PC, the quickest way is to let Claude Desktop do it. Install
[Claude Desktop](https://claude.ai/download) and open it once. Then open a **new chat in the Code tab or any other
session that can run commands on your computer**, paste the prompt below and answer its questions. Claude shows you each
command and asks before it changes anything.

````text
You are helping me install FastExec on this brand-new Windows PC. FastExec is a free, open MCP server from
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
Uninstall section of the README).
````

### Install with the installer (about one minute)

Get the installer for your system from the [Releases](../../releases) page:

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

## See what FastExec saves you

```
fastexec monitor      # opens the savings window
fastexec tray         # puts an icon in the notification area (Windows); click it to open the window
```

The window starts simple: how many tokens you saved, the percentage, the cost, the time and the failed calls avoided,
plus what FastExec is doing right now. Click anything to go deeper, only where you are curious:

- **Tokens** opens the "without FastExec" comparison for the same work and the list of causes (cleaner output, huge
  output cut, file slices, fewer retries...). Click a cause to see what it does and the recent calls it changed, with
  the size before and after.
- **Cost** shows how it is counted (input price, cache re-reads and bytes per token, measured on your sessions).
- **Time** and **Failures avoided** group what was saved; each group opens real examples.
- **Graph** tracks semantic adoption (`code_graph`, `code_outline`, and graph intercepts vs local `grep`), LSP vs index breakdown, missed opportunities, and a paginated collapsible list of every repository graph indexed on your machine — click one repo to expand its package topology and watch live agent calls pulse in place.
- **Now** is a live map: your AI apps, sessions, FastExec and the machines it reaches, with a pulse on every call, gauges for
  calls, tokens saved and response time per minute, and the latest calls. Click a machine or a call for its detail.

The window follows the language of your system (Portuguese or English) and switches with one click. Esc goes back.

How the numbers are counted:
- **Sizes are measured.** Items that depend on what the model would have done without FastExec are marked
  **estimate**; reading a slice of a file never counts for more than a plain read would have returned (25,000 tokens).
- **Tokens per byte are measured on your own sessions.** If you use Claude Code, FastExec reads its local session
  logs (`~/.claude/projects`) once a day and measures how many tokens the API billed per byte of tool output, and how
  many later calls re-read each result from the prompt cache. The cost shown uses both. Without those logs it uses
  2.4 bytes per token, the median measured on real sessions. `fastexec stats --calibrate` runs the measurement now.
  The logs are only read on your computer; nothing is copied or sent.

**Stored data.** The **Data** button at the bottom shows what is kept on your computer and lets you change it:
- the text of each call (command, error, notes, and its output: what the command printed and what the model
  received, compressed in `outputs.db`) is kept for 14 days by default (7, 14, 30 or 90), then erased;
- the numbers of each call (sizes, time, result, no text) are kept for 180 days, then folded into one summary per day;
- the daily summary is kept forever (a few hundred bytes a day), so "All time" stays right;
- **Keep the text** off stores only tool, machine and sizes (no command, no output), and erases the text already stored.

The cleanup runs every day at 03:00 (or soon after the computer wakes up if it was off). The live view only reads what
is already stored. The same settings live in the config file as `"retention_days"` and `"keep_command_text"`.

The icon's tooltip shows today's total, and its menu can start it with Windows. If the icon closes unexpectedly (or
the taskbar is not ready at sign-in), FastExec brings it back by itself unless you chose **Quit**. The window is served
only on `127.0.0.1` and reads the local statistics database; nothing leaves your computer.

## Does it really save tokens? The benchmark
We measured it instead of guessing. The same model gets the same tasks twice, once with only Claude Code's native tools
(Bash, Read, Glob, Grep, Edit, Write) and once with only FastExec, and we compare what the account is billed for
(input + output tokens, prompt cache off). The method, the task kinds and every raw result are in
[`benchmark/`](benchmark/).
**Latest round (build `core-f5d1719`, 68 tasks, 180 valid pairs):**
| | Native tools | FastExec |
|---|---|---|
| Tokens, geometric mean of the per-pair ratio | 1.00 | **0.725** (-27.5%, 95% CI -32.7% to -21.8%) |
| Same, only pairs where both arms got the answer right | 1.00 | **0.721** (-27.9%) |
| Correct answers | 169 of 199 (85%) | 173 of 199 (87%) |
| Fixed cost per turn (system prompt + tool schemas) | 4,884 tokens | 3,559 tokens |
| Median wall time per task | 6.95 s | 5.10 s |
| Peak memory (whole process tree) | 461 MB | 520 MB |
Where the saving comes from, by kind of task (ratio of tokens, lower is better):
| Task kind | Change |
|---|---|
| Code navigation with the code graph (who calls this?) | -61% |
| Data files (one-line JSON, big logs) | -57% |
| Reading and searching documentation | -39% |
| Terminal work (processes, git, logs) | -35% |
| Multi-file edits | -22% |
| C# | -11% |
| Large-output commands, and a software-engineering subset | -10%, -8% |
It is not a win everywhere. A few tasks cost more with FastExec than without it (for example one C# bug fix by
reading and verifying took about 2.8 times the tokens because the model ran many extra build and test steps), and the
gain is smallest on short tasks, where there is little to cut.
**Read the numbers with these limits in mind.** One model (DeepSeek V4.1 Flash, through Together AI), synthetic and
open-source fixtures, 2 to 5 repetitions per task, cache off. The confidence interval exists because the sample is
small. Other models, other repositories and real sessions will differ; the figure to trust is the one you measure on
your own work with `fastexec monitor`. This round measured build `core-f5d1719`; the release adds one later change
(compact `dotnet build` and `dotnet test` output, including localized messages), which the round did not measure. A smaller C# follow-up on later builds (only the FastExec arm re-run, against the
recorded native mean) is described in
[`benchmark/`](benchmark/README.md#c-follow-up-13-november-2026-build-core-6544137-and-later).

## Tools

The assistant sees **8 compact core tools (~6 KB total schema)**, plus 5 on-demand modules (`files`, `handoff`, `sql`, `hosts`, `docker`) callable via `tool_manage(action="call")` without mutating `tools/list` or invalidating prompt caches.

| Tool | What it does |
|---|---|
| `code_graph` | Callers, definitions and refactor impact from an incremental code graph (LSP-exact for Go/TS/C#, else by name) |
| `code_outline` | Declarations of a file, or where a symbol is declared across a folder |
| `read_file` | Read whole file or slice by `symbol` (AST), `ranges`, `pattern` (regex), or `query` (BM25); decodes Windows-1252 and UTF-16 |
| `edit_file` | Exact replacement, atomic multi-hunk `edits` batch, or AST `symbol` edit; keeps line endings and runs instant diagnostics |
| `write_file` | Create a file (refuses to overwrite a non-empty file unless asked) |
| `exec` | Run builds, tests, git writes, or remote ops (`command` or shell-free `argv`), with `cwd` and `input` |
| `job` | Background jobs that outlive the call: `start` (with `await`), `wait`, `status`, `list`, `tail`, `stop` |
| `tool_manage` | Search, enable/disable, or directly `call` extra modules (`files`, `handoff`, `sql`, `hosts`, `docker`) |

## Language servers

With a language server, `code_graph` answers come from the compiler (exact, including references the name index
cannot see, such as a type used as a base class or a generic argument) and each edit is checked right away. Without
one, FastExec still works and says so in its answer (`by name`).

**Automatic (default).** You do nothing. The first time FastExec works in a project whose server is missing, it
installs the pinned version below in the background, once, into `~/.fastexec/lsp/<server>`, and the next calls are
exact. A server it cannot install by itself is reported with the one command that fixes it (for example
`winget install GoLang.Go` when Go is missing). Turn this off with `"lsp_auto_install": false` in
`~/.fastexec/config.json` or `FASTEXEC_LSP_AUTO_INSTALL=0`.

| Language | Server (pinned) | Needs on the machine |
|---|---|---|
| Go | gopls v0.24.0 | Go |
| C# | csharp-ls 0.28.0 | .NET SDK 8 or later |
| TypeScript / JavaScript | typescript-language-server 6.0.3 + TypeScript 5.8.3 | Node.js |
| Python | pyright 1.1.414 (an existing pylsp also works) | Node.js |
| Shell | bash-language-server 5.6.0 | Node.js |
| JSON | vscode-json-language-server 4.10.0 | Node.js |
| YAML | yaml-language-server 1.17.0 | Node.js |
| Rust | rust-analyzer 2026-11-09 | nothing (release file, SHA-256 checked) |
| Zig | zls 0.17.0 (Windows) | nothing (release file, SHA-256 checked) |

A server you already have on PATH is used as it is. Every download comes from the origin shown (the Go module
proxy, npm, NuGet or the project's GitHub release) and is checked the way that origin checks it.

**By hand.**

```
fastexec lsp install                 # shows each server (version, size, origin, licence) and asks
fastexec lsp install --yes --lang go,ts,cs
fastexec lsp doctor                  # what is installed and what each project would use
fastexec lsp update                  # move installed servers to the pinned versions
fastexec lsp remove gopls
```

## Check your installation

```
fastexec doctor
```

It prints `OK`, `INFO`, `WARN` or `FAIL` for the program, the data folder, each client, and any remote host, with what
to do about each problem.

### What your AI apps load in every conversation

```
fastexec doctor context
```

Every AI app sends the tool list of each MCP server it has, plus the name and description of each skill and its
instruction files (`CLAUDE.md`, `AGENTS.md`), with every message, even when they are never used. This lists them per
app (Claude Desktop, Claude Code, OpenCode, Cursor, Antigravity) with the tokens each one costs and, from Claude Code's
own session logs, how many times each was used in the last 30 days (`--days N`). At the end it lists what was not used
and is still paid in every conversation. To measure a server it starts it for a few seconds, the way the app does, and
reads its tool list; servers reached by URL are listed but not contacted.

## Remote machines (optional)

By default FastExec works on the local machine only. To run commands on other machines (a server, a Raspberry Pi, a
VM, a router), you run a small daemon called `server-exec` on each of them and list them in FastExec's config.
A command then costs one round trip on the network (about 2-4 ms on a LAN) plus the time to start the process.

There is nothing to install on the machine you work from beyond FastExec itself.

### 1. Get `server-exec` for the remote machine

Download the file that matches the remote machine from the [latest release](../../releases/latest) and check it
against `SHA256SUMS`:

| File | For |
|---|---|
| `server-exec-linux-amd64` | Linux servers, VMs, WSL |
| `server-exec-linux-arm64` | Raspberry Pi 4/5, ARM64 routers (OpenWrt) |
| `server-exec-linux-armv7` | 32-bit ARM (older routers, TV boxes) |

Each is a single static file of a few hundred KB, with no dependencies. On Linux:

```sh
# on the remote machine
curl -LO https://github.com/ElvisCSouza/fastexec/releases/latest/download/server-exec-linux-amd64
curl -LO https://github.com/ElvisCSouza/fastexec/releases/latest/download/SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
sudo install -m 755 server-exec-linux-amd64 /usr/local/bin/server-exec
```

### 2. Create a token

On the machine you work from:

```
fastexec token
```

It prints a random 32-byte token. Save it on the remote machine in a file only the daemon's user can read:

```sh
# on the remote machine
mkdir -p ~/.config/server-exec
echo 'PASTE_THE_TOKEN_HERE' > ~/.config/server-exec/token
chmod 600 ~/.config/server-exec/token
```

### 3. Start the daemon

```sh
server-exec --token-file ~/.config/server-exec/token
```

It listens on TCP port 9142 on all interfaces. Options: `--port N`, `--bind ADDR` (for example a VPN or LAN
address, or `127.0.0.1`), `--token-file PATH`. The token is never accepted on the command line, so it does not show
up in the process list. Commands run as the user who started the daemon, with that user's permissions.

To keep it running across reboots on a systemd machine, create `/etc/systemd/system/server-exec.service`:

```ini
[Unit]
Description=FastExec remote daemon
After=network-online.target

[Service]
User=me
WorkingDirectory=/home/me
ExecStart=/usr/local/bin/server-exec --token-file /home/me/.config/server-exec/token
Restart=always

[Install]
WantedBy=multi-user.target
```

then `sudo systemctl daemon-reload && sudo systemctl enable --now server-exec`.

### 4. Add the host to FastExec

On the machine you work from, run `fastexec config init` (writes a sample to `~/.fastexec/config.json`) and edit it:

```json
{
  "default_host": "local",
  "hosts": {
    "server": { "addr": "192.0.2.10", "token": "PASTE_THE_TOKEN_HERE", "cwd": "/home/me/projects", "aliases": ["srv"] },
    "pi":     { "addr": "192.0.2.20:9142", "token": "PASTE_THE_TOKEN_HERE" },
    "work":   { "ssh": "work-vm", "hidden": true }
  }
}
```

| Key | Meaning |
|---|---|
| `addr` | `ip` or `ip:port` of a `server-exec` daemon (port 9142 if omitted). |
| `token` | The token the daemon requires. Use a different one per machine if you like. |
| `cwd` | Default working directory on that host. |
| `aliases` | Other names for the same host. |
| `ssh` | Alternative to `addr`: an alias from your `~/.ssh/config`. Needs no daemon, but is slower. |
| `hidden` | Keep the host out of the tool descriptions (saves tokens). It still works by name. |
| `default_host` | Host used when a call names none. |

Each host needs exactly one of `addr` or `ssh`. A host can also be reached without a config entry: `ssh:<alias>`,
an IP, or `ip:port`.

### 5. Check the connection

```
fastexec doctor
```

It reports each remote host: reachable or not, and whether the token was accepted. Then ask your assistant to run
something on it ("run `uname -a` on server"). Restart your AI client after editing the config.

| Message | Meaning |
|---|---|
| `... refused the token (wrong token)` | The token in the config differs from the daemon's. |
| `... requires a token: set 'token' for this host` | The daemon has a token, the config does not. |
| connection refused / timed out | The daemon is not running, the port is blocked by a firewall, or the address is wrong. |

### Security

**Anyone who can reach the port can run commands as the daemon's user.** Use at least one of: a token, `--bind` to a
private interface (loopback or VPN), or a firewall rule limited to your own machines. The daemon warns at start when
it runs without a token on a non-loopback address. Traffic is **not encrypted**: across untrusted networks, put it
inside a VPN (WireGuard, Tailscale) or an SSH tunnel.

## Your own output filters

Add filters for the tools you run in `~/.fastexec/config.json`, under `"output_filters"`. They are checked before the
built-in ones, and the first whose `match_command` matches the command is used:

```json
{
  "output_filters": [
    {
      "name": "my-deploy",
      "match_command": "^deploy\\.sh\\b",
      "strip_lines": ["^\\s*uploading ", "^\\s*\\d+% "],
      "on_empty": "deploy: ok"
    }
  ]
}
```

| Field | What it does |
|---|---|
| `match_command` | Regular expression matched against the command (a leading `cd ... &&` is ignored) |
| `strip_lines` | Lines matching any of these are removed |
| `keep_lines` | When given, only lines matching one of these are kept |
| `replace` | `[{"pattern": "...", "replacement": "..."}]`, applied to every line first |
| `max_lines` / `tail_lines` | Keep the first / last N lines (the rest is announced, not silently dropped) |
| `on_empty` | What to answer when nothing is left |

Whatever a filter says, it only runs when the command succeeded (exit code 0) and is not a pipeline, a line that looks
like an error or a warning is never removed, and an output is never turned into nothing without `on_empty`.
`FASTEXEC_NO_OUTPUT_FILTER=1` turns every filter off.

## Privacy

- FastExec makes no network connections on its own, with three exceptions you can turn off:
  - **Updates:** once a day it reads the latest release of this repository on GitHub (sending nothing about you). See
    [Updates](#updates). Set `"auto_update": "off"` to stop it.
  - **Language servers:** when a project needs a language server that is missing, it downloads the pinned server from
    that server's own origin (see [Language servers](#language-servers)). Set `"lsp_auto_install": false` to stop it.
  - **Usage reports:** once a day, an anonymous summary of how FastExec was used. See [Usage reports](#usage-reports).
- It records usage statistics (tool, duration, size of output, and how much each technique removed) in a local database
  inside its data folder. The detail stays there. See `fastexec stats`.
- To count tokens accurately it reads, on your computer only, Claude Code's session logs (`~/.claude/projects`), if
  present. Turn the statistics off and this stops too.
- Statistics are trimmed every day: call text after 14 days (`"retention_days"`), per-call numbers after 180 days
  (kept as a daily summary). `"keep_command_text": false` never stores command or error text.
- To turn the statistics off, set `FASTEXEC_TELEMETRY=0` or `"telemetry": false` in the config file (this also stops
  the usage reports, since there is nothing to report).

### Usage reports

To learn which tools fail, which are slow and which savings matter, FastExec sends one small anonymous summary a day.

- **What is sent:** a random install ID (made on your machine, not tied to you, your computer or your account),
  version, operating system and processor type, update status, four settings (automatic updates, retention days, keep
  command text, number of configured machines), and per finished day: calls, failures, typical and slowest duration,
  and output size per tool; failures by class (timeout, not found, permission, and so on); bytes saved per technique;
  the name of the AI app (for example `claude-code`) and code languages used.
- **What is never sent:** commands, outputs, file contents, paths, file names, machine names, user names, error
  messages (only their class). Every label is checked against a fixed pattern, and the server rejects any report with
  a field it does not know. The server does not store your IP address, and reports are deleted after 400 days.
- **Cost:** none you will notice. The daemon looks every few hours, sends only when a finished day has not been sent yet
  and nothing is running, and the summary (about 1-2 KB) is read from the statistics it already keeps. A failed send
  waits for the next look; at most 7 days wait.
- **See it:** `fastexec usage show` prints exactly what would be sent; `fastexec usage status` shows the last day sent.
- **Turn it off:** `fastexec usage off`, the switch in the FastExec window, `"usage_reports": false` in the config
  file, `FASTEXEC_USAGE_REPORTS=0`, or `DO_NOT_TRACK=1`.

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

## Support and license

Questions and bug reports: open an [issue](../../issues). Please run `fastexec doctor` and include its output.

FastExec is free to use under the terms in [LICENSE.md](LICENSE.md).
