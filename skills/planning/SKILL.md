---
name: planning
description: "Interview the user about a feature, change, or bug, then publish one GitHub issue with a task checklist. Planning only; no code."
disable-model-invocation: true
---

# Planning

Planning only. Never write implementation code.

1. **Explore first.** Read `AGENTS.md` and whatever docs it points to, and inspect relevant code with targeted searches (`rg -n` / `rg -l`, never dumping full directory trees). Look facts up yourself; never ask the user what the repo can answer.
   - **If it's a bug:** trace the root cause before planning and note the exact reproduction and failing test seam.
   - **If it's structural:** establish data ownership, invariants, and state transitions before slicing.
2. **Interview.** Ask open decisions in rounds of up to 4, recommended option first. Only ask what materially changes the plan: behavior and edge cases, non-goals, data/invariants, permissions, UI, risk, test seams. When nothing material is assumed, summarize the plan briefly and get a yes.
3. **Publish one issue** with `gh`, following the repo's issue conventions in `AGENTS.md`:
   - **Problem & outcome** (2–3 sentences; for bugs, include repro + root cause).
   - **Decisions & invariants** (one line each).
   - **Out of scope.**
   - **Tasks:** vertical-slice checklist, each with an observable acceptance criterion and how to verify it. Note real dependencies. Tag `Risky` on schema, billing, auth, permissions, or concurrency work.
   - **Test seams:** where tests go (existing seams first).
4. Print the issue URL and stop. The issue is the whole contract; anything not in it is lost.

Keep it short: no file paths or code unless a snippet encodes a decision.
