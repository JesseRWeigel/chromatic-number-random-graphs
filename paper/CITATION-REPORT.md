# Citation Verification Report

**Date**: 2026-03-23
**Manuscript**: "Improved concentration of the chromatic number of G(n, n^{-1/2})"

---

## Cited References (8 entries used in manuscript)

| Citation Key | Status | Notes |
|-------------|--------|-------|
| Frieze1990 | **VERIFIED** | Discrete Mathematics 81(2), 171–175, 1990. DOI correct. |
| GrimmettMcDiarmid1975 | **VERIFIED** | Math Proc Cambridge Phil Soc 77(2), 313–324, 1975. DOI correct. |
| Bollobas1988 | **VERIFIED** | Combinatorica 8(1), 49–55, 1988. DOI correct. |
| ShamirSpencer1987 | **VERIFIED** | Combinatorica 7(1), 121–129, 1987. DOI correct. |
| AlonKrivelevich1997 | **VERIFIED** | Combinatorica 17(3), 303–313, 1997. DOI correct. |
| Luczak1991 | **VERIFIED** | Combinatorica 11(1), 45–54, 1991. DOI correct. |
| Heckel2019 | **VERIFIED** | JAMS 34(1), 245–260, 2021 (circulated 2019). DOI correct. |
| HeckelRiordan2023 | **FLAGGED** | See details below. |

## Uncited References (6 entries in .bib but not in manuscript)

| Citation Key | Status | Notes |
|-------------|--------|-------|
| Matula1987 | UNCITED | Should be cited or removed from .bib |
| Bollobas2001 | UNCITED | Standard textbook — cite or remove |
| FriezeKaronski2015 | UNCITED | Standard textbook — cite or remove |
| AchlioptasFriedgut2005 | UNCITED | Year in bib key (2005) misleading; actual year is 1999. Remove or cite. |
| CojaOghlan2016 | UNCITED | Year in bib key (2016) vs publication year (2018). Remove or cite. |
| Alon1997 | UNCITED | Bib key misleading — refers to a 2013 paper on Cayley graphs, not the 1997 Alon–Krivelevich paper. Remove. |

---

## Flagged Citation: HeckelRiordan2023

**Issue**: The bib entry claims:
- **Title**: "The chromatic number of dense random graphs"
- **Journal**: Annals of Mathematics, 197(3), 1073–1149, 2023

**Problem**: Web search finds no Heckel–Riordan paper in Annals of Mathematics with this title. Two separate papers exist:

1. **Heckel (solo, 2018)**: "The chromatic number of dense random graphs", *Random Structures & Algorithms* 53(1), 140–182. [arXiv:1603.04836]
2. **Heckel & Riordan (2023)**: "How does the chromatic number of a random graph vary?", *Journal of the London Mathematical Society* 108(5), 1769–1815. [arXiv:2103.14014]

The bib entry appears to conflate these two papers (Heckel's solo title with a joint Heckel–Riordan attribution and an incorrect venue).

**Required action**: Determine which paper is actually being cited and correct the entry. Based on the manuscript text (line 93–96, "entropy methods to achieve O(√(n/log n)) for constant p"), the intended reference is likely the Heckel–Riordan JLMS 2023 paper, which should be corrected to:

```bibtex
@article{HeckelRiordan2023,
  author  = {Heckel, Annika and Riordan, Oliver},
  title   = {How does the chromatic number of a random graph vary?},
  journal = {Journal of the London Mathematical Society},
  volume  = {108},
  number  = {5},
  pages   = {1769--1815},
  year    = {2023},
  doi     = {10.1112/jlms.12794}
}
```

---

## Statement Accuracy Checks

| Claim in manuscript | Source | Verdict |
|-------------------|--------|---------|
| Bollobás: χ(G(n,p)) ~ n/(2 log_b n) for fixed p | Bollobas1988 | **CORRECT** |
| Shamir–Spencer: width O(√n) via vertex-exposure martingale | ShamirSpencer1987 | **CORRECT** |
| Alon–Krivelevich: width O(√(n/log n)) via chromatic exposure | AlonKrivelevich1997 | **CORRECT** |
| Alon–Krivelevich: two-point concentration for α > 1/2 | AlonKrivelevich1997 | **CORRECT** |
| Heckel: χ(G(n,1/2)) not concentrated on one value | Heckel2019 | **CORRECT** |
| Frieze: α(G) ∈ {k*, k*+1} when p ≥ C ln²(n)/n | Frieze1990 | **CORRECT** |
| Exposure argument attributed to Bollobás and Łuczak | Bollobas1988, Luczak1991 | **CORRECT** — standard attribution |
| Greedy IS analysis attributed to Grimmett–McDiarmid | GrimmettMcDiarmid1975 | **CORRECT** |

## Missing Citations (suggested)

1. **Achlioptas & Naor (2005)**: "The two possible values of the chromatic number of a random graph", *Annals of Mathematics* 162(3). Relevant to the two-point concentration discussion.
2. Consider citing Bollobás (2001) or Frieze–Karoński (2015) for background, since they're already in the .bib file.

---

## Summary

- **8/8 cited references**: 7 VERIFIED, 1 FLAGGED (HeckelRiordan2023 — wrong venue/title)
- **6 uncited bib entries**: should be removed or cited
- **Statement accuracy**: All checked claims match their sources
- **No misattributions** found (apart from the HeckelRiordan2023 conflation)
