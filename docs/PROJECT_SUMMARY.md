---
project:
  id: "seat-occupancy"
  name: "Seat Occupancy Optimization"
  status: developing        # planning | developing | released | completed | on-hold
  keywords:
    - R
    - rmarkdown
    - markov-chain
    - mdp
    - bin-packing
    - operations-research
    - theme-park
    - research-paper
  created: "2026-12-13"
  updated: "2026-12-15"
---

# Seat Occupancy Optimization

## Purpose

Establish a mathematical framework (Markov chains, MDP) to predict and maximize the seat occupancy of ride attractions, under the constraint that guests arrive in groups and each group must be seated together in the same row.

## Overview

Research repository (started 2018) for theme park operation planning. Guests arrive in friend groups of random size; groups are seated first-come-first-served, cannot be split across rows, and the next group's size is unknown. The question is how high the occupancy (guests carried / seats dispatched) can be, and which operational strategy achieves it.

- **Main paper** (`occupancy.Rmd`, English): single-row case modelled as a Markov chain — transition matrix $T$ → stationary distribution $\pi$ → dispatch probability $p_D$ → expected occupancy $\mathrm{E}[Ocp]$. Covers the two-seat case in full, the four-seat case (general four-parameter model with closed forms and a numerical analysis, single-parameter model), the single-rider queue, and pre-grouping strategies (Case A/B/C). Pre-grouping result: with four seats and single riders excluded, separating size-2 groups (Case A) is optimal for every distribution over sizes 2-4, because sizes 3 and 4 always ride alone and a size-2 group can only share with another size-2 group; at $p_2=p_3=p_4=1/3$ it gives 0.900 against 0.818 for a single queue.
- **Notes** (`notes/`, Japanese): research plan (`planning.Rmd`), general $n$-seat single row (`markov_nrow.Rmd`), 4-seat × 2-row configuration solved by dynamic programming (`mnr.Rmd` + `R/sim_mnr.R`), and the roadmap (`NEXT_STEPS.md`).

**Current state (2026-12-15)**: the paper is incomplete — the Conclusion is empty and there is no related-work section. The general four-parameter Expected Occupancy section was filled on 2026-12-14 with $\mathrm{E}[Ocp]=\mathrm{E}[x]\,Z/(4\,N_D)$, obtained from the identity and the polynomials of the Dispatch Probability section. The numerical analysis of the general model (Part 1) was added on the same day: a table of four representative distributions, a heat map over $(p_1, p_4)$ (Fig.4), and the curve of the single-parameter model (Fig.5). Two findings: the lowest occupancy is $(5+\sqrt{5})/10 \approx 0.724$, reached when only sizes 2 and 3 arrive with $p_2 \approx 0.236$ (found by a grid search, not proved), not 0.75 for size 3 alone; and a larger share of single guests raises the occupancy of the single queue. The adjustment of the Single-Rider Queue Case was rewritten on 2026-12-15 with the identity: for the arrivals of the single-parameter model with the single guests in the single-rider queue, $\mathrm{E}[Ocp_S]=\min\{1,\,3(3-2p)/(11(1-p))\}$, with full occupancy from $p=2/5$; at $p=1/20$ it gives 0.8325 against 0.8213 for the single queue (the former text had 0.859). The state ordering of the single-parameter and single-rider sections was fixed on 2026-12-14; no known error remains in the formulas, and the one known mismatch is the edge label of Fig.1 (`NEXT_STEPS.md`). The pre-grouping overall occupancy was corrected on 2026-12-13 (vehicle-weighted, via the summed dispatch probability). The automatic verification chunk was added on 2026-12-14. The roadmap is Part 0 (fix foundations; completed on 2026-12-14) → Part 1 (numerical analysis of the general model; completed on 2026-12-14) → Part A (next, after the literature check in `NEXT_STEPS.md`: optimal pre-sorting with $p_1>0$ and general $n$; the former Part 2 question, which of Case A/B/C is optimal where, is settled) → Part B (multi-row as an average-reward MDP) → Part C (robustness, real data, related work). See `notes/NEXT_STEPS.md`.

## Tech Stack

- **Language**: R (4.6), R Markdown rendered to HTML with `rmarkdown` / `knitr`
- **Packages**: `ggplot2` (plots), `DiagrammeR` (state diagrams via GraphViz); `R/sim_mnr.R` uses tibble, dplyr, purrr, readr, modelr
- **Symbolic verification**: SymPy (Python), used ad hoc to derive and check closed-form solutions
- **Automatic verification**: the hidden `verification` chunk at the top of `occupancy.Rmd` (base R) compares the closed forms of the text with a numerical stationary distribution and a simulation of the seating process on every render
- **Output**: `output/*.html` (gitignored, regenerable with `rmarkdown::render("occupancy.Rmd", output_dir = "output")`)

