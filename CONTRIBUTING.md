# Contributing

Fixes are welcome, especially when a CLI, a model name or a quota rule changes.

- **A step no longer works?** Open an issue with the module name, the step, what you ran and what you saw. Your OS and the CLI version (`agy`, `codex` or `opencode`) help.
- **A model was renamed or removed?** Open an issue or a pull request against that module's `CLAUDE.md`, `README.md` and runner script. Keep the zip in step: it must hold the same files as the folder.
- **Changing routing or fix ladders?** Say why in the pull request, and run the module's `test-prompt.md` first.
- **The visual guide** is one file, `docs/index.html`. Its module data sits at the top of the script; keep it in line with each module's README.
- **Please don't add** API keys, tokens, account details or anything that suggests this project is made or endorsed by Anthropic, Google or OpenAI.
