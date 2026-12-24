# Setup for Claude Pro (Sonnet + Opus)

You are setting up Claude Pro (Sonnet + Opus) for a user who is not technical. Do the steps in order. Use plain, short sentences with the user. Run the commands yourself; do not ask the user to open a terminal unless a step says so. Setup is the one job you do yourself in this folder: do not build anything, do not start the user's project work, and do not read any `.env` file.

1. Check the place. `claude-pro/install.sh` must exist here. If not, or if the folder looks wrong (for example the home folder), stop and tell the user to put `claude-pro-files.zip` in their project folder, open Claude Code there and paste the line again.

2. Ask ONE plain question in the chat, no choice box, and wait: "While it works, Claude writes and changes files in this folder. Should it do that without asking you each time? Yes lets a run finish while you are away. No means you approve each change. You can change this later."

Before installing, if the folder's `CLAUDE.md` has a first heading starting `# Orchestration (` that is not this module, another module is installed. Ask whether to replace its rules. On a yes, copy it to `CLAUDE.md.bak` and then remove `CLAUDE.md`, so the two sets of rules are not stacked. Tell them that agents with the same file name are overwritten.

3. Run `bash claude-pro/install.sh --accept-edits` for yes or `bash claude-pro/install.sh --no-accept-edits` for no. If `bash` is not found, run `powershell -ExecutionPolicy Bypass -File claude-pro\install.ps1 -AcceptEdits` (or `-NoAcceptEdits`).

4. Read the output (lines start `ok:`, `skipped:` or `NOTE:`). Tell only what matters, plainly. Cases:
- "you already have your own" `CLAUDE.md` (saved as `CLAUDE.claude-pro.md`): the module does not work until its rules are in that file. Ask whether to put them at the top of their file, their text below; do it only on a yes.
- "not valid JSON" or "I need node or python3": approvals not merged. Show the lines in `.claude/settings.claude-pro.json` to add by hand (and `"defaultMode": "acceptEdits"` if they said yes).
- "git is not installed": reviews need git. Mac: `xcode-select --install`. Windows: Git for Windows (git-scm.com).
- "could not make the first commit": ask for a name and email, then run `git config user.name "<name>"` and `git config user.email "<email>"` (no `--global`) and `git add -A -- . ':(exclude,glob)**/.env*' && git commit -q -m start`.

5. Check. `ls .claude/agents | wc -l` (8+), `ls .claude/pro` (3 files) and that `progress.md` exists. Report in one line.

6. Finish in at most 6 short lines: what is installed; what is left (rules to paste); START A NEW Claude Code session here in the desktop app (rules load at session start), choose Sonnet and set effort to Medium; then they can describe what to build, or paste the test prompt from `claude-pro/test-prompt.md`; the `claude-pro` folder and zip can stay or go.

## Rules
- Never add `--dangerously-skip-permissions`, `--auto` or any flag that bypasses permissions.
- Never read, print or ask for `.env` files, keys, tokens or passwords.
- If a command fails twice, stop and show the user the exact error. Edit no project files beyond these steps.
