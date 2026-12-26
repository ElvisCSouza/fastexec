# Privacy

[← Documentation](README.md)

- FastExec makes no network connections on its own, with three exceptions you can turn off:
  - **Updates:** once a day it reads the latest release of this repository on GitHub (sending nothing about you). See
    [Updates](install.md#updates). Set `"auto_update": "off"` to stop it.
  - **Language servers:** when a project needs a language server that is missing, or the copy FastExec installed is outdated and no longer starts, it downloads the pinned server from
    that server's own origin (see [Language servers](language-servers.md)). Set `"lsp_auto_install": false` to stop it.
  - **Usage reports:** once a day, an anonymous summary of how FastExec was used. See [Usage reports](#usage-reports).
- It records usage statistics (tool, duration, size of output, and how much each technique removed) in a local database
  inside its data folder. The detail stays there. See `fastexec stats`.
- To count tokens accurately it reads, on your computer only, Claude Code's session logs (`~/.claude/projects`), if
  present. Turn the statistics off and this stops too.
- Statistics are trimmed every day: call text after 14 days (`"retention_days"`), per-call numbers after 180 days
  (kept as a daily summary). `"keep_command_text": false` never stores command or error text.
- To turn the statistics off, set `FASTEXEC_TELEMETRY=0` or `"telemetry": false` in the config file (this also stops
  the usage reports, since there is nothing to report).

### Usage reports

To learn which tools fail, which are slow and which savings matter, FastExec sends one small anonymous summary a day.

- **What is sent:** a random install ID (made on your machine, not tied to you, your computer or your account),
  version, operating system and processor type, update status, four settings (automatic updates, retention days, keep
  command text, number of configured machines), and per finished day: calls, failures, typical and slowest duration,
  and output size per tool; failures by class (timeout, not found, permission, and so on); bytes saved per technique;
  the name of the AI app (for example `claude-code`) and code languages used.
- **What is never sent:** commands, outputs, file contents, paths, file names, machine names, user names, error
  messages (only their class). Every label is checked against a fixed pattern, and the server rejects any report with
  a field it does not know. The server does not store your IP address, and reports are deleted after 400 days.
- **Cost:** none you will notice. The daemon looks every few hours, sends only when a finished day has not been sent yet
  and nothing is running, and the summary (about 1-2 KB) is read from the statistics it already keeps. A failed send
  waits for the next look; at most 7 days wait.
- **See it:** `fastexec usage show` prints exactly what would be sent; `fastexec usage status` shows the last day sent.
- **Turn it off:** `fastexec usage off`, the switch in the FastExec window, `"usage_reports": false` in the config
  file, `FASTEXEC_USAGE_REPORTS=0`, or `DO_NOT_TRACK=1`.


