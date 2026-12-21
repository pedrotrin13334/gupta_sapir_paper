# Route D60 report: ordered \((n,m)\) sweep Stage 3 — 3-state ternary exact screen (2026-12-20)

Scope: focused Route D task **D60** on universal gate **D-A′** (finite rigid stabilizers ⇒ virtually free or virtually solvable) and the ordered \((n,m)\) sweep **Stage 3**: 3-state, 3-letter (ternary) invertible Mealy automata. Read `docs/route_recovery_plan_2026-12-20.md`, `docs/strategic_research_frame_2026-12-20.md`, `docs/cross_route_transfer_matrix.md`, `docs/agent_routeD58_report.md`, and `docs/agent_routeD59_report.md`. No shared docs were edited; only this report is written. All computations were light, single-threaded Python/C (no parallel processes, no GAP, bounded memory/time; temporary reproducible C helpers under `/tmp/d60`). Labels: **PROVED**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **OPEN**, **REFUTED (audit correction)**.

**Headline.** General D-A′ remains **OPEN**; no counterexample to D-A′ or T and no certified non-VF/non-VS group was found in the 3-state ternary minimal-3 stratum. We give exact reusable degree-3 criteria (signed-state \(S_3\)-word identity BFS, two-identity-section rigid witnesses, exact commutator abelianity, exact finite-group Schreier-kernel certificates), perform a full exact enumeration/orbit reduction of all \(162^3=4{,}251{,}528\) raw ternary 3-state automata under the full 72-element symmetry group, and screen all **59,963** canonical minimal-3 automaton classes.

- **44,630** of the 59,963 minimal-3 canonical classes are **PROVED** to have nontrivial \(\operatorname{Rist}_G(1)\) by exact rigid witnesses (word in \(\operatorname{St}_G(1)\) with two sections exactly identity and the remaining section nontrivial at a finite tree level). Every elimination is certified by the exact word problem; capped BFS calls were never used as identity or elimination.
- In the remaining **15,333** classes, **611 are PROVED abelian** by exact commutator identities (outside T by polynomial growth; positively virtually solvable for D-A′), **353 nonabelian classes are certified finite groups** (positive virtually free cases, orders 6–216), and **14,369 classes are the exact open remainder**. The remainder is disjoint from the abelian and finite-certified categories: \(44{,}630+611+353+14{,}369=59{,}963\).
- **Correct bireversible scope (ternary caution).** Under the standard *bireversible* definition (forward transition maps \(q\mapsto q|_a\) bijective for every \(a\), and the combined map \((q,a)\mapsto(\pi_q(a),q|_a)\) bijective), there are **197** bireversible classes among all 59,963 minimal-3 classes. All **197** survive every rigid-witness elimination (0 proved to have nontrivial \(\operatorname{Rist}(1)\)): **42** are in the exact abelian category, **27** are certified finite nonabelian, and **128** lie in the open remainder. Because Grigorchuk–Savchuk Prop. 3.7/3.9 are stated for binary trees/finite-state groups and explicitly warn that non-binary local nontriviality is not formulated via rigid stabilizers, we **do not** infer trivial \(\operatorname{Rist}(1)\) for any ternary bireversible class from bireversibility; their status remains computational/open.
- **Exact trivial groups:** 0 trivial groups occur in the minimal-3 stratum (proved: a trivial group has all root permutations identity, hence all states bisimilar, so minimal size 1). Across the full raw 3-state space, the 19,683 raw all-root-identity automata form 638 raw 72-symmetry orbits, all minimizing to the single trivial 1-state automaton. Minimalized smaller-state counts are 3 classes of minimal size 1 and 141 classes of minimal size 2.
- No published full classification of 3-state ternary automaton groups was used or claimed. Klimann–Mairesse–Picantin, arXiv:1310.4856, is cited only as context (computational enumeration of 233,339 invertible-or-reversible 3-letter 3-state Mealy automata, 14,089 detected finite (semi)groups with a \(>4000\) cutoff and conjectural stopping rule, 335 bireversible classes up to equivalence); those are neither exact classification proofs nor our conventions.

---

## 1. Conventions and literature scope

### 1.1 Encoding and symmetry group — **COMPUTATIONAL**

States are \(Q=\{0,1,2\}\). A state \(q\) is encoded by a root permutation \(\pi_q\in S_3\) and section triple \((q|_0,q|_1,q|_2)\in Q^3\). Using the lexicographic permutation list
\[
\pi_0=(0,1,2),\ \pi_1=(0,2,1),\ \pi_2=(1,0,2),\ \pi_3=(1,2,0),\ \pi_4=(2,0,1),\ \pi_5=(2,1,0),
\]
the state code is
\[
\mathrm{sc}(q)=27\,\mathrm{ind}(\pi_q)+9(q|_0)+3(q|_1)+(q|_2)\in\{0,\ldots,161\},
\qquad
\mathrm{code}=\mathrm{sc}(0)+162\,\mathrm{sc}(1)+162^2\mathrm{sc}(2).
\]
Words are read left-to-right: an automorphism acts by \(\pi_q\) at the root and then by the section at the input symbol. For a word \(w=e_1\cdots e_k\), the root permutation is the sequential product
\(\pi_{e_1}\pi_{e_2}\cdots\) under the convention \((\pi\tau)(x)=\tau(\pi(x))\). This noncommutative convention is essential in degree \(3\) (unlike the binary parity case).

The 72 symmetry transformations are:
1. state relabeling by \(S_3\) (6);
2. alphabet relabeling by \(\tau\in S_3\) (6), acting as \(\pi'_q=\tau^{-1}\pi_q\tau\), \(s'_{q,a}=s_{q,\tau(a)}\);
3. global inversion of all generators (2), where \(q^{-1}\) has root \(\pi_q^{-1}\) and sections \((q^{-1})|_b=(q|_{\pi_q^{-1}(b)})^{-1}\) (as generator labels in the inverted automaton: index \(s_{q,\pi_q^{-1}(b)}\)).

Minimization is the coarsest Mealy bisimulation partition by \((\pi_q,\text{classes of }q|_0,q|_1,q|_2)\).

### 1.2 Literature statements and scope warnings

- No published full classification of 3-state 3-letter automaton groups was found. Klimann–Mairesse–Picantin (`https://arxiv.org/html/1310.4856v1`, arXiv:1310.4856) report a computational enumeration of 233,339 invertible-or-reversible 3-letter 3-state Mealy automata, 14,089 detected finite (semi)groups, a \(>4000\)-element cutoff, a conjectural stopping rule, and 335 bireversible 3-state ternary automata up to equivalence. These depend on their reduction conventions and are not exact classification proofs; none of our counts use them.
- Grigorchuk–Savchuk arXiv:1212.0605 Prop. 3.7 (`Rist(1)=1` iff essentially free) and Prop. 3.9 (bireversible ⇒ essentially free) are formulated for binary-tree finite-state groups. Their text explicitly notes that for non-binary trees local nontriviality cannot be formulated via rigid stabilizers. We therefore assert **no** binary-to-ternary transfer of Prop. 3.7/3.9; all ternary rigid-stabilizer conclusions below are direct exact witnesses in degree 3.
- The binary finite-normal exclusion D59-1 (root action onto \(C_2\)) is not assumed in degree 3; the exact finite-group certificate D60-4 and exact word-problem lemmas are degree-independent.

---

## 2. Reusable exact degree-3 criteria

### D60-1 (exact word identity for ternary finite-state tree automata) — **PROVED**

Let \(A\) be a 3-state ternary invertible automaton and form the signed alphabet \(Q^\pm=\{+0,+1,+2,-0,-1,-2\}\). Define root maps and sections of signed letters by
\[
\pi_{+q}=\pi_q,\quad (q)|_a=q|_a;
\qquad
\pi_{-q}=\pi_q^{-1},\quad (-q)|_a=-(q|_{\pi_q^{-1}(a)}).
\]
For a word \(w\in(Q^\pm)^*\), its action is the sequential composition of its signed letters. The section word \(w|_a\in(Q^\pm)^*\) is computed left-to-right: maintain the current input symbol \(c\) (initially \(a\)); for each signed letter \(e\), append \(-e\)'s section letter determined by \(e|_c\), then update \(c\mapsto\pi_e(c)\). Free reduction deletes adjacent \(e,e^{-1}\).

Define `word_identity(w)` by BFS over all reachable free-reduced section words starting at \(w\): at every reachable word \(u\), compute the sequential product of all signed root permutations in \(S_3\); if any such product is not the identity permutation, return `False` (a finite-level vertex witness); if the reachable set is exhausted with all products identity, return `True`; if a search cap is hit, return `None` (inconclusive only).

**Claim.** `word_identity(w)=True` iff \(w\) acts trivially on the full ternary rooted tree, i.e. \(w=1\) in \(G\). `False` is an exact finite-level nonidentity certificate. Termination is finite because every section word has length \(\le |w|\) over the six signed letters.

*Proof.* The section recursion follows from \(g(a v)=\pi_g(a)\cdot(g|_a)(v)\) and the inverse formula \(g^{-1}(b v)=\pi_g^{-1}(b)\cdot(g|_{\pi_g^{-1}(b)})^{-1}(v)\). If every reachable section word has identity root permutation, induction on word length shows \(w\) fixes every vertex at every finite level; conversely any nontrivial tree automorphism moves some finite vertex, whose section word has nonidentity root permutation. Faithfulness of the action on finite ternary words gives the group statement. ∎

*Reuse:* same proof works for any finite \(d\)-ary finite-state automaton, replacing \(S_3\) by \(S_d\). It is a reusable exact word-problem/certificate tool for every finite-state screen.

### D60-2 (degree-3 rigid-witness criterion) — **PROVED**

Let \(w\in\operatorname{St}_G(1)\) (root permutation identity). If two of its three first-level sections \(w|_0,w|_1,w|_2\) are exactly the identity element of \(G\) (each certified by D60-1, or freely empty) and the remaining section \(w|_v\) is nontrivial (certified by a finite-level witness or D60-1 `False`), then \(w\ne1\) and \(w\in\operatorname{rist}_G(v)\), so \(\operatorname{Rist}_G(1)\ne1\).

*Proof.* Root identity and identity sections on two branches mean \(w\) acts trivially outside the subtree rooted at \(v\); nontriviality of \(w|_v\) implies \(w\) is nonidentity on a finite level. Hence \(w\in\operatorname{rist}_G(v)\setminus\{1\}\). ∎

*Local special case:* if a state \(q\) has root permutation identity and exactly one of its three section states acts nontrivially at a finite level while the other two act trivially (decidable exactly by reachability of nonidentity root permutations from a state), then \(q\) itself is a rigid witness. (See audit correction in §6: the reverse-reachability array must allow indegree up to \(3\cdot3=9\).)

### D60-3 (exact abelianity certificate) — **PROVED**

If for all \(0\le i<j\le2\) the commutator \([q_i,q_j]=q_i q_j q_i^{-1}q_j^{-1}\) satisfies `word_identity=True` (no cap hit), then \(G\) is abelian. As a finitely generated abelian group it has polynomial word growth (outside T) and is virtually solvable (positive D-A′ VS). If any commutator returns `False`, \(G\) is proved nonabelian by a finite-level witness.

### D60-4 (finite-group / order / \(K_i\) adapters; only finite-group certificates applied broadly here) — **PROVED / COMPUTATIONAL CERTIFICATE**

1. **Exact finite-group certificate.** Fix level \(n\), let \(G_n\le\operatorname{Sym}(\{0,1,2\}^n)\) be the finite quotient generated by the three state permutations. Choose transversal words \(\tau_h\) for all \(h\in G_n\) and form the positive Schreier kernel generators
   \(\tau_h\,s\,\tau_{hs}^{-1}\) for \(h\in G_n\), \(s\in\{0,1,2\}\).
   If every nontrivial such word satisfies exact `word_identity=True`, then \(\operatorname{St}_G(n)=1\), so \(G\cong G_n\) is finite of order \(|G_n|\). If any returns `False`, this only shows \(\operatorname{St}_G(n)\ne1\) (a deeper nonidentity element); it does not prove infiniteness. Caps are inconclusive. Levels \(n=2,3,4\) were used (level-4 cap \(|G_n|\le2048\), identity cap 2000).
2. **\(K_i\) adapters.** The D59-3 logic is degree-independent: strict finite-level image \(H_i^{(n)}<G_n\) proves \(K_i<G\); a state-membership word identity proves \(K_i=G\); finite-level surjectivity alone is only a diagnostic. Full \(K_i\) classification was not run over the 14,369-class open remainder.
3. **Finite order.** Finite subgroups of \(\operatorname{Aut}(T_3)\) have order \(2^a3^b\); an exact finite-order test would test powers \(2^a3^b\) by D60-1. D59-2's fixed-vertex iteration proof also works in any finite degree, but was not used for the bulk screen.

---

## 3. Exhaustive ternary enumeration and Stage 3 screen

### 3.1 Raw/minimal-state strata — **COMPUTATIONAL**

Per state there are \(6\cdot 3^3=162\) choices, so the raw space is \(162^3=4{,}251{,}528\). Full 72-symmetry orbit reduction was feasible via a visited bitset; no partial-coverage shortcut was needed for enumeration. Minimization and symmetry preserve minimal state count (0 failures in 4,933,440 transformed checks).

| Minimal state count | Raw automata | Raw 72-symmetry orbits | Minimized automaton classes up to symmetry | Label |
|---|---:|---:|---:|---|
| 1 | 118,098 | 3,010 | 3 | COMPUTATIONAL |
| 2 | 303,750 | 5,547 | 141 | COMPUTATIONAL |
| 3 (new 3-state stratum) | **3,829,680** | **59,963** | **59,963** | COMPUTATIONAL |
| Total | 4,251,528 | 68,520 | 60,107 | COMPUTATIONAL |

Notes: for minimal count 3 each raw automaton is already minimal, so raw 72-orbits are exactly automaton classes under \(S_3(\text{states})\times S_3(\text{alphabet})\times\) inversion. For counts 1 and 2, the raw-orbit column counts unminimized 3-state representatives and differs from minimized automaton classes (minimal size 1: root cycle types identity/transpositions/3-cycles give 3 classes; minimal size 2: 1,920 raw 2-state automata with distinct root perms give 141 classes under \(S_2\times S_3\times\mathrm{inv}\)). The all-root-identity trivial raw automata (19,683) form 638 raw 72-orbits; all minimize to the unique trivial 1-state automaton. No trivial group occurs in the minimal-3 stratum.

Stage 3 analysis below is on the **59,963 canonical minimal-3 classes**.

### 3.2 Exact elimination of nontrivial \(\operatorname{Rist}(1)\) — **COMPUTATIONAL CERTIFICATES**

For each automaton we generated the Schreier generators of \(\operatorname{St}_G(1)\) from a transversal of the root-permutation image \(H\le S_3\) (at most \(18\) positive Schreier generators; signed list at most 36 before exact deduplication), computed their three section words, and searched products whose two section words are exact identity while the third is nontrivial. Finite-level permutation filters (depth 2 or 3, on \(9\) or \(27\) leaves) were used **only** to find candidates; every elimination was confirmed by D60-1 exact word identity (or free reduction) and finite-level/root nontriviality of the third section. BFS caps returned inconclusive and were never used to eliminate.

| Elimination stage (in order) | Classes eliminated | Running survivor count | Cap/inconclusive notes |
|---|---:|---:|---|
| True local trivial-section rigid witness | 54 | 59,909 | fixed reachability screen |
| Single signed Schreier generator, two exact identity sections | 4,866 | 55,043 | BFS cap 600; no capped result used |
| Length-2 free-empty two sections | 10,714 | 44,329 | exact free reduction |
| Length-3 free-empty two sections | 7,632 | 36,697 | exact free reduction |
| Length-2 exact identity (depth-2 filtered) | 1,523 | 35,174 | cap 1200; caps recorded inconclusive |
| Length-3 exact identity (depth-2 filtered MITM) | 1,466 | 33,708 | 40 candidate cap events |
| Length-4 free-empty two sections (MITM) | 11,861 | 21,847 | 18 candidate cap events |
| Length-4 exact identity (depth-3 filtered MITM) | 2,363 | 19,484 | 6,678 candidate cap events |
| Length-5 free-empty two sections | 3,418 | 16,066 | 70 cap events |
| Length-6 exact identity for \(ng\le8\) generators (exact-deduplicated triples, depth-3 filtered) | 733 | **15,333** | 121,278 cap events |
| **Total proved nontrivial \(\operatorname{Rist}(1)\)** | **44,630** | | |

Here \(ng\) is the number of distinct signed Schreier generators after exact group-element deduplication. Length-6 exact search was run only for \(ng\le8\); for larger \(ng\) no length-6 exact search was performed. Length-5 exact search was not run in the final cascade. Deeper/longer witnesses may remain in the open remainder; the open count is not a proof of trivial \(\operatorname{Rist}(1)\).

**Consistency check.** All 197 correct-bireversible minimal-3 classes survive every elimination stage, as expected heuristically (though not a theorem in degree 3; see §1.2). Previously, with an erroneous one-sided bireversible test, the count was wrongly 556; corrected test gives 197 and zero eliminations.

