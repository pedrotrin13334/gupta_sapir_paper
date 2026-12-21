# Strategic research frame (2026-12-20)

Purpose: prevent circular family-by-family screening and keep the larger picture of T (no finite-state exponential-growth automaton group with subexponential conjugacy growth) in focus.

## 1. Two-track rule: family screens must feed general lemmas

Family checks are allowed only when they do one of:
1. **Find a counterexample** (exponential word growth + subexponential conjugacy growth), or
2. **Produce a reusable structural criterion/obstruction** that applies to a class of automata (not just one named group), or
3. **Test a specific open universal gate** (e.g. U1/U2/U3 probe a planned lemma).

Every family result must be abstracted into the criterion registry below; if no new criterion/gate test results, do not keep generating variants of that family.

## 1b. Cross-route interconnection
Before selecting a tick target, consult `docs/cross_route_transfer_matrix.md`: every proved criterion/lemma is mapped to other routes/gates it can rule out or inform. New results must be added to the matrix with a cross-route implication (or marked route-local). This prevents siloed family work and lets criteria such as `K_d`/matched-cost lifting, root-swap coboundary, weighted-cycle obstruction, and quotient obstructions be reused across all routes.

## 2. Universal decision/sieve tree (apply in order)

Given a finite-state automaton group G:

0. **Growth screen:** finite / polynomial / intermediate word growth ⇒ outside T (no counterexample to T). Check first.
1. **VF/VS screen:**
   - virtually free + exponential growth ⇒ exponential classes by D3.
   - virtually solvable + exponential growth ⇒ exponential classes by D4.
2. **Type-rich screen:** exponential cycle-type variety ⇒ exponential classes by D6.
3. **Type-poor screen:** if type-poor (e.g. single-ray potential Φ/Ψ; subexp cycle-type vocabulary), check direct class criteria:
   - `K_d` / cycle-product conjugacy invariant + matched-cost multiset lifting (D42–D47): if lifting exponent `d ≥ length factor q`, exponential classes.
   - weighted-cycle composition map T: full lifting impossible for `d>1`; test restricted critical exponent.
   - Routh/weak-branch localization/Fink recursion: only subexponential unless matched cost.
4. **Unresolved candidate criterion:** only if steps 1–3 fail/are unknown and word growth is exponential (or unproved), classify as candidate and list exact obstruction.

**Stop rule:** if a family is proven finite/polynomial/intermediate, VF/VS exponential, class-exponential, or virtual abelian, mark resolved and never reopen unless new structural map/invariant breaks the proof.

## 3. Criterion registry (what we know works/fails)

- **Single-ray / unique-section automata (D37/D42–D47):**
  - one nontrivial section per generator ⇒ type-poor potential;
  - root-permutation cycle-product invariant `K_d`; full balanced lifting when valid;
  - odd `F_k ≅ B`; p-Basilica / Bas_s(O_m) d=1 exponential classes.
- **Matched-cost lifting criterion (D43-5):** branching exponent d vs length factor q; exponential iff `d ≥ q`; otherwise `exp(Θ(R^{log d/log q}))`.
- **Root-swap invariant rule (D41/D42):** abelianized section data is NOT conjugacy-invariant; use full cycle product; any proposed invariant must be checked on `ab~ba`.
- **Generalized d>1 Bas_s(O_m^d) (D49–D52):**
  - weighted single ds-cycle composition `T`, `T^{ds}=m^{ds-d+1}I`; full lifting impossible all `d>1`;
  - critical restricted per-phase exponent `m^{1-(d-1)/(sd)}` (`8^{1/4}` for d=2);
  - zero-coordinate, tail-disjointness, clean-template obstructions;
  - every proper quotient of Bas_2(O_2^2) virtually nilpotent (D52).
