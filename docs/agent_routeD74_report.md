# Route D74 report: two-support routing obstruction for p-Basilica (2026-12-21)

Scope: single focused main-track Route D74 agent on universal gate **C-MH1′**, attacking the joint two-coordinate lift coefficient `RU_p` left open by D73. Read `docs/route_recovery_plan_2026-12-20.md` (Route C C-MH1′), `docs/strategic_research_frame_2026-12-20.md`, `docs/cross_route_transfer_matrix.md`, `docs/proof_ledger.md` rows D67/D72/D73, and reports D72/D73. Only this report was written; no shared doc, `main.tex`, or `ROUTE1.md` edited. Light single-threaded exact Python under `/tmp/d74` only (no GAP, no parallel processes, no web search; literature status is taken from the tick brief and D67/D72/D73).

Labels: **PROVED** / **PROVED UNDER HYPOTHESIS** / **COMPUTATIONAL** / **COMPUTATIONAL CERTIFICATE** / **REFUTED** / **OPEN**.

---

## 0. Executive summary

1. **Exact two-support routing problem isolated (PROVED audit/definition).** On the all-`G'` branch (`β(w)=0`), a lift `w` is a closed `β`-walk on `C_p`; `b/B` steps cross edges and append `a/A` to the corresponding root section, while `a/A` letters at a vertex decorate one section with `b/B`. Extending D73-1 to two active coordinates imposes not only D72's per-section crossing/complement counts but a **chronological alignment** condition between forced complement traversals of one active edge and the oriented `a/A` skeleton of the other section.

2. **Alignment-penalty lemma (PROVED).** For a word `w` with `β(w)=0` whose raw sections freely reduce to two target words, let `B_i=N_a(u_i)+(p−1)M(u_i)` be the D72 support-cost baseline for coordinate `i`, and let `E_i=N_b(w)−B_i≥0` be its excess. If a shortest complement gap for edge `e_0` crosses active edge `e_1` in sign sequence `Γ_0`, and the surviving `a/A` skeleton of `u_1` is `T_1`, then
   \[
   M(u_0)-E_0-E_1\ \le\ \operatorname{LCS}\big(\Gamma_0,T_1\big),
   \tag{D74-1}
   \]
   hence
   \[
   N_b(w)\ \ge\ \frac{M(u_0)+B_0+B_1-\operatorname{LCS}(\Gamma_0,T_1)}{2}.
   \tag{D74-2}
   \]
   This is a reusable refinement of D72's Support Cost Lemma: a one-step crossing can be shared only when the two active sections are oriented compatibly and in the same order.

3. **Explicit refutation of the exact two-support routing bound for every prime `p≥2` (PROVED).** Put
   \[
   u_0=b\,a^k\,B\,A^k,\qquad u_1=B\,A^k\,b\,a^k\qquad(k\ge1).
   \tag{D74-3}
   \]
   Both are freely reduced, `α(u_0)=β(u_0)=α(u_1)=β(u_1)=0`, of length `|u_0|=|u_1|=2k+2`. They have opposite `a/A` skeletons `a^kA^k` and `A^ka^k`; the forced complement direction sequence `Γ_0` is `F^kB^k` or `BF^kB^{k−1}` (`F↔a`, `B↔A`), whose LCS with `A^ka^k` has length at most `k+1`. Theorem D74-2 (via Lemma D74-1) gives
   \[
   N_b(w)\ge 2pk+\Big\lceil\frac{k-1}{2}\Big\rceil,
   \qquad
   |w|_G\ge 2pk+4+\Big\lceil\frac{k-1}{2}\Big\rceil .
   \tag{D74-4}
   \]
   Since `p max(|u_0|,|u_1|)=2pk+2p`, the excess over the proposed bound is
   \[
   \ge 4-2p+\Big\lceil\frac{k-1}{2}\Big\rceil = \Omega(k)
   \tag{D74-5}
   \]
   for fixed `p`, hence **unbounded in `k`**. No constant `C_p` independent of the words can make the exact-section two-support inequality `|w|≤p max(|u_0|,|u_1|)+C_p` true. This **REFUTES** the direct exact-section extension of D73-1 recommended as D73's next step.

4. **The obstruction words are genuine deep admissible `G'`-classes (PROVED for `p=3, k=3^r`, `r≥1`).** For `p=3` and `k=3^r`, `u_0=[b,a^k]∈G'∩St(2r+1)\setminus St(2r+2)` and its cyclic rotation `u_1` is conjugate to `u_0`, hence also lies in `G'∩St(2r+1)\setminus St(2r+2)`. Their images `x_0,x_1∈K_{2r+2}^{G'}` satisfy `|x_0|_{G_{2r+2}}=|x_1|_{G_{2r+2}}=2k+2`, and `(x_0,x_1,0,…,0)` is admissible in `ψ(K_{2r+3})`. For `r=1,2` the classes `x_0,x_1` are distinct (direct exact depth check). Thus the refuted exact routing target is not an artificial word pair; it uses the displayed minimal witnesses of actual admissible `K_m` tuples.