### 3.3 Exact abelian, trivial, and finite classes — **COMPUTATIONAL CERTIFICATES**

- **Abelian:** among all 59,963 minimal-3 classes, exact commutator tests give **883 abelian** classes; 272 of these were already eliminated by exact rigid witnesses, leaving **611 abelian** classes in the post-rigid remainder. All 611 are outside T by polynomial growth and positive virtually solvable for D-A′. Root action sizes: \(546\) classes with root group \(C_2\), \(65\) with root group \(C_3\); none with root \(S_3\).
- **Trivial:** 0 minimal-3 classes; 1 minimized 1-state trivial class (638 raw 72-orbits of all-root-identity raw automata).
- **Finite groups certified:** among the post-rigid remainder, **784** classes are certified finite by exact Schreier-kernel word identities at level 4 (with levels 2/3 also checked; order cap 2048, identity cap 2000). Of these, 431 are abelian and **353 are nonabelian**, with orders:
  \(6(30),8(35),12(47),16(64),18(24),24(27),36(24),48(64),54(8),64(1),72(6),108(14),216(9)\).
  All finite ⇒ virtually free/outside T and positive D-A′ cases. Finite groups with larger faithful level/order or not caught by level-4 cap remain in the open remainder; no claim that open classes are infinite.
- **Bireversible (correct two-condition definition):** 197 total minimal-3 classes; 42 abelian, 27 certified finite nonabelian, 128 open; 0 rigid-eliminated. No binary theorem is applied to infer trivial \(\operatorname{Rist}(1)\).

### 3.4 Final disjoint partition of 59,963 minimal-3 classes

| Category | Count | Label |
|---|---:|---|
| (a) Proved nontrivial \(\operatorname{Rist}_G(1)\) via exact rigid witness | **44,630** | COMPUTATIONAL CERTIFICATE / PROVED |
| (b) Exact abelian (in remainder) | **611** | PROVED / COMPUTATIONAL CERTIFICATE |
| (c) Bireversible (overlap, not disjoint category; see below) | 197 total: 42 abelian + 27 finite nonab + 128 open | COMPUTATIONAL + OPEN |
| (d) Certified finite nonabelian (in remainder) | **353** | COMPUTATIONAL CERTIFICATE |
| (e) Exact open remainder (nonabelian, not finite-certified, no witness found) | **14,369** | OPEN |
| Total | **59,963** | |

Disjoint sum: \(44{,}630+611+353+14{,}369=59{,}963\). Among the open remainder: root group \(C_2\): 1,865; \(C_3\): 2,360; \(S_3\): 10,144; bireversible: 128. Every open class is exact nonabelian (a commutator finite-level witness exists) and failed all finite-cert attempts at level-4 cap 2048; it is not claimed infinite or trivial-rigid.

---

## 4. Cross-route implications and transfer

- **D60-1 (exact signed \(S_d\)-word identity)** transfers verbatim to D-A′ M1/M2, U2/U3 finite-state candidates, F8/G3, Route B/C finite-quotient screens, and Stage 4 2-state \(m\)-ary automata. For \(d\ge3\) root permutations are nonabelian: one must multiply full \(S_d\) permutations in the correct sequential order; binary parity/XOR is insufficient.
- **D60-2 (degree-3 two-identity-section rigid witness)** is the degree-3 analogue of D58-2 and transfers to any fixed degree \(d\) (requiring \(d-1\) exact identity sections). It directly certifies nontrivial rigid stabilizers for D-A′ and cannot be weakened to abelianized section data (D41 root-swap rule).
- **D60-3 abelianity and D60-4 finite-group Schreier-kernel certificate** are universal finite-state tools. Every certified finite group is a positive virtually free case; every exact abelian class is outside T and positively virtually solvable. The finite-level strict-image / exact-membership \(K_i\) templates of D59-3 transfer to ternary state sets, but full \(K_i\) classification of the 14,369 open classes remains undone.
- **Ternary-specific cautions:** root action can be \(C_2,C_3,S_3\); finite torsion primes are \(2,3\); the binary finite-normal exclusion D59-1 and binary bireversible⇒\(\operatorname{Rist}(1)=1\) theorem are not asserted in degree 3. Ternary bireversible classes surviving every exact witness search are only computational evidence, not proof of trivial rigid stabilizer.
- **Audit warning for all routes:** reverse-reachability in a \(d\)-ary automaton can have indegree up to \(d|Q|\) (here 9), not \(|Q|\); under-sizing caused 263 false local eliminations in a first pass, all detected and reprocessed. Any local trivial-state/rigid filter in Stages 4/5 must size adjacency arrays accordingly.
- **Open-remainder role:** the 14,369 canonical codes provide exact degree-3 testbeds for D-A′ M1 proper \(K_i\), L1 profinite lifting, finite-presentation/finite-order classification, and any structural D-A′/D-C′ gate. Stage 4 (2-state \(m\)-ary/bounded activity) should reuse D60-1/D60-2/D60-3/D60-4 and keep the non-binary bireversibility caveat.

---

## 5. Adversarial audit

1. **Caught and corrected local-filter array bug — REFUTED first pass.** The initial `trivial_states` reverse-adjacency array had capacity 3 while indegree can be \(3\cdot3=9\), corrupting stack memory. Independent verification of all 317 local witnesses found 263 invalid (54 genuinely valid). The bug caused false local eliminations only in the local stage (no other stage called it). All 263 classes were reprocessed through the entire cascade; corrected totals in §3 are exact: 54 true local, plus 160 further rigid eliminations among readded classes etc. No false local elimination remains.
2. **Bireversibility convention corrected.** A first screen checked only the combined map \((q,a)\mapsto(\pi_q(a),q|_a)\) (inverse reversibility). Standard bireversible also requires every forward transition map \(q\mapsto q|_a\) to be bijective. Recomputing with both conditions changed the total from 556 to **197**; all 197 survive rigid elimination (0 eliminated), a useful consistency check but not a proof.
3. **Finite-certificate buffer guard.** Word reconstruction in finite-group certification was changed from a silent 128-byte buffer to a guarded buffer with explicit inconclusive return; counts were unchanged (769 old +15 readded), so no certificate relied on truncation. Seven independent Python finite-group checks (orders 3,4,8,16,64,108,216) reproduced the finite quotient and verified all Schreier-kernel generators as exact identities.
4. **Independent ternary core audit.** On 720 random signed words across 120 minimal-3 automata, C and an independent Python implementation agreed on root permutation and `word_identity` with 0 mismatches; explicit finite-level tree permutations at depths 4/5 agreed; algebraic inverse tests (`w w^{-1}`, section inverse formula) had 0 failures.
5. **Independent witness audit.** Random samples from every elimination stage plus all 54 corrected local witnesses (2,334 total checked) were independently verified in Python: root permutation identity, two sections exact identity, third section finite-level nontrivial. 0 failures.
6. **Caps are never proofs.** `word_identity` returns `None` on cap overflow; every elimination path tested `==True`/`==False` explicitly. Recorded candidate cap events (e.g. 6,678 at exact4, 121,278 at exact6) remain inconclusive/open; capped results were never promoted to identity or nonidentity.
7. **No published classification or binary theorem reliance.** Klimann–Mairesse–Picantin counts are context only and use different conventions/cutoffs. Grigorchuk–Savchuk Props. 3.7/3.9 are not applied to ternary trees. No claim of trivial \(\operatorname{Rist}(1)\) is made for the 128 open bireversible classes.
8. **Finite-level data.** Finite-level permutation prefilters, root-action diagnostics, and finite quotient orders are candidate filters/diagnostics only; every positive conclusion in §§3–4 uses exact word identity, exact free reduction, exact commutator identity, or exact finite Schreier-kernel certificate. Finite cert failure is not infiniteness.
9. **No extension or counterexample claim.** Nothing proves general D-A′ or resolves M1/M2/L1; no non-VF/non-VS or counterexample to T is certified; open remainder may contain finite groups not caught at level 4, infinite groups, or longer rigid relations.
10. **Resource compliance.** All runs single-threaded (one core), bounded memory (largest transient per-class arrays a few MB), no GAP, no parallel agents; total single-core computation about 3–4 minutes across screening stages. Only this report was written under `docs/`.

---

## 6. Exact open remainder and next step

**Exact open remainder:** 14,369 canonical minimal-3 ternary automaton codes (base-162 convention in §1.1), listed in the appendix. They are:
- exact nonabelian (commutator finite-level witness);
- not certified finite at level 4 with order cap 2048;
- no nontrivial \(\operatorname{Rist}(1)\) witness found through: local, single Schreier exact, free products length 2–5, exact products length 1–4, and exact length-6 products for \(ng\le8\);
- 128 are bireversible; root group sizes \(C_2\):1,865, \(C_3\):2,360, \(S_3\):10,144.

**Next step.** Priority: (i) resolve the 128 open ternary bireversible classes first (small, structurally constrained; test whether they are finite, free products, or have longer rigid/trivial-rigid behavior; do not invoke binary Prop. 3.9); (ii) run guarded \(K_i\)/finite-presentation probes on small-\(ng\) open codes; (iii) bounded length-5 exact and length-6 exact for \(ng\ge9\) only after optimizing/deduplicating; (iv) feed the reusable D60-1/D60-2/D60-3/D60-4 criteria and ternary cautions into Stage 4 (2-state \(m\)-ary) and Stage 5 structural gates.

---

## Appendix — exact open remainder (14,369 canonical minimal-3 codes)

Convention: `code = sc(0) + 162 sc(1) + 162^2 sc(2)`, `sc(q)=27*pi_q+9*s0+3*s1+s2` with \(\pi\) in the lexicographic \(S_3\) list of §1.1.

