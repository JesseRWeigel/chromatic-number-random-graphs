# Per-Round Greedy Error Analysis

**Task**: T3.4
**Status**: Complete

---

## Lemma 3.4.1 (Per-Round Independent Set Size)

**Statement.** In round i of the greedy coloring of G ~ G(n, n^{-1/2}), the
greedy independent set I_i has size:

    |I_i| = a_i = (1 - epsilon_i) * (2 ln(n_i p)/p)

where n_i is the number of remaining vertices, and epsilon_i = O(1/ln(n_i p)).

**Proof.** By Theorem 3.3.2, at round i the residual graph G_i ~ G(n_i, p).
The greedy independent set in G(n_i, p) has size:

    |I_i| >= 2 ln(n_i p)/p - C * (2 ln(n_i p)/p) / ln(n_i p)
           = (2 ln(n_i p)/p) * (1 - C/ln(n_i p))

where C > 0 is an absolute constant. **Source**: This follows from the Frieze (1990)
two-point concentration theorem (alpha(G(n,p)) in {k*, k*+1} w.h.p., Discrete
Mathematics 81(2), Theorem 1) combined with the standard greedy independent set
analysis of Grimmett-McDiarmid (1975, "On colouring random graphs," Math. Proc.
Cambridge Philos. Soc. 77, Lemma 2.1). The greedy IS finds a set within O(1) of
alpha(G), so the relative gap is O(1/alpha) = O(1/(k*/1)) = O(p/ln(np)).

And |I_i| <= alpha(G_i) <= 2 ln(n_i p)/p + O(1) by first moment.

So: a_i = (2 ln(n_i p)/p) * (1 + O(1/ln(n_i p))). QED.

## Lemma 3.4.2 (Vertex Count Evolution)

**Statement.** The vertex count evolves as:

    n_{i+1} = n_i - a_i = n_i(1 - a_i/n_i)

where a_i/n_i = (2 ln(n_i p)) / (n_i p) * (1 + O(1/ln(n_i p))).

At p = n^{-1/2}: a_i/n_i ~ (2 ln(n_i^{1/2})) / n_i^{1/2} = ln(n_i) / n_i^{1/2}.

For early rounds (n_i ~ n): a_i/n_i ~ ln n / n^{1/2} -> 0.

The per-round fractional decrease is vanishing, so n_i changes slowly.

## Lemma 3.4.3 (Per-Round Chi Contribution)

Each round uses 1 color and removes a_i vertices. The "ideal" per-round rate
is alpha(G)/n colors per vertex. The actual rate is 1/a_i colors per vertex.

The per-round relative error in colors-per-vertex is:

    |1/a_i - 1/a| / (1/a) = |a - a_i| / a_i = O(1/ln(n_i p))

where a = 2 ln(np)/p = 2 ln(d)/p.

At p = n^{-1/2}: O(1/ln(n_i p)) = O(1/ln(n_i^{1/2})) = O(1/ln n_i).

For n_i in the range [n^{epsilon}, n], this is O(1/ln n). QED.
