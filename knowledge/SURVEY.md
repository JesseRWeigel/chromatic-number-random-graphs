# Survey: Chromatic Number of G(n,p)

## Executive Summary

The chromatic number χ(G(n,p)) of the Erdős–Rényi random graph is one of the central objects in probabilistic combinatorics. For constant p ∈ (0,1), the first-order asymptotic χ ~ n/(2 log_b n) (where b = 1/(1−p)) has been known since Bollobás (1988). The field's major open problem is whether χ concentrates on O(1) consecutive values; the best known bound is O(√(n/log n)) from Heckel–Riordan (2023, Annals of Mathematics).

This survey covers all regimes of p, catalogs proof techniques, and identifies a research target: **extending concentration results below the Alon threshold p = n^{−1/2}**, where two-point concentration is known to break down.

---

## 1. The Fundamental Relationship: χ and α

For any graph G on n vertices:

    n/α(G) ≤ χ(G)

since every color class is an independent set of size ≤ α(G). For G(n,p), greedy coloring gives a matching upper bound to first order. Thus:

    χ(G(n,p)) = (1 + o(1)) · n/α(G(n,p))   w.h.p.

Understanding χ reduces to understanding α.

---

## 2. Results by Regime

### 2.1 Dense Regime: p ∈ (0,1) constant

**First-order asymptotics** (Grimmett–McDiarmid 1975, Bollobás 1988):

    χ(G(n,p)) ~ n/(2 log_b n)   w.h.p.,   b = 1/(1−p).

**Precise bounds on α**:
- Upper (first moment): α ≤ 2 log_b n − 2 log_b log_b n + 2 log_b(e/2) + 1 + o(1)
- Lower (second moment, Bollobás 1988): α ≥ 2 log_b n − 2 log_b log_b n − 2 log_b(e/2) + 1 + o(1)
- Gap: O(1) additive in α → multiplicative (1 + O(log log n / log²n)) in χ

**Concentration timeline**:

| Year | Authors | Width | Method |
|------|---------|-------|--------|
| 1987 | Shamir–Spencer | O(√n) | Vertex-exposure martingale |
| 1997 | Alon–Krivelevich | O(√n / log n) | Chromatic exposure (batch martingale) |
| 2019 | Heckel | ≥ 2 values | Non-concentration (second moment on colorings) |
| 2023 | Heckel–Riordan | O(√(n/log n)) | Entropy / information-theoretic |

**Major open problem**: O(1) concentration conjecture (Bollobás). Gap from √(n/log n) to O(1) is polynomial.

### 2.2 Sparse Regime: p = c/n

For c > 1, χ(G(n,c/n)) is a staircase function of c with sharp thresholds at c_k*.

**Threshold formula** (Coja-Oghlan 2016, rigorous for large k):

    c_k* = 2k ln k − ln k − 1 + o_k(1).

**Small k**: c_3* ∈ [4.03, 5.22] rigorously, ~4.69 predicted (physics). Not determined for k = 3, 4, 5.

**Factor-of-2 gap**: First moment gives c_k* ≤ 2k ln k; naive second moment gives only c ≤ k ln k. The shattering/clustering of the coloring space explains the gap.

**Algorithmic barrier**: Polynomial-time algorithms succeed up to c ≈ k ln k, but colorings exist up to c ≈ 2k ln k.

### 2.3 Moderate Regime: p = n^{−α}, 0 < α < 1

**First-order** (Łuczak 1991): χ ~ d/(2 ln d) where d = np = n^{1−α}.

**Concentration by sub-regime**:

| Range of α | Codegree | Concentration width | Status |
|-----------|----------|-------------------|--------|
| 0 < α < 1/2 | n^{1−2α} → ∞ | O(√(n/log n)) | OPEN |
| α = 1/2 | Θ(1) | Unknown | OPEN (boundary) |
| 1/2 < α < 1 | → 0 | 2 values | RESOLVED (Alon 1997) |

**The α = 1/2 threshold**: Alon's two-point concentration requires codegree → 0, which holds iff α > 1/2. This is the chosen research target.

---

## 3. Proof Techniques

| # | Technique | Best result | Regime | Barrier |
|---|-----------|-------------|--------|---------|
| 1 | First moment on α | χ ≥ n/(2 log_b n)(1+o(1)) | All | Cannot give lower bounds on α |
| 2 | Second moment on α | α ≥ 2 log_b n − O(log log n) | Dense | Overlap barrier; factor-of-2 gap in sparse |
| 3 | Martingale (Azuma) | Width O(√(n/log n)) | All | Lipschitz constant Ω(1) per batch |
| 4 | Entropy (Heckel–Riordan) | Width O(√(n/log n)) | Dense | Doesn't exploit clustering |
| 5 | Cavity/interpolation | c_k* = 2k ln k − ln k − 1 + o_k(1) | Sparse | Only for large k; non-rigorous for small k |
| 6 | Spectral (Hoffman) | χ ≥ √(np/2) | Dense | Weaker by factor √(n/log n) |

---

## 4. Research Target: Concentration Below α = 1/2

### 4.1 Problem Statement

For p = n^{−α} with 0 < α < 1/2: can χ(G(n,p)) be shown to concentrate on fewer than O(√(n/log n)) values? Can two-point concentration be extended below α = 1/2?

### 4.2 Why This Problem

1. **Structural leverage**: The codegree transition at α = 1/2 provides a concrete handle not available in the constant-p case
2. **Multiple approaches**: Hybrid martingale-entropy, codegree structure analysis, adaptation of Heckel–Riordan to moderate regime
3. **Graduated results**: Even partial improvements (e.g., o(√n) for some α < 1/2) would be new and publishable
4. **Connects to the big picture**: Understanding how concentration depends on density illuminates the constant-p conjecture

