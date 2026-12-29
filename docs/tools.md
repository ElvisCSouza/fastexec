# Tools

[← Documentation](README.md)

The assistant sees 8 core tools, each with a description rich enough for the model to use it well from the first call,
plus on-demand modules called through `tool_manage(action="call")`. The tool list never changes mid-session, so the
provider's prompt cache stays valid.

## Core tools

| Tool | What it does |
|---|---|
| `code_graph` | Callers, definitions, refactor impact and search from an incremental code graph: exact through the language server where there is one (Go, TypeScript, C# and others), by name otherwise. Functions, types, methods, variables and constants |
| `code_outline` | Declarations of a file, or where a symbol is declared across a folder |
| `read_file` | Whole file or a slice: `symbol` (syntax tree), `ranges` (`'10-40,90-120'`, `'-50'` = last 50 lines), `between` (from one text to another), `pattern` (regex), `query` (BM25; on a folder, `limit` asks for up to 50 results, see [Searching a folder](#searching-a-folder)). A slice that starts or ends inside a comment grows to the whole comment and the code it explains. Folders (list, find by name, `**/*.{ts,tsx}` included, search), images and PDFs too, on this computer or on a remote Linux host |
| `edit_file` | Exact replacement, several changes at once (`edits`, all or nothing), a whole block by its first and last line (`from`/`to`), or a whole function by name (`symbol`). Keeps line endings and encoding. Every edit is checked (see below) |
| `write_file` | Create a file; an existing one can be updated by sending only the changed parts |
| `exec` | Run builds, git writes, programs and remote commands (`command` or shell-free `argv`) |
| `job` | Work that outlives the call. `start` waits for a command that ends (35 s, or over two minutes in clients that allow it) and returns the result itself; servers and watch modes return at once. `wait`, `status`, `tail`, `stop`; without an id, the job just started or the only one running. When a job ends, the next answer says so |
| `tool_manage` | List, search and call the modules below |

With `finish` turned on for a repository, a 9th tool closes the work in one call (see [Repositories with finish](#repositories-with-finish)).

## Modules

| Module | Tool | What it does |
|---|---|---|
| `files` | `file_ops` | `list`, `copy`, `move`, `delete`, `mkdir` without a shell; `path` takes a list, and `ops=[{action,path,target},...]` does several at once. `insert_value` copies a secret between files without showing it (see [Moving a secret](#moving-a-secret)) |
| `handoff` | `handoff` | Save, list, search and read session notes for the next session (no model involved, secrets masked) |
| `sql` | `sql` | SQLite and DuckDB queries, result as a compact TOON table; in SQLite, a wrong table or column name comes back with the ones that exist |
| `http` | `http` | HTTP calls with a session per address (see [HTTP with a session](#http-with-a-session)) |
| `stack` | `stack` | The project's dev environment in one call (see [Dev environment](#dev-environment-stack)) |
| `hosts` | `ping`, `get_file`, `put_file` | Latency to the configured machines and file transfer |
| `docker` | `docker_ps`, `docker_logs` | Compact container status and logs |

Call example: `tool_manage(action="call", tool="sql", params={"database": "app.db", "query": "SELECT ..."})`.

## What FastExec does so the model does not have to

**Every edit is checked.** After `edit_file`/`write_file` on code, FastExec runs the syntax check at once and, in the
background, the type check, the build and the tests of what changed. A failure comes in the edit reply or in the next answer
of any tool, and a language FastExec cannot check is answered with `not checked`. The model is told never to build or test to
check its own work, and a manual build or test of a module that passed and has not changed is not run.

**A failed job says why.** When a local job ends with an error, the reply brings the failed tests, panics and compiler errors found
anywhere in its log, with the line where each one is, and then the last lines.

**Formatting.** Go (`gofmt`) and Zig (`zig fmt`) files are formatted on save. In other languages the repository's own
formatter runs when the repository declares it (a `prettier`, `ruff`, `black` or `clang-format` config in the tree) and
it is installed; a repository without a formatter never gets a style change it did not ask for.

**References follow a rename.** Changing the name in the declaration updates and checks its callers through the language
server, also when the same call brings other changes or edits other files. Changing the name in one use changes only that use. A changed signature
lists the uses that may need an update.

**Imports.** A missing import is added and an import that lost its last use is removed, when the language server says so.

**Output shaped for the model.** Noise is removed, repeated lines are folded, tables come back as TOON
(`rows[N]{col1,col2}:` — SQL results, JSON arrays, aligned tables from PowerShell, `psql` or `sqlite3 -column`, and
PowerShell `Key : Value` lists), and a huge output is cut with the exact call that reads the rest. See
[How it works](how-it-works.md).

**A symbol search is answered from the graph.** A `grep`/`rg`/`git grep` for one identifier with a long result is
answered with the exact definition and uses, without comments and strings that only mention the name; `--raw` keeps
the text search.

## Guards

Some shell habits cost tokens and fail often. FastExec does what the model meant when it can, and otherwise refuses before
anything runs and answers with the call that does the same job.

| The model tries | FastExec answers with |
|---|---|
| Reading a file through the shell (`cat`, `Get-Content`, `type`, script slices) | A simple read is served by `read_file` directly; slices go to `read_file(ranges/between/pattern)` |
| Editing files through the shell (`Set-Content`, `sed -i`, redirection, a script written just to edit) | The command runs and the files it changed are checked like an edit: what changed, errors, tests, damage undone. Refused only when the files cannot be told in advance, or with `"shell_writes": "refuse"` |
| Calling an API from the shell (`Invoke-RestMethod`, `Invoke-WebRequest`, `curl`, `wget`, a one-line python/node request) | The ready `http` call for that URL. Downloads to a file, installers piped to a shell, file uploads and remote hosts stay allowed |
| Building or testing to check an edit that already passed | Nothing runs; the check already happened |
| Running git in a repository locked for `finish` | `finish`. With `"allow_git_read": true` in the `finish` settings, `status`, `diff` and `show` run |
| A fixed `sleep` | A wait on the job, port or file instead |

## HTTP with a session

`tool_manage(action="call", tool="http", params={...})`:

| Parameter | Meaning |
|---|---|
| `url` | Full URL (required) |
| `method` | GET by default; POST when a body is given |
| `json` / `body` | Request body |
| `headers` | Extra headers |
| `save_token` | Field of the login response that holds the token (`token`, `data.accessToken`); kept for the session, never shown |
| `token_file`, `token_env` | Bearer token read from a file or an environment variable on this machine |
| `basic_file` | File with `user:password` or a token alone, sent as Basic auth (Azure DevOps, GitHub) |
| `session`, `reset` | Session name (default: the address) and forgetting it |
| `raw` | Body exactly as received |

Cookies and the token stay in FastExec's background process for 8 hours of inactivity, so the model logs in once and
every later call to the same address is authenticated. The answer is the status line plus a compact body: a list of
objects as a TOON table (nested fields as compact JSON in the cell), other JSON without indentation, and a body over
12 KB cut with the full text saved to a file.

## Searching a folder

`read_file(path="docs", query="refund of a fee")` ranks the sections of the text files in a folder (BM25) and returns the best five.
`limit` (or `top_k`) asks for more, up to 50, and each result then carries its score:

```
[FastExec BM25] query="refund of a fee": top 30 of 37 matches (120 files scanned)
1. finance/fees.md:L10-L42 (score 12.4) — ## Refunds
   > The refund of a fee is approved by ...
```

- A `limit` above 50 counts as 50. Without `limit` there is no score and the first 400 files are searched; with it, the first 5,000.
  When files are left out, the last line says so.
- The score depends on the folder searched (how rare each word is there, how long the sections are). Between folders it is a hint, not
  an exact comparison.

## Moving a secret

`file_ops` with `action="insert_value"` copies a token or a password from one file into another without the value entering the
conversation. The reply gives only its length and the start of its SHA-256.

```
tool_manage(action="call", tool="file_ops", params={
  "action": "insert_value",
  "path": "server:/etc/app/token.env",   # source; "host:/path" for a configured machine, or a local path
  "pattern": "^API_TOKEN=(.+)$",          # regex with one group around the value
  "target": "config/local.json",          # file that receives it
  "placeholder": "__API_TOKEN__"          # exact text in that file that the value replaces
})
```

Nothing is written when the pattern finds no value, or more than one, or when the placeholder is not there.

## Dev environment (`stack`)

`tool_manage(action="call", tool="stack", params={"action": "up", "path": "."})` brings the project's environment up
from a small recipe: `.fastexec/stack.json` in the repository (shared with the team) or `~/.fastexec/stacks/<repo>.json`
(this machine only).

```json
{
  "services": [
    {"name": "db",  "up": ["docker", "compose", "up", "-d", "--build"], "down": ["docker", "compose", "down"],
     "ready": {"port": 5432}},
    {"name": "api", "up": ["docker", "compose", "up", "-d", "api"], "ready": {"url": "http://localhost:8080/health"},
     "logs": ["docker", "compose", "logs", "--tail", "60", "api"]},
    {"name": "web", "run": ["npm", "run", "dev"], "cwd": "web", "ready": {"port": 5173}}
  ],
  "login": {"url": "http://localhost:8080/auth/login", "json": {"email": "dev@example.local", "password": "dev"},
            "save_token": "token"}
}
```

- `up` is a command that ends; `run` is a process that stays up and runs as a background job. `ready` is a URL that
  answers (any status below 500) or a port that accepts connections. Optional: `down`, `logs`, `cwd`, `env`,
  `timeout_s` (default 180).
- **`up`** leaves alone what already answers, starts the rest in order, waits until each one is ready and stops at the
  first failure with its reason (the command output or the process log). Then it runs the recipe's `login` through the
  `http` module, so later `http` calls are authenticated.
- **`status`**, **`down`** (reverse order), **`logs`** (`service`, `lines`).
- **`init`** drafts `~/.fastexec/stacks/<repo>.json` from `docker compose config`: services ordered by their
  dependencies, ready by published port, and the compose project name of containers already created from the folder.
- When the model starts, waits for or stops a service by hand in a repository that has a recipe, the answer points to
  `stack` once.

## Repositories with finish

With `"finish": {"enabled": true, "roots": [...]}` in `~/.fastexec/config.json`, git is blocked for the model in those
repositories and `finish(path, message, env?)` does the whole closing in one call: runs the repository's checks, bumps
the version when the environment asks for it, commits, pushes and publishes. When the remote has newer commits, the local
one is put on top of them, the checks run again with both, and the push is repeated; if they conflict, nothing changes and
the reply names the files. `finish(path, check_only=true)` only runs the checks, with no commit. The checks and environments come from `.finish.json` in the repository (`check`,
`envs.<name>.argv`, `version`).
