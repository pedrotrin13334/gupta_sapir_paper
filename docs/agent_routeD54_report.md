# Route D54 report: D-A′ M1/M2/L1 — finite-normal exclusion under section-surjectivity, M2 finite-rigid reduction, and Bellaterra continuity/ profinite-rigid tests (2026-12-20)

Scope: focused Route D task D54 on universal gate **D-A′** (finite rigid stabilizers ⇒ virtually free or virtually solvable inside finite-state/self-similar/fixed-alphabet level-transitive groups). Read `cross_route_transfer_matrix.md`, `strategic_research_frame_2026-12-20.md`, `route_recovery_plan_2026-12-20.md`, D30/D32/D38 reports, and the D-A′/D31–D34 ledger rows. No shared docs edited. All computations were light, single-threaded, inline Python; quotient BFS was done only through tree level 5, with targeted word-action evaluations through level 7 and no GAP/heavy BFS. Labels: **PROVED**, **PROVED UNDER HYPOTHESES**, **PROVED UNDER LITERATURE HYPOTHESES**, **COMPUTATIONAL**, **CONJECTURE/GOAL**.

**Headline.** D-A′ remains open, but the finite-nontrivial-`R_i` gap in **M2 is eliminated completely**:

1. **D54-1 (PROVED).** Let `G ≤ Aut(T_2)` be finitely generated, level-transitive and self-similar, with section-surjectivity `K_0=K_1=G`. Then `G` has **no nontrivial finite normal subgroup**. In particular, if the level-1 rigid stabilizers `R_i` are finite and `K_i=G`, then automatically `R_0=R_1=1`. Hence **M2 now has only the trivial-rigid case** of D32-2 (`S≅G` index-2 endomorphism, `χ=0`, all `L²` Betti numbers zero); no separate finite-nontrivial `R_i` argument remains.
2. **D54-2 (PROVED UNDER LITERATURE HYPOTHESES).** In that remaining M2 case, the iterates `θ^n(G)` are finite-index subgroups isomorphic to `G` with index `2^n`. If they were normal in `G` (or any normal finite-index isomorphic chain with trivial intersection existed), van Limbeek's normal-non-co-Hopfian theorem would force `G` to be virtually abelian, hence VS. Therefore the **only obstruction left in M2** is possible failure of normality of `θ²(G), θ³(G), ...`; if normality holds, M2 is closed positively.
3. **L1 (sharp reduction + Bellaterra computation).** With trivial first-level rigid stabilizers, `\hat R(0)=1` (resp. `\hat R(1)=1`) is equivalent to continuity of the section isomorphism `α=π_0∘π_1^{-1}` (resp. `α^{-1}`) in the tree filtration. For Bellaterra (`G≅C_2*C_2*C_2`, `K_0=K_1=H=\ker χ_c≅C_2^{*4}`), `α=β` is the free-product automorphism swapping `a↔b`, `cac↔cbc`; finite computations verify `β(St_G(m))⊆St_G(m-3)` for `m=4,5,6,7` (targets `n=1,2,3,4`), sharp for `m=5,6`. This is strong evidence that `β` is continuous and `\hat R(0)=\hat R(1)=1` (trivial) for Bellaterra, but the all-`n` bound `m=n+3` remains a **CONJECTURE/GOAL**.
4. **M1 remains open.** Proper `K_i` is still not closed. New reductions: in a just-infinite group with finite-index proper `K_i`, nontrivial finite `R_i` would give a nontrivial finite normal subgroup of `G`; in the trivial-rigid proper finite-index case one obtains a finite-index self-copy `S≅K_i` of index `m=[G:K_i]` (Bellaterra is the `m=2` VF model). Infinite-index proper `K_i` and non-VF/non-VS proper-`K_i` groups remain untouched.

---

## 1. D54-1: no finite normal subgroup when `K_0=K_1=G` — **PROVED**

Let `G ≤ Aut(T_2)` be finitely generated (finite-state implies f.g.), level-transitive and self-similar. Assume first-level section-surjectivity
`K_0=K_1=G`, where `S=St_G(1)`, `K_i=π_i(S)`.

### Lemma D54-1

Under these hypotheses, every finite normal subgroup `N◁G` is trivial.

#### Proof

