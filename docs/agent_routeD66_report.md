# Route D66 report: Gate D-E residual (finite-rigid frontier after D64) (2026-12-21)

Scope: focused Route D task **D66** on the finite-rigid residual of **Gate D-E**. Read `docs/no_automata_survives_proof_plan.md` (renewed plan), `docs/route_recovery_plan_2026-12-20.md`, `docs/strategic_research_frame_2026-12-20.md`, `docs/cross_route_transfer_matrix.md`, reports D32, D54, D58, D59, D60, D61, D62, D63, D64, and the relevant matrix rows. No shared docs edited; only this report written. All computation was light, single-threaded Python. Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESES**, **COMPUTATIONAL**, **OPEN / GOAL**, **REFUTED (logical/scope correction)**.

---

## 0. Headline

1. **D-A′ remains REFUTED (D63); D-E is not proved.** The residual (iv) of D-E must be stated more sharply than in D64: a residual group cannot merely have all linear images **virtually solvable**; it must have all linear images **virtually nilpotent** (and no non-linear VS non-VN or non-elementary VF quotient), because a VS non-VN linear image already has exponential conjugacy growth by BCLM Theorem 1.1/BC and transfers by D64-2. Under exponential word growth and not VF/VS, the residual is exactly a nonlinear, class-poor, finite-rigid group all of whose linear images are virtually nilpotent.
2. **No certified finite-state finite-rigid residual example is known.** The known families exit through VF, VS, or a non-VN linear/linearizable quotient, or have infinite rigid stabilizers in their standard tree action; the D58–D61 open classes remain uncertified.
3. **PROVED (D66-2):** In the Nekrashevych–Pete coset-tree construction `G=A⋉H` (Theorem 1.1), if the first index `[H:H_1]≥3`, then all discrete rigid stabilizers `rist_G(v)` (non-root `v`) are trivial. This removes the a priori tree-action obstruction for nonabelian `H`, but N–P give no verified finite-state nonabelian-`H` example; all their explicit examples have abelian `H` and are already class-ruled by D64-5/BC.
4. **No proof of emptiness of (iv) emerges from D62-1/D62-2/D54-1/D59-1/D32.** The smallest binary obstruction is isolated: trivial rigid + `K_i=G` (M2) with an index-2 self-copy `S≅G`, non-normal iterates allowed, non-VF/non-VS, nonlinear, and all linear images virtually nilpotent; D63 realizes every structural property except nonlinearity/no-linear-quotient. The proper-`K_i` case is additionally blocked by loss of a tree/self-similar action on the abstract quotient `Q`.
5. **D54-B (`β(St_G(m))⊆St_G(m−3)` for Bellaterra all `m≥4`) is not proved.** It reduces to the global statement `|depth(τ(w))−depth(w)|≤3` for `τ` swapping `a↔b`, fixing `c`, in `G=C_2*C_2*C_2`; this was verified exactly on all reduced words of length `≤10` (max observed loss `3`), extending the finite-level D54 checks only computationally. The all-length inclusion remains OPEN.

---

## 1. Exact logical anatomy of Gate D-E residual — **PROVED reduction**

### 1.1 Quotient/virtual-quotient sieve

Let `G` be finitely generated with finite symmetric generating set `S`.

- **D64-2 (PROVED):** for every epimorphism `π:G→Q`,
  `c_{G,S}(n) ≥ c_{Q,π(S)}(n)`.
- **Virtual quotient corollary (PROVED; combine D64-2 and D64-3(3)):** if `H≤G` has finite index and `Q` is a quotient of `H` with exponential conjugacy growth, then `G` has exponential conjugacy growth. Indeed `H` has exponential classes by D64-2, and `G` does by finite-index transfer (pass to the normal core). Thus a quotient of a finite-index subgroup is as useful as a quotient of `G`.
  - In particular, if `Q=S/(R_0R_1)` from D62-1 has exponential classes, then `G` does (`S` has index 2 in `G`), even though `Q` need not be a quotient of `G` itself.

The proved quotient triggers are:

