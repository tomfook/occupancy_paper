# Seat Occupancy Optimization - Lessons Learned

Project-specific lessons. Record failures, constraints, and pitfalls discovered during development.

> **Distribution criteria**: If a lesson is a general pattern applicable across projects, promote it to `knowledge/` using `/kaizen-reflect-learning`. Keep only project-specific lessons here.

## Inventory Log

Written by `/kaizen-update-docs`: one line per day an inventory was made, newest first, three days at most. A promotion candidate that has no entry (one that comes from auto memory, for example) is also placed here. The format is under "Markers" below.

- **Inventory**: 2026-12-15 (knowledge@43185aa) — narrowed (8 entries; judged the two unpromoted entries, both kept). Graduated 0 / candidates 1 (the line below, added today) / deferred 0
- **Promotion candidate**: no entry (mutation testing, 2026-12-15) — a mutation that still passes may cancel itself in the mutated code before it says anything about the test: one of two boarding lines of a simulator was changed, the queue went negative, and the end-of-stream line subtracted the excess; with both lines changed the check stopped. Happened once
- **Inventory**: 2026-12-14 — graduated 4, candidates 0, deferred 0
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
- **Cause and fix (2026-12-14)**: The two sections were written under Interpretation B (states 0-3 = seats filled when the next group arrives), and B-state 0 is A-state 4. Both sections now use $\Sigma=\{1,2,3,4\}$, and the verification chunk checks their vectors.

### Rewriting a whole file can silently change its line endings (2026-12-13)

- **Situation**: One section of `occupancy.Rmd` was replaced with a short Python script that read the file in text mode and wrote it back.
- **Problem**: The file uses CRLF line endings. Text mode read them as LF and wrote LF, so every line changed: for the committed change, `git diff --stat` would have shown 728 insertions / 661 deletions instead of 108 / 41 (the `-w` figure). Nothing failed, and only `git diff --stat` showed it. Whether the rendered output differs was not compared.
- **Lesson**: Read and write in binary mode (or with `newline=''`) when a script rewrites an existing file, and look at `git diff --stat` right after: a line count far above the intended change means something other than the content changed. `file <path>` shows the line terminators.
- **Promoted**: → knowledge/meta/GETTING_STARTED.md § git の差分・status が想定より膨らんだとき

### A value that is multiplied by zero is not checked by any aggregate (2026-12-14)

- **Situation**: The two-seat example listed the dispatch probability from each state, including $p_D(0) = p_1 + p_2 = 1$ ("always dispatch").
- **Problem**: The correct value is 0: the general formula $p_D(j)=\sum_{k=n-j+1}^{n} p_k$ is an empty sum at $j=0$, and an empty vehicle accommodates any group. Because $\pi_0 = 0$, neither $p_D$ nor $\mathrm{E}[Ocp]$ changes, so comparing the totals with the numerical solution or a simulation cannot find it. The first version of the verification chunk passed all 312 checks with the error in the text.
- **Lesson**: Check each component that the text states (per-state values, coefficients), not only the totals derived from them. A component whose weight is zero is the case the totals never test.
- **Promoted**: → knowledge/debugging/FORMULA_VERIFICATION.md § 採用前の確認

### A formula that fails under the document's convention may be written under another one (2026-12-14)

- **Situation**: The Single-Parameter Model gave a matrix $T_D$ with $p_D=\pi T_D \mathbf{1}=0.8827$ and a weight vector $w$ with $\mathrm{E}[Ocp]=\pi w=0.8213$. Computed as typed at $p=1/20$ they give 1.485 and 0.725.
- **Problem**: They were reported as wrong. They were a consistent calculation under Interpretation B in column orientation: $\pi$ against the column sums of $T_D$ gives $p_D$, and $\pi w = \mathrm{E}[x]/4$, so only the division by $p_D$ was missing. The signs were visible beforehand: the labels $\pi_0..\pi_3$, the order $(4,1,2,3)$, and 0.725 being exactly $\mathrm{E}[x]/4$. The first check used $p_2=p_3=p_4$, which cannot tell the entries apart; an asymmetric point (0.37, 0.11, 0.30, 0.22) confirmed the reading.
- **Lesson**: A mismatch shows that the expression does not hold as typed under the stated convention, not that its content is wrong. Before reporting an error, try the other readings (row or column orientation, the other state definition), look at whether the wrong value is a recognizable quantity, and confirm at a point where the parameters differ.
- **Promoted**: → knowledge/debugging/FORMULA_VERIFICATION.md § 合わない式を、誤りと報告する前に

### Compare printed values with half a unit of their last digit (2026-12-14)

- **Situation**: The verification chunk compared the values printed in the text with one tolerance, $5\times10^{-4}$, for three and four decimals.
- **Problem**: It passed $p_D=0.8827$, a truncation of 0.88277 (correct rounding 0.8828). The printed $\pi$ at $p=1/20$ also had two entries rounded the wrong way (0.415 and 0.329; the exact values are 0.41448 and 0.32848, so three decimals give 0.414 and 0.328), and with three-decimal entries the printed $p_D$ cannot be reproduced at all (0.8817).
- **Lesson**: Use one tolerance per number of printed decimals (half a unit of the last digit). When the text shows intermediate values and a result, check that the printed intermediates reproduce the printed result, and print enough digits for that.
- **Promoted**: → knowledge/debugging/FORMULA_VERIFICATION.md § 文書に印字した数値の照合 — 許容誤差と丸め

### Do not turn an expected result in a plan into the outline of the text before computing it (2026-12-14)

- **Situation**: The plan for the numerical analysis of the general four-seat model (written 2025-11) contained expected results, "size 3 alone is the worst case (0.75)" and "single guests lower the occupancy", and a draft of the interpretation paragraph built on them.
- **Problem**: Both were wrong once computed. The lowest occupancy is $(5+\sqrt{5})/10 \approx 0.724$, with sizes 2 and 3 only and $p_2 \approx 0.236$; the singles-heavy distribution has the highest occupancy of the four examples, and the single-parameter curve increases from 9/11 to 1. When the plan was rewritten on 2026-12-14, the same expectation was first copied into the outline of the paragraph without a label.
- **Lesson**: Write the interpretation after the table and the figure exist. Before stating that an extreme lies at a corner (one group size only), search the whole set of distributions. An expectation written into a plan is labelled as an expectation.
- **Promoted**: → knowledge/debugging/FORMULA_VERIFICATION.md § 計算する前の見込みを、解釈の文にしない
