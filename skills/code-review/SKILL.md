---
name: code-review
description: "Review changes since a fixed point along three separated axes: Standards (repo conventions + Fowler smells), Spec (issue fidelity + scope creep), and Interrogation & Proof Audit (edge cases on Risky slices + real verification evidence). Single-pass by default to save tokens."
---

Three-axis review of the diff between `HEAD` and a fixed point:

- **Standards**: does the code conform to this repo's documented standards and avoid Fowler smells?
- **Spec**: does the code faithfully implement the originating issue / spec without scope creep?
- **Interrogation & Proof Audit**: what breaks at edge cases (especially on `Risky` slices), and does the verification evidence actually prove the observable acceptance criteria?

Keep the axes **strictly separate** so passing one never masks failing another.

## Process

### 1. Pin the fixed point
Confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff (`git diff <fixed-point>...HEAD`) is non-empty. Also note commits via `git log <fixed-point>..HEAD --oneline`.

### 2. Gather sources (once, lean)
- **Spec:** Issue reference in commits/prompt (`gh issue view`), or spec path. If none exists, note "no spec available" under `## Spec`.
- **Standards:** Repo docs (`AGENTS.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`) plus the **smell baseline** below:
  - Repo standards override the baseline.
  - Baseline smells are always labelled judgment calls (never hard violations); skip anything linters/typecheckers already enforce.
  - Smells: **Mysterious Name**, **Duplicated Code**, **Feature Envy**, **Data Clumps**, **Primitive Obsession**, **Repeated Switches**, **Shotgun Surgery**, **Divergent Change**, **Speculative Generality**, **Message Chains**, **Middle Man**, **Refused Bequest**.
- **Proof Bundle:** Commands, test results, repros, or UI evidence supplied by the author/builder (if any).

### 3. Review in one pass by default
Read the diff once and evaluate all three axes independently—do **not** spawn subagents unless the diff is very large (>800 changed lines), in which case you may split Standards and Spec into fresh parallel subagents to protect context.

For every finding, tag it **`[Blocking]`** (correctness, security, spec miss, unverified `Risky` claim, hard standard breach) or **`[Non-blocking]`** (judgment-call smell, minor polish) and cite `file:line`.

### 4. Output format (findings only; don't restate the diff)
Start with a single machine-readable verdict line:
- `VERDICT: PASS` (zero `[Blocking]` findings across all axes)
- `VERDICT: CHANGES_REQUESTED` (one or more `[Blocking]` findings)

Then report the three axes under separate headings (do not merge or rerank across axes):
- `## Standards` — hard violations (cite rule + `file:line`) and judgment-call smells.
- `## Spec` — missing/partial requirements, wrong behavior, or scope creep (quote spec line).
- `## Interrogation & Proof Audit` — concrete failure modes/edge cases (especially on `Risky` slices) and whether the Proof Bundle actually proves the acceptance criteria (flag mocked, skipped, or unverified claims).

End with a one-line summary: counts of blocking/non-blocking findings per axis.