### 4.3 Concrete Research Questions

**Q1 (Primary)**: For p = n^{−α} with α slightly below 1/2, can the concentration width be improved below O(√(n/log n))?

**Q2**: Is the transition at α = 1/2 sharp (discontinuous jump in concentration behavior) or gradual?

**Q3**: Can Heckel–Riordan's entropy approach be adapted to the moderate regime?

**Q4 (Secondary)**: Can non-concentration lower bounds (à la Heckel 2019) be proved for α < 1/2?

### 4.4 Proof Strategy Ideas

**Approach A: Hybrid martingale.** For α slightly below 1/2, the codegree is n^{1−2α} = n^ε for small ε > 0. Partition the graph into "sparse" and "dense" components based on codegree, apply Alon's argument to the sparse part, and use entropy bounds on the dense part.

**Approach B: Refined chromatic exposure.** Alon–Krivelevich batch vertices in groups of Θ(log n). For α < 1/2, the independence number of a batch depends on the codegree structure. Analyze how the batch's internal structure (affected by non-zero codegree) changes the effective Lipschitz constant.

**Approach C: Perturbation sensitivity.** Study P(χ(G) ≠ χ(G ⊕ e)) for a random edge e. If this probability decays fast enough with n, tensorization gives strong concentration. The codegree controls how "fragile" the chromatic number is to edge perturbations.

---

## 5. Dependency Graph

```
Grimmett–McDiarmid (1975): α ~ 2 log_b n
       │
       ├──→ Bollobás (1988): χ ~ n/(2 log_b n)
       │         │
       │         ├──→ Shamir–Spencer (1987): O(√n) concentration
       │         │         │
       │         │         ├──→ Alon–Krivelevich (1997): O(√n/log n)
       │         │         │         │
       │         │         │         └──→ Heckel–Riordan (2023): O(√(n/log n))
       │         │         │
       │         │         └──→ Alon (1997): two-point for α > 1/2
       │         │                   │
       │         │                   └──→ [THIS PROJECT: α < 1/2?]
       │         │
       │         └──→ Heckel (2019): non-concentration (≥ 2 values)
       │
       └──→ Matula (1987): α two-point concentrated

Achlioptas–Friedgut (1999): sharp threshold for k-colorability
       │
       └──→ Coja-Oghlan (2016): c_k* = 2k ln k − ln k − 1 + o_k(1)
```

---

## 6. Gap Analysis

| What is known | What is NOT known | Impact if resolved |
|--------------|-------------------|-------------------|
| χ ~ n/(2 log_b n) for constant p | O(1) term in α (and hence in χ) | Moderate |
| O(√(n/log n)) concentration for constant p | Whether O(1) concentration holds | Very high |
| Two-point concentration for α > 1/2 | Anything below α = 1/2 | High (our target) |
| c_k* for large k | c_3*, c_4*, c_5* exactly | High |
| Algorithmic threshold ≈ k ln k | Why there's a gap to 2k ln k | Very high (complexity) |
| Clustering/shattering (sparse, physics) | Clustering in dense regime (rigorous) | High |

---

## 7. Annotated Bibliography

### Foundational
1. **Grimmett–McDiarmid (1975)** — "On colouring random graphs." First asymptotic: χ ~ n/(2 log_b n).
2. **Matula (1987)** — Two-point concentration of α(G(n,1/2)).
3. **Bollobás (1988)** — Rigorous proof of χ ~ n/(2 log_b n) via second moment on α.

### Concentration
4. **Shamir–Spencer (1987)** — O(√n) concentration via vertex-exposure martingale.
5. **Alon–Krivelevich (1997)** — O(√n/log n) via chromatic exposure. Also: two-point concentration for p = n^{−α}, α > 1/2.
6. **Heckel (2019)** — Non-concentration: χ(G(n,1/2)) needs ≥ 2 values. Combinatorica.
7. **Heckel–Riordan (2023)** — O(√(n/log n)) via entropy methods. Annals of Mathematics.

### Sparse Regime
8. **Achlioptas–Friedgut (1999/2005)** — Sharp threshold for k-colorability exists.
9. **Coja-Oghlan (2016)** — c_k* = 2k ln k − ln k − 1 + o_k(1) for large k.
10. **Coja-Oghlan–Vilenchik (2013)** — Complementary planted-model results.

### Statistical Physics
11. **Krzakała–Pagnani–Weigt (2004)** — Cavity method predictions for c_k*.
12. **Zdeborová–Krzakała (2007)** — Clustering/condensation phase transitions.

### Surveys and Textbooks
13. **Bollobás (2001)** — *Random Graphs*, 2nd ed. Comprehensive reference.
14. **Frieze–Karoński (2015)** — *Introduction to Random Graphs*. Modern textbook.
15. **Molloy (2012)** — Survey of the freezing threshold for k-coloring.

---

## 8. Phase 1 Completion Summary

**Deliverables produced**:
- `knowledge/foundations.md` — Classical results (1975–1988)
- `knowledge/concentration-timeline.md` — Concentration bounds chronology
- `knowledge/dense-regime.md` — O(1) conjecture deep dive
- `knowledge/sparse-regime.md` — k-colorability thresholds
- `knowledge/moderate-regime.md` — p = n^{−α} regime
- `knowledge/proof-techniques.md` — 6 methods with worked examples
- `knowledge/open-problems.md` — Feasibility assessment and target selection
- `knowledge/SURVEY.md` — This document

**Research target selected**: Concentration of χ(G(n,p)) at and below the α = 1/2 threshold.

**Next phase**: Phase 2 — Problem Specification. Precisely state the theorem(s) to be proved, identify the proof strategy, and characterize the technical obstacles.