**(a) Finite subgroups of `Aut(T_2)` are 2-groups.** Every finite subgroup `F≤Aut(T_2)` injects into some level quotient `Aut(T_{2,n})` (for `n` large, `F∩St_{\mathrm{Aut}(T_2)}(n)=1`), and each `Aut(T_{2,n})=C_2^{\,2^{n-1}}\rtimes\cdots` is a 2-group. Thus `F` is a finite 2-group, and its center has a central involution.

**(b) `G` has a central involution if it has a nontrivial finite normal subgroup.** Let `1≠N◁G` be finite. Choose `n` with `N∩St_G(n)=1` (faithfulness on the tree and finiteness of `N`). Let `Ω_1(Z(N))≤Z(N)` be the nontrivial elementary abelian 2-subgroup of elements of order `≤2` in the center of `N`; it is characteristic in `N`, hence normal in `G`. The conjugation action of `G` on `N` factors through `G/St_G(n)`: if `g∈St_G(n)` and `x∈N`, then `gxg^{-1}` and `x` agree on `L_n` and lie in `N`, so they agree by injectivity of `N` on `L_n`. Since `G/St_G(n)≤Aut(T_{2,n})` is a 2-group, the acting group on the nonzero `F_2`-space `Ω_1(Z(N))` is a 2-group. A finite 2-group acting on a nonzero `F_2`-vector space has a nonzero fixed vector (all non-fixed orbits have even size). Any nonzero fixed vector `z` is an involution in `Z(G)`.

**(c) `G` is section-surjective at every vertex.** For `v∈L_k`, let `St_G(v)` be the vertex stabilizer and `π_v:St_G(v)→G` the section at `v`. Claim `π_v(St_G(v))=G` for every `v`. Induction on `k`: for `v` and child `vi` (`i∈{0,1}`), and any `x∈G`, choose `h∈St_G(1)=S` with `h|_i=x` (this is `K_i=G`). By the induction hypothesis choose `g∈St_G(v)` with `g|_v=h`. Since `h` fixes the first-level vertex `i`, `g` fixes `vi`; and `g|_{vi}=(g|_v)|_i=h|_i=x`. Thus `π_{vi}(St_G(vi))=G`.

**(d) A central involution gives a central root-swap section.** Let `z∈Z(G)` be an involution, and let `n≥1` be minimal with `z∉St_G(n)`. Then `z∈St_G(n-1)`. Choose `v∈L_{n-1}` such that the local action of `z` on the two children of `v` is nontrivial (exists by minimality), and put
\[
  a:=\pi_v(z)=z|_v\in G.
\]
Because `z` fixes `v`, `a^2=(z^2)|_v=1`. By (c), for every `g∈G` there is `h∈St_G(v)` with `h|_v=g`. Since `z` is central in `G`, `zh=hz`, and taking sections at `v` gives `ag=ga`. Hence `a∈Z(G)`. By choice of `v`, `a` acts as the root swap on `T_2`. Write
\[
  a=(u,u^{-1})\sigma
\]
(the form follows from `a^2=1`: the two sections of `a^2=(a_1a_0,a_0a_1)` are trivial).

**(e) Centrality of `a` forces `S` to be the graph of conjugacy by `u`.** Write an element of `S=St_G(1)` as `s=(x,y)` with `x,y∈G`. Commuting `a` with `s` gives, on the two coordinates,
\[
  (a\circ s)|_0=u x,\quad (a\circ s)|_1=u^{-1}y,
  \]
\[
  (s\circ a)|_0=y u,\quad (s\circ a)|_1=x u^{-1}.
\]
Hence `u x = y u`, i.e.
\[
  y=u x u^{-1}\qquad\text{for every }(x,y)\in\theta(S).
\]
Now `π_0(S)=K_0=G`, so every `x∈G` occurs. In particular:
- if `(x,1)∈\theta(S)`, then `1=uxu^{-1}`, so `x=1`; thus `\ker\pi_1=rist_G(0)=1`;
- if `(1,y)∈\theta(S)`, then `y=1`; thus `\ker\pi_0=rist_G(1)=1`;
- `\theta(S)=\{(x,uxu^{-1}):x∈G\}`, so `S≅G`.

