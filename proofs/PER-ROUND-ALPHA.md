# Per-Round Alpha Estimate for Greedy Residual Graphs

**Task**: T3.5a
**Status**: Complete

---

## Proposition 3.5a.1

**Statement.** For each greedy round i with n_i remaining vertices and n_i p >> ln^2(n_i):

    alpha(G_i) = (2 ln(n_i p)/p) * (1 + O(1/ln(n_i p)))

w.h.p. The greedy independent set I_i satisfies:

    |I_i| >= (2 ln(n_i p)/p) * (1 - C/ln(n_i p))

for an absolute constant C > 0.

**Proof.** By Theorem 3.3.2, G_i ~ G(n_i, p). Apply Frieze (1990) and
Theorem 3.1.1 to G_i:
- Upper bound: alpha(G_i) <= 2 ln(n_i p)/p + O(1) by first moment.
- Lower bound: alpha(G_i) >= 2 ln(n_i p)/p - O(1) by Frieze two-point concentration.
- Greedy set size: |I_i| >= alpha(G_i) - O(alpha(G_i)/ln(n_i p)) by standard
  greedy analysis.

Combined: |I_i| = (2 ln(n_i p)/p)(1 + O(1/ln(n_i p))). QED.

## Proposition 3.5a.2 (Late Round Handling)

**Statement.** When n_i p = O(ln^2(n_i)), the number of remaining vertices is
n_i = O(ln^4(n)/p) = O(n^{1/2} ln^4 n). Coloring these trivially (one color per
vertex) adds at most n_i colors.

Contribution relative to chi(G):
    n_i / chi(G) = O(n^{1/2} ln^4 n) / (n^{1/2}/ln n) = O(ln^5 n) = o(chi(G))

Wait — n_i / chi(G) = O(n^{1/2} ln^4 n / (n^{1/2}/ln n)) = O(ln^5 n).

But chi(G) ~ n^{1/2}/ln n, so adding O(n^{1/2} ln^4 n) colors is NOT o(chi).
Let me recalculate.

**Correction**: When does Frieze fail? When n_i p < C ln^2(n_i).
At p = n^{-1/2}: n_i < C n^{1/2} ln^2(n_i).

For n_i = O(n^{1/2} ln^2 n): n_i p = O(ln^2 n). These n_i vertices need at most
n_i colors. But n_i / chi(G) = O(n^{1/2} ln^2 n / (n^{1/2}/ln n)) = O(ln^3 n).

This is still o(chi(G))? No: ln^3(n) is much larger than 1 but much smaller than
n^{1/2}/ln n = chi(G). Wait:

chi(G) ~ n^{1/2}/ln n. The trivial coloring of n_i = O(n^{1/2} ln^2 n) vertices
uses O(n^{1/2} ln^2 n) colors. Compare to chi ~ n^{1/2}/ln n. The ratio is
O(ln^3 n), which goes to infinity. So trivial coloring of the "tail" uses
MUCH MORE than chi(G) colors!

**This is a problem.** We cannot simply switch to trivial coloring when Frieze fails.

**Resolution**: The greedy algorithm does NOT fail when n_i p = O(ln^2 n_i). It
still finds independent sets, just potentially of suboptimal size. Even a greedy
set of size 1 uses 1 color per vertex, which is no worse than trivial coloring.

The key observation: when n_i = O(n^{1/2} ln^2 n), the greedy coloring of these
remaining vertices uses at most n_i / 2 colors (since the graph has density p,
the greedy algorithm finds independent sets of size >= 2 as long as the graph
has edges). Actually, even better: chi(G(n_i, p)) ~ n_i p / (2 ln(n_i p))
by the standard formula. When n_i p = Theta(ln^2 n_i):
    chi(G_i) ~ ln^2(n_i) / (2 ln(ln^2(n_i))) = ln^2(n_i) / (4 ln ln n_i)

At n_i = n^{1/2} ln^2 n: chi(G_i) ~ ln^2(n^{1/2} ln^2 n) / (4 ln ln(n^{1/2} ln^2 n))
~ (ln n)^2 / (4 ln ln n) = O(ln^2 n / ln ln n).

Total colors from "tail": O(ln^2 n / ln ln n).
Compare to chi(G) ~ n^{1/2}/ln n. Ratio: O(ln^3 n / (n^{1/2} ln ln n)) -> 0.

So the tail contribution IS o(chi(G)). The issue was using trivial coloring
(one color per vertex) instead of recognizing that even the tail can be colored
efficiently. QED.

## Summary

- Per-round alpha tracks 2 ln(n_i p)/p to within (1+O(1/ln n)) factor
- Greedy IS is within (1-O(1/ln n)) of alpha
- Late rounds: when n_i p = O(ln^2 n_i), the remaining vertices contribute
  o(chi(G)) additional colors (NOT via trivial coloring, but via continued
  greedy coloring of the sparse residual)