5. **What is not refuted: quotient-level `RU_p` itself remains OPEN.** A lift of the `K_{2r+3}` class may use raw root sections `s_i` that represent the same classes `x_i` modulo `St(2r+2)`, not the displayed free reductions `u_i`, and `w∈St(2r+2)` need not have `β(w)=0`. Under the tight target budget, D72 forces near-minimal `N_a` counts on any `G'` alternative (`N_a(s_i)=2k+O(C)`), while a non-`G'` representative costs `N_a` or `N_b` at least `p^{r+1}=3k`; but the order of surviving `a/A` letters in alternative representatives was not classified. Closing this representative/winding loophole is the exact open remainder. The D73-4 cover inequality is also untouched: one pair per level is sparse and does not alter entropy.

6. **Finite exact diagnostics (COMPUTATIONAL).** Exhaustive single-threaded shortest-lift searches under the exact free-reduction constraint give:
   - `p=3`: `k=1,2,3` minima `|w|=14,26,38` versus targets `12,18,24` (excesses `2,8,14`);
   - `p=2`: `k=1,2` minima `|w|=10,18` versus targets `8,12` (excesses `2,6`).
   The computed minima at these five points fit `4pk+2`, far above the rigorous linear lower bound (D74-4); finite values are diagnostics only and are not extrapolated.

---

## 1. Conventions and exact two-support optimization problem

### 1.1 D73/D72 convention — VERIFIED

Use throughout
\[
a=(1,\ldots,1,b),\qquad b=(1,\ldots,1,a)\sigma,\qquad \sigma=(0\,1\cdots p-1),
\tag{D74-6}
\]
with `α(a)=1, β(a)=0, α(b)=0, β(b)=1`, right-multiplication routing, `A=a^{-1}`, `B=b^{-1}`. At `p=2` this is the paper-convention swap of C22/C31/C35/C38; norms and `L_n,C_n,r_n` agree after the swap. All formulas below use (D74-6).

For a word `w` with `β(w)=0`, the `β`-walk has vertices `v∈Z_p` (`v` is the cumulative `β`-exponent modulo `p`). In terms of the final root sections:

- a `b` step starting at vertex `v` crosses edge `e_v=(v,v+1)` forward and appends `a` to section `v`;
- a `B` step starting at vertex `v` crosses edge `e_{v−1}` backward and appends `A` to section `v−1`;
- an `a` or `A` letter at vertex `v` is a decoration appending `b` or `B` to section `v−1`.

Thus section `j` corresponds to edge `e_j` with tail `j`, head `j+1`; its decorations occur at the head `j+1`. This matches the `sim.py` routing used in D72/D73 (checked on all displayed diagnostic words below).

### 1.2 Exact optimization problem on `C_p`

Fix two distinct active coordinates `i≠j` (rotate indices so `i=0`, `j=r`). Let `u_0,u_1` be freely reduced words in `G'` (`α=β=0`). A target letter of `u_l` (`l∈{0,1}`) imposes the following required walk event:

| target letter | required walk action | required start vertex | required end vertex |
|---|---|---|---|
| `a` | traverse `e_l` forward (`b`) | `l` | `l+1` |
| `A` | traverse `e_l` backward (`B`) | `l+1` | `l` |
| `b` | decoration `a` at head | `l+1` | `l+1` |
| `B` | decoration `A` at head | `l+1` | `l+1` |

A **closed `β`-zero walk** is a sequence of walk steps (`b` moves `+1`, `B` moves `−1`, total exponent sum `0`) and decorations (`a/A` at the current vertex) such that:

1. for `l=0,1`, the raw section word produced at coordinate `l` freely reduces in `F(a,b)` to `u_l`;
2. for every other coordinate, the raw section freely reduces to the empty word (or, in the quotient problem, to a `St(m−1)`-invisible class);
3. `β(w)=0` (and, for the all-`G'` branch, `α(w)=0` follows from section exponent sums).

The cost is `|w|_G=N_a(w)+N_b(w)`, where `N_a(w)` is the number of decoration letters `a/A` and `N_b(w)` the number of walk steps `b/B`. The exact two-support routing target attacked by D73 is:
\[
\exists C_p\ \forall u_0,u_1\in G':
\quad \min |w|_G \le p\max(|u_0|,|u_1|)+C_p ,
\tag{D74-7}
\]
with raw sections reducing exactly to `(u_0,u_1,1,\ldots,1)`.

### 1.3 D72 baselines and forced complement directions

For a reduced target `u` with `α(u)=0`, D72 defines
\[
M(u)=
\begin{cases}
N_a(u)-2,&\text{if }u\text{ starts }a\text{ and ends }A,\\
N_a(u),&\text{otherwise},
\end{cases}
\tag{D74-8}
\]
and proves `N_b(w)≥B(u):=N_a(u)+(p−1)M(u)` for any word `w` with `β(w)=0` whose section free-reduces to `u`.