**(f) Direct-product contradiction.** Since `S=St_G(1)` has index 2 in `G` (binary level-transitivity), and `a` is a central involution with nontrivial root permutation, `a∉S` and `G=S\langle a\rangle` with `S∩\langle a\rangle=1`. Therefore
\[
  G\cong S\times C_2\cong G\times C_2.
\]
Taking abelianizations gives `G_ab≅G_ab⊕C_2`. But `G_ab` is finitely generated abelian, hence `G_ab≅Z^r⊕T` with `T` finite; an isomorphism `Z^r⊕T≅Z^r⊕T⊕C_2` is impossible (2-primary torsion cardinalities would satisfy `|T_2|=2|T_2|`). Contradiction. Therefore `N=1`. ∎

### Corollary D54-1A (M2 finite-rigid reduction) — **PROVED**

Assume `G` is binary finite-state, level-transitive, self-similar, with finite rigid stabilizers and `K_0=K_1=G`. Then `R_0=rist_G(0)` and `R_1=rist_G(1)` are **trivial**.

Proof. If `R_0≠1`, then `R_0` is finite. D32-1(1)–(2) (Goursat) identifies `P_0=π_0(R_0)` as a finite normal subgroup of `K_0=G`; `π_0|_{R_0}` is injective (an element of `R_0` with trivial `0`-section fixes both branches and is `1`). Thus `P_0≠1` is a nontrivial finite normal subgroup of `G`, contradicting D54-1. Hence `R_0=1`; similarly `R_1=1`. ∎

Consequences:
- The separate finite-nontrivial `R_i` case left open in D32 is now closed. In M2, `S≅G` via `π_0` and `π_1`, `S` is the graph of an automorphism `α∈Aut(G)`, and D32-2 applies with no finite-kernel proviso.
- Audit: D54-1 uses only binary degree, finite generation, level-transitivity, self-similarity, and `K_0=K_1=G`. It does **not** use finite rigid stabilizers, finite-state beyond finite generation, or Bellaterra's proper-`K` situation (Bellaterra has `K_i=H<G`, so D54-1 does not apply to it).

---

## 2. M2 after D54-1: normal-iterate obstruction and scale-invariance — **PROVED / LITERATURE-CONDITIONAL**

In the remaining M2 case we have `K_0=K_1=G`, `R_0=R_1=1`, and
\[
  S=\{(g,\alpha(g)):g\in G\}\cong G,\qquad [G:S]=2,\qquad \alpha\in\operatorname{Aut}(G).
\]
The embedding `θ:G→S↪G`, `θ(g)=(g,\alpha(g))` (in section coordinates) is an injective index-2 non-surjective endomorphism. By induction `θ^n(G)≅G` has index `2^n` in `G` (an injective endomorphism restricts to an isomorphism `G→θ(G)` carrying `θ^{n-1}(G)` onto `θ^n(G)`, so each step multiplies the index by `[G:S]=2`). D32-2 adds `χ(G)=0` and vanishing of all `L²` Betti numbers.

### Lemma D54-2 (normal-chain conditional closure) — **PROVED UNDER LITERATURE HYPOTHESES**

Let `G` be as above. If `θ^n(G)◁G` for every `n≥1` (or if `G` admits any descending normal chain `G=Γ_0⊋Γ_1⊋…`, `Γ_k◁G`, `Γ_k≅G`, with `∩_k Γ_k` finite), then `G` is virtually abelian and hence virtually solvable.

Proof/inputs. Van Limbeek, *Structure of normally and finitely non-co-Hopfian groups* (Groups Geom. Dyn. 15 (2021), arXiv:1710.02179), Theorem 1.1 and Corollary 1.15: a finitely generated group with a descending normal chain of finite-index subgroups isomorphic to itself has `Γ/Γ_∞` nilpotent and virtually abelian; if additionally `Γ_∞` is finite, then `Γ` itself is virtually abelian (Corollary 1.15). In the M2 setting, essential freeness (`R_i=1`) plus self-replicating `K_i=G` gives scale-invariance with trivial intersection by D38's citation of Grigorchuk–Savchuk Prop. 3.13 (or one verifies directly that the nested `θ^n(G)` have finite intersection in the scale-invariant case). Thus the normal-chain hypothesis forces `G` virtually abelian, hence VS. ∎

### Why normality is not automatic (sharp obstruction)

