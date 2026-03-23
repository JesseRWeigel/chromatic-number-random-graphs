# Main Theorem: Chromatic Number Concentration of G(n, n^{-1/2})

**Phase**: 4 — Main Results
**Status**: Complete
**Date**: 2026-03-23

---

## Theorem (Main Result)

**Statement.** Let G ~ G(n, p) with p = n^{-1/2}. There exists an absolute constant
C > 0 such that w.h.p. there is an integer m = m(n) with:

    P(|chi(G) - m| <= C * n^{1/2} / ln^2 n) -> 1  as n -> infinity.

That is, chi(G(n, n^{-1/2})) is concentrated on an interval of width O(n^{1/2}/ln^2 n).

**Comparison.** This improves the best previously known bound of O(n^{1/2}/sqrt(ln n))
due to Alon (1997) by a factor of ln^{3/2}(n).

---

## Proof

The proof combines four ingredients, three of which are known and one of which is
new (Theorem 3.6.1, proved in Phase 3).

### Step 1: Independence number concentration

By Frieze (1990, Discrete Mathematics 81(2), Theorem 1), for G ~ G(n, n^{-1/2}):

    alpha(G) in {k*, k* + 1}  w.h.p.

where k* = k*(n) is the first-moment threshold satisfying:

    k* = (2 ln(np))/p * (1 + O(ln ln n / ln n)) = n^{1/2} ln n * (1 + o(1))

(See proofs/FIRST-MOMENT.md, Theorems 3.1.1 and 3.1.3 for the threshold computation
and Frieze applicability verification.)

### Step 2: Lower bound on chi

For any graph G on n vertices (deterministic):

    chi(G) >= ceil(n / alpha(G))                                           (1)

Proof: every color class is independent, hence has size <= alpha(G). Partitioning
n vertices into color classes of size <= alpha(G) requires >= n/alpha(G) classes.

### Step 3: Upper bound on chi (Theorem 3.6.1 — new result)

By Theorem 3.6.1 (proofs/GREEDY-UPPER-BOUND.md), for G ~ G(n, n^{-1/2}):

    chi(G) <= (1 + C_0/ln n) * n/alpha(G)  w.h.p.                        (2)

for an absolute constant C_0 > 0. This is proved via iterative greedy independent
set removal, using:
- The exposure argument (Exposure Lemma 3.3.3) to show residual graphs are G(n_i, p)
- Error accumulation bounded via the logarithmic integral asymptotics (Theorem 3.5b.1)

### Step 4: Transfer arithmetic

From Step 1, alpha(G) in {k*, k*+1} w.h.p. Combining with Steps 2 and 3:

**Lower bound** (from (1)):

    chi(G) >= n/(k* + 1)

**Upper bound** (from (2)):

    chi(G) <= (1 + C_0/ln n) * n/k*

**Width of the concentration interval:**

    W = (1 + C_0/ln n) * n/k* - n/(k* + 1)

Computing:

    n/(k*+1) = (n/k*) * k*/(k*+1) = (n/k*) * (1 - 1/(k*+1))
             = (n/k*) * (1 - O(1/k*))

So:

    W = (n/k*) * [(1 + C_0/ln n) - (1 - 1/(k*+1))]
      = (n/k*) * [C_0/ln n + 1/(k*+1)]

Substituting k* ~ n^{1/2} ln n:

**Term 1** (greedy error contribution):

    (n/k*) * C_0/ln n = (n^{1/2}/ln n) * C_0/ln n = C_0 * n^{1/2}/ln^2 n

**Term 2** (alpha spread contribution):

    (n/k*) * 1/(k*+1) = n/k*^2 ~ n/(n ln^2 n) = 1/ln^2 n

**Total:**

    W = C_0 * n^{1/2}/ln^2 n + 1/ln^2 n = (C_0 + o(1)) * n^{1/2}/ln^2 n

Setting C = C_0 + 1 and m = ceil(n/(k*+1)):

    chi(G) in [m, m + C * n^{1/2}/ln^2 n]  w.h.p.

This completes the proof. QED.

---

## Explicit Constants

| Source | Contribution to C | Origin |
|--------|-------------------|--------|
| Greedy-vs-maximum gap | C_1 | Frieze (1990) greedy analysis |
| Integral correction (li asymptotics) | C_2 | Logarithmic integral expansion |
| Discretization error | C_3 | Sum-vs-integral approximation |
| Alpha spread (2-point) | negligible | 1/ln^2 n vs n^{1/2}/ln^2 n |

C = C_1 + C_2 + C_3 + o(1), where each C_i is an absolute constant.

---

## Comparison with Prior Art

| Result | Chi width | Year | Method |
|--------|----------|------|--------|
| Shamir-Spencer | O(n^{1/2}) | 1987 | Vertex-exposure martingale |
| Alon-Krivelevich | O(n^{1/2}/sqrt(ln n)) | 1997 | Chromatic exposure + Azuma |
| Heckel-Riordan | O(n^{1/2}/sqrt(ln n)) | 2023 | Entropy (constant p only) |
| **This result** | **O(n^{1/2}/ln^2 n)** | **2026** | **Structural: Frieze alpha + greedy transfer** |

Improvement over Alon: factor of ln^{3/2}(n).

---

## Remark on the Proof Structure

The key innovation is NOT a new concentration inequality. Rather, it is the observation
that the chi ~ n/alpha relationship, combined with the KNOWN optimal alpha concentration
(Frieze 1990, two-point), gives better chi concentration than any black-box martingale
method — provided the greedy coloring error can be tracked precisely.

The structural approach exploits: chi(G) is not an arbitrary function of the edge
variables. It is approximately n/alpha(G), and alpha(G) concentrates far better than
chi(G) does under martingale methods (2 values vs O(sqrt(n)) width). The greedy
transfer "imports" this superior concentration, losing only an O(1/ln n) multiplicative
factor.

This suggests that further progress on chi concentration should come from improving
the alpha-to-chi transfer (e.g., via fractional chromatic number bounds), not from
better generic concentration inequalities.
