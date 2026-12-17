<p align="center"><img src="docs/assets/banner.png" alt="Claude plans, other models build: 6 ready-to-copy Claude Code orchestration modules" width="100%"></p>

<p align="center">
  <a href="https://alqasim91.github.io/claude-orchestration-modules/"><img src="https://img.shields.io/badge/Open%20the%20visual%20guide-d97757?style=for-the-badge" alt="Open the visual guide"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/modules-6-1c1a17" alt="6 modules">
  <img src="https://img.shields.io/badge/planner-Claude%20Opus-d97757" alt="Planner: Claude Opus">
  <img src="https://img.shields.io/badge/builders-Claude%20%C2%B7%20Gemini%20%C2%B7%20Codex%20%C2%B7%20OpenCode-1c1a17" alt="Builders: Claude, Gemini, Codex, OpenCode">
  <img src="https://img.shields.io/badge/install-Mac%20%C2%B7%20Windows%20%C2%B7%20Linux-58a08c" alt="Install on Mac, Windows and Linux">
  <img src="https://img.shields.io/badge/status-independent-8c78c8" alt="Independent">
</p>

# Claude plans, other models build

Setup guides and ready-to-copy files for running Claude Code (Opus) as the planner and reviewer, with other models building through a CLI: Google's Antigravity (`agy`), OpenAI's Codex (`codex`) or OpenCode's free models.