1. **Non-VN linear image:** any hom `ρ:G→GL_d(F)` (or of a finite-index subgroup) with `ρ(G)` not virtually nilpotent. Then `ρ(G)` is f.g. linear and non-VN, so BCLM Theorem 1.1 gives exponential conjugacy growth, and D64-2/virtual transfer gives it for `G`. If the image is non-VS, BCLM Theorem 1.2 even gives the uniform `c(d)` characteristic-polynomial rate.
2. **VS non-VN quotient:** any quotient (linear or not) that is virtually solvable but not virtually nilpotent has exponential classes by BC (D64-1.2/D4); transfer by D64-2.
3. **VF non-elementary quotient:** any quotient that is virtually free and non-elementary has exponential classes by D3; transfer by D64-2.

A hypothetical T-counterexample therefore has **no such quotient or virtual quotient**.

### 1.2 Linear vs nonlinear; correcting “all linear quotients virtually solvable”

Let `G` have exponential word growth.

- If `G` is **linear** (has a faithful finite-dimensional representation over some field), then its faithful image is isomorphic to `G`:
  - if `G` is VN, Gromov gives polynomial word growth, contradiction;
  - if `G` is VS non-VN, exit (ii)/BC applies;
  - if `G` is not VS, the faithful image is non-VS linear, exit (i) applies.
  Hence a residual exponential-growth group must be **nonlinear over every field**.
- However, **nonlinearity alone is not residual**: a nonlinear `G` can have a non-VS linear quotient (for example, a product with a non-VS linear factor), and then exit (i) + D64-2 still applies. Residual requires both nonlinearity and the absence of any non-VN linear quotient/virtual quotient.
- **Correction to D64 wording (REFUTED as sufficient residual formulation):** “all linear quotients are virtually solvable” is not enough. An infinite virtually solvable linear quotient `Q` may be VS non-VN; then BCLM Theorem 1.1 (linear non-VN) or BC gives exponential classes of `Q`, and D64-2 transfers them to `G`. Such a `G` is already class-exponential and must not be placed in residual (iv). The correct condition is:
  \[
    \text{every linear image of }G\text{ (and of finite-index subgroups) is virtually nilpotent.}
  \]
  This is strictly stronger than “every linear image is virtually solvable”. It still permits infinite VN linear images (e.g. `Z^r`, nilpotent quotients), whose class growth is only polynomial and gives no exponential transfer.