D72's proof tracks the gaps between consecutive surviving target letters. In such a gap, the raw section subword freely reduces to the identity, so its net `e_l`-crossing count is `0`. When the end vertex of the previous target event differs from the start vertex of the next, any walk with zero net `e_l` crossing must travel on the complement path `C_p\setminus e_l` of length `p−1`. Call such a gap a **forced complement gap**.

For a shortest complement path (length exactly `p−1`), every other edge is crossed exactly once, in one of two orientations:

- `F` (forward): traverse the complement from head `l+1` to tail `l`; every other edge is crossed forward, appending `a` to every other section;
- `B` (backward): traverse from tail `l` to head `l+1`; every other edge is crossed backward, appending `A` to every other section.

For an active pair `(e_0,e_1)`, the chronological signs of the `e_1` crossings inside pure complement gaps of section `0` form a word `Γ_0∈{F,B}^{M(u_0)}`. The surviving `a/A` letters of `u_1` form its edge skeleton `T_1∈{F,B}^{N_a(u_1)}` (`F=a`, `B=A`), in the order in which they appear in the raw section `1`.

---

## 2. Alignment-penalty lemma for two active coordinates

**Lemma D74-1 (two-support alignment penalty; PROVED).** Let `p≥2`, let `u_0,u_1` be reduced words with `α(u_i)=0` and `β(u_i)=0`, and let `w` be a word with `β(w)=0` whose raw first-level sections freely reduce to `u_0,u_1` (other sections arbitrary). Put
\[
B_i:=N_a(u_i)+(p-1)M(u_i),\qquad E_i:=N_b(w)-B_i\ge0\qquad(i=0,1).
\tag{D74-9}
\]
Let `Γ_0` be the direction sequence of the `M(u_0)` forced complement gaps for edge `e_0`, and let `T_1` be the `a/A` skeleton of `u_1`. Then
\[
M(u_0)-E_0-E_1\ \le\ \operatorname{LCS}(\Gamma_0,T_1),
\tag{D74-10}
\]
and therefore
\[
N_b(w)\ \ge\ \frac{M(u_0)+B_0+B_1-\operatorname{LCS}(\Gamma_0,T_1)}{2}.
\tag{D74-11}
\]

**Proof.**

1. **Baseline decomposition for section `0`.** Mark the `N_a(u_0)` surviving target `a/A` letters in the raw section word. They correspond to `N_a(u_0)` walk steps crossing `e_0`. The remaining walk steps lie in the gaps before, between, and after these surviving crossings. Every forced complement gap has length at least `p−1`; hence `N_b(w)≥B_0`, so `E_0≥0`. If a forced complement gap has length `>p−1`, charge at least one unit of `E_0` to it. Thus at most `E_0` of the `M(u_0)` forced complement gaps are non-shortest. At least `M(u_0)-E_0` gaps are pure complement paths of length `p−1`, each crossing `e_1` exactly once. The signs of these crossings form a subsequence of `Γ_0`.

2. **Non-surviving `e_1` crossings cost excess for section `1`.** Repeat the baseline decomposition for section `1`: its `N_a(u_1)` surviving `e_1` crossings are walk steps, its `M(u_1)` forced complement gaps each need at least `p−1` steps, and all other crossings of `e_1` (i.e., crossings not among the surviving target letters of `u_1`) occur only as extra steps beyond the shortest complement paths or in matching gaps. Each such non-surviving `e_1` crossing contributes at least `1` to `E_1=N_b(w)-B_1`. Therefore the total number of non-surviving `e_1` crossings in the whole walk is at most `E_1`.

3. **Overlap count.** Among the at least `M(u_0)-E_0` pure complement gaps for section `0`, at most `E_1` have their `e_1` crossing non-surviving for section `1`. Hence at least `M(u_0)-E_0-E_1` of these `e_1` crossings are surviving target letters of `u_1`. In chronological order, their signs form:
   - a subsequence of `Γ_0`, since they come from the forced complement gaps of section `0`;
   - a subsequence of `T_1`, since surviving letters of the reduced section `u_1` appear in the order of `T_1`.
   
   Hence their number is at most `LCS(Γ_0,T_1)`, proving (D74-10). Since `E_0+E_1=2N_b(w)-B_0-B_1`, rearranging gives (D74-11). ∎

**Remarks.**
- Lemma D74-1 remains valid if some raw section has additional freely-canceling excursions; such excursions only increase `E_0` or `E_1`.
- When `u_0,u_1` have equal baseline `B_0=B_1=B` and equal active-edge count `M_0=M`, (D74-11) reads `N_b(w)≥B+(M−LCS)/2`.
- The lemma uses full free reductions/ordered words, not abelianized section data, so it is compatible with the D41 root-swap coboundary warning.