**Best way in:** the [visual guide](https://alqasim91.github.io/claude-orchestration-modules/). Tick the plans you have to find your module, then see who builds, who reviews, who fixes and what happens when a quota runs out, as charts.

> **Independent.** This is a community setup. It is not made, endorsed or reviewed by Anthropic, Google or OpenAI. Model names, limits and benchmark figures are as written in each module's README; check them before you rely on them.

## How it works

Opus is the head chef who never touches a pan. It plans and judges; every line of code is written in a subagent or an outside CLI.

```mermaid
flowchart LR
  A["1 · Plan<br/>Opus writes a task table"] --> B["2 · Foundation<br/>design built by Claude"]
  B --> C["3 · Build<br/>tasks in parallel,<br/>one owner per file"]
  C --> D{"4 · Review<br/>Sonnet for small diffs,<br/>Opus for big ones"}
  D -- PASS --> E["5 · Summary<br/>a few lines to you"]
  D -- FAIL --> F["Fix ladder<br/>next fixer for that builder"]
  F --> D
  style A fill:#d97757,color:#171614,stroke:#d97757
  style B fill:#d97757,color:#171614,stroke:#d97757
  style C fill:#6096d6,color:#171614,stroke:#6096d6
  style D fill:#d97757,color:#171614,stroke:#d97757
  style E fill:#d6a548,color:#171614,stroke:#d6a548
  style F fill:#8c78c8,color:#171614,stroke:#8c78c8
```

Rules every module shares: design and sensitive work (migrations, access policies, money functions, auth, crypto) stay on Claude; outside models never have the final review; and when quotas run dry, Opus asks you one question instead of switching to Claude only on its own.

## Pick your module

Every module needs **Claude Pro**. Then follow what else you have.

```mermaid
flowchart TD
  P{"Besides Claude Pro,<br/>what do you have?"}
  P -- "nothing" --> M1["Claude only"]
  P -- "free OpenCode models" --> M5["Claude + Opencode"]
  P -- "ChatGPT plan with Codex" --> M4["Claude + Codex"]
  P -- "Google AI Pro" --> M2["Claude + Antigravity (Hydrogen)"]
  P -- "Google AI Pro<br/>+ free OpenCode" --> M6["Claude + Antigravity + Opencode (Hydrogen)"]
  P -- "Google AI Pro<br/>+ ChatGPT Plus" --> M9["Claude + Antigravity + Codex"]
  style P fill:#d97757,color:#171614,stroke:#d97757
  style M1 fill:#d97757,color:#171614,stroke:#d97757
  style M2 fill:#6096d6,color:#171614,stroke:#6096d6
  style M4 fill:#58a08c,color:#171614,stroke:#58a08c
  style M5 fill:#8c78c8,color:#171614,stroke:#8c78c8
  style M6 fill:#8c78c8,color:#171614,stroke:#6096d6
  style M9 fill:#58a08c,color:#171614,stroke:#6096d6
```

## The modules

Open a module's `README.md` for step-by-step setup on Mac and Windows, and its `test-prompt.md` for a ready test prompt.

### 1. Claude only

| Module | You need | In one line | Files |
|---|---|---|---|
| **Claude only** | Claude Pro | Opus plans and reviews; Haiku, Sonnet and Opus build by difficulty; an Opus fixer takes over after failed reviews. | [Guide](<Claude only/README.md>) · [Zip](<Claude only/claude-only-files.zip>) |

### 2. Claude + Antigravity (Gemini)

| Module | You need | In one line | Files |
|---|---|---|---|
| **Claude + Antigravity (Hydrogen)** | Claude Pro + Google AI Pro | Gemini 4 Hydrogen (medium, or high when a task needs it) builds, Opus medium reviews every task, Neon then Opus medium fix. | [Guide](<Claude + Antigravity (Hydrogen)/README.md>) · [Zip](<Claude + Antigravity (Hydrogen)/claude-antigravity-hydrogen-files.zip>) · [Test](<Claude + Antigravity (Hydrogen)/test-prompt.md>) |

### 3. Claude + Codex

| Module | You need | In one line | Files |
|---|---|---|---|
| **Claude + Codex** | Claude Pro + a ChatGPT plan with Codex | Sol, Terra and Luna build in parallel through `codex exec`; Claude reviews and fixes. | [Guide](<Claude + Codex/README.md>) · [Zip](<Claude + Codex/claude-codex-files.zip>) · [Test](<Claude + Codex/test-prompt.md>) |

### 4. Claude + Opencode (free models)

| Module | You need | In one line | Files |
|---|---|---|---|
| **Claude + Opencode** | Claude Pro (OpenCode free models need no plan) | Ten free models build in parallel; the script moves to the next model when one hits its free limit. | [Guide](<Claude + Opencode/README.md>) · [Zip](<Claude + Opencode/claude-opencode-files.zip>) · [Test](<Claude + Opencode/test-prompt.md>) |

### 5. Combos

| Module | You need | In one line | Files |
|---|---|---|---|
| **Claude + Antigravity + Opencode (Hydrogen)** | Claude Pro + Google AI Pro (OpenCode is free) | Hydrogen (medium) builds, OpenCode takes the overflow, scouting and media, Neon the hard tasks, Carbon escalates. | [Guide](<Claude + Antigravity + Opencode (Hydrogen)/README.md>) · [Zip](<Claude + Antigravity + Opencode (Hydrogen)/claude-antigravity-opencode-hydrogen-files.zip>) · [Test](<Claude + Antigravity + Opencode (Hydrogen)/test-prompt.md>) |
| **Claude + Antigravity + Codex** | Claude Pro + Google AI Pro + ChatGPT Plus | Hydrogen (medium) and Neon build, Sol reviews read-only, `scripts/relay.sh` runs the loop; Claude has the final say. | [Guide](<Claude + Antigravity + Codex/README.md>) · [Zip](<Claude + Antigravity + Codex/claude-antigravity-codex-files.zip>) · [Test](<Claude + Antigravity + Codex/test-prompt.md>) |

<details><summary><b>What each module does, in full</b></summary>

| Setup | You need | What it does |
|---|---|---|
| **Claude only** | Claude Pro | Opus plans, scores and reviews. Haiku scouts, Haiku, Sonnet and Opus build by task difficulty, an Opus fixer takes over after failed reviews. Pro plan only, no `agy` needed. |
| **Claude + Codex** | Claude Pro + a ChatGPT plan with Codex | Opus plans in phases. Luna, Terra and Sol build several tasks at once through `codex exec` on a ChatGPT plan. No relay subagent, graded reviews, three fix rounds, quota fallback. |
| **Claude + Opencode** | Claude Pro (OpenCode free models need no plan) | Opus plans in phases. Ten free OpenCode models build tasks at once through `opencode run`; the script falls back to the next model when one hits its free limit. Zero-retention models for private code, graded reviews, four fix rounds, Claude only fallback. |
| **Claude + Antigravity (Hydrogen)** | Claude Pro + Google AI Pro | Opus plans in waves. Gemini 4 Hydrogen (medium) builds every non-design task (Hydrogen high when a task needs more reasoning); Opus medium reviews every task; a failed review goes to Neon (medium, or high for Hydrogen-high work), then Opus medium; Gemini 4 Neon takes the hard ones and takes over if Hydrogen fails review too often; Gemini 4 Carbon (medium/high only) is the escalation after Neon and for long-horizon hard reasoning; Hydrogen low scouts (read-only). All Gemini models share one quota pool, with no Gemini fallback when it is drained (follow the drained-pool question). Quota fallback. |
| **Claude + Antigravity + Opencode (Hydrogen)** | Claude Pro + Google AI Pro (OpenCode free models need no plan) | Opus plans in phases. Gemini 4 Hydrogen (medium) is the default builder for exact mini-tasks and bulk work, and its first fix try runs at high. OpenCode free models are the overflow and fallback and handle scouting, images and big inputs. Gemini 4 Neon takes the hard tasks; Gemini 4 Carbon (medium/high only) is the escalation after Neon and for long-horizon hard reasoning; Hydrogen low is the scout fallback. All Gemini models share one quota pool; when it is drained there is no Gemini fallback and OpenCode takes over silently. Fix ladder Hydrogen, Neon, Carbon, Sonnet, Opus. Claude plan designs, reviews and fixes. Claude only fallback. |
| **Claude + Antigravity + Codex** | Claude Pro + Google AI Pro + ChatGPT Plus | Opus plans, then one call per task to `scripts/relay.sh`, which runs the whole loop with no Claude in between. Gemini 4 Hydrogen (medium) builds (its fix runs at high), Gemini 4 Neon takes the hard tasks, and GPT 6.2 Sol reviews read-only through `codex exec`; Terra does docs, Luna scouts, Astra is a read-only medium-only consultant (never writes). Fixes go back to the builder family, then agy Sonnet/Opus, with a Claude Sonnet/Opus review on every task (800-line rule); a Sol PASS never ends a task. Design and shell work stay on Claude. Gemini and Codex pools drain separately: 5-hour limits wait, weekly limits switch family, and when both are drained it asks you before switching to Claude only. |

</details>

## Retired modules

Antigravity no longer offers **Argon** or **Gemini Flash**, so three modules were retired on December 17, 2026. Their folders stay, with a short note that points to the replacement, so old links still work.

| Retired | Use instead |
|---|---|
| Claude + Antigravity (Argon) | [Claude + Antigravity (Hydrogen)](<Claude + Antigravity (Hydrogen)/README.md>) |
| Claude + Antigravity (Flash) | [Claude + Antigravity (Hydrogen)](<Claude + Antigravity (Hydrogen)/README.md>) |
| Claude + Antigravity + Opencode (Flash) | [Claude + Antigravity + Opencode (Hydrogen)](<Claude + Antigravity + Opencode (Hydrogen)/README.md>) |

## Install in three steps

Every module installs the same way. `<module>` is the folder name inside the zip, for example `claude-antigravity-hydrogen`.

1. **Get the zip.** Download it from the module's folder and put it in your project folder.
2. **Paste one line** into a new Claude Code session in that folder:
   ```
   Unzip <module>-files.zip in this folder, then read <module>/SETUP.md and follow it.
   ```
   Claude unzips the files, asks one question (may it edit files without asking each time) and installs the module.
3. **Start a new session and choose Opus.** Then run the module's `test-prompt.md`.

Prefer a terminal? Each module has a one-command installer. Mac, Linux or Git Bash: `bash <module>/install.sh`. Windows PowerShell: `powershell -ExecutionPolicy Bypass -File <module>\install.ps1`. Running it again is safe.

The original minimal setup guides ([English](setup/mac-setup-en.md) · [Egyptian Arabic](setup/mac-setup-ar.md)) used Argon and are kept for the first video only.

## What's in each module folder

```
<Module name>/
  README.md                 steps and how it works
  CLAUDE.md                 routing rules (project root)
  AGENTS.md                 the same rules for the other tools (not in Claude only)
  install.sh / install.ps1  one-command installer (Mac, Linux, Windows)
  SETUP.md                  setup steps Claude Code follows
  settings.json             approvals list (merged into .claude/settings.json)
  agents/                   5 to 7 subagents (go to .claude/agents/)
  rules/                    on-demand rule files (not in Claude only)
  scripts/                  the agy, codex, opencode or relay runner scripts
  <module>-files.zip        the same files, zipped
  test-prompt.md            a ready test prompt (not in Claude only)
setup/                      the original first-time setup guides
docs/                       the visual guide (GitHub Pages)
```

<details><summary><b>Exact files per module</b></summary>

```
Claude only/
  README.md                             steps and how it works
  CLAUDE.md                             routing rules (project root)
  install.sh / install.ps1              one-command installer (Mac, Linux, Windows)
  SETUP.md                              setup steps Claude Code follows
  settings.json                         approvals list (merged into .claude/settings.json)
  agents/                               7 subagents (go to .claude/agents/)
  claude-only-files.zip                 the same files, zipped
Claude + Codex/
  README.md, CLAUDE.md, AGENTS.md, install.sh / install.ps1, SETUP.md, settings.json
  agents/                               5 subagents (go to .claude/agents/)
  rules/                                4 on-demand rule files (go to .claude/m7/)
  scripts/codex-run.sh                  Codex runner (go to scripts/, chmod +x)
  claude-codex-files.zip                the same files, zipped
  test-prompt.md
Claude + Opencode/
  README.md, CLAUDE.md, AGENTS.md, install.sh / install.ps1, SETUP.md, settings.json
  agents/                               5 subagents (go to .claude/agents/)
  rules/                                4 on-demand rule files (go to .claude/m8/)
  scripts/opencode-run.sh               OpenCode runner (go to scripts/, chmod +x)
  claude-opencode-files.zip             the same files, zipped
  test-prompt.md
  model-research.md                     notes on the free models
Claude + Antigravity (Hydrogen)/
  README.md, CLAUDE.md, AGENTS.md, install.sh / install.ps1, SETUP.md, settings.json
  agents/                               7 subagents (go to .claude/agents/)
  rules/                                5 on-demand rule files (go to .claude/m10/)
  scripts/agy-run.sh                    agy runner (go to scripts/, chmod +x)
  claude-antigravity-hydrogen-files.zip the same files, zipped
  test-prompt.md
Claude + Antigravity + Opencode (Hydrogen)/
  README.md, CLAUDE.md, AGENTS.md, install.sh / install.ps1, SETUP.md, settings.json
  agents/                               7 subagents (go to .claude/agents/)
  rules/                                5 on-demand rule files (go to .claude/m11/)
  scripts/agy-run.sh, opencode-run.sh   agy and OpenCode runners (go to scripts/, chmod +x)
  claude-antigravity-opencode-hydrogen-files.zip   the same files, zipped
  test-prompt.md
Claude + Antigravity + Codex/
  README.md, CLAUDE.md, AGENTS.md, install.sh / install.ps1, SETUP.md, settings.json
  agents/                               7 subagents (go to .claude/agents/)
  rules/                                on-demand rule files (go to .claude/agc/)
  scripts/relay.sh                      agy<->Codex loop runner (go to scripts/, chmod +x)
  scripts/agy-run.sh, codex-run.sh      agy and Codex runners (go to scripts/, chmod +x)
  claude-antigravity-codex-files.zip    the same files, zipped
  test-prompt.md
```

</details>

## Contributing

Found a step that no longer works, or a model name that changed? See [CONTRIBUTING.md](CONTRIBUTING.md).

<sub>Created by Alqasim Shabana. Claude is a name of Anthropic's products, Gemini and Antigravity of Google's, Codex and ChatGPT of OpenAI's; this project is independent of all three.</sub>
