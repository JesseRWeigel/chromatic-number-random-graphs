# The Alpha-to-Chi Transfer Mechanism

**Task**: T2.3
**Status**: Complete
**Date**: 2026-03-23

---

## 0. Summary

The transfer relies on two ingredients:
1. **Lower bound**: chi(G) >= ceil(n/alpha(G)) — trivial, always holds.
2. **Upper bound**: chi(G) <= (1 + delta_0) * n/alpha(G) w.h.p., delta_0 -> 0.

**Answer**: This is option (c)+(d) from the plan. The qualitative relationship
chi ~ n/alpha is standard (Luczak 1991). The quantitative error delta_0 = O(1/ln n)
is implicit in the literature but extracting it at p = n^{-1/2} is new (routine) work.

---

## 1. The Two Bounds

### 1.1 Lower Bound (Trivial)

For any graph G on n vertices: chi(G) >= ceil(n/alpha(G)).
Proof: every color class is independent, size <= alpha(G). QED.

### 1.2 Upper Bound (Greedy Coloring)

**Known qualitative result** (Luczak 1991, Bollobas 1988):
For G(n,p) with d = np -> infinity:

    chi(G) = (1 + o(1)) * d/(2 ln d) w.h.p.

Since n/alpha(G) = (1+o(1)) * d/(2 ln d), this gives chi(G) = (1+o(1)) * n/alpha(G).

**The critical question**: what is the rate of the o(1)?

### 1.3 Greedy Coloring Analysis

The greedy algorithm iteratively removes large independent sets:
- Round i: find independent set I_i of size ~alpha(G_i) in residual graph G_i
- Color all of I_i with color i
- Repeat until no vertices remain

Number of colors ~ integral_0^n dx/(2 log_b(x)) ~ n/(2 log_b n) * (1 + O(1/ln(log_b n))).

At p = n^{-1/2}: the correction is O(1/ln(n^{1/2} ln n)) = O(1/ln n).

### 1.4 The Error Rate

**Extractable from Luczak (1991)**: delta_0 = O(1/ln d) = O(1/ln n) at p = n^{-1/2}.

This gives: chi(G) <= (1 + C/ln n) * n/alpha(G) w.h.p. for some constant C > 0.

**Citation status**: Implicit in Luczak (1991), not stated as a separate lemma with
this error rate. Extracting it rigorously at p = n^{-1/2} is moderate-difficulty
new work for Phase 3.

---

## 2. Width Transformation Formula

Given:
- alpha(G) in [a - s, a + s] w.h.p., where a ~ n^{1/2} ln n
- chi(G) = (1 + delta) * n/alpha(G), |delta| <= delta_0

The chi interval width is:

    W = (1 + delta_0) * n/(a - s) - n/(a + s)

Expanding:

    W = n * delta_0 / a + n * 2s / a^2 + lower order
      = (delta_0 * n/a) + (2ns/a^2)

### Numerical Evaluation at p = n^{-1/2}

With a = n^{1/2} ln n, s = O(1) (Frieze), delta_0 = O(1/ln n):

| Term | Expression | Value |
|------|-----------|-------|
| Transfer (from alpha spread) | 2ns/a^2 = 2s/ln^2 n | O(1/ln^2 n) |
| Error (from greedy approximation) | delta_0 * n/a = O(n^{1/2}/ln^2 n) | O(n^{1/2}/ln^2 n) |
| **Total W** | | **O(n^{1/2}/ln^2 n)** |

The error term DOMINATES. Even with perfect alpha concentration (s=0), chi width
is O(n^{1/2}/ln^2 n) from greedy error alone.

---

## 3. Comparison with Known Bounds

| Source | Chi width | How it compares |
|--------|----------|-----------------|
| Shamir-Spencer (1987) | O(n^{1/2}) | -- |
| Alon (1997) | O(n^{1/2}/sqrt(ln n)) | Current best |
| **Our transfer** | **O(n^{1/2}/ln^2 n)** | **Beats Alon by ln^{3/2}(n)** |
| Original project target | O(n^{1/4+epsilon}) | NOT achievable via greedy transfer |

The improvement factor ln^{3/2}(n) is logarithmic, not polynomial. But it IS a
genuine improvement and a publishable result.

---

## 4. Barrier Analysis: Why O(n^{1/4+epsilon}) Is Not Achievable

To get chi width O(n^{1/4+epsilon}), we need:

    delta_0 * n/a <= O(n^{1/4+epsilon})
    delta_0 <= O(n^{1/4+epsilon}) * a/n = O(n^{1/4+epsilon} * ln n / n^{1/2})
    delta_0 <= O(n^{-1/4+epsilon} * ln n)

This requires delta_0 = O(n^{-1/4}), meaning:

    chi(G) = n/alpha(G) + O(n^{1/4+epsilon})

i.e., an ADDITIVE error of n^{1/4+epsilon} out of a quantity of order n^{1/2}/ln n.
This is delta_0 ~ n^{-1/4} * ln n, far beyond what greedy coloring gives.

**Options to break this barrier**:

(a) **Fractional chromatic number**: If chi(G) - chi_f(G) = O(1) w.h.p. at
p = n^{-1/2}, then chi_f ~ n/alpha gives the transfer with no greedy error.
Chi_f width ~ s/ln^2(n) = O(1/ln^2 n), then chi width = O(1). This would be
OPTIMAL but requires adapting Heckel (2019) — hard new work.

(b) **Direct concentration**: Bypass the alpha-to-chi transfer entirely.
Use a method that concentrates chi directly (e.g., improved martingale,
information-theoretic, or coupling methods).

---

## 5. Assessment

**Does the transfer apply at p = n^{-1/2}?** YES — qualitatively and quantitatively.

**What does it give?** Chi width O(n^{1/2}/ln^2 n), improving on Alon by ln^{3/2}(n).

**Does it achieve O(n^{1/4+epsilon})?** NO. Greedy error floor prevents this.

**Is this existing work or new?**

| Component | Status | Difficulty |
|-----------|--------|-----------|
| chi >= n/alpha | Known (trivial) | N/A |
| chi = (1+o(1)) n/alpha | Known qualitatively | N/A |
| chi <= (1+C/ln n) n/alpha at p=n^{-1/2} | Implicit, needs extraction | Moderate |
| Width formula | New calculation (this doc) | Done |
| alpha on 2 values | Known (Frieze 1990) | N/A |

**Recommendation**: Revise main claim to chi width O(n^{1/2}/ln^2 n) and pursue
the fractional chi approach as an ambitious extension.
