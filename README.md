# FORM-21168: Affirmative Resolution of Question 4.12 (Gaps in $`R_j(m, n)`$)

[![Verify Lean 4](https://github.com/sntntHb/primitive-tensor-gaps-q412-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/primitive-tensor-gaps-q412-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264728.svg)](https://doi.org/10.5281/zenodo.25264728)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![Unsolved Science PR](https://img.shields.io/badge/unsolved--science-PR%20%234967-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4967)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Source Problem
- **Target Paper:** Pingzhi Yuan, Zilong He, and Lihua You, *"New result and some open problems on the primitive degree of nonnegative tensors"*, `arXiv:1408.3457` (2014).
- **Target Open Problem:** **Question 4.12** (Section 4):
  > Does there exist gaps in $`R_j(m, n)`$?
- **Disjointness:** Strictly disjoint from PR `#2284` (which settled Conjecture 4.5, Question 4.2, and Questions 4.11/4.12 only for $n \in \{2, 3\}$) and PR `#4898` (which settled Question 4.1).

## Main Results
For an order-$m$ ($m \ge 2$), dimension-$n$ ($n \ge 2$) nonnegative tensor $\mathbb{A}$ and index $j \in [n]$, $`R_j(m, n)`$ is the set of all $j$-primitive degrees $`\gamma_j(\mathbb{A})`$ realized by nonnegative, **not primitive**, $j$-primitive tensors of order $m$ and dimension $n$.

We answer **Question 4.12 affirmatively** by proving an infinite family of gaps of unbounded width $n - 7$ in $`R_j(2, n)`$:

1. **Infinite Family of Gaps (`question_4_12_gaps_all_odd`):**
   Over any ordered semiring $R$ (instantiated for $\mathbb{N}$ and nonnegative rationals `NNRat`), for **every odd integer $n \ge 9$**, every $j \in \mathrm{Fin}\,n$, and every integer $k$ satisfying
   $$n^2 - 6n + 13 \le k \le n^2 - 5n + 5,$$
   we have:
   - $`1 \in R_j(2, n)`$,
   - $`r(2, n) = n^2 - 4n + 6 \in R_j(2, n)`$,
   - $1 < k < n^2 - 4n + 6$, and
   - **$`k \notin R_j(2, n)`$**.
2. **Minimal Dimension Instance (`question_4_12_n9_gaps`):**
   At $n = 9$ (the smallest dimension where $`R_j(2, n)`$ has a gap), $`1, 51 \in R_j(2, 9)`$ while **$`40, 41 \notin R_j(2, 9)`$**.
3. **Affirmative Existential Statement (`question_4_12_affirmative`):**
   Directly certifies $\exists m \ge 2, \exists n \ge 2, \exists j \in \mathrm{Fin}\,n, \exists a < k < b$ with $`a, b \in R_j(m, n)`$ and $`k \notin R_j(m, n)`$.

## Proof Architecture (100% From First Principles)
All supporting graph-theoretic and algebraic theorems are proved from scratch in `Question412Gaps.lean`:
- Shao's general product, recursive majorization matrix $M(\mathbb{A}^k)$, support recurrence Eq. (2.2), and exact equivalence between $`R_j(2, n)`$ and non-primitive $j$-primitive digraphs on $\mathrm{Fin}\,n$.
- Proposition 4.4 (strongly connected + $j$-primitive $\implies$ primitive) and the SCC decomposition $`\gamma_j(D_1) \le \gamma_j(D) \le (n - s) + \gamma(D_1)`$ with $1 \le s \le n - 1$.
- **Dulmage–Mendelsohn bound** $`\gamma(D_1) \le s + p(s - 2)`$ and **Wielandt bound** $`\gamma(D_1) \le (s - 1)^2 + 1`$.
- **Cycle-length divisibility lemma:** if $d \ge 2$ divides every simple cycle length of $`D_1`$, then $`D_1`$ is not primitive.
- **Case analysis for $s = n - 1$ ($s \ge 8$ even):**
  - $s \le n - 2$ or $p \le s - 3$: $`\gamma_j(D) \le n^2 - 6n + 12`$.
  - $p = s - 2$: parity forces an $(s - 1)$-cycle; both subcases (chord on $`C_{s-1}`$ vs. 2-step shortcut through $w$) yield $`\gamma(D_1) \le s^2 - 4s + 6`$, hence $`\gamma_j(D) \le n^2 - 6n + 12`$.
  - $p = s - 1$: $`D_1`$ embeds into the two-adjacent-chords Wielandt digraph $`W_s^+`$; an unwrapped block-counting invariant proves $`\neg\mathrm{HasWalk}(D_1, s^2 - 3s + 1, j_1, j_1)`$, forcing $`\gamma_j(D) \ge s^2 - 3s + 2 = n^2 - 5n + 6`$.

## Scope & Open Direction
- This resolves Question 4.12 affirmatively (for $m = 2$, all odd $n \ge 9$, giving gaps of width $n - 7 \ge 2$).
- Determining whether gaps can also occur in $`R_j(m, n)`$ for higher orders $m \ge 3$ and dimensions $n \ge 5$, as well as determining $r(m, n)$ in Question 4.11 for general $n \ge 5$, remains open. (Our Python exploration also verified $r(m, 4) = 9$ and $`R_j(m, 4) = \{1, \dots, 9\}`$ for $m \in \{3, 4, 5\}$.)

## Verification
- **Toolchain:** `leanprover/lean4:v4.36.0` (`Init`-only, zero external dependencies).
- **Command:**
  ```bash
  python verify_all.py
  ```
- **Axioms verified via `#print axioms`:** `[propext, Classical.choice, Quot.sound]` only.
