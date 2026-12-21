# Route recovery plan (2026-12-20)

Purpose: reset each route after recent refutations (D37/C/D-C and A-O4/S'-NF; D41/D42 corrections) and recent Basilica/Basilica-like campaign results. Follow this plan in the 1h literature-first loop. Each tick: choose one gate/step, do extensive bounded literature reconnaissance first, then run at most one focused agent to prove/reduce/refute, audit, and integrate.

## Current global status
- T unproved. No route package complete.
- Refuted/withdrawn as stated: A-O4/S′-NF (Basilica), D-C type-richness (Basilica), Recipe T-A and Route D S″ as written, D40 abelianized-tree proof (D41), RB62 free saturation (B42), plus historical corrections in `docs/proof_ledger.md §10`.
- New tool: direct cycle-product invariants `K_d` + matched-cost multiset lifting disqualified Basilica, all p-Basilica, all d=1 Bas_s(O_m), ternary families, and odd F_k (`F_k≅B`). Remaining Basilica-like open: Bas_s(O_m^d), d>1.
- Core open gates in `proof_ledger.md §8`.

---

## Route A recovery plan — direct class growth / repaired structural premise
**Why reset:** T-A relied on S′-NF, refuted by Basilica (type-poor, non-VF, non-solvable, optimal linear D′-NF). A-O1/A-O2 necessarily fail for Basilica.

**Objectives**
1. Replace A-O4/S′-NF with a true premise: e.g. restricted S′-NF for finite-index regular branch groups (exclude Basilica-type weak branch), or add finite abelianization / congruence density `St(r)≤K′`, or a third branch handled by direct exponential class growth.
2. General D′-NF `A-O3`; understand failure cases.
3. Test whether type-poor non-solvable groups can still be eliminated by direct class arguments (as D42 did for Basilica) without type-richness.

**Literature reconnaissance (before proof attempts)**
- Guba–Sapir / conjugacy growth conjectures and examples; Fink branch group conjugacy growth; weakly branch group conjugacy; branch groups with finite abelianization; Golod–Shafarevich/graded Lie algebras; Grigorchuk just-infinite branch groups; direct exponential conjugacy growth criteria.
- Specific terms: conjugacy growth of weakly branch groups; parabolic/weakly maximal subgroups; type-poor cycle types; group laws and derived length of congruence quotients.

**Attack sequence**
- A1: Classify structural hypotheses forcing exponential conjugacy growth in non-virtually-solvable exponential-growth groups; prove a strengthened restricted S′-NF for regular branch/finite-index subgroups (Galois/rigid stabilizer arguments).
- A2: General D′-NF: prove `δ(k)=O(k²)` along subsequence or find a counterexample; exploit A36 normal-closure method and A37 derived-length equalities.
- A3: Direct conjugacy lower bounds via `K_d`/matched-cost lifting for general root-permutation groups (new Route D′/A′ tool), relaxing type-richness.
- A4: Classify type-poor non-VF non-solvable finite-state candidates; Basilica is disqualified, so search GS3/Hanoi/a3_094/other exotic groups.

**Gates targeted:** replacement for A-O4; A-O3 general; A-O5; A-G5; A-O1/A-O2 only after restriction excluding Basilica-like failing cases.
**Success/refutation:** prove T for a structural class or construct a genuine exponential-growth subexponential-class finite-state group (would refute T).

---

## Route B plan — shells, girth, product sums
**Why reset:** B42 corrected RB62; free saturation cannot transfer to stable class limit `L(R)`. B41/B43 improved constants only; asymptotic bounds missing.

**Objectives**
1. Prove a direct shell/retention inequality for stable limit `L(R)` (B-G1) or SCP(C)/M(R)=o(R).
2. Resolve B-G2: constant top-chain `m(d)` superlinearity, `g_j` superlinear/exponential, `D_δ=o(R)`, or exact small girths.
3. Product-sum/centralizer control B-G3/B-G4.

**Literature reconnaissance**
- Girth/spectral gap of Cayley/Schreier graphs of automaton groups (Grigorchuk–Šunić; Mishra, etc.); congruence quotients of wreath products; word growth vs shell growth in branch groups; centralizer growth/lower central series of branch groups; conjugacy growth in wreath products (cursors, generating functions); normal subgroup growth and regular branch subgroups.

**Attack sequence**
- B1: Re-derive `L(R)` shell behavior using `K_d`/word-level class families and universal law `r0`; maybe count surviving classes per shell directly rather than free classes.
- B2: Attack constant top-chain exact-depth words (`S_{d-1}=S_d=S_{d+1}`) using lower-mask accumulation / alternating-group stability beyond local `Y^{d+3}`; or construct sub-superlinear kernel family.
- B3: Kernel product-sum bound via RB118 conjugate families, RB120 product-sum o(R), B40 centralizer filtration/high-height collapse; need uniform/large-h estimate.
- B4: Literature check for any general theorem on girth of finite quotients of branch/automaton groups; translate only if fixed-generator level-kernel control exists.

**Gates targeted:** B-G1, B-G2, B-G3, B-G4.
**Success/refutation:** prove shell ratio>1 / `D_δ=o(R)` / product bound, or construct exponential-shell or subexp-class counterexample.

---

## Route C plan — scaled diagonal / metric access + fusion
**Why reset:** concrete progress but two separate bottlenecks; C-MH1′ metric access and C-MH2a/b fusion access. C38 exact λ through 12 and contraction recursions are new tools.

**Objectives**
1. C-MH1′: kernel-ball entropy saturation `log2|K_n∩B_{C2^{n-1}}|=r_n−o(2^n)` or H_lift for odd m≥9; all-n λ/H2.
2. C-MH2a: centralizer-coset ball access at rate >1/6 margin; prove mean-lift criterion for |S|≥17 or find better subgroup A.
3. C-MH2b: tree-aligned chief layer + ball-addressable product cube, or p-group deep-strata exponential lower-central/collision term.

**Literature reconnaissance**
- Diameter/girth and word metric of level stabilizers/quotients of Basilica/p-Basilica/Grigorchuk/GS3; contraction constants; Hausdorff dimension and congruence quotients; centralizers in finite 2-groups/wreath products; conjugacy class growth in p-groups; character/class-function bounds; random walks and entropy.

**Attack sequence**
- C1: Use C38 contraction recursion λ_n≥(3/2)(λ_{n-2}−1) and exact generator order/power words to improve λ_n beyond 12; test H_lift via explicit `W_k=[b,a^{2^k}]` shortenings/relations; prove kernel-ball lower bounds from volume/packing + short words.
- C2: C-MH2a: prove mean-lift scheduling/variance bound for a small S (k=17..39) using C25/C29/C30/C32; or choose alternative abelian A with better index/center tradeoff (C34 mixed family) and find addressable short words.
- C3: C-MH2b: formalize tree-aligned product cube or adapt D42 cycle-product/orbit invariant; construct all-e tower realization for C12-3/Q_s or prove obstruction.
- C4: Literature survey for exact kernel-ball entropy or centralizer ball theorems (finite groups, wreath products).

**Gates targeted:** C-MH1′, C-MH2a, C-MH2b.
**Success/refutation:** prove C-MH1′+one of C-MH2a/b (closes T via Recipe T-C), or prove/refute component.

---

## Route D recovery plan — direct exponential class growth for type-poor infinite-rigid groups
**Why reset:** D-C type-richness is refuted by Basilica; **D-A′ is REFUTED by D63 (2026-12-20)** even for binary finite-state level-transitive groups (`B(2,Z)⋉Z²` with trivial rigid stabilizers, non-VF/non-VS, exponential classes via linear quotient). D64 proves every f.g. affine `A⋉Z^d` with `A≤GL_d(Z)` is VN/polynomial or exponential-class (BCLM/BC), so the affine counterexample class is harmless for T. Basilica is disqualified by D42 direct class growth. New route D′: classify finite/infinite rigid and prove exponential classes directly for all non-VF/non-VS groups.

**Objectives**
1. Prove revised D-C′: exponential-growth groups with infinite rigid stabilizers and not VS have exponentially many conjugacy classes (allowing type-poorness), using direct invariants like `K_d`/cycle-product/multiset lifting, or identify a genuine class-poor counterexample.
2. ~~Finish D-A′ general~~ **Gate D-E (replacement; OPEN)**: finite-rigid exponential finite-state groups exit via (i) non-VS linear representation/quotient (BCLM Thm1.1/1.2 + D64-2 quotient transfer), (ii) VS (BC/D4), (iii) VF non-elementary (D3), or residual (iv) genuinely nonlinear non-VF/non-VS. Exits i–iii proved; prove residual empty/class-exponential or construct example. Keep valid conditional lemmas D32/D54/D62 and M1 proper-K_i/L1 testbeds.
3. Handle D-intrans (non-level-transitive pro-2 quotients) and specific groups GS3, Hanoi3, a3_094.

**Literature reconnaissance**
- Rigid stabilizers/branch groups: Grigorchuk–Wilson, Lavreniuk–Nekrashevych, Wilson structure theory; just-infinite branch groups; hereditary just-infinite; finite rigid stabilizer classifications; conjugacy growth of branch/weakly branch groups; finitary/self-similar group classifications; profinite completions and congruence kernels.

**Attack sequence**
- D1: Generalize D42 `K_d` + balanced lifting to regular branch/weakly branch groups with exponential growth (e.g. GS3, Hanoi3, a3_094); prove exponential conjugacy lower bounds or find obstruction.
- D2: finite-rigid Gate D-E: linear/affine class already killed by BCLM+D64-2; attack residual genuinely nonlinear finite-rigid groups, M1 proper-K_i quotient extraction/normal chain (D62-2), five D58 bireversible proper-K_i testbeds, d≥3 finite-rigid, L1 profinite lifting.
- D3: `Bas_s(O_m^d)` d>1 restricted lifting critical exponent / class-poor; D52 structural transfer.
- D4: Non-level-transitive `D-intrans` and pro-2 quotient bounds.

**Gates targeted:** revised D-C′, finite-rigid class-exponential replacement (D-A′ refuted by D63), D-intrans, Basilica-like d>1.
**Success/refutation:** prove revised D-C′ + class-exponential theorem for all finite-rigid non-VF/non-VS groups (closes T via Route D), or find genuine subexponential-class finite-state group.

---

## Explicit work packages for the three unsettled candidate families

The following are the concrete unresolved automaton families/cases; every loop tick should treat one of these as an explicit target when selecting a Route D/C/A step.

### U1 — `Bas_s(O_m^d)` with `d>1` (especially `Bas₂(O₂²)`)
- Current status: D49–D51 proved exact root-stabilizer section constraints, full positive multiset lifting obstruction (`T^{ds}=m^{ds-d+1}I`, critical per-phase exponent `8^{1/4}` for d=2), four-letter segment criterion, zero-coordinate obstruction, tail-disjointness obstruction and near-critical non-iterating clean families; D52 PROVES quotient transfer impossible (every proper quotient of Bas_2(O_2^2) virtually nilpotent; no epimorphism to Basilica/exp-growth group). D57 (lit hyp) proves exact section-image = abelianization code for all Bas_2(O_m^d), root degree2 for Bas_2(O_2²) (not4), no finite-index self-regular-branch subgroup, finite-index class transfer/quotient embedding reduction, D51 clean14 collapse to5 K/G4 classes, and exact K-distinct two-phase 17→132→516 subcritical chain. Finite-index embedding N↪B_0^r and class growth remain OPEN.
- Tasks: (a) restricted lifting with conjugacy separation meeting/exceeding critical exponent, or (b) rigorous subexponential/class-poor upper bound or virtual-solvability collapse; (c) structural quotient/subgroup transfer to a known class-exponential group; (d) extend any known case to general `d>1`.

### U2 — GS3, Hanoi3, and `a3_094` (type-poor/infinite-rigid branch candidates)
- Current status: finite-window/type evidence only; GS3 word-growth type (intermediate vs exponential) itself open in literature — verified 2026-12-20 from Bartholdi arXiv:math/0201293 v3 (2017, withdrawn) abstract; D5 GS3-exponential label corrected. D53 proves general cycle-product invariant and δ–q lifting criterion; GS3/Hanoi root-stabilizer section validity is a finite abelianization code (W3 rank3 index27; W2 rank4 index32). D56 formalizes class-level q=3 lifting, shows `bababa` gives class diagonal lift length6 beating exact length12, proves free-product cancellation-free entropy obstruction λ<1.70 (`generic triple fraction O(0.60939^L L³)→0`), and shows finite cyclic L=8 seed collapses under K/H2; the all-level K-distinct iterable q=3 family remains OPEN. Hanoi3/GS3 class growth and GS3 word growth remain OPEN; `a3_094` pro-2/infinite torsion rigid, growth/type/class growth open.
- Tasks: (a) literature check for growth classification and conjugacy growth of Gupta–Sidki/Hanoi/automaton p-groups; (b) adapt D42–D47 `K_d`/cycle-product invariant + matched-cost lifting or modified balanced lifting to these recursions; (c) determine type-poorness via single-ray/multiset potentials or prove exponential class lower bounds; (d) seek direct class-poor or exponential-class constructions.

### U3 — General/unclassified finite-state towers and residual families (binary a3 candidates, remaining ternary small cases, arbitrary finite-state automata)
- Current status: binary a3 candidates proved non-solvable/non-VF with all-`n` `ell(G_n)≥1+floor(n/2)` and D′-NF-compatible; D55 proves exact section image/Goursat obstructions (`G'×G'⊄L`, `H×H≤L`), refutes natural regular branching, gives exact 4-block one-step matched-cost q=2 lifting for candidate `b` (mixed-alphabet iterability open; `cc` lacks 4-cycle), and identifies them as groups 2423/866 of arXiv:0803.3555; type/class growth open. Ternary residual small-order cases unresolved though small screens show no exponential candidate; general finite-state automata are the target of Routes A–D.
- Tasks: (a) extend direct conjugacy invariant `K_d`/lifting methods beyond single-ray/Basilica structures; (b) test type-poorness/type-richness on binary a3 candidates; (c) prove/refute general structural gates A-O3/D-A′/C-MH1′; (d) systematically screen remaining small-alphabet/small-state automata for class-poor/exponential clues.

**Ordered \(n\)-state/\(m\)-alphabet sweep (user-directed, 2026-12-20):**
1. **Stage 1 (D58 completed, reduced):** 4-state binary trivial-`Rist(1)` stratum. Raw `1,048,576` → `7,276` canonical minimal-4 classes. `7,062` proved nontrivial `Rist(1)` via exact rigid witnesses; `62` exact abelian; `29` bireversible (trivial `Rist(1)` under binary finite-state lit), of which `6` identified VF/VS, leaving `15` nonabelian bireversible open and `131` non-bireversible open (`3` non-level-transitive). No counterexample; exact word-identity/rigid-witness/abelianity criteria reusable. Caponi PDF inaccessible; 3-state calibration 195 vs194 convention caveat. Next focus within Stage1: resolve 15+131 open classes (higher-length rigid witnesses, finite presentations/group classification, D54 tests); Caponi full text if accessible.
2. **Stage 2 (D59 completed, reduced):** 4-state binary finite-rigid / D-A′ survivors. Of 7,062 nontrivial-Rist(1) classes: 3,171 proved infinite-order rigid witnesses, 1,018 exact K_i=G ⇒ infinite rigid (D59-1), 160 proved finite groups (orders 8–512, proper K_i); **2,713 remain OPEN** (435 finite-witness: 242 proper + 193 surj5; 2,278 unresolved: 564 proper + 1,714 surj5). D58 residual 214: 44 proved finite groups orders4–16 (closing codes 3423/4074/14719/15339), so D58 open 146→142. D59-1 removes level-transitivity (root action C2); D59-2 proof corrected via order divisibility. Next: resolve 2,713 Stage2 open classes and 142 D58 open classes.
3. **Stage 3 (D60 completed, reduced):** 3-state ternary exact screen. Raw `4,251,528` (`162^3`) → `59,963` minimal-3 canonical classes plus `3` size1 and `141` size2. Of 59,963: `44,630` proved nontrivial `Rist(1)` via exact degree-3 witnesses; `611` exact abelian; `353` certified finite nonabelian (orders 6–216; total finite remainder 784 incl 431 abelian); **`14,369` OPEN** (root C2 1,865/C3 2,360/S3 10,144; 128 bireversible). Correct bireversible count `197` (42 abelian+27 finite nonab+128 open); binary Prop3.7/3.9 NOT applied to ternary. Audit fixed reverse-adjacency capacity (3→9, 263 false local eliminations reprocessed) and bireversible convention (556→197). Next: resolve 128 open ternary bireversible and guarded K_i/longer searches on open codes.
4. **Stage 4 (D61 completed, reduced):** 2-state \(m\)-ary exact screen (m=2,3,4) plus general-m activity dichotomy. Minimal-2 canonical classes: 9/141/2144. Disjoint rigid/abelian/finite/open: 0/6/0/3, 26/36/10/69, 241/219/116/1568; bireversible 2/12/78 (open 0/2/19). m=2 three computational survivors closed by classical six-group binary classification; no binary Prop3.7/3.9 transfer to m≥3. General m≥5 symbolic families remain open (m=5 raw 14,745,600 not enumerated). Next: resolve 2+19 open 2-state bireversible, 69 ternary open classes, and reversible/finite-certificate searches.
5. **Stage 5 (in progress, D62/D63):** D62 reduces binary M1 via finite-normal quotient Q=S/(R0R1)≅K_i/N_i with VF/VS equivalence, finite-index subdichotomies, normal-chain obstruction, and exact K_i index sieve (e_n|m). Exact ternary diagnostics: 126 equal/69 proper/12 unresolved on 69 D61 open; 207 proper/177 unresolved on 128 D60 bireversible. **D63 REFUTES D-A′ even in binary finite-state level-transitive groups** via `B(2,Z)⋉Z²` (trivial rigid, non-VF/non-VS, 19-state N–S binary action); T unaffected because linear quotient B gives exponential classes. Stage5 replacement gate: class-rule finite-rigid non-VF/non-VS groups (affine/scale-invariant class via virtually-free quotient first) plus remaining proper-K M1 testbeds and L1. D-A′ must not be cited as open/true.
Each stage must produce either a reusable structural criterion or a genuine counterexample/open candidate; finite classification data alone are labelled computational/literature.

---

## F8 repair plan (secondary, conditional)
- Literature/check short presentations, 3-state binary classification (Grigorchuk–Savchuk), finite quotients; resolved delayed/tight branches or F8-H8 repair. Does not imply T without Route B/C promotion.

---

## Loop execution protocol (1h)
1. Each tick pick one step above (highest leverage / newly literature-informed).
2. Extensive literature first: up to 6 WebSearch queries + targeted WebFetch; verify exact theorem statements and URLs.
3. At most one focused agent; light single-threaded computation only; integrate any literature theorem as PROVED UNDER LITERATURE HYPOTHESES.
4. Audit adversarially; integrate into the six shared docs; log corrections; report concisely with gate, literature found, proved/reduced/refuted, and exact open remainder.
