# Technical Report: FORM-21168 (Question 4.12 of arXiv:1408.3457)

## 1. Problem Identification and Literature Audit
- **Source paper:** Pingzhi Yuan, Zilong He, and Lihua You, *"New result and some open problems on the primitive degree of nonnegative tensors"*, `arXiv:1408.3457` (published in *Linear Algebra and its Applications*, 2015).
- **Exact target:** **Question 4.12** (Section 4, line 1069 of the arXiv LaTeX source):
  > Does there exist gaps in $`R_j(m, n)`$?
  where $`R_j(m, n)`$ is defined in Section 4 (lines 849–859) for all $m \ge 2, n \ge 2, j \in [n]$ as the set of integers $k$ for which there exists a nonnegative, **not primitive**, $j$-primitive tensor $\mathbb{A}$ of order $m$ and dimension $n$ with $`\gamma_j(\mathbb{A}) = k`$.
- **Exclusion check:**
  - PR `#2284` settled Conjecture 4.5, Question 4.2, and Questions 4.11/4.12 only for $n \in \{2, 3\}$.
  - PR `#4898` settled Question 4.1 (extremal primitive tensors with $\gamma(\mathbb{A}) = (n-1)^2 + 1$).
  - OpenAlex and web literature audit (2014–2026) confirmed zero prior resolution of Question 4.12 for $n \ge 4$ (the only subsequent papers on Section 4 open problems studied Question 4.16 on strongly primitive tensors, e.g., You–Chen–Yuan 2017 `arXiv:1705.04554` and Hindawi 2018).

## 2. Main Mathematical Result
We prove that **gaps exist in $`R_j(m, n)`$** by establishing an explicit infinite family of gaps of width $n - 7$ in $`R_j(2, n)`$ for every odd dimension $n \ge 9$:

**Theorem (`PrimitiveTensorGaps.question_4_12_gaps_all_odd`).**
Let $R$ be any ordered semiring satisfying `PosSemiring R` (instantiated for `Nat` and `NNRat`), let $n \ge 9$ be odd, let $j \in \mathrm{Fin}\,n$, and let $k \in \mathbb{N}$ satisfy
$$n^2 - 6n + 13 \le k \le n^2 - 5n + 5.$$
Then:
1. $`1 \in R_j(2, n)`$ (`one_in_Rj`),
2. $`n^2 - 4n + 6 \in R_j(2, n)`$ (`max_in_Rj`, matching Proposition 4.6),
3. $1 < k < n^2 - 4n + 6$, and
4. $`k \notin R_j(2, n)`$.

In particular, at $n = 9$ (`question_4_12_n9_gaps`), $`1, 51 \in R_j(2, 9)`$ while $`40, 41 \notin R_j(2, 9)`$. Computational checks confirm that $`R_j(2, n)`$ has no gaps for $2 \le n \le 8$, so $n = 9$ is the exact minimal dimension for gaps in $`R_j(2, n)`$.

## 3. Formalization Summary
- **File:** `Question412Gaps.lean` (3,495 lines, pure Lean 4 `v4.36.0`, `Init`-only, zero external imports).
- **Key formalized components:**
  1. `PosSemiring` (`Nat` and `NNRat` instances), `Tensor`, Shao's general product `tMulRaw`, majorization matrix `majMat`, recursive `powMajMat`, support recurrence `supportSet_succ_iff`, `IsJPrimitive`, `HasJPrimDeg`, `IsPrimitive`, `InRj`.
  2. Exact digraph equivalence `inRj_iff_digraph` for $m = 2$, Proposition 4.4 (`digraph_primitive_of_sc_jprim`), and SCC decomposition (`scc_decomposition`).
  3. First-principles proofs of the Dulmage–Mendelsohn bound (`dulmage_mendelsohn`), Wielandt bound (`wielandt_bound`), simple-cycle divisibility (`closedWalk_dvd_of_all_simpleCycles_dvd`, `not_primitive_of_all_simpleCycles_dvd`), and shortest simple-cycle existence (`exists_shortest_simpleCycle`).
  4. Subcase 3b (`wielandt_walks`, `shortcut_walks`, `subcase_3b_upper`): $`\gamma(D_1) \le s^2 - 4s + 6`$ when $p = s - 2$ and $s \ge 6$ is even.
  5. Subcase 3c (`wielandtPlus_block_bound`, `wielandtPlus_no_walk_s2_3s_1`, `subcase_3c_no_walk`): classification into $`W_s^+`$ and unwrapped block-counting proof that $`\neg\mathrm{HasWalk}(D_1, s^2 - 3s + 1, j_1, j_1)`$ when $p = s - 1$ and $s \ge 6$.
  6. Main theorems: `question_4_12_gaps_all_odd`, `question_4_12_n9_gaps`, and `question_4_12_affirmative`.

## 4. Verification Results
Running `python verify_all.py` passes all checks with exit code `0`:
- Banned-token and custom-axiom scan: **PASS**
- Lean `v4.36.0` compilation: **PASS** (zero errors, zero warnings)
- Printed axioms for all three main theorems:
  - `PrimitiveTensorGaps.question_4_12_gaps_all_odd`: `[propext, Classical.choice, Quot.sound]`
  - `PrimitiveTensorGaps.question_4_12_n9_gaps`: `[propext, Classical.choice, Quot.sound]`
  - `PrimitiveTensorGaps.question_4_12_affirmative`: `[propext, Classical.choice, Quot.sound]`
- Independent exact Python verification of witnesses ($3 \le n \le 15$) and Subcase 3b / Subcase 3c bounds ($s \in \{6, 8, 10, 12, 14\}$): **PASS**

## 5. Remaining Open Aspects
- **Question 4.12 for $m \ge 3$:** Whether $`R_j(m, n)`$ has gaps for higher-order tensors $m \ge 3$ and $n \ge 5$ remains open. (We verified computationally that $r(m, 4) = 9$ and $`R_j(m, 4) = \{1, \dots, 9\}`$ has no gaps for $m \in \{3, 4, 5\}$.)
- **Question 4.11 for $n \ge 5$:** Determining an exact closed form for $r(m, n)$ and characterizing extremal tensors for general $n \ge 5$ remains open.
