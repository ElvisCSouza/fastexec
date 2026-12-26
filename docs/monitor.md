# See what FastExec saves you

[← Documentation](README.md)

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


