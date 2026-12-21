# Route D75 report: representative freedom, aligned spellings, and quotient RU₃ on the D74 obstruction pair (2026-12-21)

Scope: single focused main-track Route D75 agent on universal gate **C-MH1′**, attacking the near-minimal representative rigidity proposed by D74 for the two-support pair `(x0,x1)` at p=3, k=3^r. Read `docs/route_recovery_plan_2026-12-20.md` (Route C C-MH1′), `docs/strategic_research_frame_2026-12-20.md`, `docs/cross_route_transfer_matrix.md`, `docs/proof_ledger.md` rows D67/D72/D73/D74, and reports D72/D73/D74. Only this report was written; no shared doc, `main.tex`, or `ROUTE1.md` edited. Light single-threaded exact Python under `/tmp/d75` only (no GAP, no parallel processes, no web search; literature status is taken from the tick brief and D67/D72/D73/D74).

Labels: **PROVED** / **PROVED UNDER HYPOTHESIS** / **COMPUTATIONAL** / **COMPUTATIONAL CERTIFICATE** / **REFUTED** / **OPEN**.

---

## 0. Executive summary

1. **Exact representative freedom and winding constraints for the D74 tuple (PROVED audit).** For p=3, k=3^r, m=2r+3, let `w∈St(2r+2)` project to the admissible `K_{2r+3}` class whose ψ-image is `(x0,x1,0)` in `K_{2r+2}³`. Its raw root sections `s_i∈St(2r+1)` satisfy `s_i = g_i h_i` with `g_i∈G'∩St(2r+1)` representing `x_i` (or `1` for i=2) and `h_i∈St(2r+2)`. Hence
   \[
   \alpha(s_i),\beta(s_i)\in p^{r+1}\mathbb Z=3k\mathbb Z,\qquad
   \beta(w)=3\alpha(s_i)\in9k\mathbb Z,\qquad
   \alpha(w)=\sum_i\beta(s_i)\in3k\mathbb Z .
   \tag{D75-1}
   \]
   The `β(w)∈9kZ` bound strengthens D74 §5.2 (`β(w)∈3kZ`): any nonzero winding has `N_b(w)≥9k>6k+6+C` for large `k`, so any fixed-budget counterexample must have `β(w)=0`, `α(s_i)=0`. Remaining representative freedom is: (i) free-word re-spellings of the same group element; (ii) multiplication by `St(2r+2)` (nontrivial such elements have length at least `λ_{2r+3}=3k`); (iii) sections with `β(s_i)≠0` multiple of `3k` and corresponding nonzero `α(w)`; (iv) nonzero `α(w)∈3kZ` from invisible pieces. A quotient-RU₃ violation on this tuple would require that no such `w` of length `≤6k+6+C` exists for arbitrary fixed `C`. **It does exist with `C=2`.**

2. **Exact commuting-support identity and reversed-skeleton spellings (PROVED).** Let `x=b a B`. Its sections are `(a b A,1,...,1)`, so `x^k=b a^k B` is supported on coordinate 0 and `A^k=(1,...,1,B^k)` on coordinate p−1. These commute for every `p≥2,k≥1`, giving
   \[
   u_0=b\,a^k B A^k = A^k b\,a^k B=:v_0
   \quad\text{in }G,
   \tag{D75-2}
   \]
   and similarly (by identical section calculations)
   \[
   u_1=B A^k b\,a^k = a^k B A^k b=:v_1
   \quad\text{in }G.
   \tag{D75-3}
   \]
   All four words are freely reduced of length `2k+2`. Their `a/A` skeletons are reversed: `u0` has `a^kA^k`, `v0` has `A^ka^k`; `u1` has `A^ka^k`, `v1` has `a^kA^k`. Thus even for the **same exact group elements**, both block orders occur at minimal length. Consequently D74's proposed near-minimal skeleton rigidity/LCS conclusion is **REFUTED**: for `v0`, the forced complement direction sequence is `Γ(v0)=B^kF^k=A^ka^k`, which equals the skeleton `T(u1)=A^ka^k` of `u1`; the LCS is `2k`, not `k+O(M_0)`. Allowing "O(1) block reversals" does not save the argument: one block reversal flips the order and changes the LCS by `k`.

