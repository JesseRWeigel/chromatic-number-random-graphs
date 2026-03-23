# Phase 2 Research — Concentration of χ(G(n,p)) at and below α = 1/2

## 1. Problem Context

We study concentration of the chromatic number χ(G(n,p)) when p = n^{−α}
with α in the range [0, 1/2]. Two-point concentration holds for α > 1/2
(Alon 1997). The best bound for α ≤ 1/2 is O(√(n/log n)) from general
martingale/entropy methods. The goal is to break this barrier.

## 2. Why the Second Moment Fails at α = 1/2

### The codegree structure

For p = n^{−α}, the codegree of two vertices u,v (number of common neighbors)
has expectation μ = (n−2)p² ≈ n^{1−2α}.

At α = 1/2: μ = Θ(1), and codeg(u,v) ~ Poisson(1).
At α > 1/2: μ → 0, so codegrees vanish w.h.p.
At α < 1/2: μ → ∞, codegrees grow polynomially.

### The exponential blowup

The Alon/HPP approach uses the second moment E[X_k²]/E[X_k]² where X_k counts
independent sets of size k. This ratio equals:

    E[X_k²]/E[X_k]² = sum over overlaps t of binom(k,t) * binom(n-k,k-t)/binom(n,k) * (1-p²)^{t(k-t)}

For α > 1/2, the factor (1-p²)^{t(k-t)} ≈ exp(-p²·t·k) ≈ exp(-n^{1-2α}·t·k).
Since n^{1-2α} → 0, this is manageable.

At α = 1/2, the same factor becomes exp(-Θ(t·k)) = exp(-Θ(t·log n)), and for
the optimal k ≈ 2 log_b n, the total contribution from overlaps t ≥ 1 diverges
as exp(Θ(√n)). This is an EXPONENTIAL failure — not marginal.

**Conclusion**: No refinement of the second-moment approach on independent sets
can work at α = 1/2. The HPP result (two-point concentration up to d = n^{1/2-o(1)})
is essentially tight for this method.

## 3. Why Heckel–Riordan Entropy Fails for α > 0

The HR entropy method bounds concentration width by O(n/I(G)) where I(G) is
related to the mutual information between the graph and its chromatic number.
For constant p, this gives O(√(n/log n)).

For p = n^{−α}: The graph has Θ(n^{2−α}) edges, each contributing less
information because the coloring has fewer constraints in sparser graphs.
A naive application gives width O(n^{1−α/2}/√(log n)), which is WORSE than
the O(√n) Azuma bound for all α > 0.

**Conclusion**: The HR entropy approach cannot be applied naively to the
moderate regime. It would require showing that entropy-per-edge is larger
in the sparse regime (because fewer colors means each edge is more informative).

## 4. The Heckel–Panagiotou–Pasch (HPP) Boundary

HPP (arXiv:2303.07780, 2023) extend two-point concentration of α(G(n,p))
(and hence of χ) to d = np up to n^{1/2−o(1)}. Specifically:

For p such that np = n^{1/2}/ω(n) where ω(n) → ∞ arbitrarily slowly,
χ(G(n,p)) takes at most 2 values w.h.p.

This is the EXACT boundary of the second-moment method applied to
independent sets. Beyond this (d ≥ n^{1/2}), the method breaks down
exponentially (see Section 2).

## 5. Promising Approach: Kim–Vu Polynomial Concentration

### The idea

Kim–Vu (2000, 2004) provide concentration inequalities for polynomials of
independent random variables. The count X_k of independent sets of size k
is a polynomial of degree binom(k,2) in the edge indicators {I_{ij}}.

Their framework gives: if we can bound the "partial derivatives" (sums of
conditional variances at various levels), we get concentration.

### Why this might work at α = 1/2

At p = n^{−1/2}, the independent set count X_k for k ≈ 2√n log n / log(1/(1-p))
is a polynomial of moderate degree. The Kim–Vu bound, if applicable, could give:

    α(G) concentrated on O(n^{1/4+ε}) values

which would break the O(√n) Azuma barrier.

### Transfer to χ

Using Heckel's (2023) greedy-coloring transfer lemma:

    If α(G) ∈ [a, a+s] w.h.p., then χ(G) ∈ [n/(a+s), n/a + lower order]

This gives χ concentrated on roughly s·n/a² ≈ s·χ²/n values. For s = O(n^{1/4+ε}):

    Concentration width of χ ≈ n^{1/4+ε} · n/(4 log²n) / n = O(n^{1/4+ε}/log²n)

which is o(√(n/log n)), breaking the general bound.

### CAUTION

Kim–Vu's application to α(G) requires:
1. Number of edges ≥ cn for large c — satisfied at p = n^{−1/2} (Θ(n^{3/2}) edges)
2. Explicit computation of the "partial derivative" bounds
3. The polynomial degree binom(k,2) must not be too large relative to n

These conditions need careful verification.

## 6. Candidate Theorem Statements

