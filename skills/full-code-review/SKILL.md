---
name: full-code-review
description: Run both the thermo-nuclear code quality review and the standard code review-and-quality skill, merge findings, and assign a 1–5 severity score based on blast radius and engineering best practices. Use when the user wants a full review, strict review plus broad review, or a severity-scored code review.
metadata:
  opencode/slash: "true"
---

# Full Code Review

Run both reviews, merge findings, and score severity. No shortcuts — both reviews and the severity score always run.

## Requires

This skill is orchestration only. Install both dependencies first:

- `code-review-and-quality` by Addy Osmani (MIT):
  `npx skills add addyosmani/agent-skills@code-review-and-quality`
  <https://github.com/addyosmani/agent-skills/tree/main/skills/code-review-and-quality>
- `thermo-nuclear-code-quality-review` (in this repo):
  `npx skills add rotimi-babalola/useful-skills@thermo-nuclear-code-quality-review`

If either skill is missing, stop and tell the user which one to install. Do
not invent a substitute rubric.

## Process

1. Load and run `code-review-and-quality` first (five axes: correctness, readability, architecture, security, performance). Follow its SKILL.md exactly, including its output format and severity labels.
2. Load and run `thermo-nuclear-code-quality-review` second. Follow its SKILL.md exactly — ambitious structural lens, code-judo moves, 1k-line rule, spaghetti-growth flags.
3. Score every finding from both reviews on the **1–5 severity scale** below (`1` = most severe, `5` = least severe), and compute an **overall severity score** for the change.
4. Merge into one report:
   - `## code-review-and-quality` — findings verbatim, ordered by that skill's leverage rule (correctness/security first), with each finding tagged `[S1]`–`[S5]`.
   - `## thermo-nuclear` — findings verbatim, ordered by that skill's priority list, with each finding tagged `[S1]`–`[S5]`.
   - `## Severity score` — overall score (`1/5`–`5/5`, where `1` is most severe and `5` is least severe), score breakdown (count of findings per level), and a concise justification grounded in blast radius, reversibility, and compounding risk.
   - `## Merged verdict` — one line: overall severity score, total findings per skill, and worst issue per skill. If the two reviews conflict (one approves, one blocks), the thermo-nuclear blocker wins and is stated explicitly.

## Severity Score (1–5)

Scale runs from **1 (most severe)** to **5 (least severe)**. Judge every finding by **blast radius** (how many users, services, data paths, or future changes are affected if it ships) combined with **software engineering fundamentals** (security, data integrity, correctness/reliability, reversibility, performance/operational risk, testability, and long-term architectural/maintainability cost).

| Score | Level | Blast Radius & Engineering Criteria |
|---|---|---|
| **1** | **Critical** | System-wide or irreversible impact: security vulnerabilities (auth bypass, injection, secret exposure), data loss/corruption, unrecoverable migrations, broken public/shared contracts, production outages, or severe correctness bugs in core/shared paths. Ship-stopper. |
| **2** | **High** | Broad impact across multiple flows, users, or teams: functional bugs on key paths, race conditions or non-atomic state updates, hot-path performance regressions (N+1, unbounded queries/loops), missing tests on high-risk logic, or severe structural regressions (feature logic leaking into shared core, tangled spaghetti in high-churn paths, major missed simplifications on core architecture). Blocker. |
| **3** | **Moderate** | Contained to one feature or module: localized edge-case bugs, unhandled non-critical error paths, thin test coverage on secondary flows, or maintainability debt (pushing a file past 1k lines without decomposition, duplicating a canonical helper, unclear type boundaries or silent fallbacks, avoidable indirection). Should fix before merge. |
| **4** | **Low** | Narrow, isolated impact: local readability or naming improvements, small refactors or decomposition polish, minor non-hot-path inefficiencies, or optional structural cleanups with low regression risk. |
| **5** | **Minimal** | Negligible impact: cosmetic/style nits, optional suggestions, FYI notes, or zero actionable findings. Safe to ship as-is. |

### Scoring Rules

- **Worst-finding bound:** The overall score is never less severe (never a higher number) than the worst individual finding (e.g., a single `[S2]` means the overall score is `2/5` or `1/5`).
- **Compounding risk:** Escalate the overall score by one level (e.g., `3/5` → `2/5`) when multiple findings reinforce each other on the same critical path, shared boundary, or invariant, or when high-risk logic lacks verification/tests.
- **No issues found:** Assign `5/5` and state that no actionable issues were found.
- **Calibrated honesty:** Score based on actual blast radius and engineering impact rather than diff size — a 3-line auth or shared-state bug is `[S1]`; a 400-line mechanical rename is `[S5]`.