3. **Explicit short quotient lift on the D74 pair (PROVED).** For every prime `p≥2` and `k≥1`, the freely reduced word
   \[
   W_{p,k}:=B^{p-2}\,A\,B^{pk}\,a\,B\,a\,b^{pk}\,A\,b^{p-1}
   \tag{D75-4}
   \]
   has length `p(2k+2)+2` and its raw root sections freely reduce to
   \[
   (v_0,\ u_1,\ 1,\ldots,1).
   \tag{D75-5}
   \]
   For `p=3,k=3^r`, using `v0=u0` in `G`, `W_{3,k}∈G'∩St(2r+2)\setminus St(2r+3)` and its class in `K_{2r+3}^{G'}` has ψ-image `(x0,x1,0)`, with
   \[
   |W_{3,k}|_G=3(2k+2)+2=3\max(|x_0|_{G_{2r+2}},|x_1|_{G_{2r+2}})+2.
   \tag{D75-6}
   \]
   Thus **quotient RU₃ holds on the D74 tuple with additive constant 2**; the D74 pair is **not** a quotient-RU₃ counterexample. Indeed `W_{3,k}` has actual group sections `(u0,u1,1)`, so even the group-section (spelling-independent) exact lift obeys the bound.

4. **D74-2 remains literally true but is spelling-sensitive (PROVED audit).** The word `W_{3,k}` has raw section 0 freely reducing to `v0`, not to the free word `u0`. Hence it does not contradict D74-2, whose premise fixes the two displayed free-word spellings. The penalty in D74 is a syntactic free-word phenomenon, not an invariant of sections as group elements or of quotient classes.

5. **Finite exact diagnostics (COMPUTATIONAL).** A* shortest-lift searches for the aligned spelling pair `(v0,u1)` give exact minima:
   - `p=3`: `k=1,2,3` minima `14,20,26 = 6k+8 = 3(2k+2)+2` (versus D74 raw-word minima `14,26,38`);
   - `p=2`: `k=1,2` minima `10,14 = 2(2k+2)+2`;
   - `p=5`: `k=1` minimum `22 = 5(2k+2)+2`.
   Section formula (D75-5) was also checked for `p=2,3,5,7` and `k=1,2,3`. Finite data are diagnostics only; the all-`k` statements follow from the symbolic proof in §3.

6. **Open remainder.** Global pointwise `RU_p` and the D73-4 cover inequality remain **OPEN**; D74's pair no longer provides a quotient obstruction. The exact next target is a spelling-flexible, group-level two-support routing theorem (or a genuine non-alignable pair where every budget-admissible group spelling fails).

---

## 1. Definitions, quotient setting, and representative freedom

### 1.1 Conventions — VERIFIED

Use D74's conventions throughout:
\[
a=(1,\ldots,1,b),\qquad b=(1,\ldots,1,a)\sigma,\qquad \sigma=(0\,1\cdots p-1),
\tag{D75-7}
\]
with `α(a)=1, β(a)=0, α(b)=0, β(b)=1`, and right-multiplication routing as in D72/D73/D74 (`A=a^{-1}, B=b^{-1}`). Then `G/G'≅Z²` via `(α,β)`, so `G'=ker α∩ker β`. For `w∈St(1)`, its root sections satisfy
\[
\alpha(s_0)=\cdots=\alpha(s_{p-1})=t,\quad \beta(w)=p t,\quad \sum_i\beta(s_i)=\alpha(w).
\tag{D75-8}
\]
At `p=2` this is the paper-convention swap of C22/C31/C35/C38; all formulas here use (D75-7) and no comparison mixes them.

### 1.2 The D74 classes and quotient-RU₃ lift requirements

Fix `p=3`, `r≥1`, `k=3^r`. Let
\[
u_0=b\,a^k B\,A^k,\qquad u_1=B\,A^k b\,a^k,
\tag{D75-9}
\]
and let `x0,x1∈K_{2r+2}^{G'}` be their classes mod `St(2r+2)`. By D74-3 (and D72),
\[
u_0,u_1\in G'\cap St(2r+1)\setminus St(2r+2),\qquad
|x_0|_{G_{2r+2}}=|x_1|_{G_{2r+2}}=2k+2,
\tag{D75-10}
\]
and `(x0,x1,0)∈ψ(K_{2r+3})` is admissible (`m=2r+3` odd).

