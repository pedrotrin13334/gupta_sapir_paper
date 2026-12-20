# Route D45 report: exponential conjugacy growth of the ternary `(27,3^8)` family, and a `d>1` lifting screen (2026-12-19)

Scope: focused agent following D44. Target: the 4-case ternary family isolated by D44-4, plus a quick `d>1` screen informed by D44-2. Read D41–D44 reports and ledger rows D41–D44. No shared doc edited. Labels: **PROVED**, **COMPUTATIONAL**, **OBSTRUCTION**, **OPEN**.

## 0. Headline

1. **D45-1..3 (PROVED):** the ternary two-state family
   \[
   G=\langle a,b\rangle,\qquad a=(1,1,a)\sigma_3,\quad b=(1,1,b)\sigma_3^2
   \]
   has **exponential conjugacy growth**. In particular it is disqualified, and all four D44-4 cases `(r_a,r_b)=(1,2)/(2,1)`, `(x,y)=(a,b)/(b,a)` are isomorphic to `G` by generator swap and reflection of the two non-shared rays. Explicit bound below:
   \[
   f_G(R)\ge 2^{\delta R/36}\quad(R\ge12),\qquad
   \delta=\tfrac12\log_2\tfrac83=2-\tfrac12\log_2 6>0.
   \]
2. **D45-4 (COMPUTATIONAL):** structural data for `G`: infinite (level orders `3,3^3,3^8,3^{22},3^{63}` for levels 1–5, matching `(3^n+2n-1)/4` at these levels), `a^3=(a,a,a)`, `b^3=(b,b,b)`, `ab=(a,1,b)`, `ba=(1,b,a)`.
3. **D45-5 (COMPUTATIONAL / OBSTRUCTION, partial):** for `Bas_2(O_2^2)`, the reverse algorithm of D44-2 was re-verified on its example; naive full binary pair lifting on cyclic words of common composition is **false** (explicit self-pair failures already at length 4). `Bas_s(O_m^d)` for `d>1` remains **OPEN**; no class-poor candidate.

## 1. Positive sections and exact validity criterion (D45-1, PROVED)

Write the ternary alphabet indices as `0,1,2`, `σ=(0 1 2)`. For a positive word `w∈{a,b}^*`, scanning left-to-right the ordered section tuple `(u0,u1,u2)` evolves by
\[
\cdot a:\ (u_0,u_1,u_2)\mapsto(u_1,u_2,u_0a),\qquad
\cdot b:\ (u_0,u_1,u_2)\mapsto(u_2,u_0,u_1b).
\tag{1}
\]
(From `(Wa)_x=W_{\sigma(x)}a_x`, `(Wb)_x=W_{\sigma^2(x)}b_x`.) Root permutation is `ρ_w=σ^{#a-#b}`.

**Forward state walk.** For a root-fixing parent word `w=w_1...w_N` (`N=3L` when sections have common composition), put `p_0=2` and
\[
p_t=p_{t-1}+1\ \text{if }w_t=a,\qquad p_t=p_{t-1}-1\ \text{if }w_t=b \pmod 3.
\]
Then `p_N=2`, and a direct induction from (1) shows that the section `u_i` is exactly the subsequence of `w_t` with `p_t=i`. Conversely, any state walk `p_0=p_N=2` with steps ±1 and letters matching the next unused letter of `u_{p_t}` gives the unique positive parent.

**D45-1 (common-composition validity).** Let `u0,u1,u2` be nonempty positive words with the same number `p` of `a`'s and `q` of `b`'s. Then `(u0,u1,u2)` is the ordered section triple of a positive word iff
\[
u_0(1)=a\quad\text{or}\quad u_1(1)=b. \tag{2}
\]
In particular, if all three words begin with the same letter `c∈{a,b}`, the triple is valid. The parent is then root-fixing and has composition `(3p,3q)`.

**Proof.** Necessity: a valid triple would have parent counts `(3p,3q)`, hence `#a-#b≡0` and `p_N=2`. The first step from state `2` can only be `a` to state `0` (requiring `u_0` to start `a`) or `b` to state `1` (requiring `u_1` to start `b`).

