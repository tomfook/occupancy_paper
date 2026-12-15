# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a research repository focused on mathematical modeling of seat occupancy optimization for theme park ride attractions. The project establishes a general framework to predict and maximize seat occupancy rates using Markov chain models.

**Key research question**: How to maximize seat occupancy when guests arrive in groups of varying sizes and must be seated together in rows with limited capacity?

## Repository Structure

```
occupancy/
├── CLAUDE.md              # Project instructions (this file)
├── occupancy.Rmd          # Main research paper
├── R/
│   └── sim_mnr.R          # Simulation functions for multi-row analysis
├── notes/
│   ├── NEXT_STEPS.md      # Development roadmap
│   ├── planning.Rmd       # Research planning document
│   ├── mnr.Rmd            # 4-seat 2-row configuration analysis
│   └── markov_nrow.Rmd    # General n-row Markov chain framework
├── docs/
│   ├── PROJECT_SUMMARY.md # Project overview, design decisions (synced to the kaizen registry)
│   ├── LEARNINGS.md       # Project-specific lessons
│   ├── PAPER_STRUCTURE.md # Paper conventions in detail: structure, strategy comparison, style
│   ├── NOTATION_GUIDELINES.md # Paper conventions in detail: notation, rigor, matrix validation
│   └── NEXT_STEPS.md      # Short open/deferred items (research roadmap: notes/NEXT_STEPS.md)
├── knowledge              # Symlink to the shared kaizen knowledge base (gitignored)
├── output/                # Rendered HTML (gitignored, regenerable)
└── .gitignore
```

- `occupancy.Rmd` - Main research paper: "General Framework for Seat Occupancy Expectation"
  - Establishes Markov chain model for predicting seat occupancy
  - Analyzes simple cases (single row of seats)
  - Includes complete mathematical derivations with examples:
    - Simplest case: 2-seat configuration with analytical solutions and visualization
    - Practical case: 4-seat configuration (Harry Potter attraction)
  - Pre-grouping Case analysis (Case A, B, C):
    - Case A: Separating size-2 groups (optimal for every distribution over sizes 2-4 when single riders are excluded)
    - Case B: Separating size-3 groups
    - Case C: Separating size-4 groups
    - Comparison section with unified evaluation at $p_2=p_3=p_4=1/3$
  - Contains R code for generating diagrams, calculations, and visualizations

- `R/` - R scripts for simulation and computation
- `notes/` - Supporting analyses, planning documents, and development roadmap
- `output/` - Rendered HTML files (gitignored, regenerable from Rmd sources)

## Working with R Markdown

### Rendering Documents

To render an R Markdown file to HTML:
```r
# In R or RStudio
rmarkdown::render("occupancy.Rmd", output_dir = "output")
```

Or using command line with knitr:
```bash
Rscript -e "rmarkdown::render('occupancy.Rmd', output_dir='output')"
```

### Verification Chunk

`occupancy.Rmd` starts with a hidden chunk named `verification`. It transcribes the closed-form expressions of the text into R and compares them with (a) the stationary distribution solved numerically from the definition of $T_{jk}$ and (b) a simulation of the seating process. A mismatch stops the rendering and names the expression; a successful run prints `Verification passed: N checks` to the console.

- The chunk checks its R transcription, not the LaTeX. **When an equation in the text is changed or a closed form is added, change or add its transcription in the chunk in the same edit**
- **Compute tables and figures of the general four-seat model from `four_seat_closed_form()`**, which is defined at the top of the chunk outside `local()` (so that later chunks can call it) and checked inside it. Do not transcribe $Z$ or $N_D$ again for a table or a figure, and add a check for every value quoted in the text
- To run only this chunk (no figures, no `DiagrammeR` needed):
  ```bash
  Rscript -e 'library(knitr); opts_hooks$set(eval = function(o) { o$eval <- o$label == "verification"; o }); invisible(knit("occupancy.Rmd", output = tempfile(fileext = ".md"), quiet = TRUE))'
  ```

### Key R Dependencies