A lift `w∈St(2r+2)` of this `K_{2r+3}` class has raw first-level sections `s_0,s_1,s_2∈St(2r+1)` whose classes in `K_{2r+2}=St(2r+1)/St(2r+2)` equal `x0,x1,0`. Therefore there exist `g_0∈G'∩St(2r+1)` representing `x0`, `g_1∈G'∩St(2r+1)` representing `x1`, and `h_i∈St(2r+2)` such that
\[
s_i=g_i h_i\quad(i=0,1),\qquad s_2=h_2\in St(2r+2).
\tag{D75-11}
\]
Using `α(St(2r+2))=p^{r+1}Z=3kZ`, `β(St(2r+1))=p^{r+1}Z=3kZ`, and `α(g_i)=β(g_i)=0`, we obtain
\[
\alpha(s_i),\beta(s_i)\in3kZ\quad(i=0,1,2).
\tag{D75-12}
\]
Combining with (D75-8):
\[
t=\alpha(s_i)\in3kZ,\qquad
\beta(w)=3t\in9kZ,\qquad
\alpha(w)=\sum_i\beta(s_i)\in3kZ.
\tag{D75-13}
\]
In particular, if `β(w)≠0`, then `|β(w)|≥9k`, so `N_b(w)≥9k`. Since `N_a(w)≥0`, for the RU₃ budget `|w|≤6k+6+C` this is impossible once `3k>6+C`. Thus for all sufficiently large `r` every budget-admissible lift has `β(w)=0`, `t=0`, and therefore `α(s_i)=0` for all i.

**Representative freedoms that remain.** Under `β(w)=0` and budget `6k+6+C`:
1. **Free-word re-spelling of the same section element.** Raw section free reductions can be any reduced words representing `g_i∈G'`, not only `u_i`. Our `v0=u0`, `v1=u1` in (D75-2)–(D75-3) realize this with zero extra length.
2. **`St(2r+2)` perturbation.** Multiplying a representative by a nontrivial `h∈St(2r+2)`; any such element has word length at least `λ_{2r+3}=3k` (D72), though cancellations with `g_i` are not a priori excluded.
3. **Non-`G'` sections with nonzero `β(s_i)`.** Since `α(s_i)=0`, `β(s_i)` can be a nonzero multiple of `3k`; `α(w)=Σβ(s_i)` then is nonzero in `3kZ`. This uses `N_a(w)≥Σ|β(s_i)|≥3k` and leaves `N_b(w)≤3k+6+C`.
4. **Nonzero `α(w)` with `β(w)=0`.** This is included in item 3; `w` then is not in `G'`.

A **quotient-RU₃ counterexample on this tuple** would require that for every fixed `C` no word `w∈St(2r+2)` with section classes `(x0,x1,0)` has length `≤6k+6+C`. Our explicit `W_{3,k}` in §3 has length `6k+8` and is in `G'`, so it refutes any such counterexample claim.

---

## 2. Commuting supports, alternative reduced spellings, and refutation of near-minimal rigidity

### 2.1 Exact identities

**Lemma D75-1 (support-commutation identities; PROVED for every `p≥2,k≥1`).** In the p-Basilica group with convention (D75-7):
\[
b\,a^k B = (a\,b^k A,1,\ldots,1),\qquad A^k=(1,\ldots,1,B^k),
\tag{D75-14}
\]
and hence
\[
b\,a^k B\,A^k = A^k\,b\,a^k B
\quad\text{and}\quad
B\,A^k b\,a^k = a^k B\,A^k b
\quad\text{as elements of }G.
\tag{D75-15}
\]

