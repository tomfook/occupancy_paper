# Seat Occupancy Optimization - Lessons Learned

Project-specific lessons. Record failures, constraints, and pitfalls discovered during development.

> **Distribution criteria**: If a lesson is a general pattern applicable across projects, promote it to `knowledge/` using `/kaizen-reflect-learning`. Keep only project-specific lessons here.

## Inventory Log

Written by `/kaizen-update-docs`: one line per day an inventory was made, newest first, three days at most. A promotion candidate that has no entry (one that comes from auto memory, for example) is also placed here. The format is under "Markers" below.

- **Inventory**: 2026-12-14 (knowledge@24a3eb8) — full (5 entries). Graduated 0 new (2 already promoted, kept for the project-specific history) / candidates 1 (the entry added today) / deferred 0
- **Inventory**: 2026-12-13 — graduated 2, candidates 0, deferred 0

## Entry Format

```markdown
### [Short title] (YYYY-MM-DD)

- **Situation**: What you were trying to do
- **Problem**: What went wrong or what constraint was discovered
- **Lesson**: What to do differently next time
- **Promotion candidate**: One line on why it belongs in knowledge/  <!-- optional: it should be in knowledge/ and is not yet -->
- **Promoted**: → knowledge/path.md § Section  <!-- optional: once promoted, the candidate line becomes this -->
```

## Markers

Read by the label at the start of the line (`kaizen-learnings-inventory.sh`). Do not change the labels.

| Line | Meaning |
|---|---|
| `- **Promotion candidate**: <why>` | It should be in `knowledge/` and is not yet. The next `/kaizen-reflect-learning` receives it |
| `- **Promotion candidate**: <why> (deferred until: <condition>)` | Not handed over now. Reviewed again when the condition occurs |
| `- **Promoted**: → knowledge/<path>.md § <section>` | Promoted. The cross-project audit of `/kaizen-audit-knowledge` skips the entry |
| `- **Inventory**: YYYY-MM-DD (knowledge@<commit>) — <result>` | The record of an inventory (written in the section above). `knowledge@<commit>` is what the next inventory narrows its scope from |

## Lessons

### Check closed-form solutions against the numerical solution before adopting them (2026-12-13)

- **Situation**: The general four-parameter stationary distribution $\pi$ and dispatch probability $p_D$ had been derived symbolically (SymPy via an LLM session, 2025-11) and written into `occupancy.Rmd`.
- **Problem**: The formulas for $\pi_2$, $\pi_3$, $Z$ and four coefficients of $N_D$ did not satisfy $\pi T = \pi$, and stayed in the paper for about a year. The components summed to 1 and the first two balance equations held, so the result looked plausible; $N_D$ was consistent with the wrong $\pi$, so the error propagated.
- **Lesson**: Normalization is not a check. Before a closed form goes into the paper, substitute it back into the defining equation symbolically (residual must be 0) and compare it with the numerical eigenvector solution at several parameter points, including a non-symmetric one. Automated since 2026-12-14 by the `verification` chunk of `occupancy.Rmd`.
- **Promoted**: → knowledge/debugging/FORMULA_VERIFICATION.md § 採用前の確認

### Weight multiple queues by vehicles dispatched, not by groups arriving (2026-12-13)

- **Situation**: Pre-grouping Cases A/B/C combine separate queues; the overall occupancy was computed as the average of per-queue occupancies weighted by the share of arriving groups.
- **Problem**: Occupancy is guests carried divided by seats dispatched, so that average is wrong. At $p_2=p_3=p_4=1/3$ it gave 0.917 / 0.850 / 0.833 for A / B / C; the correct values are 0.900 / 0.844 / 0.844. B and C are equal there only because $p_3 = p_4$; in general B is better when $p_4 < p_3$ and C when $p_4 > p_3$. The same wrong formula had been written into `CLAUDE.md` as a guideline and into the planned ternary-plot code.
- **Lesson**: Use $\mathrm{E}[Ocp] = \mathrm{E}[x] / (n\,p_D)$ and add the queues' dispatch rates. Sanity-check any multi-queue figure by counting guests and vehicles for a small batch of groups (6 groups in Case A: 18 guests, 5 vehicles, 20 seats). Do not read a general rule off one reference point: the B/C equality was first explained as structural, and a second, non-symmetric distribution showed it was not.

### Check the state order of every section; relabeling indices is not enough (2026-12-13)

- **Situation**: The four-seat analysis declares $\Sigma = \{1,2,3,4\}$, but the Single-Parameter Model and Single-Rider Queue Case sections predate that definition.
- **Problem**: Their stationary vectors are in the order $(\pi_4, \pi_1, \pi_2, \pi_3)$. The values are correct, so $p_D$ and $\mathrm{E}[Ocp]$ agree with the general model and nothing looks wrong. The earlier plan to fix the notation only renamed $\pi_0..\pi_3$ to $\pi_1..\pi_4$, which would have made the text wrong.
- **Lesson**: When a state-space definition changes, permute the components of every vector and matrix written under the old order. A quick test: with $p_1 = 0$, state 1 is unreachable, so $\pi_1$ must be 0.

### Rewriting a whole file can silently change its line endings (2026-12-13)

- **Situation**: One section of `occupancy.Rmd` was replaced with a short Python script that read the file in text mode and wrote it back.
- **Problem**: The file uses CRLF line endings. Text mode read them as LF and wrote LF, so every line changed: for the committed change, `git diff --stat` would have shown 728 insertions / 661 deletions instead of 108 / 41 (the `-w` figure). Nothing failed, and only `git diff --stat` showed it. Whether the rendered output differs was not compared.
- **Lesson**: Read and write in binary mode (or with `newline=''`) when a script rewrites an existing file, and look at `git diff --stat` right after: a line count far above the intended change means something other than the content changed. `file <path>` shows the line terminators.
- **Promoted**: → knowledge/meta/GETTING_STARTED.md § git の差分・status が想定より膨らんだとき

### A value that is multiplied by zero is not checked by any aggregate (2026-12-14)

- **Situation**: The two-seat example listed the dispatch probability from each state, including $p_D(0) = p_1 + p_2 = 1$ ("always dispatch").
- **Problem**: The correct value is 0: the general formula $p_D(j)=\sum_{k=n-j+1}^{n} p_k$ is an empty sum at $j=0$, and an empty vehicle accommodates any group. Because $\pi_0 = 0$, neither $p_D$ nor $\mathrm{E}[Ocp]$ changes, so comparing the totals with the numerical solution or a simulation cannot find it. The first version of the verification chunk passed all 312 checks with the error in the text.
- **Lesson**: Check each component that the text states (per-state values, coefficients), not only the totals derived from them. A component whose weight is zero is the case the totals never test.
- **Promotion candidate**: Applies to any formula check: agreement of an aggregate does not verify a term that enters with zero weight
