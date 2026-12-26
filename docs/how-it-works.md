# How FastExec works

[← Documentation](README.md)

FastExec is a single static binary written in Go. The techniques below are the whole product. For what they add up to, see
[the gains](advantages.md).

1. [Between the request and the answer](#1-between-the-request-and-the-answer)
2. [Finding the code](#2-finding-the-code)
3. [Editing, and proving the edit](#3-editing-and-proving-the-edit)
4. [Running commands](#4-running-commands)
5. [Less to read, less to write](#5-less-to-read-less-to-write)

## 1. Between the request and the answer

A fix, first with the tools an AI app usually brings, then with FastExec. After each dashed arrow the model reads the whole
conversation again: that is one turn.

```mermaid
sequenceDiagram
    participant M as Model
    participant N as Native tools
    Note over M,N: Without FastExec
    M->>N: search for the name
    N-->>M: 40 matches
    M->>N: open two files
    N-->>M: two whole files
    M->>N: edit
    N-->>M: saved
    M->>N: run the tests
    N-->>M: the whole log
    Note over M: "Done."
```

```mermaid
sequenceDiagram
    participant M as Model
    participant F as FastExec
    Note over M,F: With FastExec, in Claude Code
    F-->>M: the request, with the functions it is about
    M->>F: edit, with the closing sentence
    Note over F: formats, builds, runs the tests that reach it
    F-->>M: all passed: the sentence is the answer
```

The drawing is an example. In the benchmark, the average single request went from 3.8 turns to 1.6.

### A resident local process

Each AI client starts a tiny `fastexec` process that speaks MCP over stdio and forwards
calls to one long-lived local daemon (listening on `127.0.0.1` only). Calls do not pay for a new shell start-up, and the
code index and caches stay warm between calls and between clients.

## 2. Finding the code

### The code travels with the request (Claude Code and OpenCode)

An agent sends the whole conversation again on every turn, so the cost
of a task is roughly *turns × size of the conversation*, and the turns spent finding the code are the most expensive
ones. The FastExec hook in Claude Code, or its plugin in OpenCode, reads the request and adds, in the same message, what the model would look for
first: the files and functions it names, who uses them, the types involved, and how the project writes its tests. For a
bug described only by its symptoms, it adds the functions that best match the description. No model is involved,
nothing is written, and a request that is not about code goes unchanged. With a paid provider the history is never
touched, so its prompt cache keeps working.

### Code intelligence and context inlining

`code_outline` lists the declarations of a file with line numbers, or
finds where a symbol is declared across a folder. `code_graph` answers "who calls this?" and "what does changing this
affect?" from an incremental index (Go through `go/ast`, other languages through line scanners). Reading a symbol,
`ranges`, or a short slice (<= 200 lines) automatically appends referenced sibling declarations (`inline_deps`) to avoid
multi-hop file reads. The first read of a large file can be answered with its outline; reading the same thing again and
again gets a hint (or a minimal diff when changed) instead of the same text.

### Language servers, with nothing to set up

For C#, Go, TypeScript/JavaScript, Python, Shell, JSON, YAML, Rust and
Zig, FastExec drives the real language server: `code_graph` answers are type-exact, and every `edit_file` comes back
with the compiler's verdict (`✓ compiles`, or the error with its line) instead of a later build. The first time a
project needs a server that is not on the machine, FastExec installs the pinned version by itself, in the background,
into its own folder (no administrator, nothing on PATH); until it is ready, answers fall back to the name index and
say so. It only needs the language's own toolchain to be there already: Go for `gopls`, Node.js for the TypeScript,
Python, Shell, JSON and YAML servers, the .NET SDK for C#. See [Language servers](language-servers.md).

## 3. Editing, and proving the edit

### Safe, precise editing

`edit_file` replaces exact text, applies several edits all or nothing,
can replace a whole function by name using the syntax tree, and supports `verify="affected"|"test"|"build"` to run the
affected package's test/build in the same turn. It keeps line endings and the file's original encoding, strips leaked
FastExec metadata blocks before writing, and writes files atomically. `read_file` decodes Windows-1252 and UTF-16 text itself.

### The reply to an edit says what is proven

After an edit, FastExec builds, runs the tests that reach it and answers
with the result, so the model does not spend turns asking. Failing tests come one per line, with the test, the place,
the expected value and the one that came. For Go it also measures which of the changed lines a test ran, and says which
ones no test reaches.

### The edit that finishes the request ends the turn (Claude Code)

The model can send its closing sentence with the last
edit. If the build, the tests that reach the change and the project's own tests all pass, that sentence is the answer and
the turn ends there; if anything fails, the model gets the failure and goes on. It saves the turn that existed only to say
"done". It needs the hook that `fastexec setup --deny-native` registers; `"final_edit": false` turns it off.

### Mistakes that compile

Some errors pass the build and the old tests, and FastExec reads them in the text of the
edit: a new `case` label one letter away from the name in the request, a label with a capital letter in a `switch` over
a lowercased value, a standard function that accepts more than the request allows (`int.tryParse` in Dart also takes
`0x10`).

## 4. Running commands

### Time boxing and anti-polling

`exec` returns after 45 seconds with whatever the command has printed so far, instead of being killed
by the client's own 60-second cutoff. Work that takes longer belongs to `job`, which keeps running in the background and
can be waited on, tailed and stopped. Starting a job already waits for it when the command is one that ends (35 seconds, or
more than two minutes in clients that allow it), so a build or a test usually comes back with its result in the same call;
servers and watch modes return at once. When `status` or `tail` is called again and again on a running job, FastExec waits
before it answers. It also learns how long each client waits, and a reply the user stopped is not taken for a limit.

### Auto-remediation and guards

FastExec recognizes the usual bad habits and answers them directly:

- `cat`, `type`, and scripts that only read files are answered with `read_file`; `ls`/`dir` with a compact native listing;
- a redundant `cd <default folder> &&` is stripped; a fixed `sleep` is refused with a better plan (poll the port, the
  file or the job); a very broad search is capped and the model is told how to narrow it;
- `rg`, where it is not installed, runs through `grep`, inside PowerShell too.

### The right shell, without asking (Windows)

Models write a command and rarely say which shell it is for. FastExec reads
the syntax and sends each line to PowerShell, cmd or bash. A command of several lines runs all of them (cmd alone runs only
the first, in silence), `set X=1` followed by `%X%` gives the new value, and `pwsh -Command "..."` goes straight to
PowerShell, with its quotes intact.

### An edit made through the shell is checked like any other

A loop that changes thirty files, or a value computed on the
spot, cannot always be rewritten as an edit. FastExec keeps a copy of the files the command can change, runs it, and
compares: encoding and line endings stay as they were, a file left empty or with broken accents is put back, the errors and
the tests come in the same reply, and `fastexec undo` brings everything back. A command whose files cannot be told in
advance is still refused. In changes across many files this costs about a fifth less than refusing (5 tasks, 3 runs per
side). `"shell_writes": "refuse"` in `~/.fastexec/config.json` goes back to refusing.

### Arguments are never silently dropped

Before a tool runs, its arguments are checked against what the tool accepts:
common alternate spellings (`file_path`, `cmd`, `StartLine`...) are rewritten and reported, and anything unknown is
refused with the list of valid names, so the model never acts on a call that did not do what it asked.

## 5. Less to read, less to write

### Output shaping

Before the model reads anything, output is cleaned: ANSI colors and progress bars are stripped,
repeated lines are folded and JSON is compacted. Output above a soft cap (about 10 KB) is cut to its
head and tail, because errors and summaries are usually at the end. The full text is saved to a file, and the cut
message tells the model the exact cheap call to read the part it wants (`read_file` with a pattern or a line range).

### Command-aware compaction, never at the cost of an error

Some outputs are rebuilt in a shorter form that loses
nothing: search and compiler/linter lists (`grep -rn`, `rg`, `git grep`, `findstr /s /n`, `ruff`, `mypy`, `gcc`...) are
grouped by file, or a line repeated in many files is printed once with all its places; a log (`journalctl`, `adb
logcat`, `docker`/`kubectl logs`, `tail`) shows each repeated message once with how many more times it came and when the
last one was; `git push`/`pull`/`fetch`/`clone` that worked drop the transfer progress and keep the refs and any link the
server sent; `dir` drops the volume header and the per-folder counts. A table of per-command filters removes routine
lines from installs and builds (pip, apt, npm, go get, docker pull/build, make, terraform, ping). These filters only act
on commands that succeeded, never remove a line that looks like an error or a warning, and never answer with nothing.

Whenever lines are left out (a filter, folded log lines, build/test compaction), the original output is saved to a
file (secrets masked, kept for 24 hours) and the answer ends with its path and the cheap call to search it, so the
evidence is still there when a test fails and the agent has to investigate. You can add your own (see
[Your own output filters](output-filters.md)). Several of these ideas come from
[rtk](https://github.com/rtk-ai/rtk) (Apache-2.0), reimplemented here.

### Shorter answers, too

Tool output is only half of the bill; the model's own replies are the other half. When
an AI client connects, FastExec hands it a short set of response rules (answer first, no filler, code, commands, paths
and errors kept exactly; full sentences for security warnings and irreversible steps). They are on by default; set
`"concise_output": false` in `~/.fastexec/config.json` to turn them off, or `"concise_level": "ultra"` for the
shortest form. Clients that ignore server instructions are unaffected.

### Ready-made prompts

FastExec ships prompts your client lists next to its own commands (in Claude Code:
`/mcp__fastexec__<name>`): `commit` (terse Conventional Commit), `review` (one line per finding), `compress` (shrink a
CLAUDE.md or other memory file, keeping a backup), `investigate`, `patch`, `refactor`, `build`, `verify` (working
methods that keep an agent from guessing, over-editing or over-building) and `terse` (switch a conversation to short
answers).

### Tools that load on demand

Only a small core is listed to the model. Specialized modules (file operations, session
notes, SQL, HTTP with session, dev environment, hosts, Docker) are loaded with `tool_manage` when needed, so their schemas are not paid for on every turn.

### Hints that teach

When a cheaper call exists, the result carries one short line saying which one. Models follow
these, and the next call is better.

### Measured, locally

Every call is recorded in a local SQLite database (tool, duration, sizes, outcome), and FastExec
also records how much each technique removed. [The savings window](monitor.md) shows it.