## Design Decisions

- **State = filled seats immediately after a group is seated** (Interpretation A in `CLAUDE.md`): gives $n+1$ states for $n$ seats and an intuitive transition diagram. State 0 is dropped from the four-seat analysis because $\pi_0 = 0$ under continuous arrivals. Until 2026-12-14 the single-parameter and single-rider sections were written under Interpretation B (states 0-3, column orientation); every section now uses A.
- **Row-vector convention**: $\pi = \pi T$; $Z$ denotes the normalizing constant to avoid confusion with the dispatch probability $p_D$.
- **Keep $p_1$ explicit in the general four-seat formulas** (polynomials in $p_1$) rather than eliminating it with the constraint: makes the simplification at $p_1 = 0$ (single-rider queue) visible.
- **General-to-specific structure**: general model first (analytical where tractable, plus numerical analysis), then a simplified single-parameter model for insight, then operational variations.
- **Occupancy via dispatch rate** (adopted 2026-12-13): $\mathrm{E}[Ocp] = \mathrm{E}[x] / (n\, p_D)$, so maximizing occupancy is equivalent to minimizing dispatches per arriving group. For multiple queues, add the queues' dispatch rates; do not average per-queue occupancies by group share. The identity is derived in the paper's Expected Seat Occupancy section from stationarity, $\mathrm{E}[s_{i+1}]=\mathrm{E}[s_i]$, and the pre-grouping section uses it.
- **Tables and figures of the general four-seat model come from one function** (2026-12-14): `four_seat_closed_form()` transcribes the closed forms once, at the top of the `verification` chunk outside `local()`. In the `setup` chunk it would not exist when the verification chunk is run alone, and the check would stop.
- **The single-rider queue is a queue that dispatches no vehicle** (2026-12-15): single riders take only seats that are empty at dispatch and never cause a dispatch, so the vehicles per arriving group are $(1-p_1)$ times the dispatch probability of the main queue, and the identity gives the overall occupancy, capped at 1. The section ties the arrivals to the single-parameter model so that its value can be compared with the single queue for the same guests; the regime above the threshold, where the single-rider queue grows without bound, is declared out of scope.
- **Reinforcement learning / meta-strategies deferred**: the state space is small, so re-estimating the group-size distribution and re-solving is enough to track changes in the environment.

## Notes

- Closed-form results have been wrong before (general $\pi$, pre-grouping weights). Check every analytical formula against the numerical eigenvector solution (and ideally a simulation) before accepting it. Since 2026-12-14 the `verification` chunk of `occupancy.Rmd` does this on every render and stops on a mismatch. It checks its R transcription of each formula, not the LaTeX: when an equation in the text is changed or a closed form is added, change the chunk in the same edit. It runs 404 checks as of 2026-12-15, including a simulation with a single-rider queue. Not covered: the four example distributions themselves (the table is computed from them, so changing one changes the table without stopping the render).
- The single-row model is likely equivalent to Next-Fit online bin packing with discrete item sizes, and pre-sorting by size resembles Harmonic-type algorithms. This comes from memory and has not been confirmed by a literature search.
- The two-row material is not reproducible as-is: `notes/mnr.Rmd` reads `mnr_sim20240417.obj`, which is not in the repository, and sourcing `R/sim_mnr.R` runs the full 0.01 grid.
- `occupancy.Rmd` has CRLF line endings; keep them when rewriting the file (see `LEARNINGS.md`).
- `DiagrammeR` (1.0.12) was installed in the user library on 2026-12-14, and `occupancy.Rmd` renders in full. The two diagrams are drawn in the browser, so a successful render does not show that they appear; on 2026-12-14 they were checked by letting headless Chrome draw them (`--dump-dom`, then a screenshot of the extracted SVG). The verification chunk still runs alone without `DiagrammeR` (command in `CLAUDE.md`, "Verification Chunk").
- Paper text is in English (formal academic style, see `CLAUDE.md`); working notes are in Japanese.

## Project Documentation

- `PROJECT_SUMMARY.md` - Project overview (this file)
- [LEARNINGS.md](./LEARNINGS.md) - Project-specific lessons
- [NEXT_STEPS.md](./NEXT_STEPS.md) - Short open/deferred items
- [NOTATION_GUIDELINES.md](./NOTATION_GUIDELINES.md) - Paper conventions in detail: notation, rigor, transition matrix validation
- [PAPER_STRUCTURE.md](./PAPER_STRUCTURE.md) - Paper conventions in detail: analysis structure, strategy comparison, English style
- `../notes/NEXT_STEPS.md` - Research evaluation and roadmap
- `../CLAUDE.md` - Project instructions; the rules for the paper are under "Paper Conventions"