```
702 706 717 719 726 727 737 740 745 746 749 752 847 848 854 856
871 879 880 889 896 898 901 904 906 910 912 913 916 952 955 956
958 961 962 1354 1358 1362 1363 1364 1365 1366 1381 1387 1388 1390 1391 1393
1400 2295 2297 2303 2313 2314 2315 2317 2321 2349 2357 2363 2367 2368 2369 2371
2375 2812 2815 2821 2825 2833 2839 2840 2845 2848 2852 2858 4379 4384 4385 4388
4393 4397 4406 4412 4415 4420 4421 4424 4432 4433 4435 4442 4444 4445 4453 4460
4462 4469 4471 4472 4478 5033 5051 5060 5068 5069 5072 5084 5093 5105 5107 5109
5111 5114 5120 5129 5194 5195 5203 5218 5221 5223 5224 5226 5227 5228 5230 5232
5233 5236 5243 5245 5254 5255 5257 5272 5281 5282 5299 5308 5317 5707 5708 5711
5716 5720 5728 5737 5740 5755 5761 5764 5765 5999 6004 6017 6023 6026 6027 6028
6029 6035 6036 6038 6043 6044 6045 6046 6047 6048 6050 6053 6054 6055 6056 6065
6066 6068 6071 6072 6073 6074 6080 6081 6083 6089 6092 6098 6101 6104 6108 6110
6119 6126 6128 6161 6167 6175 6179 6187 6190 6195 6196 6199 6202 6204 6205 6206
6208 6217 6221 6226 6231 6235 6244 6253 6260 6280 6289 6491 6503 6509 6527 6530
6542 6551 6558 6567 6569 6578 6581 6584 6661 6669 6673 6675 6676 6677 6679 6684
6685 6687 6688 6690 6691 6693 6694 6696 6698 6703 6711 6712 6720 6722 6723 6725
6729 6730 6731 6739 6749 6750 6756 6757 6766 6774 6775 7147 7151 7160 7165 7174
7178 7186 7189 7213 7219 7222 7232 7457 7463 7466 7471 7483 7484 7486 7490 7492
7493 7494 7495 7496 7502 7511 7520 7521 7525 7529 7538 7544 7546 7549 7556 7572
7574 7575 7577 7619 7624 7628 7645 7646 7648 7651 7653 7654 7655 7657 7658 7662
7663 7665 7666 7673 7675 7676 7678 7680 7681 7682 7684 7688 7690 7702 7708 7709
7711 7712 7734 7735 7737 7738 7949 7952 7967 7970 7975 7976 7979 7985 7997 8000
8006 8019 8021 8025 8027 8035 8039 8045 8110 8111 8131 8134 8137 8138 8139 8140
8142 8143 8144 8146 8152 8158 8164 8165 8166 8167 8169 8171 8188 8191 8197 8198
8204 8212 8215 8220 8221 8225 8233 8596 8600 8618 8623 8624 8627 8632 8644 8652
8654 8656 8671 8677 8681 13136 13139 13154 13156 13163 13164 13165 13166 13170 13171 13172
13174 13217 13220 13235 13244 13247 13785 13787 13795 13801 13805 13814 13815 13822 13823 13835
13841 13844 13847 13848 13849 13862 13868 13871 13877 13880 13886 13889 13895 13898 13901 13904
13937 13939 13943 13944 13947 13948 13949 13951 13966 13969 13975 13978 13984 13991 13996 14023
14028 14029 14032 14038 14045 14047 14050 14053 14055 14059 14061 14062 14065 14083 14086 14088
14089 14092 14422 14430 14432 14433 14434 14449 14458 14459 14467 14482 14484 14485 14486 14488
14491 14494 14509 14512 14518 14519 14521 14530 14536 14537 14539 14540 14542 15233 15245 15263
15272 15274 15275 15279 15280 15317 15326 15338 15341 15344 15353 15397 15400 15404 15406 15417
15423 15424 15427 15432 15433 15435 15439 15441 15471 15477 15478 15495 15496 15498 15500 15506
15512 15516 15517 15518 15520 15524 15531 15532 15540 15541 15544 15546 15547 15549 15550 15880
15883 15888 15893 15901 15907 15908 15913 15915 15920 15924 15926 15928 15934 15935 15937 15947
15949 15951 15952 15953 15955 15961 15976 15979 15988 15989 15994 15997 16001 16007 17338 17339
17348 17365 17371 17372 17373 17375 17383 17419 17446 17447 17456 26758 26765 26766 26770 26774
26775 26779 26783 26785 26787 26792 26800 26801 26808 26809 26810 26812 26814 26819 26820 26825
26827 26828 26831 26833 26834 26835 26836 26837 26866 26873 26879 26882 26885 26888 27092 27101
27109 27113 27114 27123 27124 27132 27133 27134 27141 27142 27143 27144 27145 27146 27148 27149
27153 27154 27155 27156 27157 27158 27159 27160 27161 27190 27195 27196 27197 27205 27206 27215
27243 27248 27257 27275 27282 27283 27284 27286 27287 27299 27302 27304 27305 27307 27308 27310
27311 27313 27316 27319 27575 27578 27581 27584 27587 27590 27597 27602 27606 27607 27608 27609
27610 27621 27622 27624 27625 27628 27630 27631 27632 27633 27634 27635 27637 27638 27640 27641
27642 27643 27644 27646 27678 27683 27688 27689 27698 28217 28220 28223 28226 28229 28232 28235
28238 28241 28271 28274 28277 28280 28283 28286 28289 28292 28295 28378 28541 28550 28557 28559
28561 28562 28565 28593 28595 28601 28602 28606 28607 28610 28611 28612 28613 28615 28616 28619
28702 28706 28715 28719 28720 28723 28724 28727 28729 28733 28735 28736 28742 28753 28754 28757
28760 28762 28763 28764 28766 28768 28769 28771 28772 28773 28775 28777 28778 28780 28781 28811
28814 28817 28820 28823 28826 28829 28832 28835 28881 28883 28885 28889 28893 28895 28896 28898
28914 28916 28919 28923 28924 28925 28926 28928 28930 28931 28932 28933 28934 28935 28937 28938
28939 28940 28941 28942 28943 28976 28979 28982 28985 28994 29026 29033 29042 29043 29044 29045
29047 29048 29053 29055 29058 29059 29064 29069 29076 29077 29079 29080 29081 29082 29083 29086
29088 29089 29090 29091 29092 29093 29095 29096 29097 29098 29099 29100 29101 29102 29103 29104
29105 29134 29135 29136 29138 29140 29141 29146 29150 29156 30164 30168 30172 30173 30176 30179
30182 30213 30214 30217 30221 30222 30223 30224 30226 30227 30230 30235 30236 30239 30330 30332
30334 30338 30344 30375 30376 30377 30379 30383 30384 30385 30386 30388 30389 30392 30393 30395
30397 30398 30401 30653 30662 30671 30783 30789 30797 30798 30803 30821 30822 30823 30824 30830
30831 30832 30833 30842 30848 30851 30854 30857 30859 30860 30878 30883 30884 30886 30887 30905
30909 30911 30912 30914 30923 30932 30939 30940 30941 30947 30954 30963 30965 30976 30978 30984
30985 30987 30990 30993 30994 31035 31038 31039 31040 31048 31071 31074 31093 31098 31100 31102
31271 31301 31310 31319 31346 31440 31443 31449 31452 31461 31467 31470 31471 31474 31476 31479
31480 31494 31497 31506 31516 31524 31525 31534 31543 31552 31561 31570 31917 31922 31926 31931
31935 31941 31945 31950 31952 31954 31955 31959 31961 31963 31964 31971 31980 31983 31996 31998
31999 32004 32005 32006 32007 32008 32015 32017 32018 32052 32054 32062 32063 32079 32096 32097
32099 32100 32111 32117 32120 32122 32123 32126 32129 32137 32138 32147 32154 32155 32156 32165
32173 32174 32180 32181 32182 32183 32216 32219 32225 32228 32231 32234 32237 32279 32285 32288
32405 32408 32412 32418 32421 32423 32428 32430 32433 32434 32435 32440 32443 32445 32446 32448
32449 32450 32451 32452 32453 32455 32459 32460 32461 32462 32466 32468 32469 32470 32471 32477
32478 32480 32486 32487 32488 32489 32496 32497 32503 32504 32507 32514 32521 32523 32524 32526
32529 32530 32532 32533 32538 32543 32548 32550 32555 32556 32557 32558 32559 32560 32561 32727
32744 32745 32747 32748 32759 32768 32771 32777 32793 32795 32802 32803 32804 32807 32813 32825
32829 32831 32867 32876 32879 32882 32885 32892 32894 32898 32901 32904 32906 32907 32910 32914
32916 32919 32920 32921 32922 32928 32931 32932 32933 32935 32937 32938 32939 32941 32945 32946
32948 32952 32955 32956 32960 32964 32965 32966 32968 32973 32974 32975 32976 32977 32982 32983
32985 32987 32991 32993 32995 32997 32998 33000 33010 33012 33015 33016 33018 33019 33024 33027
33029 33036 33039 33041 33042 33043 33044 33045 33047 33375 33380 33384 33389 33390 33392 33393
33396 33399 33400 33403 33408 33412 33417 33418 33419 33421 33422 33427 33429 33431 33432 33433
33434 33438 33441 33442 33454 33455 33456 33457 33458 33462 33463 33465 33466 33471 33473 33476
33508 33509 33510 33512 33520 33521 33530 33537 33545 33549 33551 33562 33569 33572 33575 33578
33584 33587 33593 33602 33604 33605 33629 33630 33631 33632 33638 33675 33676 33677 33683 33686
33863 33866 33867 33870 33875 33878 33879 33888 33891 33892 33893 33894 33898 33900 33901 33902
33906 33907 33910 33915 33917 33920 33921 33924 33925 33926 33927 33928 33929 33934 33935 33943
33945 33947 33951 33952 33953 33954 33955 33956 33961 33969 33970 33978 33979 33981 33982 33987
33988 33990 33991 33994 33996 33998 34002 34006 34007 34010 34014 34015 34016 34017 34018 34185
34193 34197 34199 34210 34214 34217 34220 34223 34226 34229 34235 34241 34242 34244 34250 34253
34269 34270 34271 34278 34279 34283 34285 34287 34289 34324 34333 34334 34350 34352 34353 34355
34356 34359 34361 34365 34368 34372 34374 34377 34378 34379 34380 34382 34384 34386 34387 34388
34389 34390 34395 34399 34403 34404 34406 34407 34409 34410 34411 34412 34413 34415 34416 34418
34419 34422 34426 34431 34432 34433 34434 34435 34436 34440 34441 34442 34443 34444 34449 34450
34453 34455 34456 34458 34459 34462 34464 34465 34470 34471 34476 34477 34480 34482 34485 34487
34488 34492 34495 34503 34504 34833 34839 34841 34842 34845 34851 34857 34861 34866 34868 34870
34871 34875 34879 34887 34896 34897 34898 34899 34900 34910 34912 34914 34920 34922 34924 34925
34937 34968 34970 34978 34979 34991 35157 35160 35169 35192 35195 35198 35199 35200 35201 35203
35204 35207 35214 35223 35224 35225 35249 35252 35253 35257 35258 35261 35331 35354 35357 35361
35366 35373 35376 35385 35386 35387 35399 35406 35407 35410 35411 35414 35415 35419 35420 35423
35481 35486 35513 35516 35521 35522 35525 35530 35531 35539 35540 35546 35547 35548 35549 35550
35551 35552 35554 35555 35556 35557 35558 35570 35573 35576 35577 35579 35581 35582 35585 35594
35602 35603 35606 35612 35808 35817 35840 35843 35845 35846 35847 35848 35849 35851 35852 35854
35862 35869 35871 35872 35873 35874 35875 35876 35877 35878 35880 35881 35882 35892 35894 35896
35900 35901 35902 35903 35917 35926 35927 35930 35969 35970 35996 36002 36004 36005 36008 36010
36012 36013 36014 36016 36023 36027 36029 36030 36031 36032 36035 36039 36040 36041 36044 36054
36055 36058 36059 36062 36063 36067 36068 36077 36082 36086 36092 36095 36291 36296 36303 36316
36318 36324 36326 36328 36329 36331 36332 36334 36335 36336 36337 36338 36340 36345 36351 36353
36354 36355 36356 36357 36358 36362 36363 36364 36365 36378 36379 36380 36382 36383 36387 36389
36391 36392 36397 36399 36400 36406 36409 36410 36419 36942 36944 36968 36971 36974 36977 36980
36983 36986 36989 36995 36996 36997 36998 37007 37019 37022 37025 37035 37037 37039 37040 37043
37104 37106 37144 37145 37148 37151 37159 37181 37187 37196 37199 37205 37266 37268 37275 37288
37298 37306 37307 37309 37310 37313 37317 37320 37321 37322 37329 37342 37343 37349 37360 37361
37363 37367 37427 37430 37454 37457 37460 37462 37463 37466 37469 37472 37474 37475 37477 37479
37481 37484 37487 37489 37490 37494 37495 37496 37497 37498 37499 37501 37502 37511 37521 37525
37526 37529 37533 37535 37543 37544 37550 37553 37587 37589 37590 37592 37622 37625 37628 37629
37630 37631 37635 37637 37641 37643 37646 37647 37649 37650 37652 37656 37658 37659 37660 37661
37662 37664 37666 37667 37683 37684 37685 37687 37691 37693 37694 37695 37696 37697 37706 37712
37715 37749 37752 37774 37776 37782 37784 37786 37788 37791 37792 37793 37794 37795 37796 37797
37801 37803 37805 37806 37809 37812 37813 37818 37819 37820 37821 37822 37823 37824 37828 37831
37846 37847 37849 37850 37855 37856 37857 37858 37859 37864 37867 37877 38885 38912 38916 38918
38920 38921 38930 38937 38939 38942 38950 38951 38962 38965 38969 38970 38971 38974 38975 38978
39078 39080 39082 39083 39089 39099 39101 39102 39111 39113 39124 39127 39132 39133 39134 39136
39140 39207 39219 39232 39235 39240 39242 39244 39245 39257 39261 39263 39264 39273 39274 39286
39294 39296 39298 39311 39374 39383 39390 39464 39470 39473 39531 39536 39537 39545 39548 39551
39552 39563 39569 39572 39578 39579 39581 39596 39598 39599 39602 39604 39605 39606 39608 39623
39626 39632 39633 39635 39637 39644 39653 39659 39660 39662 39677 39680 39686 39687 39689 39695
39696 39701 39702 39705 39707 39711 39732 39733 39734 39742 39756 39758 39760 39765 39766 39767
39784 39786 39787 39793 39795 39796 39803 39810 39813 39814 39817 39819 39820 39821 39824 39840
39841 39846 39847 39849 39850 40022 40031 40038 40049 40058 40061 40085 40086 40088 40091 40092
40112 40115 40130 40142 40145 40182 40187 40188 40191 40196 40197 40199 40214 40220 40228 40242
40266 40272 40273 40275 40281 40282 40290 40291 40301 40302 40304 40305 40306 40307 40308 40309
40318 40330 40332 40333 40336 40665 40667 40668 40674 40677 40686 40698 40700 40702 40703 40708
40709 40711 40712 40725 40727 40728 40729 40730 40731 40734 40737 40738 40740 40752 40753 40756
40762 40765 40773 40775 40780 40781 40783 40784 40786 40790 40827 40829 40830 40832 40839 40841
40848 40859 40865 40867 40868 40872 40874 40875 40876 40877 40883 40884 40885 40886 40897 40898
40899 40900 40901 40902 40903 40904 40913 40927 40928 40931 40937 40938 40940 40946 40948 40949
40952 40955 40958 40991 40992 40994 41003 41004 41006 41009 41010 41018 41019 41021 41027 41030
41036 41037 41038 41046 41047 41048 41060 41062 41063 41064 41072 41075 41090 41091 41093 41100
41102 41108 41111 41117 41118 41119 41120 41127 41129 41135 41138 41141 41144 41145 41153 41154
41156 41160 41163 41165 41166 41172 41181 41183 41190 41191 41194 41196 41197 41198 41199 41201
41203 41205 41207 41209 41210 41220 41221 41223 41224 41225 41227 41228 41235 41251 41253 41254
41259 41261 41262 41264 41268 41269 41270 41271 41272 41274 41275 41276 41277 41278 41279 41280
41281 41282 41284 41289 41290 41298 41299 41301 41302 41304 41305 41307 41308 41477 41478 41480
41487 41489 41496 41507 41514 41516 41519 41523 41524 41525 41531 41533 41534 41545 41546 41547
41549 41550 41551 41552 41555 41561 41571 41573 41579 41585 41587 41588 41597 41600 41603 41606
41637 41639 41640 41642 41643 41646 41649 41652 41654 41655 41658 41667 41668 41676 41677 41679
41681 41685 41687 41691 41694 41696 41706 41707 41708 41709 41710 41712 41721 41722 41733 41734
41739 41740 41745 41746 41747 41748 41750 41756 41758 41760 41761 41762 41763 41764 41766 41768
41770 41772 41775 41776 41784 41785 41787 41788 41790 41791 41793 41794 42123 42126 42128 42132
42135 42144 42148 42149 42150 42156 42165 42167 42168 42170 42172 42175 42177 42179 42180 42181
42192 42193 42194 42195 42196 42197 42198 42199 42202 42205 42219 42220 42223 42229 42230 42231
42232 42233 42236 42238 42239 42241 42251 42287 42297 42299 42323 42324 42325 42326 42332 42334
42339 42341 42342 42344 42348 42349 42351 42352 42368 42376 42377 42380 42393 42394 42395 42397
42401 42404 42407 42449 42450 42452 42455 42461 42464 42486 42490 42494 42495 42503 42509 42512
42514 42515 42531 42533 42539 42540 42542 42558 42563 42565 42568 42569 42573 42576 42578 42590
42596 42603 42609 42611 42612 42614 42615 42617 42618 42621 42639 42641 42646 42647 42648 42649
42650 42654 42655 42657 42658 42663 42665 42668 42669 42672 42673 42674 42676 42677 42690 42691
42693 42699 42700 42702 42703 42715 42717 42718 42719 42723 42724 42726 42727 42728 42729 42730
42731 42733 42735 42736 42737 42738 42739 42744 42754 42757 42763 42765 42766 42933 42935 42936
42938 42945 42954 42958 42965 42972 42973 42977 42979 42981 42987 42990 42992 42993 42995 42996
42998 42999 43000 43001 43019 43020 43022 43028 43040 43041 43043 43045 43046 43052 43054 43058
43064 43095 43097 43098 43100 43101 43103 43104 43107 43110 43112 43113 43116 43120 43126 43127
43128 43130 43134 43135 43136 43137 43138 43143 43144 43149 43152 43154 43155 43157 43158 43159
43161 43163 43174 43179 43182 43183 43188 43189 43201 43203 43204 43206 43207 43208 43211 43212
43213 43218 43219 43221 43224 43225 43228 43230 43252 43581 43583 43584 43590 43593 43602 43614
43616 43618 43619 43627 43631 43635 43641 43644 43645 43646 43647 43648 43658 43659 43672 43687
43688 43689 43690 43691 43692 43693 43699 43700 43702 43712 53001 53006 53015 53035 53044 53045
53053 53055 53056 53059 53062 53065 53066 53068 53069 53071 53074 53077 53163 53165 53167 53171
53172 53176 53180 53181 53182 53186 53190 53192 53193 53194 53196 53202 53205 53207 53214 53215
53216 53217 53219 53222 53223 53225 53227 53228 53231 53232 53233 53234 53235 53236 53237 53239
53240 53241 53242 53243 53273 53277 53278 53279 53287 53288 53297 53659 53668 53679 53682 53683
53688 53689 53690 53691 53693 53706 53707 53708 53712 53713 53714 53715 53716 53717 53718 53719
53720 53721 53722 53723 53728 53729 53760 53764 53770 53771 53780 54461 54464 54473 54477 54479
54481 54482 54485 54513 54515 54517 54521 54526 54527 54530 54531 54532 54533 54535 54536 54539
54621 54623 54625 54629 54630 54634 54638 54639 54641 54643 54647 54675 54688 54693 54694 54695
54698 54701 54785 54801 54802 54803 54805 54806 54809 54837 54838 54839 54841 54845 54846 54847
54850 54851 54854 54855 54856 54857 54859 54860 54863 54946 54949 54950 54955 54958 54959 54964
54967 54968 54976 54979 54985 54987 54988 54997 55002 55003 55004 55006 55008 55011 55012 55013
55015 55016 55017 55020 55021 55022 55024 55025 55056 55060 55064 55066 55067 55070 55076 55108
55109 55112 55117 55121 55125 55126 55127 55129 55133 55134 55136 55137 55140 55142 55146 55149
55150 55158 55160 55161 55163 55164 55167 55168 55169 55170 55171 55172 55173 55174 55175 55176
55177 55178 55179 55181 55182 55183 55184 55185 55186 55187 55215 55217 55218 55219 55221 55222
55229 55231 55235 55238 55279 55288 55291 55292 55299 55300 55303 55321 55324 55326 55327 55330
55332 55333 55334 55335 55336 55337 55339 55340 55341 55342 55344 55345 55346 55348 55349 55380
55381 55390 55400 56566 56574 56575 56578 56582 56584 56619 56620 56623 56628 56629 56630 56632
56633 56636 56637 56641 56642 56645 56897 56911 57039 57065 57072 57074 57075 57119 57126 57127
57128 57129 57147 57173 57175 57182 57195 57217 57219 57222 57223 57225 57226 57229 57230 57231
57234 57235 57236 57238 57239 57244 57246 57250 57253 57256 57258 57262 57269 57271 57272 57279
57280 57281 57283 57284 57289 57306 57307 57309 57310 57316 57319 57323 57325 57327 57333 57334
57335 57339 57343 57525 57539 57545 57551 57554 57555 57556 57560 57563 57570 57579 57580 57591
57593 57597 57599 57601 57607 57608 57609 57610 57611 57615 57617 57651 57652 57653 57662 57671
57687 57693 57709 57715 57718 57719 57724 57738 57741 57742 57751 57768 57769 57778 57787 57792
57795 57796 57799 57805 58185 58189 58198 58207 58225 58339 58341 58349 58361 58366 58369 58370
58381 58390 58399 58413 58417 58422 58423 58424 58426 58458 58459 58469 58471 58472 58489 58497
58511 58514 58515 58523 58526 58529 58530 58531 58532 58533 58534 58535 58536 58538 58540 58542
58543 58544 58552 58553 58554 58556 58557 58558 58559 58560 58561 58562 58567 58571 58580 58584
58585 58586 58587 58588 58589 58596 58598 58602 58604 58605 58607 58611 58613 58614 58616 58619
58623 58624 58629 58631 58632 58633 58634 58635 58639 58642 58643 58672 58690 58693 58694 58736
58739 58757 58983 58987 58989 58997 59003 59012 59013 59015 59021 59022 59024 59025 59028 59037
59039 59046 59047 59048 59049 59051 59055 59058 59066 59067 59068 59073 59074 59075 59105 59109
59111 59120 59129 59133 59145 59149 59151 59158 59161 59163 59164 59166 59167 59175 59176 59177
59178 59179 59181 59182 59184 59186 59187 59188 59190 59191 59192 59193 59194 59196 59199 59200
59202 59203 59204 59205 59208 59209 59210 59211 59212 59218 59220 59221 59226 59227 59229 59230
59231 59233 59235 59237 59238 59239 59241 59242 59244 59245 59247 59248 59253 59254 59256 59257
59259 59260 59262 59263 59265 59267 59268 59269 59271 59273 59277 59283 59285 59287 59288 59289
59291 59635 59637 59645 59647 59653 59656 59662 59665 59666 59673 59674 59677 59686 59695 59700
59701 59702 59707 59709 59710 59718 59720 59722 59765 59807 59809 59815 59818 59819 59828 59836
59838 59844 59845 59846 59848 59863 59871 59872 59873 59875 59880 59881 59882 59915 59917 59919
59920 59923 59926 59927 59929 59930 59947 59949 59955 59959 59970 59971 59972 59973 59976 59979
59980 59981 59983 59984 59990 59991 59997 59998 60001 60006 60007 60008 60010 60015 60016 60017
60019 60024 60025 60026 60028 60034 60035 60037 60040 60042 60043 60044 60051 60054 60055 60057
60060 60062 60063 60065 60069 60071 60074 60079 60085 60087 60088 60089 60090 60091 60092 60435
60441 60453 60455 60461 60462 60463 60467 60470 60479 60483 60484 60486 60487 60495 60497 60507
60508 60509 60513 60514 60515 60516 60517 60521 60523 60525 60526 60527 60529 60531 60533 60562
60567 60568 60569 60577 60578 60587 60591 60597 60603 60609 60616 60617 60619 60622 60624 60625
60628 60631 60632 60634 60646 60649 60651 60652 60654 60655 60656 60657 60659 60661 60669 60670
60678 60679 60685 60686 60687 60688 60693 60694 60697 60699 60700 60702 60703 60706 60708 60709
60715 60720 60721 60726 60727 60730 60733 60735 60736 60739 60748 61103 61105 61111 61114 61115
61120 61123 61131 61132 61140 61141 61142 61143 61144 61159 61165 61167 61168 61169 61211 61213
61219 61222 61223 61225 61401 61413 61434 61439 61444 61448 61458 61467 61468 61469 61488 61489
61492 61493 61496 61497 61501 61502 61505 61563 61575 61589 61596 61597 61600 61601 61604 61605
61609 61610 61617 61620 61629 61630 61631 61650 61652 61654 61655 61658 61664 61725 61729 61756
61763 61765 61766 61768 61771 61774 61783 61790 61791 61792 61793 61795 61798 61799 61801 61812
61817 61820 61821 61823 61825 61826 61837 61840 61843 61846 61847 61850 61887 61899 61913 61917
61919 61921 61925 61927 61928 61929 61930 61933 61934 61935 61936 61937 61944 61952 61953 61954
61955 61956 61957 61958 61959 61961 61962 61963 61964 61974 61975 61979 61982 61983 61984 61985
61988 61991 61992 61994 61998 62000 62008 62009 62012 62018 62237 62239 62241 62245 62248 62249
62253 62254 62257 62258 62266 62271 62272 62274 62275 62276 62279 62280 62281 62283 62284 62285
62287 62298 62299 62302 62303 62306 62308 62311 62312 62320 62326 62329 62330 62332 62339 62373
62377 62385 62406 62407 62411 62413 62414 62416 62419 62420 62422 62427 62433 62434 62436 62437
62438 62441 62442 62443 62445 62446 62447 62460 62461 62462 62469 62470 62473 62477 62483 62488
62492 62501 63212 63225 63226 63227 63230 63233 63240 63241 63242 63250 63251 63263 63265 63269
63279 63281 63283 63284 63287 63345 63349 63357 63371 63377 63382 63387 63388 63389 63392 63395
63402 63404 63411 63423 63424 63425 63428 63431 63432 63436 63440 63441 63442 63443 63446 63449
63511 63541 63549 63550 63551 63554 63557 63561 63562 63564 63565 63566 63573 63587 63590 63593
63599 63603 63604 63605 63607 63611 63673 63697 63698 63706 63707 63709 63714 63715 63716 63723
63724 63730 63733 63734 63739 63741 63742 63743 63745 63751 63765 63766 63769 63770 63777 63784
63787 63788 63797 63831 63843 63855 63857 63861 63863 63864 63865 63867 63869 63872 63873 63874
63875 63876 63879 63881 63882 63884 63885 63886 63891 63894 63896 63900 63901 63902 63903 63904
63905 63906 63909 63910 63911 63917 63923 63927 63928 63929 63931 63935 63936 63938 63940 63941
63950 63956 63959 63993 63997 64027 64029 64030 64038 64039 64040 64047 64048 64051 64053 64054
64056 64057 64063 64065 64066 64067 64069 64072 64073 64075 64089 64090 64091 64093 64094 64099
64100 64101 64102 64103 64111 64121 65155 65156 65161 65164 65165 65170 65173 65174 65181 65182
65194 65195 65206 65209 65210 65214 65215 65218 65219 65222 65289 65301 65323 65326 65327 65330
65332 65343 65344 65346 65355 65357 65367 65368 65369 65371 65377 65378 65380 65384 65390 65477
65485 65488 65489 65505 65506 65517 65518 65533 65538 65539 65542 65705 65713 65717 65731 65775
65791 65793 65813 65820 65821 65822 65825 65842 65843 65849 65851 65867 65870 65874 65876 65879
65890 65893 65895 65896 65897 65901 65903 65904 65919 65921 65922 65924 65930 65963 65965 65967
65973 65974 65977 65979 65983 65986 65994 65998 66000 66001 66002 66004 66005 66006 66010 66011
66013 66027 66028 66031 66037 66040 66044 66046 66054 66055 66058 66064 66071 66075 66081 66082
66085 66087 66091 66094 66261 66265 66273 66287 66293 66295 66301 66302 66303 66304 66305 66309
66310 66311 66321 66324 66327 66329 66330 66331 66333 66337 66338 66350 66356 66357 66359 66365
66366 66367 66372 66373 66376 66383 66386 66389 66392 66427 66429 66435 66441 66454 66463 66464
66466 66472 66481 66510 66511 66517 66519 66520 66526 66532 66535 66542 66544 66550 66553 66561
66571 66577 66937 66943 66955 66969 66970 66972 66974 66976 66982 66997 67009 67018 67024 67030
67075 67083 67109 67111 67116 67117 67118 67120 67125 67126 67129 67143 67145 67171 67172 67175
67176 67180 67181 67182 67183 67184 67190 67193 67233 67237 67249 67251 67261 67269 67271 67274
67278 67279 67280 67281 67282 67283 67284 67286 67288 67290 67291 67292 67302 67304 67306 67307
67308 67309 67310 67317 67319 67332 67334 67335 67337 67338 67340 67341 67344 67345 67346 67347
67349 67350 67352 67353 67354 67355 67356 67358 67359 67360 67361 67362 67363 67364 67371 67377
67379 67382 67383 67388 67391 67395 67399 67411 67431 67435 67440 67453 67465 67468 67469 67471
67476 67477 67494 67495 67498 67503 67512 67513 67515 67519 67522 67523 67526 67539 67546 67549
67719 67723 67731 67745 67749 67751 67752 67760 67761 67762 67763 67767 67768 67769 67770 67772
67773 67776 67779 67788 67791 67793 67794 67795 67796 67799 67815 67817 67823 67824 67825 67826
67827 67829 67830 67831 67832 67841 67847 67850 67881 67885 67887 67893 67897 67899 67905 67906
67907 67911 67912 67913 67921 67923 67924 67925 67927 67929 67931 67932 67934 67935 67936 67938
67940 67946 67948 67950 67951 67952 67953 67954 67956 67958 67959 67960 67965 67977 67978 67983
67984 67986 67989 67990 67992 67993 67994 67997 67998 68002 68004 68005 68007 68008 68010 68012
68016 68017 68019 68020 68028 68029 68032 68035 68037 68038 68367 68371 68379 68395 68401 68403
68412 68414 68421 68422 68437 68439 68440 68441 68443 68449 68464 68467 68473 68476 68477 68478
68479 68482 68485 68495 68529 68533 68541 68555 68557 68559 68565 68566 68567 68569 68571 68574
68575 68576 68578 68583 68584 68586 68587 68590 68592 68593 68594 68595 68596 68597 68598 68611
68620 68621 68624 68637 68638 68641 68644 68647 68648 68650 68651 68657 68691 68695 68697 68709
68718 68719 68727 68728 68729 68731 68734 68736 68737 68738 68746 68749 68751 68755 68756 68757
68758 68759 68772 68781 68783 68786 68799 68800 68802 68803 68805 68806 68807 68808 68809 68810
68811 68812 68813 68817 68819 68820 68821 68822 68826 68830 68832 68834 68835 68837 68838 68840
68846 68853 68857 68859 68880 68881 68889 68891 68893 68899 68902 68907 68908 68914 68916 68918
68920 68921 68935 68938 68943 68944 68947 68961 68962 68970 68971 68972 68974 68980 68983 68988
68989 68995 68997 69001 69007 69010 69177 69189 69201 69202 69203 69207 69209 69210 69211 69215
69217 69219 69220 69221 69223 69225 69227 69230 69231 69234 69235 69237 69238 69240 69242 69243
69244 69245 69246 69255 69257 69263 69264 69266 69272 69282 69283 69284 69286 69288 69289 69290
69293 69296 69298 69302 69308 69339 69345 69351 69355 69357 69364 69370 69372 69373 69379 69380
69382 69388 69393 69394 69399 69400 69402 69403 69405 69407 69415 69418 69424 69426 69427 69432
69433 69444 69445 69447 69448 69450 69451 69454 69456 69457 69459 69461 69462 69463 69468 69469
69474 69475 69477 69478 69483 69494 69496 69825 69829 69837 69851 69853 69855 69859 69861 69862
69863 69870 69871 69879 69880 69883 69886 69888 69889 69890 69891 69892 69904 69907 69912 69913
69916 69934 69935 69937 69940 69943 69944 69946 132869 132878 132885 132886 132887 132889 132893 132894
132897 132900 132901 132902 132906 132909 132910 132911 132918 132919 132920 132921 132922 132923 132924 132927
132928 132929 132930 132933 132935 132939 132940 132941 132942 132943 132944 132945 132946 132947 132975 132978
132980 132981 132982 132985 132988 132992 132995 132998 133001 133034 133047 133048 133049 133051 133052 133055
133056 133057 133061 133068 133069 133080 133081 133082 133083 133084 133085 133086 133087 133088 133089 133090
133091 133092 133093 133094 133095 133096 133097 133098 133099 133100 133101 133102 133103 133104 133105 133106
133107 133108 133109 133142 133143 133144 133153 133163 133209 133211 133213 133217 133224 133225 133234 133235
133243 133245 133246 133248 133249 133251 133252 133254 133256 133259 133262 133263 133264 133265 133266 133267
133268 133269 133270 133271 133302 133310 133313 133316 133358 133383 133385 133386 133395 133461 133464 133466
133467 133471 133474 133477 133481 133484 133487 133678 133679 133682 133687 133688 133695 133696 133699 133700
133703 133736 133738 133746 133752 133785 133790 133795 133796 133799 133839 133840 133841 133848 133849 133850
133857 133858 133859 133866 133869 133872 133873 133874 133878 133881 133890 133893 133894 133895 133899 133900
133901 133902 133903 133904 133905 133907 133911 133912 133913 133917 133919 133947 133948 133950 133952 133953
133958 133960 133963 133967 133970 133973 134327 134330 134334 134336 134338 134342 134344 134345 134348 134352
134355 134357 134364 134367 134368 134384 134386 134390 134394 134811 134812 134816 134820 134821 134822 134829
134831 134833 134838 134841 134844 134850 134853 134854 134862 134865 134866 134867 134868 134872 134873 134874
134875 134876 134877 134881 134883 134884 134885 134886 134890 134891 134920 134926 135626 135629 135632 135638
135640 135641 135643 135647 135655 135663 135664 135673 135682 135697 135700 135701 135736 135745 135746 135798
135799 135804 135806 135807 135808 135859 135860 135878 135879 135881 135885 135888 135907 135908 135916 135957
135960 135966 135968 135969 135987 135994 135997 136024 136035 136036 136038 136041 136042 136047 136050 136051
136277 136280 136287 136288 136289 136302 136311 136334 136342 136343 136388 136397 136431 136438 136440 136441
136443 136444 136446 136448 136449 136450 136451 136452 136455 136470 136473 136495 136496 136504 136505 136524
136527 136533 136536 136549 136558 136559 136917 136921 136926 136927 136928 136935 136936 136937 136947 136956
136959 136981 136982 136990 137026 137035 137036 137084 137087 137096 137098 137099 137101 137102 137105 137113
137114 137122 137130 137131 137132 137146 137150 137154 137155 137156 137157 137158 137159 137193 137198 137203
137204 137207 137213 137246 137247 137248 137256 137258 137259 137261 137262 137263 137264 137265 137267 137274
137275 137276 137286 137288 137290 137292 137293 137294 137298 137301 137302 137303 137312 137316 137317 137318
137319 137320 137321 137322 137328 137330 137334 137337 137339 137342 137343 137345 137346 137348 137355 137360
137364 137366 137369 137374 137375 137406 137409 137410 137415 137416 137421 137422 137424 137425 137426 137427
137428 137429 137430 137431 137435 137436 137437 137443 137445 137446 137451 137455 137456 137461 137462 137464
137465 137470 137472 137473 137478 137480 137483 137484 137485 137489 137490 137491 137496 137497 137499 137500
137502 137503 137505 137506 137508 137511 137517 137518 137522 137526 137527 137530 137531 137537 137745 137747
137754 137760 137769 137778 137781 137782 137787 137788 137790 137792 137799 137800 137801 137805 137807 137835
137842 137855 137899 137908 137909 138375 138380 138384 138385 138393 138394 138395 138398 138405 138408 138409
138414 138426 138429 138438 138439 138441 138442 138447 138449 138450 138454 138489 138541 138542 138545 138547
138548 138550 138554 138563 138565 138567 138569 138576 138577 138578 138579 138580 138589 138595 138598 138604
138605 138607 138609 138613 138616 138617 138651 138652 138661 138662 138702 138704 138705 138706 138708 138711
138712 138714 138716 138722 138723 138725 138726 138729 138731 138732 138733 138738 138739 138741 138745 138747
138750 138752 138758 138760 138761 138764 138765 138766 138768 138769 138772 138774 138775 138776 138777 138779
138780 138782 138783 138785 138786 138787 138789 138791 138792 138795 138797 138801 138803 138804 138806 138813
138822 138824 138864 138866 138867 138870 138871 138873 138874 138876 138878 138882 138883 138889 138891 138895
138900 138901 138903 138904 138910 138913 138918 138919 138922 138927 138928 138929 138931 138936 138937 138940
138942 138945 138946 138951 138952 138954 138955 138957 138958 138963 138966 138986 138994 139185 139186 139194
139195 139196 139205 139212 139213 139214 139215 139217 139218 139227 139236 139239 139240 139241 139246 139247
139249 139250 139258 139259 139261 139833 139842 139843 139844 139851 139852 139867 139872 139875 139876 139887
139888 139892 139897 139898 139900 139906 140005 140006 140014 140017 140027 140029 140037 140038 140046 140047
140048 140059 140064 140068 140069 140070 140071 140074 140075 140166 140168 140175 140177 140179 140180 140189
140190 140199 140200 140208 140209 140210 140222 140225 140229 140231 140233 140234 140237 140341 140370 140371
140372 140504 140652 140658 140661 140662 140663 140667 140676 140685 140688 140689 140690 140691 140694 140697
140706 140708 140715 140716 140717 140718 140721 140730 140741 140816 140820 140823 140824 140833 140847 140850
140851 140853 140856 140870 140874 140877 140878 140880 140897 140905 140976 140977 140978 140979 140980 140984
140986 140989 140990 140995 141013 141014 141015 141016 141017 141019 141020 141031 141034 141035 141037 141039
141040 141042 141043 141044 141046 141047 141052 141057 141058 141059 141060 141061 141062 141064 141069 141070
141071 141129 141134 141138 141139 141140 141142 141146 141148 141149 141150 141155 141156 141174 141176 141177
141179 141180 141182 141188 141193 141194 141195 141196 141198 141200 141201 141202 141203 141204 141205 141207
141209 141210 141212 141213 141215 141220 141221 141223 141224 141229 141231 141300 141303 141310 141319 141336
141337 141341 141354 141355 141361 141363 141364 141366 141367 141370 141381 141944 141947 141956 141957 141958
141959 141962 141965 141972 141973 141990 141991 141992 141993 141999 142000 142011 142015 142017 142018 142019
142119 142120 142121 142134 142152 142153 142154 142155 142157 142158 142162 142163 142173 142174 142175 142176
142180 142181 142281 142314 142315 142316 142430 142436 142438 142440 142443 142444 142445 142446 142447 142448
142451 142470 142471 142472 142477 142478 142479 142480 142482 142484 142486 142487 142497 142498 142500 142501
142502 142504 142505 142506 142508 142509 142511 142513 142516 142517 142519 142524 142525 142527 142528 142587
142589 142593 142596 142598 142599 142605 142607 142611 142613 142632 142634 142638 142640 142641 142642 142643
142644 142647 142659 142660 142661 142662 142663 142667 142668 142669 142670 142671 142674 142677 142679 142680
142686 142688 142689 142796 142804 142807 142821 142822 142824 142825 142833 142842 143888 143892 143893 143896
143900 143902 143905 143906 143937 143938 143941 143944 143947 143949 143950 143953 143957 144045 144047 144054
144055 144056 144099 144100 144101 144102 144108 144109 144110 144112 144124 144216 144217 144218 144226 144261
144262 144271 144272 144274 144276 144381 144384 144386 144390 144391 144393 144395 144445 144448 144449 144454
144457 144458 144460 144461 144462 144466 144467 144470 144471 144474 144475 144476 144544 144552 144553 144554
144555 144557 144606 144608 144609 144611 144618 144619 144620 144621 144622 144623 144624 144626 144627 144628
144629 144630 144632 144633 144634 144635 144636 144637 144638 144705 144708 144714 144715 144763 144768 144769
144772 144783 144788 144791 144795 144796 144797 144799 144800 144870 144875 144920 144928 144940 144943 144944
144952 144953 144959 144960 144961 145017 145028 145035 145037 145041 145082 145089 145091 145095 145098 145099
145100 145104 145106 145109 145114 145115 145116 145118 145190 145194 145198 145200 145248 145252 145265 145279
145351 145362 145406 145414 145415 145423 145431 145432 145433 145438 145439 145444 145448 145503 145508 145513
145514 145521 145522 145523 145524 145525 145526 145568 145575 145577 145578 145584 145586 145590 145593 145594
145595 145599 145600 145601 145604 145605 145608 145609 145610 145675 145676 145677 145684 145687 145737 145738
145746 145755 145756 145757 145762 145763 145764 145844 145848 145850 145888 145903 145904 145906 145914 145916
145919 145924 145925 145932 145934 145994 145995 146001 146004 146006 146010 146011 146012 146013 146014 146015
146064 146066 146067 146069 146072 146076 146077 146079 146081 146085 146087 146088 146090 146094 146095 146096
146154 146156 146157 146163 146164 146166 146170 146172 146173 146174 146175 146177 146208 146211 146212 146226
146227 146229 146238 146239 146247 146248 146249 146250 146256 146258 146330 146332 146333 146337 146386 146394
146400 146401 146402 146411 146414 146418 146419 146475 146484 146486 146490 146492 146493 146494 146495 146499
146501 146547 146549 146555 146562 146563 146574 146580 146581 146582 146637 146652 146655 146657 146661 146710
146716 146720 146724 146736 146742 146744 146810 146818 146820 146858 146872 146895 146899 146961 146964 146972
146979 146980 146981 147017 147033 147035 147036 147048 147049 147062 147066 147068 147123 147132 147133 147144
147196 147198 147199 147210 147224 147288 147297 147298 147300 147302 147303 147306 147372 147373 147381 147382
147383 147391 147392 147450 147452 147453 147459 147460 147462 147466 147468 147469 147470 147471 147473 147534
147535 147543 147545 147552 147612 147614 147615 147621 147622 147624 147626 147630 147631 147633 147697 147707
147714 147715 147771 147778 147780 147781 147782 147786 147788 147789 147790 147791 147792 147858 147859 147860
147876 147877 147878 147933 147934 147939 147942 147943 147948 147951 147952 147953 147955 147957 148020 148022
148038 148040 148095 148096 148101 148104 148105 148106 148114 148184 148200 148260 148266 148267 148269 148276
148363 148419 148421 148422 148428 148429 148431 148432 148436 148437 148439 148440 148581 148590 148591 148592
148593 148594 148599 148600 148602 153128 153130 153134 153136 153137 153294 153296 153299 153300 153301 153302
153303 153304 153305 153780 153783 153785 153936 153942 153946 153948 154098 154100 154106 154107 154108 154112
154251 154262 154266 154269 154272 154275 154276 154422 154428 154745 154748 154754 154755 154757 154763 154910
154914 154916 154917 154925 155241 155243 155727 155729 155891 155895 211599 211601 211607 211608 211609 211612
211617 211619 211621 211622 211625 211626 211629 211630 211638 211641 211642 211653 211654 211655 211657 211658
211660 211662 211663 211664 211665 211666 211667 211670 212112 212113 212114 212115 212118 212120 212124 212125
212126 212127 212136 212137 212138 212139 212140 212141 212150 212152 212159 212165 212247 212248 212255 212256
212258 212261 212266 212274 212275 212276 212277 212282 212287 212288 212289 212299 212300 212301 212302 212303
212304 212305 212306 212307 212309 212310 212311 212313 212316 212319 212320 212321 212322 212323 212325 212327
212355 212356 212357 212363 212365 212366 212375 213570 213573 213574 213575 213576 213582 213585 213594 213597
213598 213599 213600 213601 213603 213605 213607 213608 213610 213613 213617 213623 214364 214367 214372 214384
214388 214396 214420 214421 214423 214430 214526 214529 214530 214531 214536 214537 214545 214546 214554 214555
214558 214563 214564 214572 214574 214577 214582 214583 214586 214592 214599 214602 214604 214608 214610 214611
214613 214620 215003 215012 215020 215028 215031 215034 215036 215040 215052 215055 215057 215065 215066 215075
215163 215172 215173 215175 215178 215181 215202 215205 215217 215218 215227 215228 215237 215244 215250 215256
215259 215268 215659 215660 215669 215679 215680 215684 215688 215691 215700 215713 215714 215825 215830 215834
215839 215842 215851 215853 215854 215866 215868 215870 215873 215878 215879 215881 215882 215975 215979 215981
215987 215988 215994 215995 215996 215997 215998 215999 216000 216001 216002 216003 216004 216006 216008 216015
216016 216018 216020 216021 216022 216023 216024 216025 216026 216027 216030 216031 216032 216033 216035 216041
216053 216054 216056 216058 216060 216062 216066 216069 216071 216078 216080 216136 216138 216139 216147 216148
216151 216154 216156 216157 216158 216160 216163 216165 216166 216171 216172 216174 216177 216178 216187 216192
216193 216194 216205 216216 216223 216228 216231 216232 216240 216241 216461 216478 216479 216486 216488 216489
216494 216499 216501 216510 216513 216514 216515 216516 216519 216520 216521 216524 216526 216533 216536 216539
216621 216622 216624 216625 216627 216629 216630 216631 216636 216639 216640 216642 216643 216645 216648 216649
216650 216651 216652 216656 216657 216658 216660 216663 216664 216666 216668 216672 216675 216676 216677 216681
216683 216685 216695 216702 216703 216704 216705 216706 216708 216717 216718 216726 216727 217270 217279 217280
217283 217299 217300 217301 217308 217309 217310 217311 217312 217326 217327 217330 217336 217337 217339 217340
217346 217434 217435 217440 217442 217443 217444 217445 217446 217447 217461 217462 217463 217468 217470 217471
217472 217479 217488 217489 217496 217498 217501 217508 217515 217519 217524 217526 217527 217529 217536 217602
217603 217605 217606 217607 217609 217617 217623 217624 217628 217632 217633 217634 217635 217636 217640 217644
217650 217651 217660 217661 217663 217675 217677 217678 217686 217687 217689 217690 217699 217918 217919 217927
217928 217931 217944 217947 217949 217950 217959 217968 217971 217972 217973 217977 217979 217981 217982 217985
217987 217991 218079 218083 218088 218089 218090 218091 218092 218094 218097 218104 218107 218110 218115 218116
218118 218121 218134 218139 218143 218144 218149 218160 218161 218163 218164 218166 218172 218184 218185 218731
218737 218740 218741 218746 218749 218750 218762 218768 218769 218770 218779 218785 218791 218794 218795 218797
218803 218839 218843 218845 218848 218849 218851 218889 218897 218898 218899 218900 218903 218912 218922 218930
218931 218932 218940 218944 218946 218952 218953 218954 218956 218957 218960 218963 218965 219000 219001 219064
219090 219091 219104 219214 219217 219223 219224 219226 219227 219228 219229 219232 219235 219238 219251 219254
219255 219256 219257 219258 219260 219262 219265 219268 219276 219278 219280 219281 219282 219283 219284 219285
219287 219289 219290 219295 219303 219304 219307 219309 219310 219311 219312 219318 219319 219320 219330 219331
219332 219333 219334 219335 219337 219343 219344 219375 219376 219377 219381 219383 219384 219385 219386 219389
219390 219391 219393 219394 219395 219396 219397 219398 219399 219400 219401 219408 219410 219413 219416 219417
219418 219419 219420 219422 219423 219426 219427 219429 219438 219439 219440 219441 219443 219444 219445 219446
219447 219448 219449 219450 219452 219453 219454 219455 219456 219462 219466 219467 219468 219472 219473 219474
219475 219480 219481 219482 219483 219485 219486 219489 219491 219492 219495 219497 219501 219503 219505 219506
219507 219509 219546 219547 219556 219559 219565 219573 219574 219579 219580 219582 219600 219601 219602 219606
219610 219613 219627 219628 219637 219703 219721 219864 219870 219871 219872 219873 219875 219886 219888 219891
219893 219897 219898 219899 219900 219905 219906 219909 219912 219920 219924 219925 219926 219930 219933 219935
219942 219945 219949 219952 219956 219963 219964 219965 219972 219984 219988 219991 219992 220032 220033 220035
220037 220039 220043 220047 220050 220054 220059 220060 220062 220063 220064 220065 220066 220070 220071 220074
220086 220087 220088 220089 220090 220096 220112 220114 220116 220135 220139 220141 220143 220144 220145 220151
220153 220155 220672 220682 220685 220690 220691 220694 220700 220706 220714 220722 220723 220724 220725 220727
220729 220732 220733 220735 220743 220745 220747 220750 220751 220779 220780 220781 220789 220790 220796 220799
220833 220834 220835 220841 220842 220846 220851 220852 220853 220862 220866 220868 220875 220884 220885 220886
220887 220888 220889 220890 220895 220896 220900 220905 220906 220907 220911 220941 220942 220954 220961 221005
221014 221015 221022 221023 221025 221026 221030 221037 221038 221046 221047 221048 221049 221051 221055 221067
221068 221069 221071 221103 221104 221105 221114 221123 221160 221161 221166 221167 221168 221169 221170 221171
221178 221179 221180 221185 221187 221188 221189 221192 221194 221197 221198 221206 221207 221209 221211 221212
221214 221215 221222 221230 221232 221233 221234 221236 221241 221243 221248 221249 221251 221252 221253 221259
221261 221266 221269 221275 221278 221279 221281 221284 221287 221319 221320 221321 221322 221325 221327 221328
221329 221330 221331 221333 221337 221339 221340 221343 221345 221346 221347 221349 221350 221351 221354 221355
221358 221360 221364 221366 221367 221369 221370 221373 221374 221375 221376 221377 221391 221392 221393 221394
221395 221400 221401 221402 221403 221406 221409 221412 221414 221418 221421 221423 221427 221428 221431 221433
221436 221437 221438 221439 221446 221447 221449 221453 221511 221512 221514 221529 221530 221554 221557 221565
221566 221574 221580 221583 221592 221593 221599 222619 222625 222628 222629 222635 222637 222643 222645 222646
222650 222654 222655 222656 222658 222670 222673 222678 222679 222681 222682 222683 222685 222724 222727 222731
222733 222734 222736 222737 222739 222743 222777 222785 222786 222787 222788 222804 222807 222808 222810 222816
222817 222818 222819 222832 222833 222835 222840 222841 222842 222886 222889 222895 222899 222908 222968 222978
222979 222980 223105 223111 223113 223114 223115 223116 223117 223122 223123 223126 223132 223136 223138 223140
223141 223142 223143 223144 223148 223150 223169 223171 223172 223178 223186 223189 223194 223195 223196 223197
223198 223207 223266 223267 223272 223276 223277 223279 223284 223285 223286 223288 223291 223299 223305 223306
223312 223314 223315 223331 223332 223334 223338 223340 223347 223353 223354 223355 223356 223357 223358 223359
223360 223361 223362 223364 223365 223366 223368 223369 223370 223374 223380 223382 223383 223384 223385 223386
223388 223394 223428 223429 223437 223439 223441 223446 223447 223450 223461 223462 223464 223466 223468 223474
223477 223491 223492 223494 223495 223501 223510 223513 223515 223516 223518 223519 223522 223528 223531 223537
223542 223543 223545 223547 223549 223555 223558 223588 223596 223597 223598 223600 223603 223606 223612 223615
223623 223625 223626 223627 223629 223630 223636 223652 223657 223661 223669 223672 223675 223681 223682 223683
223684 223685 223692 223749 223751 223755 223757 223759 223760 223761 223765 223767 223768 223769 223773 223774
223775 223776 223785 223786 223787 223788 223791 223792 223794 223797 223800 223801 223814 223820 223821 223823
223827 223829 223831 223835 223836 223839 223840 223841 223842 223845 223846 223848 223849 223850 223852 223854
223855 223856 223857 223859 223863 223865 223867 223869 223872 223874 223875 223877 223881 223883 223912 223920
223921 223922 223926 223932 223948 223949 223960 223974 223975 223981 223983 223984 223990 223992 223993 223998
224002 224003 224005 224010 224013 224014 224017 224019 224031 224038 224041 224077 224083 224085 224087 224089
224095 224096 224110 224114 224122 224137 224141 224166 224168 224170 224272 224274 224286 224298 224300 224301
224303 224307 224312 224320 224325 224326 224328 224331 224332 224346 224352 224354 224355 224358 224398 224400
224401 224406 224407 224409 224410 224411 224417 224419 224421 224432 224433 224434 224436 224437 224444 224446
224448 224460 224461 224463 224464 224486 224488 224490 224491 224494 224500 224513 224514 224515 224517 224518
224521 224525 224527 224529 224721 224724 224725 224729 224733 224735 224736 224742 224743 224744 224745 224746
224747 224748 224750 224752 224753 224754 224756 224760 224766 224768 224770 224771 224772 224773 224774 224780
224781 224783 224798 224801 224802 224804 224805 224806 224807 224808 224810 224814 224817 224818 224819 224826
224828 224886 224887 224895 224896 224898 224899 224902 224904 224905 224906 224911 224913 224914 224915 224925
224931 224932 224933 224935 224940 224941 224959 224962 224964 224965 224967 224968 224969 224970 224973 224976
224977 224978 224979 224980 224981 224982 224983 224985 224986 224987 224988 224989 224992 225002 225003 225004
225007 225010 225013 225016 225207 225208 225209 225213 225215 225216 225220 225225 225226 225227 225231 225234
225235 225236 225237 225242 225243 225247 225254 225255 225258 225263 225267 225269 225281 225288 225289 225290
225291 225292 225294 225295 225296 225300 225301 225303 225305 225312 225369 225370 225371 225375 225377 225378
225379 225384 225385 225387 225388 225389 225391 225393 225395 225396 225397 225398 225399 225400 225418 225420
225423 225424 225429 225441 225442 225447 225448 225450 225451 225452 225453 225454 225455 225456 225458 225459
225460 225462 225465 225468 225469 225470 225471 225472 225474 225476 225477 225478 225479 225480 225481 225486
225487 225493 225495 225496 225499 225502 225696 225702 225704 225712 225713 225714 225715 225716 225720 225722
225723 225724 225726 225728 225738 225740 225741 225742 225744 225746 225747 225749 225750 225752 225767 225774
225775 225776 225777 225788 225789 225798 225800 225856 225858 225864 225867 225883 225885 225886 225903 225904
225909 225910 225912 225913 225928 225931 225937 225939 225948 225949 225954 225957 225963 225964 225967 225973
225982 226344 226345 226353 226354 226355 226356 226357 226361 226362 226363 226365 226366 226371 226372 226376
226377 226378 226380 226381 226382 226384 226388 226392 226398 226399 226408 226423 226425 226426 226434 226435
226436 226437 226438 226447 226828 226842 226843 226846 226852 226857 226858 226863 226864 226869 226881 226882
226891 226908 226911 226912 226914 226915 226923 226932 227367 227371 227377 227380 686759 686764 686773 686776
686784 686788 686797 686809 686813 686815 686918 686921 686922 686923 686928 686929 686937 686938 686946 686955
686962 686964 686966 686974 686975 686984 686989 686991 687000 687001 687002 687003 687005 687014 687075 687078
687084 687102 687108 687114 687127 687136 687137 687139 687154 687162 687163 687164 687166 687404 687412 687413
687420 687421 687423 687426 687435 687444 687445 687447 687451 687453 687457 687458 687467 687555 687562 687573
687577 687591 687594 687609 687610 687619 687620 688080 688093 688205 688208 688222 688230 688242 688254 688258
688260 688261 688262 688270 688273 688280 688367 688370 688371 688372 688373 688383 688386 688387 688392 688395
688410 688419 688422 688423 688424 688425 688427 688429 688445 688446 688450 688452 688458 688461 688470 688472
688533 688584 688585 688586 688853 688871 688884 688902 688906 688907 688911 688915 688925 689021 689035 689039
689067 689068 689069 689073 689094 689095 689096 689097 689100 689550 690329 690363 695561 695578 695588 695723
695724 695746 695747 695877 695887 695912 696206 696213 696221 696223 696233 696372 697655 697682 697821 697844
715123 715124 715127 715130 715134 715136 715137 715139 715146 715147 715157 715165 715166 715169 715284 715291
715292 715299 715304 715308 715310 715311 715318 715319 715321 715327 715337 715338 715345 715352 715353 715354
715362 715363 715364 715774 715777 715783 715795 715801 715802 715807 715810 715814 715820 716580 716585 716588
716606 716607 716614 716615 716617 716623 716627 716633 716746 716752 716753 716754 716755 716757 716759 716776
716779 716780 716782 716785 716786 716792 716800 716803 716809 716813 716821 717229 717230 717232 717233 717235
717240 717242 717243 717244 717252 717253 717259 717265 717269 717271 717377 717386 717422 717424 717431 717432
717433 717438 717439 717485 717487 717542 717643 717709 717815 718028 718034 718036 718049 718053 718055 718058
718062 718073 718076 718080 718082 718085 718088 718089 718090 718091 718100 718103 718109 718112 718115 718116
718117 718118 718127 718133 718136 718139 718140 718142 718143 718144 718145 718195 718198 718210 718216 718219
718225 718237 718240 718246 718251 718261 718264 718265 718269 718270 718271 718292 718294 718297 718298 718302
718511 718514 718535 718538 718544 718547 718556 718562 718563 718564 718583 718597 718598 718599 718600 718601
718618 718620 718624 718627 718628 718673 718675 718681 718696 718698 718699 718705 718707 718708 718717 718723
718725 718726 718727 718729 718732 718734 718735 718744 718750 718752 718753 718754 718756 718759 718762 718771
718777 718779 718780 718781 718782 718783 718789 719330 719342 719359 719369 719378 719381 719384 719385 719386
719387 719418 719423 719431 719432 719441 719486 719492 719504 719520 719531 719543 719546 719547 719548 719585
719594 719597 719600 719653 719658 719665 719682 719683 719685 719693 719701 719704 719705 719706 719707 719709
719711 719746 719747 719762 719807 719816 719824 719840 719842 719843 719851 719852 719854 719860 719866 719869
719870 719872 719885 719893 719894 719895 719896 719897 719914 719920 719922 719923 719926 719969 719982 719984
719987 720002 720003 720005 720009 720017 720023 720025 720028 720029 720030 720031 720033 720035 720036 720041
720044 720047 720050 720055 720056 720057 720058 720059 720062 720063 720071 720082 720084 720085 720087 720140
720148 720163 720165 720166 720175 720176 720178 720183 720184 720188 720190 720192 720193 720194 720196 720202
720203 720208 720210 720211 720215 720219 720221 720223 720229 720232 720235 720237 720238 720242 720244 720248
720250 721265 721282 721291 721292 721309 721315 721317 721318 721319 721321 721327 721363 721365 721372 721373
721430 721440 721445 721452 721454 721471 721478 721479 721480 721482 721484 721490 721492 721525 721526 721534
721537 721538 721633 721639 721641 721643 721645 721651 721751 721753 721754 721759 721778 721780 721786 721789
721805 721807 721808 721814 721832 721834 721835 721843 722401 722402 722410 722420 722423 722427 722428 722429
722432 722435 722436 722437 722438 722456 722459 722465 722474 722477 722483 722485 722490 722491 722492 722501
722508 722510 722514 722516 722517 722518 722519 722563 722564 722572 722581 722589 722591 722593 722594 722595
722596 722616 722617 722626 722647 722648 722650 722662 722671 722676 722677 722679 722680 722885 722893 722894
722908 722909 722913 722915 722919 722920 722939 722946 722948 722962 722963 722969 722973 722984 722991 722993
722994 722996 723002 723047 723055 723064 723070 723072 723074 723076 723079 723081 723082 723083 723100 723109
723118 723125 723126 723127 723128 723133 723136 723145 723153 723155 723156 723157 723162 723163 723371 723374
723379 723380 723389 723392 723407 723434 723437 723446 723455 723463 723464 723535 723541 723542 723550 723553
723565 723567 723568 723569 723571 723580 723594 723595 723597 723598 723611 723622 723623 723634 723642 723643
723646 723649 723651 723652 723860 723866 723868 723875 723877 723878 723881 723885 723887 723890 723893 723894
723895 723917 723932 723941 723948 723949 724019 724021 724027 724034 724040 724048 724051 724052 724053 724054
724056 724059 724066 724083 724084 724086 724100 724102 724105 724107 724108 724110 724112 724113 724119 724120
724121 724129 724132 724135 724137 724138 724343 724345 724351 724352 724364 724376 724377 724378 724380 724383
724388 724403 724406 724410 724418 724424 724426 724434 724436 724508 724514 724522 724528 724530 724535 724537
724539 724540 724541 724543 724566 724567 724576 724577 724582 724584 724585 724589 724593 724595 724597 724603
724606 724609 724611 724616 724618 724622 724624 724993 724994 724999 725008 725011 725016 725020 725038 725044
725047 725062 725071 725072 725074 725479 725480 725486 725488 725494 725500 725502 725505 725507 725513 725515
725517 725524 725527 725533 725548 725556 725557 725561 725569 725963 725965 725971 725980 725981 725983 725986
725988 725990 725992 725995 725997 725998 726013 726034 726042 726044 726046 740094 740568 740577 741057 741066
741206 741209 741212 741215 741221 741224 741227 741228 741229 741239 741248 741251 741257 741265 741266 741274
741275 741282 741283 741284 741531 741534 741535 741536 741543 741548 741552 741553 741556 741561 741562 741563
741571 741581 741584 741585 741588 741589 741597 741598 741606 741607 741608 741698 741704 741706 741707 741710
741712 741713 741714 741715 741719 741722 741728 741731 741737 741740 741749 741752 741757 741758 741769 741858
741859 741860 741872 741873 741876 741877 742014 742015 742017 742020 742021 742022 742024 742030 742032 742035
742038 742042 742044 742046 742058 742061 742064 742069 742071 742074 742080 742081 742085 742092 742093 742512
742515 742664 742668 742670 742676 742678 742679 742682 742684 742685 742686 742687 742695 742696 742700 742705
742706 742709 742715 742721 742724 742729 742730 742741 742826 742829 742839 742841 742844 742848 742986 742988
742989 742991 742992 742994 742995 742996 742998 743000 743001 743003 743004 743006 743010 743014 743019 743021
743029 743030 743036 743041 743043 743046 743052 743053 743057 743064 743065 743153 743158 743160 743162 743164
743169 743170 743171 743178 743188 743189 743195 743198 743202 743203 743207 743214 743215 743216 743219 743313
743315 743322 743324 743786 743793 743820 743831 743837 743840 743846 743847 743849 743864 743867 743873 743874
743876 743943 743952 743954 743979 743980 744002 744006 744007 744008 744010 744024 744026 744027 744028 744029
744055 744056 744110 744116 744117 744136 744140 744145 744152 744155 744156 744161 744162 744164 744167 744170
744172 744173 744182 744185 744188 744189 744190 744191 744192 744194 744197 744198 744199 744200 744217 744218
744219 744224 744225 744226 744368 744429 744440 744441 744460 744468 744469 744484 744485 744486 744488 744489
744491 744492 744493 744495 744497 744504 744505 744507 744509 744513 744514 744515 744516 744518 744523 744524
744531 744533 744536 744540 744541 744542 744543 744545 744547 744549 744596 744600 744602 744647 744654 744669
744671 744696 744701 744702 744703 744758 744782 744788 744810 744812 744816 744819 744827 744836 744871 744873
744915 744918 744924 744960 744966 744970 744971 744973 744977 744978 744979 744980 744981 744982 744987 744993
744995 744996 744997 744998 744999 745004 745006 745007 745020 745021 745022 745025 745026 745027 745028 745088
745089 745100 745142 745145 745169 745172 745244 745250 745251 745259 745262 745278 745289 745298 745304 745314
745316 745325 745331 745332 745401 745404 745422 745448 745466 745468 745482 745491 745493 745513 745574 745575
745598 745603 745613 745622 745625 745628 745629 745630 745640 745649 745652 745655 745656 745667 745676 745679
745683 745684 745736 745737 745748 745760 745764 745774 745775 745787 745788 745790 745791 745792 745793 745805
745809 745811 745814 745818 745819 745820 745838 745841 745844 745845 745846 745890 745896 745899 745908 745920
745926 745927 745932 745935 745937 745947 745948 745950 745951 745953 745955 745959 745962 745964 745965 745968
745971 745972 745974 745976 745980 745982 745989 745990 745994 745998 746001 746003 746007 746058 746084 746096
746113 746114 746116 746123 746129 746132 746141 746165 746167 746214 746216 746220 746223 746231 746244 746246
746247 746261 746267 746273 746274 746275 746277 746279 746283 746285 746291 746294 746300 746301 746302 746303
746304 746306 746315 746327 746328 746329 746330 746373 746376 746382 746391 746407 746409 746418 746420 746423
746428 746435 746436 746437 746438 746439 746440 746445 746447 746448 746451 746454 746455 746460 746463 746465
746538 746540 746544 746546 746591 746594 746636 746642 746650 746706 746718 746720 746744 746754 746756 746762
746818 746859 746868 746904 746906 746915 746917 746923 746931 746933 746934 746937 746940 746941 746942 746943
746944 746949 746952 746959 746977 747024 747026 747033 747038 747044 747068 747069 747071 747074 747076 747077
747078 747079 747080 747089 747096 747099 747101 747102 747105 747106 747107 747110 747115 747116 747125 747127
747128 747132 747140 747186 747192 747195 747200 747204 747206 747209 747213 747228 747230 747231 747233 747234
747236 747239 747240 747241 747242 747249 747251 747255 747258 747260 747261 747267 747268 747270 747272 747276
747278 747281 747284 747287 747290 747294 747299 747302 747303 747345 747348 747354 747357 747366 747367 747375
747388 747390 747393 747395 747396 747402 747404 747410 747412 747415 747420 747422 747423 747425 747426 747429
747430 747431 747432 747437 747438 747439 747443 747445 747447 747450 747451 747452 747456 747457 747461 747465
747507 747510 747512 747516 747527 747536 747552 747554 747557 747562 747563 747565 747566 747579 747585 747587
747588 747589 747590 747591 747596 747598 747599 747614 747619 747626 747669 747672 747678 747689 747696 747698
747714 747720 747722 747724 747726 747728 747732 747734 747741 747743 747747 747750 747751 747755 747756 747758
747759 747761 747767 747770 747774 747776 747783 747786 748160 748166 748167 748184 748187 748193 748195 748214
748218 748220 748221 748223 748238 748241 748247 748248 748250 748268 748320 748326 748380 748381 748407 748428
748482 748484 748491 748502 748508 748511 748514 748517 748518 748519 748538 748547 748556 748562 748564 748565
748572 748573 748574 748664 748700 748806 748808 748812 748833 748835 748836 748837 748838 748839 748842 748860
748861 748869 748870 748883 748884 748885 748886 748890 748892 748893 748894 748895 748896 748897 748898 748905
748914 748915 748917 748920 748922 748923 748924 748974 748976 748994 749001 749003 749021 749030 749039 749047
749048 749050 749051 749289 749300 749307 749313 749314 749316 749318 749321 749324 749325 749344 749352 749353
749361 749367 749369 749370 749371 749372 749374 749375 749379 749381 749382 749388 749394 749395 749400 749401
749405 749406 749409 749410 749778 749784 749793 749796 749811 749824 749838 749839 749841 749842 749896 750102
750104 750111 750119 750122 750131 750135 750138 750149 750167 750176 750183 750185 750192 750193 750194 750264
750273 750277 750281 750282 750284 750294 750295 750296 750297 750300 750309 750327 750328 750333 750338 750339
750341 750344 750348 750350 750351 750352 750354 750356 750358 750363 750365 750372 750373 750375 750376 750381
750382 750594 750596 750608 750618 750619 750620 750621 750624 750632 750650 750657 750659 750662 750668 750678
750680 750747 750752 750756 750758 750763 750765 750767 750768 750769 750772 750774 750780 750781 750782 750783
750787 750790 750792 750810 750811 750819 750821 750825 750827 750828 750829 750833 750834 750837 750839 750840
750843 750844 750849 750850 750853 750861 750862 750866 750867 750868 751233 751236 751238 751242 751251 751253
751256 751257 751258 751260 751265 751278 751281 751288 751291 751305 751314 751316 751317 751326 751722 751724
751730 751731 751735 751736 751737 751740 751742 751743 751744 751746 751749 751751 751759 751767 751777 751789
751791 751794 751796 751800 751801 751803 751805 751813 752205 752214 752221 752223 752225 752229 752241 752250
752260 752277 752286 752287 752288 752289 752290 752300 752450 752461 752534 752541 752567 752594 752597 752612
752615 752624 752700 752729 752750 752772 752775 752858 752876 752882 752888 752892 752893 752903 752909 752910
752911 752912 752915 752918 752919 752920 752921 752939 752942 752947 752948 752957 752960 752964 752965 752966
752967 752969 752972 752973 753099 753180 753186 753189 753199 753207 753210 753212 753217 753225 753234 753235
753236 753240 753241 753243 753244 753261 753264 753270 753271 753282 753284 753288 753289 753290 753291 753292
753293 753297 753344 753359 753364 753368 753374 753375 753377 753402 753403 753404 753406 753419 753422 753431
753446 753450 753451 753452 753453 753458 753501 753521 753581 753591 753593 753663 753666 753672 753688 753690
753692 753708 753718 753719 753720 753721 753726 753727 753728 753729 753730 753741 753744 753753 753768 753769
753770 753774 753775 753777 753779 753782 753783 754316 754323 754328 754334 754337 754340 754346 754347 754349
754350 754351 754358 754361 754370 754373 754376 754379 754388 754405 754406 754478 754485 754496 754508 754512
754513 754550 754566 754568 754638 754644 754647 754650 754651 754652 754653 754657 754658 754665 754668 754670
754674 754678 754680 754682 754683 754684 754685 754691 754693 754697 754703 754710 754728 754729 754806 754815
754817 754820 754826 754832 754833 754835 754836 754852 754857 754859 754860 754861 754862 754864 754865 754871
754886 754889 754900 754901 754911 754916 754959 754968 754976 754977 754979 754988 754994 754995 755004 755007
755009 755022 755023 755027 755031 755033 755046 755048 755049 755051 755063 755074 755075 755076 755079 755121
755126 755133 755136 755137 755138 755139 755141 755142 755146 755148 755154 755156 755157 755161 755164 755166
755169 755170 755171 755176 755180 755184 755186 755187 755188 755193 755208 755211 755218 755219 755220 755221
755226 755227 755236 755237 755238 755240 755241 756255 756260 756271 756273 756278 756280 756282 756284 756290
756300 756302 756305 756310 756311 756313 756314 756317 756329 756337 756338 756417 756420 756422 756426 756429
756433 756435 756437 756442 756444 756450 756452 756453 756462 756464 756467 756472 756476 756482 756489 756491
756498 756500 756579 756595 756597 756599 756603 756608 756615 756622 756624 756626 756634 756635 756637 756647
756649 756651 756660 756661 766167 766176 766650 767145 767148 767450 767454 767455 767463 767466 767468 767472
767473 767477 767481 767485 767491 767492 767501 767502 767503 767504 767509 767518 767526 767527 767528 767610
767612 767616 767618 767625 767628 767634 767639 767640 767643 767644 767645 767654 767663 767664 767665 767666
767667 767670 767678 767679 767681 767688 767690 767778 767779 767780 767796 767797 767935 767937 767938 767944
767945 767946 767948 767955 767959 767964 767968 767971 767972 767974 767975 767984 767992 767995 768002 768013
768096 768097 768099 768100 768102 768103 768104 768105 768106 768108 768114 768116 768117 768120 768121 768125
768126 768127 768129 768137 768139 768146 768152 768153 768156 768162 768164 768174 768176 768259 768265 768268
768270 768279 768594 768603 768910 768914 768916 768918 768920 768921 768925 768931 768934 768940 768943 768944
768949 768950 768964 768967 768974 768985 769068 769070 769071 769072 769073 769074 769076 769077 769080 769083
769088 769097 769101 769102 769103 769105 769106 769109 769111 769124 769125 769128 769134 769136 769137 769138
769146 769148 769233 769234 769235 769240 769244 769245 769557 769558 769559 769560 769564 769566 769568 769575
769584 769585 769594 769598 769604 769609 769611 769613 769614 769620 769621 769622 769623 769625 770028 770055
770081 770082 770083 770084 770089 770116 770117 770119 770144 770197 770214 770233 770241 770242 770245 770251
770254 770268 770269 770270 770272 770278 770281 770352 770359 770405 770406 770407 770427 770433 770461 770514
770520 770521 770537 770541 770559 770561 770563 770567 770568 770569 770570 770576 770577 770578 770579 770582
770586 770590 770596 770597 770598 770599 770601 770604 770605 770606 770613 770622 770625 770626 770627 770628
770630 770631 770683 770698 770713 770727 770730 770737 770749 770760 770767 770781 770790 771024 771026 771046
771048 771049 771051 771052 771053 771054 771056 771061 771065 771069 771071 771076 771079 771080 771081 771084
771085 771087 771088 771089 771096 771097 771098 771102 771103 771105 771112 771114 771116 771331 771380 771385
771388 771428 771436 771486 771492 771503 771519 771522 771528 771531 771532 771542 771548 771550 771555 771558
771559 771564 771566 771567 771570 771573 771575 771576 771577 771578 771586 771587 771597 771598 771600 771648
771663 771664 771694 771709 771736 771810 771816 771817 771829 771847 771851 771853 771855 771856 771867 771871
771872 771873 771874 771875 771882 771892 771893 771894 771895 771897 771900 771901 771902 771919 771922 771926
771978 771990 772008 772013 772014 772017 772018 772019 772029 772036 772037 772040 772044 772045 772047 772053
772055 772056 772062 772063 772064 772067 772071 772074 772083 772086 772089 772134 772140 772153 772170 772171
772179 772180 772188 772191 772192 772195 772197 772199 772206 772207 772209 772210 772215 772216 772218 772222
772224 772226 772228 772234 772236 772242 772245 772246 772302 772303 772309 772312 772338 772339 772342 772348
772354 772357 772358 772360 772361 772365 772369 772372 772375 772376 772380 772381 772383 772384 772385 772393
772405 772408 772409 772410 772458 772464 772473 772475 772491 772499 772500 772501 772503 772504 772511 772513
772515 772519 772526 772527 772528 772530 772533 772536 772538 772540 772542 772543 772545 772546 772547 772548
772552 772554 772561 772563 772569 772570 772571 772572 772574 772662 772663 772665 772666 772671 772672 772678
772681 772682 772684 772689 772690 772692 772695 772696 772698 772699 772707 772709 772711 772717 772723 772729
772950 772959 772990 772997 772999 773025 773026 773058 773060 773268 773290 773314 773321 773323 773324 773341
773350 773353 773359 773371 773430 773436 773448 773453 773457 773475 773476 773477 773479 773481 773483 773484
773485 773486 773493 773495 773499 773502 773503 773505 773511 773512 773514 773520 773522 773541 773599 773635
773641 773643 773644 773646 773648 773656 773664 773665 773667 773668 773670 773671 773673 773674 773675 773677
773683 773689 773695 773701 773780 773797 773803 773805 773807 773809 773815 773824 773830 773832 773834 773836
773842 773857 773916 773922 773931 773937 773940 773942 773958 773959 773961 773967 773968 773970 773972 773985
773986 773988 773991 773992 773994 773995 774000 774003 774005 774007 774012 774014 774018 774019 774028 774030
774032 774402 774408 774455 774456 774458 774483 774516 774571 774588 774590 774601 774615 774616 774618 774619
774625 774628 774642 774643 774646 774652 774726 774753 774763 774781 774782 774799 774808 774809 774817 774906
774915 774918 774920 774924 774925 774942 774944 774945 774953 774960 774966 774968 774969 774970 774972 774973
774976 774977 774978 774979 774980 774987 774996 774999 775001 775002 775004 775005 775219 775236 775238 775249
775264 775265 775282 775290 775291 775292 775294 775295 775303 775374 775380 775381 775393 775397 775398 775401
775407 775425 775427 775436 775449 775450 775452 775453 775454 775455 775456 775457 775459 775465 775470 775476
775482 775483 775485 775486 775488 775490 775860 775866 775867 775878 775879 775880 775890 775892 775896 775897
775905 775922 775925 775932 775938 775941 775950 775951 776022 776028 776029 776065 776068 776083 776086 776103
776134 776346 776360 776364 776365 776373 776376 776387 776391 776411 776414 776418 776424 776427 776429 776436
776437 776438 776508 776515 776523 776526 776527 776528 776538 776539 776541 776544 776553 776554 776565 776571
776572 776577 776578 776580 776581 776583 776584 776586 776590 776592 776593 776595 776596 776598 776600 776602
776607 776608 776611 776616 776617 776619 776620 776621 776622 776625 776838 776839 776845 776846 776847 776850
776852 776862 776865 776868 776874 776894 776900 776901 776902 776904 776912 776914 776922 776924 777000 777007
777009 777012 777013 777015 777018 777024 777027 777031 777036 777037 777055 777063 777064 777067 777070 777072
777073 777077 777079 777081 777083 777085 777088 777096 777097 777105 777106 777966 777987 777989 777990 777993
778003 778012 778021 778036 778038 778039 778044 778045 778057 778471 778476 778479 778495 778504 778522 778530
778531 778532 778533 778534 778694 778705 778791 778800 778832 778866 778945 778990 778993 779017 779020 779029
779107 779119 779127 779132 779137 779153 779154 779155 779156 779182 779185 779191 779202 779209 779211 779216
779262 779268 779280 779294 779298 779299 779307 779313 779315 779316 779317 779318 779324 779325 779326 779327
779343 779346 779352 779354 779364 779371 779373 779374 779375 779376 779378 779443 779505 779506 779509 779593
779610 779612 779623 779629 779635 779637 779638 779639 779641 779647 779648 779650 779662 779665 779671 779674
779688 779689 779695 779698 779700 779702 779748 779754 779765 779774 779775 779781 779790 779799 779801 779802
779804 779809 779810 779823 779826 779832 779835 779850 779851 779852 779859 779860 779862 779997 780565 780572
780576 780590 780594 780595 780599 780601 780603 780604 780607 780611 780614 780620 780623 780631 780649 780650
780734 780738 780739 780747 780750 780757 780761 780763 780765 780766 780767 780776 780782 780785 780788 780792
780810 780812 780882 780888 780889 780896 780900 780901 780903 780909 780918 780925 780927 780928 780929 780937
780947 780954 780955 780972 780973 781051 781059 781063 781070 781075 781084 781087 781090 781093 781094 781096
781105 781108 781109 781114 781129 781132 781147 781155 781156 781158 781160 781213 781218 781220 781224 781230
781232 781236 781237 781239 781242 781247 781248 781249 781251 781252 781257 781259 781261 781263 781267 781269
781271 781275 781290 781293 781300 781301 781302 781304 781314 781317 781318 781319 781320 781392 781410 781413
781414 781419 781420 781424 781432 781437 781438 781453 781455 781456 781464 781479 781480 781482 781484 782509
782515 782526 782528 782529 782533 782539 782545 782548 782551 782554 782555 782557 782572 782581 782582 782664
782670 782676 782677 782678 782681 782682 782685 782688 782697 782701 782706 782707 782709 782710 782713 782716
782720 782726 782733 782742 782744 782826 782832 782833 782850 782852 782868 782869 782872 782878 782879 782881
782895 782896 782904 782905 819457 819465 819474 819475 819482 819485 819494 819500 819503 819636 819637 819780
819789 819798 819799 819804 819806 819807 819809 819817 819824 819827 819828 819834 819835 819840 819843 819844
819852 819853 820263 820266 820269 820275 820278 820284 820746 820747 820749 820752 820771 820773 820775 820776
820777 820778 820783 820793 820913 820920 820939 820941 820949 820951 820952 820958 820961 821072 821088 821095
822609 822681 822735 822736 822742 822743 822794 823038 823049 823058 823059 823061 823065 823067 823085 823086
823088 823092 823093 823094 823167 823194 823200 823227 823245 823247 823273 823482 823518 823551 823572 824345
824357 824402 824411 824496 824556 824569 824625 824640 824658 824680 824685 824722 824726 824778 824798 824827
824834 824841 824842 824845 824846 824848 824849 824850 824852 824860 824864 824868 824870 824871 824873 824876
824879 824884 824887 824888 824895 824896 824897 824898 824940 824942 824976 824979 824987 825003 825004 825005
825020 825030 825032 825033 825035 825036 825057 825058 825059 826236 826238 826281 826289 826293 826297 826335
826346 826398 826400 826443 826445 826453 826499 826503 826508 826761 826764 826784 826793 826802 826809 826811
826818 826819 826820 826944 827052 827070 827082 827083 827085 827103 827107 827115 827116 827124 827130 827132
827133 827136 827139 827140 827141 827143 827144 827151 827163 827164 827210 827273 827379 827403 827409 827412
827430 827432 827433 827435 827439 827466 827532 827534 827538 827541 827595 827596 827625 827696 827703 827730
827733 827750 827759 827783 827792 827865 827886 827889 827892 827895 827898 827912 827919 827942 827943 827951
827973 827976 828018 828020 828039 828045 828047 828048 828051 828054 828057 828060 828073 828075 828081 828082
828090 828094 828098 828102 828104 828105 828107 828110 828111 828113 828114 828118 828126 828132 828137 828138
828366 828378 828384 828395 828413 828420 828422 828429 828431 828438 828439 828440 828510 828537 828540 828541
828543 828555 828573 828574 828576 828582 828584 828588 828591 828593 828594 828595 828597 828598 828599 828600
828601 828602 828610 828619 828621 828622 828996 828999 829032 829041 829054 829059 829060 829080 829086 829090
829108 829316 829323 829335 829338 829341 829350 829353 829356 829361 829379 829392 829394 829476 829485 829497
829500 829503 829506 829512 829515 829518 829521 829525 829539 829540 829548 829550 829556 829560 829563 829565
829566 829568 829569 829572 829575 829576 829577 829581 829582 829584 829585 829593 829594 829968 829983 829989
829992 830004 830011 830013 830023 830034 830038 830042 830046 830049 830050 830051 830058 830448 830450 830454
830457 830469 830472 830475 830478 830481 830493 830499 830503 830509 830520 830526 830532 830535 830934 830936
830943 830952 830954 830958 830964 830967 830970 830973 830979 830983 830989 831006 831008 831010 831012 831018
831021 831032 845700 845701 845715 845718 845726 845727 845734 845737 845738 845744 845747 845753 845755 845756
845764 845773 845774 845856 845858 845862 845863 845867 845874 845877 845880 845883 845886 845889 845890 845900
845909 845910 845916 845918 845922 845925 845927 845934 845936 846023 846042 846671 846681 846685 846687 846693
846698 846700 846703 846704 846706 846707 846713 846716 846721 846722 846725 846728 846734 846745 846746 846828
846829 846830 846831 846834 846835 846837 846839 846840 846846 846849 846852 846856 846858 846860 846861 846866
846875 846881 846882 846887 846888 846890 846894 846906 846908 846992 846993 846996 846997 846999 847002 847008
847011 847319 847321 847329 847333 847335 847344 847345 847346 847347 847352 847354 847357 847364 847368 847371
847373 847374 847375 847380 847382 847383 847385 847392 847394 847803 847806 847809 847818 847824 848824 848848
849294 849330 849331 849336 849348 849357 849412 849458 849462 849466 849473 849474 849481 849485 849489 849493
849495 849506 849726 849736 849753 849756 849762 849771 849772 849778 849780 849781 849782 849783 849784 849787
849788 849790 849791 849797 849798 849811 849813 849816 849817 849820 849822 849826 849835 849843 849844 850221
850236 850254 850257 850264 850277 850282 850290 850299 850318 850329 850383 850419 850420 850424 850425 850426
850434 850440 850444 850445 850449 850451 850452 850453 850454 850458 850459 850461 850462 850464 850465 850468
850470 850472 850479 850545 850581 850587 850588 850597 850598 850606 850607 850608 850614 850619 850624 850625
850626 850627 850632 850633 850634 850636 850653 850654 850655 850707 850708 850722 850740 850743 850770 850773
850779 850785 850788 850789 850794 850795 850804 850815 850869 850884 850902 850906 850924 850943 850950 850960
850969 851067 851068 851072 851074 851078 851086 851088 851089 851092 851093 851122 851131 851132 851140 851184
851193 851205 851220 851229 851230 851235 851236 851238 851239 851248 851249 851255 851256 851257 851261 851262
851268 851274 851275 851277 851278 851280 851284 851292 851301 851302 851303 851680 851703 851715 851720 851722
851726 851730 851747 851749 851757 851763 851784 851994 852003 852046 852055 852075 852081 852082 852103 852207
852216 852218 852234 852235 852237 852246 852275 852642 852669 852672 852688 852692 852732 852735 852751 852989
852996 852999 853005 853027 853028 853045 853051 853053 853054 853062 853063 853064 853155 853157 853161 853170
853188 853190 853194 853199 853213 853215 853216 853218 853220 853221 853222 853223 853224 853225 853226 853245
853247 853356 853462 853513 853531 853623 853624 853670 853674 853676 853704 853707 853710 853785 853786 853805
853806 853809 853815 853818 853836 853837 853840 853869 853886 853938 853948 853965 853967 853968 853971 853977
853993 853994 854013 854026 854035 854109 854119 854123 854127 854129 854130 854133 854139 854142 854154 854163
854165 854166 854172 854174 854177 854179 854181 854185 854187 854188 854191 854193 854196 854197 854198 854201
854214 854217 854218 854262 854272 854289 854292 854295 854304 854316 854317 854328 854335 854343 854346 854350
854356 854362 854610 854628 854637 854657 854658 854661 854664 854665 854666 854670 854673 854675 854682 854683
854684 854758 854769 854771 854772 854781 854784 854799 854814 854818 854823 854825 854826 854827 854828 854832
854833 854836 854838 854841 854842 854843 854844 854846 854847 854848 854862 854865 854866 855072 855081 855093
855096 855111 855114 855123 855137 855143 855273 855286 855298 855312 855327 855330 855558 855567 855568 855579
855582 855585 855588 855594 855597 855600 855603 855623 855630 855631 855633 855635 855636 855637 855642 855654
855656 855720 855729 855741 855744 855747 855750 855756 855759 855762 855765 855766 855784 855786 855792 855793
855798 855804 855810 855811 855813 855819 855820 855822 855825 855828 855829 855830 855837 855838 856233 856248
856258 856267 856290 856291 856293 856294 856302 856303 856692 856702 856747 856753 857178 857202 857205 857208
857211 857217 857224 857233 857256 857257 857262 857265 857276 857370 857373 857392 857395 857396 857401 857402
857428 857437 857502 857511 857526 857532 857544 857563 857564 857589 857598 857716 857760 857761 857909 858012
858017 858033 858039 858050 858053 858058 858071 858078 858084 858097 858098 858105 858106 858107 858150 858179
858206 858237 858241 858259 858260 858268 858269 858339 858341 858342 858366 858367 858368 858369 858370 858371
858373 858374 858376 858382 858383 858397 858403 858406 858421 858422 858429 858430 858474 858495 858503 858507
858519 858522 858524 858526 858529 858530 858532 858534 858535 858538 858544 858545 858555 858557 858558 858564
858567 858579 858583 858591 858592 858593 858636 858690 858691 858692 858726 858727 858729 858730 859308 859313
859339 859340 859343 859345 859346 859349 859355 859363 859381 859446 859455 859464 859470 859473 859475 859479
859488 859491 859492 859498 859502 859511 859524 859542 859617 859704 859705 859788 859791 859803 859806 859809
859816 859822 859824 859825 859828 859830 859834 859835 859837 859840 859841 859843 859861 859864 859870 859880
859887 859888 859932 859941 859950 859953 859956 859959 859962 859968 859971 859974 859977 859978 859983 859984
859986 859988 859996 859997 860004 860009 860022 860025 860032 860033 860034 860037 860040 860042 860049 860050
860051 860115 860149 860158 860167 860185 860187 860212 861246 861255 861258 861270 861273 861274 861277 861280
861283 861284 861286 861287 861289 861290 861293 861301 861313 861390 861399 861408 861411 861414 861417 861420
861423 861426 861429 861432 861435 861436 861440 861441 861442 861445 861448 861455 861462 861467 861474 861552
861561 861579 861582 861597 861598 861604 861607 861608 861613 861623 861624 861625 861636 861637 924427 924454
924456 924466 924467 924469 924470 924476 924588 924590 924591 924606 924609 924612 924615 924618 924619 924621
924623 924629 924638 924642 924644 924646 924650 924654 924656 924657 924659 924666 924751 924759 925074 925075
925077 925080 925089 925098 925101 925102 925104 925107 925109 925111 925112 925114 925121 925124 925237 925239
925242 925251 925254 926532 926534 926535 926538 926547 926559 926560 926565 926566 926567 926569 926570 926579
927519 927528 927532 927534 927540 927541 927542 927544 927545 927551 928005 928008 928014 928017 928026 928027
928028 928029 928031 928036 928037 928040 928041 928044 928054 928055 928056 928064 928065 928068 928071 928073
928080 928082 928089 928090 928485 928488 928494 928503 928515 928530 928551 928552 928575 929313 929317 929321
929327 929335 929367 929368 929378 929454 929472 929475 929476 929478 929483 929484 929488 929494 929495 929499
929530 929535 929540 929549 929637 929638 929643 929645 929657 929661 929692 929694 929934 929937 929952 929955
929961 929962 929964 929965 929969 929972 929980 929981 929983 929988 929989 929991 929992 929997 930000 930002
930008 930009 930010 930011 930012 930015 930016 930024 930026 930033 930034 930035 931395 931404 931430 931431
931473 931728 931731 931757 931766 931774 931782 931783 931784 931785 931786 931881 931887 931893 931919 931928
931929 931935 931936 931941 931942 931944 931945 931946 931947 931948 931949 931953 931957 931960 931968 931970
932088 932211 932214 932217 932240 932249 932257 932260 932268 932269 932272 932364 932370 932373 932376 932379
932382 932385 932388 932402 932411 932415 932418 932419 932421 932422 932426 932427 932428 932430 932433 932434
932439 932440 932442 932443 932445 932447 932455 932463 932465 932532 932535 932538 932541 932544 932547 932572
932596 932604 932605 932725 932886 932888 932913 932919 933024 933027 933033 933048 933049 933051 933052 933060
933078 933336 933338 933342 933348 933354 933360 933371 933386 933390 933391 933393 933394 933398 933402 933405
933406 933407 933414 933501 933519 933528 933529 933547 933552 933555 933556 933557 933564 933565 933567 933568
933573 933574 933576 933580 933598 933822 933824 933825 933828 933831 933837 933840 933843 933846 933857 933869
933876 933877 933879 933880 933884 933888 933889 933891 933900 933987 933990 933993 933999 934002 934005 934011
934012 934030 934035 934038 934039 934041 934042 934046 934050 934053 934054 934058 934059 934062 934066 934074
934075 934083 934084 934311 934314 934326 934329 934335 934338 934355 934358 934362 934365 934386 934491 934501
934516 934519 934527 934536 934561 934959 934965 934968 934986 934987 934996 935013 935014 935022 935023 935024
935025 935026 935445 935448 935451 935454 935457 935460 935469 935470 935479 935499 935500 935965 1187514 1187520
1187543 1187544 1187547 1187549 1187554 1187557 1187561 1187564 1187567 1187676 1187682 1187685 1187700 1187704 1187705 1187709
1187710 1187711 1187713 1187714 1187717 1187719 1187723 1187731 1187732 1187734 1187736 1187744 1187746 1187754 1187755 1188190
1188192 1188193 1188199 1188202 1188212 1189983 1189985 1189986 1190025 1190445 1190463 1190465 1190467 1190469 1190471 1190472
1190473 1190474 1190480 1190481 1190482 1190483 1190486 1190492 1190495 1190500 1190501 1190509 1190510 1190955 1190958 1190992
1191866 1191917 1191921 1191922 1191923 1191933 1191938 1191939 1191940 1191941 1191971 1191989 1192352 1192395 1192403 1192406
1192407 1192417 1192420 1192423 1192425 1192429 1192430 1192432 1192433 1192434 1192436 1192439 1192442 1192446 1192450 1192451
1193871 1193872 1193874 1193876 1193923 1194199 1194296 1194359 1194360 1194368 1194386 1194389 1194519 1194520 1194523 1194529
1194547 1194548 1194550 1194622 1194685 1194686 1194712 1194713 1194846 1194848 1194855 1194857 1194860 1194862 1194863 1194864
1194866 1194869 1194872 1194874 1194875 1194880 1194883 1194884 1194885 1194903 1194905 1195168 1195169 1195186 1195187 1195194
1195195 1195196 1195198 1195199 1195268 1195305 1195329 1195331 1195340 1195346 1195348 1195349 1195354 1195355 1195356 1195357
1195358 1195359 1195361 1195366 1195367 1195370 1195380 1195754 1195756 1195809 1195811 1195826 1195829 1195832 1195835 1195838
1195847 1195856 1195916 1195971 1195972 1195990 1195997 1196242 1196262 1196268 1196280 1196291 1196295 1196297 1196315 1196317
1196318 1196320 1196321 1196322 1196324 1196333 1196341 1196342 1196404 1196430 1196442 1196445 1196457 1196458 1196469 1196476
1196479 1196480 1196482 1196484 1196492 1196498 1196504 1196505 1196506 1196523 1196726 1196748 1196751 1196757 1196777 1196778
1196798 1196804 1196805 1196806 1196807 1196808 1196810 1196816 1196818 1196828 1196888 1196913 1196940 1196941 1196959 1196965
1196967 1196968 1196969 1196976 1196977 1196981 1196989 1196992 1197000 1197009 1197010 1197376 1197439 1197862 1197916 1197925
1197940 1197949 1197953 1197961 1198399 1198408 1198426 1198427 1198434 1198435 1198436 1198438 1213596 1213602 1213614 1213623
1213625 1213629 1213631 1213639 1213649 1213650 1213651 1213652 1213655 1213657 1213667 1213674 1213675 1213676 1213920 1213923
1213926 1213929 1213938 1213941 1213947 1213948 1213949 1213953 1213954 1213955 1213976 1213977 1213989 1213998 1214097 1214103
1214112 1214114 1214119 1214120 1214129 1214132 1214244 1214247 1216707 1216708 1216709 1216712 1216713 1216716 1216717 1216718
1216722 1216724 1216725 1216726 1216727 1216728 1216730 1216739 1216742 1216745 1216751 1216752 1216754 1216757 1217199 1217202
1217208 1217214 1217216 1217228 1217241 1217678 1217681 1217697 1217721 1217724 1218162 1218165 1218166 1218178 1218180 1218183
1218184 1218186 1218193 1218651 1218666 1218675 1218701 1219136 1219138 1219142 1219146 1219152 1219157 1219204 1219624 1219625
1219646 1219653 1219659 1220441 1220443 1220450 1220453 1220459 1220466 1220468 1220469 1220471 1220480 1220604 1220610 1220627
1220630 1220639 1220763 1220766 1220772 1220775 1220792 1220801 1220924 1220929 1220930 1220939 1220942 1220947 1220954 1220955
1220957 1220964 1220966 1221086 1221090 1221092 1221099 1221101 1221104 1221113 1221117 1221119 1221125 1221126 1221128 1221252
1221253 1221261 1221264 1221265 1221269 1221271 1221278 1221279 1221289 1221290 1221410 1221412 1221422 1221428 1221431 1221440
1221443 1221452 1221572 1221573 1221584 1221588 1221590 1221593 1221599 1221605 1221611 1221735 1221736 1221744 1221750 1221767
1221773 1222053 1222212 1222216 1222230 1222233 1222539 1222541 1222562 1223022 1223024 1223228 1223670 1223673 1224159 1224160
1224642 1224643 1224806 1224808 1224809 1224817 1224968 1225128 1225129 1225131 1225132 1225294 1225295 1225298 1225302 1225308
1225310 1225311 1225312 1225313 1225455 1225464 1225616 1225617 1225618 1225619 1225622 1225626 1225628 1225632 1225635 1225636
1225938 1226118 1226122 1226750 1226751 1226753 1226768 1226771 1227071 1227074 1227075 1227077 1227095 1227236 1227251 1227257
1227417 1227563 1227579 1239840 1239846 1239867 1239871 1239873 1239875 1239877 1239883 1239884 1239887 1240002 1240005 1240008
1240011 1240029 1240030 1240035 1240036 1240037 1240039 1240042 1240049 1240052 1240056 1240059 1240064 1240071 1240080 1240164
1240167 1240170 1240488 1240491 1240497 1240506 1240515 1240518 1240519 1240520 1240521 1240535 1240542 1240545 1240554 1240566
1242945 1242949 1242951 1242953 1242957 1242959 1242960 1242961 1242966 1242972 1242976 1242982 1242984 1242988 1242999 1243000
1243008 1243917 1243920 1243921 1243922 1243923 1243924 1243925 1243929 1243932 1243934 1243941 1243942 1243971 1244403 1244404
1244406 1244408 1244409 1244410 1244411 1244416 1244423 1244424 1244427 1244428 1244430 1244431 1244433 1244436 1244438 1244439
1244443 1244445 1244450 1244454 1244457 1244458 1244466 1244475 1244889 1244890 1244892 1244893 1244895 1244896 1244897 1244910
1244911 1244913 1244916 1244917 1244919 1244920 1244922 1244925 1244928 1244936 1244937 1244938 1244940 1245861 1245864 1245866
1245867 1245868 1245869 1245870 1245875 1245876 1245877 1245885 1245888 1245889 1245891 1245894 1245896 1245897 1245903 1245906
1245912 1245916 1246685 1246687 1246688 1246702 1246710 1246713 1246714 1246847 1246848 1246850 1246854 1246857 1246863 1246869
1246870 1246872 1246873 1246875 1246882 1246884 1246885 1247010 1247173 1247174 1247184 1247185 1247187 1247188 1247196 1247197
1247198 1247199 1247200 1247208 1247209 1247292 1247298 1247310 1247334 1247336 1247343 1247346 1247347 1247349 1247350 1247355
1247356 1247358 1247361 1247362 1247366 1247368 1247370 1247371 1247373 1247375 1247391 1247496 1247497 1247506 1247509 1247511
1247512 1247517 1247518 1247520 1247529 1247530 1247533 1247535 1247653 1247656 1247657 1247674 1247682 1247683 1247684 1247685
1247686 1247817 1247819 1247826 1247832 1247837 1247841 1247842 1247844 1247845 1247846 1247847 1247849 1247859 1247979 1247980
1247989 1247995 1247997 1247998 1248003 1248004 1248006 1248007 1248008 1248010 1248016 1248264 1248270 1248296 1248297 1248299
1248318 1248330 1248333 1248342 1248456 1248460 1248474 1248495 1248756 1248783 1248785 1248797 1248804 1248805 1248807 1248808
1248812 1248816 1248817 1248819 1248828 1248918 1248939 1248945 1248946 1248963 1248966 1248967 1248969 1248975 1248976 1248978
1248982 1248987 1248990 1248993 1249011 1249236 1249242 1249263 1249266 1249268 1249290 1249291 1249293 1249294 1249304 1249305
1249306 1249314 1249425 1249428 1249429 1249446 1249452 1249455 1249456 1249462 1249464 1249473 1249479 1249914 1249915 1249924
1249950 1250397 1250403 1250886 1250893 1251049 1251052 1251055 1251058 1251059 1251061 1251062 1251088 1251097 1251210 1251211
1251212 1251215 1251220 1251221 1251223 1251249 1251258 1251532 1251534 1251535 1251536 1251539 1251540 1251541 1251543 1251544
1251545 1251546 1251547 1251548 1251553 1251555 1251574 1251583 1251666 1251684 1251693 1251696 1251697 1251698 1251699 1251701
1251702 1251703 1251705 1251708 1251709 1251710 1251714 1251717 1251735 1251744 1251747 1251749 1251862 1251891 1251892 1251897
1251898 1252152 1252191 1252194 1252196 1252200 1252203 1252227 1252353 1252378 1252380 1252381 1252962 1252980 1252989 1252990
1252992 1252993 1252994 1252995 1252996 1252997 1252999 1253003 1253006 1253009 1253024 1253041 1253151 1253152 1253154 1253155
1253157 1253158 1253159 1253161 1253164 1253171 1253186 1253202 1253286 1253316 1253319 1253320 1253321 1253329 1253340 1253341
1253364 1253365 1253476 1253478 1253479 1253482 1253485 1253486 1253488 1253491 1253496 1253497 1253500 1253503 1253506 1253524
1253610 1253637 1253640 1253641 1253643 1253645 1253646 1253647 1253649 1253651 1253653 1253658 1253659 1253661 1253664 1253667
1253685 1253691 1253806 1253847 1254934 1254936 1254937 1254943 1254946 1254947 1254949 1254961 1254964 1254973 1255096 1255098
1255099 1255100 1255122 1255125 1255134 1401868 1401870 1401872 1401873 1404149 1404151 1404166 1404174 1404176 1404178 1404311
1404318 1404324 1404325 1404327 1404333 1404334 1404336 1404339 1404348 1404480 1404481 1404498 1404502 1404508 1404637 1404651
1404660 1404794 1404801 1404809 1404810 1404812 1404816 1404819 1404828 1404829 1404836 1404963 1404964 1404972 1405781 1405783
1405788 1405923 1405938 1405944 1405950 1406243 1406247 1406270 1406274 1406409 1406421 1406432 1406436 1406448 1407427 1407912
2139650 2139653 2139656 2139658 2139659 2139662 2139665 2139814 2139816 2139817 2139823 2139824 2139826 2139828 2139829 2140294
2140300 2140303 2140304 2140306 2140313 2141105 2141108 2141114 2141117 2141262 2141270 2141281 2141282 2141752 2141753 2141758
2141761 2141765 2141771 2143210 2143211 2143220 2143355 2143358 2143538 2143544 2143547 2143554 2143555 2143696 2143704 2143708
2143717 2144004 2144006 2144014 2144024 2144027 2144030 2144033 2144035 2144036 2144039 2144158 2144161 2144162 2144166 2144167
2144168 2144172 2144185 2144188 2144190 2144191 2144194 2144195 2144197 2144198 2144199 2144200 2144202 2144203 2144641 2144649
2144651 2144652 2144653 2144668 2144674 2144675 2144677 2144678 2144683 2144686 2144687 2145452 2145464 2145479 2145482 2145491
2145613 2145616 2145619 2145623 2145625 2145636 2145640 2145643 2145644 2145651 2145652 2145660 2145661 2146099 2146102 2146107
2146112 2146120 2146126 2146127 2146132 2146135 2146141 2146142 2146144 2146145 2165727 2165731 2165732 2165735 2165738 2165739
2165740 2165741 2165743 2165744 2165746 2165747 2165748 2165749 2166055 2166059 2166066 2166068 2166069 2166070 2166072 2166073
2166221 2166224 2166226 2166534 2166535 2166543 2166545 2166548 2166550 2166555 2166556 2166557 2167184 2167187 2167190 2167193
2167199 2167202 2167205 2167346 2167352 2167355 2167361 2167362 2167363 2167364 2167367 2167506 2167507 2167508 2167514 2167520
2167524 2167525 2167526 2167528 2167676 2167682 2167684 2167685 2167688 2167690 2167691 2167693 2167832 2167838 2167841 2167848
2167850 2167851 2167854 2167992 2167993 2167994 2167995 2167998 2167999 2168000 2168001 2168003 2168010 2168012 2168013 2168015
2168016 2168017 2169126 2169137 2169140 2169143 2169148 2169288 2169290 2169296 2169297 2169299 2169305 2169306 2169308 2169755
2169764 2169770 2169771 2169788 2169798 2169914 2169921 2169924 2169926 2169930 2169932 2170407 2170416 2170418 2170438 2170444
2170446 2170884 2170893 2170896 2171051 2171060 2171067 2171078 2171370 2171373 2171375 2171379 2171382 2171384 2171391 2171402
2171409 2171410 2171412 2171415 2171418 2171696 2171697 2171699 2171706 2171708 2171715 2171723 2171726 2171729 2171738 2171856
2171859 2171861 2171862 2171868 2171871 2171873 2171874 2171877 2171886 2171888 2171895 2171896 2171898 2171900 2171901 2171904
2172342 2172345 2172351 2172354 2172363 2172375 2172384 2172385 2172386 2172506 2172516 2172518 2172666 2172684 2172698 2172704
2172705 2172706 2172834 2172837 2173152 2173154 2173157 2173164 2173173 2173178 2173181 2173184 2173187 2173196 2173314 2173317
2173319 2173320 2173322 2173323 2173326 2173332 2173345 2173347 2173349 2173353 2173356 2173362 2191968 2191972 2191978 2191987
2192130 2192132 2192139 2192145 2192148 2192149 2192150 2192154 2192621 2192625 2192626 2192628 2192631 2192635 2193426 2193428
2193444 2193445 2193446 2193588 2193589 2193590 2193597 2193606 2193607 2193608 2193750 2193751 2193754 2193759 2193760 2193768
2193769 2193770 2193916 2193919 2193922 2193923 2193933 2194074 2194075 2194076 2194077 2194078 2194080 2194081 2194082 2194083
2194084 2194085 2194086 2194092 2194094 2194095 2194098 2194240 2194243 2194245 2194246 2194247 2194248 2194257 2195532 2195533
2195534 2195536 2195541 2195542 2195543 2196480 2196492 2196515 2196522 2196523 2196646 2196648 2196660 2196667 2196676 2196678
2196685 2196687 2197294 2197452 2197456 2197464 2197470 2197481 2197482 2197494 2197497 2197626 2197630 2197642 2197653 2197659
2197938 2197942 2197950 2197964 2197980 2197981 2198104 2198106 2198112 2198118 2198130 2198131 2198133 2198134 2198142 2198143
2198145 2198590 2198910 2198914 2198928 2198941 2198943 2198946 2198949 2199396 2199408 2199420 2199429 2199430 2199431 2271834
2271836 2271837 2271840 2271841 2271843 2271845 2271852 2271855 2271996 2271997 2271999 2272003 2272005 2272011 2272014 2272015
2272017 2272158 2272159 2272176 2272321 2272322 2272327 2272329 2272331 2272338 2272339 2272341 2272645 2272647 2272649 2272651
2272659 2272665 2272806 2272807 2272808 2272809 2272812 2272813 2272815 2272817 2272824 2272827 2273297 2273299 2273303 2273307
2273778 2273779 2273780 2273781 2273785 2273787 2273789 2273796 2275238 2275254 2276226 2276538 2276712 2276862 2277198 2350566
2350568 2350575 2351052 2351053 2351054 2351055 2351058 2351214 2351215 2351216 2351217 2351223 2351232 2352510 2352511 2352512
2352513
```

*Report ends. No shared docs modified; only this file written.*
