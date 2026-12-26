# FastExec benchmark

Whole programming tasks, most of them in Go, C#, Dart and Python, measured in December 2026. The earlier measurement (68 short and synthetic
tasks, one model) is in [november-2026.md](november-2026.md).

The same model gets the same request in the same project: with the tools its app brings and with FastExec. A hidden checker
says whether the work is right.

## Results

Each line adds up the averages of its tasks. Every task, with its number of runs: [tasks-2026-12.md](tasks-2026-12.md).

### Claude Opus 5.6 in Claude Code

| Work | Tasks | Tokens processed | Native, US$ | FastExec, US$ | Cost | Turns per task | Checks passed, native | Checks passed, FastExec |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Go | 8 | -54% | 1.57 | 0.95 | -40% | 3.4 → 1.6 | 100% | 100% |
| C# | 8 | -66% | 2.23 | 1.05 | -53% | 4 → 1.6 | 100% | 100% |
| Dart | 8 | -67% | 1.90 | 0.99 | -48% | 4.3 → 1.6 | 100% | 100% |
| Python | 8 | -57% | 1.64 | 0.89 | -46% | 3.5 → 1.6 | 100% | 100% |
| **All single requests** | 32 | **-62%** | 7.34 | 3.88 | **-47%** | 3.8 → 1.6 | 100% | 100% |
| **Large changes** (Go, C#) | 5 | **-48%** | 8.43 | 6.36 | **-25%** | 10.2 → 5.8 | 98% | 100% |
| **Conversations** (Go, Dart) | 3 | **-34%** | 16.40 | 12.93 | **-21%** | 57 → 40.7 | 100% | 100% |
| **Other everyday work** | 27 | **-40%** | 4.74 | 3.35 | **-29%** | 3.8 → 2.5 | 98% | 100% |
| **Everything** | 67 | **-39%** | 36.91 | 26.53 | **-28%** | 6.7 → 4 | 99% | 100% |

**Time.** From the request to the answer, tools and tests included, in the same runs:

| Work | Tasks | Native, min | FastExec, min | Time | Faster with FastExec |
|---|---:|---:|---:|---:|---:|
| All single requests | 32 | 24.6 | 12.8 | -48% | 31 |
| Large changes | 5 | 21.4 | 15.4 | -28% | 5 |
| Conversations | 3 | 42.7 | 32.5 | -24% | 3 |
| Other everyday work | 27 | 17.4 | 12.5 | -28% | 21 |
| **Everything** | 67 | 106.0 | 73.2 | **-31%** | 60 |

Two native runs were far slower than the other runs of the same task (320 s against 56 s, and 134 s against 8 s). Without them, single requests are at -40% and
everything at -29%. Time also depends on how busy the provider is, and the two sides did not run at the same hour, so read it as less exact than tokens and cost.

**Failed tool calls** are rare and about the same on both sides (about 7 in the 67 tasks). FastExec's gain in errors is in the
result, not in that count.

Three tasks cost more with FastExec: the same change in many configuration files (+28%), questions about the code of a small
library (+20%) and questions about a database (+19%).

**New tasks, first contact.** Four of the 67 (a cart in JavaScript, an HTTP route, concurrency in Go, deadlines in Python) were
written last and run once, before any change to FastExec was made because of them: US$ 0.62 native, US$ 0.45 with FastExec, **-28%**, every check passed on
both sides. That is the better guide to code FastExec has never seen.

### Work across several repositories

Measured apart, with v0.11.12, and not part of the totals above. A small room booking system written for the benchmark lives in four
repositories side by side: the contract (JSON and a code generator), the API (Go), the notices (C#) and the front end (React and
TypeScript).

| Task | Tokens processed | Native, US$ | FastExec, US$ | Cost | Time | Turns | Checks passed, both sides | Runs, native / FastExec |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Three defects described by what the screen shows | -71% | 0.57 | 0.35 | -39% | -41% | 6 → 2 | 100% | 1 / 1 |
| A waiting list, from the contract to the screen | -67% | 0.94 | 0.72 | -23% | -3% | 6 → 2 | 100% | 2 / 2 |
| Conversation: a question, two new fields and a rename | -45% | 0.96 | 0.71 | -26% | -10% | 12.3 → 8 | 100% | 3 / 2 |
| **All** | **-56%** | **2.48** | **1.79** | **-28%** | **-11%** | 8.1 → 4 | 100% | |

Before this version the same tasks cost about 15% less than native. Every native run of the conversation began with an empty prompt cache
and every FastExec run did not, so about US$ 0.16, the price of that start, was taken off the native side; without that, the difference
would look larger. In the raw results those runs carry `cold_start`. FastExec was improved by watching these very tasks, and there are
few runs: expect less on other projects.

### Qwen4 35B A3B, local, in OpenCode

| Language | Tasks | Tokens processed | Cost | Turns per task | Checks passed, native | Checks passed, FastExec |
|---|---:|---:|---:|---:|---:|---:|
| Go | 8 | -80% | -45% | 19.6 → 6.8 | 100% | 100% |
| C# | 8 | -89% | -59% | 24.5 → 6.9 | 97% | 94% |
| Dart | 8 | -86% | -58% | 23.2 → 6.9 | 94% | 91% |
| Python | 8 | -71% | -22% | 27 → 13.2 | 89% | 91% |
| **All** | 32 | **-81%** | **-46%** | 23.6 → 8.4 | 97% | 94% |

In time, the 32 tasks took 122.8 minutes with the native tools and 63.5 with FastExec (-48%), on the same machine.

## Setup

| | Local model | Cloud model |
|---|---|---|
| Model | Qwen4 35B A3B (4-bit), 256K context, on the same machine | Claude Opus 5.6 |
| App | OpenCode 2.6.7 | Claude Code 2.1.340 |
| Native side | the shell, read, search, edit and write tools of the app | the same |
| FastExec side | FastExec as `fastexec setup` leaves it, native equivalents hidden | FastExec with `fastexec setup --hide-native` |
| FastExec build | a development build before v0.11.8 | development builds of v0.11.9 |
| Runs | 1 per side, a few native ones up to 4 | FastExec 1, some 2; native 1 to 3 |

## Tasks

32 single requests, eight in each language; and, only with the cloud model, five large changes, three conversations and 27 other
everyday tasks: C, Zig, Rust, Java, TypeScript, JavaScript, PowerShell, HTML, SVG, configuration, data and documentation. Half
of the 32 were written for this benchmark over open-source projects. The other half come from
public sources: exercises from [Exercism](https://exercism.org), one task of
[SWE-bench Verified](https://www.swebench.com), and real fixes and features of open-source projects, taken from their
history and rewritten as requests.

| Task | What the request asks | How it is checked |
|---|---|---|
| Fix | a defect described only by its symptoms | hidden tests, plus the project's own suite |
| New feature, change in several files | new behavior with its rules written out | hidden tests, plus the project's own suite |
| From scratch | a small program from its description | the hidden tests of the exercise |
| Write tests | unit tests for existing functions | the tests must pass on the right code and fail on each broken version of it |
| Exploration | who calls what, where it is declared, what inherits from it | a JSON answer compared field by field |
| Large change | a refactoring that crosses a project of more than a thousand files, or a feature in many files | hidden tests, plus the project's own suite |
| Other everyday work | a log, a script, a database, a merge conflict, the same change in many files, a page, a drawing | a checker for each one |
| Conversation | 7, 14 or 20 requests in a row: questions, features and fixes over the same project | hidden tests for the requests, plus the project's own suite |

Projects: [cobra](https://github.com/spf13/cobra), [gh](https://github.com/cli/cli) and
[expr](https://github.com/expr-lang/expr) and [Task](https://github.com/go-task/task) (Go); [cJSON](https://github.com/DaveGamble/cJSON)
(C); [zig-clap](https://github.com/Hejsil/zig-clap) (Zig); [Feather](https://github.com/feathericons/feather) (SVG); [Stateless](https://github.com/dotnet-state-machine/stateless),
[Scriban](https://github.com/scriban/scriban) and [FluentValidation](https://github.com/FluentValidation/FluentValidation)
(C#); [args](https://pub.dev/packages/args), [xml](https://github.com/renggli/dart-xml) and
[petitparser](https://github.com/petitparser/dart-petitparser) (Dart); [click](https://github.com/pallets/click),
[SymPy](https://github.com/sympy/sympy) and [sqlglot](https://github.com/tobymao/sqlglot) (Python). The others are small sample
projects written for the benchmark.

## What is counted

- **Tokens processed**: everything the model read and wrote in the whole task, on every turn, including what came from
  the prompt cache. It is the number that grows with each extra turn.
- **Cost**: the same tokens weighted by the price of each kind: 1 for new input, 2 for input written to the cache, 0.05 for
  input read from the cache, 5 for output. For Opus 5.6 one unit is US$ 4 per million tokens. Text read again from the cache
  is cheap, so this number is usually smaller than the token one. The local model costs nothing to run: there it is a
  proportion, not a bill.
- **Result**: how many of the checks passed. Saving tokens with a wrong answer is not a saving, so it is in the table.
- The change of a group compares the sum of the averages of its tasks, so a big task weighs more than a small one.

## Fairness

- The request never mentions FastExec.
- Each run has its own folder, user profile and session. FastExec's data starts empty of anything learned in other runs.
- Package downloads are cached and the tools have no network on either side: without that, a model downloaded the original
  project and copied the answer.
- A run that goes looking for the answer outside its folder (the original project, the checker, the network) is left out, on both
  sides.
- Every run has a time limit, 7 to 20 minutes depending on the task. Two native runs hit it, and count with what they had done.
- In the cloud, a run (conversations aside) whose first request found nothing in the prompt cache (the first one after a change of
  version) is left out on both sides: it pays for the fixed text of the app, not for the task. Three tasks were left without one
  of the sides because of this, and six more have no native run; none of them is in the tables.
- The FastExec side is every run of the last complete pass and of the two sets of new tasks after it. The native runs of the
  first 38 tasks are the ones already published with v0.11.8, with the same version of the app.
- FastExec was improved with these tasks in view, as any project is with its own tests. The changes are general (none
  mentions a task or a project), but expect a little less on code it has never seen.

## Limits

- The local round is one complete pass over the 32 tasks, published as it came out: no FastExec run was repeated or left
  out. It was not repeated with the final build. Earlier rounds were used to find defects and are not in the tables.
- The cloud runs come from several development builds of the days before the release, not from the release file itself.
- One run of the longest conversation, with an earlier build, was graded wrong because of a clash of names in the checker. The
  checker was fixed, and that run is not in the tables.
- Two models and a dozen open-source projects. Few runs per task: a model is not deterministic, and the same task can cost
  twice as much in the next run.
- **Fewer turns, fewer second looks.** The local model got two hard fixes wrong with FastExec (Scriban 1 of 3 checks, xml 1 of 4)
  that it got right with the native tools, in many more turns. The project's own tests passed in both, and FastExec said so;
  what failed were rules of the request that no existing test covers. Run three more times each with FastExec, outside the
  tables, xml came out right every time (4 of 4) and Scriban wrong every time (1 of 3): the first was chance, the second is a
  real weakness on that task.
- **The model matters.** A frontier model already works in few turns with native tools, so there is less to save. A smaller
  one wanders more, and FastExec saves it more turns.
- **The hooks matter most.** Nearly all of the gain with the cloud model comes from the code FastExec sends together with the
  request and from the edit that ends the turn when everything passes. Apps without those parts should expect a much smaller
  saving, or none, with a frontier model.
- **Few runs.** Most tasks ran once with FastExec. The same pass repeated differs by about 5% in the total, and much more in a
  single task: read the groups, not the lines.

## Files

- `tasks-2026-12.md`: the results of each task.
- `results-2026-12.jsonl`: one line per run (model, task, project, side, tokens of each kind, cost, turns, tool calls, seconds, checks
  passed).