Sufficiency uses the residual lemma. For a triple `w=(w0,w1,w2)` and current state `r∈Z/3`, set `a_i=#a(w_i)`, `b_i=#b(w_i)`, `n_i=a_i+b_i` and
\[
\Delta_j(w)=a_{j+1}+b_{j-1}-n_j\quad(j\bmod3).
\]
A continuation from `r` to final state `2` requires `Δ(w)=e_r-e_2` (outdegree−indegree balance) and, when `w` is nonempty, the start feasibility `w_{r+1}` starts `a` or `w_{r-1}` starts `b`. Conversely, this condition is sufficient: it holds initially for `r=2` by `Δ=0` and (2). Any legal move preserves `Δ=e_r-e_2`:
- `a`-move to `j=r+1` (consuming first `a` of `w_j`): `Δ↦Δ-e_r+e_j`;
- `b`-move to `j=r-1` (consuming first `b` of `w_j`): `Δ↦Δ-e_r+e_j`.
For feasibility, if both moves are legal and `w_r` is nonempty, move `a` if `w_r` starts `b`, otherwise move `b` (the old `w_r` then witnesses feasibility of the new state); `w_r` empty would give `Δ_r=a_{r+1}+b_{r-1}≥2`, impossible since `Δ_r∈{0,1}`. If only the `a`-move is legal (`w_{r+1}` starts `a`, `w_{r-1}` empty or starts `a`): failure of the new feasibility after the move forces `w_{r-1}` empty and `w_r` empty or starts `a`; `w_r` nonempty contradicts `Δ_{r-1}=a_r+b_{r+1}≥1`, while `w_r` empty leaves only `w_{r+1}` and the equation `Δ_{r+1}=-n_{r+1}` forces `w_{r+1}=a`, `r+1=2`, ending at state 2 with all words empty. The only-`b` case is symmetric. This gives a continuation consuming all letters, ending at state 2; hence a valid parent. ∎

## 2. Root-fixing invariant, base classes, and lifting (D45-2/D45-3, PROVED)

### D45-2a (root-fixing section-class invariant) — PROVED

The wreath formula with our convention is: if `k=hgh^{-1}` and `g` is root-fixing, then
\[
k_{\rho_h(y)}=h_y\,g_y\,h_y^{-1}\qquad(y\in\{0,1,2\}).
\tag{3}
\]
Hence for root-fixing `g`, the unordered multiset of `G`-conjugacy classes of the three sections is a `G`-conjugacy invariant. In particular, the multiset of pairs `(\rho_{g_y},\,\mathbf 1_{g_y=1})` is invariant, since root permutations lie in abelian `C_3` and `1` is preserved by conjugation.

### D45-2b (two nonconjugate base classes) — PROVED

Take
\[
w_1=aabb,\qquad w_2=abab,\qquad\text{both of composition }(2,2).
\]
By (1):
\[
(w_1)_*=(ab,a,b),\qquad (w_2)_*=(aa,1,bb).
\]
Both `w_1,w_2` are root-fixing (`#a-#b=0`). Their section invariant from D45-2a has pair multisets
\[
w_1:\ \{(0,\mathrm{false}),(1,\mathrm{false}),(2,\mathrm{false})\},\qquad
w_2:\ \{(2,\mathrm{false}),(0,\mathrm{true}),(1,\mathrm{false})\}
\]
(indices are root-permutation exponents mod 3; `ab≠1` since its section in coordinate 0 is `a≠1`). Thus `w_1` and `w_2` are **nonconjugate in `G`**.

### D45-3a (ternary multiset lifting) — PROVED

Let `S` be a set of `M` pairwise nonconjugate positive words of a common composition `(p,q)` with `p,q>0`. Rotating any positive word is conjugacy (`vu=u^{-1}(uv)u`), so every class in `S` has a positive representative beginning with `a`.

For every unordered multiset of three classes from `S`, choose such `a`-initial representatives and order them as `(u0,u1,u2)`. All have composition `(p,q)` and start with `a`, so D45-1 makes the tuple valid. Let `w` be the unique parent. Then:
- `w` is root-fixing and has common composition `(3p,3q)`, length `3L` if all children have length `L`;
- its sections are the chosen representatives, so its root-fixing section-class multiset is exactly the chosen multiset of child classes;
- distinct multisets of child classes give **nonconjugate** parents by D45-2a.

Thus
\[
M' \ge \binom{M+2}{3}\ge \frac{M^3}{6}.
\tag{4}
\]
After lifting, all new classes have the same composition `(3p,3q)` with positive entries and contain `a`, so the construction iterates.

### D45-3b (exponential conjugacy growth) — PROVED

Start with `M_0=2` from D45-2b at length `L_0=4`, composition `(2,2)`. Iterating (4):
\[
M_{k+1}\ge \frac{M_k^3}{6},\qquad L_k=4\cdot 3^k.
\]
Put `a_k=\log_2 M_k`, `c=\tfrac12\log_2 6`. Then `a_{k+1}-c\ge 3(a_k-c)`. Since `M_1\ge\binom43=4`, `a_1\ge2`, so with `δ=2-c=\tfrac12\log_2(8/3)>0`,
\[
M_k\ge 2^{3^{k-1}\delta}\quad(k\ge1).
\]
For `R≥12=R_1`, choose `k≥1` with `R_k≤R<R_{k+1}=3R_k`; then `3^{k-1}=R_k/12>R/36`, and
\[
f_G(R)\ge M_k\ge 2^{\delta R/36}=\exp\!\Big(\frac{\log 2\,\delta}{36}R\Big).
\]
This proves D45-3b and disqualifies `G` (and all four D44-4 mirrors). ∎

## 3. Structural observations (D45-4, COMPUTATIONAL)

