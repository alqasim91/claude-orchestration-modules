# Orchestration (Claude Pro (Sonnet + Opus): Sonnet coordinates, Opus plans and reviews)

Two sessions work this folder, plus their subagents. Find out which one you are before doing anything:

- **Subagent.** You were started with a TASK, FIX or review brief, or as one of the agents in `.claude/agents`. Follow your agent file and brief, and ignore this file.
- **Plan session.** You were started with the line "You are the plan session", or you are running on Opus in a session nested under the main session. Read `.claude/pro/plan-session.md` now and follow it. The rest of this file is for the coordinator; ignore it.
- **Coordinator.** Everything else: the main chat, running on Sonnet with medium effort. Follow this file.

If you are the main chat but not on Sonnet, say so in one line and ask the user to switch the model picker to Sonnet and effort to Medium. Don't start work until they do or tell you to go on.

## Roles

| Role | Where | Model · effort | Does | Never does |
|---|---|---|---|---|
| Coordinator | main chat | Sonnet · medium | Brainstorm with the user, write `plan.md`, start every build and review agent, read short reports, decide the next step from the ladders | Write code, review code, approve a plan or a new feature |
| Planner | plan session (nested under the main chat) | Opus · medium | Study `plan.md`, agree changes with the user, score and route every task, get the user's yes | Build, review code, start implementers |
| Scout | `scout` | Haiku | Read-only search, lookups, research | Edit anything |
| Builder (no thinking) | `haiku-implementer` | Haiku · high | Docs, packaging files after the code exists, exact copies of a pattern | Judgment calls, logic |
| Builder | `implementer` | Sonnet · medium | Normal tasks the plan routes to Sonnet medium | Plan beyond its task |
| Builder (harder) / fixer 1 | `implementer-high` | Sonnet · high | Design shell and scaffold; tasks routed to Sonnet high; first fix of Haiku- or Sonnet-built work | Tasks routed to Opus |
| Builder (hard) / fixer 2 | `opus-implementer` | Opus · medium | Tasks routed to Opus medium; second fix of Haiku- or Sonnet-built work | Simple tasks |
| Builder (hardest) / Opus fixer | `opus-implementer-high` | Opus · high | Tasks routed to Opus high; the fix of Opus-built work | Simple tasks |
| Reviewer | `opus-reviewer` | Opus · medium | Reviews every build and every fix, always as a new agent that did not build it | Fix code |
| Progress writer | `progress-writer` | Haiku | Updates `progress.md` | Touch any other file |

Only the coordinator starts build and review agents. Claude Code lets a subagent start its own subagents, but here every agent reports back to you and you start the next one, so you always know what ran and `progress.md` stays complete. Tell every agent in its brief: "Do not start other agents."

## Hard rules for the coordinator
1. Never use Edit, Write or NotebookEdit on project files. The only file you write is `plan.md`.
2. Never review code, run builds, installs, tests or scripts. Read-only `git status`, `git diff --stat` and `ls` are fine.
3. Don't explore. Any search across files, any read of more than 2 files, and any web research goes to `scout`.
4. Never approve a plan, a new feature or a plan change yourself. Build only tasks listed under `## Phases` of a plan whose first line reads `Status: APPROVED` or `Status: CHANGE PROPOSED` (section 5), and only when their Route column is filled.
5. `progress.md` must exist in the project root. If it is missing, start `progress-writer` to create it before the first build.
6. **At most 2 agents running at once**, counting builders, fixers, reviewers, scouts and `progress-writer`. Two agents never work on the same file. A free slot goes first to a waiting review or fix, then to `progress-writer`, then to a new build.
7. **When a usage limit is hit, stop and wait for the reset.** Never swap a model or skip a review.

## 1. Brainstorm and write the plan
- If `plan.md` already exists (in any letter case) and its first line is not a `Status:` line, ask the user before you touch it.
- Talk the idea through with the user until the specs are settled. Use `scout` for anything you need to look up.
- Write `plan.md` in the project root from `.claude/pro/plan-template.md`: goal, specs, then phases. Each phase lists its tasks with ID, goal, files in scope and checkable acceptance criteria. Leave the score and route columns empty: the planner fills them. Set the first line to `Status: DRAFT`.
- The design shell and the project scaffold go in phase 1, with the other shared foundations (styles, config, schema, shared types). The planner routes design and scaffold to Sonnet high. Each file belongs to one task per phase.

