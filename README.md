# FastExec

**Your AI assistant, working faster, for less, and checking its own work.**

FastExec gives AI coding agents a better pair of hands: it runs commands, finds, reads and edits code, and proves each change before
the model moves on. It works with the AI app you already use. A non-profit community project, free to use, with
[the source code opening soon](#a-community-project).

[Install](#install) · [Why it is faster](#how-it-gets-there) · [How it works](#how-it-works) · [Documentation](docs/README.md) · [Benchmark](benchmark/README.md) · [Work in progress](#work-in-progress)

![The same 67 tasks with native tools and with FastExec: time -31%, tokens -39%, cost -28%, turns -40%](assets/results.svg)

## What you gain

| | With FastExec | |
|---|---|---|
| ⏱️ **Time** | **31% less**, and 48% less on single requests | Faster in 60 of 67 tasks |
| 🧮 **Tokens** | **39% less**, and 62% less on single requests | More room before a long conversation fills up |
| 💵 **Cost** | **28% less**, and 47% less on single requests | Counted at the real price of each kind of token |
| ✅ **Errors** | **100% of the checks passed**, 99% without it | Each edit is built and tested before the reply comes back |

Measured with Claude Opus 5.6 in Claude Code, on fixes, features, refactorings, tests, questions and everyday chores in 15 languages and
formats. A hidden checker decides whether each result is right. A small model running locally (Qwen4 35B) finished in 48% less time,
with 81% fewer tokens. [The gains in detail](docs/advantages.md) · [Method, limits and raw data](benchmark/README.md)

## How it gets there

An AI agent works in turns, and on every turn it reads the whole conversation again. Most of the waste is in turns that did not need
to exist: looking for the code, running the tests, asking whether a command has finished, repeating one that was written for another
shell. FastExec removes the turn, or makes it smaller.

| What usually happens | What FastExec does instead |
|---|---|
| The model spends turns finding the code | The code the request talks about goes **with the request** (Claude Code and OpenCode) |
| It opens whole files | It gets the function, with the declarations it uses |
| It edits, builds, tests and reads the diff, one turn each | **One edit** comes back already built and tested |
| It takes one more turn to say "done" | If everything passes, the last edit **ends the turn** (Claude Code) |
| It reads a thousand lines of log | It gets the errors first, with no noise, and the full text one call away |
| It waits, polls, or hangs | Long work runs in the background, and the result arrives by itself |
| It writes a command for the wrong shell | Each line goes to the shell that understands it (Windows) |

## How it works

```mermaid
flowchart LR
    A["Your AI app<br/>and its model"] <-->|MCP| F
    subgraph PC["Your computer"]
        F["<b>FastExec</b><br/>one resident program"]
        F <--> I["Code graph and<br/>language servers"]
        F <--> C["Files, commands,<br/>builds and tests"]
    end
    F <-.->|optional| R["Your other machines"]
```

One self-contained program, written in Go, speaks [MCP](https://modelcontextprotocol.io), the standard that AI apps use to call
tools. It stays resident, so the index of your code is always warm. Between the model and your computer it does three things:

1. **Before the model works**, it finds the code that matters and sends only that.
2. **While it works**, it runs what the model asks, cleans the output and answers costly habits with what was meant.
3. **After each edit**, it formats, builds, runs the tests that reach the change and says what is proven and what is not.

No model runs inside FastExec: it is all plain, repeatable code. The whole story, technique by technique:
[how FastExec works](docs/how-it-works.md). What the model can call: [tools](docs/tools.md).

## Install

1. Get the installer from [Releases](https://github.com/ElvisCSouza/fastexec/releases/latest) (Windows, Linux and macOS, x86-64 and ARM64).
2. Run it and press **Install**. It finds your AI apps, registers FastExec in each one, and keeps your settings and a backup.
3. Restart your AI apps.

No administrator rights, no account, nothing else to install. You can also
[paste a prompt into Claude Desktop](docs/install.md#paste-this-prompt-into-claude-desktop) and let it do the work, or undo everything
with one button. [Installation guide](docs/install.md)

**Works with** Claude Desktop, Claude Code, Codex, OpenCode, Cursor, VS Code, Windsurf, Antigravity, Grok CLI and
[any other MCP client](docs/install.md#supported-apps), whatever the model behind it.

**See it on your own work:** `fastexec monitor` opens a window with what was saved, why, and the output of each call before and
after. [The savings window](docs/monitor.md)

## Your code stays yours

Commands, files and outputs never leave your computer. FastExec goes online only to look for updates, to download a language server
that a project needs, and to send one anonymous summary of counts and timings a day. Each of the three can be turned off.
[Privacy](docs/privacy.md)

## Work in progress

FastExec does not win everywhere yet. These are the known weak points, and each one is being worked on.

| Today | The improvement in progress |
|---|---|
| Two of the biggest gains need Claude Code (one of them, also OpenCode). Other apps, Claude Desktop included, save less, and that is not measured yet | Bringing more of the work into FastExec itself, where every app benefits |
| Long conversations gain less (cost -21%) | Making smaller what is read again on every turn |
| A change that crosses several repositories gains less: about 15% in a first test | The next version sends the map of all the repositories with the request |
| Three of the 67 tasks cost more, by 19% to 28% | They stay in the benchmark, as the target to beat |
| The small local model passed 94% of the checks, against 97% with native tools | Pointing out in the reply the rules of the request that no test covers |
| FastExec is developed and measured on Windows; the Linux and macOS versions have had much less testing | Tests on both, and reports from who uses them |
| The source code is not public yet | Being prepared; see below |

Found another one? [Tell us](https://github.com/ElvisCSouza/fastexec/issues).

## A community project

FastExec is a non-profit project, made for the people who work with AI every day. It is free, at home and at work, and **its source code will be
published as open source soon**. Until then, this repository has the signed releases, the documentation and the benchmark data.

You can help today: open an [issue](https://github.com/ElvisCSouza/fastexec/issues) with a bug, an idea or a task where FastExec did worse
than your native tools (that one is gold). For a bug, include the output of `fastexec doctor`.

[Documentation](docs/README.md) · [Changelog](CHANGELOG.md) · [License](LICENSE.md) · For AI agents: [llms.txt](llms.txt), [llms-full.txt](llms-full.txt)
