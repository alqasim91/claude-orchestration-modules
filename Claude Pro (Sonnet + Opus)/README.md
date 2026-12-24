# Claude Pro (Sonnet + Opus): Sonnet coordinates, Opus plans and reviews

For Claude Pro. It is the Claude Max flow sized for Pro: Sonnet runs the main chat and keeps your build moving, Opus studies the plan with you in a session nested under the main chat and gives every task a model and effort, you approve it, and a fresh Opus agent reviews every task.

Pick this over **Claude only** when you want to write the plan in a Sonnet chat and settle it with Opus in a separate chat. Claude only keeps everything in one Opus chat.

Everything runs on your Claude plan. No other subscription is needed. Opus work (planning, every review, hard tasks) draws on your usage limit fastest, so only 2 agents run at once.

## How it works

```
 Main chat (Sonnet · medium)          Plan session, nested (Opus · medium)
 ───────────────────────────          ────────────────────────────────────
 1. Brainstorm with you
    write plan.md           ───────▶  2. Study the plan, chat with you
                                         score A N C R S V D, set model + effort
                                         per task
                                      3. "Do you approve this plan?" → your yes
 4. Build phase by phase   ◀───────     "Plan is approved."
    max 2 agents at once
 5. Review → fix ladder → progress.md
```

1. **Brainstorm.** You and Sonnet settle the specs. Sonnet writes `plan.md` in phases. Sonnet never approves a plan.
2. **Plan session.** Sonnet starts a "Plan review" session nested under the main chat. It waits, doing nothing. You open it, switch it to **Opus** with **Medium** effort and type **go**. Then it reads the plan and you chat with Opus there.
3. **Your approval.** Opus writes the agreed changes and routes into `plan.md`, checks it, and asks you to approve it. Only your yes approves it.
4. **Build.** Opus messages the main chat. Sonnet starts the builders phase by phase, at most 2 agents at once and never two on the same file. Every agent reports back to Sonnet, and Sonnet starts the next one.
5. **Review and record.** Each task is reviewed by a new Opus agent that did not build it, fixed on the ladder if it fails, and recorded in `progress.md` by a Haiku agent.

## Who builds, who reviews, who fixes

Every review is done by a new Opus · medium agent.

| Built by | Fail 1 | Fail 2 | Fail 3 |
|---|---|---|---|
| Haiku, Sonnet medium or Sonnet high | Sonnet · high fixes | Opus · medium fixes | stop, ask you |
| Opus medium or Opus high | Opus · high fixes | stop, ask you | - |

The design shell and the project scaffold always go to Sonnet high in phase 1. Haiku only gets work that needs no thinking: docs, scouting, packaging files after the code exists, exact copies of a pattern.

## New features vs fixes

- **A new feature or a change to the plan** (new or dropped feature, scope, a phase done differently, a different route) goes through the full flow again. Sonnet writes it under "Proposed changes" in `plan.md` and sends it to the plan session. Opus studies it with you, you approve, then Sonnet builds.
- **A bug or a fix inside a task already approved** takes the fix ladder above. It never goes back to the plan session.

## The seven letters (how Opus assigns models)

Each task gets 0, 1 or 2 on each letter: **A**mbiguity, **N**ovelty, **C**oupling, **R**eversibility, **S**ensitivity, **V**erifiability, **D**iagnosis. The same scale as the Claude only module.

| Route | When (first match wins) |
|---|---|
| Sonnet · high | the design shell and the project scaffold, always, before scoring |
| Opus · high | three or more letters = 2, or D = 2 and S = 2 |
| Opus · medium | D = 2, two letters = 2, S = 2 with N ≥ 1, or A = 2 with C = 2 |
| Haiku | A, R, S, V, D all 0, total ≤ 2, complete spec, a tool can check it |
| Sonnet · high | one letter = 2, or total ≥ 6 |
| Sonnet · medium | everything else |

These thresholds are a starting point. `progress.md` records who built each task and how many reviews it took, so you can tune them.

