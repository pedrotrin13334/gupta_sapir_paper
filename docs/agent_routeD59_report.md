# Route D59 report: ordered \((n,m)\) sweep Stage 2 — 4-state binary finite-rigid / D-A′ survivors (2026-12-20)

Scope: focused Route D task **D59** on universal gate **D-A′** (finite rigid stabilizers ⇒ virtually free or virtually solvable), ordered \((n,m)\) sweep **Stage 2**: the 4-state binary finite (nontrivial) rigid stabilizer stratum and D-A′ survivors. Read `docs/agent_routeD58_report.md`, `docs/agent_routeD54_report.md`, `docs/agent_routeD32_report.md`, `docs/agent_routeD38_report.md`, `docs/cross_route_transfer_matrix.md`, `docs/route_recovery_plan_2026-12-20.md`, and the D-A′ ledger rows. No shared docs edited; only this report is written. All computation was light, single-threaded Python/SymPy (finite permutation groups on at most \(2^{16}\) leaves at level 4, bounded exact word-identity BFS caps 4000–6000, no GAP, no heavy BFS, no parallel agents). Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESES**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **REFUTED**, **GOAL/OPEN**.

**Headline.** General D-A′ and the finite-rigid 4-state binary stratum remain **OPEN**, but the finite-rigid stratum is sharply reduced and exact open candidates are isolated. We independently reproduced the D58 canonical 4-state pipeline (`7,276` minimal-4 symmetry classes) and the exact split `7,062` nontrivial-`Rist(1)` classes vs `214` remaining classes.

For the **7,062** classes with a certified nontrivial rigid element:

- **3,035 classes** have an original rigid witness whose nonidentity branch section has **infinite order** by an exact fixed-vertex section certificate (2,503 free-word, 532 exact-group equality). A further **136 classes** have a second rigid witness of certified infinite order found by deeper search (96 fixed-free, 40 fixed-group). Total **3,171 classes are proved to have an infinite-order element in a level-1 rigid stabilizer**, hence are not finite-rigid.
- Among the remaining 4,027 classes, **1,018** are proved to have **exact `K_0=K_1=G`** (exact membership word certificates plus D32-1 conjugacy). With a nontrivial rigid witness, the strengthened D54-1A (proved below without level-transitivity) forces the corresponding `R_i` to be **infinite**, not finite.
- **160 classes are proved finite groups** by exact Schreier-kernel certificates at level 4 (orders 8, 16, 32, 64, 128, 256, 512; all have proper `K_i` and nontrivial rigid stabilizers). Finite ⇒ virtually free/virtually solvable; these are positive **finite-rigid** D-A′ cases, not counterexamples.
- **2,713 classes remain exactly open in the 7,062 nontrivial-rigid stratum**: **435** have an original rigid element of exact finite order (orders 2: 360, 4: 67, 8: 8) and no infinite-order witness found (`435 = 242` with proved proper `K_i` + `193` with `K_i` only surjective at levels 3,4,5); **2,278** have an original rigid witness whose order is unresolved (`2,278 = 564` proved proper `K_i` + `1,714` `K_i` only finite-level surjective). No infinite-order rigid element was certified in these 2,713, and no finite group certificate was obtained.
- In the D58 remaining **214** classes, **44 classes are proved finite groups** (orders 4,8,16; 40 abelian, 4 nonabelian) and all 44 have **trivial `Rist(1)`** at their faithful level; this includes four of D58's open 131 non-bireversible classes `3423, 4074, 14719, 15339` (three of them the previously non-level-transitive open codes). D58's open 146 therefore drops to **142 open classes** (15 bireversible + 127 non-bireversible).
- No counterexample to D-A′ or T was found. Caponi's thesis PDF remained inaccessible; no finite-group count or classification is attributed to Caponi.

---

## 1. New/reusable exact criteria

### D59-1 (D54-1 finite-normal exclusion does not need level-transitivity) — **PROVED**

Re-auditing the D54-1 proof shows level-transitivity is never used. Let \(G\le\operatorname{Aut}(T_2)\) be finitely generated and self-similar (finite-state groups qualify), with root action onto \(C_2\) and \(K_0=K_1=G\), where \(K_i=\pi_i(\operatorname{St}_G(1))\). Then \(G\) has no nontrivial finite normal subgroup. Consequently D54-1A holds without level-transitivity: if \(K_0=K_1=G\) and \(R_i=\operatorname{rist}_G(i)\) is finite, then \(R_0=R_1=1\).

*Proof audit.* Every finite subgroup of \(\operatorname{Aut}(T_2)\) is a 2-group: faithfulness gives some \(n\) with injective restriction to \(\operatorname{Aut}(T_{2,n})\), a finite 2-group. For \(1\ne N\triangleleft G\) finite, choose \(n\) with \(N\cap\operatorname{St}_G(n)=1\); the conjugation action of \(G\) on \(\Omega_1(Z(N))\) factors through the 2-group \(G/\operatorname{St}_G(n)\), so there is a central involution \(z\in Z(G)\). The all-vertex section-surjectivity \(\pi_v(\operatorname{St}_G(v))=G\) follows by induction from \(K_0=K_1=G\) and self-similarity alone. The remaining D54-1 argument (central root-swap section \(a=(u,u^{-1})\sigma\), centrality forcing \(S=\{(x,uxu^{-1})\}\), then \(G\cong G\times C_2\) contradicting finite generation via \(G_{\mathrm{ab}}\)) uses only \(K_0=K_1=G\), binary degree, and finite generation. There is no level-transitivity step. ∎

This strengthening is what lets D54-1A eliminate arbitrary minimal-4 classes, including non-level-transitive ones, whenever \(K_i=G\) is certified.

### D59-2 (finite-order test and fixed-vertex infinite-order certificate) — **PROVED**

Let \(u\in G\) be a word in the 4-state binary automaton.

