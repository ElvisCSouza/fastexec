# FastExec benchmark

Whole programming tasks in Go, C#, Dart and Python, measured in December 2026. The earlier measurement (68 short and synthetic
tasks, one model) is in [november-2026.md](november-2026.md).

The same model gets the same request in the same project: with the tools its app brings and with FastExec. A hidden checker
says whether the work is right.

## Results

Each line adds up the averages of its tasks. Every task, with its number of runs: [tasks-2026-12.md](tasks-2026-12.md).

### Claude Opus 5.6 in Claude Code

| Work | Tasks | Tokens processed | Native, US$ | FastExec, US$ | Cost | Turns per task | Checks passed, native | Checks passed, FastExec |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Go | 8 | -38% | 1.57 | 1.13 | -28% | 3.4 → 2.2 | 100% | 100% |
| C# | 8 | -51% | 2.23 | 1.28 | -42% | 4 → 2.2 | 100% | 100% |
| Dart | 8 | -42% | 1.90 | 1.17 | -38% | 4.2 → 2.7 | 100% | 100% |
| Python | 8 | -22% | 1.64 | 1.17 | -29% | 3.5 → 2.9 | 100% | 100% |
| **All single requests** | 32 | **-39%** | 7.34 | 4.75 | **-35%** | 3.8 → 2.5 | 100% | 100% |
| **Large refactorings** (Go) | 3 | **-59%** | 3.37 | 2.45 | **-27%** | 10 → 4.8 | 100% | 100% |
| **Conversations** (Go, Dart) | 3 | **-9%** | 16.40 | 15.36 | **-6%** | 57 → 51 | 100% | 100% |

### Qwen4 35B A3B, local, in OpenCode

| Language | Tasks | Tokens processed | Cost | Turns per task | Checks passed, native | Checks passed, FastExec |
|---|---:|---:|---:|---:|---:|---:|
| Go | 8 | -80% | -45% | 19.6 → 6.8 | 100% | 100% |
| C# | 8 | -89% | -59% | 24.5 → 6.9 | 97% | 94% |
| Dart | 8 | -86% | -58% | 23.2 → 6.9 | 94% | 91% |
| Python | 8 | -71% | -22% | 27 → 13.2 | 89% | 91% |
| **All** | 32 | **-81%** | **-46%** | 23.6 → 8.4 | 97% | 94% |

## Setup

| | Local model | Cloud model |
|---|---|---|
| Model | Qwen4 35B A3B (4-bit), 256K context, on the same machine | Claude Opus 5.6 |
| App | OpenCode 2.6.7 | Claude Code 2.1.340 |
| Native side | the shell, read, search, edit and write tools of the app | the same |
| FastExec side | FastExec as `fastexec setup` leaves it, native equivalents hidden | FastExec with `fastexec setup --hide-native` |
| FastExec build | a development build before v0.11.8 | development builds of v0.11.8 |
| Runs | 1 per side, a few native ones up to 4 | 1 to 3 per side |

## Tasks

32 single requests, eight in each language, plus three large refactorings and three conversations, only with the cloud model. Half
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
| Large refactoring | a change that crosses a project of more than a thousand files | hidden tests, plus the project's own suite |
| Conversation | 7, 14 or 20 requests in a row: questions, features and fixes over the same project | hidden tests for the requests, plus the project's own suite |

Projects: [cobra](https://github.com/spf13/cobra), [gh](https://github.com/cli/cli) and
[expr](https://github.com/expr-lang/expr) (Go); [Stateless](https://github.com/dotnet-state-machine/stateless),
[Scriban](https://github.com/scriban/scriban) and [FluentValidation](https://github.com/FluentValidation/FluentValidation)
(C#); [args](https://pub.dev/packages/args), [xml](https://github.com/renggli/dart-xml) and
[petitparser](https://github.com/petitparser/dart-petitparser) (Dart); [click](https://github.com/pallets/click),
[SymPy](https://github.com/sympy/sympy) and [sqlglot](https://github.com/tobymao/sqlglot) (Python).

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
- In the cloud, a run of a single request or refactoring whose first request found nothing in the prompt cache (the first one after a change of version) is left
  out on both sides: it pays for the fixed text of the app, not for the task.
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
- **The context matters most.** Nearly all of the gain with the cloud model comes from the code FastExec sends together with
  the request. Apps without that part (those with no plugin or hook) should expect a much smaller saving, or none, with a
  frontier model.
- **Long conversations gain little.** Most of their cost is the conversation read again on every turn plus what the model
  writes. Two or three points of difference are within the noise of so few runs.

## Files

- `tasks-2026-12.md`: the results of each task.
- `results-2026-12.jsonl`: one line per run (model, task, project, side, tokens of each kind, cost, turns, tool calls, seconds, checks
  passed).
