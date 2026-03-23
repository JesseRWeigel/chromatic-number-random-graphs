# Kim-Vu Partial Derivative Assessment

**Task**: T2.5
**Status**: Complete
**Verdict**: Kim-Vu is **inapplicable** at p = n^{-1/2}. Degree D too large.

---

## 1. Partial Derivative Quantities

For X_k = sum_{S in C([n],k)} prod_{e in E(K_S)} (1-e_{ij}), a polynomial of
degree D = C(k,2) in independent Bernoulli(p) edge indicators.

At k = k* ~ 2n^{1/2} ln n, D ~ 2n ln^2 n.

### E_0 = E[X_k*] ~ 1 (by definition of k*)

### E_1 (max single-edge influence)

    E_1 = C(n-2, k-2) * q^{C(k,2)-1}

    E_1/E_0 = k(k-1)/(n(n-1)) * (1/q) ~ 4 ln^2(n)/n

**E_1 ~ 4 ln^2(n)/n**: small, tending to 0.

### E_j for fixed j (star configuration, m = j+1 vertices)

    E_j ~ (2 ln n / n^{1/2})^{j+1} -> 0

All partial derivatives are small. The obstruction is purely in the degree D.

---

## 2. Why Kim-Vu Fails

The Kim-Vu bound (Theorem 1.1, Kim-Vu 2000, Combinatorica 20(3)):

    P(|Y - E[Y]| > a(D) * lambda^D * max E_j^{1/(D-j)}) <= b(D) * N^D * e^{-lambda}

With a(D) = (8D)^D.

Since E_j < 1 for all small j, E_j^{1/(D-j)} ~ 1 (root crushes to 1).
The deviation is dominated by a(D) * lambda^D = (8D*lambda)^D.

For non-trivial bound: need 8D*lambda < 1, giving lambda < 1/(8D) ~ 1/(16n ln^2 n).

Probability bound: N^D * e^{-lambda} ~ (n^2)^{2n ln^2 n} = n^{4n ln^2 n}.

**This is vacuous. The bound gives probability >> 1.**

---

## 3. Alternative Tools Assessment

| Tool | Works? | What it gives | Obstruction |
|------|--------|---------------|-------------|
| **Second moment** | **YES** | P(X_k > 0) control | Already gives 2-point alpha |
| **Janson** | YES | Lower tail P(X_k = 0) | Only threshold, not concentration |
| **Stein-Chen** | YES | Poisson approximation | Same power as second moment |
| Kim-Vu | No | -- | D ~ n ln^2 n in constants |
| Talagrand | No | -- | Certificate size ~ D |
| McDiarmid | No | -- | Lipschitz constant >> mean |
| FKG/BK | Auxiliary | Correlation bounds | Not concentration tools |

---

## 4. Key Insight

**Alpha concentration is NOT the bottleneck.** Frieze (1990) already gives
optimal 2-point concentration of alpha(G) at p = n^{-1/2}. No concentration
tool is needed for alpha.

Kim-Vu IS useful at **constant p** (where D = O(ln^2 n)), relevant to
Alon-Krivelevich-Sudakov (1999). But that is a different regime.

The project's real challenge is the **chi transfer**: proving chi(G) <= (1+O(1/ln n)) * n/alpha(G).

---

## References

- Kim, Vu (2000). Combinatorica 20(3), 417-434.
- Vu (2002). Random Structures & Algorithms 20(3), 262-316.
- Frieze (1990). Discrete Mathematics 81(2), 171-175.
- Janson, Luczak, Rucinski (2000). Random Graphs, Wiley.