---

## 3. Explicit obstruction family and refutation of exact two-support routing

### 3.1 The family

For any prime `p≥2` and integer `k≥1`, set
\[
u_0:=b\,a^k\,B\,A^k,\qquad u_1:=B\,A^k\,b\,a^k.
\tag{D74-12}
\]
Both words are freely reduced: in `u_0` the adjacent pairs are `b|a`, `a|a`, `a|B`, `B|A`, `A|A`, none inverse; similarly for `u_1`. Also `α(u_i)=β(u_i)=0`, so both represent elements of `G'`, and
\[
|u_0|=|u_1|=2k+2,\qquad N_a(u_0)=N_a(u_1)=2k,\qquad N_b(u_0)=N_b(u_1)=2.
\tag{D74-13}
\]
Neither word starts with `a` and ends with `A`, so (D74-8) gives
\[
M(u_0)=M(u_1)=2k,\qquad
B_0=B_1=2k+(p-1)(2k)=2pk.
\tag{D74-14}
\]

**Forced complement directions.**
- For `u_0=b\,a^k\,B\,A^k`: before each of the `k` letters `a` there is a forced `F` complement (head→tail); between consecutive `A` letters there are `k−1` forced `B` complements; the single prefix/suffix closure mismatch (first event at head, last `A` ends at tail) contributes one `B` complement, which may occur before the `F` block or after the `B` block. Hence
  \[
  \Gamma_0\in\{\,F^kB^k,\; B\,F^k\,B^{k-1}\,\}.
  \tag{D74-15}
  \]
- For `u_1=B\,A^k\,b\,a^k`: after each of the `k` `A` crossings there is a forced `B` complement (including after the last `A`, before the decoration `b`); before each of the `k` `a` letters there is a forced `F` complement (including after `b`, before the first `a`). There is no prefix/suffix mismatch (`u_1` starts with decoration at head and ends `a` at head). Hence
  \[
  \Gamma_1=B^kF^k.
  \tag{D74-16}
  \]
The `a/A` skeleton of `u_1` itself is
\[
T_1=B^kF^k.
\tag{D74-17}
\]

**LCS bound.** Comparing `F^kB^k` or `BF^kB^{k−1}` with `B^kF^k`:
- `F^kB^k` vs `B^kF^k`: a common subsequence cannot contain both an `F` before a `B` and a `B` before an `F`; at most one symbol block survives, so `L≤k`.
- `BF^kB^{k−1}` vs `B^kF^k`: one may match the initial `B` and then all `k` `F`'s (length `k+1`), or only `B`'s (length `k`), but no later `B` can match after the `F` block. So `L≤k+1`.

Thus in both cases
\[
\operatorname{LCS}(\Gamma_0,T_1)\le k+1.
\tag{D74-18}
\]

### 3.2 Lower bound

**Theorem D74-2 (exact two-support routing fails for all primes; PROVED).** For every prime `p≥2` and every `k≥1`, let `u_0,u_1` be as in (D74-12). If `w` is any word with `β(w)=0` whose first-level raw sections freely reduce to `u_0,u_1` (and arbitrary other sections), then
\[
N_b(w)\ \ge\ 2pk+\Big\lceil\frac{k-1}{2}\Big\rceil,
\tag{D74-19}
\]
and, since the four target decorations `b,B,B,b` require at least four decoration letters,
\[
\boxed{\ |w|_G=N_a(w)+N_b(w)\ \ge\ 2pk+4+\Big\lceil\frac{k-1}{2}\Big\rceil.\ }
\tag{D74-20}
\]
Consequently,
\[
|w|_G-p\max(|u_0|,|u_1|)
\ \ge\ 4-2p+\Big\lceil\frac{k-1}{2}\Big\rceil\ \longrightarrow\ \infty
\quad(k\to\infty).
\tag{D74-21}
\]
Hence no constant `C_p` can satisfy `|w|_G≤p max(|u_0|,|u_1|)+C_p` for all exact-section lifts.

**Proof.** Apply Lemma D74-1 with `M_0=2k`, `B_0=B_1=2pk`, and `LCS(Γ_0,T_1)≤k+1`. Formula (D74-11) gives
\[
2N_b(w)\ge 2k+4pk-(k+1)=4pk+k-1,
\]
hence `N_b(w)≥2pk+(k-1)/2`; since `N_b` is integer, (D74-19). Every surviving `b/B` letter of a reduced section must be produced by a decoration `a/A` of `w`; `u_0` and `u_1` each contain two `b/B` letters, and each decoration letter belongs to exactly one root coordinate, so `N_a(w)≥4`. This proves (D74-20). Subtracting `p(2k+2)=2pk+2p` gives (D74-21). ∎

**Meaning.** D72's per-section support cost alone gives only `N_b(w)≥2pk`, which is compatible with the target `2pk+2p`. The extra term `Ω(k)` is a genuine **sequence-alignment penalty**: a complement traversal of `e_0` can supply a target crossing of `e_1` only in the same orientation and in order; the opposite block orders in `Γ_0` and `T_1` allow at most `k+1` shared crossings out of `2k`.