- **Branch/regular branch:** Fink subexp lower bounds; finite-index requirement; Basilica weak branch/infinite-index excluded.
- **D69 GS3 burst–defect criterion (U2):** exact cyclic-rotation+conjugator-code parent classification (W3); burst bound `|w|≥Σℓ(s_i)−2` forces matched cost q=3 (`q<3` impossible); bounded defect controlled by 24-state DFA (Perron `1+√5`) gives generic free-product fraction `0.7277^L→0` and absolute G bound `5.821^L`, but does not exclude sparse self-selected families. Reusable local-bound+defect-DFA template for Route B/C lifting budgets.
- **D70 phase-budget + tail-sum cap (U1):** compare each phase branching `δ_k` to its own length factor `q_k=L_{k+1}/L_k` (not Perron λ); over weighted cycle `∏q=8`, `∏δ>8` impossible and `<8` loses density. Compatible tail supports require `t_i+t_j≤m`; all `t>m/2` gives zero edges. K-certified alternating-tail chains can survive three lifts near density but sampled phase-4 tail explosion; raw signature counts overcount. Reusable pruning/screening criterion for all multi-phase lifting protocols.
- **D71 Fink repair + intrinsic branching dilation (D-C′):** repaired Fink recursion via G-classes in H and Schreier compatibility yields exp(cn^σ); exponential-class upgrade requires additive unit branching dilation `D_H=1` attained along an iterable family (or bounded cumulative product `P_k=∏(q_i/d)`), not bounded distortion or literal generator M=1. Distinguish recursion failure from class-poorness; quotient/virtual-quotient exits prior. Grigorchuk intermediate growth gives adversarial bound `D≥1.2344`.
- **D72 p-Basilica root-cycle Support Cost (C-MH1′):** closed β-walk routing on `C_p` vs complement path gives `N_b(w)≥N_a(u)+(p−1)M(u)` and E_r/D_r layer counts; H1/H2 all primes/odd levels, so `μ_n=C_n`, `λ_n=L_n` all n≥2 (λ/H_lift half C-MH1′ closed). Quotient-level root support counted in `K_{n−1}`; kernel-ball entropy saturation remains open. Reusable cyclic-root distortion template for Route B/C/D kernel metrics.
- **D73 p-Basilica kernel-ball saturation reduction (C-MH1′):** single-support routing `≤p|u|`, section-sum lower `|w|≥Σ|x_i|`; conditional RU_p (`≤p max|x_i|+C_p`) gives `D_m^K≤C_*p^{m−1}`, linear quotient diameter, `q=1`, closing D67-6. Exact open RU_p or weaker lift-cover inequality; finite p2/p3 diagnostics only; SK/Bradford not transferable to weak branch over infinite-index G′. Reusable lift-budget/quotient-minimum caveat.
- **D74 two-support alignment penalty (C-MH1′):** `M(u0)−E0−E1≤LCS(Γ0,T1)`; explicit opposite-skeleton pair u0=b a^k B A^k, u1=B A^k b a^k gives Ω(k) excess over `p max|u|` all primes, refuting exact-section two-support RU (with admissible deep K tuples at p=3,k=3^r). Quotient-level RU_p/cover still OPEN via alternative representatives/winding; sparse obstruction doesn't affect entropy.
- **D75 spelling freedom / aligned lift (C-MH1′):** commuting-support identity u0=v0, u1=v1 in G at minimal length reverses skeletons (LCS 2k), refuting D74 near-minimal rigidity for group elements; explicit W_{p,k} lifts (v0,u1,1) in length p(2k+2)+2, so quotient RU₃ holds on D74 tuple with C=2. Fixed-word exact-section obstructions must be checked modulo group spellings and quotient classes; global RU_p/cover still OPEN.
- **Explicit counterexample controls:** Bellaterra/F3/a2t_a15 VF; lamplighter VS; Grigorchuk intermediate (not T); ternary (81,2187) virtually abelian; binary 2-state single-ray classification.

## 4. Three unresolved probes U1–U3 (defined in route recovery plan)

Use them as **tests of general mechanisms**, with explicit deliverables:
- **U1 `Bas_s(O_m^d)` d>1:** deliverable either a restricted-lifting theorem with conjugacy separation beating critical exponent, or a general weighted-cycle/subgroup obstruction/class-poor theorem.
- **U2 GS3/Hanoi3/a3_094:** first settle word growth/type status; deliverable a general direct-class-invariant criterion or evidence these are not exponential-growth/class candidates.
- **U3 binary a3 / residual ternary / general finite-state:** deliverable general `K_d`/lifting or structural gate progress (A-O3, D-A′, C-MH1′), not ad hoc checks.

## 5. Universal gate priorities (what actually proves T)

Because A-O4/S′-NF and D-C are refuted as stated, current viable general paths are:
1. **Route C** — C-MH1′ (kernel-ball entropy saturation/H_lift) + C-MH2a (centralizer-coset access) or C-MH2b (tree-aligned product cube).
2. **Route B** — direct stable-limit shell inequality (B-G1) + superlinear girth/constant-chain (B-G2) + kernel product-sum (B-G3/B-G4).
3. **Route D replacement** — direct exponential class growth for type-poor infinite-rigid groups (K_d/matched lifting generalization) + **D-A′ is REFUTED by D63** (`B(2,Z)⋉Z²` binary finite-state level-transitive: trivial rigid, non-VF/non-VS); D64 proves all f.g. affine `A⋉Z^d` are polynomial or exponential-class via BCLM/BC, so the affine counterexample class is harmless. New finite-rigid gate **D-E** (OPEN): exits via non-VN linear image/virtual quotient (BCLM+D64-2/D64-3; includes VS non-VN linear images), VS quotient (BC/D4), VF non-elementary quotient (D3), or residual (iv′) nonlinear with all linear images of G and finite-index subgroups virtually nilpotent. D66-2 N–P index≥3 trivial rigid; no certified finite-state residual example, sharpest binary obstruction A (M2 nonlinear/all-linear-VN); valid D32/D54/D62 lemmas retained. Quotient/virtual-quotient transfer is a universal sieve: a T counterexample must have all quotients/virtual quotients class-subexponential.
4. **Route A replacement** — restricted S′-NF (finite-index regular branch/finite abelianization) + general D′-NF (A-O3).

Each loop tick should name which universal gate/criterion it advances. Literature research must target that gate; audit must ask whether the result generalizes or only resolves a family.

## 6. Loop discipline and stop rules

- Each tick: one route/gate/step; extensive literature first (≤6 searches); one focused agent; light computation only.
- Maintain audit-first mindset: any previously PROVED lemma used as premise must be in the audited core registry; audit agent flags unchecked premises.
- If a tick produces only another family variant with no general criterion/lower bound, record it as closed and stop that line; do not repeat.
- After each tick update six shared docs; mark gates CLOSED/REFUTED/OPEN; no re-litigating without new evidence.
