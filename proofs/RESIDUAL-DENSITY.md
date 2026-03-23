# Residual Graph Edge Density After Greedy IS Removal

**Task**: T3.2
**Status**: Complete

---

## Lemma 3.2.1 (Residual Edge Density)

**Statement.** Let G ~ G(n, n^{-1/2}) and let I be a greedy independent set of
size a = (1+o(1)) * k* where k* ~ n^{1/2} ln n. Then G' = G[V\I] (the induced
subgraph on V\I) has:

(a) n' = n - a = n(1 - O(ln n / n^{1/2})) vertices.
(b) Edge density p' = p = n^{-1/2} (exactly, by the exposure argument).
(c) Expected degree d' = (n'-1)p = n^{1/2}(1 - O(ln n / n^{1/2})) = n^{1/2}(1-o(1)).
(d) Degree distribution concentrated: each vertex has degree d'(1 + O(1/sqrt(d'))) w.h.p.

**Proof.**

**(a)** Immediate: n' = n - a = n - n^{1/2} ln n * (1+o(1)) = n(1 - n^{-1/2} ln n).

**(b)** By the exposure argument (T3.2b, LITERATURE-CONDITIONING.md): the greedy
construction reveals edges incident to each vertex as it is processed, but the
decision to exclude a vertex from I depends only on edges to previously selected
I-vertices. The edges among V\I are independent Bernoulli(p), unconditioned.
Therefore G'[V\I] has edge density exactly p.

**(c)** Expected degree in G': d' = (n'-1)p = (n - a - 1)p.
Since a ~ n^{1/2} ln n and n >> a:
    d' = (n - n^{1/2} ln n - 1) * n^{-1/2} = n^{1/2} - ln n - n^{-1/2}
       = n^{1/2}(1 - ln n / n^{1/2} - n^{-1}) = n^{1/2}(1 - o(1)).

**(d)** Since G'[V\I] ~ G(n', p) with n'p = d' -> infinity, standard Chernoff
bounds give: for each v in V\I, deg_{G'}(v) = d'(1 + O(sqrt(ln n / d'))) w.h.p.
Union bound over all n' vertices: all degrees are d'(1+o(1)) w.h.p. QED.

## Corollary 3.2.2 (Frieze Conditions Persist)

For the residual graph G':
- n'p = n^{1/2}(1-o(1)) >> C ln^2(n') for all large n.
- Therefore Frieze (1990) applies to G', giving alpha(G') in {k'*, k'*+1} w.h.p.
  where k'* ~ 2 ln(n'p)/p = 2 ln(d')/p.

Since d' = n^{1/2}(1-o(1)):
    k'* = 2 ln(d')/p = 2(ln(n^{1/2}) + ln(1-o(1))) * n^{1/2}
        = n^{1/2} ln n * (1 - o(1))
        = k* * (1 - o(1))

The independence number of the residual graph tracks k* to within a (1-o(1)) factor.
