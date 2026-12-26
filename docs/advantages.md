# The gains, and how they happen

[← Documentation](README.md)

[Time](#time) · [Tokens](#tokens) · [Cost](#cost) · [Errors](#errors) · [Where to expect less](#where-to-expect-less)

Every number on this page comes from the [December 2026 benchmark](../benchmark/README.md): the same model does the same task with
the tools of its app and with FastExec, and a hidden checker says whether the work is right. Unless a line says otherwise, the
model is Claude Opus 5.6 in Claude Code, on 67 tasks.

One idea explains most of it. An AI agent works in **turns**: it asks for something, reads the answer, thinks and asks again. On
every turn the whole conversation is sent to the model again. So the bill, in time and in money, is roughly

> number of turns × size of the conversation + what the model writes

FastExec makes the first two smaller, and leaves the work itself to the model.

## Time

| Work | Tasks | Native tools | With FastExec | Change |
|---|---:|---:|---:|---:|
| Single requests | 32 | 24.6 min | 12.8 min | **-48%** |
| Large changes | 5 | 21.4 min | 15.4 min | **-28%** |
| Conversations of 7 to 20 requests | 3 | 42.7 min | 32.5 min | **-24%** |
| Other everyday work | 27 | 17.4 min | 12.5 min | **-28%** |
| **Everything** | **67** | **106.0 min** | **73.2 min** | **-31%** |
| Qwen4 35B on the local machine, in OpenCode | 32 | 122.8 min | 63.5 min | **-48%** |

With Claude, FastExec was faster in 60 of the 67 tasks. Two native runs were unusually slow; without them, single requests are at -40% and the
total at -29%.

**How**

- **The search is already done.** In Claude Code and OpenCode, the code that the request talks about goes to the model together with the
  request. The turns spent looking for it disappear. ([details](how-it-works.md#the-code-travels-with-the-request-claude-code-and-opencode))
- **The check is already done.** Every edit is built and tested before the reply comes back, so the model does not ask for a build, a
  test run and a diff, one turn each. ([details](how-it-works.md#the-reply-to-an-edit-says-what-is-proven))
- **The last turn is not needed.** In Claude Code, the edit that finishes the request carries the closing sentence. If everything
  passes, that is the answer. ([details](how-it-works.md#the-edit-that-finishes-the-request-ends-the-turn-claude-code))
- **Nothing hangs.** A long command goes to the background and its result comes by itself, with no loop asking "is it done yet?".
- **Nothing starts from zero.** One resident process keeps the code index and the language servers warm between calls.

## Tokens

| Work | Tokens processed | Turns per task |
|---|---:|---:|
| Single requests | **-62%** | 3.8 → 1.6 |
| Large changes | **-48%** | 10.2 → 5.8 |
| Conversations | **-34%** | 57 → 40.7 |
| Other everyday work | **-40%** | 3.8 → 2.5 |
| **Everything** | **-39%** | 6.7 → 4 |
| Qwen4 35B, local | **-81%** | 23.6 → 8.4 |

**How**

- **Only the part that matters.** A function by its name, a range, the lines around a match: the model reads a slice, and the reply
  already brings the declarations that slice uses.
- **Output without the noise.** Progress bars, colors, repeated lines and routine install messages go away before the model reads
  them. Errors and warnings never do, and whatever is left out is saved to a file, one cheap call away.
- **Tables as tables.** Lists of objects travel in a compact form that names each column once, with nothing lost.
- **The compiler's view of the code.** "Who calls this?" is answered from a code graph, in place of opening file after file.
- **A small, stable tool list.** Eight tools are always there; the rest load on demand.

## Cost

| Work | Native, US$ | With FastExec, US$ | Change |
|---|---:|---:|---:|
| Single requests | 7.34 | 3.88 | **-47%** |
| Large changes | 8.43 | 6.36 | **-25%** |
| Conversations | 16.40 | 12.93 | **-21%** |
| Other everyday work | 4.74 | 3.35 | **-29%** |
| **Everything** | **36.91** | **26.53** | **-28%** |

Work that crosses four repositories, front end and back end, measured apart with v0.11.12: from US$ 2.48 to US$ 1.79, **-28%**
([three tasks](../benchmark/README.md#work-across-several-repositories)).

Cost falls less than tokens, and it is the more honest number. Providers charge very little for text the model has already seen (the
prompt cache) and a lot for new text and for what the model writes. FastExec removes many cheap tokens and some expensive ones.

**How**

- **It never breaks the prompt cache.** The tool list and the instructions are identical byte for byte in every session, and the history of the
  conversation is not touched.
- **Less new text.** New input costs 40 times what the same text costs when read again, so the first reading is where a slice
  pays off.
- **Less writing.** An edit carries only the changed lines, in one call for all the files; a change repeated in many places is
  one instruction over a folder. The model also gets short rules for its replies: answer first, no filler.

## Errors

An answer that costs less and is wrong is no gain, so every task is checked.

| Checks passed | Native tools | With FastExec |
|---|---:|---:|
| Claude Opus 5.6, 67 tasks | 544 of 548 (99%) | 365 of 365 (**100%**) |
| Qwen4 35B, local, 32 tasks | 97% | 94% |

With the frontier model nothing came out wrong. The smaller model lost a little: it got two hard fixes wrong that it gets right with native tools, in
many more turns ([work in progress](../README.md#work-in-progress)).

What FastExec does **not** show in these tests is fewer failed tool calls: they are rare on both sides, and about the same. The difference is
what happens to a mistake.

| The mistake | What FastExec does |
|---|---|
| Code that does not compile, or breaks a test | The reply to the edit says so, with the test, the place and the values. The model fixes it before it calls the work done |
| A mistake that compiles: a `case` that can never match, a name one letter off | Pointed out in the reply to the edit |
| A command written for another shell | On Windows, each line goes to PowerShell, cmd or bash by its syntax |
| Quotes, accents, line endings | Files keep their encoding and line endings; programs can run without a shell, so nothing needs escaping |
| A script that damages the files it edits | The files are compared before and after; an emptied or garbled file is put back, and `fastexec undo` reverts the rest |
| A text to replace that appears twice, or not at all | If only one place is the whole line, that one is changed. Otherwise nothing is written, and the reply says where the matches are |
| A failure hidden in the middle of a long log | The failed tests and errors come first, from anywhere in the log |
| A table or column that does not exist | The reply brings the names that do |

## Where to expect less

- **Code FastExec has never seen.** Four tasks written last and run once cost 28% less, against 47% for the single requests it was
  improved with.
- **Apps without the two shortcuts.** The code sent with the request needs Claude Code or OpenCode, and the edit that ends the turn needs
  Claude Code. In the other apps, expect smaller outputs more than a much smaller bill.
- **Tasks that were already short.** Three of the 67 cost more, by 19% to 28%.

The whole list, with what is being done about it: [work in progress](../README.md#work-in-progress). To measure your own work:
[the savings window](monitor.md).