Let `T=θ^2(G)=θ(S)`. Since `S` is normal in `G` and every element of `S` is `θ(s)`, for `s,t∈G`,
\[
  \theta(s)\,\theta(t)\,\theta(s)^{-1}=\theta(s t s^{-1})\in\theta(S)=T.
\]
Thus `S≤N_G(T)`. Because `[S:T]=2`, `T` has at most two `G`-conjugates (the second is produced only by an element of the nontrivial coset `G\setminus S`). If the outside coset does not normalize `T`, then `T` is not normal; its intersection with its conjugate is normal in `G` but is only an index-2 subgroup of a copy of `G`, not isomorphic to `G`. Consequently van Limbeek's theorem cannot be applied to the `θ^n(G)` chain in general. This isolates the **exact remaining M2 obstruction**:

- either prove `θ^n(G)◁G` (or construct another normal isomorphic chain) and close M2 by D54-2;
- or find a finite-state binary self-similar level-transitive `G` with `K_i=G`, `R_i=1`, no finite normal subgroup, `S` an index-2 graph, for which some `θ^n(G)` is non-normal, and `G` is not VF/VS.

Abstractly `F_2×Z` still satisfies the index-2 endomorphism/Euler/L² package (D32-2); D54-1 does not distinguish it. A search for a known finite-state binary action of `F_2×Z` found none; finite-state/fixed-degree remains essential.

---

## 3. M1 proper `K_i`: reductions and exact remaining cases

Let `G≤Aut(T_2)` be finite-state, level-transitive, self-similar with finite rigid stabilizers, and suppose `K_i=π_i(S)<G` is proper. (D32 gives `K_0,K_1` conjugate and level-transitive.)

### D54-3 (elementary reductions) — **PROVED**

1. If `K_i` is finite, then `S` is finite (finite kernel `R_{1-i}` and finite image), hence `G` is finite; D-A′ holds.
2. If `K_i` is virtually cyclic, D30/D32-1(6) gives `G` virtually cyclic (VS); D-A′ holds.
3. If `G` is virtually free non-elementary and `m=[G:K_i]<∞`, D32-1(5) gives `m=2|R_{1-i}|` (with `R_{1-i}` finite). Thus for trivial `R_i`, any proper finite-index `K_i` occurring in a non-elementary VF group must have index exactly 2; Bellaterra (`K_i=H` index 2, VF, `R_i=1`) is the exact model.
4. Suppose `K_i` has finite index `m<∞`, and `R_0` or `R_1` is nontrivial. By Goursat (D32-1(2)) the finite subgroup `P_0=π_0(R_0)◁K_0` (or `P_1◁K_1`) is nontrivial. If `G` is **just infinite**, then `K_0` has finite index in `G`, so the subgroup `N` generated by the finitely many `G`-conjugates of `P_0` is finite and normal in `G`; just-infiniteness forces `N=G`, impossible for an infinite group since `N` is finite. Hence in the just-infinite finite-index-`K` case necessarily `R_0=R_1=1`.
5. If `R_0=R_1=1` and `K_0,K_1` have finite index, D32-1(4) makes `S≅K_0≅K_1`; since `[G:S]=2`, `G` admits an injective index-2 self-embedding whose image is abstractly isomorphic to the proper finite-index subgroup `K_0` of index `m`. For `m=2` this is Bellaterra; for `m>2` it is a genuine scale-invariance constraint on any M1 counterexample.

### What remains in M1

- **VF case:** already conclusively VF by hypothesis if one assumes the conclusion; the proof target must rule out non-VF/non-VS. In non-elementary VF groups D32-1(5) fully classifies the possible finite-index `K_i`: `m=2|R|` (and Bellaterra saturates `R=1,m=2`). Infinite-index `K_i` in a VF group is compatible with conclusion VF and needs no exclusion once VF is known, but cannot be assumed.
- **Non-VF/non-VS, finite-index proper `K_i`, `R_i=1`:** open; candidates must satisfy `G` finitely non-co-Hopfian with an index-2 copy `S` isomorphic to a proper finite-index `K_i`. Van Limbeek's theorem applies only if a **normal** chain of copies exists; `K_0` or `S` need not be normal (Bellaterra's `H` is normal, but a general finite-index `K_0` need not be).
- **Non-VF/non-VS, finite-index proper `K_i`, `R_i≠1`:** open for non-just-infinite `G`; in just-infinite `G` item 4 eliminates it.
- **Infinite-index proper `K_i`:** completely open; no finite-normal/Goursat quotient or scale-invariance theorem applies. D54-1 cannot be invoked because `K_i≠G`.