**Proof.** Let `x=b a B`. Direct routing gives `x=(a b A,1,...,1)`. Since `x` fixes the root, `x^k` has sections `( (a b A)^k,1,...,1) = (a b^k A,1,...,1)` using `(a b A)^k=a b^k A`. On the other hand, `(b a B)^k=b a^k B` by canceling `B b` at each junction. Thus `b a^k B=x^k=(a b^k A,1,...,1)`. Also `A=a^{-1}=(1,...,1,B)`, so `A^k=(1,...,1,B^k)` at coordinate `p−1`. Because both are root-fixing and supported on distinct coordinates `0` and `p−1` (distinct also for p=2), they commute in the base group of the wreath product. This gives the first identity in (D75-15). For the second, compute sections of `u1=B A^k b a^k`:
\[
(1,\ldots,1,B^k,b^k)
\tag{D75-16}
\]
(free reduced; coordinates `p−2,p−1`), and the same calculation for `v1=a^k B A^k b` gives the same tuple `(1,...,1,B^k,b^k)`; since both fix the root, `u1=v1`. ∎

**Corollary D75-2 (skeleton reversal at minimal length; PROVED).** The four words
\[
u_0=b\,a^k B A^k,\quad v_0=A^k b\,a^k B,\quad
u_1=B A^k b\,a^k,\quad v_1=a^k B A^k b
\tag{D75-17}
\]
are freely reduced of length `2k+2`, with `(N_a,N_b)=(2k,2)`, and represent exactly two group elements: `u0=v0` and `u1=v1`. Their `a/A` skeletons are:
\[
T(u_0)=a^kA^k,\quad T(v_0)=A^ka^k,\quad
T(u_1)=A^ka^k,\quad T(v_1)=a^kA^k.
\tag{D75-18}
\]
Thus both classes `x0=[u0]` and `x1=[u1]` in `K_{2r+2}^{G'}` have near-minimal (indeed minimum-length) reduced representatives with **both** block orders `a^kA^k` and `A^ka^k`.

### 2.2 The D74 alignment penalty vanishes on genuine aligned spellings

Recall D74's forced complement direction sequence `Γ` with `F↔a`, `B↔A`. For a reduced target word `u∈G'`, scan its target events; between events whose start/end vertices mismatch, a shortest complement traversal is forced (`F` from head to tail, `B` from tail to head), and the chronological sequence is `Γ(u)`.

- For `v0=A^k b a^k B`: `A^k` gives `k−1` forced `B` gaps between `A`'s; after the last `A` (end at tail) the decoration `b` needs head, giving one more `B`; after `b` the first `a` needs tail, giving one `F`; between `a`'s there are `k−1` `F`'s. There is no prefix/suffix mismatch (start/end both head). Hence
  \[
  \Gamma(v_0)=B^k F^k = A^k a^k.
  \tag{D75-19}
  \]
- For `u1=B A^k b a^k`, D74 computed
  \[
  T(u_1)=A^k a^k=B^kF^k,\qquad \Gamma(u_1)=B^kF^k.
  \tag{D75-20}
  \]

Therefore for the pair `(v0,u1)`:
\[
\operatorname{LCS}\big(\Gamma(v_0),\,T(u_1)\big)=2k.
\tag{D75-21}
\]
The `Ω(k)` alignment penalty of D74-1 is entirely absent. The same holds for `(u0,v1)` since `T(v1)=a^kA^k` and `Γ(u0)` contains `F^kB^k` with LCS `2k`.

**Refutation of D74's proposed near-minimal rigidity (REFUTED).** D74 §7 proposed: every reduced `v∈G'` representing `x0` with `N_a(v)≤2k+M_0` (fixed `M_0`) has skeleton equal, up to `O(M_0)` edits, to `a^kA^k`, and hence `Γ` has LCS at most `k+O(M_0)` with the other section's skeleton. This is false already for the exact element `u0`: `v0=A^k b a^k B` has `N_a(v0)=2k`, `|v0|=|u0|=2k+2`, represents the same element of `G'` and hence the same class `x0`, and has skeleton `A^ka^k` whose LCS with `a^kA^k` is only `k` (requires `k` letter moves or one block reversal). More importantly, the **conclusion** about LCS fails by `k`: `Γ(v0)` and `T(u1)` have LCS `2k`. Thus even if a formulation allows one block reversal, it cannot imply D74's claimed LCS upper bound. The same occurs for `x1` via `v1`.

---

## 3. An explicit short lift on the D74 tuple

