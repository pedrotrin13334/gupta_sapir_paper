# Route D62 report: D-A′ M1 — Goursat/finite-rigid quotient reduction, literature scope audit, and exact \(K_i\) diagnostics on open ternary classes (2026-12-20)

Scope: focused Route D task **D62** on universal gate **D-A′** sub-gate **M1**, aiming at Stage 5. Read `docs/route_recovery_plan_2026-12-20.md`, `docs/strategic_research_frame_2026-12-20.md`, `docs/cross_route_transfer_matrix.md`, and reports D31, D32, D54, D59, D60, D61. No shared docs edited; only this report written. All computation was light, single-threaded Python/SymPy, with temporary helpers under `/tmp`; no GAP, no parallel processes, no heavy scans. Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESES**, **COMPUTATIONAL CERTIFICATE**, **COMPUTATIONAL**, **OPEN**, **REFUTED (audit/bibliographic correction)**.

**Headline.** General D-A′ and M1 remain **OPEN**, but M1 now has an exact finite-normal quotient reduction that unifies it with M2:

- For binary level-transitive finite-state self-similar \(G\) with finite rigid stabilizers, put \(S=\mathrm{St}_G(1)\), \(R_i=\mathrm{rist}_G(i)\), \(K_i=\pi_i(S)\), \(N_i=\pi_i(R_i)\), and \(F=R_0R_1\). Then \(F\triangleleft G\) is finite, \(Q:=\mathrm{St}_G(1)/(R_0R_1)\cong K_0/N_0\cong K_1/N_1\), and
  \[
    G \text{ is virtually free (resp. virtually solvable)}
    \iff Q \text{ is virtually free (resp. virtually solvable)}.
  \]
  The case \(K_i=G\) forces \(F=1\) by D59-1 and recovers M2; the proper-\(K_i\) case is reduced to the same abstract quotient \(Q\), which need not inherit a tree/self-similar action.
- **Literature correction/scope.** arXiv:2006.16121 is by Grigorchuk–Leemann–Nagnibeda (not Francoeur–Garrido), and HAL hal-03058573 / arXiv:2011.13310 is by Francoeur–Leemann (not Le Maître–Wesolek). Goursat's lemma is general, but the just-infinite/subdirect and subgroup-induction conclusions require just-infinite or branch/SIP hypotheses. Infinite groups with finite rigid stabilizers are **not branch**, so all branch/SIP/structure-lattice/regular-branch theorems are inapplicable to M1 targets (except finite groups).
- **Exact \(K_i\) diagnostics** on 197 open ternary classes (69 minimal-2 open classes + all 128 open bireversible minimal-3 classes from D60/D61), using D60-1/D61-1 word-identity tools:
  - D61 69 classes: 207 branches total; **126 exact \(K_i=G\)** (89 level-2, 36 level-3, 1 free-reduction certificate), **69 exact \(K_i<G\)** (strict level-2 image, indices 2/4/6), **12 unresolved** (surjective at levels 2,3,4 only). At class level: 34 all-\(K_i=G\), 19 all-\(K_i<G\), 4 all unresolved (`1547,1657,1739,1851`), 12 mixed (exact equal/proper mix).
  - D60 128 bireversible minimal-3 classes after selected level-4 checks: **207 exact proper branches** (174 level-2, 29 level-3, 4 level-4 index 2), **0 exact \(K_i=G\) certificates**, **177 unresolved branches** in 59 all-open classes. Class level: 69 all proper, 59 all unresolved.
- No counterexample to M1 or D-A′ was found: none of the tested classes is certified finite-rigid and non-VF/non-VS; the exact proper-\(K_i\) classes remain open on rigid finiteness and group type. Bellaterra, the lamplighter, and finite proper-\(K\) groups calibrate the diagnostics correctly.

---

## 1. Literature audit (exact scope)

### 1.1 arXiv:2006.16121 / Izv. Math. DOI 10.1070/IM9101 — **VERIFIED; bibliographic correction REFUTED**

The actual authors of *Finitely generated subgroups of branch groups and subdirect products of just infinite groups* are **Rostislav Grigorchuk, Paul-Henry Leemann, Tatiana Nagnibeda** (Izv. Math. 85(6) (2021), 1128–1145; arXiv:2006.16121; `https://arxiv.org/abs/2006.16121`, `https://ar5iv.labs.arxiv.org/html/2006.16121`). The attribution “Francoeur–Garrido” in the tick context is incorrect; the paper's own ar5iv text and journal metadata give the above authors.

Verified statements:

