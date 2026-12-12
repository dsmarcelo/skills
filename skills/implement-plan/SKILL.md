---
name: implement-plan
description: "Implement a GitHub plan issue (from planning) in one session, test-first, with observable proof and a deslop pass."
disable-model-invocation: true
---

# Implement plan

Argument: issue number or URL. If missing, ask. Invoking this skill is approval to start.

1. **Read the contract.** Read the issue and `AGENTS.md`. Use targeted searches (`rg -n` / `rg -l`). If a spec decision looks wrong or contradicts the codebase, stop and ask; don't silently redesign.
2. **Slice-by-slice TDD.** Work task by task in dependency order, test-first at the issue's test seams.
   - Keep the **minimal effective diff**: smallest coherent change; no drive-by refactors, speculative abstractions, or unrelated edits.
   - **Bug tasks:** write a failing repro test first and fix the root cause, not a band-aid.
   - **2-strike rule:** if two attempts fail for the same reason, stop and re-check the underlying assumption instead of looping.
   - After each task: run quick checks, tick its checkbox in the issue, and commit.
3. **Stay single-agent by default.** Do the work yourself to avoid token waste. Use subagents/workers only for genuinely large, independent slices with explicit non-overlapping file ownership.
4. **Prove It Works.** Run the repo's full verification as `AGENTS.md` defines it (typecheck, lint, tests, plus Orca browser / UI check if touching UI). Collect a compact **Proof Bundle**: exact commands run, pass/fail output, before/after repro for bugs, and UI check/screenshot paths. If a check can't run, say which and why—never fake or weaken checks.
5. **Deslop pass.** Inspect `git diff <base>...HEAD` once to remove redundant comments, dead helpers, debug leftovers, and AI filler.
6. **Review & report.** Review once against the issue. When opening a PR, link `Closes #<N>`, keep the description concise and unslopped (what, why, Proof Bundle, review summary), and open a PR only when asked or required by your workflow.
