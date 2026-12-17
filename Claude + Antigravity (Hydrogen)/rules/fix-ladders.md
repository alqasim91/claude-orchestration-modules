Read this before launching the first fix step of a run (any review returned FAIL). Self-contained. Cross-rules: Hydrogen, Neon and Carbon never review; a read-only Hydrogen-low scout never builds or fixes; no agy model reviews; the main session never implements.

# Fix ladders (max 3 steps per task; 4 for Neon-built; 2 for Hydrogen-built work)
When a task fails review, send the defect list to the next step of the ladder for whoever built it. "Built by" = the model that actually ran (the report's `model that ran`, after any fallback). Skip a step whose agy model is drained (fresh marker, or `agy-run.sh` exit 3 "drained"). A drained model is never replaced by another agy model in a fix: all Gemini models share one pool, so a drained pool skips every Gemini step (below).

| Built by | r1 | r2 | r3 | r4 | r5 |
|---|---|---|---|---|---|
| Hydrogen medium (default route) | **Neon medium** (`agy-run.sh --model neon-medium --no-fallback`) | `claude-opus-builder` (Opus medium), then record and continue | - | - | - |
| Hydrogen high (Opus picked high) | **Neon high** (`agy-run.sh --model neon --no-fallback`) | `claude-opus-builder` (Opus medium), then record and continue | - | - | - |
| Neon (hard task, any effort) | **Neon** (the same model and effort, `--no-fallback`) | **Carbon high** (`--model carbon-high --no-fallback`) | `claude-sonnet-builder` (Sonnet high) | `claude-opus-builder` (Opus medium) | - |
| Carbon (long-horizon task), agy Sonnet or agy Opus | the same agy model (`agy-run.sh --no-fallback`) | `claude-sonnet-builder` (Sonnet high) | `claude-opus-builder` (Opus medium) | - | - |
| `claude-sonnet-builder` (design) | the same agent | `claude-opus-builder` | record and continue | - | - |
| `claude-opus-builder` (design or sensitive) | the same agent | record and continue | - | - | - |
| `claude-haiku-builder` (tiny edit) | the same agent | `claude-sonnet-builder` | `claude-opus-builder` | - | - |

- Hydrogen-built ladders, exactly: built on medium: Neon medium, then Opus medium (`claude-opus-builder`); built on high: Neon high, then Opus medium. Then record and continue. Every review is `opus-reviewer` (Opus medium); never Opus high. Neon-built: Neon, then Carbon high, then Sonnet high, then Opus medium. Skip drained steps. Neon is stronger than Hydrogen, so it fixes Hydrogen's work on the first try; if that fails, Opus medium takes over. Carbon is slower (about 2x) and burns the pool faster, so it is used only after Neon failed review; never `carbon-low` or `carbon-xhigh` (they do not exist for fixes).
- **Gemini pool drained** (fresh `gemini-pool` marker, or exit 3 on any Gemini fix): every Gemini step (Hydrogen, Neon, Carbon) is out, all in one pool, and there is no Gemini replacement. Go straight to the Claude steps (Hydrogen-built: `claude-opus-builder`; Neon-built: `claude-sonnet-builder` then `claude-opus-builder`).
- Hydrogen safety switch tripped (`safety-switch.md`)? Skip the Hydrogen step for fixes as well: start at Neon high.
- Hydrogen, Neon and Carbon never review; a read-only Hydrogen-low scout never builds or fixes. Never use another agy model for these fixes.
- A fix of Hydrogen-built work is one task for the whole task, not per mini-task. Hydrogen, Neon and Carbon fix steps get the whole task diff and the defect list and own all the task's files.
- If the ladder is used up and the task still fails review: record the defect in the final summary and continue.
- Claude only mode uses its own ladder (see `drained-pools.md`).

## Launching fix steps
- After reviewing a wave, send all defect fixes together in one message, same caps. A fix task keeps the original `owns:` (for a task split into mini-tasks, every file of the task) and gets `task: <id>-r1` ... `<id>-r4`, matching its step in the ladder (a skipped step leaves its number unused: with the Gemini pool drained, a Hydrogen-built fix starts at `-r2`).
- The brief body is the defect list (for a Hydrogen, Neon or Carbon fix of Hydrogen-built work: the whole task diff and the defect list). Add a note if an earlier run stopped partway on a quota error.
- Any Claude-plan fix is printed in the plan line (e.g. `w1-home-r2 -> claude-opus-builder (Claude plan, Opus medium; Gemini pool drained)`) and goes in `.m10/last-run.md`.