1. **Finite order:** if exact `word_identity(u^{2^j})` is `True`, then \(u\) has order dividing \(2^j\). Binary tree torsion is always a 2-power (finite subgroups of \(\operatorname{Aut}(T_2)\) are 2-groups), so testing powers of two suffices for exact finite-order certification. Caps returning `None` are inconclusive, never identity.
2. **Infinite order:** suppose \(M\) is even, \(u^M\) fixes a nonempty vertex \(v\) pointwise, and
   \[
     (u^M)|_v = u^r \quad\text{in }G,\qquad r\ \text{odd}.
   \]
   Then \(u\) has infinite order. Indeed, iterating along the repeated path \(v^n\) gives \((u^{M^n})|_{v^n}=u^{r^n}\). If \(u\) had finite order \(T=2^s\), choose \(n\) with \(T\mid M^n\); then \(u^{M^n}=1\), so its section is trivial, contradicting \(T\nmid r^n\). The implementation certifies the equality either by free reduction or by exact `word_identity(s(u^r)^{-1})=True`; it requires the fixed-path condition.

*Refuted heuristic.* Equality of a section of a power of \(u\) to \(u^r\) at a **nonfixed** vertex does **not** imply infinite order. The global-complement automorphism \(g=(g,g)\sigma\) in the minimal-one-state automaton has order 2 and satisfies \(g|_0=g|_1=g\) at nonfixed child vertices. D59 discarded all nonfixed-section "certificates".

### D59-3 (certifying \(K_i=G\) or \(K_i<G\)) — **PROVED / COMPUTATIONAL CERTIFICATE**

Fix a Schreier generating set \(t_1,\dots,t_7\) of \(S=\operatorname{St}_G(1)\). Then the sections \(t_j|_i\) generate \(K_i\).

- **Properness:** if the finite-level image \(H_i^{(n)}=\langle \pi_n(t_j|_i)\rangle\) is strictly contained in \(G_n=\pi_n(G)\) at some finite level \(n\) (equivalently misses the image of some state generator), then \(K_i<G\). This is an exact finite-level proof, not an assumption that finite-level behaviour persists.
- **Equality:** if \(H_i^{(n)}=G_n\) and for every state generator \(q\) one finds a word \(w_q\) in the \(t_j|_i\) whose level-\(n\) image equals that of \(q\) and verifies `word_identity(q w_q^{-1})=True`, then \(q\in K_i\) for all \(q\), so \(K_i=G\). By D32-1(3), \(K_0\) and \(K_1\) are conjugate in \(G\), so certifying one \(K_i=G\) proves both.

Finite-level surjectivity *alone* was always recorded as `surj_diag`, never as equality.

### D59-4 (exact finite-group certificate by Schreier kernel) — **PROVED / COMPUTATIONAL CERTIFICATE**

If at some level \(n\) the full transversal/Schreier generators of \(\operatorname{St}_G(n)\) (coming from a transversal of the finite quotient \(G_n\)) all satisfy exact `word_identity` = `True`, then \(\operatorname{St}_G(n)=1\), so \(G\) injects into \(G_n\) and \(G\cong G_n\) is finite. This is an exact finite certificate at level \(n\), not a quotient-plateau heuristic. Levels up to 4 were used; at level 4 every certified finite group was checked on all Schreier generators with word-identity cap 4000.

---

## 2. Reproduction of the 4-state space and witness pipeline

**COMPUTATIONAL.** With the encoding `state code = σ + 2·s0 + 8·s1`, packed at 5 bits/state, the raw space is \(32^4=1{,}048{,}576\). Minimization plus canonicalization under \(S_4\) (states) × \(S_2\) (alphabet swap) × inversion reproduces exactly:

