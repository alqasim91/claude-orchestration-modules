Read this after the 3rd reviewed Helium-built task of a run, if any Helium-built task failed its first review. Self-contained.

# Helium safety switch (per run)
Opus keeps a tally of Helium-built tasks (the report's `model that ran` is Helium) and whether each passed or failed its FIRST review (re-reviews after a fix do not change the tally). Tasks that fell back to agy Sonnet are not in the tally.
- From the 3rd reviewed Helium-built task on, after each first review: if MORE than 1 in 3 of the Helium-built tasks reviewed so far failed their first review (failed x 3 > reviewed), the switch trips. Count only tasks reviewed so far, not tasks still running or planned.
- Once tripped, Opus stops routing NEW tasks to Helium for the rest of the run, and stops using Helium for fix steps. Tasks already building on Helium finish and are reviewed as usual. New tasks that were headed for Helium (Routing step 4) now go to **Neon high** (Routing step 5 tasks stay on Neon as planned). Neon takes the Gemini pool's quota too, so use it for the rest of the run only on tasks that would have gone to Helium; if the Gemini pool is drained they fall to agy Sonnet by the script's chain.
- Opus says so in a plan line ("Helium safety switch tripped: <failed> of <reviewed> Helium-built tasks failed their first review; new tasks go to Neon high") and in `.m10/last-run.md`, with the tally.
- Helium-low scouting is not affected. If the Gemini pool AND agy Sonnet are both drained when the switch has tripped, all remaining non-design builds are held as in `drained-pools.md`, with the question ("wait for the reset, or switch to Claude only?").
- The tally and the switch reset on the next run.
