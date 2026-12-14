# Seat Occupancy Optimization - Notation Guidelines

Detailed guidelines for mathematical notation and rigor in `occupancy.Rmd`, with reasons and examples. Moved from `CLAUDE.md` on 2026-12-14 without changes; the rules themselves are listed in `CLAUDE.md` under "Paper Conventions" and stay there.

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
