# Phase 2 Report: Problem Specification

**Date**: 2026-03-23
**Project**: Chromatic Number of G(n,p)
**Phase**: 2 — Problem Specification
**Status**: Complete

---

## 1. Summary

Phase 2 has produced a complete problem specification for proving improved
concentration of chi(G(n,p)) at p = n^{-1/2}. The original proof strategy
(Kim-Vu -> alpha concentration -> chi transfer) was found to be fundamentally
flawed, leading to a significant revision:

**Original target**: chi width O(n^{1/4+epsilon}) via Kim-Vu polynomial concentration.
**Revised target**: chi width O(n^{1/2}/ln^2 n) via Frieze alpha + greedy transfer.

The revised target improves on Alon (1997) by a factor of ln^{3/2}(n).

---

## 2. Main Theorem

> **Theorem.** For G ~ G(n,p) with p = n^{-1/2}, there exists a constant C > 0
> such that w.h.p. chi(G) is concentrated on an interval of width at most
> C * n^{1/2} / ln^2(n).

**Proof strategy** (4 steps):
1. alpha(G) in {k*, k*+1} w.h.p. [KNOWN: Frieze 1990]
2. chi(G) >= n/alpha(G) [KNOWN: trivial]
3. chi(G) <= (1+C/ln n)*n/alpha(G) w.h.p. [**NEW: key contribution**]
4. Transfer arithmetic [ROUTINE]

---

## 3. Feasibility Verdict

### **(b) Main theorem uncertain but achievable with moderate effort.**

**Justification**:

- Steps 1, 2, 4 are either known or routine. No risk.
- Step 3 is the sole piece of new mathematics. It requires:
  * GL-1: Pseudo-randomness inheritance of residual graphs (MEDIUM-HARD)
  * GL-2: Error accumulation bound across greedy rounds (MEDIUM)
- Both glue lemmas are plausible with known techniques (second moment,
  Janson inequality, standard pseudo-randomness arguments).
- No fundamentally new ideas are required — the work is careful adaptation
  of existing methods (Luczak 1991, Bollobas 1988) to p = n^{-1/2}.
- A fallback exists: even delta_0 = O(1/sqrt(ln n)) gives chi width
  O(n^{1/2}/ln^{3/2} n), still improving on Alon.

**Confidence**: 70% that the full O(n^{1/2}/ln^2 n) is achievable.
90% that SOME improvement over Alon is achievable via this approach.

---

## 4. Key Discoveries in Phase 2

### Discovery 1: Kim-Vu is inapplicable at p = n^{-1/2}

The polynomial X_k has degree D = C(k*,2) ~ 2n ln^2 n, which grows almost
linearly in n. All polynomial concentration inequalities (Kim-Vu, Talagrand,
McDiarmid) have constants that grow exponentially in D, rendering them vacuous.

**Impact**: The original proof strategy was fundamentally unworkable. Replaced
by the structural approach (Frieze + greedy transfer).

### Discovery 2: Alpha is already optimally concentrated

Frieze (1990) gives alpha(G) on at most 2 consecutive values at p = n^{-1/2}.
This is the strongest possible result. No new alpha concentration work is needed.

**Impact**: The project's challenge is entirely in the chi transfer, not alpha.

### Discovery 3: The greedy error floor

The greedy transfer introduces a multiplicative error delta_0 = O(1/ln n), giving
chi width O(n^{1/2}/ln^2 n). This is independent of alpha concentration and
prevents reaching the originally hoped-for O(n^{1/4+epsilon}).

**Impact**: Main theorem revised to the achievable O(n^{1/2}/ln^2 n).

### Discovery 4: Formula correction

The standard formula 2 log_b n overcounts by ~2x at p = n^{-1/2}. The correct
threshold is k* = 2 ln(np)/p ~ n^{1/2} ln n, not 2n^{1/2} ln n.

**Impact**: All calculations updated. Must be tracked carefully in Phase 3.

---

## 5. Deliverables Produced

| File | Content | Task |
|------|---------|------|
| spec/THEOREM-STATEMENTS.md | Main theorem + 2 fallbacks, fully quantified | T2.1 |
| spec/KIM-VU-SETUP.md | Certificate polynomial, why Kim-Vu fails, X_k-to-alpha | T2.2 |
| spec/GREEDY-TRANSFER.md | Transfer mechanism, width formula, barrier analysis | T2.3 |
| spec/PROOF-BLUEPRINT.md | 4-step proof chain, gap analysis, Phase 3 tasks | T2.4 |
| spec/KIM-VU-BOUNDS.md | E_j computations, alternative tools survey | T2.5 |
| spec/OBSTACLES.md | 8 obstacles cataloged with severity and mitigation | T2.6 |
| spec/PHASE2-REPORT.md | This document | T2.7 |

---

## 6. Recommended Phase 3 Structure

### Wave 1 (independent)
- **T3.1**: Prove GL-1 (pseudo-randomness inheritance)
  * Show residual graphs after independent set removal maintain alpha concentration
  * Difficulty: Medium-Hard. ~60% of the Phase 3 effort.

### Wave 2 (depends on T3.1)
- **T3.2**: Prove GL-2 (greedy error accumulation)
  * Bound total greedy error as (1 + C/ln n) multiplicative
  * Difficulty: Medium. ~25% of effort.

### Wave 3 (depends on T3.2)
- **T3.3**: Assemble complete proof of Step 3
- **T3.4**: Write full proof of Main Theorem
- **T3.5**: Verify constants and edge cases

### Estimated total effort: Medium (Phase 3 is shorter than Phase 1)

---

## 7. Convention Updates for Phase 3

| Convention | Status | Note |
|-----------|--------|------|
| k* = 2 ln(np)/p (not 2 log_b n) | **NEW LOCK** | Correct for p -> 0 |
| delta_0 = O(1/ln n) | provisional | Pending Phase 3 proof |
| GL-1, GL-2 | provisional | Phase 3 glue lemma labels |
| chi_f(G) (fractional chi) | provisional | For future ambitious extension |

---

## 8. Go/No-Go Recommendation

### **GO** for Phase 3.

The revised theorem (chi width O(n^{1/2}/ln^2 n)) is:
- A genuine improvement over the state of the art (Alon 1997)
- Achievable with known techniques, requiring only careful adaptation
- Has a clear fallback (any improvement of delta_0 over O(1) gives SOME result)
- Produces a publishable paper even in its weakest form

The single piece of new mathematics (Step 3: greedy error bound) is well-scoped,
has plausible mitigation strategies, and draws on established methods.

**Recommended next action**: Proceed to Phase 3 planning.
