# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a research repository focused on mathematical modeling of seat occupancy optimization for theme park ride attractions. The project establishes a general framework to predict and maximize seat occupancy rates using Markov chain models.

**Key research question**: How to maximize seat occupancy when guests arrive in groups of varying sizes and must be seated together in rows with limited capacity?

## Repository Structure

```
occupancy_paper/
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

## Analysis Structure and Progression

When analyzing occupancy models with multiple parameters, follow a general-to-specific progression to maximize both practical utility and mathematical insight.

### General-to-Specific Flow

**Recommended structure for parametric analysis**:
1. **Start with general model**: Analyze the problem with the full parameter set first
2. **Provide numerical analysis**: Calculate results for representative distributions
3. **Then introduce simplified models**: For analytical insight and closed-form solutions
4. **Motivate the simplification**: Explain why and what insight it provides

**Rationale**: This progression demonstrates the framework's generality before specializing, allows practical predictions for arbitrary distributions, and makes the transition to simplified models logically motivated rather than arbitrary.

### Numerical vs. Analytical Analysis

**Numerical analysis** (for general parameter spaces):
- Use representative distributions to explore behavior across the parameter space
- Calculate occupancy for practical scenarios (e.g., uniform, singles-heavy, pairs-heavy)
- Visualize parameter sensitivity with heat maps or contour plots
- Provide practical decision-making tools for operations planning

**Analytical analysis** (for mathematical insight):
- Introduce simplified parameterizations when general formulas are intractable
- Explicitly motivate the simplification (e.g., "To gain deeper analytical insight into the trade-off between single guests and multi-person groups...")
- Derive closed-form expressions for stationary state and expected occupancy
- Explain what insight the simplified model provides that numerical analysis cannot

### Example: Four-Seat Case Structure

The analysis should follow this progression:

1. **Transition matrix** (general, in terms of $p_1, p_2, p_3, p_4$)
   - Present the transition matrix for all four parameters
   - Validate matrix properties (row sums, dimensions)

2. **General four-parameter model**:

   a. **Analytical solution** (if tractable):
      - Derive stationary distribution $\pi$ in terms of parameters
      - Derive dispatch probability $p_D$ from $\pi$
      - Derive expected occupancy $\mathrm{E}[Ocp]$ from $\pi$ and $p_D$
      - **All three components should be derived** to provide complete analytical framework
      - Document the complexity of expressions as motivation for simplified models

   b. **Numerical analysis** (for practical insights):
      - Numerical solutions for representative distributions (e.g., uniform, singles-heavy, large groups)
      - Parameter sensitivity analysis (e.g., heat map of $(p_1, p_4)$ space)
      - Visualization of occupancy behavior across parameter space
      - Table comparing expected occupancy for different distributions

3. **Simplified single-parameter model** (for analytical insight):
   - **Motivation section**: "While these numerical results provide practical insights for specific distributions, exact analytical formulas in terms of all four parameters are cumbersome. To gain deeper analytical insight, we introduce a simplified parameterization..."
   - Define simplification (e.g., $p_1=p$, $p_2=p_3=p_4=(1-p)/3$)
   - Explain what this captures (e.g., "trade-off between single guests and multi-person groups")
   - Derive closed-form solutions
   - Visualize occupancy vs. simplified parameter

4. **Operational variations** (single-rider queue, pre-grouping)
   - Apply framework to operational strategies
   - Compare with baseline (single queue case)

### Consistency with Simpler Cases

**Maintain structural consistency across case studies**:
- **Two-seat case**: general $(p_1, p_2)$ → analytical solution → visualization
- **Four-seat case**: general $(p_1, p_2, p_3, p_4)$ → numerical analysis → simplified $(p)$ model → operational variations

**Maintain subsection structure consistency within each case**:
- **Stationary Distribution** (or **Stationary State**): Derive $\pi$ from transition matrix
- **Expected Occupancy**: Derive dispatch probability $p_D$ and expected occupancy $\mathrm{E}[Ocp]$ from $\pi$
- Follow this structure in both general and simplified models for consistency
- This parallel structure helps readers navigate the analysis and compare results

This consistency helps readers understand the progression and see how complexity is managed as the parameter space grows.

### When to Use Each Approach

**Use numerical analysis when**:
- The parameter space is multidimensional (3+ parameters)
- General closed-form solutions are intractable
- Practical predictions for specific distributions are needed
- Exploring sensitivity to parameter changes

**Use analytical analysis when**:
- Closed-form solutions are obtainable
- Mathematical insight into structure is desired
- Simplified models can capture essential trade-offs
- Results need to be expressed as functions of parameters

**Use both approaches when**:
- The parameter space is complex but simplified models can provide insight
- Numerical results establish practical utility, analytical results provide understanding
- Cross-validation between approaches strengthens confidence in results

## Mathematical Notation and Rigor

When working with mathematical content in this repository, maintain the following standards:

### Variable Definitions
- **Always distinguish between general notation and specific realizations**:
  - $\Sigma$: state space (set of all possible states)
  - $\sigma \in \Sigma$: a general state variable (any element of the state space)
  - $s_i \in \Sigma$: specific realization at time $i$
- **Define all variables before use**, including seemingly obvious ones like $n$ (total seats)
- **Maintain consistency** throughout the document - avoid switching between $s_i$, $a_i$, $\sigma$ for the same concept

### Assumptions and Constraints
- **Explicitly state all assumptions** with clear justification
- **Distinguish between**:
  - "Out of scope" (valid cases not analyzed in current work)
  - "Impossible by definition" (cases that contradict problem constraints)
- **Example**: In single-row analysis, $p_k = 0$ for $k > n$ is not a modeling choice but a consequence of the constraint that groups cannot be split

### General vs. Simplified Cases
- **Start with general framework** (arbitrary state space $\Sigma$, multiple rows)
- **Then explicitly describe simplification** for specific cases (e.g., single-row → state becomes a natural number)
- **Explain what allows simplification** (e.g., "FIFO seating in single row means state = number of filled seats")

### Mathematical Precision
- Use proper conditional probability notation: $P[s_{i+1}=k|s_i=j]$ should not include $P[s_i=j]$ in the definition
- When multiple transition paths lead to same state, use summation over all paths
- Prefer rigorous formulations (e.g., indicator functions, explicit summations) over ambiguous case-by-case definitions

**LaTeX Notation Consistency**:
- **Use consistent LaTeX commands** throughout the document:
  - Expectation operator: Always use `\mathrm{E}[...]` with braces (not `\mathrm E[...]`)
  - Variables: Maintain consistent naming (e.g., always use $p_D$ for dispatch probability, not $D$)
  - Normalizing constants: Use $Z$ (not $D$ or $N$) to avoid confusion with dispatch probability $p_D$ or natural numbers $\mathbb{N}$
  - Matrix notation: Use `\begin{pmatrix}...\end{pmatrix}` consistently
- **Check for typos in mathematical symbols** during revision

### Vector and Scalar Notation
- **Use bold face to distinguish vectors from scalars only when the same letter is used for both types**:
  - Use `\mathbf{p}^{(i)}` (bold vector) when $p_k$ (scalar) already exists in the document
  - Use $\pi$ (regular) for stationary distribution since it is always a vector in context
  - Use $\pi_j$ (regular) for scalar elements of vector $\pi$
- **Rationale**: Bold face should serve a practical purpose (avoiding confusion), not be applied mechanically to all vectors
- **Example**: In this repository, `\mathbf{1}` is used for the all-ones vector, but $\pi$ remains regular since there's no scalar $\pi$ to confuse it with
- **Indicator function**: write `\mathbb{1}_{[\cdot]}` (as in the transition-matrix definition); `\mathbf{1}` is reserved for the all-ones vector. Before using a symbol that is new to a section, search `occupancy.Rmd` for how that symbol is already used

**Vector Orientation Consistency**:
- **Use row vector notation consistently** for probability distributions throughout the document
- For stationary distribution: $\pi = (\pi_0, \pi_1, \ldots, \pi_n)$ (row vector)
- Markov chain equation: $\pi = \pi T$ (row vector × matrix)
- When computing inner products: use $\pi v$ (row × column) or make transpose explicit with $\pi^T$
- **Rationale**: Row vector notation is standard in Markov chain literature and maintains consistency across all calculations

### State Definition in Markov Chain Models
- **Carefully define observation timing** when specifying state space.
- Two valid interpretations exist:
  - **Interpretation A (adopted in this repository)**: State represents the number of filled seats immediately after a group has been seated
    - State space: $\{0, 1, \ldots, n\}$ (n+1 states)
    - State $n$ (full occupancy) is included
    - n seats → n+1 states → (n+1)×(n+1) transition matrix
  - **Interpretation B**: State represents the number of filled seats when the next group arrives
    - State space: $\{0, 1, \ldots, n-1\}$ (n states)
    - State $n$ is excluded (vehicle is immediately dispatched)
    - n seats → n states → n×n matrix
- **Both interpretations are mathematically valid** and yield the same expected occupancy rate.
- **This repository uses Interpretation A** for its intuitive state transition visualization.
- **Always explicitly state** which interpretation you are using and the observation timing.

### Excluding States with Zero Stationary Probability

When the stationary probability of a state is known to be zero, that state can be excluded from the state space for practical analysis:

- **Example**: In continuous arrival scenarios, state 0 (empty vehicle) has $\pi_0=0$
- **Justification**: Verified in simpler cases (e.g., two-seat case shows $\pi_0=0$)
- **Benefit**: Simplifies analysis by reducing state space dimension
- **When to apply**: After verifying in a simpler case or through theoretical argument
- **Important**: Explicitly document the exclusion and provide justification

**Example documentation pattern**:
> "In the two-seat case analyzed earlier, we observed that the stationary probability of state 0 (completely empty vehicle) was $\pi_0=0$. This reflects the reality that under continuous guest arrivals in the stationary regime, we never observe a completely empty vehicle waiting for the next group. Therefore, for the four-seat analysis, we exclude state 0 and define the state space as $\Sigma = \{1, 2, 3, 4\}$."

This practical refinement complements Interpretation A while maintaining mathematical rigor.

### Stationary Distribution in Markov Chains
- **Explicitly state that stationary distribution exists** under appropriate conditions
- **Mention conditions briefly** (e.g., "finite state space and typical arrival distributions ensure irreducibility and aperiodicity")
- **Omit formal proofs** but provide reference to standard textbooks (e.g., Norris, 1997)
- **Justification**: Existence of stationary distribution is a mathematical prerequisite, not an empirical assumption

### Integrating Equations with Text
- **Use connecting phrases** when introducing equations:
  - "i.e." or "that is" for restating in mathematical form
  - ":" (colon) for defining or presenting results
  - "where" for explaining variables after an equation
- **Include quantifiers explicitly**: "for all $i$", "for each $k \in \{1,\ldots,n\}$"
- **Example**:
  - ❌ "The probability is independent of time $P[x_i=k]=p_k$."
  - ✅ "The probability is independent of time, i.e., $P[x_i=k]=p_k$ for all $i$."

### Explaining Calculation Steps
- **Add explanatory text after multi-step derivations** to clarify non-obvious substitutions
- **Simplify expressions by omitting zero terms** but add brief notes (e.g., "since $\pi_0=0$")
- **Example**:
  ```latex
  \begin{eqnarray}
  \mathrm{E}[Ocp] &=& ... \\
  &=& ... \\
  &=& ...
  \end{eqnarray}
  $$
  Simplifying by substituting $p_2=1-p_1$ and the expression for $p_D$ from above.
  ```

### Introducing Parameters and Adjustments
- **Always explain why** when introducing new parameters or simplifying assumptions:
  - What does the parameter represent?
  - Why is this parameterization useful?
  - What special cases does it capture?
- **Before applying adjustments or corrections**, explain:
  - What effect is being adjusted for?
  - Why was it excluded from the base model?
  - How does the adjustment formula work?

**Logical Flow for Model Extensions**:
- **Explain the modeling strategy upfront** before introducing parameter changes
- **Example**: For single-rider queue analysis:
  1. First explain the purpose and mechanism of the system
  2. Then explain why certain parameters are set (e.g., $p_1=0$)
  3. Perform the analysis
  4. Complete the model logically (e.g., accounting for single riders filling empty seats)
- **Avoid presenting adjustments as afterthoughts**; frame them as logical completions of the model

## Analyzing Multiple Strategies (Pre-grouping Cases)

When comparing multiple operational strategies (e.g., different queue configurations):

### Structural Consistency
- **Use identical structure** for all cases being compared:
  1. Strategy description
  2. Trivial case analysis (single group size)
  3. Mixed queue analysis with parameterization
  4. State space definition
  5. Transition matrix
  6. Stationary state
  7. Dispatch probability
  8. Expected occupancy formulas (partial and overall)
  9. Unified numerical example

### Unified Evaluation
- **Choose a reference distribution** for numerical comparison (e.g., $p_2=p_3=p_4=1/3$)
- **Apply the same distribution** to all strategies
- **Present results together** in a dedicated Comparison section
- Avoid embedding comparisons within individual case analyses

### Multiple Queue Models
When analyzing systems with separate queues (e.g., size-2 queue + size-3,4 queue):
- **Analyze each queue independently** first
- **Calculate the dispatch probability** $p_D^{(q)}$ and partial occupancy $\mathrm{E}[Ocp_{subset}]$ for each queue $q$
- **Compute overall occupancy from the summed dispatch rates**, where $w_q$ is the share of arriving groups that enter queue $q$ and $\mathrm{E}[x]$ is the mean group size over all queues:
  $$\mathrm{E}[Ocp_{total}] = \frac{\mathrm{E}[x]}{n \sum_{q} w_q \, p_D^{(q)}}$$
- **Do not average per-queue occupancies by group share**: occupancy is guests carried divided by seats dispatched, so queues must be weighted by vehicles dispatched, not by groups arriving
- **Clearly distinguish** between partial and overall metrics in notation

### Explicit Exclusions
- **State excluded factors explicitly** (e.g., "single riders are handled separately")
- **Explain why exclusion is justified** (e.g., "provides pure comparison of strategies")
- **Add notes in comparison section** reminding readers of exclusions
- **Cross-reference** to sections where excluded factors are analyzed

## Transition Matrix Validation

Before accepting any transition matrix $T$:

### Mathematical Checks
1. **Row sum = 1**: Each row must sum to 1 (probability distribution)
   - For all $i$: $\sum_j T_{ij} = 1$
2. **Non-negative entries**: All elements $T_{ij} \geq 0$
3. **Correct dimensions**: If state space has $m$ elements, $T$ is $m \times m$

### Logical Checks
- **Trace through transitions**: For each state $i$ and each possible arrival group size, verify the destination state
- **Dispatch logic**: Verify that transitions causing dispatch lead to correct new states
- **State order consistency**: Ensure row/column order matches the stated state space order

### Common Errors
- **Forgetting dispatch transitions**: When state $j$ + group size $k$ exceeds capacity
- **Wrong state after dispatch**: Should transition to state representing the newly arrived group
- **Inconsistent state ordering**: Matrix order must match explicitly stated state space order (e.g., $\{2,4\}$ not $\{4,2\}$)

### Example Verification
For state space $\{2, 4\}$ with $p_2=p, p_4=1-p$:
$$
T = \begin{pmatrix}0 & 1 \\ p & 1-p\end{pmatrix}
$$
- Row 1 (state 2): $0 + 1 = 1$ ✓
- Row 2 (state 4): $p + (1-p) = 1$ ✓

## English Writing Style

When writing or revising English text in research documents, maintain the following standards:

### Tone and Formality
- Use **formal academic tone** appropriate for research papers
- Prefer present tense for describing the model and results

### Active vs. Passive Voice
- **Use active voice with "we"** for author actions: "We define...", "We assume...", "We solve..."
- **Use passive voice** for general processes: "the vehicle is dispatched", "the matrix is constructed"
- **Use active voice** for describing actors in the model: "Guests arrive", "Groupers guide..."
- **Mixed usage is appropriate** when each choice serves its purpose

### Terminology Consistency
- **Maintain consistent terminology** for key concepts throughout the document:
  - Use "expected occupancy" (not "expectation of occupancy")
  - Use "arrival probabilities" or "group size probabilities" (more specific than "parameters")
  - Use "dispatch probability" consistently with variable $p_D$
  - Use "stationary state" or "stationary distribution" consistently
- **Create a glossary of key terms** when starting a document to ensure consistency

## Research Context

This work was developed for theme park operation planning to optimize attraction throughput. The framework is general enough to apply to any ride attraction with rectangular seat configurations.

## Reference Documentation

### Project Information
- **[docs/PROJECT_SUMMARY.md](./docs/PROJECT_SUMMARY.md)** — Project overview, purpose, and tech stack
- **[docs/LEARNINGS.md](./docs/LEARNINGS.md)** — Project-specific lessons (failures, constraints, pitfalls)

### Knowledge Base
- **[knowledge/meta/INDEX.md](./knowledge/meta/INDEX.md)** — Find documents by what you want to do

### Kaizen-CLI Workflow
- `/kaizen-suggest-next` — Get suggestions for next steps
- `/kaizen-reflect-learning` — Record learnings to knowledge files
- `/kaizen-update-docs` — Update project documents (including PROJECT_SUMMARY sync)