- **Lemma 3.1 (Goursat)** holds for any subdirect product \(H\le_s G_1\times G_2\): there is a common quotient \(Q\) and epimorphisms \(G_1,G_2\twoheadrightarrow Q\) such that \(H\) is their fibre product. No just-infinite, branch, or finite-generation hypothesis is used.
- **Lemma 2.13** assumes \(G_1,G_2\) are **just infinite**: a subdirect product either contains \(D_1\times D_2\) with \(D_i\le G_i\) finite index, or is a diagonal graph of an isomorphism.
- **Theorem 2.15** assumes the factors are **just infinite** and at most two are virtually abelian; then subdirect products are virtually diagonal by blocks. The virtually-abelian bound is necessary (Example 3.7).
- **Theorem 2.9 / §4** and **Proposition 4.3** relate the subgroup induction property (SIP), block subgroups, and the transversal condition “\(\varphi_v(\mathrm{Stab}_H(X))\) is trivial or finite index in \(\varphi_v(G)\)”; the main block-subgroup applications require finitely generated **branch** (and often self-similar) groups.

**Applicability to arbitrary finite-state self-similar \(G\).** Only Lemma 3.1 transfers verbatim. The finite-index factor alternative does **not**: in M1 the common quotient \(Q\) can be infinite, and \(N_i=\pi_i(R_i)\) being finite only says the kernels of \(K_i\twoheadrightarrow Q\) are finite, not that the factors have finite index. The just-infinite/block-subgroup conclusions do not apply because \(G\) is not assumed just infinite or branch. In fact, if \(G\) is infinite and all rigid stabilizers are finite, then no level rigid stabilizer \(\mathrm{Rist}_G(n)\) can have finite index, so \(G\) is **not a branch group** (it may be weakly branch only). This kills direct transfer of the branch-group theorems to the M1 class.

### 1.2 HAL hal-03058573 / arXiv:2011.13310 — **VERIFIED; bibliographic correction REFUTED**

*Subgroup induction property for branch groups* is by **Dominik Francoeur and Paul-Henry Leemann** (`https://hal.science/hal-03058573v1/document`, `https://ar5iv.labs.arxiv.org/html/2011.13310`), not “Le Maître–Wesolek”.

Verified definitions/results:

- Definition 3.1 defines inductive classes and the subgroup induction property; Definition 3.3 defines the **weak** SIP; Definition 3.4 gives the equivalent transversal section condition: for every finitely generated \(H\le G\), some transversal \(X\) has \(\varphi_v(\mathrm{Stab}_H(X))\) trivial or finite index in \(\varphi_v(\mathrm{Stab}_G(v))\). For self-similar groups this is equivalent to the **weak** SIP, not automatically the full SIP.
- Theorems A–C require **branch** (and sometimes self-similar/self-replicating or \(p\)-group) hypotheses. They do not apply to arbitrary finite-state self-similar groups or to infinite groups with finite rigid stabilizers.

### 1.3 arXiv:2607.13776 — **VERIFIED scope restricted to branch groups**

*Commensurating actions and self-similar groups* is by **Nicolás Matte Bon, Volodymyr Nekrashevych, Tianyi Zheng** (arXiv:2607.13776v2, 20 Jul 2026). Exact §4 statements:

