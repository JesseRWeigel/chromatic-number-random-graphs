# Theorem Statements for Chromatic Number Concentration of G(n, p)

**Task**: T2.1 — State the Main Theorem and Fallback Variants
**Status**: Draft (revised after Wave 1 findings)
**Date**: 2026-03-23

---

## Notation (Locked)

- G(n, p): Erdos-Renyi random graph on n vertices, edge probability p
- chi(G): chromatic number
- alpha(G): independence number
- X_k: number of independent sets of size k
- d = np: expected degree
- b = 1/(1-p): base for logarithms
- w.h.p.: probability -> 1 as n -> infinity

## Key Asymptotic Parameters at p = n^{-1/2}

| Quantity | Value |
|---|---|
| d = np | n^{1/2} |
| ln b = -ln(1-p) | n^{-1/2}(1 + O(n^{-1/2})) |
| k* (first moment threshold for alpha) | ~ n^{1/2} ln n [CORRECTED: not 2 n^{1/2} ln n] |
| alpha(G) | ~ n^{1/2} ln n (= 2 ln(d)/p, not 2 log_b n) |
| chi(G) | ~ n^{1/2}/ln n (= d/(2 ln d)) |
| mu = (n-2)p^2 (expected codegree) | -> 1 |

**CRITICAL CORRECTION**: The standard formula 2 log_b n = 2 ln n / ln b gives
2 n^{1/2} ln n, which overcounts by ~2x when p -> 0. The correct formula for
p -> 0 with np -> infinity is alpha(G) ~ 2 ln(np)/p (Frieze 1990). At p = n^{-1/2},
this gives alpha ~ n^{1/2} ln n. Verified by direct computation of E[X_k].

---

## Regime Specification

**Primary target**: p = n^{-1/2} (alpha = 1/2 in p = n^{-alpha}).

**Known results at boundaries**:

| Regime | alpha | Known chi concentration | Reference |
|---|---|---|---|
| Dense (constant p) | 0 | O(n^{1/2}/sqrt(ln n)) | Heckel-Riordan 2023 |
| Threshold | 1/2 | O(n^{1/2}/sqrt(ln n)) [best known] | Shamir-Spencer / Alon |
| Sparse | > 1/2 | Two-point concentration | Alon 1997, HPP 2023 |

**Key finding from Wave 1**: At p = n^{-1/2}, alpha(G) is already concentrated
on O(1) values (at most 2 consecutive integers) by Frieze (1990). The question
is about chi(G) concentration, where the alpha-to-chi transfer introduces error.

---

## Theorem Statements

### Main Theorem (Revised Target)

> **Theorem A (Main).** Let p = n^{-1/2}. There exists an absolute constant
> C > 0 such that w.h.p. chi(G(n,p)) is concentrated on an interval of width
> at most C * n^{1/2} / ln^2 n.

**Comparison**: This improves on the Alon (1997) bound of O(n^{1/2}/sqrt(ln n))
by a factor of ln^{3/2}(n).

**Proof strategy**: Transfer from alpha(G) = O(1) concentration to chi(G) via
the greedy coloring bound chi(G) <= (1 + O(1/ln n)) * n/alpha(G). The error
floor delta_0 = O(1/ln n) from greedy coloring gives chi width O(n^{1/2}/ln^2 n).

**Proof status**: [UNVERIFIED]. Requires:
1. [STANDARD] alpha(G) on at most 2 values w.h.p. (Frieze 1990)
2. [NEEDS EXTRACTION] chi(G) <= (1 + C/ln n) * n/alpha(G) w.h.p. — implicit in
   Luczak (1991), needs careful extraction at p = n^{-1/2}
3. [ROUTINE] Transfer arithmetic (this document, Section "Width Formula")

### Fallback A: Original Ambitious Target (Likely Unachievable via This Route)

> **Theorem B (Ambitious).** Let p = n^{-1/2}. For every epsilon > 0, there
> exists C_epsilon > 0 such that w.h.p. chi(G(n,p)) is concentrated on an
> interval of width at most C_epsilon * n^{1/4+epsilon}.

**Proof status**: [LIKELY UNACHIEVABLE via greedy transfer]. Would require
delta_0 = O(n^{-3/4+epsilon}), far beyond what greedy analysis gives. Would need
either: (a) fractional chromatic number approach (chi - chi_f = O(1)), adapting
Heckel (2019) to p = n^{-1/2}; or (b) fundamentally different method.

### Fallback B: Independence Number (Already Known)

> **Theorem C.** Let p = n^{-1/2}. Then alpha(G(n,p)) takes at most 2
> consecutive integer values w.h.p.

**Proof status**: [KNOWN]. This is Frieze (1990), applicable for p >= C ln^2(n)/n.
Since n^{-1/2} >> ln^2(n)/n for large n, the result applies.

Note: This makes the original plan of "prove alpha concentration via Kim-Vu"
unnecessary for this regime. Kim-Vu was designed for constant p where k = O(ln n);
at p = n^{-1/2}, the second-moment/Frieze approach already gives optimal results.

---

## Width Transformation Formula

If alpha(G) in [a - s, a + s] w.h.p. and chi(G) = (1 + delta) * n/alpha(G)
with |delta| <= delta_0, then chi(G) is in an interval of width:

    W = n*s/a^2 + delta_0 * n/a + lower order

At p = n^{-1/2}, with a ~ n^{1/2} ln n:
- Transfer term: n*s/a^2 = s/ln^2(n)
- Error term: delta_0 * n/a = delta_0 * n^{1/2}/ln n

With s = O(1) (Frieze) and delta_0 = O(1/ln n) (Luczak):
- Transfer term: O(1/ln^2 n) [negligible]
- Error term: O(n^{1/2}/ln^2 n) [dominant]

**Total chi width: O(n^{1/2}/ln^2 n).**

---

## Proof Dependency Tree

```
Theorem A (Main: chi width O(n^{1/2}/ln^2 n))
  |-- Theorem C: alpha on 2 values [KNOWN, Frieze 1990]
  |-- Greedy error: delta_0 = O(1/ln n) [NEEDS EXTRACTION from Luczak 1991]
  `-- Transfer arithmetic [ROUTINE, this document]

Theorem B (Ambitious: chi width O(n^{1/4+epsilon})) -- LIKELY UNACHIEVABLE
  |-- Theorem C [KNOWN]
  |-- chi - chi_f = O(1) [UNKNOWN, would need Heckel-type argument]
  `-- Transfer via chi_f [HARD NEW WORK]
```