## What's in the zip

```
claude-pro/
├── install.sh / install.ps1   ← one-command installer (Mac, Linux, Git Bash / Windows)
├── settings.json              ← the approvals list the installer adds
├── CLAUDE.md                  ← the coordinator's rules (main chat)
├── SETUP.md                   ← setup steps Claude Code follows
├── test-prompt.md             ← a ready test
├── rules/
│   ├── plan-session.md        ← the planner's rules (Opus plan session) → .claude/pro/
│   └── fix-ladders.md         ← the fix ladders → .claude/pro/
├── templates/
│   ├── plan.md                ← plan layout → .claude/pro/plan-template.md
│   └── progress.md            ← progress layout → progress.md (only if you have none)
└── agents/                    ← 8 subagents → .claude/agents/
    ├── scout.md               ← Haiku · read-only lookups
    ├── haiku-implementer.md   ← Haiku · high · no-thinking tasks
    ├── progress-writer.md     ← Haiku · writes progress.md only
    ├── implementer.md         ← Sonnet · medium · builds
    ├── implementer-high.md    ← Sonnet · high · design, scaffold, builds, fix 1
    ├── opus-implementer.md    ← Opus · medium · builds, fix 2
    ├── opus-implementer-high.md ← Opus · high · builds, fixes Opus work
    └── opus-reviewer.md       ← Opus · medium · reviews every task and fix
```

## What you need

- A Claude Pro plan
- The Claude desktop app with Claude Code. The nested plan session and the messages between sessions use the desktop app's Code tab. Cross-session messaging needs Claude Code v2.1.224 or later (v2.1.234 on native Windows).
- The files in this folder, or `claude-pro-files.zip`

## Setup (Mac and Windows)

**Easiest: let Claude Code set it up**

1. Put `claude-pro-files.zip` in your project folder.
2. Open the Claude desktop app. Click **New session** and pick your project folder.
3. Paste this line:
   ```
   Unzip claude-pro-files.zip in this folder, then read claude-pro/SETUP.md and follow it.
   ```

Claude Code unzips the files, asks you one question (may it edit files without asking each time), installs the module and tells you what is left.

**Or run the installer yourself** from the project folder:
- Mac, Linux or Git Bash: `bash claude-pro/install.sh`
- Windows (PowerShell): `powershell -ExecutionPolicy Bypass -File claude-pro\install.ps1`

Running it again is safe.

**Then:** start a new session in the folder, choose **Sonnet** in the model picker and set effort to **Medium**. Paste the prompt from `test-prompt.md` to try it.

## Good to know

- **Why the plan session waits for "go".** Sonnet can start the nested session, but the model it asks for may not apply (a test started a Sonnet request on Haiku). So the session waits until you switch it to Opus and type go, and checks its model before it reads the plan. If Sonnet can't start a session, it offers a suggested task card instead (pick Opus under **Options**, then **Start session**), or gives you a prompt to paste into a new Opus session.
- **Keep both sessions in the same kind of permission mode.** A message between a session that bypasses permissions and one that doesn't is held, and the desktop app can't show the approval for it, so it waits and then drops. Ask or Accept edits in both is safe.
- **If a message between sessions doesn't arrive,** type it yourself in the main chat: "The plan is approved, start building."
- **Terminal users:** run the plan session as a second `claude` session in the same folder on Opus. Messages between sessions on the same machine work there too.

## Troubleshooting

- **Sonnet writes code itself.** The main chat isn't reading `CLAUDE.md`. Check it sits in the project root, then start a new session.
- **The plan session acts like the coordinator.** Its first message didn't say "You are the plan session". Paste: `You are the plan session. Read .claude/pro/plan-session.md and follow it.`
- **Everything runs on one model.** Each agent file must keep its `model:` and `effort:` lines; don't rename the files.
- **You hit your usage limit.** The run stops and waits for the reset. It never swaps a model or skips a review.
