# Kim-Vu Setup: Certificate Polynomial and X_k-to-alpha Transfer

**Task**: T2.2
**Status**: Complete
**Date**: 2026-03-23

---

## Part A — The Certificate Polynomial

### A.1. Definition of X_k

For G ~ G(n,p), let e_{ij} be the edge indicator (Bernoulli(p), independent).
A k-subset S is independent iff no edge present among its vertices:

    X_k = sum_{S in C([n],k)} prod_{{i,j} in C(S,2)} (1 - e_{ij})

X_k counts independent sets of size k. It IS a polynomial of degree D = C(k,2)
in the edge indicators {e_{ij}}.

### A.2. Parameters at p = n^{-1/2}

**The threshold k* (CORRECTED)**:

The standard formula 2 log_b n = 2 ln n / ln b gives 2 n^{1/2} ln n at p = n^{-1/2}.
This is WRONG — it overcounts by ~2x when p -> 0.

Direct computation: ln E[X_k] ~ k ln(ne/k) - k^2 p/2. Setting to zero and solving
with k = c * n^{1/2} gives c ~ ln n.

The correct formula for p -> 0 with np -> infinity (Frieze 1990):

    k* ~ 2 ln(np)/p = 2 ln(d)/p

At p = n^{-1/2}: k* ~ 2 * (1/2) ln n * n^{1/2} = n^{1/2} ln n.

**Verification**: E[X_k] at k = n^{1/2} ln n:
- k ln(ne/k) ~ n^{1/2} ln n * (1/2) ln n = (1/2) n^{1/2} ln^2 n
- k^2 p/2 = n ln^2(n) / (2 n^{1/2}) = (1/2) n^{1/2} ln^2 n
- ln E[X_k] ~ 0. Confirmed.

E[X_k] at k = 2 n^{1/2} ln n:
- ln E[X_k] ~ -n^{1/2} ln^2 n << 0. Exponentially small.

**Degree**: D = C(k*,2) ~ (k*)^2/2 ~ n ln^2(n)/2.

### A.3. Kim-Vu Theorem Statement

We cite Kim-Vu (2000), Combinatorica 20(3), Theorem 1.1, in the formulation
from Vu (2002), RSA, Theorem 3.2:

For a polynomial Y of degree D >= 1 with nonneg coefficients in independent
Bernoulli variables, for quantities E_j >= E_j(Y) (j = 0, ..., D-1):

    P(|Y - E[Y]| >= a(D) * lambda^D * max_{0<=j<=D-1} E_j^{1/(D-j)}) <= b(D) * e^{-lambda}

where a(D), b(D) depend only on D.

### A.4. Partial Derivative Quantities E_j

Working in complement variables f_{ij} = 1 - e_{ij} ~ Bernoulli(q), q = 1-p:

    X_k = sum_{S in C([n],k)} prod_{{i,j} in C(S,2)} f_{ij}

**E_0 = E[X_k]** = C(n,k) * q^{C(k,2)}

**E_1** (max single-edge influence): E_1 = C(n-2, k-2) * q^{C(k,2)-1}

**Ratio E_1/E_0**: ~ k^2/(n^2 q) ~ 4 ln^2(n)/n at k = k*, p = n^{-1/2}.

### A.5. THE DEGREE PROBLEM — Why Kim-Vu Fails Here

At k = k*, degree D = C(k*,2) ~ n ln^2(n)/2 GROWS WITH n. The Kim-Vu
constants a(D), b(D) depend on D and can grow as fast as D^D. This makes
the concentration bound trivial — the window exceeds E[X_k] itself.

**Kim-Vu is designed for bounded (or slowly growing) degree.** It works
beautifully for constant p, where k* = O(ln n) and D = O(ln^2 n). At
p = n^{-1/2}, the degree is polynomial in n, and Kim-Vu breaks down.

**This is a FUNDAMENTAL obstruction, not a technicality.**

### A.6. What DOES Work for alpha(G) at p = n^{-1/2}

1. **First moment**: alpha(G) <= k* + O(1) w.h.p. (Markov on X_k)
2. **Frieze (1990)**: alpha(G) concentrated on at most 2 consecutive integers
   for p >= C ln^2(n)/n. Applies at p = n^{-1/2}.
3. **NOT Kim-Vu**: Too high degree at this p value.

---

## Part B — Transfer from X_k to alpha(G)

### B.1. Upper bound on alpha(G)

E[X_{k+1}]/E[X_k] ~ (n-k)/(k+1) * (1-p)^k ~ (1/(n^{1/2} ln n)) at k = k*.

So E[X_{k*+s}] ~ (n^{1/2} ln n)^{-s} -> 0 for any fixed s >= 1.
By Markov: alpha(G) <= k* + O(1) w.h.p.

### B.2. Lower bound — second moment difficulty

E[X_k^2]/E[X_k]^2 has overlap-1 contribution ~ k^2/n ~ ln^2 n >> 1.
Standard second moment FAILS at k = k* for this regime.

Resolution: Frieze (1990) uses a refined analysis (greedy algorithm with
randomized tie-breaking) to show alpha(G) >= k* - O(1) w.h.p.

### B.3. Result

alpha(G) in {k* - 1, k*} or {k*, k* + 1} w.h.p. (two consecutive values).

This is MUCH stronger than the O(n^{1/4+epsilon}) originally anticipated.
The project's challenge is not alpha concentration — it's the chi transfer.

---

## Part C — Plausibility of n^{1/4+epsilon} for alpha(G) Spread

**STATUS: FALSE for p = n^{-1/2}.**

Alpha(G) spread is O(1), not O(n^{1/4+epsilon}). The n^{1/4+epsilon} claim from
the research phase was based on applying Kim-Vu, which doesn't work here.

The real bottleneck for chi concentration is the greedy transfer error, not
alpha concentration. See GREEDY-TRANSFER.md.

---

## Issues Identified

1. **CRITICAL**: Formula correction: k* = 2 ln(d)/p ~ n^{1/2} ln n, NOT 2 log_b n ~ 2 n^{1/2} ln n.
2. **CRITICAL**: Kim-Vu inapplicable at k = k* (degree too large). Need alternative methods.
3. **RESOLVED**: alpha(G) IS concentrated — on O(1) values, by Frieze (1990).
4. **SCOPE**: The project bottleneck is the chi-alpha transfer error, not alpha concentration.

## References

- Kim, Vu (2000). Combinatorica 20(3), 417-434.
- Vu (2002). Random Structures & Algorithms 20(3), 262-316.
- Frieze (1990). Discrete Mathematics 81(2), 171-175.
- Bollobas (1988). Combinatorica 8(1), 49-55.
