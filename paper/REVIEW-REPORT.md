# Peer Review Report

**Manuscript**: "Improved concentration of the chromatic number of G(n, n^{-1/2})"
**Author**: Jesse Weigel
**Date**: 2026-03-23

---

## Overall Recommendation: **Minor Revision**

The paper presents a clean, well-organized proof of an interesting concentration result that genuinely improves the state of the art for χ(G(n,p)) at p = n^{-1/2}. The structural approach (exploiting χ ≈ n/α rather than Lipschitz methods) is the right idea, and the execution is largely correct. A small number of issues — one bibliographic error, a few places where more detail would strengthen the argument — should be addressed before submission.

---

## Review 1: Rigor

**Rating**: 8/10 — Sound, with minor gaps

### Strengths
- The four-step proof architecture is clean and modular.
- The exposure lemma (Lemma 3.1) is given a self-contained proof with all three parts carefully justified.
- The transfer arithmetic in §5 is explicit and easy to verify.
- The union bound over rounds (Theorem 3.5, final paragraph) is correctly argued: T = O(n^{1/2}/ln n) rounds, failure prob ≤ n_i^{-2} per round, sum is o(1).

### Issues

**R1. Greedy IS concentration (Theorem 3.5(b))** — The claim that |I_i| = (2 ln(n_i p)/p)(1 + O(1/ln(n_i p))) with failure probability ≤ n_i^{-2} is attributed to the "standard greedy analysis [GM75]." However, Grimmett–McDiarmid (1975) gives the expected size of the greedy IS and its asymptotic behavior, but does not directly provide the failure probability bound n_i^{-2} at this precision. A brief sketch of the concentration argument (e.g., via a Doob martingale on the sequential process, or a direct application of the Azuma–Hoeffding inequality to the sequential greedy construction) would strengthen this step. **Priority: Medium.**

