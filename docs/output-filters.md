# Your own output filters

[← Documentation](README.md)

Add filters for the tools you run in `~/.fastexec/config.json`, under `"output_filters"`. They are checked before the
built-in ones, and the first whose `match_command` matches the command is used:

```json
{
  "output_filters": [
    {
      "name": "my-deploy",
      "match_command": "^deploy\\.sh\\b",
      "strip_lines": ["^\\s*uploading ", "^\\s*\\d+% "],
      "on_empty": "deploy: ok"
    }
  ]
}
```

| Field | What it does |
|---|---|
| `match_command` | Regular expression matched against the command (a leading `cd ... &&` is ignored) |
| `strip_lines` | Lines matching any of these are removed |
| `keep_lines` | When given, only lines matching one of these are kept |
| `replace` | `[{"pattern": "...", "replacement": "..."}]`, applied to every line first |
| `max_lines` / `tail_lines` | Keep the first / last N lines (the rest is announced, not silently dropped) |
| `on_empty` | What to answer when nothing is left |

Whatever a filter says, it only runs when the command succeeded (exit code 0) and is not a pipeline, a line that looks
like an error or a warning is never removed, and an output is never turned into nothing without `on_empty`.
`FASTEXEC_NO_OUTPUT_FILTER=1` turns every filter off.


