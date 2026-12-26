# Language servers

[← Documentation](README.md)

With a language server, `code_graph` answers come from the compiler (exact, including references the name index
cannot see, such as a type used as a base class or a generic argument) and each edit is checked right away. Without
one, FastExec still works and says so in its answer (`by name`).

**Automatic (default).** You do nothing. The first time FastExec works in a project whose server is missing, it
installs the pinned version below in the background, once, into `~/.fastexec/lsp/<server>`, and the next calls are
exact. A server it cannot install by itself is reported with the one command that fixes it (for example
`winget install GoLang.Go` when Go is missing). Turn this off with `"lsp_auto_install": false` in
`~/.fastexec/config.json` or `FASTEXEC_LSP_AUTO_INSTALL=0`.

| Language | Server (pinned) | Needs on the machine |
|---|---|---|
| Go | gopls v0.24.0 | Go |
| C# | csharp-ls 0.28.0 | .NET SDK 8 or later |
| TypeScript / JavaScript | typescript-language-server 6.0.3 + TypeScript 5.8.3 | Node.js |
| Python | pyright 1.1.414 (an existing pylsp also works) | Node.js |
| Shell | bash-language-server 5.6.0 | Node.js |
| JSON | vscode-json-language-server 4.10.0 | Node.js |
| YAML | yaml-language-server 1.17.0 | Node.js |
| Rust | rust-analyzer 2026-11-09 | nothing (release file, SHA-256 checked) |
| Zig | zls 0.17.0 (Windows) | nothing (release file, SHA-256 checked) |

A server you already have on PATH is used as it is. Every download comes from the origin shown (the Go module
proxy, npm, NuGet or the project's GitHub release) and is checked the way that origin checks it.

**By hand.**

```
fastexec lsp install                 # shows each server (version, size, origin, licence) and asks
fastexec lsp install --yes --lang go,ts,cs
fastexec lsp doctor                  # what is installed and what each project would use
fastexec lsp update                  # move installed servers to the pinned versions
fastexec lsp remove gopls
```