- **Lemma 4.4 (double commutator):** if \(g(v)\ne v\), the normal closure of \(g\) contains \(\mathrm{RiSt}(v)'\). This first part needs no branch or finite-generation hypothesis; the consequence that every nontrivial normal subgroup of a level-transitive group contains some \(\mathrm{RiSt}(n)'\) uses level-transitivity.
- **Proposition 4.6:** for a **branch** group, every proper quotient is virtually abelian, and \(G\) is just infinite iff \([\mathrm{RiSt}(v):\mathrm{RiSt}(v)']<\infty\) for all \(v\).
- **Lemma 4.7** and later applications assume branch (and for FW/PW conclusions contracting/self-similar regular branch hypotheses).

These are branch-group/just-infinite criteria. They do not constrain M1 with proper \(K_i\); no branch or just-infinite hypothesis is available there, and finite rigid stabilizers rule out the infinite branch case.

### 1.4 arXiv:2409.01655 and arXiv:2310.06581 — **VERIFIED scope restricts further**

- Fariña-Asategui–Grigorchuk, *Branch actions and the structure lattice* (arXiv:2409.01655): Theorem A gives a canonical \(G\)-equivariant isomorphism between the structure lattice \(\mathcal L(G)\) and \(\mathrm{Bool}(\partial T)\) for a faithful **branch action** on a spherically homogeneous rooted tree; no just-infiniteness is required, but branch is (level-transitive and finite-index rigid level stabilizers). Again inapplicable to infinite finite-rigid groups.
- Garrido–Šunić, *Branch groups with infinite rigid kernel* (arXiv:2310.06581): computes rigid kernels for self-similar **regular branch** groups and constructs infinite-rigid-kernel examples (Hanoihedral groups for odd \(d\ge5\), rigid kernel \(\prod_{\mathbb N} C_2\)). The original Hanoi group \(d=3\) has finite rigid kernel (Klein four-group). These are the opposite regime from finite rigid stabilizers; they also confirm that persistent finite-level rigid images need not produce a discrete rigid element (the L1 warning).

### 1.5 Net literature conclusion — **PROVED UNDER LITERATURE HYPOTHESES**

Only the general Goursat lemma is usable without extra hypotheses. All just-infinite/subdirect/SIP/structure-lattice/branch-action reductions are conditional on branch/just-infinite/SIP/regular-branch hypotheses that fail in the M1 finite-rigid proper-\(K_i\) regime.

---

## 2. General M1 Goursat reduction and finite-rigid dichotomy

Let \(G\le\mathrm{Aut}(T_2)\) be finitely generated (finite-state implies f.g.), level-transitive, self-similar, with \(S=\mathrm{St}_G(1)\), \(K_i=\pi_i(S)\) for \(i=0,1\), \(R_i=\mathrm{rist}_G(i)\), and assume \(R_0,R_1\) finite. Level-transitivity gives \([G:S]=2\), and a root-swap \(t\in G\) conjugates \(R_0\leftrightarrow R_1\), so \(|R_0|=|R_1|=:r\). Also \(\ker\pi_0=R_1\) and \(\ker\pi_1=R_0\).

Put
\[
  \theta:S\hookrightarrow K_0\times K_1,\qquad
  \theta(s)=(\pi_0(s),\pi_1(s)),\qquad L=\theta(S).
\]
Then \(L\) is subdirect. Goursat's lemma gives finite normal subgroups
\[
  N_0:=\{x\in K_0:(x,1)\in L\}=\pi_0(R_0)\triangleleft K_0,\qquad
  N_1:=\{y\in K_1:(1,y)\in L\}=\pi_1(R_1)\triangleleft K_1,
\]
with \(Q:=K_0/N_0\cong K_1/N_1\). The restrictions \(\pi_i|_{R_i}\) are injective (an element fixing outside \(T_i\) and with trivial section at \(i\) fixes the whole tree), so \(|N_0|=|N_1|=r\). Conjugation by a root swap identifies \(N_0\) and \(N_1\) up to isomorphism/conjugacy.

### Lemma D62-1 (exact rigid quotient reduction) — **PROVED**

Under the above hypotheses:

1. \(L\cap(N_0\times N_1)=N_0\times N_1\), and \(\theta^{-1}(N_0\times N_1)=R_0R_1\). Hence
   \[
     Q\cong S/(R_0R_1).
   \]
2. \(F:=R_0R_1\triangleleft G\) is finite of order \(r^2\), and \(S/F\cong Q\). Thus \(G/F\) has an index-2 subgroup \(Q\).
3. \(K_i\) is finite iff \(Q\) is finite iff \(G\) is finite. In that finite case,
   \[
     [G:K_i]=2\,|R_{1-i}|
   \]
   (so \([G:K_i]=2r\) under level-transitivity). This extends the D32-1(5) rational-Euler index formula to all finite groups.
4. **VF/VS equivalence:**
   \[
     G\text{ is virtually free}\iff Q\text{ is virtually free},\qquad
     G\text{ is virtually solvable}\iff Q\text{ is virtually solvable}.
   \]

**Proof.** (1) Goursat's fibre product contains \(N_0\times N_1\): \((x,1),(1,y)\in L\) imply \((x,y)\in L\). Since \(\theta(R_0)=N_0\times\{1\}\) and \(\theta(R_1)=\{1\}\times N_1\), and \(R_0,R_1\) commute with trivial intersection, \(\theta(R_0R_1)=N_0\times N_1\); injectivity of \(\theta\) gives \(\theta^{-1}(N_0\times N_1)=R_0R_1\) and \(S/(R_0R_1)\cong Q\).

(2) \(R_0,R_1\) are normalized by \(S\); a root swap \(t\) swaps them, so \(F=R_0R_1\triangleleft G\). Finiteness and \(|F|=r^2\) follow from disjoint supports/commutation and level-transitivity.

(3) \(N_i\) finite implies \(K_i\) finite \(\iff Q\) finite. If \(K_i\) is finite, exact sequence \(1\to R_{1-i}\to S\to K_i\to1\) makes \(S\) finite and then \(G\) finite; conversely finite \(G\) gives all finite. In the finite case, \(|S|=|Q||F|=|Q|r^2\), \(|K_i|=|Q|r_i\), \(|G|=2|S|\), so \([G:K_i]=2r_{1-i}\).

(4) Since \(S\) has index 2 in \(G\), and \(F\) is finite normal in \(S\) with \(S/F\cong Q\), it suffices to check finite index/extension invariance of VF and VS. If \(S\) is VF/VS then \(G\) is (take a free/solvable finite-index subgroup of \(S\), also finite index in \(G\)). If \(G\) is VF/VS then \(S\) is; passing to \(Q=S/F\), a free finite-index subgroup of \(S\) intersects finite \(F\) trivially and survives finite index in \(Q\), and a finite-index solvable subgroup has solvable image of finite index, so \(Q\) is VF/VS. Conversely, if \(Q\) is VS, the preimage in \(S\) of a finite-index solvable subgroup is finite-by-solvable, hence solvable finite index; if \(Q\) is VF, the preimage of a free finite-index subgroup is finite-by-free, hence virtually free (the conjugation action on the finite kernel has finite image, a finite-index free subgroup of the quotient centralizes the kernel, and the central extension splits over a free group). Thus \(Q\) VF/VS implies \(S\), and then \(G\), is VF/VS. ∎

**Immediate unification with M2.** If \(K_i=G\), then \(F=R_0R_1\) is a finite normal subgroup of \(G\); D59-1 (binary finite-normal exclusion under \(K_i=G\), no level-transitivity needed) forces \(R_0=R_1=1\), hence \(F=1\), \(Q\cong S\cong G\), and D62-1 becomes exactly the M2 index-2 self-copy situation of D32/D54. Bellaterra has \(R_i=1\), \(K_i=H\cong C_2^{*4}\), \(Q=H\), and \(G\) is a VF index-2 extension of \(Q\), matching D32.

### Lemma D62-2 (finite-index proper-\(K_i\) sub-dichotomy) — **PROVED; residual OPEN**

Assume additionally that \(K_i\) is proper and has finite index \(m=[G:K_i]<\infty\).

1. **Nontrivial rigid and just-infiniteness.** If \(R_i\ne1\), then \(F=R_0R_1\ne1\) is a nontrivial finite normal subgroup of \(G\), and \(N_i\ne1\) is finite normal in \(K_i\). If \(G\) is just infinite, D54-3(4) excludes this (the normal closure of finitely many conjugates of \(N_i\) is finite normal in \(G\)). Thus in the just-infinite finite-index case \(R_0=R_1=1\).
2. **Trivial rigid (\(R_i=1\)).** Then \(Q=S\) and \(K_0\cong K_1\cong S\cong Q\), with \([G:S]=2\) and \([G:K_i]=m\). There are three subcases:
   - \(K_i=S\) (as subgroups). Then \(Q=S=K_i\) is a proper index-2 subgroup with section-surjectivity onto itself; M1 here is an M2-type index-2 self-replication problem for \(S\), not covered by D54-1 unless \(K_i=G\).
   - \(K_i\ne S\) and \(m=2\). Then \(S\) and \(K_i\) are distinct normal index-2 subgroups and \(N:=S\cap K_i\) has index 4. This is the Bellaterra pattern: \(G\) is a finite \(C_2\times C_2\)-type over \(N\), and \(S\cong K_i\cong Q\). Over \(\mathbf Q\), rational Euler characteristic forces \(m=2\) exactly in the VF case; Bellaterra saturates it.
   - \(m>2\). If \(K_i\le S\), then \(m\) is even and \(K_i\le S\) is a finite-index subgroup of \(S\) isomorphic to \(S\) (index \(m/2\)): \(S\) (hence \(Q\)) has a proper finite-index self-copy. If \(K_i\not\le S\), then \(SK_i=G\) and the same subgroup \(N=S\cap K_i\) has index \(m\) in \(S\) and index \(2\) in \(K_i\cong S\); thus the abstract group \(Q\) has two finite-index embeddings of the same subgroup with indices \(m\) and \(2\). In the VF case D32 Euler forces \(m=2\), so this alternative is excluded for VF; for non-VF groups no Euler/\(\chi\) argument is available.
3. **Normal-chain reduction.** In the \(K_i\le S\) subcase of (2) (or whenever \(K_i\cong G\) abstractly, which is not known to be impossible), one obtains a proper finite-index self-copy. If these self-copies can be iterated to an infinite descending chain of finite-index subgroups **normal in the ambient group**, each isomorphic to the ambient group, with finite intersection, then van Limbeek's normal-non-co-Hopfian theorem (arXiv:1710.02179, Theorem 1.1/Corollary 1.15, verified: every term normal in the ambient group, full infinite chain required) forces virtual abelianity, hence VS. One normal step alone is insufficient; neither normality nor iterability is automatic.
4. **Nontrivial rigid finite-index case.** If \(R_i\ne1\), D62-1 gives the finite quotient \(G/F\) with index-2 subgroup \(Q\), but \(G/F\) is generally no longer a finite-state self-similar tree group; one cannot reapply M1/M2 to it. If \(Q\) is VF/VS, D62-1 closes \(G\); if not, \(G/F\) and \(Q\) are the residual obstruction.

**Exact remaining obstructions for M1.**

- **Quotient-extraction obstruction:** prove \(Q=K_i/N_i\cong S/(R_0R_1)\) is VF/VS, or construct a finite-state \(G\) whose finite-rigid quotient \(Q\) is non-VF/non-VS. The quotient \(Q\) is an abstract group, not equipped with the original faithful tree action; passing to \(G/F\) or \(Q\) destroys the hypotheses needed for D54-1, branch/SIP theorems, and level-transitivity.
- **Normal-chain obstruction (trivial rigid, finite-index):** find/prove an infinite ambient-normal chain of finite-index isomorphic copies (or another argument forcing VS); if it fails, construct a non-VF/non-VS finite-state group with \(S\cong K_i<G\) and one finite-index self-copy.
- **Trivial rigid but non-normal/\(K_i\not\le S\):** no Euler characteristic in the non-VF case; the two-index subgroup pattern is unresolved.
- **Infinite-index \(K_i\):** \(Q\) is infinite and \(K_i\) has infinite index in \(G\); D62-1 still gives equivalence with \(Q\), but no finite-index normal-chain or just-infinite constraint applies.
- **D31 input:** D31's moved-support commutator/ordered-orbit reductions concern deep rigid elements and class-type data; they yield no additional constraint on the level-1 section groups \(K_i\) here.

### Lemma D62-3 (exact finite-level index divisibility) — **PROVED**

Let \(G_n\) be the level-\(n\) quotient of \(G\), \(K_{i,n}\) the image of \(K_i\) in \(G_n\), and \(e_n=[G_n:K_{i,n}]\) (if finite; \(G_n\) is finite in the binary case). Then
\[
  e_n=[G:K_i\,\mathrm{St}_G(n)].
\]
If \(m=[G:K_i]<\infty\), then \(e_n\mid m\) and
\[
  e_2\le e_3\le\cdots,\qquad e_n\mid m\quad\text{for all }n.
\]
Consequently: (i) a strict finite-level image \(K_{i,n}<G_n\) is an exact proof that \(K_i<G\); (ii) if the \(e_n\) are unbounded, \(K_i\) has infinite index; (iii) finite-level surjectivity \(e_2=\cdots=e_N=1\) is only profinite-density diagnostic, not equality \(K_i=G\) unless exact word identities prove membership of all generators (D59-3/D60-4). This is the exact sieve used below.

---

## 3. Exact \(K_i\) diagnostics on open ternary classes

### 3.1 Dataset, tools, and calibration — **COMPUTATIONAL CERTIFICATES**

Datasets:

1. **D61 minimal-2 ternary open classes:** the exact 69 canonical codes listed in D61 §8 (encoding \(\mathrm{sc}(q)=\mathrm{ind}(\pi_q)8+\sum_{a=0}^2 s_{q,a}2^a\), code \(\mathrm{sc}(0)+48\,\mathrm{sc}(1)\)); includes the two bireversible open codes `1402,1739`.
2. **D60 bireversible minimal-3 ternary open classes:** parsed the 14,369-code D60 appendix (base-162 encoding) and filtered with both standard bireversibility conditions; exactly **128** remained, reproducing D60's count and calibration.

Tools used (single-threaded Python/SymPy):

- Schreier generators of \(S=\mathrm{St}_G(1)\) over all signed state letters, formed from a transversal of the root-permutation group \(H\le S_3\); for each first-level branch \(i=0,1,2\), the sections \(g|_i\) of these Schreier generators generate \(K_i\). (For D61 minimal-2, branches still range over the ternary alphabet \(0,1,2\); there are 3 first-level branches.)
- Exact signed \(S_3\) word-identity BFS of D60-1/D61-1, cap 2000 (never promoting a cap/`None`).
- Finite-level permutation groups on \(3^2=9\) and \(3^3=27\) leaves (and selected \(3^4=81\)-leaf groups) via SymPy permutation-group orders. A strict image \(K_{i,n}<G_n\) certifies \(K_i<G\) exactly. Equality \(K_i=G\) is certified only when every state generator \(q\) is expressed by a word \(w_q\) in the \(K_i\) generators with exact `word_identity(q w_q^{-1})=True` (or exact free reduction to the one-letter word \(q\)).
- To avoid missing exact equalities (the lamplighter calibration below showed first-found quotient words can fail exact identity), length-\(\le4\) free-reduction products of section generators were also checked on the D61 open branches; cap/absence remains **OPEN**, never proper/equal.

**Calibration.**

- **Bellaterra** (`a=(c,c)σ, b=(a,b), c=(b,a)`): exact level-2 section images are all of \(G_2\) (orders \(8=8\)), and level-3 images have order \(16<32\), index 2, matching D32's \(K_i=H\) index 2; our routine returns `PROPER_L3` and rejects exact \(K_i=G\). This confirms finite-level diagnostic ordering and the known proper-\(K\) VF example.
- **Lamplighter** \(C_2\wr\mathbb Z\) (`a=(b,a)σ,b=(b,a)`): section images are surjective at levels 2–4; exact free products of the section generators express both state generators (e.g. \(b^{-1}(ba)=a\) in branch 0 and \(a^{-1}(ab)=b\) in branch 1), proving \(K_i=G\) exactly. Thus lamplighter is an M2/trivial-rigid calibration, not M1.
- Finite proper-\(K\) groups from D59 are positive VF calibrations; no binary Prop. 3.7/3.9 or finite-normal exclusion was applied to ternary classes.

### 3.2 Results on 69 D61 open minimal-2 ternary classes — **COMPUTATIONAL CERTIFICATES / OPEN**

Per first-level branch (207 branches total):

| Status | Count | Exact certificate / meaning |
|---|---:|---|
| Exact \(K_i=G\) | **126** | 89 at level 2, 36 at level 3, 1 by exact free-reduction product (`1163` branch 0) |
| Exact \(K_i<G\) | **69** | strict level-2 image; finite-level indices: index 2 (58), index 4 (5), index 6 (6) |
| Unresolved (OPEN) | **12** | finite-level surjective at levels 2,3,4; no exact membership certificate |

Class-level partition of the 69 classes:

- **34** classes with exact \(K_i=G\) for all three branches;
- **19** classes with exact \(K_i<G\) for all three branches (all strict at level 2);
- **4** classes with all three branches unresolved: codes `1547, 1657, 1739, 1851`;
- **12** mixed classes (some branches exact equal, some exact proper; after the `1163` free-reduction certificate no mixed class has an unresolved branch, and all 12 remaining unresolved branches lie in the four all-open classes).

Examples and calibration details:

- `1402` (open ternary 2-state bireversible): all three branches `PROPER_L2` with index 6; \(G_2=48\), \(K_{i,2}=8\).
- `1739` (open ternary 2-state bireversible): all three branches unresolved (level-2 order 648=648, level-3 order 816,293,376=816,293,376, level-4 still surjective).
- `1163`: branch 0 closed to \(K_0=G\) by length-4 free-reduction products (states 0 and 1 both obtained); branches 1 and 2 already exact equal at level 3, so the class is all-\(K_i=G\).
- `1547`: all three branches unresolved; level-2 order 1296=1296, level-3 order 1,632,586,752=1,632,586,752, level-4 surjective.
- `1657,1851`: two-state classes with modest level-4 orders (12 digits) but still surjective; unresolved.

The 12 unresolved branches are **not** claimed proper: exact membership candidate failures up to caps are inconclusive; level-3 membership BFS cap was 4000 and word-identity cap 2000 (additional alternate-representation tests with cap 1200 found no further complete equality). No finite/VF/VS/non-VF/non-VS identification is available for the unresolved classes; all 69 were nonabelian, not finite-certified at D61 caps, and had no rigid witness found in D61.

### 3.3 Results on 128 D60 open bireversible minimal-3 ternary classes — **COMPUTATIONAL CERTIFICATES / OPEN**

At levels 2 and 3 for all 128 classes, plus selected level-4 checks on the four open branches of the two mixed classes and on three all-open sample classes:

| Per-branch status (384 branches) | Count | Certificate |
|---|---:|---|
| Exact \(K_i<G\) at level 2 | **174** | strict image; indices 2 (63), 3 (42), 6 (69) |
| Exact \(K_i<G\) at level 3 | **29** | strict image; indices 2 (8), 3 (18), 6 (3) |
| Exact \(K_i<G\) at level 4 | **4** | indices 2 (4), from the two previously mixed classes |
| Exact \(K_i=G\) | **0** | no exact membership certificate found |
| Unresolved (OPEN) | **177** | surjective at levels 2 and 3; in three sampled classes also surjective at level 4 |

Class-level after the bounded level-4 checks:

- **69 classes** have all three \(K_i<G\) exactly (56 strict at level 2, 8 strict at level 3, 3 mixed level-2/3 strict, plus the two classes `63742,63903` whose remaining two branches became strict at level 4 index 2);
- **59 classes** remain all-unresolved at levels 2–3 (with 3 sampled classes, `6775,8197,15550`, also surjective at level 4);
- no mixed proper/open classes remain after the level-4 checks on `63742,63903`;
- no exact \(K_i=G\) certificate was found in any of the 128 bireversible classes.

Examples:

- `6694`: all three branches strict at level 2, index 2 (\(|G_2|=8, |K_{i,2}|=4\)).
- `15496`: all three branches surjective at level 2 (order \(81=81\)) and strict at level 3, index 3 (\(|G_3|=177147, |K_{i,3}|=59049\)).
- `63742, 63903`: at level 2 one branch was already strict index 2 and two branches were surjective; level-4 check makes the two remaining branches strict index 2, so both classes become all-proper.
- `6775`: all branches surjective at levels 2 (1296), 3 (3,265,173,504) and sampled level 4 (order with 28 digits equal); no exact equality certificate found.
- `8197,15550`: likewise surjective at levels 2–4 in the sampled check.

Level-4 testing was intentionally bounded: it was run on the four mixed open branches (essential to remove mixed status) and on three representative all-open classes; the remaining 56 all-open classes were not level-4-tested in this tick. No capped/surjective-only result is promoted to equality or properness. The 59 all-open classes remain nonabelian, not finite-certified at D60 caps, no rigid witness found, and **not** proved finite-rigid, trivial-rigid, VF, VS, or non-VF/non-VS.

### 3.4 Quotients \(Q\), finite/VF/VS status, and caps — **OPEN**

- No exact quotient \(Q=K_i/N_i\) or finite rigid section subgroup \(N_i=\pi_i(R_i)\) can be formed for these open classes: they have no certified nontrivial finite rigid subgroup (indeed no rigid witness found in D60/D61), and "no witness found" does not prove \(R_i=1\) or finite. Thus no exact \(E_i\)/quotient obstruction is available; our exact data are \(K_i\) properness/equality and finite-level indices only.
- None of the unresolved or exact-proper classes is certified finite, virtually free, virtually solvable, or non-VF/non-VS. Some may be finite groups beyond the recorded level/cap, some may have infinite rigid stabilizers, and some may genuinely satisfy M1 hypotheses; all are retained as **OPEN**.

---

## 4. Counterexample search and calibration against M1

- **No M1 counterexample found.** A counterexample would need finite rigid stabilizers (all \(R_i\) finite, hence trivial or finite nontrivial) and proper \(K_i<G\) with \(G\) non-VF/non-VS. Among the 197 tested classes:
  - 69 D60 classes and 19 D61 classes have all branches exactly proper, plus many mixed classes; these are the natural M1 testbeds.
  - None has a certified finite rigid stabilizer; D60/D61 open classes also have no group-type certificate (not VF/VS, not finite, not non-VF). The exact proper-\(K_i\) condition alone is not enough to satisfy the M1 hypotheses.
  - The D61 bireversible code `1402` (all \(K_i<G\) index 6 at level 2) and D60 codes `6694,15496` are concrete exact proper-\(K_i\) open candidates for follow-up, not counterexamples.
- **Known positive calibrations:**
  - Bellaterra: finite-state binary level-transitive, trivial rigid stabilizers, proper \(K_i=H<G\) index 2, \(G\cong C_2*C_2*C_2\) VF, satisfies D-A′ and D32's \(m=2r=2\).
  - Lamplighter: finite-state binary level-transitive, trivial rigid stabilizers, \(K_i=G\), VS, exponential growth (outside D-A′ counterexample scope by VS).
  - Finite nonabelian groups with proper \(K_i\) (D59): finite \(\Rightarrow\) VF/VS, positive.
- “Trapping”-type examples as such are not defined in the read shared docs; the Bellaterra proper-\(K\), lamplighter \(K_i=G\), and finite proper-\(K\) families are the available sharp calibrations. No calibrated example refutes M1.

---

## 5. Adversarial audit

1. **Goursat/kernel direction — checked.** \(\ker\pi_0=R_1\), \(\ker\pi_1=R_0\); \(N_0=\{x:(x,1)\in L\}=\pi_0(R_0)\), \(N_1=\pi_1(R_1)\). The opposite indexing is a common pitfall; our order formula \([G:K_i]=2|R_{1-i}|\) matches D32. \(N_0\times N_1\subseteq L\), \(\theta^{-1}(N_0\times N_1)=R_0R_1\), and \(F=R_0R_1\triangleleft G\) follow because a root swap swaps \(R_0,R_1\).
2. **Finite vs infinite index — checked.** D62-1 makes no finite-index claim on \(Q\) or \(K_i\). Finite \(Q\) forces \(G\) finite and gives the order formula; for infinite \(G\) and finite-index \(K_i\), no order/Euler formula is asserted. Infinite-index \(K_i\) is left as a residual quotient problem.
3. **Quotient extraction hazard — flagged.** \(G/F\) and \(Q\) need not be finite-state/self-similar/tree groups; D54-1 (finite-normal exclusion), branch/SIP theorems, and M1 cannot be reapplied to \(Q\) without a new action or property. The finite-by-free virtually free step is standard and used only to transport VF/VS equivalence.
4. **Normal-chain condition — checked.** Van Limbeek's theorem requires an infinite descending chain of finite-index subgroups each isomorphic to the ambient group and **each normal in the ambient group** with finite intersection; a single normal self-copy or a chain normal only term-by-term does not suffice. D62-2 states this restriction explicitly.
5. **No binary theorem transfer to degree 3.** All ternary diagnostics are degree-3 direct computations with \(S_3\) nonabelian products; no binary Prop. 3.7/3.9, no binary finite-normal exclusion D59-1, and no assumption that \(K_0,K_1,K_2\) are conjugate. In degree 3 with root action \(C_2\), the branches are not all conjugate; we computed each branch separately.
6. **Finite-level diagnostics are not all-\(n\) equalities.** Strict finite-level image \(K_{i,n}<G_n\) is an exact proof of \(K_i<G\). Surjectivity at levels 2–4 is only a diagnostic/lower-bound condition; equality is claimed only from exact word-identity/free-reduction certificates. Caps (`None`, membership BFS limits) are recorded as OPEN, never promoted. Level-4 testing was bounded to 4+9 branches in D60 and 13 branches in D61, not the full 128/69 sets.
7. **Calibration and implementation audit.** Bellaterra reproduces exact index-2 properness at level 3 (matching D32); lamplighter's exact free products prove \(K_i=G\) and caught a false-negative risk in first-found quotient words, which led to adding length-\(\le4\) free checks and closing D61 `1163` branch 0. The 128 bireversible D60 count matched D60's independent count; 2 bireversible D61 codes matched. SymPy permutation-group orders were used only on finite degree-9/27/81 groups; all strict inequalities are exact finite-level subgroup comparisons.
8. **No counterexample/classification overclaim.** Absence of a rigid witness, absence of finite-group certificate, nonabelianity, or proper finite-level images do not prove infinite rigid stabilizers, infinitude, trivial rigid stabilizers, or non-VF/non-VS. No M1/D-A′ proof or counterexample is claimed.

---

## 6. Exact open remainder, cross-route implications, and next step

**Exact open remainder.**

- **M1 theoretical:** prove \(Q=K_i/N_i\cong S/(R_0R_1)\) is VF or VS for binary finite-state level-transitive self-similar \(G\) with finite rigid stabilizers and proper \(K_i\), or construct a finite-state non-VF/non-VS counterexample. Residual subgates: (a) quotient extraction from the non-self-similar abstract \(Q\); (b) finite-index trivial-rigid normal-chain/self-copy obstruction; (c) trivial-rigid \(K_i\not\le S\) two-index pattern; (d) infinite-index \(K_i\); (e) nontrivial finite rigid \(R_i\) outside just-infinite groups.
- **D61 open classes:** 12 unresolved branches in codes `1547,1657,1739,1851` (all four classes unresolved on all branches); exact proper-\(K_i\) classes remain open on rigid finiteness/group type. `1402` is an exact all-proper index-6 level-2 bireversible testbed.
- **D60 bireversible open classes:** 59 all-open classes (`6775` etc.), 177 unresolved branches; level-4 testing was only sampled. The 69 all-proper classes (e.g. `6694,15496,63742,63903`) remain open on rigid finiteness/group type.
- **General D-A′:** M2 normal-chain obstruction and L1 profinite-rigid lifting remain as recorded in D54.

**Cross-route implications.**

- D62-1 gives a reusable **quotient-extraction test** for any Route D/B/C analysis of binary finite-rigid groups: all VF/VS questions reduce to the abstract quotient \(Q=S/\mathrm{Rist}_G(1)\). Branch-group criteria cannot shortcut this because infinite finite-rigid groups are not branch.
- D62-3 finite-level index divisibility \(e_n\mid m\), \(e_n\) nondecreasing is reusable in all finite-state screens (Routes A–D): it separates exact properness (strict finite-level image), potential finite-index bounds, and dense/unresolved \(K_i\), and directly informs L1/profinite-density questions.
- The exact \(K_i\) diagnostics supply concrete Stage-5 testbeds: bireversible `1402` and D60 all-proper classes are sharp M1 candidates whose finite-rigid status and VF/VS type must be settled before any M1 conclusion.

**Next step.** (i) On the 69 D60 all-proper classes and D61 `1402`, run guarded rigid-witness/finite-order/group-identification tests (not just deeper K_i) to decide whether any actually satisfies finite rigid; (ii) extend bounded level-4 strict-image checks to the remaining 56 D60 all-open classes only with a time cap, or prove equality via exact membership; (iii) attack the theoretical quotient-extraction/normal-chain gate D62-2, especially the trivial-rigid finite-index subcases \(K_i\le S\) and \(K_i\not\le S\); (iv) keep generic d-ary M1 separate: the degree-2 Goursat/index-2 reduction does not automatically transfer to \(m\ge3\), as the ternary branch diagnostics illustrate.
