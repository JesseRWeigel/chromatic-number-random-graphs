# Open Problems Assessment: χ(G(n,p))

## Evaluation Framework

Each problem is rated on:
- **Significance** (1–5): Impact on the field if solved
- **Feasibility** (1–5): Likelihood of meaningful progress with known tools + one new idea
- **Score** = Significance × Feasibility (max 25)

---

## Problem 1: O(1) Concentration of χ(G(n,p)) for Constant p

**Statement.** For fixed p ∈ (0,1), does there exist a deterministic k(n) such that χ(G(n,p)) ∈ {k(n), k(n)+1} w.h.p.?

**Current state.** Best upper bound on concentration width: O(√(n/log n)) (Heckel–Riordan 2023). Lower bound: ≥ 2 values needed (Heckel 2019). Gap is polynomial in n.

**What has been tried and failed.**
- Martingale methods (Shamir–Spencer, Alon–Krivelevich): plateau at O(√(n/log n)) due to Lipschitz barrier
- Entropy methods (Heckel–Riordan): achieve O(√(n/log n)) but don't exploit clustering structure
- Talagrand's inequality: doesn't beat the martingale barrier for χ

**What might work.** (a) Incorporating clustering structure of the coloring space into the entropy analysis; (b) coupling/perturbation arguments showing χ is insensitive to single-edge changes; (c) connecting to the Potts model free energy concentration.

**Significance: 5.** Resolving the Bollobás conjecture would be a landmark result.
**Feasibility: 1.** Every approach tried has hit fundamental barriers. A breakthrough here would likely require a paradigm shift.
**Score: 5.**

---

## Problem 2: Exact 3-Colorability Threshold c_3*

**Statement.** Determine c_3* such that G(n, c/n) is 3-colorable w.h.p. iff c < c_3*.

**Current state.** Rigorous bounds: c_3* ∈ [4.03, 5.22]. Physics prediction: c_3* ≈ 4.69. For large k, c_k* = 2k ln k − ln k − 1 + o_k(1) is known (Coja-Oghlan 2016), but this gives no information for k = 3.

**What has been tried and failed.**
- Large-k asymptotic methods: don't apply to fixed small k
- Computational approaches: can narrow the interval but cannot give exact value
- Direct second moment: fails by the factor-of-2 gap (naive second moment gives c ≤ k ln k ≈ 3.3, below the true threshold)

**What might work.** (a) Computer-assisted proof tightening bounds iteratively; (b) new interpolation schemes specialized to k = 3; (c) connecting the k = 3 problem to other exactly-solved models in statistical physics.

**Significance: 4.** Would be a notable result but narrower in scope than Problem 1.
**Feasibility: 2.** The gap between rigorous bounds and the physics prediction is still wide, and no method is close to closing it.
**Score: 8.**

---

## Problem 3: Tighter Constant in Dense Asymptotics

**Statement.** Determine the O(1) term in α(G(n,p)) = 2 log_b n − 2 log_b log_b n + O(1), or equivalently, determine χ(G(n,p)) to within o(n/log²n).

**Current state.** The first moment gives α ≤ 2 log_b n − 2 log_b log_b n + 2 log_b(e/2) + 1 + o(1). The second moment gives α ≥ 2 log_b n − 2 log_b log_b n − 2 log_b(e/2) + 1 + o(1). The gap is ~2 units in the additive constant.

**What has been tried and failed.**
- Sharper second moment: the overlap barrier prevents tightening beyond the current gap
- Bollobás truncation: already optimal within the second moment framework
- Conditioning on local structure: partial results but no breakthrough

**What might work.** (a) A refined second moment that conditions on the degree sequence or local neighborhoods; (b) studying the "planted independent set" model to understand the structure of maximum independent sets; (c) information-theoretic bounds on α inspired by the Heckel–Riordan approach.

**Significance: 3.** Would improve a classical result but is more incremental than Problems 1–2.
**Feasibility: 3.** The gap is narrow (O(1) in an additive constant), and there are concrete ideas for closing it. The second moment machinery is well-understood.
**Score: 9.**

---

## Problem 4: Algorithmic Gap for k-Coloring

**Statement.** Prove (or disprove) that no polynomial-time algorithm can k-color G(n, c/n) for c ∈ (k ln k, 2k ln k) w.h.p., even though proper k-colorings exist.

**Current state.** Best algorithms color up to c ≈ k ln k. Existential threshold at c_k* ≈ 2k ln k. Overlap Gap Property (Gamarnik–Sudan 2017) rules out certain local algorithms. No unconditional hardness result.

**What has been tried and failed.**
- Reduction from NP-hard problems: doesn't give average-case hardness
- OGP (Overlap Gap Property): only rules out specific algorithm classes
- Statistical query lower bounds: apply to some settings but not directly here

**What might work.** Proving unconditional hardness would essentially require resolving P ≠ NP type questions for average-case problems.

**Significance: 5.** Would connect random graph theory to computational complexity in a fundamental way.
**Feasibility: 1.** Essentially requires resolving average-case complexity theory open problems.
**Score: 5.**

