# Test prompt: Claude Max (Fable)

Use this after setup, in a new desktop-app session in the project folder with **Sonnet** and effort **Medium**. It is small on purpose: two phases, a few tasks, enough to see every step once.

## 1. Paste into the main chat (Sonnet)

```
Let's build a one-page "Daily focus" web app: plain HTML, CSS and JavaScript, no frameworks.
- I type up to 3 focus items for today; each has a checkbox.
- Items and their checked state survive a page reload (localStorage).
- A "Clear day" button empties the list after a confirm.
- A README.md explains how to open it.
Ask me anything you need, then write build prompt.md in two phases and send it to the plan session.
```

## 2. What should happen

1. **Main chat (Sonnet):** asks a question or two, writes `build prompt.md` with `Status: DRAFT`, then `IN REVIEW`, and offers a suggested task "Plan review: Daily focus".
2. **You:** click **Options** on the card, pick **Opus**, then **Start session**. In the new session, which sits under the main chat in the sidebar, set effort to **Medium**.
3. **Plan session (Opus):** lists what it would change, chats with you, scores each task on A N C R S V D and fills in the routes. Expect the README task on Haiku and the app tasks on Sonnet.
4. **Fable:** `fable-plan-reviewer` runs. Either the plan goes to `Status: APPROVED (Fable, ...)`, or Opus shows you Fable's findings to decide.
5. **Back in the main chat:** a message from the plan session arrives; Sonnet starts phase 1, at most 3 agents at once.
6. **Reviews:** each Haiku or Sonnet task is reviewed by `opus-reviewer`. On PASS, `progress-writer` updates `progress.md` and the next phase starts.
7. **End:** a short summary. `progress.md` lists every task with who built it and who reviewed it.

## 3. Then test a plan change and a fix

```
Add a dark mode toggle.
```
The main chat should write it under "Proposed changes", set `Status: CHANGE PROPOSED` and send it to the plan session, not build it.

```
The checkbox state doesn't survive a reload.
```
(Only if it really doesn't.) The main chat should treat it as a fix: `implementer-high` fixes, `opus-reviewer` reviews. No plan session.