- minimal-4 raw automata `586,752`, canonical minimal-4 classes **`7,276`**;
- exact rigid-witness search reproduces **`7,062`** eliminated classes and the same remaining **`214`** classes (D58's 146 known open classes plus 62 abelian plus 6 literature-identified bireversible classes; all 29 bireversible classes survive every stage).

The witness search uses: local trivial-section states; exact single-Schreier-generator identity tests; free-empty section products of signed Schreier generators through length 6; exact group-identity section products through length 4 (with length-5/6 targeting for the five D58 L5/L6 classes `68892, 68919, 54735, 73852, 121149`, all found). Every rigid elimination has a verified identity section and a nontrivial other section (finite-level parity witness or exact `word_identity=False`).

---

## 3. Angle 1 — orders of the exact rigid witnesses

For every one of the 7,062 eliminated classes, the nontrivial branch section \(u\) of the certified rigid element was extracted and tested. The original rigid element \(W\in\operatorname{St}_G(1)\) has sections \((1,u)\) or \((u,1)\) (root action trivial), so \(\operatorname{ord}(W)=\operatorname{ord}(u)\) and an infinite-order \(u\) certifies an infinite-order element in the corresponding level-1 rigid stabilizer.

| Original witness-section status on 7,062 classes | Count | Label |
|---|---:|---|
| Exact finite order, certified by `word_identity(u^{2^j})=True` | **904** | COMPUTATIONAL CERTIFICATE |
| Infinite order, certified by fixed-vertex section relation (D59-2) | **3,035** | COMPUTATIONAL CERTIFICATE |
| No finite order through tested powers and no D59-2 certificate | **3,123** | GOAL/OPEN |

Finite orders found: order 2: **799**, order 4: **95**, order 8: **10** (no order 16 or higher among certified finite witnesses). Infinite certificates split into **2,503** free-word section equalities and **532** exact-group section equalities; powers \(M=2,4,8,16\) gave 2,176 / 747 / 111 / 1 certificates respectively.

Unresolved witnesses: in **2,822** cases exact `word_identity` returned a finite-level `False` witness up to exponent 256 (no cap hit); in **301** cases a word-identity BFS cap was hit. The level-5 permutation order of \(u\) was 2: 85 classes, 4: 530, 8: 1,228, 16: 1,044, 32: 230, 1: 6. These classes are **not** claimed infinite: absence of a found infinite-order certificate is not a proof of finite order, and finite-level nonidentity of powers is not an infinite-order proof.

A deeper search on classes with finite original witness (below) found **136 additional infinite-order rigid witnesses** (96 free-word, 40 exact-group), reducing the finite-order-witness open set as recorded in §4. This shows explicitly why a single finite-order witness cannot establish finiteness of the rigid stabilizer.

*Branch audit.* An infinite-order witness supported on branch \(0\) proves \(\operatorname{rist}_G(0)\) (and the product of level-1 rigid stabilizers) infinite. It does not assert that every deeper or opposite-branch rigid stabilizer is infinite; no such overclaim is made. What is excluded is the global finite-rigid hypothesis (all vertex rigid stabilizers finite).

---

## 4. Angle 2 — \(K_i\), D54-1A, finite groups, and the exact finite-rigid candidates

### 4.1 \(K_i\) classification on the 4,027 non-original-infinite classes (plus the 214 residual)

**COMPUTATIONAL CERTIFICATES.** Using D59-3 at levels 3 (exact image/membership) and, for classes still finite-level surjective, levels 4 and 5 (SymPy permutation-group membership in degree 16 and 32; strict missing membership is exact):

| \(K_i\) status (all 4,241 = 4,027 + 214) | Count | Meaning |
|---|---:|---|
| `K_i=G` exact certificate | **1,094** | word identities at level 3; conjugacy completes both branches |
| `K_i<G` proved (strict finite-level image) | **1,128** | 701 at level 3, 333 at level 4, 94 further at level 5 |
| finite-level surjective at levels 3,4,5 only (`surj5`) | **2,019** | equality/properness open |

Restricted to the 4,027 classes with non-infinite original witness: `K_i=G` exact **1,018**, proved proper **1,062**, `surj5` **1,947**. (The residual 214 contribute 76 / 66 / 72.)

Among the 1,018 non-original-infinite classes with exact \(K_i=G\): 173 had finite-order witnesses and 845 had unresolved-order witnesses. Because each has a certified nontrivial rigid element, D59-1/D54-1A proves the relevant rigid stabilizer is **infinite** (if finite it would be trivial). These 1,018 classes are removed from the finite-rigid stratum even where the original witness happened to have finite order.

### 4.2 Finite groups proved by Schreier kernel certificates

**COMPUTATIONAL CERTIFICATES.**

- Among the 904 classes with finite-order original witness, **160 are proved finite groups** (faithful level-4 kernel certificate, all Schreier generators exact identity). Orders: 8 (17), 16 (43), 32 (22), 64 (12), 128 (41), 256 (24), 512 (1). All 160 have proved proper \(K_i\) (`K=G` would contradict D54-1) and, checked in the faithful level-4 permutation group, nontrivial rigid stabilizers in both branches. They are finite ⇒ VF/VS, hence **positive finite-nontrivial-rigid D-A′ cases**.
- Among the D58 residual 214 classes, **44 are proved finite groups** (orders 4:4, 8:26, 16:14), all with **trivial `Rist(1)`** in the faithful level quotient. Forty are abelian (32 non-bireversible, 8 bireversible); four are nonabelian non-bireversible: `3423, 4074, 14719, 15339`. All four were in D58's open 131 (the first, third and fourth were the three non-level-transitive open codes). They are finite ⇒ VF and outside the finite-nontrivial-rigid stratum, but they close four Stage-1 open classes positively.
- No finite group was certified among unresolved-witness classes with level-4 order ≤ 4096 (1,075 tested), nor among finite-witness classes with level-4 order in (512,4096] (169 tested). Classes with level-4 order 8192/16384/32768 were not given full level-4 Schreier enumeration; finiteness deeper remains open.

### 4.3 Additional infinite-order rigid witnesses and the exact finite-rigid candidate set

On the 571 finite-witness classes not eliminated by \(K_i=G\) or finiteness, we collected all short local/generator/pair rigid witnesses and ran D59-2; then ran free-empty products through length 6 and exact products through length 4, testing every found nontrivial section. This certified **136 further infinite-order rigid witnesses** (96 fixed-free, 40 fixed-group), leaving **435 open finite-witness classes**:

- **242** have proved proper \(K_i\) (123 strict at level 3, 119 strict at level 4; finite-level indices at level 3 were mostly 2, with 4 and 8 observed).
- **193** have \(K_i\) only finite-level surjective at levels 3,4,5 (`surj5`); exact tree equality vs proper dense image is open.
- Original witness finite-order split: 2 (360), 4 (67), 8 (8). For 424 of the 435 every rigid witness found by the searches has exact finite order; 11 also contain an additional witness whose order remains unresolved. All 435 are transitive on level 4 (diagnostic only), nonabelian (exact commutator tests), and none is proved finite.

The remaining **2,278** non-original-infinite unresolved-witness classes after removing \(K_i=G\) exact consist of:

- **564** with proved proper \(K_i\) (313 at level 3, 160 at level 4, 91 at level 5);
- **1,714** with \(K_i\) only surjective at levels 3,4,5.
- Original witness powers were nonidentity through exponent 256 in 2,041 cases and hit a word-identity cap in 237; no infinite-order certificate was obtained.

### 4.4 What D32/D54 say about the 435 finite-witness candidates

Every one of the 435 has a certified nontrivial element of finite order in a level-1 rigid stabilizer, so if it is finite-rigid it is a genuine finite-nontrivial-rigid case. None has exact \(K_i=G\), so D54-1A does not eliminate the 242 proper-\(K_i\) classes. They fall in M1:

- If \(G\) were finite, it would be positive VF (none certified).
- If infinite and \(K_i\) is finite, D54-3(1) forces \(G\) finite, contradiction; hence any infinite candidate must have infinite proper \(K_i\).
- If \(G\) is just infinite and \(K_i\) has finite index with \(R_i\ne1\), D54-3(4) forces a finite normal subgroup, contradiction; so an infinite finite-rigid counterexample cannot be just infinite with finite-index \(K_i\).
- In the VF non-elementary finite-index case, D32-1(5) forces \([G:K_i]=2|R_{1-i}|\), now necessarily even and \(\ge4\) since \(R\ne1\) (the trivial-rigid index-2 Bellaterra saturation is not available for nontrivial \(R\)).
- No candidate is proved VF, VS, or non-VF/non-VS; no counterexample.

---

## 5. Angle 3 — D58 open remainder and longer searches

D58's 214-class remainder was rechecked.

- **15 nonabelian bireversible open classes:** unchanged. By Grigorchuk–Savchuk Prop. 3.9 + 3.7 (binary finite-state scope only), all satisfy `Rist(1)=1` under literature hypotheses, so they are not finite-nontrivial-rigid cases; abstract group type remains open.
- **131 non-bireversible open classes:** four are now proved finite groups with trivial `Rist(1)` (`3423, 4074, 14719, 15339`), leaving **127 open**. For these 127 we found no rigid witness in free-empty products through length 6 or exact products through length 4 (all were already in the D58 residual); a full length-5/6 exact-product sweep was not completed because small-level quotient collisions cause large bucket sizes, so it was left bounded/inconclusive rather than run past light caps. Finite-level \(K_i\) data plus the exact `K_i=G` certificates from §4.1 are available for them.
- **62 abelian residual classes:** 40 are now proved finite groups (orders 4,8,16; trivial `Rist(1)`), 22 remain open; all 62 are outside T / D-A′ positive VS regardless.
- **6 literature-identified bireversible VF/VS classes:** unchanged; all have trivial `Rist(1)` under Prop. 3.9/3.7.

Thus the D58 open 146 (15 bireversible + 131 non-bireversible) is reduced to **142 open** (15 + 127), with four positive finite-group closures.

---

## 6. Ordered next stages

The ordered \((n,m)\) sweep now stands as follows.

1. **Stage 1 residual (parallel):** resolve the 142 open D58 classes (15 bireversible open types, 127 non-bireversible). For the 127, run collision-bounded L5/L6 exact witness search and finite-group kernel certificates at deeper levels; for the 15, only group-type classification is open (`Rist(1)=1` already by literature under binary scope).
2. **Stage 2 (this report) residual:** 2,713 open classes in the nontrivial-rigid 4-state stratum: 435 finite-order-witness candidates (`242` proper \(K_i\), `193` `surj5`) and 2,278 unresolved-witness classes (`564` proper, `1,714` `surj5`). Priority tests:
   - exact \(K_i=G\) vs profinitely-dense proper \(K_i\) for the 1,907 `surj5` classes (this is a concrete L1-flavoured subgroup-membership problem; finite-level surjectivity is not equality);
   - finite-group deeper-level certificates for the high level-4 order candidates;
   - for the 806 proved-proper-\(K_i\) candidates, test D32/D54 structural reductions (index/ Euler constraints, just-infiniteness, VF/VS screening) and search longer linear/word rigid relations;
   - test whether any of the 435 is an infinite non-VF/non-VS group with finite nontrivial \(R_i\) (would be a D-A′ counterexample).
3. **Stage 3 — 3-state ternary.** Raw count \((3!\cdot 3^3)^3=162^3=4{,}251{,}528\); use Burnside/orbit symmetry under \(S_3\) (states) × \(S_3\) (tree-alphabet conjugation, acting on root permutations by conjugation and permuting sections) × inversion before full enumeration. Replace binary Prop. 3.7/3.9 by the general local-trivializer/topological-freeness tests and the \(S_3\) product-permutation version of D58-1 exact word identity. Root action includes \(C_3\); finite torsion orders are no longer only powers of 2; level-1 rigid witnesses require two identity sections and one nontrivial section; generalized degree-3 Goursat coordinate-kernel constraints replace D32 binary. This tests whether binary essential-freeness/inversion phenomena and finite-rigid exclusions are special to degree 2.
4. **Stage 4 — 2-state \(m\)-ary / bounded activity.** Raw size for 2 states is \((m!\,2^m)^2\); do not naive-enumerate large \(m\). Classify by root-activity patterns (inactive/inactive, one active, both active) and bounded activity of active states; use \(S_m\) product-permutation exact word identity; test generalized degree-\(m\) Goursat fiber-product/Euler constraints (not yet proved), and check where trivial level-1 rigid stabilizers stop implying VF/VS. This tests the fixed-state/unbounded-alphabet axis separately from Stage 3's fixed-alphabet/small-state axis.
5. **Stage 5 — general structural gates:** prove D-A′/D-C′ structural statements directly to eliminate whole \((n,m)\) strata (M1 proper \(K_i\), residual M2 normality, L1 profinite lifting; and the Route-D′ class-growth gate).

---

## 7. Adversarial audit

1. **Caps.** Every `word_identity` BFS call returns `None` on cap overflow; every proof path tested `is True` or `is False` explicitly. Cap hits were recorded as unresolved/inconclusive (301 original unresolved witnesses and 237 in the 2,278 open unresolved classes; other searches similarly discarded capped checks). No cap hit was promoted to identity or nonidentity.
2. **Finite-level data are not all-\(n\).** Level-4/5 quotient orders, transitivity, finite-level \(K_i\) surjectivity (`surj5`), and finite-level index distributions are labeled **COMPUTATIONAL** diagnostics. The exact uses of finite levels are different: a strict subgroup image \(H_i^{(n)}<G_n\) proves \(K_i<G\) exactly; a Schreier-kernel identity certificate proves finiteness exactly; a state-membership word identity proves \(K_i=G\) exactly. No conclusion is drawn merely from growth or plateau of \(|G_n|\).
3. **One witness order.** An infinite-order rigid witness proves its specific branch rigid stabilizer (and the finite-rigid hypothesis fails), not that all other branch/deeper rigid stabilizers are infinite. A finite-order witness proves only a nontrivial finite cyclic subgroup, not finiteness of the whole rigid stabilizer; 136 finite-witness classes were eliminated precisely because a second infinite-order witness was found. D54-1A is the separate nonconstructive exclusion under \(K_i=G\).
4. **Section-equality hazard.** Nonfixed section equalities were rejected as infinite-order certificates; the global-complement order-2 counterexample is recorded. Fixed-vertex iteration in D59-2 is essential.
5. **D54-1 strengthening.** The no-level-transitivity proof was audited step by step (§1); D54-1A therefore applies even to non-level-transitive minimal-4 classes. This does not extend D54 beyond binary degree or beyond \(K_i=G\).
6. **Literature scope.** Grigorchuk–Savchuk Prop. 3.7/3.9 are used only for binary finite-state automata; they are not applied to ternary/m-ary, to non-finite-state groups, or to finite-nontrivial rigid stabilizers. Caponi's thesis PDF remained inaccessible (Cloudflare 403); no Caponi count is used. Finite groups here are certified independently.
7. **Finite-group certificates.** The 160 + 44 finite-group conclusions are exact Schreier-kernel certificates at level 4 with exact word-identity BFS (cap 4000). They are not based on finite-level order stabilization alone. High-order candidates whose level-4 Schreier enumeration was not run are explicitly left open, not assumed infinite.
8. **No extension.** Nothing here proves D-A′ in general, nor resolves M1/M2/L1, nor extends to ternary/m-ary. No counterexample to D-A′ or T was found.

---

## 8. Exact open remainder and cross-route reuse

**Exact open remainder of the 7,062 nontrivial-rigid 4-state classes:** 2,713 classes, listed in the appendix as:
- `open_fw_proper` (242) and `open_fw_surj` (193): finite-order rigid witness, proved proper \(K_i\) or \(K_i\) finite-level surjective at levels 3–5 respectively;
- `open_uw_proper` (564) and `open_uw_surj` (1,714): unresolved-order rigid witness, proved proper \(K_i\) or `surj5`.

Plus D58 residual/Stage-1 remainder: 142 open classes (15 open bireversible types with `Rist(1)=1` under literature hypotheses; 127 non-bireversible open types), 22 open abelian residual classes (outside T/VS), and general D-A′ M1/M2/L1 gates.

**Positive finite-rigid cases proved here:** 160 finite groups among the 7,062 eliminated classes (orders 8–512, nontrivial rigid stabilizers), all VF/VS. **Positive residual finite cases:** 44 finite groups with trivial `Rist(1)` (orders 4–16), including four previously open D58 classes.

**Cross-route reuse.**
- **D59-1** (finite-normal exclusion without level-transitivity) constrains any binary self-similar f.g. group with \(K_0=K_1=G\) in Routes A/B/C/D: no finite normal factor or finite coordinate kernel can occur; in particular finite-rigid \(R_i\ne1\) forces infinite \(R_i\).
- **D59-2** (fixed-vertex section certificate plus nonfixed counterexample audit) is a reusable exact order/infinite-order tool for any small-state automaton screen (U2/U3, finite-state towers).
- **D59-3/D59-4** (finite-level strict image proof, exact subgroup membership certificate, Schreier kernel finiteness certificate) transfer to every finite-state classification and to Route B/C finite-quotient/fusion screens; they also give a clean separation between exact discrete subgroup claims and profinite/finite-level surjectivity diagnostics, directly relevant to L1-type problems.
- The **2,713-code open list** gives concrete testbeds for structural D-A′ gates (proper-\(K_i\) M1, dense-vs-equal \(K_i\), finite-rigid vs infinite torsion), and the **136 finite-witness-to-infinite-witness eliminations** warn all routes that finite order of a detected rigid element is not evidence of finite rigid stabilizer.

---

## Appendix — exact code lists

### open_fw_proper (242)
```
1091 1122 1391 1686 1687 1718 1719 2006 2007 2038 2039 2148 2149 2152 2160 2161 2217 2307 2415 2435
2467 2473 2542 2554 2627 2719 3029 3060 3140 3141 3145 3152 3153 3362 3431 3439 3451 3458 3464 3490
3682 3937 3950 4293 4325 4337 4421 4453 4493 4524 4530 4685 4741 4773 4805 4837 4849 4869 4997 5061
5093 5316 5328 5348 5444 5476 5517 5523 5548 5740 5796 5828 5840 5860 5924 6052 6084 6116 6511 6638
6650 7535 7547 7617 7643 7647 7649 12279 12715 12722 12723 12725 14677 14703 15719 15725 15731 15733
15735 15737 15739 15741 21997 22003 22007 22509 22519 34916 34917 34920 34928 34929 35075 35142
35160 35203 35235 35241 35264 35279 35395 35648 35663 35908 35909 35913 35920 35921 36130 36226
36232 36258 36288 36315 36450 37061 37093 37105 37189 37221 37261 37292 37298 37453 37541 37573
37605 37617 37637 37765 37861 38084 38096 38116 38212 38244 38285 38291 38316 38508 38596 38608
38628 38692 38820 38884 39360 39375 39418 39744 39759 40384 45490 45491 47430 47445 47448 47452
53622 53708 53714 53718 53724 69809 69953 70029 70060 70066 70149 70221 70800 71008 71053 71059
71084 71090 71172 71204 71216 71245 71251 71276 71282 71939 72515 72808 72815 72963 72969 73000
73155 73161 73187 73193 73539 73545 73571 73577 77988 78000 78176 78259 78341 87364 87376 102577
102797 102803 102949 102989 102995 103776 103821 103827 103972 105762 106338 111937 112164 119141
119153 120132
```

### open_fw_surj (193)
```
1422 1423 1434 1454 1455 1467 1484 1485 1490 1516 1517 1523 2775 2806 2812 3778 4549 4782 4933 5572
5584 5604 7843 10615 11662 11724 12003 12781 13308 14832 14838 14839 14844 14845 15830 15831 15836
37349 37701 38756 47606 47607 47612 48593 48598 48599 48604 48605 68868 68880 69039 69127 69795
69798 69799 69800 69801 69806 69814 69816 69817 69820 70083 70135 70531 70790 70791 70792 70793
70808 70809 70812 70968 70969 71174 71175 71176 71177 71192 71363 71369 71517 71523 72071 72077
72103 72263 72435 72579 72804 72805 72806 72813 72819 72824 72825 72828 72997 73005 73011 73016
73017 73112 73126 73222 73257 73286 73304 73318 73432 73606 73656 73828 77927 77933 77943 77948
77949 78093 78605 80357 87143 88184 88240 88311 88317 88503 88509 88663 88804 88805 88808 88817
88899 89197 89203 89208 89209 89213 89382 89395 89400 89401 102562 102566 102567 102568 102569
102575 102584 102585 102663 102680 102882 102888 102946 102950 102951 102952 102953 102968 102969
103144 103234 103240 103330 103336 103906 104354 105862 105894 106086 106402 107588 107589 107591
107600 111686 111705 111709 114116 114117 114128 114129 118854 118872 119878 119879 119896 119897
120920 121113 210373
```

### open_uw_proper (564)
```
1103 1106 1132 1147 1165 1170 1174 1175 1180 1196 1206 1207 1213 1231 1232 1238 1239 1244 1252 1262
1270 1271 1275 1277 1410 1418 1419 1483 1507 1514 1515 1667 1677 1698 1744 1767 1987 2018 2030 2169
2171 2216 2219 2225 2229 2247 2251 2255 2261 2283 2297 2298 2299 2317 2325 2404 2414 2416 2426 2472
2480 2483 2485 2507 2531 2538 2539 2553 2555 2571 2625 2645 2724 2725 2728 2732 2733 2734 2746 2831
2837 2901 3011 3044 3048 3052 3054 3066 3151 3271 3275 3279 3305 3307 3321 3323 3364 3367 3372 3374
3375 3380 3387 3391 3428 3438 3457 3465 3474 3477 3529 3545 3562 3563 3579 3721 3756 3879 3883 3886
3887 3945 3946 3947 3951 4041 4066 4078 4210 4289 4299 4309 4311 4319 4349 4450 4460 4461 4466 4481
4531 4587 4747 4751 4779 4791 4811 4853 4861 4863 4865 4885 5003 5013 5090 5096 5111 5335 5369 5373
5515 5522 5802 5817 5821 5847 5853 5855 5885 5942 5943 5949 6071 6073 6134 6141 6395 6397 6498 6509
6510 6522 6579 6627 6634 6635 6651 6795 6824 6826 6827 6830 6839 6842 6859 6869 6901 6909 7051 7138
7144 7150 7159 7162 7534 7625 7641 7658 7659 7673 7675 7862 7869 7889 7893 7897 7901 7925 7929 7933
7971 7979 7982 7983 8041 8042 8043 8047 8113 8117 8121 8162 8174 8182 8189 10597 10709 11589 11653
11747 11763 11764 11765 11767 11771 11773 11972 11984 12013 12015 12019 12027 12227 12228 12237
12258 12260 12269 12644 12645 12656 12707 13282 13296 13803 13813 13815 13821 14187 14197 14205
14251 14255 14261 14267 14325 14690 14696 14819 14827 14841 15330 15336 15714 15716 15811 16231
16233 16235 16237 16243 16247 16253 16299 16301 16311 16354 16365 16371 16373 16375 20971 21474
21995 22498 23525 24427 24431 24435 24546 24557 24563 24565 24573 34926 34938 34980 34984 34993
35034 35054 35077 35085 35086 35087 35093 35098 35141 35151 35205 35232 35240 35248 35251 35275
35290 35304 35320 35496 35598 35599 35656 35659 35662 35816 35922 35928 35930 36056 36058 36059
36070 36078 36140 36165 36175 36177 36187 36241 36242 36290 36299 36312 36314 36448 36654 36834
36973 36978 37084 37110 37288 37299 37443 37596 37622 37624 37628 37654 37655 37660 37782 37784
38108 38112 38134 38211 38220 38221 38227 38274 38290 38304 38362 38574 38620 38646 39150 39162
39164 39165 39247 39371 39386 39400 39416 39644 39672 39676 39684 39694 39695 39755 39758 39832
40259 40268 40271 40283 40338 40386 40395 40410 40668 40886 45522 45526 45530 45532 45778 45788
45902 45906 45916 45966 45970 45974 45978 46404 46405 46417 47427 47429 47941 47942 47944 47948
47954 47958 47964 48012 48022 48457 48578 48600 56142 56146 68752 68879 68889 68935 68953 68964
68976 69028 69063 69124 69746 69957 69989 69996 70002 70017 70056 70147 70157 70930 70980 70988
70992 70994 71012 71020 71024 71040 71058 71200 71212 71218 71232 71240 71244 71937 71951 72007
72513 72961 72975 72987 73049 73062 73211 73568 73576 73583 73905 74085 74086 74148 77985 78001
78081 78180 78181 78240 78241 78339 80129 80352 80705 86117 86131 87140 87152 87208 87312 87319
89437 102725 102733 102737 102757 102765 102769 102771 102789 102817 102835 103009 103021 103507
103748 103757 103763 103780 103840 105760 105830 106336 107847 111696 111904 111941 112000 112001
112162 113952 114112 114113 114528 118853 118865 119089 119876
```

### open_uw_surj (1714)
```
1111 1167 1198 1211 1229 1260 1463 1469 1494 1500 1527 1533 1678 1679 1711 1736 1742 1743 1754 1763
1772 1773 1774 1775 1779 1787 1996 1997 2029 2166 2173 2218 2222 2228 2230 2231 2234 2235 2236 2237
2253 2263 2288 2289 2291 2293 2294 2295 2300 2301 2319 2373 2474 2484 2486 2489 2491 2492 2509 2536
2540 2544 2545 2547 2548 2550 2556 2575 2639 2647 2693 2701 2703 2735 2788 2789 2796 2797 2798 2803
2811 2829 2839 2893 2903 2947 2949 3045 3053 3158 3164 3165 3277 3281 3282 3286 3287 3291 3292 3308
3309 3310 3313 3316 3317 3318 3319 3325 3382 3383 3389 3463 3466 3471 3473 3476 3482 3484 3487 3492
3498 3502 3508 3511 3513 3515 3527 3533 3537 3538 3540 3542 3543 3548 3549 3556 3557 3564 3569 3572
3573 3574 3575 3581 3626 3630 3631 3639 3694 3695 3700 3709 3716 3717 3724 3725 3726 3727 3729 3737
3739 3754 3758 3771 3785 3786 3787 3789 3791 3792 3794 3802 3804 3818 3820 3821 3822 3823 3828 3833
3835 3837 3884 3885 3892 3893 3894 3895 3901 3948 3949 3953 3956 3959 3965 4009 4010 4012 4013 4014
4017 4020 4023 4044 4045 4076 4077 4081 4084 4086 4202 4205 4218 4219 4221 4303 4334 4343 4367 4439
4471 4495 4515 4522 4535 4539 4541 4567 4579 4586 4594 4595 4599 4603 4605 4695 4749 4813 4834 4840
4842 4843 4846 4850 4879 4931 4939 5069 5071 5091 5102 5327 5339 5341 5354 5358 5366 5418 5422 5423
5431 5452 5459 5469 5494 5501 5513 5519 5526 5529 5530 5531 5535 5558 5559 5563 5565 5579 5586 5587
5588 5590 5591 5596 5610 5611 5612 5619 5620 5622 5623 5627 5629 5730 5738 5743 5750 5755 5757 5762
5769 5771 5774 5779 5787 5827 5833 5834 5835 5836 5839 5843 5850 5851 5852 5858 5865 5866 5867 5868
5870 5875 5883 5923 5930 5931 5932 5934 5935 5939 5993 5994 5995 5996 5997 5999 6003 6004 6006 6007
6013 6050 6057 6058 6059 6060 6061 6063 6091 6092 6093 6095 6099 6107 6114 6124 6126 6131 6380 6381
6387 6487 6519 6551 6570 6575 6583 6587 6589 6605 6643 6653 6723 6743 6797 6799 6819 6828 6861 6882
6883 6888 6890 6891 6892 6893 6899 6906 6927 6999 7055 7149 7510 7517 7542 7549 7554 7562 7569 7570
7571 7573 7574 7578 7579 7580 7581 7587 7595 7596 7599 7603 7611 7613 7619 7629 7633 7634 7635 7636
7644 7645 7665 7667 7668 7669 7677 7778 7785 7786 7787 7789 7791 7797 7798 7805 7817 7819 7822 7823
7835 7842 7849 7850 7851 7852 7853 7854 7855 7867 7875 7881 7882 7883 7884 7890 7891 7898 7899 7900
7907 7914 7915 7917 7923 7931 7980 8044 8045 8049 8051 8052 8054 8061 8105 8106 8108 8109 8111 8115
8123 10660 10673 10678 10693 10741 10742 10743 10749 11674 11717 11725 11728 11730 11732 11733 11735
11740 11756 11761 11766 11973 11976 11981 11982 11983 11994 12005 12012 12014 12229 12236 12261
12268 12278 12662 12668 12732 12733 12737 12739 12741 12743 12773 12789 12790 12793 12795 12796
12797 12995 12997 12999 13007 13023 13029 13038 13040 13042 13045 13049 13053 13055 13123 13125
13127 13143 13151 13185 13187 13189 13191 13251 13253 13261 13285 13293 13302 13636 13637 13649
13655 13763 13764 13767 13777 13779 13781 13782 13783 13788 13794 13796 13797 13811 13817 13819
14018 14019 14033 14035 14041 14042 14043 14050 14051 14053 14060 14062 14065 14067 14077 14183
14188 14191 14193 14195 14196 14254 14259 14263 14275 14284 14306 14308 14316 14321 14326 14661
14679 14692 14693 14701 14704 14708 14709 14710 14711 14716 14821 14829 14835 14837 15075 15081
15083 15084 15088 15090 15093 15098 15101 15171 15173 15175 15181 15191 15235 15239 15243 15245
15332 15340 15341 15344 15349 15350 15351 15356 15685 15697 15734 15813 15825 15827 15829 16228
16229 16236 16241 16246 16291 16295 16300 16302 16364 20963 20985 21955 21964 21965 21970 21974
21980 21987 21996 21998 22009 22508 23011 23013 23019 23020 23021 23025 23026 23027 23033 23035
23363 23367 23522 23528 23532 23533 23538 23546 24421 24428 24430 24556 34935 34940 34941 34987
34990 34997 34999 35002 35004 35005 35020 35021 35023 35024 35029 35052 35056 35062 35063 35066
35068 35069 35095 35159 35173 35215 35221 35222 35224 35226 35238 35253 35254 35255 35259 35261
35268 35277 35280 35285 35287 35308 35315 35317 35318 35319 35324 35325 35406 35407 35420 35493
35500 35501 35502 35503 35512 35533 35535 35560 35566 35568 35569 35571 35581 35588 35596 35597
35605 35660 35661 35669 35724 35725 35733 35820 35821 35824 35927 35932 36048 36049 36050 36054
36055 36060 36061 36076 36086 36142 36196 36245 36246 36247 36248 36250 36252 36262 36304 36305
36306 36309 36310 36311 36316 36317 36398 36470 36516 36518 36524 36526 36548 36556 36557 36558
36559 36560 36562 36570 36652 36662 36726 36770 36772 36986 36989 37067 37079 37101 37102 37106
37114 37134 37135 37228 37229 37234 37238 37242 37244 37270 37274 37276 37294 37304 37307 37325
37330 37335 37352 37362 37373 37454 37455 37463 37466 37468 37539 37551 37571 37579 37581 37583
37586 37602 37608 37611 37613 37614 37618 37626 37627 37629 37645 37646 37704 37708 37709 37714
37763 37768 37771 37772 37773 37774 37864 37868 37870 37874 38102 38126 38190 38252 38262 38283
38298 38300 38310 38318 38355 38358 38364 38390 38518 38595 38600 38601 38603 38606 38702 38754
38774 38892 39148 39155 39292 39298 39310 39314 39324 39331 39336 39339 39346 39347 39355 39357
39381 39394 39404 39410 39411 39413 39491 39499 39500 39503 39592 39598 39599 39627 39650 39659
39660 39661 39666 39667 39674 39675 39677 39693 39757 39765 39819 39821 39822 40278 40310 40322
40328 40331 40334 40342 40346 40348 40402 40406 40412 40428 40546 40610 40622 40642 40643 40649
40651 40652 40658 40750 40822 44421 44432 44439 44485 44503 45412 45413 45430 45432 45434 45436
45486 45487 45508 45509 45536 45538 45541 45542 45554 45557 45558 45559 45560 45564 45565 45762
45763 45764 45773 45776 45783 45795 45808 45819 45820 45821 45901 45904 46050 46061 46547 46551
46557 46562 46564 46566 46786 46803 46810 46818 46820 46822 46828 46830 46946 46948 46950 46966
47008 47010 47012 47014 47074 47461 47472 47588 47842 47849 47856 47858 47866 47869 47949 47959
48006 48013 48015 48484 48502 48580 48588 48594 48595 48994 48996 48998 49004 49014 49058 49062
49068 53730 53740 54722 54733 54735 54742 54744 54754 54764 54774 55778 55784 55788 55789 55794
55795 55800 55804 56141 56143 57186 57190 57196 57198 68743 68750 68764 68855 68877 68886 68918
68982 68988 69007 69014 69015 69020 69021 69038 69052 69069 69079 69085 69100 69111 69116 69117
69126 69142 69143 69175 69180 69181 69198 69206 69212 69245 69326 69327 69351 69359 69398 69462
69495 69734 69756 69868 69874 69879 69884 69903 69911 69990 69997 70007 70008 70012 70054 70070
70072 70077 70085 70087 70093 70115 70118 70130 70134 70137 70139 70140 70151 70159 70167 70231
70349 70374 70375 70376 70386 70392 70395 70397 70403 70405 70413 70487 70893 70903 70909 70919
70927 70931 70935 70939 70941 70972 70999 71005 71031 71032 71036 71037 71046 71064 71067 71101
71108 71111 71117 71122 71123 71127 71132 71144 71155 71160 71161 71163 71165 71193 71206 71208
71222 71223 71224 71228 71229 71239 71247 71256 71259 71270 71272 71279 71287 71288 71291 71375
71379 71384 71387 71400 71410 71411 71419 71421 71439 71442 71443 71464 71469 71471 71474 71479
71484 71485 71492 71495 71500 71527 71528 71532 71535 71539 71542 71543 71544 71549 71560 71567
71579 71590 71591 71592 71596 71607 71609 71848 71858 71864 71869 71949 71959 72005 72036 72037
72048 72069 72096 72112 72115 72119 72120 72195 72207 72215 72397 72416 72424 72428 72429 72432
72440 72451 72453 72461 72471 72535 72589 72591 72964 72972 72973 72977 72979 72982 72985 72988
72989 73028 73029 73041 73053 73060 73061 73072 73078 73084 73085 73093 73101 73104 73107 73110
73113 73115 73124 73128 73134 73136 73139 73156 73165 73168 73169 73171 73177 73180 73181 73213
73220 73228 73230 73241 73243 73245 73261 73262 73263 73270 73272 73275 73276 73277 73281 73288
73307 73316 73320 73325 73328 73339 73341 73412 73416 73417 73420 73436 73448 73465 73467 73469
73509 73512 73516 73520 73521 73523 73526 73533 73541 73552 73553 73558 73573 73581 73584 73587
73597 73619 73622 73636 73640 73647 73651 73657 73659 73846 73852 73894 73911 73912 73913 74135
74169 74173 74199 77935 77990 78008 78009 78071 78075 78103 78246 78247 78267 78273 78277 78279
78305 78329 78331 78333 78351 78359 78529 78564 78566 78576 78589 78657 78659 78721 80100 80101
80112 80197 80229 80257 80261 80292 80305 80449 80453 80609 80624 80625 86183 86191 86203 86248
86439 87164 87206 87214 87215 87224 87229 87268 87272 87280 87303 87430 87431 87448 87511 87524
87622 87782 88188 88189 88231 88239 88243 88251 88292 88293 88296 88301 88305 88312 88313 88315
88325 88327 88335 88343 88389 88432 88449 88451 88453 88455 88484 88487 88495 88496 88497 88499
88504 88545 88549 88552 88557 88560 88561 88563 88641 88647 88829 89200 89254 89256 89272 89273
89275 89277 89320 89337 89339 89341 89349 89369 89371 89398 89405 89413 89433 89444 89445 89456
89457 89469 89477 89488 89499 89501 89510 89531 89533 89553 89670 89691 89693 89725 89917 89949
89981 102679 102681 102694 102707 102711 102712 102717 102745 102758 102776 102781 102807 102822
102823 102840 102841 102857 102861 102865 102877 102897 102909 102985 102991 103000 103001 103014
103017 103033 103149 103165 103208 103213 103219 103233 103238 103241 103249 103257 103281 103351
103517 103773 103782 103815 103817 103833 103874 103881 103885 103891 103896 103908 105764 105796
105797 105828 105857 105865 105873 105881 107876 107909 107928 111910 112007 112065 112068 112080
112081 112088 112089 112100 112102 112166 112420 112544 113744 114020 114049 114064 114080 114276
119078 119142 119225 119895 119901 120102 120198 120199 120216 120217 121105 121124 121137 121144
121188 121189 121200 121201 121208 121223 121233 121328 121447 122148 122150 122212 122214 122241
122245 122246 122249 122256 122257 122264 122265 122274 122276 122278 122305 122308 122313 122320
122321 122470 202114 202179 202211 202216 202312 202569 202600 202608 209252 209264 209349 209392
210180 210193 210307 210369 210385 210401 210403 210405 210417 210425 210753 210755 210756 210785
210801 215396 215397 215408 215525 218600 221029
```

### fg (160)
```
1172 1183 1204 1215 1236 1247 1268 1279 1356 1748 1759 1780 1791 2241 2271 2273 2303 2369 2379 2389
2399 2410 2431 2817 2847 3009 3019 3041 3050 3051 3265 3295 3297 3327 3393 3403 3434 3455 3873 3903
4033 4043 4065 4075 6369 6399 6465 6475 6495 6506 6527 6785 6815 6817 6847 6849 6879 6881 6911 6913
6943 7041 7071 7137 7146 7147 7489 7499 7519 7530 7551 7809 7839 7841 7871 7873 7903 7905 7935 7969
7999 8097 8127 8161 8170 8171 11596 11597 14657 14667 14687 15329 15681 15691 15711 15743 16353
16363 20844 20845 21484 35008 35040 35147 35150 35157 35162 35168 35488 35584 35808 36032 36064
36171 36174 36192 36640 36832 39136 39243 39246 39258 39264 39584 39616 39648 39680 39808 40267
40270 40288 40608 40640 40672 40736 40864 47436 47442 47446 47450 47456 48462 48480 53612 53613
68929 72001 72032 73025 73056 74049 80193 80224 86177 87200 105793 105824 107841 113985 114016
```

### extra_inf (136)
```
1191 1220 2157 2224 2407 2529 2563 2881 2911 3444 3449 3553 3566 3713 3957 4200 4209 4321 4351 4355
4463 4529 4821 4895 4993 5023 5343 5375 5410 5520 5732 5951 6607 6625 6818 6855 6887 6977 6991 7047
7631 7662 8033 8046 11757 12021 12031 12720 15732 20847 22013 34925 34985 34992 35916 36166 36237
36268 36303 36334 36386 36704 36962 36968 36977 37123 37253 37297 37361 37445 38080 38178 38222
38288 38372 38500 38688 38816 39392 39406 40399 40411 40430 40678 40870 45475 68742 68837 68903
69006 69068 69735 69752 69807 69810 69811 69815 69819 70213 70351 70467 70799 70803 70807 70811
70950 71268 72423 72812 72814 72822 72829 73021 73167 73551 78003 78275 78287 78313 78573 78669
78723 86373 89190 102721 102850 102856 102959 102981 103138 104036 111687 112072 112482 112546
122312
```

### res_finite (44)
```
1355 1364 1375 1386 1396 1407 1674 1675 1695 1706 1716 1727 1995 2004 2026 2027 2036 3423 4074 10612
10613 10623 11221 11585 11604 11605 11615 12225 12245 12257 12277 14719 15339 20842 20853 20863
21451 21473 21483 21493 22475 22507 44373 53621
```


