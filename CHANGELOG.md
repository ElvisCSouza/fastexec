# Changelog

## v0.11.15 - 2026-12-28

A speed version: less waiting for FastExec, with the same checks.

**Faster**

- **The check after an edit starts 0.2 seconds after it, not 1.5.** The pause only groups edits that arrive together, so what it saves is
  the same on any computer.
- **A rename in Go, C# and TypeScript no longer asks the language server about each changed file** when the build of the project runs right
  after and says the same.
- **C#: the language server starts when the request or the search is about a rename,** instead of at the edit.
- **`npm test` that already runs `tsc` first is enough:** `tsc` is not run a second time.
- **`finish` does not repeat a check that passed with these same files,** and waits for one that is still running. The reply says at what
  time it passed.

**Fixed**

- **A rename was not applied when the call also edited other files,** and nothing said so: the uses kept the old name. It works now in one
  call with several files. Tested in Go, Python, TypeScript and C#.
- **TypeScript: the version installed in the project comes first.** An old one set in `FASTEXEC_TSSERVER` could make every rename fail.
- **After a rename, a member of the same name in another type is no longer listed** as a use left behind when the server confirms it is
  another one.
- **Windows: `cd X:\folder` in a `cmd` command changes the drive too.**

Cost: the same as v0.11.14 in six short tasks, three runs each, all correct. Times depend on the computer, so none is given here.

## v0.11.14 - 2026-12-28

A reliability version: most items come from a detailed report by a user, and each one was reproduced before it was fixed.

**Wrong or missing answers**

- **Fixed (Linux, macOS): local commands ran without the user's `PATH`,** so a program installed for the user (`go`, `node`, `dotnet`) was
  not found. Tested on Linux; the macOS build has the same fix but was not run on a Mac.
- **Fixed (Python): "0 references, exact" for a method in use, and a rename that changed only the declaration.** It happened in projects
  organized in packages: the language server was started in the folder of the file instead of the root of the project.
- **Fixed: a request to change code could receive the code of a neighboring project.** Only the open project is used now. A question about a
  name that only another project declares can still bring it, and then the reply says which repository it is.
- **A language FastExec cannot check says so.** An edit in Lua, Ruby, PHP or Elixir, for example, now answers `not checked` instead of
  nothing. Edits in a folder read those files too.
- **Fixed: "no callers" in a folder that holds other repositories.** They are searched as well.
- **Fixed (Go): callers found by name mixed two types with a method of the same name** when no language server was available.
- **A search in a very large folder stops after about 20 seconds** and says what was left out, instead of holding the reply for minutes.

**Edits**

- **Changing one use never renames the declaration.** A typo in a field name used to be taken as a rename of the whole project. To rename,
  edit the declaration; the reply to an edit in a use says where it is.
- **Fixed: a rename sent together with other changes to the same file was not applied.**
- **Fixed: a shell command that changes line endings or encoding was undone without a word.** The change is kept and reported.
- **Fixed: "with the file's own indentation" was said of a text that kept the wrong one.** In Python this broke the file.
- **Fixed: a call pattern used in a folder also changed the declaration of the function.**
- **Fixed: a test run that finds no test is `not checked`,** not a failure. A check that already ran repeats its test count.
- **Fixed: the check of an outer folder spoke of files of a repository inside it.**

**Commands**

- **Messages on stderr are shown when the command ends well** (up to 700 characters, without progress bars). The failure of the first
  command in `a; b` no longer disappears.
- **Fixed: `: > file` and `$LASTEXITCODE` were sent to `cmd`,** which answered with success and did nothing.
- **`job(action="wait")` without an id** also waits for the check of the last edit, and is never an error.
- **`fastexec setup --no-tray`** (Windows) installs without the tray icon.