The documents use:
- `knitr` - For document rendering and R code chunk execution
- `DiagrammeR` - For creating Markov chain state diagrams (using GraphViz)
- `ggplot2` - For creating data visualizations and analytical plots

### Visualization Guidelines

When creating visualizations in R Markdown:
- **Prefer ggplot2** for data-driven plots (line plots, scatter plots, statistical visualizations)
- Use DiagrammeR for structural diagrams (state diagrams, flowcharts)
- ggplot2 provides consistent styling, better customization, and publication-quality graphics

## Mathematical Framework

The research models seat occupancy as a **Markov chain** where:

- **States (σ)**: Patterns of filled seats in a vehicle
- **Transitions**: Determined by arrival group sizes (probability distribution p_k)
- **Actions**: Grouper's decision on which row to assign and whether to dispatch vehicle
- **Objective**: Maximize expected seat occupancy rate

### Key Assumptions
- Stationary environment: Group size probabilities are time-independent
- First-come-first-served: Guests must be seated in arrival order
- Group integrity: Friend groups must sit together in the same row
- No foresight: Cannot predict next group's size

### Analysis Approach
1. Define transition matrix T from seat count and group size distribution
2. Calculate stationary state (eigenvector with eigenvalue 1)
3. Compute expected occupancy from stationary probabilities

## Paper Conventions

Rules for writing and revising `occupancy.Rmd`. Each line is the rule itself; the reasons, examples and templates are in the two files named under each heading. Read the file before writing a new section of the paper.

### Structure

> Details: [docs/PAPER_STRUCTURE.md](./docs/PAPER_STRUCTURE.md)

- **General to specific**: present the general model first (analytical solution where tractable, then numerical analysis), then a simplified model with an explicit motivation, then operational variations. Four-seat case: general $(p_1, p_2, p_3, p_4)$ → numerical analysis → single-parameter model $(p)$ → single-rider queue and pre-grouping
- **Derive all three components** in each model: $\pi$, then $p_D$, then $\mathrm{E}[Ocp]$
- **Same subsection structure in every case**: "Stationary Distribution" (derive $\pi$ from $T$), then "Expected Occupancy" (derive $\mathrm{E}[Ocp]$ from $p_D$ with the identity $\mathrm{E}[Ocp] = \mathrm{E}[x]/(n \, p_D)$). Derive $p_D$ in a subsection "Dispatch Probability" between the two when its derivation is long (general four-seat model), otherwise inside "Expected Occupancy"
- **Strategies that are compared use an identical structure** and one reference distribution ($p_2=p_3=p_4=1/3$); the results are presented together in a dedicated Comparison section, not inside the individual cases
- **State excluded factors explicitly** (e.g., single riders), justify the exclusion, and cross-reference the section that analyzes them

### Multiple Queue Models
When analyzing systems with separate queues (e.g., size-2 queue + size-3,4 queue):
- **Analyze each queue independently** first
- **Calculate the dispatch probability** $p_D^{(q)}$ and partial occupancy $\mathrm{E}[Ocp_{subset}]$ for each queue $q$
- **Compute overall occupancy from the summed dispatch rates**, where $w_q$ is the share of arriving groups that enter queue $q$ and $\mathrm{E}[x]$ is the mean group size over all queues:
  $$\mathrm{E}[Ocp_{total}] = \frac{\mathrm{E}[x]}{n \sum_{q} w_q \, p_D^{(q)}}$$
- **A queue that dispatches no vehicle** (the single-rider queue) enters the same formula with $p_D^{(q)} = 0$. Its guests count in $\mathrm{E}[x]$ only while all of them find an empty seat, so cap the result at 1 and state the threshold in the text
- **Do not average per-queue occupancies by group share**: occupancy is guests carried divided by seats dispatched, so queues must be weighted by vehicles dispatched, not by groups arriving
- **Clearly distinguish** between partial and overall metrics in notation

### Notation and Rigor

> Details: [docs/NOTATION_GUIDELINES.md](./docs/NOTATION_GUIDELINES.md)

