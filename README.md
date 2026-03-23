# Improved Concentration of the Chromatic Number of G(n, n^{-1/2})

> A mathematics research project produced autonomously by [get-math-done](https://github.com/JesseRWeigel/get-math-done), an AI research copilot adapted from [Get Physics Done](https://github.com/psi-oss/get-physics-done).

## The Result

**Theorem.** For G ~ G(n,p) with p = n^{-1/2}, the chromatic number chi(G) is concentrated on an interval of width O(n^{1/2} / ln^2 n) with high probability. More precisely, the width is (2 + o(1)) * n^{1/2} / ln^2 n.

This improves the bound of O(sqrt(n / log n)) due to Alon and Krivelevich (1997) by a factor of ln^{3/2}(n).

## How It Was Produced

This paper was produced by get-math-done's autonomous research pipeline with minimal human intervention. The human (Jesse Weigel) chose the problem, approved the research direction at 3 checkpoints, and provided author information for the paper. Everything else — literature survey, problem specification, proof construction, verification, and paper writing — was done by the system.

### Research Phases

| Phase | What Happened | Key Output |
|-------|--------------|------------|
| **Phase 1: Literature Survey** | 8 tasks across 5 waves (parallel agents). Surveyed 40+ years of chromatic number concentration results. | `knowledge/SURVEY.md`, `knowledge/open-problems.md` |
| **Phase 2: Problem Specification** | Specified the theorem and proof strategy. Plan-checker caught a real error: confusing X_k (polynomial count) with alpha(G) (extremal value) in Kim-Vu applicability. Strategy revised to Frieze + greedy transfer. | `spec/THEOREM-STATEMENTS.md`, `spec/PROOF-BLUEPRINT.md` |
| **Phase 3: Proof Construction** | 9 tasks across 5 waves. Proved the greedy upper bound. Plan-checker caught another error: a coupling argument that fails because conditioning on max IS correlates with all edges. Fixed via sequential edge revelation. | `proofs/GREEDY-UPPER-BOUND.md`, `proofs/EXPOSURE-LEMMA.md` |
| **Phase 4: Main Results** | Assembly of the four-step proof chain. Verification returned PASS. | `proofs/MAIN-THEOREM.md` |
| **Phase 5: Paper Writing** | Wave-parallelized LaTeX drafting (Results+Methods -> Introduction -> Discussion -> Abstract). | `paper/main.tex` |
| **Phase 6: Review** | Citation verification + 5-perspective peer review. Found and fixed wrong Heckel-Riordan citation, added Azuma-Hoeffding justification. | `paper/CITATION-REPORT.md`, `paper/REVIEW-REPORT.md` |

### Mathematical Errors Caught by the System

The plan-checker and verifier caught **3 real mathematical errors** before they could propagate:

1. **Kim-Vu misapplication** (Phase 2): The original strategy assumed alpha(G) is a polynomial of the edge indicators — it's not. Kim-Vu applies to X_k (independent set count), requiring a two-stage transfer X_k -> alpha(G) -> chi(G).

2. **Coupling failure** (Phase 3): A naive conditioning argument fails because the maximum independent set correlates with all edges in G. Fixed by switching to algorithmic (greedy) IS with sequential edge revelation.

3. **Heckel-Riordan citation** (Phase 6): The bibliography entry had the wrong journal (listed as Annals of Mathematics, actually JLMS). Would have been caught by a referee but flagged pre-submission.

## The Proof in Four Steps

1. **Independence number concentration** (Frieze 1990): alpha(G) in {k*, k*+1} w.h.p., where k* ~ n^{1/2} ln n.
2. **Lower bound**: chi(G) >= n/alpha(G) (trivial).
3. **Upper bound** (the new contribution): chi(G) <= (1 + C/ln n) * n/alpha(G) w.h.p., via iterative greedy coloring with an exposure argument.
4. **Transfer arithmetic**: Width = (C/ln n) * n/k* + n/(k*)^2 = O(n^{1/2} / ln^2 n).

The key insight: instead of treating chi as a black-box Lipschitz function (which hits an Omega(sqrt(n)) barrier), decompose chi ~ n/alpha and import the superior concentration of alpha.

## Repository Structure

```
paper/              LaTeX manuscript (9 pages, compiles with pdflatex)
  main.tex          The paper
  references.bib    Bibliography (8 verified entries)
  main.pdf          Compiled PDF
  CITATION-REPORT.md  Citation verification results
  REVIEW-REPORT.md    Peer review report

proofs/             Individual proof files
  FIRST-MOMENT.md
  RESIDUAL-DENSITY.md
  RESIDUAL-ALPHA.md     Exposure Lemma (the technical heart)
  GREEDY-ROUND.md
  PER-ROUND-ALPHA.md
  ERROR-ACCUMULATION.md
  GREEDY-UPPER-BOUND.md (Theorem 3.6.1 — the new result)
  MAIN-THEOREM.md

spec/               Problem specification
  THEOREM-STATEMENTS.md
  PROOF-BLUEPRINT.md
  KIM-VU-SETUP.md
  GREEDY-TRANSFER.md
  KIM-VU-BOUNDS.md
  OBSTACLES.md
  PHASE2-REPORT.md

knowledge/          Literature survey
  SURVEY.md
  open-problems.md
  conventions.md

.gmd/               Project state (plans, verification, config)
```

## Transparency Note

This paper has passed get-math-done's built-in verification (13-check framework, plan-checker error detection, 5-perspective referee review, citation verification) but has **not yet been peer-reviewed by human mathematicians**. Key citations have been verified against databases but the mathematical arguments should be independently checked before relying on the result. We publish the full research trail so the community can inspect every step of the reasoning.

AI-assisted research needs this kind of transparency.

## Tools Used

- **[get-math-done](https://github.com/JesseRWeigel/get-math-done)** — AI research copilot for mathematics, adapted from GPD architecture
- **Claude** (Anthropic) — underlying language model
- **Claude Code** — AI coding runtime that hosts the agents and MCP servers

## Author

Jesse Weigel (Independent Researcher)

## License

MIT — the paper text and all research artifacts are freely available.