**Theorem D75-3 (aligned lift formula; PROVED for every `p≥2,k≥1`).** Define
\[
W_{p,k}:=B^{p-2}\,A\,B^{pk}\,a\,B\,a\,b^{pk}\,A\,b^{p-1}.
\tag{D75-22}
\]
Then:
1. `W_{p,k}` is freely reduced of length
   \[
   |W_{p,k}|=(p-2)+1+pk+1+1+1+pk+1+(p-1)=p(2k+2)+2.
   \tag{D75-23}
   \]
2. `α(W_{p,k})=β(W_{p,k})=0`, so `W_{p,k}∈G'`.
3. Its `p` raw root sections freely reduce to
   \[
   (v_0,\ u_1,\ 1,\ldots,1),
   \tag{D75-24}
   \]
   where `v0=A^k b a^k B` and `u1=B A^k b a^k`.

**Proof.** Track the section tuple `S=(S_0,...,S_{p-1})` under right multiplication using
\[
T_b(S)=(S_1,\ldots,S_{p-1},S_0 a),\qquad
T_B(S)=(S_{p-1}A,S_0,\ldots,S_{p-2}),
\]
with `A` appending `B` to `S_{p-1}`. Two standard consequences are
\[
T_B^{p}(S)=(S_0A,\ldots,S_{p-1}A),\qquad
T_b^{p-1}(S)=(S_{p-1},\ S_0a,\ S_1a,\ldots,S_{p-2}a).
\tag{D75-25}
\]
Starting from the identity tuple:

- After `B^{p-2}`: coordinates `0..p−3` contain `A`, coordinates `p−2,p−1` are `1` (for p=2 this step is empty).
- After `A`: coordinate `p−2` is `1`, coordinate `p−1` is `B`, earlier coordinates are `A`.
- After `B^{pk}`: since `T_B^{pk}` appends `A^k` to every coordinate, the tuple is
  \[
  (\underbrace{A^{k+1},\ldots,A^{k+1}}_{p-2\text{ coords}}, A^k, B A^k).
  \]
- After `a`: coordinate `p−1` becomes `B A^k b`.
- After `B`:
  \[
  (B A^k b A,\ \underbrace{A^{k+1},\ldots,A^{k+1}}_{p-2\text{ coords}},\ A^k).
  \]
- After `a`: coordinate `p−1` becomes `A^k b`.
- After `b^{pk}` (appends `a^k` to every coordinate):
  \[
  (B A^k b A a^k,\ \underbrace{A,\ldots,A}_{p-2\text{ coords}},\ A^k b a^k),
  \]
  using `A^{k+1}a^k=A`.
- After `A`: coordinate `p−1` becomes `A^k b a^k B`.
- Finally applying `T_b^{p-1}` gives
  \[
  \big(A^k b a^k B,\ (B A^k b A a^k)a,\ Aa,\ldots,Aa\big)
  = \big(v_0,\ B A^k b A a^{k+1},\ Aa,\ldots,Aa\big).
  \]
  Free reduction gives `v0`, `B A^k b a^k=u1`, and `1` in every remaining coordinate. This proves (D75-24). The exponent checks for `α,β` are immediate from (D75-22): `α` has `-1+1-1+1=0`, and `β` has `-(p-2)-pk-1+pk+(p-1)=0`. ∎

**Corollary D75-4 (quotient RU₃ with constant 2 on the D74 tuple; PROVED).** Let `p=3` and `k=3^r` (`r≥1`). Then
\[
W_{3,k}=B\,A\,B^{3k}\,a\,B\,a\,b^{3k}\,A\,b^2
\tag{D75-26}
\]
is freely reduced of length `6k+8`, lies in `G'∩St(2r+2)\setminus St(2r+3)`, and its class in `K_{2r+3}^{G'}` maps under `ψ` to `(x0,x1,0)`. Therefore there is a lift of `(x0,x1,0)` of length
\[
6k+8=3(2k+2)+2=3\max_i|x_i|_{G_{2r+2}}+2.
\tag{D75-27}
\]

