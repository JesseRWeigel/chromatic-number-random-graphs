# Proof Blueprint: Chromatic Concentration of G(n, n^{-1/2})

**Version**: 2.0 (Revised after Wave 1 findings)
**Date**: 2026-03-23
**Status**: Blueprint — pending Phase 3 execution

---

## 0. Executive Summary

> **Main Theorem.** For G ~ G(n,p) with p = n^{-1/2}, w.h.p. chi(G) is
> concentrated on an interval of width O(n^{1/2} / ln^2 n).

This improves Alon's (1997) bound of O(n^{1/2}/sqrt(ln n)) by a factor of ln^{3/2}(n).

The proof has four steps:

| Step | Content | Status | New Work? |
|------|---------|--------|-----------|
| 1 | alpha(G) in {k*, k*+1} w.h.p. | KNOWN (Frieze 1990) | No |
| 2 | chi(G) >= n/alpha(G) | KNOWN (trivial) | No |
| 3 | chi(G) <= (1 + C/ln n) * n/alpha(G) w.h.p. | NEEDS EXTRACTION | **Yes — key contribution** |
| 4 | Transfer arithmetic | ROUTINE | Bookkeeping only |

---

## 1. Step 1: Independence Number Concentration (KNOWN)

**Claim**: alpha(G(n, n^{-1/2})) in {k*, k*+1} w.h.p.

**Tool**: Frieze (1990), applicable for p >= C ln^2(n)/n.

**Applicability**: n^{-1/2} >= C ln^2(n)/n iff n^{1/2} >= C ln^2(n). Holds for all large n.

**Output**: s = 1 (spread), a = k* ~ 2n^{1/2} ln n (center).

---

## 2. Step 2: Trivial Lower Bound (KNOWN)

**Claim**: chi(G) >= ceil(n/alpha(G)) for any graph G.

**Proof**: Every color class is independent, size <= alpha(G). QED.

**Output**: chi(G) >= n/(k*+1) ~ n^{1/2}/(2 ln n).

---

## 3. Step 3: Greedy Upper Bound with Explicit Error (KEY NEW WORK)

**Claim**: chi(G) <= (1 + C/ln n) * n/alpha(G) w.h.p. for explicit C > 0.

**This is the paper's core contribution.**

### Sub-step 3a: Greedy Algorithm Setup

Iteratively remove maximum independent sets I_0, I_1, ... from residual graphs
G_0 = G, G_1 = G - I_0, etc. Number of colors = number of rounds.

### Sub-step 3b: Pseudo-Randomness Inheritance (Glue Lemma GL-1)

**GL-1 (NEEDS PROOF)**: After removing an independent set of size ~alpha(G_i)
from G_i, the residual graph G_{i+1} satisfies:
(a) Edge density (1+o(1))*p among remaining vertices
(b) alpha(G_{i+1}) = (1+o(1)) * 2 log_{1/q}(n_{i+1})

**Why this is plausible**: |I_i| = O(n^{1/2} ln n) << n, so only a o(1)-fraction
of edges are affected. The removal creates dependencies, but the "disturbed"
vertices are a vanishing fraction.

**Risk**: MEDIUM. The pseudo-randomness claim is widely believed and used
implicitly in the literature, but making it rigorous at p = n^{-1/2} requires care.

### Sub-step 3c: Error Accumulation (Glue Lemma GL-2)

**GL-2 (NEEDS PROOF)**: The greedy algorithm uses at most
(1 + C/ln n) * n/alpha(G) colors.

Argument sketch: In each of ~n^{1/2}/(2 ln n) rounds, the independent set
found has size alpha(G_i) = (1+o(1)) * alpha(G) * (n_i/n)^{...}. The per-round
relative error in n_i/alpha(G_i) vs n/alpha(G) is O(1/n_i), and accumulating
over all rounds gives total multiplicative error 1 + O(1/ln n).

### Sub-step 3d: Extract Constant C

The constant C depends on pseudo-randomness parameters from GL-1. Not critical
for the main theorem (only affects the implicit constant in O(n^{1/2}/ln^2 n)).

---

## 4. Step 4: Transfer Arithmetic (ROUTINE)

From Steps 1-3:
- alpha(G) in {k*, k*+1}, so a = k* ~ 2n^{1/2} ln n, s = 1
- chi(G) in [n/(k*+1), (1+C/ln n) * n/k*]

Width:

    W = (1+C/ln n) * n/k* - n/(k*+1)
      = n/k* * [C/ln n + 1/(k*)] + O(n/k*^3)

Term 1 (greedy error): (C/ln n) * n/k* = C*n^{1/2}/(2 ln^2 n) — **DOMINANT**
Term 2 (alpha spread): n/k*^2 = 1/(4 ln^2 n) — negligible

**Total: W = O(n^{1/2}/ln^2 n). QED.**

---

## 5. Gap Analysis: Interface Compatibility

| Interface | From | To | Compatible? | Glue Needed? |
|-----------|------|-----|-------------|--------------|
| s=1, a=k* | Step 1 | Step 4 | YES | No |
| chi >= n/(k*+1) | Step 2 | Step 4 | YES | No |
| delta_0 = C/ln n | Step 3 | Step 4 | IF Step 3 proved | No |
| Pseudo-randomness of G_i | Step 3a | Step 3b | **OPEN** | **GL-1** |
| Per-round error | Step 3b | Step 3c | **OPEN** | **GL-2** |

---

## 6. Comparison with Alon (1997)

| Feature | Alon (1997) | This proof |
|---------|-------------|------------|
| Method | Vertex-exposure martingale + Azuma | Structural: alpha + greedy transfer |
| chi width | O(n^{1/2}/sqrt(ln n)) | **O(n^{1/2}/ln^2 n)** |
| Improvement | -- | **ln^{3/2}(n) over Alon** |
| Uses alpha concentration? | No | Yes (Frieze 1990) |
| Uses greedy coloring? | No | Yes (new analysis) |
| Limitation | Martingale gives sqrt(n)-type | Bottlenecked by greedy error |

**Why the structural approach wins**: Martingale methods treat chi as a black-box
function. The Lipschitz constant of chi under single-edge changes is 1 (tight),
giving width >= sqrt(n)/correction. Our approach exploits chi ~ n/alpha,
concentrating alpha via Frieze (2-point, far better than martingales) and
analyzing the transfer error structurally.

---

## 7. Phase 3 Work Packages

| Task | Content | Depends On | Difficulty |
|------|---------|------------|-----------|
| T3.1 | Prove GL-1 (pseudo-randomness inheritance) | Literature review | Medium-Hard |
| T3.2 | Prove GL-2 (greedy error accumulation) | T3.1 | Medium |
| T3.3 | Assemble Step 3 | T3.1, T3.2 | Routine |
| T3.4 | Write complete proof of Main Theorem | T3.3 | Routine |
| T3.5 | Verify all constants, check edge cases | T3.4 | Routine |

---

## 8. Fallback

If delta_0 = O(1/ln n) cannot be achieved, even delta_0 = O(1/sqrt(ln n))
gives chi width O(n^{1/2}/ln^{3/2} n), still improving Alon by ln(n).

For the ambitious target O(n^{1/4+epsilon}): would require chi - chi_f = O(1),
adapting Heckel (2019). This is hard new work and not part of the current plan.