---

## Problem 5: Concentration for p = n^{−α}, 0 < α < 1/2

**Statement.** For p = n^{−α} with 0 < α < 1/2, is χ(G(n,p)) concentrated on O(1) consecutive values? Can two-point concentration be extended below the Alon (1997) threshold of α = 1/2?

**Current state.** Two-point concentration holds for α > 1/2 (Alon 1997). For α < 1/2, best known is O(√(n/log n)) from general martingale methods. The transition at α = 1/2 corresponds to codegree n^{1−2α} crossing from → 0 to → ∞.

**What has been tried and failed.**
- Alon's martingale argument: relies on codegree → 0, which fails at α = 1/2
- Heckel–Riordan entropy: designed for constant p, not obviously applicable to moderate regime
- Direct extension of Alon's method: the neighborhood overlap destroys the Lipschitz improvement

**What might work.** (a) A hybrid approach: use Alon's martingale for the "sparse part" of the graph and entropy methods for the "dense part"; (b) study the transition at α = 1/2 — even characterizing whether the concentration width is continuous or discontinuous at this threshold would be new; (c) prove lower bounds on concentration width for specific α < 1/2, analogous to Heckel's non-concentration result.

**Significance: 3.** Important for completing the picture across regimes, but less central than the constant-p case.
**Feasibility: 4.** The α = 1/2 boundary is a natural target for new ideas. The codegree transition provides structural leverage not available in the constant-p case. Even partial results (e.g., O(n^{1/4}) concentration for some α < 1/2) would be publishable.
**Score: 12.**

---

## Problem 6 (Bonus): Closing the o_k(1) in c_k*

**Statement.** For the k-colorability threshold c_k* = 2k ln k − ln k − 1 + o_k(1), determine the next term (the constant or slowly-varying correction for finite k).

**Current state.** The o_k(1) error term is not characterized. For specific large k, computational methods could estimate it.

**Significance: 2.** Incremental improvement to a known asymptotic.
**Feasibility: 3.** Could be approachable via refined cavity method calculations.
**Score: 6.**

---

## Reality Check: Failed Approaches Summary

| Problem | Failed approach | Why it failed |
|---------|----------------|---------------|
| O(1) concentration | Martingale | Lipschitz barrier: Ω(√(n/log n)) |
| O(1) concentration | Entropy | Doesn't exploit clustering; budget too generous |
| Exact c_3* | Naive second moment | Factor-of-2 gap from cross-cluster pairs |
| Exact c_3* | Large-k methods | Asymptotic in k; gives nothing for k = 3 |
| Dense asymptotics | Sharper second moment | Overlap barrier is intrinsic to the method |
| Algorithmic gap | NP reductions | Only gives worst-case hardness |
| α < 1/2 concentration | Alon's martingale | Requires codegree → 0, fails at α ≤ 1/2 |

---

## Ranked Recommendation

| Rank | Problem | Score | Rationale |
|------|---------|-------|-----------|
| **1** | **Concentration for α < 1/2** | **12** | Best balance of significance and feasibility. The α = 1/2 threshold is a natural structural boundary with concrete leverage (codegree transition). Even partial results are publishable. Compatible with deep-theory profile. |
| 2 | Tighter constant in dense asymptotics | 9 | Well-defined, approachable with refined second moment. More incremental but achievable. |
| 3 | Exact c_3* | 8 | High significance but low feasibility without fundamentally new tools. |
| 4 | O(1) concentration (constant p) | 5 | The holy grail, but likely out of reach without a paradigm shift. |
| 4 | Algorithmic gap | 5 | Fundamental barriers from complexity theory. |
| 6 | Closing o_k(1) in c_k* | 6 | Too incremental for a deep-theory project. |

### Primary Recommendation: Problem 5 — Concentration at the α = 1/2 Threshold

**Why this problem?**

1. **Structural leverage.** The codegree transition at α = 1/2 (from n^{1−2α} → ∞ to → 0) provides a concrete structural handle. This is not available in the constant-p case, where everything is "uniformly dense."

2. **Multiple attack vectors.** Hybrid martingale-entropy methods, direct analysis of the codegree structure, and adaptation of Heckel–Riordan ideas to the moderate regime are all plausible approaches.

3. **Graduated results.** Even without proving two-point concentration for all α < 1/2, one could:
   - Prove concentration on o(√n) values for some α ∈ (0, 1/2) (improving the general bound)
   - Characterize the transition at α = 1/2 (sharp vs. gradual)
   - Prove a non-concentration lower bound for α < 1/2 (analogous to Heckel 2019)

4. **Connects to the big picture.** Progress on Problem 5 would shed light on Problem 1 (O(1) concentration for constant p) by revealing how the concentration mechanism depends on graph density.

### Secondary Recommendation: Problem 3 — Tighter Constant in Dense Asymptotics

A natural fallback if Problem 5 proves intractable. The refined second moment approach is well-understood, and there are concrete ideas (conditioning on degree sequence, planted models) that could close the O(1) gap.