- **Symbols for states**: $\Sigma$ is the state space, $\sigma \in \Sigma$ a general state, $s_i \in \Sigma$ the realization at time $i$. Define every variable before use (including $n$) and do not switch symbols for the same concept
- **Row vectors** for probability distributions: $\pi = (\pi_0, \pi_1, \ldots, \pi_n)$ and $\pi = \pi T$; write inner products as $\pi v$ or make the transpose explicit
- **Fixed commands and names**: `\mathrm{E}[...]` for expectation, $p_D$ for the dispatch probability, $Z$ for a normalizing constant (not $D$ or $N$), `\begin{pmatrix}...\end{pmatrix}` for matrices
- **Bold only to separate a vector from a scalar of the same letter**: `\mathbf{p}^{(i)}` next to $p_k$; $\pi$ stays regular
- **Indicator function**: write `\mathbb{1}_{[\cdot]}`; `\mathbf{1}` is reserved for the all-ones vector. Before using a symbol that is new to a section, search `occupancy.Rmd` for how that symbol is already used
- **Interpretation A**: a state is the number of filled seats immediately after a group has been seated ($n$ seats → $n+1$ states). State the interpretation and the observation timing explicitly wherever a state space is defined
- **A state with zero stationary probability may be excluded** once this is verified, with the exclusion and its justification written in the text; the four-seat analysis uses $\Sigma = \{1,2,3,4\}$ because $\pi_0=0$
- **Stationary distribution**: state that it exists, mention the conditions briefly, cite a standard textbook (e.g., Norris, 1997), and omit the proof
- **Precision**: a conditional probability $P[s_{i+1}=k|s_i=j]$ does not include $P[s_i=j]$; sum over all paths that lead to the same state; prefer indicator functions and explicit summations to case-by-case definitions
- **Assumptions**: state each one with its justification, and distinguish "out of scope" from "impossible by definition" ($p_k = 0$ for $k > n$ is a consequence of groups not being split)
- **Before accepting a transition matrix $T$**: every row sums to 1, all entries are non-negative, the dimension equals the number of states, the row/column order matches the stated state space, and each transition has been traced, including dispatch (the new state is the newly arrived group)

### Writing

> Details: [docs/NOTATION_GUIDELINES.md](./docs/NOTATION_GUIDELINES.md) (equations in text), [docs/PAPER_STRUCTURE.md](./docs/PAPER_STRUCTURE.md) (English style)

- **Formal academic English**, present tense for the model and results. Active voice with "we" for author actions, passive for general processes, active for actors in the model
- **Fixed terms**: "expected occupancy", "dispatch probability" ($p_D$), "stationary state" or "stationary distribution", "arrival probabilities" or "group size probabilities"
- **Introduce each equation with a connecting phrase** ("i.e.", ":", "where") and write quantifiers explicitly ("for all $i$")
- **Explain the steps** after a multi-step derivation, and note omitted zero terms (e.g., "since $\pi_0=0$")
- **Explain why before introducing** a parameter, a simplifying assumption or an adjustment; present the modeling strategy upfront, not as an afterthought

## Research Context

This work was developed for theme park operation planning to optimize attraction throughput. The framework is general enough to apply to any ride attraction with rectangular seat configurations.

## Reference Documentation

### Project Information
- **[docs/PROJECT_SUMMARY.md](./docs/PROJECT_SUMMARY.md)** — Project overview, purpose, and tech stack
- **[docs/LEARNINGS.md](./docs/LEARNINGS.md)** — Project-specific lessons (failures, constraints, pitfalls)
- **[docs/PAPER_STRUCTURE.md](./docs/PAPER_STRUCTURE.md)** — Paper conventions in detail: analysis structure, strategy comparison, English style
- **[docs/NOTATION_GUIDELINES.md](./docs/NOTATION_GUIDELINES.md)** — Paper conventions in detail: notation, rigor, transition matrix validation

### Knowledge Base
- **[knowledge/meta/INDEX.md](./knowledge/meta/INDEX.md)** — Find documents by what you want to do

### Kaizen-CLI Workflow
- `/kaizen-suggest-next` — Get suggestions for next steps
- `/kaizen-reflect-learning` — Record learnings to knowledge files
- `/kaizen-update-docs` — Update project documents (including PROJECT_SUMMARY sync)
