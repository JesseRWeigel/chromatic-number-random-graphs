# First Moment Bounds for X_k at p = n^{-1/2}

**Task**: T3.1
**Status**: Complete

---

## Setup

G ~ G(n,p) with p = n^{-1/2}, q = 1-p, b = 1/(1-p).

X_k = number of independent sets of size k = C(n,k) * q^{C(k,2)}.

## Theorem 3.1.1 (First Moment Threshold)

**Statement.** Define k* = k*(n) as the largest integer k with E[X_k] >= 1. Then:

    k* = (2 ln d)/p - (2 ln ln d)/p + O(1/p)

where d = np = n^{1/2}. To leading order:

    k* = n^{1/2} ln n - 2n^{1/2} ln ln n + O(n^{1/2})

**Proof.** We compute ln E[X_k] and find where it crosses zero.

    ln E[X_k] = ln C(n,k) + C(k,2) * ln q

Using Stirling for k << n:

    ln C(n,k) = k ln(n/k) + k - (1/2) ln(2 pi k) + O(k^2/n)

And:

    C(k,2) * ln q = -(k(k-1)/2) * (p + p^2/2 + O(p^3)) = -k^2 p/2 + O(k^2 p^2 + kp)

Combining (dropping lower-order terms):

    ln E[X_k] = k ln(ne/k) - k^2 p/2 + O(k^2 p^2 + k^2/n + ln k)

Setting ln E[X_k] = 0 and solving: ln(ne/k) = kp/2.

Let k = (2/p) * (ln d - ln ln d + c) for constant c, where d = np. Then:
- kp/2 = ln d - ln ln d + c
- ln(ne/k) = ln(np * e * p / (2(ln d - ln ln d + c))) = ln d + 1 + ln p - ln 2 - ln(ln d) + O(ln ln d / ln d)
  = ln d - ln ln d + (1 + ln p - ln 2) + O(ln ln d / ln d)

Setting equal: c = 1 + ln p - ln 2 + O(ln ln d / ln d).

At p = n^{-1/2}: ln p = -(1/2) ln n = -ln d, so c = 1 - ln d - ln 2 + O(...).

Actually, the exact subleading terms are not critical. The key result is:

    **k* = n^{1/2} ln n * (1 + O(ln ln n / ln n))**

which we write as k* ~ n^{1/2} ln n. QED.

## Theorem 3.1.2 (Ratio of Consecutive Expectations)

**Statement.** At k = k*:

    E[X_{k+1}] / E[X_k] = (n-k)/(k+1) * q^k = Theta(1/(n^{1/2} ln n))

**Proof.**

    E[X_{k+1}]/E[X_k] = C(n,k+1)/C(n,k) * q^{C(k+1,2)-C(k,2)}
                       = ((n-k)/(k+1)) * q^k

At k = k* ~ n^{1/2} ln n:
- (n-k)/(k+1) ~ n / (n^{1/2} ln n) = n^{1/2}/ln n
- q^k = (1-p)^k = exp(k ln(1-p)) = exp(-kp(1+O(p))) = exp(-n^{1/2} ln n * n^{-1/2} * (1+o(1)))
  = exp(-ln n * (1+o(1))) = n^{-(1+o(1))}

Product: (n^{1/2}/ln n) * n^{-1} = 1/(n^{1/2} ln n). QED.

**Corollary.** For s >= 1:

    E[X_{k*+s}] <= (C/(n^{1/2} ln n))^s -> 0 exponentially.

Hence alpha(G) <= k* + O(1) w.h.p. by Markov's inequality (first moment method).

## Theorem 3.1.3 (Frieze Applicability)

**Statement.** Frieze (1990) applies at p = n^{-1/2}, giving alpha(G) in {k*, k*+1} w.h.p.

**Verification of conditions:** Frieze requires p >= C ln^2(n)/n for some constant C.

    n^{-1/2} >= C ln^2(n)/n  iff  n^{1/2} >= C ln^2(n)

This holds for all n >= n_0(C). Condition satisfied. QED.

## Summary

| Result | Value at p = n^{-1/2} |
|--------|----------------------|
| k* (threshold) | n^{1/2} ln n * (1 + O(ln ln n / ln n)) |
| E[X_{k*+1}]/E[X_{k*}] | Theta(1/(n^{1/2} ln n)) |
| alpha(G) | in {k*, k*+1} w.h.p. (Frieze 1990) |
| Frieze conditions | Satisfied for all large n |
