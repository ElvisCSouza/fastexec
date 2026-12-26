# FastExec

FastExec gives AI assistants a fast, token-frugal way to run commands and work with files, on your computer and on
remote machines. It is an [MCP](https://modelcontextprotocol.io) server, so it works with any AI app that speaks MCP,
whatever model that app runs: Claude Desktop, Claude Code, Codex, OpenCode, Cursor, VS Code, Windsurf, Antigravity,
Grok CLI and others ([details](#works-with-your-ai-app)).

It is one self-contained program. No runtime to install, no account. Your commands, files and outputs never leave your
machine; only an anonymous daily usage summary does (counts and timings, [details](docs/privacy.md#usage-reports), easy to turn off).

- [What it is](#what-it-is) · [Works with your AI app](#works-with-your-ai-app) · [Install](#install) · [Measured results](#does-it-really-save-tokens)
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

The same model does the same programming task with the native tools of its app and with FastExec, and a hidden checker
decides whether the result is right. The tasks are fixes, new features, programs from scratch, tests, refactorings and
questions about the code, over open-source projects such as gh, SymPy, FluentValidation, cJSON and xml, plus the odd jobs of a
normal day: a log to read, a script to fix, a database to query, the same change in many files.

| Model and app | Work | Tokens processed | Cost | Turns per task | Checks passed, native | Checks passed, FastExec |
|---|---|---:|---:|---:|---:|---:|
| Claude Opus 5.6 in Claude Code | 32 single requests | **-62%** | **-47%** | 3.8 → 1.6 | 100% | 100% |
| Claude Opus 5.6 in Claude Code | 5 large changes | **-48%** | **-25%** | 10.2 → 5.8 | 98% | 100% |
| Claude Opus 5.6 in Claude Code | 3 conversations of 7 to 20 requests | **-34%** | **-21%** | 57 → 40.7 | 100% | 100% |
| Claude Opus 5.6 in Claude Code | 27 other everyday tasks, 15 languages and formats | **-40%** | **-29%** | 3.8 → 2.5 | 98% | 100% |
| Qwen4 35B, local, in OpenCode | 32 single requests | **-81%** | **-46%** | 23.6 → 8.4 | 97% | 94% |

*Tokens* is everything the model processed in the whole task, on every turn. *Cost* weighs them by the price of each kind
(new input 1, input written to the cache 2, input read from it 0.05, output 5), so it is the number to look at.

What to expect:

- **On code it has never seen, expect less.** FastExec was improved with these tasks in view. Four new tasks, run once
  before any change was made because of them, cost 28% less.
- **Long conversations gain less.** Much of their cost is the conversation read again on every turn and what the model
  writes, and FastExec only makes part of it smaller. Starting a new conversation when the subject changes helps too.
- **Some tasks cost more.** Three of the 67 did, by 19% to 28%: two short questions and one change in many files. When the
  model already needs only two or three turns, there is little to remove.
- **A smaller model gains more.** It takes more turns to find its way, and those are the turns that disappear.
- **Fewer turns can also mean fewer second looks.** With FastExec the local model got wrong two hard fixes, and part of
  a larger change, that it got right with the native tools; it got right four others that it had missed. Review what matters.
- **Most of the gain with a frontier model comes from two things that need the app's help**: the code sent together with the
  request (OpenCode and Claude Code) and the edit that ends the turn when everything passes (Claude Code). In the other apps,
  expect smaller outputs rather than a much smaller bill.

Tasks, method, limits and raw results: [`benchmark/`](benchmark/).

### On your own work

`fastexec monitor` measures it call by call, on your computer only: the size of what each tool would have returned and
what the model received. Every reduction can be opened to see the output before and after. Not every call gets smaller: a
short command comes back the same, and FastExec's own checks add a line or two. Your mix of work decides your number.

## Tools

| Tool | What it does |
|---|---|
| `code_graph`, `code_outline` | Callers, definitions, impact and declarations from an incremental code graph, exact with a language server |
| `read_file` | A file or just the part needed: by symbol, lines, text block, regex or keywords |
| `edit_file`, `write_file` | Precise edits, checked, formatted and with references updated |
| `exec`, `job` | Commands and background work that never hang; `job` returns the result itself when it ends quickly |
| `tool_manage` | Modules: files, session notes, SQL, **HTTP with a session**, **dev environment (`stack`)**, remote hosts, Docker |

Shell habits that waste tokens are answered with what the model meant: a file read through the shell comes from `read_file`,
a file edited through the shell is checked like any edit, a rebuild of what already passed does not run. On Windows each line
goes to the shell that understands it (PowerShell, cmd or bash) without the model saying which. Everything in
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