**Proof.** By Theorem D75-3 and `v0=u0` in `G`, the actual group sections of `W_{3,k}` are `(u0,u1,1)`. Both `u0,u1∈St(2r+1)` by D74-3, and `W` fixes the root (`β(W)=0`), so `W∈St(2r+2)`. Since `u0∉St(2r+2)`, `W∉St(2r+3)`. Also `α(W)=β(W)=0` so `W∈G'`; hence `[W]∈K_{2r+3}^{G'}=((G'∩St(2r+2))St(2r+3))/St(2r+3)` is nonzero. Its first-level section classes in `K_{2r+2}` are `(x0,x1,0)`, so this is the admissible `K_{2r+3}` tuple of D74-3. The length formula is (D75-23) at `p=3`. ∎

**Remarks.**
- `W_{3,k}` is in `G'` and has zero `α`- and `β`-winding, so it also bypasses the nonzero-winding branch entirely. In fact it shows the **group-section** tuple `(u0,u1,1)` admits a lift of length `3max|x_i|+2`, not merely the quotient classes.
- D74-2 is not contradicted: the raw section 0 of `W_{3,k}` reduces to the free word `v0=A^k b a^k B`, not to the free word `u0=b a^k B A^k`, although `v0=u0` in `G`. The D74 exact-section lower bound is therefore a statement about two selected free-word spellings, not about their section elements or quotient classes.
- Formula (D75-22) works for every prime `p` and `k`; for `k=p^r` the same depth argument makes `(u0,u1,0,…,0)` admissible in `ψ(K_{2r+3})` at general `p` as well, with lift length `p(2k+2)+2`. The p=3 case stated above is the one required here; the general section identity was proved above and checked computationally for `p=2,3,5,7`.

---

## 4. Finite exact diagnostics

All computations were single-threaded exact Python under `/tmp/d75`, using `/tmp/d72/sim.py` for section extraction and `/tmp/d74/astar_two.py` (A* with free-group-distance heuristic) for shortest raw-section lifts. They are light (largest A* expansion 8172 states at `p=5,k=1`) and are diagnostics only.

### 4.1 Shortest lifts for aligned spelling pair `(v0,u1)`

Targets `v0=A^k b a^k B`, `u1=B A^k b a^k`, with exact free-reduction requirement on all coordinates.

| `p` | `k` | budget `p(2k+2)` | exact min `|w|` | excess | expected `p(2k+2)+2` |
|---:|---:|---:|---:|---:|---:|
| 3 | 1 | 12 | 14 | 2 | 14 |
| 3 | 2 | 18 | 20 | 2 | 20 |
| 3 | 3 | 24 | 26 | 2 | 26 |
| 2 | 1 | 8 | 10 | 2 | 10 |
| 2 | 2 | 12 | 14 | 2 | 14 |
| 5 | 1 | 20 | 22 | 2 | 22 |

The `p=3` raw-word D74 targets `(u0,u1)` had minima `14,26,38` at `k=1,2,3` (D74 §4); replacing `u0` by its equal group word `v0` reduces the exact minima at `k=2,3` to `20,26`, matching (D75-27). At `k=1,2,3` for `p=3` the A* minimizer is exactly the word (D75-26) up to equivalent geodesic choice. The values are not used as premises of Theorem D75-3 or Corollary D75-4.

### 4.2 Section formula checks

Formula (D75-24) was checked directly with exact raw section extraction and free reduction for `p=2,3,5,7` and `k=1,2,3`; all matched `(v0,u1,1,…,1)`. The formula was also checked at `p=3` for `k=9,27`, and the depth membership `W_{3,k}∈St(2r+2)` was checked exactly at `r=1,2`. All are corroboration; the general proof is in §3.

---

## 5. Cross-route transfer and audits