**Documentation:** [permissions and hooks of Claude Code](docs/install.md#permissions-and-hooks-of-claude-code), which FastExec does not
inherit from the native tools.

No new benchmark in this version.

## v0.11.13 - 2026-12-28

- **A search in a folder can return more than five results.** `read_file` with `query` on a folder accepts `limit` (or `top_k`), up to 50,
  and each result then carries its score. With `limit` it reads up to 5,000 files instead of 400. Without `limit` the format is the
  same. See [Searching a folder](docs/tools.md#searching-a-folder).
- **Fixed: files left out of that search were not mentioned.** In a folder with more than 400 files the rest was skipped in silence;
  now the last line says so.
- **Fixed: results of that search could be shortened** when a similar question had been answered a few minutes before on the same
  connection.
- **Privacy: more is masked in the local history.** `AccountKey` and `SharedAccessKey` in connection strings, `--account-key`, the
  signature of Azure SAS links, and subscription and tenant ids. Calls recorded by an earlier version stay as they are until the
  retention period erases them; `"keep_command_text": false` stores no command text at all.
- **Fixed (C#): exact answers when the .NET SDK in use is older than the project needs.** Another SDK installed on the computer that
  serves the project is now used. The version of an SDK is also compared as a number: 8 was taken as newer than 10.
- **Copying a secret between files is documented:** [`insert_value`](docs/tools.md#moving-a-secret), and `tool_manage(action="search")` finds a
  tool from a sentence, not only from the exact words of its description.
- **An unknown key in the config file no longer discards the whole file.** Only that key is ignored, and `fastexec config` shows it.
- **Long waits (Claude Desktop):** after ten minutes waiting for a job with nothing new, the model is told once to end its turn.
- **Less memory:** each process starts with about 12 MB less of tables.
- **Fixed:** a job stopped by the user could appear as finished, and the PowerShell language server left a file in the project.

No new benchmark in this version.

## v0.11.12 - 2026-12-26

- **Work across several repositories costs 28% less than with the native tools** (Claude Opus 5.6 in Claude Code; about 15% before this
  version). When the open folder holds a few small repositories side by side, the request now arrives with the list of all their
  files and their short README files. Measured on three new tasks over four repositories, front end and back end:
  [`benchmark/`](benchmark/README.md#work-across-several-repositories).
- **Dependent steps in one message (Claude Code and Claude Desktop).** The model is told that the calls of one message run in order, so an edit, the command
  that needs it and the next edit go together.
- **A search by file type accepts braces.** `**/*.{ts,tsx}` in `read_file` used to find nothing. A regex that is only about the
  extension, such as `\.(json|yml)$`, now lists the files.
- **A script written inside the command is checked.** When a `node -e`, a `python -c` or a heredoc changes files, the reply says which
  ones, and their errors and tests, as in any other edit (Windows).
- **A text that appears twice is replaced when only one of the places is the whole line.** `import a.Box` is no longer confused with
  `import a.BoxScope`.
- **Fixed: a Windows path inside a quoted script stays as it was** when the line runs in bash. It was rewritten to `/c/...`, and the
  program did not find the file.

In eight small and medium tasks of the benchmark the cost stayed the same, within the usual variation. The other published numbers are
still those of v0.11.9.

## v0.11.11 - 2026-12-26

- **Fixed: PowerShell language servers stayed in memory.** One could be left behind each time the FastExec service restarted or
  updated. Every language server now ends together with the service, also when the service is killed. Copies left by an earlier
  version go away when you sign out or restart the computer.
- **Fixed: exact answers for Kotlin were gone.** The Kotlin server FastExec installed had expired, and searches fell back to
  matching by name. The new build (271.6135.0) is installed by itself on the first Kotlin query.
- **A language server that no longer starts is replaced by itself** when FastExec installed it and has another version of it.
  A copy you installed yourself is never touched.
- **The log says why a language server did not start,** instead of only `EOF`.
- **Security:** `gobwas/ws` updated to 1.5.0 (GO-2026-6940).

No new benchmark in this version: the published numbers are those of v0.11.9.

## v0.11.10 - 2026-12-25

- **A local job that fails brings the reason along, in any language.** The reply used to show only the end of the log, while the
  failure is often in the middle. Failed tests, panics, data races and compiler errors now come first, with their line in the
  log, followed by its last lines.
- **A wrong table or column name in SQLite comes back with the right ones,** in the `sql` tool and when a command calls
  `sqlite3`. When the command does not show which database it opens, the reply stays as it was.

No new benchmark in this version: the published numbers are those of v0.11.9.

## v0.11.9 - 2026-12-25

- **Cheaper work with Claude Opus 5.6 in Claude Code, measured again and on more kinds of task.** Single requests cost 47% less
  than with the native tools (35% in v0.11.8), long conversations 21% less (6%), large changes 25% less, and 27 other everyday
  tasks in 15 languages and formats 29% less. Every check passed with FastExec. See [`benchmark/`](benchmark/README.md),
  the three tasks that cost more included.
- **The edit that finishes the request ends the turn (Claude Code).** The closing sentence goes with the last edit and is
  delivered when the build, the affected tests and the project's own tests pass. Run `fastexec setup --deny-native` once to
  register the hook; `"final_edit": false` turns it off.
- **An edit made through the shell runs and is checked, instead of refused.** FastExec compares the files before and after,
  keeps encoding and line endings, puts back a file left empty or with broken accents, and brings errors and tests in the same
  reply. `"shell_writes": "refuse"` goes back to refusing.
- **The right shell on Windows.** Each line goes to PowerShell, cmd or bash by its syntax. All the lines of a multi-line command
  run, `set X=1` and `%X%` work in the same command, `pwsh -Command "..."` keeps its quotes, and `rg` works inside PowerShell.
- **Folders on a remote Linux host.** `read_file` lists them, finds files by name and searches their text.
- **`finish` handles a remote with newer commits:** the local commit goes on top, the checks run again, and the push is repeated.
  A conflict changes nothing and is reported.
- **The project's own tests run before a turn ends** in Go, Python, JavaScript, Dart, C# and Rust, also when only a data file
  changed. JavaScript no longer says "passed" from the syntax alone.
- **Java without Maven or Gradle** is compiled after the edit, and the test programs that name the class run.
- **Jobs:** one long wait instead of many short ones where the client allows it; `wait` without an id; a job survives an
  update of FastExec.
- **`file_ops` takes lists** (`path=[...]`, `ops=[...]`) and the parameter names models use.
- **Fewer tokens in reads:** a line number every ten lines, and in a search with context only on the matching line; a search
  with up to three hits brings the functions.
- **Images up to 80 MB** are reduced and shown, instead of refused above 10 MB.
- **`"allow_git_read"`** in the `finish` settings lets `status`, `diff` and `show` run in a locked repository.
- **Fixed:** a reply stopped by the user was taken for a time limit of the client, and long waits were cut short for a day.
- **Fixed:** a `.js` file was checked as TypeScript, with errors that did not exist.
- **Fixed (Go):** the import added by itself could have the wrong path in modules with `/v2` or later.
- **Fixed:** a deleted test file made every later edit fail its check.
- **Fixed:** an edit whose target differed from the file only in spacing was refused in some cases.
- **Fixed:** the savings window used an old price for text read from the cache.

## v0.11.8 - 2026-12-24

- **New benchmark: whole tasks over open-source projects, longer work included.** With Claude Opus 5.6 in Claude Code, single
  requests cost 35% less than with the native tools, large refactorings 27% less and conversations of 7 to 20 requests 6% less,
  with every check passed on both sides. See [`benchmark/`](benchmark/README.md).
- **Long conversations are lighter.** From the second request on, only what the request names goes along; a block of code the
  model received in the last minutes is not sent again; text printed by passing tests is folded.
- **Several files in one call.** `read_file(files=[...])` reads many files or symbols at once, `edit_file` changes several files
  in one call, and `patch` takes all the changes as plain text, with nothing to escape.
- **The same change in a whole folder.** `edit_file` with a folder as `path` applies an edit to every match (`$X` stands for any
  expression), then builds, tests and returns what is left.
- **C and Zig at the level of the other languages:** index, outline, checks after an edit, short build output and the code sent
  with the request; in Zig, renames too.
- **Images and SVG cost less.** Large images are reduced before the model sees them, and long drawing paths and embedded base64
  are cut when an SVG or an icon list is read.
- **JSON in one call.** `json=` takes a jq filter in `read_file`, `exec` and `job`.
- **A failure that existed before is said to be old,** and a job that ends brings its failures along.
- **OpenCode: the code travels with the request.** The plugin adds to each request what the model would look for first
  (the files and functions named, who uses them, the types, how the project writes its tests), so it starts by editing.
- **Claude Code: the same, on by default.** The context goes in the `UserPromptSubmit` hook, in up to four parts, because
  Claude Code cuts what passes 10,000 characters. Run `fastexec setup --deny-native` once to register the parts;
  `"prompt_context": false` turns it off. FastExec's main tools are no longer loaded on demand, which cost a turn.
- **`fastexec setup --hide-native`:** the model no longer sees the built-in tools that FastExec replaces, instead of trying
  them first and being refused.
- **"Add X like the others":** when the name asked for does not exist yet but ends like others of the project, the closest one
  goes along, in every place that names it.
- **Values quoted in the request are found in the code.** A request about `"or"` or `"NaN"` brings the functions that handle
  them.
- **Questions get lists, not code.** "Who calls it, where is it declared, what inherits from it" now brings the
  declarations, the callers and the subclasses, without the bodies.
- **A project opened for the first time answers at once.** Questions to the code graph no longer wait for the indexing.
- **The reply to an edit says what is proven.** It waits for the build and the tests, lists the failures of
  `dotnet test`, `dart test` and `pytest` one per line, in Go says, once, which changed lines no test runs, and in
  Dart brings the analyzer's notes on them. In Python the tests that import the edited module run, whatever their name.
- **Mistakes that compile are pointed out:** a `case` label that can never match, a name one letter away from the one in the
  request, a standard function that accepts more than the request allows.
- **C#: more of the code is seen.** Methods that return `Dictionary<string, object?>`, tuples and other types written with a
  space were missing from the graph and the outline; a method written with `=>` over several lines now ends where it ends.
- **Dart and TypeScript: functions with one parameter per line are seen.** They were missing from the outline and the graph.
- **`read_file(between=...)` with an end that does not match** returns the nearest block and says so, instead of an error; with
  no end, the whole function.
- **`read_file` puts a line number every five lines**, not on each one, and a range smaller than three quarters of the file
  comes as text even when the file is large.
- **"You already have this text" lasts five minutes.** After that, models often asked
  again, which cost more than sending it.
- **`rg` works where it is not installed:** the search runs through `grep`, with the usual options translated.
- **`Type.Method` works as a symbol in Go**, to read and to edit.
- **`git diff` comes whole**, with its context lines.
- **A test run by hand waits for the check already running** and uses its result.
- **Fixed:** in a file with Windows line endings, replacing one line by several left the file with mixed endings.
- **Fixed:** two renames at the same time could bring back an old name in a file both touched.
- **Fixed:** replacing a function by name could remove the blank line after it.
- **Fixed:** an edit that added or removed a line was blamed for every error the rest of the file already had.
- **Fixed (Python):** errors the file already had were reported as caused by the edit, and the model went after them.
- **Fixed (C#, Dart):** code inside an explicit interface implementation, or inside a top-level value, was listed under the
  wrong function; functions that return a function were missing.
- **Fixed:** inserting before a function put the new code between it and its comment.
- **Fixed:** `edit_file(from, to)` could remove code past the block asked for, without an error: with the whole block in
  `from`, or when the line in `from` already ended with the opening bracket given in `to`.
- **Fixed (.NET):** packages out of reach were reported as a failure of the edit, and tests run by hand failed when only a
  newer runtime was installed.
- **Fixed (Go):** in a project with a `package main` that has no `main` function, every edit was reported as a failure and
  the tests did not run.
- **Fixed:** a short name in the request could bring the code of a neighbouring repository.
- **Fixed (Windows):** a stray quote in the system `PATH` made commands fail with "not recognized" and left edits unchecked.
- **Fixed (Windows):** stopping a job could leave running the programs opened by the Microsoft Store version of PowerShell.

## v0.9.16 - 2026-12-08

- **Dev environment in one call (`stack` module).** A small recipe (`.fastexec/stack.json` in the repository, or `~/.fastexec/stacks/<repo>.json` on this machine) lists the services, how to start them (`up` for a command that ends, `run` for a process that stays up), when each one is ready (a health URL or a port) and the test login. `up` leaves alone what already answers, starts the rest in order, waits until it is ready, stops at the first failure with its reason, and logs in; `status`, `down`, `logs`; `init` drafts the recipe from `docker compose`. Without it, a model spends dozens of calls per conversation starting services, polling ports and stopping processes by hand. When it still tries, the answer points to `stack` once.
- **HTTP with a session (`http` module).** One call per request: cookies and the login token are kept per address (`save_token` captures it from the login response; `token_file`, `token_env`, `basic_file` read a secret on this machine), so the token never enters the conversation and later calls are authenticated. Lists come back as TOON (nested fields as compact JSON), other JSON without indentation.
- **Guard: no API calls from the shell.** On the local machine `Invoke-RestMethod`, `Invoke-WebRequest`, `curl`, `wget` and one-line python/node requests to an API are refused with the ready `http` call. Downloads to a file, installers piped to a shell, uploads and remote hosts stay allowed.
- **`finish(check_only=true)`** runs the repository's checks on what changed, without committing: no more manual `go test` before closing.
- **`job` start waits longer.** A command that ends within ~35 s (was 12 s) comes back with its result in the same call; servers and watch modes still return at once.
- **Formatting is done, not suggested.** Go (`gofmt`) and Zig (`zig fmt`) files are formatted on save; other languages use the repository's own formatter (prettier, ruff, black, clang-format) when the repository declares it. An import that lost its last use is caught by the instant check.
- **More output as TOON.** Aligned tables (PowerShell `Format-Table`, `psql`, `sqlite3 -column`/`-box`) and PowerShell `Key : Value` lists become TOON tables.
- **Symbol searches answered from the graph.** A `grep`/`rg`/`git grep` for one identifier with a long result returns the exact definition and uses (`--raw` keeps the text search). The graph now also knows Go variables and constants. Hints are added only when the answer does not grow past the original output.
- **Line ranges grow to whole comments.** A `read_file` range that starts or ends inside a comment includes the whole comment and the code it explains.
- **Panel: the main percentage is back on tool output** (the share of everything the model processed is a second line), "Behind the code" (beta) shows renames, imports, formatting and errors caught after each edit, and "Failures avoided" lists the real failures too. "Smaller tool list" is no longer counted as a saving.
- **Fixed:** the PowerShell syntax check never reported an error.

## v0.9.15 - 2026-12-08

- **Codex (ChatGPT app and CLI) reads and writes through FastExec, by default.** Codex reads and writes files through its own shell (one `Bash` call with `Get-Content`/`Set-Content`) and edits with `apply_patch`, which is slow and wasteful. `fastexec setup` and every update now install, when Codex is present: a short rule in `~/.codex/AGENTS.md` (works at once) and a `PreToolUse` hook in `~/.codex/hooks.json` that blocks the built-in shell and `apply_patch` and tells the model which FastExec tool to use (`read_file`, `write_file`/`edit_file`, `exec`); FastExec's own tools pass. Tested on Codex 0.174: the model switched to `read_file`, `write_file` and `edit_file` by itself. Codex runs a new hook only after it is trusted once (Settings > Hooks in the app, `/hooks` in the CLI); the hook text never changes between versions, so that approval lasts, and the panel shows a one-time notice until the hook has run. Updates only rewrite what changed. `fastexec setup --allow-native` removes both and is remembered; `--deny-native` turns them back on.
- **No more console windows flashing.** Language-server installs (`npm install pyright`, `go install`), their version probes, the update check and the `claude mcp add` run after an update opened a console window for a moment each; they now run without one.

- **Fewer estimates in the panel: savings are measured, checked or estimated.** A saving that depends on what the model would have done without FastExec (for example, reading the whole file) is now *checked* wherever it can be compared with what really happened: in conversations with real per-request usage (OpenCode, Codex, Claude Code), and, for partial file reads in any conversation, against the later reads of the same file (what the model read anyway is subtracted). Clients with no conversation id (Claude Desktop) are split into sessions by 30-minute pauses. The panel shows one figure, "N% confirmed", instead of a tag on every line; the "estimate" tag stays only on the lines that are still estimates, and sources under 1% of the total fold into "Other". The confirmed share goes up and the total goes down, because partial reads now discount re-reads everywhere.
- **New panel chart.** "If you had not used FastExec" is drawn at the screen's real pixel density, with a legend for each line and the saved area, token values on the Y axis, dates or hours on the X axis, and a readout for every point on hover or touch.
- **The model never checks its own edits: FastExec does.** Models often run a build or a test right after an edit; most of those checks just pass, and each can cost a whole extra round trip that re-reads the conversation. Now every local `edit_file`/`write_file` on code is checked (Go: `go build ./...` of the module, so broken callers in other packages show up, plus `go test` of the edited packages; other languages: the `verify` plan). A pass is silent; a failure comes in the edit reply, or on the next call when the check takes longer than 25 s. Parallel edits of one module become one check after 1.5 s without a new edit. The extra time, about 2 s per edit, is paid back by the round trips that disappear. The instructions and tool descriptions now say "never run builds or tests to check"; a build or test run by hand on a module that passed and has not changed is not run, and the reply restates the rule without a shortcut. `"auto_verify": "off"` turns it off.
- **More languages in the automatic check.** JavaScript (`node --check`, the check the model ran by hand most often after Go), React (`.jsx`/`.tsx`: `tsc` with a `tsconfig.json`, else the project's `eslint`), and Dart/Flutter (`flutter analyze`/`dart analyze` of the file, plus its test under `test/` when it exists; the edited file is formatted with `dart format` first, which the model used to run by hand after almost every edit). Go, Python, TypeScript, C#/.NET and Zig were already covered.
- **Local builds are told apart in the telemetry.** `app_build` of a build with uncommitted changes now ends in `.` plus 8 hex chars of the executable's SHA-256 (e.g. `efc753d5b96d+dirty.6aec5e02`); before, every local build of the same commit had the same id.
- **`finish` checks before committing.** Build, `vet` and tests of the changed packages (or the repo's own `"check"` in `.finish.json`, or `false`); on failure nothing is committed or pushed. `dry_run` does not run it.
- **Beta: suggestions from your own usage.** With beta features on, the panel lists command sequences the model repeated in at least 5 conversations on at least 3 different days over the last 30 days (scripts that call FastExec do not count). Checks (build/vet/test) and closing steps (commit, push, publish, deploy) never count: FastExec and `finish` already do them. Turning patterns into one-call recipes is the next step. Dismissed suggestions do not come back.
- **`write_file` on an existing file no longer makes the model send it twice.** It used to refuse a write without `overwrite` *after* the model had generated the whole file, and the model then sent it all again. Now a complete, plausible version of the file (keeps most of its lines) is written, with a note pointing to `edit_file`; content that would wipe most of the file is still refused.
- **Lazy edits in `write_file`.** For an existing file the content may carry only the changed parts, with `// ... existing code ...` lines (or `# ...`, `<!-- ... -->`, `/* ... */`) for what stays. FastExec merges it deterministically: each part must start with a line that exists in the file and end with one (or, when it ends in a new line, it replaces the whole unit that starts at its first line, such as a function body); if an anchor is missing nothing is written and the reply names the line. Works on local and remote hosts. The model writes far less (output is the most expensive token, and it stays in the conversation).
- **Overlapping range reads return only the new lines.** When a range read overlaps lines this conversation already received from the same, unchanged file, each run of 5+ already-shown lines becomes `… lines A-B already shown above (unchanged) …`. Repeating the same call returns the full text.

- **A job's end arrives without asking.** Every "is it done?" (`wait`/`status`/`tail`) is one more round trip, and a round trip re-reads the whole conversation. When a `job` does not finish inside the `start` window, FastExec now watches it and, when it ends, adds one line to the next result of *any* tool in the same conversation (`⏱ job <id> finished rc=0 after 2m10s | last line: …`). Nothing is sent if the model already saw the end through `wait`/`status`/`tail`. Works for local jobs and for Linux hosts (systemd).
- **One `wait` for long jobs in Claude Code and OpenCode.** These clients wait for a tool without the 60 s cut, so `wait` and `start` with `await=true` now block until the job ends (up to 9 min) instead of 45 s / 100 s. Claude Desktop keeps the short limit.
- **OpenCode calls longer than 55 s were cut by the local proxy.** The proxy only gave the long deadline (11 min) to Claude Code; OpenCode, whose `exec` already allows 10 min, now gets it too.

- **Savings now count the history that is no longer re-read.** A token FastExec removes from a result would otherwise stay in the conversation and be re-read on every later turn until the conversation is compacted, and a round trip avoided saves re-reading the whole history of that moment. Where the client keeps real per-request usage on your machine (OpenCode, Codex, Claude Code), FastExec now counts that, per call, with a conservative scenario (without FastExec the context would be larger and would be compacted sooner). A token re-read from the provider's prompt cache is not worth a new token: everything is counted in new-input-equivalent tokens, weighting cache reads and output by each model's price (fitted to the real per-request cost when the client records it, as OpenCode does; the public price table otherwise). The total saved goes up and the percentage now compares with everything the model processed, so it is usually lower than before. Clients without that data (Claude Desktop, Antigravity) keep the previous count. The panel shows a one-time notice. Cost in dollars is no longer shown: most people use plan limits, not per-token billing.

## v0.9.14 - 2026-12-06

- **Slim & strict core schemas (`tools/list` -54%):** Trimmed the 8 core tool schemas to ~7.5 KB with explicit `enum` values (`code_graph.action`, `edit_file.position`/`verify`, `job.action`), concrete examples, clear `job` `await`/`wait_ms` bounds (`<=45s`), and a schema contract test (`TestPromptCachePrefixStability`, `TestToolsListSizeCore`).
- **KV-cache calibrated navigation & caps:** Calibrated `graphFirstRead` (`300` lines / `24 KB`), skipped files already outlined in the session, guarded wide `read_file` ranges (`start_line`/`end_line` + large `limit`), capped `read_file` directory search (`6 KB` / `30` matches) and `outlineTree` (file-grouped, `6 KB` cap, skips CSS), capped ultra spill at `6 KB`, and deduplicated OpenCode `initialize` instructions (`1,314 B -> 446 B`), subrange/post-write rereads, and repeated nudges.
- **Lossless output compaction:** Added compact `git diff` (`=== file`, `-U1` context >= 2.5 KB, folds `>36`-line additions with spill), hex pointer masking and repeated syslog prefix stripping in log compaction, lossless compaction for large indented non-tabular JSON (`>=10%` savings), dense `DIRS (N): ...` folder listings, and compact compound `go test` output.
- **Reliability & auto-remediation:** Auto-lists directories when `read_file` is called with default line windows (`start_line=1, end_line>0`) or directory globs; accepts matching `argv` + `command` in `exec`; auto-remediates `tool_manage` mistakes, Windows cmd semicolons, regex literal fallback, OpenCode `cwd` resolution, client env propagation, and PowerShell `sleep` polling.
- **Offline regression suite:** Added Go `testing.B` mini-benchmarks (`BenchmarkMini*`) and corpus replay test (`TestMiniBenchCorpus`) for zero-cost compaction and error-preservation checks.

## v0.9.13 - 2026-12-06

- **A command that runs long no longer dumps its output.** When a command exceeded the time limit and moved to a background job, its partial output was returned with no cap at all, and could reach the model with megabytes of text. The partial output is now shaped like any other (10 KB head+tail plus the pointer to the full text in the spill file).
- **Byte cap for `code_outline`.** The outline only had a declaration-count limit (200), not a byte limit: a file with long signatures could return more than the file it was supposed to replace. Now capped at 16 KB, with the hint to narrow by symbol or a higher `max`.
- **Byte cap for the Linux job journal.** The remote (`systemd`) job path returned the whole journal, uncapped; the local path already had the cap.
- **The LLM model is recorded per call.** New `model` column in the audit table: the model that made the call, when the client says so. Sources, in order: `tools/call` `_meta`, `FASTEXEC_MODEL`, the client's own session file (OpenCode keeps the model in `~/.local/share/opencode/opencode.db`, table `session_v2`, keyed by the session id the client already sends in `_meta`; read-only, best effort), then the environment the client exported (`ANTHROPIC_MODEL`, `CLAUDE_MODEL`, `OPENCODE_MODEL`, `GEMINI_MODEL`, `GOOGLE_MODEL`, `LITELLM_MODEL`).
- **`fastexec stats --model <id>`** isolates one model, and the report gained a **USAGE BY LLM MODEL** table (calls and tokens per model). The same conversation can carry several models (planner and executor), which is what makes the orchestrator pattern measurable.

## v0.9.12 - 2026-12-06

- **Every tool result ships a text block.** `ToolContent.text` was omitted when empty (`omitempty`), so a command with no output (`gofmt -l` with nothing to fix, `grep` with no match, an empty file) produced `content:[{"type":"text"}]`. Clients that validate the MCP schema rejected the whole call ("Invalid result for tools/call"). Text blocks now always carry a non-empty `text`, and a wire-level test locks the contract.
- **Job failures keep their reason.** A job that failed to start (`FAILED`) reported the state without the reason, and the empty log made the error tail impossible, so the agent only saw "(no new output since the last wait...)". The reason now travels with `status`, `wait` and `list`, and the `failed` state is matched case-insensitively.
- **Unknown exit code is not a failure.** `job wait` treated `rc=?` (exit code not collected) as a failure and resent up to 20 already-seen log lines as if they were an error, dropping the compact notice and the dedup accounting. `rc=0` and `rc=N` behave as before.
- **LLM model per call.** New `model` column in the audit table: the model that made the call, when the client says so (`tools/call` `_meta` or `FASTEXEC_MODEL`). `fastexec stats --model <id>` isolates one model — the same conversation can carry several (planner + executor).
- **Release guard.** `tools/release` refuses to build from a dirty tree or from a commit that is not published; `-force` overrides.
- **No "FastExec updated" notice.** The tray balloon and the monitor banner shown after an automatic update are gone.

## v0.9.11 - 2026-12-05

- **Repo-wide BM25 section search (`read_file`, `code_graph`).** `read_file` with a local directory and `query=` now searches every file in the repository and returns the best-matching sections as `file:line`, and `code_graph` falls back to the same BM25 index when a name lookup finds nothing.
- **Two-level workspace RAG router (`Root -> Repo`).** A workspace query is routed to the right repository's index by name/pattern, with a `pattern -> BM25` fallback and a second `.md` chain hint, so the search lands where the content lives.
- **Adaptive 3-layer `tool_mode` (`full`/`compact`).** `tool_manage` now takes a closed enum for `tool_mode` and accepts both object and string `params`, trimming the tool surface without mutating `tools/list` (prompt-cache stable).
- **Honest RAG & incremental savings telemetry.** `CatRAG` savings are reported as estimates (`exact=false`), and measured incremental `job` dedup and await-poll savings are tracked in `fastexec monitor` and `fastexec stats`.

## v0.9.10 - 2026-12-04

- **Job anti-polling (`wait_ms` + automatic wait on `status`/`tail`).** Added optional `wait_ms` (clamped to `45s`) to `job` and automatic 15 s blocking wait when the same caller polls `status` or `tail` on a running local job within 25 s, cutting empty polling round trips.
- **In-turn post-edit verification (`edit_file(..., verify="affected"|"test"|"build")`).** Runs the edited package's tests or build (Go, TypeScript, Python, Zig, C#) inside the same `edit_file` turn, compacting failures with `compactBuildOutput` and appending `[verify] PASS (...) | ready to stop.` to curb post-edit termination lag.
- **Context inlining in `read_file` (`inline_deps`).** Automatically appends a compact `--- inline_deps (N) ---` footer (capped at 8 declarations / 2 KB) with referenced sibling types and functions on `symbol=`, `ranges=`, and short slices (<= 200 lines) without mutating the returned file text.
- **Expanded `exec` nudges & Monitor/Stats telemetry.** Added standalone `grep`/`rg`, `cat`/`head`/`tail`, `find`, and `ping`/`sleep` nudges in `exec`, plus estimated (`Exact: false`) savings tracking for `poll`, `verify`, and `inline` in `fastexec monitor` and `fastexec stats`.
- **Metadata leak protection (security fix).** `antiDriftReminder` no longer attaches to `read_file` payloads, and `write_file`/`edit_file` now strip accidentally copied FastExec control headers/footers (`[FastExec RepoMap]`, `[FastExec Reminder ...]`, `[FastExec Hint]`, `--- inline_deps ---`) before writing to disk.
- **Updated LLM documentation.** Synced `README.md`, `llms.txt`, and `llms-full.txt` through `v0.9.10`.

## v0.9.8 - 2026-12-03

- **Restored clean Monitor ring & chart.** Removed the pessimistic/base/optimistic visual overlays from the hero ring and Tokens chart (the `Range` line remains available in CLI `fastexec stats --measure`).

## v0.9.7 - 2026-12-03

- **Visual Pessimistic / Base / Optimistic range on the hero ring & chart.** The main Monitor ring now renders a dual-layer arc (solid bright green = proven measured floor, soft green = estimated ceiling) with `piso X%` inside the ring and 3 range pills; the Tokens chart adds a dotted **pessimistic (measured)** curve, dual-shaded band, and 3 full-width range cards.

## v0.9.6 - 2026-12-03

- **Monitor Settings UX copy:** Explained the concrete value of auto-installing LSPs (instant compile/type validation on `edit_file`, cascade renames across files, and type-exact `callers`/`def` in `code_graph`) and clarified that concise-mode toggles apply immediately on the next tool call without restarting AI apps.

## v0.9.5 - 2026-12-03

- **Monitor — Settings panel (`/api/settings`).** Configure `concise_output`, `concise_level` (`Lite | Normal | Ultra`), `auto_update` (`Install | Notify | Off`), and `lsp_auto_install` directly from the local Monitor UI (PT/EN), with env-var override indicators.
- **4-trigger Anti-Drift reminder in MCP.** Automatically injects a ~25-token turn-suffix reminder (preserving prompt-cache prefix) on conversation start, live Settings changes (no harness restart needed), behavioral drift (5+ consecutive `exec` calls or 2+ nudges/guards), or long sessions (20+ calls / 20m pause), with an 8-call cooldown and never on errors or images.
- **Diff-on-reread in `read_file`.** When a previously read file changes in a localized region (<=20% of lines, <=40 lines), `read_file` returns only the `-old / +new` hunk while updating the cached SHA-256; repeating the call returns the full file on demand.
- **Smarter `code_graph` & automatic `read_file` directory routing.** Added `code_graph(action="search", query=...)` (<2 ms SQLite lookup across symbols, HTTP `route`s, `env` vars, and `implements`/`extends`), `path`/`dir`/`repo` aliases for `repo_path`, and automatic routing of symbol-like `read_file(path=<dir>, pattern=...)` queries to `code_graph` with zero disk scans.
- **`edit_file`: `occurrence` (1-based) and `replace_all`.** Ambiguous targets still refuse safely by default, now supporting explicit `occurrence=N` or `replace_all=true` (both top-level and inside `edits` batches).
- **Exact savings cap & error-margin range.** Fixed multi-stage double-counting (`sum(measured) <= max(size_before) - finalBytes`), deduplicated identical savings rows, dropped redundant stage savings when `dedup` fires, and added **Pessimistic (measured floor) / Base (50% est.) / Optimistic (ceiling)** ranges to `fastexec stats --measure` and the Monitor Tokens panel.

## v0.9.4 - 2026-12-03

- **Anti-drift `UserPromptSubmit` hook for Claude Code (`fastexec hook claude-prompt`).** Installed alongside `PreToolUse` via `fastexec setup --deny-native` (and cleanly removed by `--allow-native`), injecting a ~18-token turn-suffix style reminder (normal/lite/ultra, respecting `concise_output: false`, `"stop caveman"`, and `"normal mode"`) without invalidating the prompt-cache prefix.
- **Instruction-file bloat audit in `fastexec context`.** Now scans `~/.claude/CLAUDE.md`, `~/.gemini/GEMINI.md`, `~/.config/opencode/AGENTS.md`, `~/.codex/AGENTS.md`, and workspace `CLAUDE.md`/`AGENTS.md`/`GEMINI.md`, flagging files > 2 KB paid on every turn and pointing to the `compress` MCP prompt.

## v0.9.3 - 2026-12-03

- **Chain of Draft (CoD), Code-First, anti-sycophancy, and anti-ambiguity in MCP `initialize` instructions.** Default (`normal`), `lite`, and `ultra` concise instructions now direct models to reason in terse notes (`file:line -> cause -> fix`), show changed lines instead of whole files or echoed tool output, avoid flattery/hedging, challenge flawed premises directly, and ask one direct question when critical requirements are missing.
- **New `lite` concise level (`concise_level: "lite"`).** Keeps normal grammar while enforcing zero ceremony/sycophancy, <=3-sentence explanations, and CoD + Code-First (also available via the `terse` MCP prompt).

## v0.9.2 - 2026-12-03

- **Dart LSP (`dart language-server`) in the LSP catalog.** Flutter/Dart projects with `pubspec.yaml` now automatically discover the built-in `dart language-server --protocol=lsp` from the Dart/Flutter SDK for exact diagnostics and semantic navigation (`fastexec lsp doctor`).
- **Directory grouping for large `git status --short` / `--porcelain` outputs.** When a short git status lists 30+ paths and grouping yields net byte savings, paths are grouped by directory (`dir/ (N): M:a.dart ??:b.dart`) without hiding any file (`--raw` returns the original lines).
- **Pure-Go `.pdf` text extraction in `read_file`.** Reading local `.pdf` files (<= 10 MB) extracts plain text from uncompressed and `FlateDecode` streams with `start_line`/`end_line` slicing and `pattern` search, zero external dependencies.
- **Updated LLM documentation.** Synced `llms.txt` and `llms-full.txt` through `v0.9.2`.

## v0.9.1 - 2026-12-03

- **Tighter PowerShell nudge matching.** PowerShell/cmd hints (`Get-Content`, `Select-String`, `findstr`, `Get-ChildItem -Recurse`, `type`) now require an actual PowerShell/cmd stage and skip `git commit`, `fastexec handoff`, `gh`, and `echo`, eliminating false positives on quoted text arguments.

## v0.9.0 - 2026-12-03

- **Dart & Flutter support across `code_outline`, `code_graph`, and build compaction.** Added `.dart` language scanning (`class`, `mixin`, `extension`, `enum`, `typedef`, methods/functions, imports/exports/parts) and `flutter`/`dart` (`test`, `analyze`, `build`, `compile`, `pub`) output compaction preserving all `.dart:line` diagnostics.
- **Gradle & Maven build compaction.** `gradle`/`gradlew`/`mvn`/`mvnw` outputs now drop progress chatter (`> Task :`, `[INFO]` boilerplate) while keeping every error, warning, and final build verdict.
- **PowerShell CLIXML cleaner & `journalctl` prefix compaction.** `#< CLIXML <Objs...>` stderr blobs from Windows PowerShell are decoded into clean human error lines (~85–95% smaller), and `journalctl` logs with >= 5 lines from the same `host unit[pid]:` deduplicate the repeated prefix into a single header line.
- **PowerShell nudges in `exec`.** Added concise hints steering `Get-Content`/`type C:\...`, `Select-String`/`findstr`, and recursive `Get-ChildItem` to `read_file`, `code_graph`, and `file_ops`.
- **More `edit_file` parameter aliases.** `old_text`/`new_text` and `old`/`new` now work both at top level and inside `edits: [...]` batches, eliminating unnecessary parameter-name retries across LLMs.
- **Remote Windows hosts supported for file operations.** Hosts configured with `"os": "windows"` or a Windows `cwd`, as well as ad-hoc IP/DNS targets, are no longer blocked as Linux when passing `C:\...` paths to `get_file`/`put_file`/`read_file`.

## v0.8.9 - 2026-12-03

- **Broader AI client auto-detection & setup.** `fastexec setup`, `fastexec doctor`, and the graphical wizard now also detect, register, verify, and undo **VS Code / Copilot** (`servers` in `mcp.json`), **Windsurf** (`~/.codeium/windsurf/mcp_config.json`), and **OpenCode** (`~/.config/opencode/opencode.json`), and auto-create empty MCP configs when Cursor, Antigravity, Windsurf, or VS Code folders exist without a config file yet.
- **Clearer "fully quit & reopen" instruction after setup.** Both the setup wizard and CLI now explicitly remind users to fully close and reopen their AI apps (including right-clicking the Claude Desktop tray icon → **Quit**, since clicking **X** only minimizes it).
- **Fixed ` ×2` inflation on trailing blank lines.** Consecutive empty/whitespace-only lines in `cleanOutput` now collapse to a single blank line instead of appending ` ×N` (which previously added 4 UTF-8 bytes to replace a 2-byte newline).

## v0.8.8 - 2026-12-03

- **Auto-update no longer blocked all day by long-running jobs or laptop sleep.** When a newer release is available while background dev servers (`dotnet run`, `adb`, watchers, etc.) keep `daemon.Idle()` false, the updater now swaps the verified binaries on disk safely without interrupting running jobs and defers the daemon restart until the daemon becomes idle (or the next reboot/launch). Both the update and usage loops also use wall-clock checks so laptop sleep/hibernate never freezes their timers.
- **Anonymous usage reports no longer wait for `daemon.Idle()`.** Sending a 1 KB gzip summary never restarts the daemon or touches running jobs, so reports now go out on schedule even when long-running jobs are active.

## v0.8.7 - 2026-12-03

- **Faster automatic updates.** The background updater now runs its first check 2 minutes after daemon startup (down from 10 minutes) and re-checks every 4 hours (down from 24 hours), so short sessions and long-running daemons pick up fixes promptly.
- **Same-day anonymous usage snapshots.** Anonymous usage reporting now sends an initial check 2–5 minutes after startup (down from 30–90 minutes) and includes a partial snapshot of the current UTC day on fresh installs, version upgrades, or every 6 hours (strictly within the server's 4/day limit).

## v0.8.6 - 2026-12-03

- **Claude Code `--deny-native` / `--allow-native` via cross-platform `PreToolUse` hook.** `fastexec setup --deny-native` installs a zero-dependency `fastexec hook claude-pretool` handler in `~/.claude/settings.json` that redirects Claude Code's built-in `Bash`, `Read`, `Edit`, `MultiEdit`, `Write`, `Grep`, and `Glob` to their FastExec equivalents with short guidance (while automatically allowing `.pdf` and `.ipynb` reads natively and preserving any existing user hooks). Reversible anytime with `fastexec setup --allow-native` and reported by `fastexec doctor`.

## v0.8.5 - 2026-12-03

- **Accurate net savings accounting (no phantom savings when footers inflate output).** MCP telemetry now reconciles measured savings (`clean`, `shrink`, `cut`, `group`, `readcap`) against the exact final payload sent to the model: if footers, hints, or auto-remediation notes make the final output larger than or equal to the original, the saving is dropped; if they partially offset it, `size_after` and `bytes` are adjusted to the true net gain.
- **Leaner build compaction with net-gain guard.** Build/test compaction (`go test`, `dotnet build`, `npm test`, `tsc`, `cargo`) now uses a shorter footer, skips compaction when `body + footer` would not be smaller than raw output, and omits the spill-file footer when it would erase the net byte savings.

## v0.8.4 - 2026-12-03

- **Tray "Open savings window" always works.** Clicking the tray icon or **Open savings window** now restores and focuses an already-open/minimized Monitor window via Win32 `EnumWindows`/`SetForegroundWindow`; if no visible window is found (e.g. hidden tab or stale SSE connection), it opens a fresh window instead of silently doing nothing. Monitor SSE also exits immediately on write error so stale clients never linger.
- **Instant syntax validation on write/edit for more formats.** Added zero-dependency Layer 1 validation for `.xml`/`.svg`/`.csproj`/`.xaml`/`.plist`, `.toml`, `.css`, `.html` (`<style>`, `<script type="application/json">`, and JS `<script>` skipping template `{{...}}`), and `.sql` (SQLite syntax errors only, ignoring `no such table`), plus fixed new-file validation in `write_file` for `.json`/`.yaml`.

## v0.8.3 - 2026-12-03

- **Directory text search inside `read_file`.** Passing a directory to `read_file(path=<dir>, pattern=<regex>)` runs a pure-Go search skipping `.git`, `node_modules`, `vendor`, binaries, and images, grouped by file (`L<n>: ...`) with zero extra schema tools.
- **Native MCP image content blocks in `read_file`.** Reading `.png`, `.jpg`, `.jpeg`, `.webp`, or `.gif` (up to 10 MB) now returns an official MCP `{type: "image", data, mimeType}` block instead of corrupted binary text.
- **Lossless JSONL/NDJSON → TOON compaction.** `shrinkJSONTable` now also compacts uniform or semi-uniform JSONL streams (e.g. `slog`, `journalctl -o json`, >= 4 lines) into TOON (`rows[N]{col1,col2,...}:`).

## v0.8.2 - 2026-12-03

- **Lossless TOON (Token-Oriented Object Notation) for tabular outputs.** `sql` (SQLite local/remote and DuckDB), `docker_ps`, and uniform JSON arrays in `exec` (`shrinkJSONTable`) now emit compact TOON (`rows[N]{col1,col2}:`) instead of repeating keys on every row, cutting ~30–55% of tokens while recording real savings in `CatShrink`.

## v0.8.1 - 2026-12-03

- **Broader nudge coverage for shell workarounds.** `detectNudge` now catches inline Python/Node SQLite/DuckDB scripts (`import sqlite3`, `duckdb.connect`), `docker ps` / `docker logs`, inline file read/write scripts (`open(...).read()/write()`, `readFileSync`/`writeFileSync`), and `wsl` `grep`/`rg` on Windows mounts (`/mnt/[a-z]/`), returning short, ready-to-run tool calls instead.

## v0.8.0 - 2026-12-03

- **Semantic onboarding in MCP `initialize` + prompt-cache stability.** MCP `initialize` instructions now always include a compact workflow guide (`code_graph` → `code_outline` → `read_file` → `edit_file`), concatenated with `concise_output` when enabled, and locked byte-for-byte by tests so provider prompt caches stay warm.
- **Monitor — Code Graph view & collapsible repo maps.** Added the **Graph** view (`/api/graph`, `/api/graph/repos`, `/api/graph/map`) showing semantic adoption vs local `grep`, missed-opportunity feed, and a paginated collapsible list of every indexed repository graph (lazy single-SVG expansion, LRU topology cache, and live in-place pulse animations).
- **Actionable graph hints & performance hardening.** Graph auto-remediation and search hints now emit ready-to-call `code_graph(...)` snippets; SQLite telemetry pools use bounded DSN `cache_size` and `wal_autocheckpoint`; hot-path regexes are precompiled.

## v0.7.9 - 2026-12-02

- **The live map's session column, laid out right.** Opening an app in the live map now reflows the map (apps →
  sessions → FastExec → machines) instead of stacking the sessions over the core node; each session is labelled by
  recency, and the busiest four are shown.
- **The code graph keeps itself in shape.** The nightly cleanup now also drops dead indexes: a repository no longer
  on disk (only when its volume is still present, so an unplugged drive or a missing share erases nothing) and a
  stale temp/scratch folder untouched for 7 days. `fastexec graph prune` runs it by hand.
- **More calls to the code graph.** A search for a bare symbol name now comes back with a hint pointing to
  `code_graph` (`callers`/`impact`) instead of reading files, and broad searches mention it too.

## v0.7.8 - 2026-12-02

- **The live map shows each app's sessions.** Clicking an AI app in the live map opens a column with the
  conversations that app ran in the last 24 h, one node each, and clicking one narrows the calls to that session.
  FastExec already recorded the conversation id some clients send (Antigravity, OpenCode/Codex) as `conversation`;
  this only draws it. Clients that send no id (Claude Desktop) show no sessions: their conversations and sub-agents
  cannot be told apart.

## v0.7.7 - 2026-12-01

- **Nothing left out is lost.** When an output is shortened by leaving lines out (per-command filters, git progress,
  folded log lines, `dir` headers, build/test compaction), the original output is saved to a file (secrets masked,
  kept 24 hours) and the answer ends with its path and a ready `read_file` call to search it. Before, build/test
  compaction only offered running the command again with `--raw`, and the v0.7.6 filters offered nothing. Lossless
  regroupings (search results by file, JSON as a table) do not need it and add nothing, and neither do removals smaller
  than the pointer line itself (a `dir` header, three lines of git progress).

## v0.7.6 - 2026-12-01

Output compaction techniques studied in [rtk](https://github.com/rtk-ai/rtk), reimplemented with FastExec's rule that
an error is never hidden:

- **Search and diagnostic lists grouped.** `grep -rn`, `rg`, `git grep`, `findstr /s /n` and compiler/linter lists
  print the path once per file, or a line found in many files once with all its places; a folder shared by every path
  is printed once on top. Nothing is dropped (about 30% smaller).
- **Repeated log lines folded.** In `journalctl`, `adb logcat`, `docker`/`kubectl logs`, `tail` and other logs, each
  repeated message is shown once where it first appeared, with how many more times it came and when the last one was.
- **git push/pull/fetch/clone/commit that worked** drop the transfer progress; refs, links sent by the server (e.g.
  "create a pull request") and the summary stay. A long per-file list becomes its first lines and a count.
- **`dir`** drops the volume header, the `.`/`..` entries and the per-folder counts; the final totals stay.
- **Per-command filters**, built in (pip, apt, npm/pnpm/yarn install, go get, docker pull/build, make,
  terraform/tofu, ping) and your own in the config file (`"output_filters"`). Each built-in filter carries its own
  tests. Filters only act on commands that succeeded and are not pipelines, never remove a line that looks like an error
  or a warning, and never leave the answer empty.

## v0.7.5 - 2026-12-01

- **Anonymous usage reports.** Once a day, when nothing is running, FastExec sends a small anonymous summary (calls,
  failures by class, timings and savings per tool; version and OS) so the next versions fix what fails most. Never
  commands, outputs, paths or names. `fastexec usage show` prints exactly what is sent; `fastexec usage off`, the
  switch in the window (Data → Adjust), `"usage_reports": false` or `DO_NOT_TRACK=1` turn it off. See the README.
- **`fastexec doctor context`: what each conversation carries before your first message.** Lists, per AI app, the
  MCP servers, skills and instruction files, the tokens each one costs in every conversation, and how often each was
  used in the last 30 days (Claude Code logs). Ends with what is never used but always paid.
- A command without `host` that only mentions a Windows path inside single quotes or with escaped backslashes (text
  for a file, not a target) no longer moves to the local machine.

## v0.7.4 - 2026-12-01

- **The savings window always shows the version you run.** It now lives at a fixed local address. After an update,
  the tray icon restarts even with the window open; the open window reconnects to the new icon by itself and, seeing
  a different build, reloads with the new interface. (Before, an open window kept the old version until sign-in.)

## v0.7.3 - 2026-12-01

- **Every call's output in the window.** Opening a call (live view or "Where it comes from") shows the output as the
  command printed it next to the exact text the model received. The texts are kept on your computer only, masked for
  secrets, compressed in a file of their own (`outputs.db`) and erased with the call detail (14 days by default).
  "Keep the text" off in Data stores none (and erases what is there).

## v0.7.2 - 2026-12-01

- The savings window is served by the tray icon; when FastExec is updated, the icon now restarts itself (as soon as
  the window is closed), so the window never stays on the old version until the next sign-in.
- Taskbar icon: the window now gives the taskbar a PNG icon (an SVG left the generic globe there).
- Version and build shown apart: `fastexec version` prints `fastexec v0.7.2 (build 1a2b3c4)`, and the window footer
  shows the version and the build side by side.
- The live call detail shows the whole command.

## v0.7.1 - 2026-12-01

- Savings window, "Where it comes from": each recent call opens one more level with the whole command and, for a cut
  output, the original output next to what the model received (the lines left out in grey). Commands are now kept up
  to 1000 characters (they were cut at 120); like all call text, they follow the retention period.
- Live view: an open call no longer redraws (and blinks) every time a new call arrives; the list below the map
  redraws only when its calls change.
- `edit_file`: turning a function into a variable that points to a new function (the old name kept on purpose) is no
  longer taken as a rename of every caller.
- `exec` on Windows: single quotes inside a double-quoted argument (a commit message) no longer send the line to
  bash, and the WSL launcher (`System32\bash.exe`) is never used as Git Bash.
- The tray icon is not restarted by isolated copies (`FASTEXEC_NO_TRAY`).

## v0.7.0 - 2026-12-01

- **Automatic updates.** Once a day FastExec checks this repository's latest release, downloads it, waits until
  nothing is running and swaps the file, keeping the previous one as `fastexec-old`. Releases are signed: a file
  without a valid signature, an older version or a SHA-256 mismatch is refused. The tray icon and the window say when
  to reopen your AI apps. `fastexec update [--check]` does it by hand; `"auto_update": "notify"` or `"off"` changes
  the default (`"install"`).
- The savings window shows the version and the update setting at the bottom.

**Updating from v0.6.0 or older:** those versions do not update themselves; install v0.7.0 once (installer or the
prompt in the README) and the next versions arrive on their own.

## v0.6.0 - 2026-12-01

- **New savings window.** It starts with only what matters (tokens saved, percentage, cost, time, failures avoided,
  what is happening now) and opens deeper levels only where you click. Black and green, light animations that stop
  when the window is hidden or when Windows asks for reduced motion. Portuguese or English, one click to switch.
- **Live map.** AI apps, FastExec and every machine it reaches, with a pulse on each call, per-minute gauges and the
  latest calls; click a machine or a call for its detail.
- **Data retention.** Call text is kept 14 days by default (7/14/30/90 in the window, `"retention_days"`), per-call
  numbers 180 days, then a daily summary forever, so "All time" stays right. `"keep_command_text": false` stores no
  command or error text. Cleanup runs daily at 03:00. Before this version the statistics grew without limit.
- **App icon.** The same green bolt in the window, the taskbar, the tray and on `fastexec.exe`.

## v0.5.0 - 2026-12-01

- **Shorter answers by default.** FastExec gives connecting clients a short set of response rules (answer first, no
  filler; code, commands, paths and errors exact; full sentences for warnings and irreversible steps).
  `"concise_output": false` turns them off; `"concise_level": "ultra"` is the shortest form.
- **Ready-made prompts:** `commit`, `review`, `compress` (shrink CLAUDE.md and other memory files, with a backup),
  `investigate`, `patch`, `refactor`, `build`, `verify` and `terse`.
- **Accurate counting.** Tokens per byte and prompt-cache re-reads are measured on your own Claude Code session logs
  (locally, daily; `fastexec stats --calibrate`); the cost of a removed token includes its re-reads. A file slice
  counts at most what a plain read returns. The savings window has a **Details** section with the full measurement.
- **Tray icon that stays.** It waits for the taskbar at sign-in, puts itself back if Windows drops it, shows on the
  taskbar instead of the hidden area once, and is reopened by FastExec if it closes (not after you choose Quit).
- **C# projects restore themselves** the first time the language server needs them; **pytest** output is compacted
  like the other test runners.
- **Fixes:** a late compiler check is delivered only to the conversation that made the edit; past fixes are suggested
  only for the same program; `stats --measure` and `stats --corpus` are in English.

## v0.4.1 - 2026-12-01

- **Language servers install themselves.** On a new machine, the first time a project needs a missing server (gopls,
  typescript-language-server, pyright, csharp-ls, bash, JSON, YAML, rust-analyzer, zls), FastExec installs the pinned
  version in the background, once, and the next calls are type-exact; edits get the compiler's verdict right away.
  Missing toolchains (Go, Node.js, .NET SDK) are named with the command that installs them. Off with
  `"lsp_auto_install": false` or `FASTEXEC_LSP_AUTO_INSTALL=0`.
- **.NET runtime without an SDK** is now reported as missing the SDK instead of failing inside `dotnet tool install`.
- **All edit and check messages in English** (`✓ compiles`, `types not checked`, `late check`, format notes).
- **Episodic memory only suggests real fixes:** a past fix is offered only for the same program and a similar command,
  and never for commands run without a project folder.
- **No machine-specific defaults:** no built-in paths for language servers or the .NET SDK; use `FASTEXEC_LSP_HOME`,
  `FASTEXEC_LSP_PATH` or `"dotnet_sdk"` in the config file for portable installs.

## v0.4.0 - 2026-12-01

- **IDE layer:** episodic error→fix memory, a live repository map and multi-file session rollback.
- **More syntax checks after edits:** YAML and PowerShell join the layer-1 checks.
- **Language servers on Windows:** npm `.cmd` shims work, TypeScript is pinned to 5.8 for `tsserver`, shell/JSON/YAML servers are pinned, plus a smoke test, a `doctor` IDE check and `setup --ide`.
- **Large JSON reads:** reading a `.json` file over 32 KB whole returns a compact schema preview first.
- **Optional `deploy_guard` (off by default):** blocks running deploy scripts by hand on protected hosts and paths, and backup copies of builds; reading, searching and editing stay allowed. Your pipeline unlocks it with the `FASTEXEC_DEPLOY_GATE` variable or a short-lived `gate_file`; `allowed_paths` lists exceptions.
- **Windows:** child `dotnet` and `tsc` processes no longer open console windows.

## v0.3.0 - 2026-11-27

- **Lossless structured shrinking (`shrink`, Measured):** automatically compacts homogeneous JSON arrays (≥ 4 scalar objects) into pipe-delimited tables, strips `(use "git ...")` boilerplate from `git status`, removes redundant `index`/`diff --git` headers from `git diff`, compacts verbose `git log` commit headers, shortens 64-char IDs in `docker ps`/`images`, drops 100%-empty CSV columns, and folds consecutive identical-template log bursts while preserving errors/warnings and code/diffs.
- **Built-in BM25 section search (`read_file(query=...)`):** ranks Markdown sections (`#`/`##`/`###`) or 30-line blocks with BM25 (including accent folding) within an 8 KB budget, returning exact line ranges; `read_cap` footers now suggest `query='keywords'` directly.
- **Symbol-relative editing (`edit_file(symbol=..., position='before'|'after')`):** inserts new functions, methods or fields directly before or after an existing AST declaration without sending surrounding context blocks.
- **Shell file-read guard expanded:** `powershell -Command "Get-Content '...'"` and `cmd /c type "..."` pure file reads are now unwrapped and routed to native `read_file` (with `read_cap` and `read_dedup`), leaving pipelines untouched.
- **Optional embedded concise-output mode (`concise_output`):** when enabled in `~/.fastexec/config.json` (or `FASTEXEC_CONCISE_OUTPUT=1`), FastExec emits terse response rules in the standard MCP `initialize` `instructions` field across all MCP clients (Claude Desktop, Claude Code, Antigravity, OpenCode, Cursor) without external plugins.
- **More accurate savings panel:** prevents `CatSlice` double-counting when opening spill files, exposes `Measured` vs `Estimate` split and `Cut spills` recovery summary in `SavingsReport` and the monitor UI, adds the `Structured shrink` category, and shows an optional separate Caveman output card when `~/.claude/.caveman-history.jsonl` is present.

## v0.2.0 - 2026-11-27

- **Recoverable output cuts with secret redaction.** Truncated command/tool outputs now persist the redacted full text to a local spill file and return the exact `read_file` call (line range or regex pattern) to inspect any omitted section without re-running the command.
- **Full background job lifecycle on Windows and Linux.** `job` adds idempotent starts, race-safe local job metadata, byte-safe log cursors and replay, Linux `systemd` lifecycle support, and 12-second auto-wait for short commands. Long pure pauses (`sleep`) and silent loopback ping waits are promoted to background jobs automatically.
- **Session-wide read and command deduplication.** Identical repeated `read_file` and `exec` outputs (including spilled large outputs) are replaced with a compact stub for the entire session, cutting redundant context growth.
- **Multi-language syntax checking after edits.** Post-edit syntax checks now cover JSON (with duplicate-key and format hints), TypeScript (`tsc --noEmit` plus project-level `tsc` fallback when no language server is attached), JavaScript, Zig, Shell, and Python (best-effort by installed toolchain), with column pointers.
- **Better `code_graph` and actionable edit validation.** `code_graph` exposes resolution basis and separates interface implementers; `edit_file` validates parameters up front and returns actionable refusal diagnostics instead of opaque misses.
- **Privacy, telemetry and MCP metadata.** Credentials in telemetry, handoffs and spill files are masked before persistence; UTF-8 boundaries are preserved on cuts; `file_ops` `list` caps at 400 entries; `handoff save` returns a short confirmation; MCP `initialize` reports the actual build version; telemetry tracks build, client, invocation identity and explicit outcomes, plus switchback A/B measurement (`stats --measure`).
- **Local SQLite and Windows transport fixes.** SQLite queries on local Windows run in-process; drive paths without an explicit host route locally; older Windows `server-exec` receives native PowerShell lines.

## v0.1.2 - 2026-11-13

- **Tests that cover the file.** The first edit of a code file ends with one line naming the test files that cover it and
  the command that runs only them (`dotnet test --filter ...`), so a model does not run the whole suite or write its own
  harness. Found by file name; when no test carries the name, FastExec follows who uses the type (code index first, a
  bounded text scan otherwise). Same language only, and a generic name such as `main` or `index` matches only in the same
  folder. Silent when nothing is found.
- **Numbered slices.** `read_file` with `start_line`/`end_line`, or `ranges` of at most 200 lines, returns each line
  numbered, so an answer such as `file.cs:305` quotes the line it was shown instead of counting from the top of the slice.
- **`code_outline` suggests names.** Asking for a symbol that is declared nowhere lists up to five declarations of the
  index with a similar name (`LoggerLevelOverrideMap` points at `LevelOverrideMap`) instead of only "no declaration".
- **Rename by script.** A `sed`/`perl` command that renames a member (`s/Old(/New(/g`) is answered with the language
  server's rename plan, and a rename reports `✓ compila` only when every changed code file was checked by the compiler.
- **Windows quoting.** `cmd /c` command lines with quotes (for example `findstr /C:"x"`) reach `cmd.exe` untouched, which
  removes a false "no match".
- **Daemon on Windows.** `server-exec` for Windows builds again with Zig 0.13 (a type that only exists on POSIX broke
  the build since 8 Nov); the release now ships `server-exec-windows-amd64.exe` next to the Linux ones.
- C# benchmark follow-up in `benchmark/` (see the README there).

## v0.1.1 - 2026-11-12

- Exact code navigation through language servers (Go and C#): definitions, callers, impact of a change and rename, with a clear fallback to the by-name index when the project is not loaded. `fastexec lsp doctor` checks the .NET SDK, `global.json` and restore; `fastexec config set dotnet_sdk <folder>` points to a portable SDK.
- Build and test output (`go`, `dotnet`, `npm`, `cargo`, `tsc`) is compacted: errors and warnings stay, progress and passing tests go; repeated warnings collapse into a count (also for localized `dotnet` messages).
- Folder listings leave out `.git`, `obj` and `bin` with a note; `edit_file` answers with a short summary instead of echoing the file.
- The code index is built in the background; the savings window shows the cumulative curve.
- Benchmark method and raw results in `benchmark/`.
- Installer with a live window: progress, log, checks, FastExec-only mode and Undo.
- `read_file` decodes Windows-1252 and UTF-16 text; `edit_file` writes it back in the original encoding.
- `code_graph` callers: names the calling class and separates same-name methods of different types.
- File operations and session notes moved to on-demand modules, so the default tool list is smaller.
- On Windows, PowerShell command lines with escaped quotes run without a `cmd.exe` layer in between.
