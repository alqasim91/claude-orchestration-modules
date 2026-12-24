# Fix ladders (read before the first fix step of a run)

Every review and re-review is done by a NEW `opus-reviewer` (Opus · medium) that did not build or fix the work. When a review returns FAIL, send the reviewer's findings to the next step of the ladder for whoever built the task. "Built by" means the route the plan gave the task. Every step goes through the coordinator: the reviewer reports to you, you start the fixer, the fixer reports to you, you start the next review.

## Built by Haiku, Sonnet medium or Sonnet high

| Step | Who fixes | Who reviews |
|---|---|---|
| Build | the routed builder | `opus-reviewer` (Opus · medium) |
| Fix 1 (`<ID>-r1`) | `implementer-high` (Sonnet · high) | `opus-reviewer` (Opus · medium) |
| Fix 2 (`<ID>-r2`) | `opus-implementer` (Opus · medium) | `opus-reviewer` (Opus · medium) |
| Still FAIL | stop and ask the user | - |

## Built by Opus medium or Opus high

| Step | Who fixes | Who reviews |
|---|---|---|
| Build | the routed builder | `opus-reviewer` (Opus · medium) |
| Fix 1 (`<ID>-r1`) | `opus-implementer-high` (Opus · high) | `opus-reviewer` (Opus · medium) |
| Still FAIL | stop and ask the user | - |

## Fix brief
```
FIX <ID> round <n> [built by <model · effort>]
Original brief: <the task brief>
Findings to fix:
1. <finding from the latest review, as the reviewer wrote it>
Previous rounds: <one line each: who fixed, what the review said>
Files in scope: <same as the task>
Do not start other agents.
```

## Re-review brief
Send the reviewer the task brief, the findings from the previous review and the new `git diff`. Tell it to check each previous finding first (resolved or unresolved), then look for new issues.

## Asking the user
When a ladder runs out, stop that task (other tasks of the phase carry on) and tell the user in at most 6 lines: the task, what is still failing, whether the findings repeated or changed between rounds, and two or three options with your recommendation. Options can include: one more try by `opus-implementer-high`, changing the task (a plan change, section 5 of CLAUDE.md), or dropping it.

## Record every step
After each PASS, `progress-writer` records the task with every builder and reviewer it had, for example `Sonnet medium → Sonnet high (r1)` and `Opus medium ×2`. Record a stopped task the same way with result `STOPPED`.
