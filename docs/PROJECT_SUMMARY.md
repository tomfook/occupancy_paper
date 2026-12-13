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
  updated: "2026-12-13"
---

# Seat Occupancy Optimization

## Purpose

Establish a mathematical framework (Markov chains, MDP) to predict and maximize the seat occupancy of ride attractions, under the constraint that guests arrive in groups and each group must be seated together in the same row.

## Overview

Research repository (started 2018) for theme park operation planning. Guests arrive in friend groups of random size; groups are seated first-come-first-served, cannot be split across rows, and the next group's size is unknown. The question is how high the occupancy (guests carried / seats dispatched) can be, and which operational strategy achieves it.

- **Main paper** (`occupancy.Rmd`, English): single-row case modelled as a Markov chain — transition matrix $T$ → stationary distribution $\pi$ → dispatch probability $p_D$ → expected occupancy $\mathrm{E}[Ocp]$. Covers the two-seat case in full, the four-seat case (general four-parameter model, single-parameter model), the single-rider queue, and pre-grouping strategies (Case A/B/C).
- **Notes** (`notes/`, Japanese): research plan (`planning.Rmd`), general $n$-seat single row (`markov_nrow.Rmd`), 4-seat × 2-row configuration solved by dynamic programming (`mnr.Rmd` + `R/sim_mnr.R`), and the roadmap (`NEXT_STEPS.md`).

**Current state (2026-12-13)**: the paper is incomplete — the general Expected Occupancy section and the Conclusion are empty, there is no related-work section, and several known errors are still to be fixed (pre-grouping overall occupancy weights, state ordering in the single-parameter and single-rider sections). The roadmap is Part 0 (fix foundations, add automatic verification) → Part 1 (numerical analysis of the general model) → Part 2/A (optimal pre-sorting, general $n$) → Part B (multi-row as an average-reward MDP) → Part C (robustness, real data, related work). See `notes/NEXT_STEPS.md`.

## Tech Stack

- **Language**: R (4.6), R Markdown rendered to HTML with `rmarkdown` / `knitr`
- **Packages**: `ggplot2` (plots), `DiagrammeR` (state diagrams via GraphViz); `R/sim_mnr.R` uses tibble, dplyr, purrr, readr, modelr
- **Symbolic verification**: SymPy (Python), used ad hoc to derive and check closed-form solutions
- **Output**: `output/*.html` (gitignored, regenerable with `rmarkdown::render("occupancy.Rmd", output_dir = "output")`)

## Design Decisions

- **State = filled seats immediately after a group is seated** (Interpretation A in `CLAUDE.md`): gives $n+1$ states for $n$ seats and an intuitive transition diagram. State 0 is dropped from the four-seat analysis because $\pi_0 = 0$ under continuous arrivals.
- **Row-vector convention**: $\pi = \pi T$; $Z$ denotes the normalizing constant to avoid confusion with the dispatch probability $p_D$.
- **Keep $p_1$ explicit in the general four-seat formulas** (polynomials in $p_1$) rather than eliminating it with the constraint: makes the simplification at $p_1 = 0$ (single-rider queue) visible.
- **General-to-specific structure**: general model first (analytical where tractable, plus numerical analysis), then a simplified single-parameter model for insight, then operational variations.
- **Occupancy via dispatch rate** (adopted 2026-12-13): $\mathrm{E}[Ocp] = \mathrm{E}[x] / (n\, p_D)$, so maximizing occupancy is equivalent to minimizing dispatches per arriving group. For multiple queues, add the queues' dispatch rates; do not average per-queue occupancies by group share.
- **Reinforcement learning / meta-strategies deferred**: the state space is small, so re-estimating the group-size distribution and re-solving is enough to track changes in the environment.

## Notes

- Closed-form results have been wrong before (general $\pi$, pre-grouping weights). Check every analytical formula against the numerical eigenvector solution (and ideally a simulation) before accepting it; an automatic verification chunk in `occupancy.Rmd` is planned (Part 0, Step 0.4).
- The single-row model is likely equivalent to Next-Fit online bin packing with discrete item sizes, and pre-sorting by size resembles Harmonic-type algorithms. This comes from memory and has not been confirmed by a literature search.
- The two-row material is not reproducible as-is: `notes/mnr.Rmd` reads `mnr_sim20240417.obj`, which is not in the repository, and sourcing `R/sim_mnr.R` runs the full 0.01 grid.
- Paper text is in English (formal academic style, see `CLAUDE.md`); working notes are in Japanese.

## Project Documentation

- `PROJECT_SUMMARY.md` - Project overview (this file)
- [LEARNINGS.md](./LEARNINGS.md) - Project-specific lessons
- [NEXT_STEPS.md](./NEXT_STEPS.md) - Short open/deferred items
- `../notes/NEXT_STEPS.md` - Research evaluation and roadmap
- `../CLAUDE.md` - Notation, structure, and writing guidelines