1. **Route C C-MH1′.** The D74 obstruction pair is neutralized: quotient RU₃ holds on it with additive constant 2 (Corollary D75-4). Global pointwise `RU_p`, D73-4's lift-cover inequality, and D67-6 kernel-ball entropy saturation remain **OPEN**; C-MH2a/b are unchanged. The main structural lesson is that free-word exact-section routing problems are not group-invariant; quotient RUₚ must allow arbitrary reduced spellings of section elements.
2. **D41 audit (ordered full words).** The identities (D75-2)–(D75-3) are exact ordered-word/wreath-recursion identities respecting commuting supports; no abelianized section data is used as an invariant. Indeed abelianization would not distinguish the two skeletons, while ordered words do.
3. **D72 quotient-level reading.** The quotient target is sections classes in `K_{2r+2}`, and `W_{3,k}` is an actual element of `G'∩St(2r+2)` whose actual root sections are `(u0,u1,1)`. No conflation of actual `G'`-words with quotient geodesics occurs. The constraints (D75-12)–(D75-13) sharpen D74's winding bound from `3k` to `9k`.
4. **D73 coefficient sensitivity / actual-vs-quotient caveat.** The lift (D75-27) uses coefficient exactly `3` in `3(2k+2)+2`; it does not use a larger multiplicative coefficient. The additive `+2` is harmless and gives `C₃=2` on this family. The D73 actual-vs-quotient geodesic caveat is not reopened; `|x_i|_{G_{2r+2}}=2k+2` is D74's proven value and `v0,u0` both witness it at exact length.
5. **D74 alignment lemma scope.** Lemma D74-1 and Theorem D74-2 remain valid for their stated fixed free-word targets. What is refuted is their use as a quotient/group obstruction and D74 §7's near-minimal skeleton rigidity. The alignment penalty depends on the chosen free-word representative, and the same group element has minimal spellings with `Γ` aligned (`LCS=2k`).
6. **Reusable warning for Routes B/C/D and U1–U3.** Any ordered-word/LCS or burst-defect lower bound phrased on fixed reduced words must be audited for free-group representative ambiguity and commuting-support identities. Our `W_{p,k}` shows an explicit `Ω(k)` drop in apparent routing cost from a single exact group identity. Conversely, the D73 section-sum lower bound `|w|≥Σ|x_i|` is spelling-invariant and remains valid (`6k+8≥4k+4` here).
7. **Cover inequality untouched.** Even if the D74 pair had violated pointwise `RU₃`, one tuple per level is too sparse for the D73-4 cover. Here the pair does not even violate pointwise `RU₃`, so there is no new obstruction to entropy saturation.

---

## 6. Exact open remainder and one next step

**Proved/refuted here.**
- **PROVED:** winding/representative constraints (D75-1)/(D75-12)–(D75-13), including `β(w)∈9kZ` for lifts of the G′-part tuple; commuting-support identities (D75-15); all-prime aligned lift formula (D75-22)–(D75-24) with length `p(2k+2)+2`; for `p=3,k=3^r`, `W_{3,k}` gives a quotient (and actual group-section) lift of `(x0,x1,0)` with length `3(2k+2)+2` (Corollary D75-4).
- **REFUTED:** D74 §7 near-minimal skeleton rigidity and its LCS consequence (even exact element `u0` has minimal reduced spelling `v0` with reversed skeleton); the D74 pair as a quotient-RU₃ counterexample.
- **Remains literally valid:** D74-1/D74-2 exact-section statements for the fixed free-word targets `(u0,u1)`.

**Open.**
1. **Global pointwise `RU_p`** (D73-2) for arbitrary admissible `K_m` tuples, especially dense/multi-support tuples, allowing arbitrary group re-spellings and `St` perturbations. Our result only settles the D74 two-support tuple family.
2. **D73-4 lift-cover inequality** `#{t:Λ_m(t)≤Cp^{m-1}}≥|K_m|p^{-o(p^{m-1})}` and D67-6 kernel-ball saturation: unchanged and OPEN.
3. **C-MH2a / C-MH2b:** independent and OPEN.
4. **Exact missing statement.** A *spelling-flexible* two-support/group-section routing bound: for all `u0,u1∈G'` with classes in `K_{2r+2}`, there exist reduced words `v_i` representing the same section elements (not necessarily equal to the chosen inputs) and a closed `β`-walk of length `≤p max|v_i|+C_p`; or a genuine pair for which every such spelling within budget has incompatible complement-direction sequences even after allowed `St(2r+2)` perturbations.

**One next step.** Reformulate the two-support routing problem at the group-section level (modulo free-word spelling), and attempt to generalize the commuting-support re-spelling/alignment mechanism of Lemma D75-1 to arbitrary pairs `u0,u1∈G'`: either prove that every pair can be re-spelled within `O(1)` excess so that `Γ(s0)` and `T(s1)` have LCS `2 max(M)` up to `O(1)` (leading toward pointwise `RU_p`), or exhibit a pair at small `p=3` level whose budget-admissible spellings all fail alignment after including the `St(2r+2)` and nonzero-`α(w)` branches.