No counterexample to D-A′ was found. Bellaterra remains an allowed, positively VF proper-`K` case and was not excluded by any lemma here.

---

## 4. L1: continuity criterion and a Bellaterra profinite-rigid test

Let `R_n(i)` denote the level-`n` outside-branch-`i` rigid stabilizer in the quotient `G_n`, and `\hat R(i)=\varprojlim_n R_n(i)`. Recall D32-4: if `R_N(i)=1` for unboundedly many `N`, then `\hat R(i)=1`.

### D54-4 (continuity criterion for level-1 rigid kernels) — **PROVED**

Assume `R_0=R_1=1` in `G` (so `π_0,π_1:S→K_i` are isomorphisms). Let
\[
  \alpha=\pi_0\circ \pi_1^{-1}:K_1\longrightarrow K_0.
\]
Then:
1. `\hat R(0)=1` iff `\alpha` is continuous at the identity with respect to the tree filtrations, i.e. for every `n` there is `m` with
   \[
     \alpha\bigl(St_G(m)\cap K_1\bigr)\subseteq St_G(n)\cap K_0 .
   \]
2. `\hat R(1)=1` iff `\alpha^{-1}:K_0→K_1` is continuous at the identity.
3. In M2 (`K_0=K_1=G`), these conditions reduce to: for every `n` there is `m` with `\alpha(St_G(m))⊆St_G(n)` (and similarly for `\alpha^{-1}`).

Proof sketch. For `h∈K_1`, let `s(h)=π_1^{-1}(h)∈S`; its sections are `(\alpha(h),h)`. If `h` fixes level `m` and `\alpha(h)` fixes level `n`, then `s(h)` fixes level `min(m,n)+1` of the tree (it fixes the root and its two first-level sections fix `min(m,n)` levels). Thus cofinal continuity of `\alpha` implies that `h∈K_1∩St_G(m)` yields `s(h)→1` in the tree topology, killing the kernel of the induced profinite section map. Conversely, if `\hat R(0)=1`, the continuous surjection of compact profinite completions `\overline{S}→\overline{K_1}` induced by `π_1` is injective, hence a homeomorphism; since `π_0` is continuous on sections, `\alpha=\pi_0\circ\pi_1^{-1}` is continuous. The argument for `\hat R(1)` is symmetric (swap 0 and 1). ∎

Audit: `π_0,π_1` are continuous in the tree filtration because a section at a first-level vertex of an element fixing `L_n` fixes `L_{n-1}`. The only possible kernel of the profinite extension is precisely `\hat R(0)` / `\hat R(1)`; the criterion distinguishes the **profinite inverse limit** from finite-level `R_n`.

### Bellaterra: explicit `β` and finite verification of `β(St_G(m))⊆St_G(m-3)`

For Bellaterra,
\[
  a=(c,c)\sigma,\quad b=(a,b),\quad c=(b,a),\quad G\cong C_2*C_2*C_2 .
\]
Here `H:=K_0=K_1=\ker\chi_c` is generated as a free product of four `C_2`-factors:
\[
  H\cong \langle A_0,A_1,A_2,A_3\mid A_i^2=1\rangle,\qquad
  A_0=a,\ A_1=b,\ A_2=cac,\ A_3=cbc.
\]
(Indeed `χ(H)=2χ(G)=-1=4\cdot\frac12-3`.) From the Schreier generators of `S=ker χ_a` and their sections (D32):
`b↦(a,b)`, `c↦(b,a)`, `aba↦(cbc,cac)`, `aca↦(cac,cbc)`,
so `β=π_0∘π_1^{-1}:H→H` is the involutive free-product automorphism
\[
  \beta:\quad a\leftrightarrow b,\qquad cac\leftrightarrow cbc,
\]
i.e. it swaps free factors `A_0↔A_1` and `A_2↔A_3`. By D54-4, `\hat R(0)=\hat R(1)=1` (trivial) for Bellaterra if `β` is continuous at the identity in the tree filtration.

**Finite verification — COMPUTATIONAL.** Since `St_G(n)⊆H` for `n≥3` (D32 level-3 certificate), the relevant containments are `β(St_G(m))⊆St_G(n)`.