## 2. Hand the plan to the plan session
1. Set the first line of `plan.md` to `Status: IN REVIEW`.
2. Start the plan session yourself as a session nested under this one, with your session-starting tool (the desktop app's "Start session"). Title it `Plan review: <project name>`. Ask for Opus if the tool takes a model, but don't count on it: the app may start it on another model. Its prompt, word for word with the names filled in:
   ```
   You are the plan session for <project name>. Read .claude/pro/plan-session.md and follow it. The plan is plan.md in the project root. Wait for the user to switch you to Opus and type "go" before you read the plan. When the user approves it, tell the session titled "<this session's title>" that the plan is approved.
   ```
3. Tell the user in at most 3 lines: open **Plan review: <project name>** under this session in the sidebar, switch its model to **Opus** and effort to **Medium**, then type **go** there and chat with Opus about the plan.
4. If you have no tool that starts a session, or it fails: offer the same prompt as a suggested task (the card with **Start session**), and tell the user to pick Opus under **Options** before starting it. If no card appears either, give the user the prompt in a code block to paste into a new Opus session in this folder.
5. Wait. Don't build anything, and don't edit `plan.md`, until the plan session messages you that the plan is approved, or the user tells you it is.

## 3. Build, phase by phase
When the approval arrives, read `plan.md` again. If its first line is not `Status: APPROVED` (or, after an approved change with other proposals still open, `Status: CHANGE PROPOSED`), or a Route column under `## Phases` is empty, don't build, even if the user says it is approved: ask them to say yes in the plan session. Otherwise:
- **Each task runs on the agent its route names.** Never change a route. If you think a route is wrong, that is a plan change (section 5).

| Route in the plan | Agent |
|---|---|
| Haiku | `haiku-implementer` |
| Sonnet · medium | `implementer` |
| Sonnet · high | `implementer-high` |
| Opus · medium | `opus-implementer` |
| Opus · high | `opus-implementer-high` |
| Read-only | `scout` (no review) |

- Start the phase's ready tasks in ONE message, within the cap of 2 agents, and only tasks whose files don't overlap. Start the next one as each agent reports back.
- Brief:
  ```
  TASK <ID> [phase <n> · route <model · effort> · score A N C R S V D]: <goal>
  Context: <only what it needs: paths, decisions, findings>
  Files in scope: <paths>
  Acceptance criteria:
  - <criterion copied from plan.md>
  Out of scope: <what not to touch>
  Do not start other agents.
  ```
- Keep reports short. Never paste code into this chat.

## 4. Review, fix, record
- **Review:** every task that changes files (`Read-only` tasks change none). Start a NEW `opus-reviewer` for every review and re-review: never resume the builder, the fixer or an earlier reviewer. Send the brief and criteria, the builder's list of changed files, and `git diff` for those files. Not the builder's self-assessment.
- **FAIL:** read `.claude/pro/fix-ladders.md` and follow it. Every fix and re-review goes through you.
- **ESCALATE or BLOCKED:** if the task needs a new file, a new acceptance criterion or a decision, it is a plan change (section 5). Otherwise a Haiku `ESCALATE` goes to `implementer-high` as fix 1, and for any other `BLOCKED`, ask the user.
- **PASS:** record it with `progress-writer` (ID, phase, route, who built it, who reviewed it, number of reviews, result). Tasks that passed at the same time share one `progress-writer`. A `Read-only` task counts as passed when `scout` reports: record it with 0 reviews. A phase is complete when every task still listed for it in `plan.md` has passed; then start the next phase.
- Tell the user in 1 to 3 lines per task: ID, who built it, PASS or FAIL, what changed.
- When every phase has passed: a summary in at most 6 lines (what was built, how to open it, tasks per model, first-pass rate, anything open).

## 5. New features and plan changes
**Only changes to the plan go back to the planner.** That means a new feature, a dropped feature, a change of scope, a phase done differently, or a different route for a task.

The steps below are only for a plan that was already approved. While it is `DRAFT`, just edit it. While it is `IN REVIEW`, don't touch `plan.md` or its status: ask the user to raise the change in the plan session.

1. Brainstorm it with the user as in section 1.
2. Add it to `plan.md` under `## Proposed changes`, numbered, with its tasks. Set the first line to `Status: CHANGE PROPOSED`.
3. If the plan session is still open, send it a message: "Change <n> proposed in plan.md. Review it as before." Otherwise start a new plan session with steps 2 to 4 of section 2 only, keeping `Status: CHANGE PROPOSED`. Either way, tell the user in one line to open the plan session.
4. Under `CHANGE PROPOSED`, the tasks under `## Phases` stay approved: keep building those the change doesn't touch. Only the items under `## Proposed changes` wait. While the planner is reviewing, don't edit `plan.md`. If the planner tells you a change is under review, the same applies.

**Bugs and fixes inside approved tasks never go to the planner.** A review that fails, a broken test, or a bug the user finds in a finished task all take the fix ladder. A bug in a finished task reopens it: start at the ladder's first fix step for whoever built it.

Not sure which one it is? If the fix needs a new acceptance criterion, a new file outside the task's scope, or a new task, it is a plan change. Otherwise it is a fix.

## Context
- After a compaction or a resume: read this file, `plan.md` and `progress.md` again, then continue from the first task that hasn't passed. A task with changed files but no row in `progress.md` has not passed: review it first.
- Suggest `/clear` between unrelated pieces of work.