---

## 7. Adversarial audit

1. **Conventions.** All formulas use (D75-7); routing rules `a/A` append `b/B` to coordinate `p−1`, `b` shifts left and appends `a` to new last, `B` shifts right and appends `A` to new first. These match `sim.py` and D74. At p=2 this is the paper-convention swap; no mixed formulas.
2. **Exact equality `v0=u0` and `v1=u1`.** Proved from `x=b a B=(a b A,1,...,1)`, `(b a B)^k=b a^k B`, `x^k=(a b^k A,1,...,1)`, and disjoint coordinate supports of `x^k` and `A^k`. For `u1=v1`, both have reduced sections `(1,...,1,B^k,b^k)` in coordinates `p−2,p−1`; root permutations both trivial, so the elements are equal. Verified on `p=2,3,5`.
3. **Skeleton and Γ counts.** For `v0=A^k b a^k B`, `M(v0)=2k` (not starting `a`/ending `A`); forced complement sequence is `k` backward `B` gaps (`k−1` between `A`'s plus one before `b`) followed by `k` forward `F` gaps (one after `b` plus `k−1` between `a`'s), so `Γ(v0)=B^kF^k`; no prefix/suffix mismatch. For `u1`, D74's `T(u1)=A^ka^k=B^kF^k`. LCS is `2k`.
4. **D75-1 section tracking.** Each step of the proof in §3 was cross-checked by exact raw section extraction for `p=2,3,5,7`, `k=1,2,3`; the `T_b^{p-1}` identity was derived from `T_b^{p-1}=T_B∘T_b^p`. Raw coordinate 1 after the final step is `B A^k b A a^{k+1}`, which freely reduces to `B A^k b a^k=u1` (one `A a` cancellation); coordinates `≥2` are `A a`, reducing to empty.
5. **Length and exponents.** `W_{p,k}` has no adjacent inverse pairs; length is `p(2k+2)+2`; `α=β=0`. For `p=3,k=3^r` this is `6k+8=3(2k+2)+2`.
6. **Admissibility/depth.** `u0,u1∈G'∩St(2r+1)\setminus St(2r+2)` by D74-3/D72; `W_{3,k}` has actual sections `(u0,u1,1)` (using `v0=u0`), so `W∈St(2r+2)\setminus St(2r+3)` and `W∈G'`. Its `K_{2r+3}` class has ψ-image `(x0,x1,0)`; no claim of distinctness of `x0,x1` beyond D74 is needed.
7. **Winding bound.** `s_i=g_i h_i` with `g_i∈G'`, `h_i∈St(2r+2)` gives `α(s_i)∈α(St(2r+2))=3kZ`; `β(w)=3α(s_i)` is D67-1, so `β(w)∈9kZ`. D74's `β(w)∈3kZ` remains true but is weaker; the stronger bound is not used as a premise of `W`'s validity.
8. **D74-2 consistency.** `W`'s raw section 0 reduces to `v0`, a different free word from `u0`, so D74-2's syntactic premise fails and no contradiction occurs. At `k=27`, D74's lower bound `6k+4+ceil((k−1)/2)=179` exceeds `|W|=170`; this explicitly shows why the free-word spelling restriction matters.
9. **Finite diagnostics.** A* minima and section checks are exact at the stated small parameters only, run single-threaded and time-capped, and are never used as premises of all-`k` theorems.
10. **No overclaim.** Global `RU_p`, cover inequality, kernel-ball saturation, and C-MH2a/b remain OPEN. The only refutation is of the proposed rigidity/quotient-obstruction application of D74; D74-1/D74-2 themselves are retained with their literal free-word scope.

---

## 8. Reproducibility note

Temporary single-threaded scripts under `/tmp/d75` (not in the repository; only `docs/agent_routeD75_report.md` written): `rep_search.py` (reduced-word representative enumeration), `astar_alt.py`, `astar_alt_small.py`, `astar_alt_p.py` (A* diagnostics for aligned targets, using `/tmp/d74/astar_two.py` and `/tmp/d72/sim.py`). No GAP, no parallel processes, no web search.
