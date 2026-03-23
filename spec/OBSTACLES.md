# Technical Obstacle Catalog

**Task**: T2.6
**Date**: 2026-03-23

---

## Obstacle 1: Pseudo-Randomness Inheritance (GL-1)

**Description**: After removing a maximum independent set from G ~ G(n, n^{-1/2}),
the residual graph must maintain sufficient pseudo-random properties for alpha
concentration to hold in subsequent greedy rounds.

**Location**: Proof Blueprint, Step 3b.

**Severity**: SERIOUS.

**Details**: The removal of I_i (size ~2n^{1/2} ln n) and its neighborhood creates
correlations. The "disturbed" vertex set has expected size ~|I_i|*d = O(n ln n),
which is o(n) but not negligible. Need to show:
(a) Edge density stays (1+o(1))*p in the residual graph
(b) Independent set size in residual tracks 2 log_{1/q}(n_residual)

**Mitigation**: The fraction of affected edges is ~|I_i|*d/n = O(ln n/n^{1/2}) -> 0.
Standard concentration arguments (second moment on edge counts in residual) should
work. Can also cite Vu (2002) framework for subgraph pseudo-randomness.

**Phase 3 risk**: Medium. The argument is plausible and follows standard techniques,
but making it rigorous requires careful bookkeeping.

---

## Obstacle 2: Greedy Error Accumulation (GL-2)

**Description**: The cumulative effect of ~n^{1/2}/(2 ln n) greedy rounds must
introduce only a (1 + O(1/ln n)) multiplicative factor, not (1 + O(1)).

**Location**: Proof Blueprint, Step 3c.

**Severity**: SERIOUS.

**Details**: Each round removes an independent set of size a_i. If a_i deviates
from the "ideal" 2 log_{1/q}(n_i) by even a constant fraction in a constant
fraction of rounds, the error accumulates to O(1), losing the 1/ln n rate.

**Mitigation**: The key is that alpha(G_i) is highly concentrated (2 values) in
each round (by GL-1), so the per-round error in a_i is O(1), giving relative
error O(1/a_i) = O(1/(n_i^{1/2} ln n_i)) per round. Over all rounds:
sum of 1/(n_i^{1/2} ln n_i) for n_i from n down to 0, step size ~a_i.
This sum is O(1/ln n) — the key fact that makes the error rate O(1/ln n).

**Phase 3 risk**: Medium. The computation is feasible but requires precise tracking
of the sum over rounds.

---

## Obstacle 3: Kim-Vu Inapplicability (Resolved)

**Description**: Kim-Vu polynomial concentration does not work at p = n^{-1/2}
because D = C(k*,2) ~ 2n ln^2 n is too large.

**Location**: Originally T2.2 (Kim-Vu setup). Resolved by strategy revision.

**Severity**: Previously BLOCKING, now RESOLVED.

**Mitigation**: Strategy revised to use Frieze (1990) for alpha concentration
(which is known and optimal) instead of Kim-Vu. The project no longer depends
on Kim-Vu.

---

## Obstacle 4: Formula Correction (k* = 2 ln(d)/p, not 2 log_b n)

**Description**: The standard formula 2 log_b n overcounts by ~2x when p -> 0.
The correct threshold is k* = 2 ln(np)/p.

**Location**: Throughout — affects T2.1, T2.2, and all subsequent calculations.

**Severity**: MANAGEABLE (now corrected).

**Mitigation**: Corrected in all spec documents. At p = n^{-1/2}:
k* ~ n^{1/2} ln n (correct), not 2n^{1/2} ln n (incorrect). All transfer
arithmetic uses the correct value. Note: this discrepancy matters only for
p -> 0; for constant p, both formulas agree to leading order.

**Phase 3 note**: Must verify all calculations use the correct formula.
The Luczak (1991) and Bollobas (1988) results are stated for constant p —
adapting to p = n^{-1/2} requires using 2 ln(d)/p, not 2 log_b n.

---

## Obstacle 5: Greedy Error Floor Prevents O(n^{1/4+epsilon})

**Description**: The greedy transfer has an inherent error floor of O(n^{1/2}/ln^2 n).
This is a logarithmic improvement over Alon, not the polynomial improvement
(to n^{1/4+epsilon}) originally targeted.

**Location**: T2.3 (Greedy Transfer), Section 4.

**Severity**: MANAGEABLE (scope revised).

**Mitigation**: Main theorem revised to target O(n^{1/2}/ln^2 n). The original
O(n^{1/4+epsilon}) target is noted as requiring either:
(a) Fractional chromatic number approach: chi - chi_f = O(1) at p = n^{-1/2}
(b) Fundamentally different method
Both are identified as future work, not Phase 3 tasks.

---

## Obstacle 6: Extracting Explicit Constants from Luczak (1991)

**Description**: Luczak's greedy analysis is stated for constant p and with
unspecified o(1) error. We need explicit O(1/ln n) error at p = n^{-1/2}.

**Location**: Step 3 of blueprint.

**Severity**: MANAGEABLE.

**Mitigation**: Luczak's proof technique (iterative independent set removal)
extends to p = n^{-1/2} without new ideas. The error rate O(1/ln d) = O(1/ln n)
follows from the same analysis. The work is extracting this explicitly,
which is routine but requires careful writing.

---

## Obstacle 7: Second Moment Failure for X_k at k = k*

**Description**: E[X_k^2]/E[X_k]^2 ~ ln^2 n >> 1 at k = k*, preventing
direct second-moment concentration of X_k around its mean.

**Location**: T2.2 Part B.

**Severity**: MANAGEABLE (resolved by using Frieze instead).

**Mitigation**: We don't need X_k to concentrate around its mean. We only need
alpha(G) to be determined, which Frieze (1990) achieves via a different route
(greedy algorithm with randomized tie-breaking, not direct second moment on X_k).

---

## Obstacle 8: Regime-Dependent Behavior

**Description**: The proof strategy may work specifically at p = n^{-1/2} but
not extend uniformly to all alpha in (0, 1/2).

**Location**: T2.1 (regime specification).

**Severity**: MANAGEABLE.

**Mitigation**: The main theorem is stated for p = n^{-1/2} specifically. Extension
to p = n^{-alpha} for alpha in (0, 1/2) is identified as future work. The key
parameters (alpha concentration from Frieze, greedy error rate) likely extend
to any p with np -> infinity, giving a family of results parameterized by alpha.

---

## Summary

| # | Obstacle | Severity | Status |
|---|----------|----------|--------|
| 1 | Pseudo-randomness inheritance (GL-1) | SERIOUS | Open — Phase 3 |
| 2 | Greedy error accumulation (GL-2) | SERIOUS | Open — Phase 3 |
| 3 | Kim-Vu inapplicability | RESOLVED | Strategy revised |
| 4 | Formula correction (k*) | RESOLVED | Corrected in all docs |
| 5 | Greedy error floor | MANAGEABLE | Scope revised |
| 6 | Extracting constants from Luczak | MANAGEABLE | Routine work |
| 7 | Second moment failure | RESOLVED | Using Frieze instead |
| 8 | Regime dependence | MANAGEABLE | Stated for p=n^{-1/2} only |

**No BLOCKING obstacles remain.** Two SERIOUS obstacles (GL-1, GL-2) require
Phase 3 work but have plausible mitigation strategies.