- Quotient BFS through level 5 (`|G_5|=1024`) gives 1026 Schreier generators of `St_G(5)`.
- The local-swap map `φ_6:St_G(5)→(C_2)^{32}`, recording the root swaps at the 32 vertices of `L_5` in `G_6`, has image dimension 3. Its kernel is `St_G(6)`. Computing `β(g)` modulo `G_3` on all 1026 generators shows that `β mod G_3` factors through `φ_6` (all 8 cosets consistent, commuting involutions; no hom obstruction). Hence
  \[
    St_G(6)\subseteq \beta^{-1}(St_G(3)).
  \]
- Passing to the 8208 Schreier generators of the kernel `St_G(6)` and applying the same local-swap test at level 7 (image dimension 3) shows `β mod G_4` factors through `φ_7`; hence
  \[
    St_G(7)\subseteq \beta^{-1}(St_G(4)).
  \]
- Direct evaluation on the 1026 `St_G(5)` Schreier generators gives `β(g)` depth distribution `{2:528, 3:244, 4:146, 5:76, 6:28, 8:4}`; on `St_G(4)` generators the minimum fixed depth is 1. Together with the kernel tests this verifies
  \[
    \beta(St_G(m))\subseteq St_G(m-3)\qquad\text{for }m=4,5,6,7
  \]
  (targets `n=1,2,3,4`).
- Sharpness in the tested range: `St_G(5)\not\subseteq\beta^{-1}(St_G(3))` (528 generators have `β(g)` fixing only level 2), and `St_G(6)\not\subseteq\beta^{-1}(St_G(4))` (the `φ_6`-fibres of `St_G(5)` split modulo `G_4`; 8 cosets inconsistent). Thus shift `+2` fails for `n=2,3,4`; shift `+3` succeeds through `n=4`.

**Conjecture/GOAL D54-B.** `β(St_G(m))⊆St_G(m-3)` for all `m≥4`. If proved, D54-4 with `m=n+3` and `β²=id` gives `\hat R(0)=\hat R(1)=1` for Bellaterra, so its profinite rigid kernel is trivial even though `R_n≠1` through `n=10` (D32). The finite computations above strongly support this but do **not** prove it; no all-`n` argument is claimed.

Lamplighter note: D32 and the earlier GAP data give `|R_n|=1` at `n=4,6,7,8,10,11,12` and `>1` at `n=2,3,5,9`; these zeros are consistent with (but do not prove) unbounded trivial levels. If `R_N=1` for unboundedly many `N` were proved, D32-4 would give `\hat R=1`. L1 remains open in general.

---

## 5. Adversarial audit

1. **No general D-A′ claim.** D-A′ remains **OPEN/GOAL**. M1 and the residual M2 case are unresolved. D54-1 is a structural exclusion only under `K_0=K_1=G`; it does not touch proper `K_i` and therefore does not apply to Bellaterra.
2. **D54-1 audit.** Finite subgroups of `Aut(T_2)` are 2-groups because `Aut(T_{2,n})` is a 2-group and a finite subgroup injects at a sufficiently deep level. The conjugation action on `N` factors through a 2-group quotient of `G/St_G(n)`. The fixed-vector argument uses only elementary `F_2`-linear algebra. The proof constructs a central involution `a` with root swap via the all-vertex section-surjectivity `K_v=G`, which follows from `K_0=K_1=G` and self-similarity. The centrality equations have all section/composition orders consistent. The final direct product `G≅G×C2` contradicts finite generation through abelianization, so finite generation is essential (an infinitely generated group could absorb a `C_2`); finite-state supplies finite generation.
3. **D54-1 does not exclude finite normal subgroups in arbitrary level-transitive self-similar binary groups** when `K_i<G`. In that setting the section `a` of a central involution is only central in the section-image subgroup `K_v`, and the graph/Goursat step collapses. No extension is asserted.
4. **M2 reduction audit.** The Goursat coordinate-kernel normal-subgroup argument requires `R_i` finite to guarantee `P_i` finite; under the finite-rigid hypothesis this holds. Ruling out `R_0≠1` also rules out `R_1≠1` symmetrically. After D54-1, `S≅G` and D32-2 hold with no finite kernel, so `θ^n(G)` is genuinely isomorphic to `G`. The van Limbeek conditional requires a chain of **normal** copies; the text explicitly identifies why `θ^2(G)` can fail to be normal. No unconditional virtual solvability claim is made.
5. **L1 audit.** D54-4 is a criterion, not a proof of L1. The finite-normality/continuity direction was stated carefully: `π_i` are continuous in the tree filtration; the possible kernel of the profinite extension is exactly `\hat R(v)` at level 1, and compactness makes trivial kernel equivalent to inverse continuity. For Bellaterra, the computations use only finite quotients through level 5 and word-action evaluations through level 7; they verify `m=4..7` only. No conclusion about `\hat R` for Bellaterra is claimed without the all-`n` conjecture. Finite-level `R_n≠1` (through `n=10`) is not evidence for `\hat R≠1`; the trend of images at fixed low levels is consistent with `\hat R=1` (trivial).
6. **M1 audit.** The Bellaterra proper-`K` case is retained as VF. The just-infinite finite-index/`R≠1` exclusion uses finiteness of the union/core of finitely many `G`-conjugates; it does not apply to infinite-index `K_i`. The index-2 self-copy observation for trivial-rigid finite-index `K_i` is elementary but shows the scale-invariance obstruction shared with M2.
7. **Computation compliance.** All checks were single-threaded and light; quotient BFS only through level 5; no GAP and no heavy BFS. Only this report file was written; no shared docs were modified.