### Statement A (Primary target)

**Theorem.** For p = n^{−1/2}, there exists ε > 0 such that χ(G(n,p)) is
concentrated on O(n^{1/2−ε}) consecutive values w.h.p.

More precisely: on O(n^{1/4+o(1)}) values.

### Statement B (Stronger, if achievable)

**Theorem.** For p = n^{−α} with α ∈ (0, 1/2), χ(G(n,p)) is concentrated on
O(n^{max(0, 1/2−α)+o(1)}) consecutive values w.h.p.

This would interpolate between O(1) at α > 1/2 and O(√n) at α = 0.

### Statement C (Backup — extending HR)

**Theorem.** For p = n^{−α} with 0 < α < 1/2 fixed, χ(G(n,p)) is concentrated
on O(√(n^{1−α}/log n)) consecutive values w.h.p.

This would adapt Heckel–Riordan to the moderate regime. Note this is WORSE
than √n for α < 1, so it would only be interesting if the constant can be
made to improve as α → 1/2.

### Assessment

Statement A is the primary target: break the √n barrier at the critical point
α = 1/2. It is the most concrete and the proof strategy (Kim–Vu + transfer)
is the most developed. Statement B would be ideal but requires understanding
the Kim–Vu bound as a function of α.

## 7. Technical Obstacles

### For the Kim–Vu approach (primary)

1. **Derivative bounds**: Computing the Kim–Vu partial derivative quantities
   E_j(X_k) for the independent set polynomial requires bounding sums of the form
   "expected number of pairs of independent sets sharing j edges in their complement."
   This is a combinatorial calculation that may be tractable.

2. **Degree of the polynomial**: For optimal k ≈ c·√n·log n, the polynomial
   degree is binom(k,2) ≈ k²/2 ≈ cn·log²n. This is Θ(n log²n), which is large.
   Kim–Vu bounds degrade with polynomial degree — need to check that the bound
   is still non-trivial.

3. **Transfer lemma precision**: The chi-alpha transfer needs to be worked out
   carefully for p = n^{−1/2}. The greedy coloring analysis may have different
   constants in this regime.

### For the entropy adaptation (backup)

1. **Entropy-per-edge calculation**: Need to show that the mutual information
   between a single edge and χ(G) is Ω(1/n^{1−α}) rather than O(1/n), which
   would compensate for having fewer edges.

2. **Conditional independence structure**: The HR proof uses properties specific
   to constant p that may not hold in the moderate regime.

### For both approaches

1. **Verification of cited results**: The exact statements of HPP (2023),
   Kim–Vu (2004), and Heckel (2023, transfer) need to be verified against
   the original papers. LLM-generated theorem statements may conflate results.

2. **The gap between polynomial and exponential failure**: At α = 1/2, the
   second moment fails exponentially. But does the independent set count X_k
   still have polynomial concentration in the Kim–Vu sense? This is not
   guaranteed — the exponential failure of the second moment is about the RATIO
   E[X²]/E[X]², while Kim–Vu bounds the VARIANCE directly.

## 8. Proof Strategy Summary

**Primary strategy (3 steps)**:

1. Establish α(G(n, n^{−1/2})) concentrated on O(n^{1/4+ε}) values using
   Kim–Vu polynomial concentration (or a variant).

2. Transfer from α concentration to χ concentration using Heckel's (2023)
   greedy coloring argument, adapted to p = n^{−1/2}.

3. Combine to get χ concentrated on O(n^{1/4+ε}/log²n) values = o(√(n/log n)).

**Backup strategy**: Adapt Heckel–Riordan entropy to intermediate p by showing
increased entropy-per-edge in sparser regime.

## 9. Additional Conventions for Phase 2

| Symbol | Meaning | Proposed Status |
|--------|---------|----------------|
| k = k(n) | Target independent set size | provisional |
| X_k | Number of independent sets of size k | locked |
| codeg(u,v) | Number of common neighbors of u,v in G | locked |
| μ = (n−2)p² | Expected codegree | locked |
| s (or w) | Concentration width of χ | provisional |

## 10. Key References (Phase 2 Critical)

1. **Heckel, Panagiotou, Pasch (2023)** arXiv:2303.07780 — Two-point concentration up to d = n^{1/2−o(1)}. The boundary of the second-moment method.
2. **Heckel, Riordan (2025)** arXiv:2502.01603 — O(√(n/log n)) for constant p via entropy.
3. **Alon (1997)** Combinatorica — Original two-point concentration for α > 1/2.
4. **Kim, Vu (2004)** Combinatorica — Polynomial concentration framework.
5. **Heckel (2023)** arXiv:2306.14593 — Improved √n concentration; chi-alpha transfer lemma.
6. **Mueyesser, Nenadov, Trujic (2024)** arXiv:2410.00421 — Cleaner second-moment framework.
7. **Greenhill, Isaev, McKay (2023)** arXiv:2307.08769 — Switchings method for α(G) concentration.