Exact finite-level quotient orders (permutation group computation, levels 1–5, degrees `3^n≤243`):
\[
|G_1|=3,\quad |G_2|=3^3,\quad |G_3|=3^8,\quad |G_4|=3^{22},\quad |G_5|=3^{63}.
\]
The exponents match `(3^n+2n-1)/4` for these five levels (not proved). Basic sections: `a^3=(a,a,a)`, `b^3=(b,b,b)`, `ab=(a,1,b)`, `ba=(1,b,a)`. Finite-level abelianizations (levels 1–4) have orders `3,9,27,81`; generator coset orders mod the derived subgroup are `(3,3),(3,3),(9,9),(9,9)`. These data are corroborative only; the proof uses none of them.

## 4. `d>1` quick screen (D45-5, COMPUTATIONAL / OBSTRUCTION)

For `Bas_2(O_2^2)` use the D44-2 reverse algorithm (`g0,g1,g2,g3`; reverse active coordinate starting at `1`: suffix `g1` pops and toggles active while emitting `g0`; suffix `g0` emits `g3`; suffix `g2` emits `g1`; suffix `g3` requires both coordinates to end in `g3`, pops both and emits `g2`). It was verified on the D44-2 example `(1,2,0,3),(0,2,1,3)`, reconstructing the stated parent `(3,1,0,1,3,0,2)`.

A full binary multiset lifting with common composition would need every pair of cyclic words of that composition (after rotations/order) to be compatible. Exhaustive length-2..4 screen over all compositions refutes this:
- composition `(0,0,2,2)` (indices `g0,g1,g2,g3`): all 3 unordered pairs of necklaces fail, including self-pairs of `(2,2,3,3)` and `(2,3,2,3)` under all rotations;
- composition `(1,1,1,1)`: 10 of 21 pairs fail;
- other compositions already fail at length 3 (e.g. `(0,1,1,1)` self-pair `(1,3,2)`).
Thus the naive full-pair protocol is obstructed (synchronized `g3` pairs drain one coordinate when toggling `g1` is absent). No restricted lifting subfamily or class-poor behavior is established; `Bas_s(O_m^d), d>1` remains **OPEN**.

## 5. Attempts and outcomes

1. **Ternary structural + validity:** SUCCESS. Derived exact forward walk/state criterion D45-1, reducing validity of common-composition triples to one first-letter condition.
2. **Ternary conjugacy growth:** SUCCESS. Proved root-fixing section invariant D45-2a, analytic base nonconjugacy D45-2b (aabb vs abab), multiset lifting D45-3a, and exponential lower bound D45-3b. The ternary family is disqualified.
3. **`d>1` screen:** PARTIAL/OBSTRUCTION. Verified D44-2 reverse algorithm, found explicit failures of full binary pair lifting in `Bas_2(O_2^2)` at tiny lengths; no new class-growth theorem and no class-poor candidate.

## 6. Adversarial audit

- D45-1 forward state rule was checked against the transducer (1) for all positive words length ≤9 and against reverse scanning for all ordered triples of common composition up to length 6; the residual-lemma case analysis exhausts all choices of available moves (both, only `a`, only `b`, neither). The empty-residual case is covered: `Δ=0` forces final state `2`.
- In D45-1 the parent of a common-composition triple has counts `(3p,3q)`, so it is automatically root-fixing; no assumption on the original word is smuggled in.
- D45-2b avoids finite computations: nonconjugacy uses the invariant multiset of pairs `(section root permutation, identity flag)` for root-fixing elements, which follows directly from (3); `ab≠1` because its section in coordinate 0 is `a`.
- D45-3a chooses representatives starting with `a`; D45-1 only needs `u0(1)=a` or `u1(1)=b`, so any ordering of the multiset works. Distinct child-class multisets give distinct parent classes via the unordered section-class invariant; no assumption that two different positive words represent different group elements is used.
- D45-3b arithmetic: `M_1≥C(4,3)=4`, `δ=2−½log2 6=½log2(8/3)>0`, and for `R_k≤R<3R_k`, `3^{k−1}=R_k/12>R/36`. The bound applies for `R≥12`; small `R` is trivial.
- D45-4 finite-level orders are exact permutation-group computations; the pattern `(3^n+2n-1)/4` is explicitly not claimed as proved.
- D45-5 screen is only a refutation of the naive full-pair lifting protocol in small compositions, not a classification of `Bas_2(O_2^2)`; no class-poor claim is made.

## 7. Exact open remainder

1. `Bas_s(O_m^d)` with `d>1` (especially `Bas_2(O_2^2)`): full pair lifting fails as shown; a restricted synchronized sublanguage, a different invariant, or a genuine class-poor construction remains open.
2. Odd single-ray `F_k` (`k≥3`): still open after D44-3.
3. Ternary `(81,2187)`, `(9,27)` families and other ternary two-state cases: not pursued here; likely polynomial but unproved.
4. Optional: prove the observed level-order exponent formula `(3^n+2n-1)/4`, and determine torsion/abelianization of `G`.

## Sources

- D41–D44 reports and ledger rows; trivial wreath recursion algebra; light exact Python computations (all scripts in `/tmp`, none added to the repo).