---

## 6. Exact open remainder after D54

- **M1.** Let `G≤Aut(T_2)` be finite-state, level-transitive, self-similar with finite rigid stabilizers and proper `K_i<S` image. Prove `G` VF or VS. Remaining subcases: (a) non-VF/non-VS with finite-index proper `K_i` and `R_i=1` (index `m>2`; scale-invariance with an index-2 self-copy isomorphic to `K_i`); (b) non-VF/non-VS finite-index proper `K_i` with `R_i≠1` outside the just-infinite case; (c) all infinite-index proper `K_i`. Bellaterra (`m=2`, VF) must remain included.
- **M2 (now only trivial `R_i`).** `G` binary finite-state level-transitive self-similar, `K_0=K_1=G`, `R_0=R_1=1`; `S≅G` index-2 endomorphism `θ`; no finite normal subgroup (D54-1); `χ=0`, all `L²` Betti numbers zero. Prove `G` VS or VF, or produce a finite-state non-VF/non-VS example. By D54-2, the only remaining obstruction is failure of normality of the iterates `θ^n(G)` (or absence of any normal chain of finite-index copies isomorphic to `G` with trivial intersection). Abstract `F_2×Z` remains the sharp group-theoretic obstruction.
- **L1.** Prove `\hat R(v)` infinite ⇒ `rist_G(v)` infinite for finite-state level-transitive `G`, or construct a counterexample. Concrete open tests: (a) prove Bellaterra's `β(St_G(m))⊆St_G(m-3)` for all `m≥4` (Conjecture D54-B), which by D54-4 settles `\hat R=1` (trivial) for Bellaterra; (b) prove unboundedly many trivial lamplighter `R_N` to use D32-4; (c) general continuity of section maps on profinite completions. Need a counterexample only if `R_n(v)≠1` cofinally (D32-4).

---

## 7. Cross-route reuse

- **D54-1** applies to every binary section-surjective (`K_0=K_1=G`) level-transitive self-similar f.g. group, not only finite-rigid ones. Any Route A/B/C proposal or finite-quotient screen that relies on a finite normal subgroup/direct finite factor in such a group is obstructed. It also explains why Goursat finite coordinate kernels at level 1 cannot persist when `K=G`: they would be finite normal subgroups.
- **D54-4** is the reusable profinite-continuity criterion for section isomorphisms; it applies to Bellaterra-type free-product/proper-`K` actions and to any leaf/section analysis where discrete section isomorphisms are known but profinite extensions are in question.
- **D54-2/scale-invariance obstruction** feeds Route A/D scale-invariant group analyses: normal self-copy chains imply virtual abelianity (van Limbeek), while non-normal iterates are the only escape; this is a general diagnostic for any finite-index self-embedding mechanism (D38 scale-invariant list, M1 finite-index, M2).
- **Finite-normal exclusion** also constrains Route B/C product-cube constructions with finite kernels: in a binary `K=G` level-transitive self-similar ambient group, no nontrivial finite normal factor can supply a cheap independent finite layer.