- An infinite VS linear quotient **is logically allowed** under “all linear images are virtually solvable” and does not imply `G` itself is VS. It may be VS non-VN and then D64-2 + BC closes `G`, or VS VN and then gives no exponential conclusion. It may also happen that all linear images are finite/trivial (e.g. a just-infinite nonlinear group such as Grigorchuk's group: every linear representation of a just-infinite nonlinear group has finite image), so “all linear images VS” does not guarantee an infinite linear quotient either.

### 1.3 Finite quotients cannot decide the residual

Every finite quotient is virtually trivial, hence both virtually nilpotent and virtually solvable. It has bounded conjugacy growth and cannot be a non-VN linear image or a VS non-VN/VF non-elementary quotient. In particular:

- finite-level permutation quotients `G_n` are finite 2-groups for binary tree actions (and finite groups in general), so all are VN/VS regardless of whether the abstract finite group is non-solvable (e.g. `A_5` is finite, therefore virtually solvable and VN);
- failure of finite-level solvability/nilpotency tests cannot distinguish residual (iv) from finite/VS/VN behavior;
- finite quotient data, absence of short linear relations, or finite-level surjectivity cannot certify absence of a non-VN linear quotient. Only an actual infinite representation/quotient theorem or an all-level structural proof can do that.

### 1.4 Sharpened D-E residual (D66-1) — **PROVED logical form**

Assume `G` is finitely generated, finite-state, level-transitive, has finite discrete rigid stabilizers, and has exponential word growth. Put `G` in **residual (iv′)** when none of the following holds:

1. `G` is VF (under exponential growth this forces non-elementary VF ⇒ D3);
2. `G` is VS (under exponential growth this forces VS non-VN ⇒ BC);
3. some finite-index subgroup quotient is VF non-elementary, VS non-VN, or has a non-VN finite-dimensional linear image over some field.

Equivalently, outside exits (i)–(iii) and all their quotient consequences, a residual group must satisfy:

- `G` is nonlinear over every field;
- every linear image of `G` (and of finite-index subgroups) is **virtually nilpotent**;
- every virtually solvable quotient is virtually nilpotent;
- every virtually free quotient is virtually cyclic (hence VN/polynomial);
- `G` is not VF and not VS.

All listed exits (including the strengthened linear/quotient exits) are **PROVED UNDER LITERATURE HYPOTHESES** (D3, BC, BCLM, D64-2). Residual (iv′) itself remains **OPEN**.

---

## 2. Known families and finite-rigid candidates

### 2.1 Standard known families

| Family | Rigid stabilizers in standard tree action | Gate D-E exit / obstruction |
|---|---|---|
| Bellaterra `C_2*C_2*C_2` (binary; proper `K_i` index 2, trivial rigid) | trivial (D9/D32) | **VF non-elementary (iii)** by D3. Proper-`K` M1 is genuinely allowed. |
| Finitely generated free products of finitely many finite groups realized as automaton groups | typically trivial/infinite depending action; Bellaterra and free groups are the standard cases | Non-elementary virtually free ⇒ **VF (iii)**; cyclic/finite ⇒ VN/polynomial. |
| Grigorchuk group, GS3, Hanoi3, Basilica, `Bas_s(O_m^d)` | **infinite** rigid stabilizers in their standard actions (branch/weakly branch; Grigorchuk/GS3/Hanoi3 are branch; Basilica weakly branch; D14/D16/D34) | Outside finite-rigid D-E; intermediate growth for Grigorchuk, branch growth/class questions elsewhere. Hanoi3 has finite rigid *kernel* in the profinite sense (Garrido–Šunić), but its discrete level rigid stabilizers are infinite because it is branch; do not confuse kernel with discrete rigid. |
| Lamplighter `F≀Z`, `BS(1,m)` | trivial in checked finite-state models (D63) | **VS non-VN (ii)** ⇒ BC exponential classes. |
| Affine `A⋉Z^d`, including D63 `B(2,Z)⋉Z^2`, `GL_2(Z)⋉Z^2` | trivial in affine/N–S actions | Faithful affine linearization exists. If not VN ⇒ **linear exit (i)**; if VN ⇒ polynomial via D64-4. No residual candidate. |
| `a3_094` and similar pro-2 candidates | infinite torsion rigid (U2 record) | Not finite-rigid. |
| D58–D61 open sweep classes | mostly uncertified; binary bireversible classes only have trivial `Rist(1)` under binary literature hypotheses | **OPEN**; not certified non-VF/non-VS, nonlinear, or lacking non-VN linear quotients. |

### 2.2 Nekrashevych–Pete Theorem 1.1 with nonabelian `H` or nontrivial `A`

Verified scope (D63, N–P arXiv:0811.0220): `H` is countable scale-invariant with `H=H_0>H_1>…`, finite indices, `H_n≅H`, `∩H_n=1`; `A` is a countable automorphism group preserving every `H_n`, acting faithfully on each `H_n`, and `A⋉H_n≅A⋉H`. Then `G=A⋉H` acts faithfully and level-transitively on the right-coset tree of `(H_n)` with a trivial-stabilizer boundary ray.

The paper itself states that **in all its examples `H` is abelian** (lamplighter translation module, `Z[1/m]`, `Z^d`). It supplies no verified nonabelian-`H` finite-state example. Nevertheless, one can analyze the general coset action.

#### Lemma D66-2 (N–P coset action has trivial rigid stabilizers when `[H:H_1]≥3`) — **PROVED**

Let `G=A⋉H` act on the coset tree as in N–P Theorem 1.1, with `d=[H:H_1]`. If `d≥3`, then `rist_G(v)=1` for every non-root vertex `v`.

Proof. It suffices to treat the first-level vertex `H_1`. Write `g=(α,h)∈G`. The action is `H_n x↦H_n α(x)h`. Fixing `H_1` forces `h∈H_1`, so `g∈A⋉H_1`. If `g` lies in `rist_G(H_1)`, then for every level-1 coset `H_1 x` with `x∉H_1` and every descendant coset `H_n z` inside it (`z∈H_1 x`), we need
\[
  H_n\alpha(z)h=H_n z\qquad\text{for all }n,\ z\notin H_1.
\]
Because `∩_nH_n=1`, this gives `α(z)=z h^{-1}` for every `z∉H_1`.

Since `d≥3`, there exist `u,v∉H_1` with `uv∉H_1`: otherwise `(H\setminus H_1)(H\setminus H_1)⊆H_1`, and fixing `u∉H_1` would put the whole outside set `H\setminus H_1` inside the single left coset `u^{-1}H_1`, forcing `d-1≤1`. For such `u,v`, applying the formula to `u,v,uv` and using that `α` is a homomorphism:
\[
  (u h^{-1})(v h^{-1})=uv h^{-1}.
\]
Cancelling gives `h=1`, hence `α(z)=z` for all `z∉H_1`. For `w∈H_1`, choose `z∉H_1`; then `wz∉H_1`, so `α(w)z=α(wz)=wz`, hence `α(w)=w`. Thus `α=id` and `h=1`, so `g=1`. Level-transitivity gives triviality for every first-level `v`; deeper rigid stabilizers are contained in the first-level rigid stabilizer of their ancestor. ∎

For `d=2`, the proof fails: the outside set is a single (left) coset, so `(u h^{-1})(v h^{-1})` never gives a third outside product. A nontrivial rigid element supported on `H_1` would have the form `(α,h)` with `h∈H_1` and `α(z)=z h^{-1}` for all `z∉H_1`, extending to an automorphism of `H`; existence is not automatic. In the binary lamplighter degree-2 coset action (`H` abelian, `|F|=2`), it does not occur; Bellaterra/affine degree-2 cases have trivial rigid by direct proofs. No claim is made that every `d=2` N–P example has nontrivial rigid.

**Consequences for residual search.**

- If `d≥3`, the coset-tree action of `A⋉H` is automatically finite-rigid (trivial rigid), so tree-action rigid stabilizers do not block N–P candidates.
- If `A` has any Gate-D-E exponential exit (non-VN linear quotient, VS non-VN, VF non-elementary), then `G` has quotient `A` and exits too. If `H` has finite index in `G` (i.e. `A` finite) and has exponential classes, D64-3 transfers from `H` to `G`. If `H` is abelian, D64-5/BC covers `G` (affine/VN or VS/non-VN).
- The genuinely residual N–P candidate would need nonabelian `H` (or nonabelian/nonlinear `A`), `d≥3`, `G` not VF/VS, nonlinear, with all linear images VN, plus finite-state and exponential growth. No such finite-state example is supplied by N–P or by the verified literature; all N–P explicit examples use abelian `H`.
- An abstract warning (not a finite-state example, and typically intermediate growth): a just-infinite nonlinear group has all linear images finite; choosing `A=1` and a scale-invariant chain of index `≥3` would yield, via N–P + D66-2, a faithful level-transitive tree action with trivial rigid stabilizers. Grigorchuk's group is just-infinite, nonlinear, and has all linear images finite, but has intermediate word growth and infinite rigid stabilizers in its standard action; whether it supplies a convenient index-`≥3` N–P chain and whether that coset action is finite-state were not verified and would in any case lie outside the exponential-growth finite-rigid gate. This shows the abstract logical package “nonlinear + all linear quotients finite + trivial rigid tree action” is not intrinsically contradictory; finite-state + exponential growth is the missing structural input.

### 2.3 D58–D61 open sweep classes

- D58/D59 binary 4-state bireversible: 15 open classes have trivial `Rist(1)` under binary Grigorchuk–Savchuk hypotheses; five (`16307, 24429, 48018, 53722, 56140`) have exact proper `K_i` at finite levels 3/4 (D63). Their abstract type, infiniteness, non-VF/non-VS status, linearity, and existence of non-VN linear quotients are all **OPEN**.
- D60 ternary bireversible and D61 ternary/quaternary classes: binary essential-freeness theorems do not transfer; finite-rigid status itself is uncertified for the open classes.
- None of these has a certified non-VN linear quotient or a certified absence of one; finite-level permutation images are finite and therefore cannot decide. They are testbeds, not residual examples.

---

## 3. Can residual (iv) be proved empty from the available lemmas?

### 3.1 What the valid binary reductions do and do not give

For binary finite-state level-transitive self-similar `G` with finite `R_i=rist_G(i)`, put `S=St_G(1)`, `K_i=π_i(S)`, `F=R_0R_1`, `Q=S/F≅K_i/N_i` (D62-1).

- **D62-1:** `G` is VF iff `Q` is VF; `G` is VS iff `Q` is VS. If `Q` is finite, `G` is finite. Hence if `G` is a residual exponential-growth candidate, **`Q` must be non-VF, non-VS, infinite**. Moreover, because `Q` is a quotient of index-2 subgroup `S`, any virtual-quotient exponential exit of `Q` already forces `G` exponential.
- **D54-1/D59-1:** if `K_i=G` and `R_i` finite, then `R_i=1`; then `S≅G` via both sections and `S` is the graph of an automorphism `α` of `G`. This gives an injective index-2 self-embedding `θ:G→G` with image `S`, `χ(G)=0`, all `L²`-Betti numbers zero (D32-2), and no finite normal subgroup. It does **not** force VF/VS because `θ²(G)` can be non-normal and `∩θ^n(G)` can be infinite (D63).
- **D62-2 finite-index proper `K_i`:** if `R_i=1`, `m=[G:K_i]<∞`, then `Q=S≅K_i` and `G` has an index-2 copy `S` isomorphic to a proper finite-index subgroup `K_i` of index `m` (`m=2` in Bellaterra/VF; `m=2` also forced by D62-1 in finite trivial-rigid groups). For `m>2` or `K_i\not\le S`, one obtains finite-index self-copy/two-index patterns. Van Limbeek's theorem closes only an **ambient-normal** infinite chain of isomorphic finite-index copies with finite intersection; normality/iterability are not automatic.
- **Nontrivial finite rigid `R_i`:** gives a nontrivial finite normal subgroup inside `K_i`; excludes just-infinite finite-index `K_i` by D54-3(4), but not general residual groups. Degree `≥3` has no binary Goursat/index-2 reduction.

### 3.2 Why these do not close residual

1. **Loss of self-similarity on `Q`:** D62-1 produces only an abstract quotient `Q=S/F`; it has no inherited faithful tree action, self-similarity, or finite-state structure. D54-1, D59-1, Goursat finite-normal exclusions, and branch/SIP theorems cannot be reapplied to `Q`.
2. **No linear quotient extraction:** none of D32/D54/D62 constructs a linear representation from finite-state tree data. A group can be finite-state, non-VS, non-VF, and nonlinear with all linear images finite (Grigorchuk is the standard example, albeit with infinite rigid stabilizers and intermediate growth). Thus the existing finite-normal/Goursat/Euler lemmas provide no route to exits (i)–(iii).
3. **Normal-iterate failure is real:** D63 shows a binary finite-state level-transitive trivial-rigid `K_i=G` group with `S≅G` can be non-VF/non-VS and nonlinear as a tree group? — precisely, the **abstract group is linear** (`B(2,Z)⋉Z^2` embeds in `GL_3(Z)`), `θ²(G)` is non-normal, `∩θ^n(G)=B(2,Z)` is infinite, and all non-VS content lies in the linear quotient. It therefore simultaneously shows the D62/D54 normal-chain obstruction is genuine and that a non-VN linear quotient is the missing exit.
4. **No theorem forces linearity from finite-state + finite-rigid + exponential growth.** Bondarenko–Kivva explicitly leave linearity of bireversible automaton groups as an open direction in the literature; the D58–D61 open finite-rigid/bireversible classes are precisely untested for linear quotients. D66 does not prove such a theorem.

### 3.3 Smallest structural obstructions (isolated)

- **Obstruction A (sharpest binary M2 residual):** A binary finite-state level-transitive self-similar group `G` with exponential growth, `R_0=R_1=1`, `K_0=K_1=G`, `G` not VF/VS, **nonlinear**, and all linear images of `G` and its finite-index subgroups virtually nilpotent. It must automatically satisfy D54-1, D32-2 (`S≅G`, index-2 `θ`, `χ=0`, `L²`-Betti vanishing), and must avoid any ambient-normal finite-intersection self-copy chain. D63 satisfies all structural items except the bold nonlinear/all-linear-VN condition (its natural linearization is non-VN); proving no such `G` exists would be a genuine new nonlinear finite-state theorem.
- **Obstruction B (binary M1 proper `K_i`):** `R_i=1`, `K_i<G` proper (finite- or infinite-index), `Q=S` has no inherited tree action, and `Q` itself avoids all exponential quotient exits. Finite-index case additionally has a finite-index self-copy pattern; no Euler/normal-chain argument works outside VF or ambient-normal chains. Bellaterra realizes the allowed `m=2` VF case, so any proof must retain it.
- **Obstruction C (nontrivial finite rigid or degree `≥3`):** finite `R_i\ne1` yields only a finite normal subgroup and cannot be removed while preserving finite-state; degree `d≥3` lacks the index-2 Goursat quotient reduction entirely.
- **Obstruction D (N–P / general nonlinear):** construct or rule out a finite-state exponential-growth group with trivial rigid stabilizers, all linear images VN, and no VS/VF exponential quotient. N–P + D66-2 shows that outside finite-state, the coset-tree action obstacle can be removed when `[H:H_1]≥3`; an exponential-growth just-infinite nonlinear scale-invariant `H` would be a conceptual source, but no such finite-state example is known.

No emptiness proof and no counterexample is obtained. The honest open remainder is A (or B/C/D if A is excluded).

---

## 4. D54-B Bellaterra continuity bound — finite evidence and exact obstruction

Recall Bellaterra: `G=C_2*C_2*C_2=<a,b,c | a^2=b^2=c^2=1>` with `a=(c,c)σ`, `b=(a,b)`, `c=(b,a)`, `H=ker χ_c=<a,b,cac,cbc>`, and `β:H→H` swaps `a↔b`, `cac↔cbc`. Define `τ∈Aut(G)` by `τ(a)=b`, `τ(b)=a`, `τ(c)=c`; then `β=τ|_H`.

Let `depth(w)` be the smallest `n` such that `w` moves a vertex of level `n` (so `depth(w)>m` iff `w∈St_G(m)`). If the **global Lipschitz bound**
\[
  |\operatorname{depth}(\tau(w))-\operatorname{depth}(w)|\le 3
  \qquad\text{for every reduced }w\in\{a,b,c\}^*
\tag{GL3}
\]
holds, then for `h∈H∩St_G(m)` we have `depth(h)>m`, hence `depth(β(h))=depth(τ(h))>m-3`, i.e. `β(h)∈St_G(m-3)`; this proves D54-B for all `m≥4`. Conversely D54-B only concerns `h∈H` and deep words, so (GL3) is a strictly stronger sufficient statement (it also matches the finite max loss observed below).

**New finite check — COMPUTATIONAL.** Exact tree-portrait evaluation in the free product (`a,b,c` involutions) for all reduced words of length `≤10` (3,070 words) found:
- maximum of `depth(w)-depth(τ(w))` is `3`, attained e.g. at the length-8 reduced `H`-generator sequence
  `(3,2,1,3,2,3,1,3)` in the basis `x_0=a,x_1=b,x_2=cac,x_3=cbc`, with `depth(w)=6` and `depth(τ(w))=3` (here `τ` is applied letterwise on the `a,b,c` expansion and freely reduced);
- no word of length `≤10` has absolute loss `>3`.

This complements D54's finite-level proof of `β(St_G(m))⊆St_G(m-3)` for `m=4,5,6,7`; neither is an all-`n` proof.

**Exact obstruction to a short symbolic proof.** `τ` is an automorphism of the abstract free product, but it is **not induced by conjugation in `Aut(T_2)`** (any tree automorphism conjugation preserves tree depth exactly, whereas `τ` changes depth by up to 3). Proving (GL3) requires controlling how the free-product letter substitution `a↔b` shifts the Boolean tree portrait at all depths. Equivalently, D54-B is the all-`n` congruence-filter inclusion
\[
  \tau(\operatorname{St}_G(n+3))\subseteq \operatorname{St}_G(n)\quad(n\ge1),
\]
i.e. that `τ` descends to compatible epimorphisms `τ_n:G_{n+3}↠G_n` sending the generator images `(a,b,c)` to `(b,a,c)`. The finite D54 checks verify this for `n≤4`; the portrait check above is consistent with it but does not prove the all-`n` inclusion. A proof via free-product normal forms or contracting sections was not found; the exact missing step is an all-depth portrait/rewriting estimate for the swapping substitution. D54-B remains **OPEN**.

---

## 5. Adversarial audit

1. **Quotient vs subgroup checked.** D64-2 is for quotients; a quotient of a finite-index subgroup `H≤G` transfers by D64-2 to `H` then by D64-3(3) to `G`. This justifies treating `Q=S/F` (quotient of index-2 `S`) as a valid exponential-class detector. A subgroup with no quotient does not automatically transfer upward; no such claim is made.
2. **Linear vs nonlinear checked.** “Nonlinear” means no faithful finite-dimensional representation over any field. It neither implies nor is implied by “no non-VN linear quotient” without the non-VF/VS/exponential-growth hypotheses; both conditions are stated separately in D66-1. A faithful linear image of a non-VN group must be non-VN, so residual exponential groups are automatically nonlinear.
3. **VS vs VN correction checked.** If a linear image is VS non-VN, BCLM Theorem 1.1/BC supplies exponential conjugacy growth, so it must be excluded from a class-poor residual. Residual requires all linear images VN, not merely VS. Infinite VN images (`Z^r`, nilpotent) remain allowed and give only polynomial lower bounds. No illicit use of characteristic-polynomial growth in the VS case: BCLM Prop. 9.3 says `χ` is only polynomial there; BC is used instead.
4. **Finite quotient caution checked.** All finite quotients are VN/VS and have bounded class growth, even when their abstract group is non-solvable. No finite-level non-solvability test is promoted to a Gate-D-E exit; no finite-level test is claimed to prove absence of an infinite linear quotient.
5. **D-A′ not reused.** D-A′ remains REFUTED (D63). D-E exits and the residual are formulated without it. D63's group is used only as a structural witness for the failure of the normal-chain heuristic and as an example already killed by the linear quotient exit.
6. **N–P D66-2 audit.** The coset action formula was taken from N–P Theorem 1.1 as verified in D63 (`H_n α(x)h`). Root-stabilizer forcing `h∈H_1`, the descendant condition `α(z)h z^{-1}∈H_n` for all `n`, and use of `∩H_n=1` are exact. The `d≥3` product argument correctly forces `h=1`; extension to `H_1` uses `wz∉H_1` for `w∈H_1,z∉H_1`. No finite-generation/Baire/faithfulness input is hidden in this rigid-stabilizer calculation. For `d=2` no sharp classification is claimed.
7. **N–P scope checked.** The paper uses countably infinite (not necessarily f.g.) `H,A` in Theorem 1.1, but finite-state `G` is f.g., which forces any quotient `A` f.g.; the paper's explicit examples all take abelian `H`. No nonabelian-`H` finite-state example is invented. The abstract just-infinite/Grigorchuk paragraph is explicitly flagged as non-finite-state/unverified and intermediate growth; it is not used as a residual example.
8. **Hanoi rigid-kernel distinction checked.** Garrido–Šunić's finite rigid kernel for Hanoi3 does not make the discrete rigid stabilizers finite; Hanoi3 is branch, so level rigid stabilizers have finite index and are infinite. D62 already recorded this caution.
9. **D58–D61 statuses checked.** Open sweep classes are not promoted to trivial rigid in ternary/quaternary degree; binary bireversibility ⇒ trivial `Rist(1)` is only under the binary Grigorchuk–Savchuk hypotheses; absence of a rigid witness or finite certificate is not a proof of the opposite. None is called residual.
10. **D54-B computation audit.** The length-`≤10` free-product check evaluates reduced words in the abstract free product `C_2*C_2*C_2` under the exact Bellaterra tree action; it is a finite exact check, not a proof of (GL3). D54's finite quotient/word evaluations remain the authority for `m=4..7`. No all-`n` continuity or `\hat R=1` claim is promoted.
11. **No overclaim on residual emptiness/examples.** No proof that residual (iv′) is empty, no counterexample to T, and no certified finite-state residual example is claimed.

---

## 6. Exact open remainder and next step

**Proved/reduced this tick.**
- Exact quotient/virtual-quotient sieve and corrected D66-1 residual (`all linear images VN`, not merely VS; finite quotients excluded as decision data).
- D66-2: N–P coset-tree groups with `[H:H_1]≥3` have trivial discrete rigid stabilizers.
- Isolation of sharp binary obstruction A (`R_i=1,K_i=G`, nonlinear/all-linear-VN) and M1/profinite/degree obstructions B–D.
- D54-B reduced to the global depth-Lipschitz statement (GL3), checked exactly for words of length `≤10`.

**Exact open remainder.**
1. Prove or refute emptiness of D66-1 residual (iv′): construct a finite-state exponential-growth level-transitive group with finite rigid stabilizers, not VF/VS, nonlinear, all linear images VN, and no VS/VF exponential quotient.
2. Resolve the sharp binary M2 case A or the proper-`K_i` quotient-extraction case B; test the five exact binary proper-`K_i` bireversible codes `16307,24429,48018,53722,56140` and the D62 ternary proper-`K_i` classes for infinite non-VN linear quotients (not finite-level data).
3. Handle finite nontrivial `R_i` outside just-infinite and degree `≥3` without binary Goursat.
4. D54-B all `n`: prove (GL3) / `τ(St(n+3))⊆St(n)` or find a long-word loss `>3`.

**Next step.** Focus on obstruction A/B: (i) search the D58/D60/D61 candidate classes for a provable infinite linear quotient (e.g. an infinite-index normal subgroup with cyclic/nilpotent/Metabelian quotient) versus an all-level proof that all linear images are finite; (ii) try to turn (GL3) into a finite-state portrait-rewriting lemma for the Bellaterra swap `a↔b`; (iii) retain (iv′) only as an explicitly unpopulated residual, never as a proved empty set.

---

## Sources used/verified

- BCLM, *On conjugacy growth of linear groups*: https://arxiv.org/abs/1106.4773 , https://ar5iv.labs.arxiv.org/html/1106.4773
- Breuillard–de Cornulier, *On conjugacy growth for solvable groups*: https://arxiv.org/abs/1011.2987
- Nekrashevych–Pete, *Scale-invariant groups*: https://arxiv.org/abs/0811.0220 , https://ar5iv.labs.arxiv.org/html/0811.0220
- Bondarenko, *Conjugacy growth in branch groups*, Carpathian Math. Publ. 5 (2013) 14–18, DOI 10.15330/cmp.5.1.14-18: https://journals.pnu.edu.ua/index.php/cmp/article/view/3644 (abstract/scope: branch groups only; no finite-rigid applicability)
- Grigorchuk–Savchuk, *Self-similar groups acting essentially freely on the boundary of the binary rooted tree*: https://arxiv.org/abs/1212.0605
- Grigorchuk–Savchuk, *Liftable self-similar groups and scale groups*: https://arxiv.org/abs/2312.05427
- Garrido–Šunić, *Branch groups with infinite rigid kernel*: https://arxiv.org/abs/2310.06581
- Bondarenko–Kivva, *Automaton groups and complete square complexes*: https://arxiv.org/abs/1707.00215 (linearity of bireversible automaton groups left open)
- D32, D54, D58–D64 internal reports as cited above.
