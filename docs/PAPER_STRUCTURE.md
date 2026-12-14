# Seat Occupancy Optimization - Paper Structure and Style

Detailed guidelines for the structure of `occupancy.Rmd`, the comparison of strategies and the English style, with reasons and examples. Moved from `CLAUDE.md` on 2026-12-14; the rules themselves are listed in `CLAUDE.md` under "Paper Conventions" and stay there.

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
- **Dispatch Probability** (only when the derivation of $p_D$ is long, as in the general four-seat model): Derive $p_D$ from $\pi$
- **Expected Occupancy**: Derive expected occupancy $\mathrm{E}[Ocp]$ from $p_D$ with the identity $\mathrm{E}[Ocp] = \mathrm{E}[x]/(n \, p_D)$; when there is no separate Dispatch Probability subsection, derive $p_D$ here as well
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

The rule and the formula for the overall occupancy of separate queues are kept in one place: `CLAUDE.md`, "Multiple Queue Models".

### Explicit Exclusions
- **State excluded factors explicitly** (e.g., "single riders are handled separately")
- **Explain why exclusion is justified** (e.g., "provides pure comparison of strategies")
- **Add notes in comparison section** reminding readers of exclusions
- **Cross-reference** to sections where excluded factors are analyzed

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