### 3.3 These are admissible deep `K_m` classes (p=3, k=3^r)

Now fix `p=3` and `k=3^r` (`r≥1`). Write
\[
x_0:=\overline{u_0},\qquad x_1:=\overline{u_1}\in K_{2r+2}^{G'}
=\frac{(G'\cap St(2r+1))St(2r+2)}{St(2r+2)}.
\tag{D74-22}
\]

**Lemma D74-3 (admissibility and exact norms; PROVED for p=3, k=3^r).**
1. `u_0=[b,a^{p^r}]\in G'\cap St(2r+1)\setminus St(2r+2)`; hence `x_0≠0` in `K_{2r+2}^{G'}`. This is D72's explicit minimal witness for level `n=2r+2`.
2. `u_1` is the cyclic rotation of `u_0` by the prefix `x=b a^k`: writing `u_0=xy` with `y=B A^k`, one has `u_1=yx=x^{-1}u_0x`. Hence `u_1` is conjugate to `u_0`; since level stabilizers are normal, `u_1∈G'\cap St(2r+1)\setminus St(2r+2)` and `x_1≠0`.
3. The quotient norms satisfy
   \[
   |x_0|_{G_{2r+2}}=|x_1|_{G_{2r+2}}=2k+2.
   \tag{D74-23}
   \]
4. The tuple `(x_0,x_1,0,\ldots,0)` lies in `ψ(K_{2r+3})`, hence is an admissible `K_{2r+3}`-class.

**Proof.**
Parts 1–2 are immediate from D72's witnesses and conjugacy. For part 3, `u_0,u_1` give upper bounds `≤2k+2`. Let `v` be any word whose image in `G_{2r+2}` equals `x_0`. Then `v∈St(2r+1)` and `v u_0^{-1}∈St(2r+2)`. From the layer exponent formulas
\[
\alpha(St(n))=p^{\lfloor n/2\rfloor}\mathbb Z,\qquad
\beta(St(n))=p^{\lceil n/2\rceil}\mathbb Z,
\]
we get `α(v),β(v)∈p^{r+1}Z=3kZ` (because `α(u_0)=β(u_0)=0`). If either is nonzero, then `|v|≥N_a(v)+N_b(v)≥|α(v)|` or `|β(v)|≥3k>2k+2` for `k≥3`. If both vanish, then `v∈G'` (the abelianization of p-Basilica is `Z²`); its image in `K_{2r+2}` is nonzero, so `v∈G'\cap St(2r+1)\setminus St(2r+2)`. D72's exact value
\[
\mu_{2r+2}=C_{2r+2}=2p^{r}+2=2k+2
\]
gives `|v|≥2k+2`. Same for `x_1`. Part 4 follows from the odd-level description D67 (quoted as D73-18): for `n=2r+3` odd, `ψ(K_n)` consists of tuples in `K_{2r+2}^p` with equal visible `α`-class; all three displayed classes lie in the `G'`-part, so their visible `α`-class is `0`. ∎

**Distinctness note.** For `r=1` (`k=3`, `K_4`) and `r=2` (`k=9`, `K_6`), exact section recursion gives `u_1^{-1}u_0∈St(2r+1)\setminus St(2r+2)`, so `x_0≠x_1` at these levels (COMPUTATIONAL exact check). A general all-`r` distinctness proof is not needed for admissibility of the tuple `(x_0,x_1,0,…)`, but is relevant to the quotient loophole discussed in §5.

---

## 4. Finite exact diagnostics

All computations were single-threaded exact Python under `/tmp/d74` (A* over states consisting of current vertex, integer `β`, and the freely reduced section stacks in all `p` coordinates; heuristic = sum of free-group distances to the target stacks, which is admissible because each action appends one letter to one section). Goals require `β=0` and all reduced section stacks equal `(u_0,u_1,1,\ldots,1)`. The returned words were re-verified with D72's recursive `sim.sections` extractor.

| `p` | `k` | target `p(2k+2)` | exact min `|w|` | excess | `(N_a,N_b)` of minimizer | one minimizer |
|---:|---:|---:|---:|---:|---:|---|
| 3 | 1 | 12 | 14 | 2 | (4,10) | `BABBBabbabbbAB` |
| 3 | 2 | 18 | 26 | 8 | (4,22) | `BABaBBBBBabbbbbbbbbbbABBBB` |
| 3 | 3 | 24 | 38 | 14 | (4,34) | `BABaBBBBBBBBabbbbbbbbbbbbbbbbbABBBBBBB` |
| 2 | 1 | 8 | 10 | 2 | (4,6) | `ABaBabbbAB` |
| 2 | 2 | 12 | 18 | 6 | (4,14) | `ABaBBBabbbbbbbABBB` |

Each extracted reduced first-level section tuple equals `(b a^k B A^k,\ B A^k b a^k,\ 1,\ldots,1)`.

Observations (diagnostic only, not premises):
- In all five cases the exact minimum fits `4pk+2`, and the excess fits `2p(k−1)+2`; this is much larger than the rigorous lower bound (`2pk+4+⌈(k−1)/2⌉`). No formula beyond the proved lower bound is asserted or extrapolated.
- The exact minima use exactly four decorations (`N_a=4`), saturating the raw decoration lower bound; the entire excess is carried by walk steps `N_b`.
- The `p=3,k=3` search expanded about `10^6` states (single-threaded, stopped after completion); no further/heavier searches were run.

---

## 5. Relation to `RU_p`, the quotient loophole, and the cover inequality

### 5.1 What was refuted

D73 proposed as its next step extending D73-1 from one to two active `G'` coordinates with **exact** raw sections reducing to `(u_0,u_1,1,\ldots,1)` and length `≤p max(|u_0|,|u_1|)+C_p`. Theorem D74-2 refutes this for every prime `p≥2`, with explicit freely reduced `α=β=0` words. For `p=3,k=3^r`, these words even give admissible `K_{2r+3}` classes with quotient norms `2k+2`. Thus any proof of a pointwise `RU_p` must do strictly more than reroute the displayed minimal representatives.

### 5.2 Why this does not yet refute quotient `RU_p`

Recall D73's `RU_p`:
\[
\forall m\ge2,\ \forall (x_0,\ldots,x_{p-1})\in\psi(K_m),\ 
\exists w\in St_G(m-1),\ 
|w|_G\le p\max_i|x_i|_{G_{m-1}}+C_p,
\tag{D74-24}
\]
where the sections of `w` only need to represent the classes `x_i` in `K_{m-1}`, and `w` itself need not lie in `G'`. For the tuple `(x_0,x_1,0,…,0)` at `m=2r+3` (`p=3,k=3^r`), a lift `w∈St(2r+2)` could have first-level raw sections `s_i` with
\[
s_i\in St(2r+1),\qquad \bar s_i=x_i\in K_{2r+2}=St(2r+1)/St(2r+2),
\tag{D74-25}
\]
so its free reduction need not equal the displayed `u_i`; it may differ by an element of `St(2r+2)`. Also `w∈St(2r+2)` has `β(w)∈p^{r+1}Z=3kZ`, not necessarily `0`.

Some restrictions survive under the tight budget `L_w:=p(2k+2)+C_3=6k+6+C_3`:
- If `s_i∈G'` and `x_i≠0`, then D72's layer letter bound gives
  \[
  N_a(s_i)\ge 2p^{r}=2k,\qquad N_b(s_i)\ge2.
  \tag{D74-26}
  \]
  Also, if `w` is in the zero-winding branch and D72 support cost applies to `s_i`, then
  \[
  N_b(w)\ge N_a(s_i)+(p-1)M(s_i)\ge 3N_a(s_i)-4.
  \]
  Since `|w|=N_a(w)+N_b(w)` and `N_a(w)≥N_b(s_0)+N_b(s_1)≥4`, budget `6k+6+C_3` forces `N_a(s_i)≤2k+(2+C_3)/3` up to the special `M=N_a−2` adjustment. Thus any successful zero-winding lift must use **near-minimal** `G'` representatives with `N_a=2k+O(C_3)`.
- If `s_i∉G'`, then `α(s_i)` or `β(s_i)` is a nonzero multiple of `p^{r+1}=3k`, giving `N_a(s_i)≥3k` or `N_b(s_i)≥3k`. This is not by itself impossible under budget `≈6k`, but severely restricts both active sections and the inactive coordinate.

The remaining gap is the **order** of the surviving `a/A` letters in alternative representatives `s_0,s_1∈St(2r+1)` congruent to `u_0,u_1 mod St(2r+2)` (and the nonzero-winding branch `β(w)=±3k,±6k,…`). If every near-minimal representative has complement direction sequences separated as in (D74-15)–(D74-17) up to `O(C_3)` edits, Lemma D74-1 would extend to a true refutation of `RU_3` with any fixed `C_3`. If some alternative representatives can be chosen aligned (e.g. both with skeleton `a^kA^k`) at `O(1)` extra cost, the alignment obstruction can be bypassed and `RU_p` may survive on these tuples.

### 5.3 Cover inequality remains open

Even a refutation of pointwise `RU_p` on the sparse family `(x_0,x_1,0,…)` would not by itself refute the weaker D73-4 lift-cover inequality
\[
\#\{t\in\psi(K_m):\Lambda_m(t)\le Cp^{m-1}\}\ge|K_m|\,p^{-o(p^{m-1})}.
\tag{D74-27}
\]
At level `2r+3`, the number of rotations/subfamilies of (D74-12) is at most polynomial in `k` (exponentially small compared with `|K_{2r+3}|`), so these bad tuples are measure-zero for entropy. Proving cover saturation requires either a positive-density version of the mismatch obstruction or an upper construction covering almost all tuples. Neither is proved here.

### 5.4 Coefficient sensitivity and D73-4

D73-4 showed that any coefficient `K_p>1` replacing `p` in `RU_p` iterates to `K_p^m` and ruins fixed-radius saturation; the coefficient must be exactly `p`. Theorem D74-2 shows that on the exact-section subclass the natural coefficient itself fails by a linear term, not by a constant factor; hence approximation `(1+ε)p` is not the issue on this family. In quotient form, escape can only come from representative/winding freedom, not from a softer multiplicative constant.

---

## 6. Cross-route transfer implications

1. **Route C C-MH1′.** D72's support-cost lower bound and D73-4's conditional closure remain intact. D74 removes a plausible direct proof route to `RU_p` (exact-section extension of D73-1) and identifies the exact obstruction as **orientation/order mismatch of forced complement traversals**. It does not close or refute kernel-ball entropy saturation (D67-6); that remains OPEN, with D73-4 still the exact sufficient cover target.
2. **Reusable two-support alignment criterion.** Lemma D74-1 is a general cyclic-root routing criterion: whenever a closed `β`-walk realizes two sections, the forced complement direction sequence of one section and the edge skeleton of the other can share at most their LCS; all remaining required crossings/complements contribute excess. This applies to any cyclic-root wreath recursion (`p`-Basilica, `Bas_s(O_m)`, cyclic-root `C_p` towers), not just the displayed words.
3. **Route B kernel girth/product sums.** The same LCS/bookkeeping lower bound constrains short kernel words in two root coordinates: a candidate short relation whose two active sections have opposite `a/A` block orders must pay additional walk steps. The bound is route-local in its explicit target words but transferable as a template for two-coordinate kernel-word bounds.
4. **Route C-MH2b / tree-aligned product cubes.** Product-cube lifts require simultaneous control of several coordinates; D74-1 quantifies a new multi-coordinate obstruction (order alignment) beyond single-coordinate support cost. Any multi-coordinate budget proof must include an alignment/sharing term, not just letter counts.
5. **Route D / U1–U3 matched-cost lifting.** D74 illustrates a general warning already present in D70/D69: sufficient per-coordinate costs cannot simply be maxed or summed; simultaneous realization has an alignment constraint. The LCS inequality is a reusable form of such a constraint for cyclic-root section codes.
6. **D41 root-swap and D72 quotient audit.** The obstruction uses full freely reduced section words (ordered letters), never the abelianized section tree; the two words `u_0,u_1` are even conjugate/cyclic rotations, so abelianized or cyclic-invariant data alone would not separate them. The quotient distinction `K_{n}^{G'}` vs actual `G'`-words (D72/D73) is exactly what creates the remaining loophole in §5.2.

---

## 7. Exact open remainder and one next step

**Proved here.**
- Exact two-coordinate routing formulation on `C_p` (event-vertex table, cost, forced complement directions).
- Lemma D74-1: alignment-penalty lower bound `M(u_0)-E_0-E_1≤LCS(Γ_0,T_1)` and its cost consequence (D74-11).
- Theorem D74-2: exact two-support routing `|w|≤p max(|u_0|,|u_1|)+C_p` is **REFUTED** for every prime `p≥2` by the family `u_0=b a^k B A^k`, `u_1=B A^k b a^k`, with linear excess `≥4-2p+⌈(k-1)/2⌉`.
- Lemma D74-3: for `p=3,k=3^r`, the obstruction words yield nonzero admissible classes `x_0,x_1∈K_{2r+2}^{G'}` with exact quotient norms `2k+2`, and `(x_0,x_1,0,…)∈ψ(K_{2r+3})`; `x_0≠x_1` checked for `r=1,2`.
- Finite exact minima for `(p,k)=(3,1),(3,2),(3,3),(2,1),(2,2)` (table above; computational only).

**Open.**
1. **Quotient-level `RU_p`.** Decide whether `(x_0,x_1,0,…)` at `p=3,k=3^r,m=2r+3` admits a lift of length `≤6k+6+C` using representatives `s_i≡u_i mod St(2r+2)` other than the displayed `u_i`, or with nonzero winding `β(w)`. This is the exact remaining obstruction to refuting `RU_3`; it is not decided by D74-2.
2. **Near-minimal representative classification.** For `u_0=[b,a^{p^r}]` and its rotation `u_1`, classify all `v∈G'∩St(2r+1)` with `\bar v=x_i` and `N_a(v)≤2k+O(1)` (and all non-`G'` representatives with `α(v)` or `β(v)=±3k`), and determine their `a/A` skeleton / complement-direction sequence. This is the missing input for applying Lemma D74-1 modulo the kernel.
3. **Cover inequality (D74-27)** remains OPEN regardless; sparse obstructions do not affect `q_m(Cp^{m-1})=p^{-o(p^{m-1})}`.
4. **Constant-fraction H2** remains stronger (requires summable deficits); nothing here changes that.

**One next step.** Prove (or find a counterexample to) the following **near-minimal rigidity statement** at `p=3`: for `r≥1`, `k=3^r`, every reduced word `v∈G'` representing the class `x_0` or `x_1` in `K_{2r+2}` with `N_a(v)≤2k+M_0` (fixed `M_0`) has its surviving `a/A` skeleton equal, up to `O(M_0)` edits, to `a^kA^k` (for `x_0`) or `A^ka^k` (for `x_1`), and hence its forced complement direction sequence has LCS at most `k+O(M_0)` with the other's skeleton. If true, Lemma D74-1 extends modulo `St(2r+2)` and refutes pointwise `RU_3`; if false, the alternative aligned representatives explicitly show how quotient `RU_p` escapes the exact-section obstruction.

---

## 8. Adversarial audit

1. **Conventions.** All routing uses (D74-6). For `p=2` this is the paper-convention swap of C22/C31/C35/C38; all displayed p=2 words were verified with the same `sim.sections` extractor used in D72. No formula mixes conventions.
2. **D72 Support Cost applicability.** D74-1 uses D72 only for words `w` with `β(w)=0`, as required by D72. The raw-section free reductions are marked; gaps between surviving target letters freely reduce to the identity, so their net edge exponent is zero and complement lower bounds apply. Extra excursions only increase excess variables `E_i`.
3. **Decorations and target event vertices.** The forced complement counts `M(u_0)=M(u_1)=2k` were checked directly from the target event sequences, including the decoration-triggered moves (`u_0` starts with `b`; `u_1` has `A^k b a^k`). They agree with D72's formula (D74-8).
4. **Prefix/suffix choice.** For `u_0`, the start/end mismatch gives exactly one extra `B`-oriented complement path, which can appear before the `F^k` block or after the `B^{k−1}` block; these are the two cases in (D74-15). Splitting the complement path across prefix and suffix does not create a third sign order because the complement path crosses `e_1` at most once. For `u_1` there is no prefix/suffix mismatch because the first event is at the head vertex and the last `a` ends at the head vertex.
5. **LCS sign convention.** Forward complement traversal of `e_0` crosses `e_1` forward, appending `a`; backward appends `A`. The target skeleton `T_1` of `u_1=B A^k b a^k` is `A^k a^k`. The LCS bounds `≤k` and `≤k+1` are exact for these binary block words; no hidden monotonicity assumption.
6. **Non-surviving crossing accounting.** Any `e_1` crossing not among the `2k` surviving target letters of `u_1` is either in a matching gap or is extra beyond the length-`(p−1)` complement path in a mismatch gap; on a cycle, a zero-net-`e_1` path from tail to head that crosses `e_1` must still traverse the complement and has length at least `(p−1)+(number of e_1 crossings)`. Hence each such crossing contributes at least `1` to `E_1`. The same argument bounds non-pure `e_0` complement gaps by `E_0`.
7. **Exact-section lower bound vs quotient `RU_p`.** The report explicitly separates the refuted exact-section statement from quotient `RU_p`. Lemma D74-3 shows the obstruction words occur as minimal representatives of genuine admissible `K_m` classes, but alternative `St(2r+2)`-coset representatives and nonzero winding are not excluded. No claim is made that `RU_p` itself is refuted.
8. **Distinctness claim scope.** `x_0≠x_1` is only reported for `r=1,2` from exact depth checks. Admissibility of `(x_0,x_1,0,…)` does not require distinctness; no all-`r` distinctness assertion is used in any proof.
9. **Finite diagnostics.** The A* minima are exact at the stated small parameters only; they use the same free-reduction target model. They are not used as premises of Theorem D74-2 or Lemma D74-3 and are not extrapolated.
10. **D73 coefficient audit.** The lower bound is linear beyond `p max`; it concerns the exact coefficient `p` in the exact-section model. The D73-4 conditional theorem remains valid under its stated quotient hypothesis, and no reopening of D72's `λ/H_lift` closure or D73's quotient audit is claimed.
11. **No overclaim.** Full quotient `RU_p`, the cover inequality (D74-27), kernel-ball saturation D67-6, and C-MH2a/b remain OPEN. The only refutation is of the exact two-support routing target (D74-7), for which a rigorous all-prime counterexample family is provided.

---

## 9. Reproducibility note

Temporary single-threaded scripts under `/tmp/d74` (not in the repository; no shared docs touched): `search_two.py` (level BFS exact routing), `astar_two.py` (A* exact shortest lift with admissible free-group-distance heuristic). All runs were single-threaded and time-capped; no GAP, no parallel processes, no web search. The returned minimizers were cross-checked with `/tmp/d72/sim.py`'s `sections()` routing.