**R2. Greedy vs. maximum IS distinction** — The proof of Theorem 4.1 uses greedy independent sets (not maximum), but the upper bound compares T to n/α(G), where α is the maximum IS size. The gap between greedy IS size and α(G) is a key part of the argument (it's the source of the O(1/ln n) error), but this gap is implicitly handled. Making the distinction more explicit — "the greedy IS has size ~α(G)(1 - O(1/ln n)) because..." — would clarify the logic. **Priority: Low.**

**R3. Tail coloring bound** — The bound χ(G_i) ≤ n_i p/(2 ln(n_i p)) + O(1) for the tail (line 492) is standard but should be attributed or briefly justified. This is the Bollobás 1988 result applied to the sparse residual, but the reader may wonder whether it applies directly when n_i p = O(ln² n_i). **Priority: Low.**

### Verdict
No logical errors found. The proof is correct at a level appropriate for a research paper. The gaps are in exposition, not in logic.

---

## Review 2: Clarity

**Rating**: 9/10 — Excellent organization and exposition

### Strengths
- The proof overview (§1.2) with four labeled steps is a model of clarity.
- The summary table (Table 1) immediately contextualizes the result.
- Remarks 4.1 (error structure) and 4.2 (constant breakdown) anticipate natural reader questions.
- Notation is defined before first use; macros enforce consistency.
- The Discussion section is thoughtful and honest about limitations.

### Issues

**C1. Author footnote** — "GPD architecture" is undefined and will confuse readers unfamiliar with AI research tooling. Consider replacing with a more descriptive phrase or removing. **Priority: Low.**

**C2. "Why the structural approach wins" (§1.2)** — This paragraph is excellent but would benefit from one sentence acknowledging that the structural approach is limited to regimes where α concentrates sharply (i.e., sparse p), whereas martingale methods work for all p. This is discussed in §6.3 but a forward reference here would set expectations. **Priority: Low.**

**C3. MSC codes** — 60C05 is listed as secondary, but the standard classification for random graphs is 05C80 (primary, correctly listed) and 60C05 is for combinatorial probability. Consider adding 05C15 (graph coloring) which is listed but confirming it is appropriate. **Priority: Very low.**

### Verdict
The paper reads well. A knowledgeable reader will follow the argument without difficulty.

---

## Review 3: Significance

**Rating**: 7/10 — Meaningful contribution to an active area

### Assessment
- The improvement factor of ln^{3/2}(n) over Alon–Krivelevich (1997) is genuine and nontrivial.
- The result targets the critical boundary p = n^{-1/2}, where two-point concentration of χ breaks down — a natural and well-motivated regime.
- The structural approach (bypassing the Lipschitz barrier by exploiting χ ≈ n/α) is a conceptual contribution beyond the specific bound.
- The paper honestly identifies the bottleneck (the O(1/ln n) greedy error) and poses concrete open problems.

### Limitations
- The result is specific to p = n^{-1/2} (and a neighborhood around it). For constant p, the Heckel–Riordan results are stronger.
- The improvement, while real, does not change the qualitative picture — we still don't know if χ concentrates on O(1) values at this density.
- The techniques (Frieze + greedy) are individually known; the novelty is in the combination and the error tracking.

### Target venue assessment
Appropriate for **Random Structures & Algorithms** or **Combinatorica**. The 9-page length is right. An arXiv preprint first is standard practice.

---

## Review 4: Novelty

**Rating**: 7/10 — New combination of known techniques with genuinely new analysis

### What is new
1. **Theorem 4.1 (Greedy upper bound)**: The precise bound χ(G) ≤ (1 + C₀/ln n) · n/α(G) with the O(1/ln n) multiplicative error. While greedy coloring analysis exists, tracking the per-round error through the logarithmic integral to get this precise bound is new.
2. **The structural approach as a framework**: Using α-concentration to get χ-concentration via greedy transfer is a paradigm that could be applied to other graph parameters.

### What is known
- The exposure argument (Bollobás 1988, Łuczak 1991) — correctly attributed.
- Frieze's two-point concentration for α (1990) — correctly attributed.
- The logarithmic integral in random graph context — standard but well-applied here.

### Generalizability
The authors correctly identify (§6.3) that the method extends to p = n^{-α} for α near 1/2, but only improves on Alon–Krivelevich in a neighborhood of α = 1/2. This honest assessment of scope is appreciated.

---

## Review 5: Completeness

**Rating**: 7/10 — Mostly complete, with a few gaps

### Checklist

| Item | Status |
|------|--------|
| All claimed results proved | **YES** |
| Abstract consistent with results | **YES** |
| All notation defined before use | **YES** |
| References complete and accurate | **NO** — see Citation Report |
| Open questions discussed | **YES** — three well-formulated problems |
| Limitations honestly stated | **YES** |
| Proof dependencies traceable | **YES** |

### Issues

**P1. Bibliography errors** — The HeckelRiordan2023 entry has incorrect venue and possibly incorrect title. Six bib entries are uncited. See CITATION-REPORT.md. **Priority: High.**

**P2. The bib entry `Alon1997`** has a misleading key — it refers to a 2013 paper on Cayley graphs, not the Alon–Krivelevich 1997 paper. If this was intended as a second reference for two-point concentration, it should be cited; otherwise remove it. **Priority: Medium.**

**P3. No acknowledgments section.** Even for a solo paper, acknowledging relevant discussions or funding is standard. **Priority: Low.**

**P4. The `\date{\today}` command** will produce a different date on each compilation. Consider hardcoding the submission date. **Priority: Very low.**

---

## Required Changes (prioritized)

### Must fix before submission

1. **[HIGH] Fix HeckelRiordan2023 bib entry.** Correct the journal (likely JLMS, not Annals), title, and bibliographic details. Verify the manuscript text (lines 93–96) accurately describes their result. See CITATION-REPORT.md for suggested correction.

2. **[HIGH] Clean bibliography.** Remove all 6 uncited entries, or cite them appropriately. Uncited entries will be caught by any reviewer.

3. **[MEDIUM] Add brief justification for greedy IS concentration** (Theorem 3.5(b)). One or two sentences sketching why the n_i^{-2} failure probability holds, beyond citing [GM75].

### Should fix

4. **[MEDIUM] Remove or fix `Alon1997` bib entry.** The key is misleading and the entry is uncited.

5. **[LOW] Clarify the greedy-vs-maximum distinction** in the proof of Theorem 4.1. Make explicit that greedy IS size ≈ α(G)(1 - O(1/ln n)).

6. **[LOW] Fix author footnote.** Replace "GPD architecture" with something self-explanatory.

7. **[LOW] Replace `\date{\today}` with a fixed date.**

---

## Suggested Improvements (non-blocking)

- Consider citing Achlioptas–Naor (2005, Annals) for two-point concentration context.
- Add a forward reference from §1.2 to §6.3 about the scope limitation of the structural approach.
- Add an Acknowledgments section.
- In §6.1, briefly mention that Heckel (2019) actually shows non-concentration on *one* value (i.e., at least two values needed), to contrast with the question of whether O(1) values suffice at p = n^{-1/2}.

---

## Final Assessment

| Criterion | Rating |
|-----------|--------|
| Rigor | 8/10 |
| Clarity | 9/10 |
| Significance | 7/10 |
| Novelty | 7/10 |
| Completeness | 7/10 |
| **Overall** | **7.6/10** |

**Paper status**: **Ready for submission after minor revisions** (items 1–4 above).

**Citation verification**: 7/8 cited references verified; 1 flagged (HeckelRiordan2023).

**Review consensus**: The paper makes a genuine contribution to an active area. The structural approach is well-motivated, the proof is correct, and the writing is clear. The main required changes are bibliographic corrections and minor expository improvements. With these addressed, the paper is suitable for submission to Random Structures & Algorithms.
