# FastExec

FastExec gives AI assistants a fast, token-frugal way to run commands and work with files, on your computer and on
remote machines. It is an [MCP](https://modelcontextprotocol.io) server, so it works with any AI app that speaks MCP,
whatever model that app runs: Claude Desktop, Claude Code, Codex, OpenCode, Cursor, VS Code, Windsurf, Antigravity,
Grok CLI and others ([details](#works-with-your-ai-app)).

It is one self-contained program. No runtime to install, no account. Your commands, files and outputs never leave your
machine; only an anonymous daily usage summary does (counts and timings, [details](docs/privacy.md#usage-reports), easy to turn off).

- [What it is](#what-it-is) · [Works with your AI app](#works-with-your-ai-app) · [Install](#install) · [Measured on real work](#does-it-really-save-tokens)
- Docs: [how it works](docs/how-it-works.md) · [tools, modules and guards](docs/tools.md) · [install, update, uninstall](docs/install.md) · [savings window](docs/monitor.md) · [language servers](docs/language-servers.md) · [remote machines](docs/remote.md) · [output filters](docs/output-filters.md) · [privacy](docs/privacy.md)
- For LLMs & coding agents: [llms.txt](llms.txt) · [llms-full.txt](llms-full.txt)

## What it is

An AI assistant that works on your computer needs hands: something that runs commands and reads and edits files.
The built-in tools were not designed with the model's context window in mind. They return everything a command prints,
let long commands hang until the client gives up, and make the model discover by trial and error that `cat` on a big
file is a bad idea, that `sleep` wastes time, or that a quoted string needs different escaping in PowerShell than in
cmd.exe. Every one of those mistakes costs tokens (money), time and, in long sessions, quality.

FastExec replaces those hands — and removes the need to stack separate shell, LSP, and code-graph MCP servers — with one static Go binary built around five ideas:

1. **Say less.** The model only sees what it needs: cleaned output, lossless **TOON** (`rows[N]{col1,col2}:`) for tabular data (`sql`, `docker_ps`, uniform JSON arrays in `exec`), slices (`ranges`, `pattern`, `symbol`, `query`) instead of whole files, and outlines or graph lookups instead of walls of code.
2. **Navigate semantically.** Built-in incremental per-repo code graph (`code_graph`, `code_outline`) plus optional real language servers (`gopls`, `csharp-ls`, `typescript-language-server`, `pyright`, `rust-analyzer`, `zls`) and instant post-edit diagnostics on `edit_file`/`write_file`.
3. **Fail less & keep caches warm.** Common shell workarounds are fixed on the spot, or the call the model meant is run for it; the tool list and the session instructions are byte-for-byte deterministic, so the provider's prompt cache stays warm.
4. **Never hang.** Calls always come back, with partial output if needed, and long work moves to background jobs.
5. **Do the chores.** Every edit is checked (syntax, types, build, tests), formatted and its references updated without the model asking; the dev environment comes up in one call; APIs are called with a session that keeps the login. The model writes code; FastExec does the rest. See [what FastExec does for the model](docs/tools.md#what-fastexec-does-so-the-model-does-not-have-to).

## Install

Get the installer for your system from the [Releases](https://github.com/ElvisCSouza/fastexec/releases/latest) page
(Windows, Linux and macOS, x86-64 and ARM64), check it against `SHA256SUMS`, run it and press **Install**. It finds
your AI apps, registers FastExec in each one (keeping your other settings and a backup) and shows a list of checks that
turn green before it says "FastExec is ready". No administrator rights. Then restart your AI apps.

On a new Windows PC you can also paste a ready-made prompt into Claude Desktop and let it install FastExec step by step,
asking before every change. Details, the prompt, FastExec-only mode, updates and uninstall: [docs/install.md](docs/install.md).

## Works with your AI app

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
not matter: Claude, GPT, Gemini, DeepSeek, Qwen, Grok or a local model all get the same tools, and the same output
shaping happens before any of them reads a byte. Each app is detected by name in the savings window, so you can see
what FastExec does in each one.

## See what FastExec saves you

`fastexec monitor` opens a window (or `fastexec tray` for an icon on Windows) with the tokens saved, why, and the
calls behind every number, before and after. It reads only the local statistics. See [docs/monitor.md](docs/monitor.md).

## Does it really save tokens?

Yes, and you do not have to take our word for it: `fastexec monitor` measures it on your own work, call by call.
Below is what it measured on 30 days of everyday development with FastExec (November–December 2026), across the AI
apps that were in use, each running whatever model it was set to.

| AI app | Tool calls | Output the model would have read | What it read with FastExec | Reduction |
|---|---:|---:|---:|---:|
| OpenCode | 107,197 | 597 MB | 178 MB | **-70%** |
| Claude Desktop | 53,903 | 166 MB | 63 MB | **-62%** |
| Antigravity | 12,602 | 80 MB | 24 MB | **-70%** |
| Codex | 1,110 | 8.4 MB | 1.7 MB | **-79%** |
| **All apps** (183,465 calls) | | **877 MB** | **271 MB** | **-69%** |

What these numbers are:

- **Measured, not modeled.** Each row adds up, call by call, the size of what the tool would have returned without
  FastExec (the command's full output, the whole file up to what a plain read tool returns) and what the model
  actually received. Nothing is extrapolated.
- **Only tool output.** The table leaves out the history the model no longer re-reads on every later turn, which makes
  the real saving larger: counting it, the monitor showed **78% fewer tokens** for the same work over the last 7 days
  of that period.
- **Any model, any app.** The saving happens before the model sees anything, so it does not depend on the model or on
  the app; the differences between the rows above mostly reflect the kind of work done in each app.

Not every call gets smaller: a short command that already prints little comes back the same, and FastExec's own
checks (the compiler's verdict after an edit, for example) add a line or two. Your mix of work decides your number;
`fastexec monitor` shows it, and every reduction can be opened to see the output before and after.

An earlier controlled benchmark (one model, 68 synthetic and open-source tasks, native tools against FastExec, cache
off) is kept in [`benchmark/`](benchmark/) with its method and raw results; it measured -27.5% on whole tasks,
including the fixed cost of every turn that FastExec does not touch.

## Tools

| Tool | What it does |
|---|---|
| `code_graph`, `code_outline` | Callers, definitions, impact and declarations from an incremental code graph, exact with a language server |
| `read_file` | A file or just the part needed: by symbol, lines, text block, regex or keywords |
| `edit_file`, `write_file` | Precise edits, checked, formatted and with references updated |
| `exec`, `job` | Commands and background work that never hang; `job` returns the result itself when it ends quickly |
| `tool_manage` | Modules: files, session notes, SQL, **HTTP with a session**, **dev environment (`stack`)**, remote hosts, Docker |

Shell habits that waste tokens (reading or writing files through the shell, calling APIs with `curl`, rebuilding to
check an edit that already passed) are refused with the call that does the job. Everything in
[docs/tools.md](docs/tools.md). Optional pieces: [language servers](docs/language-servers.md),
[remote machines](docs/remote.md), [your own output filters](docs/output-filters.md).

## Privacy

Commands, files and outputs stay on your computer. FastExec connects out only to check for updates, to download a
language server a project needs, and to send one anonymous usage summary a day; each can be turned off. See
[docs/privacy.md](docs/privacy.md).

## Support and license

Questions and bug reports: open an [issue](https://github.com/ElvisCSouza/fastexec/issues). Please run `fastexec doctor`
and include its output.

FastExec is free to use under the terms in [LICENSE.md](LICENSE.md).
