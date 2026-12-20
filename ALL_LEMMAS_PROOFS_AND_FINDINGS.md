# Master dump: lemmas, proofs, internal results, and interesting findings

Generated 2026-12-20. This is a curated overview of the internal proof programme; the full proof sketches and reports are in `docs/` and concatenated in `FULL_INTERNAL_DOCS_DUMP.md`.

## 0. Targets and status

**T (main programme).** Every finite-state automaton group of exponential word growth has exponential conjugacy growth. Equivalently, no finite-state automaton group of exponential word growth has subexponential conjugacy growth.

**F8 (finite-window surrogate).** A fixed-radius statement `E_cl(B_8)≥17` in a finite stage window. F8 alone does not imply T. The original universal F8 is **refuted** (G1p); a repaired F8-H8 remains conditional/open.

Status labels used in the ledger:
- **PROVED** — complete deterministic proof, audited.
- **PROVED UNDER HYPOTHESES** — complete conditional proof; hypotheses listed as open gates.
- **COMPUTATIONAL CERTIFICATE** — exact exhaustive finite computation.
- **COMPUTATIONAL** — finite diagnostics only.
- **GOAL / OPEN** — missing premise.
- **CORRECTED / WITHDRAWN** — must not be cited.

**Current status of T:** unproved. No route package is complete. However, many structural lemmas, exact invariants, refutations, and finite certificates have been proved; in particular the whole Basilica/Basilica-like family branch has been characterized and largely disqualified as counterexample candidates.

---

## 1. Shared foundation (used by all routes)

### 1.1 Ball, quotient, and counting lemmas (L1–L71; Theorems 58, 62, 64, 66, 67, 72)
- **L1 / transfer:** for `π:G→Q`, `π(B_R(G))=B_R(Q)` and `E_cl^G(B) ≥ E_cl^Q(πB)`; hence `f_G(R) ≥ f_Q(R)`.
- **L2–L14, L18–L20:** central additive lift, abelian elimination, ray/centralizer inequalities, ball splitting, collision bounds, tight-budget exclusion, word-lifting identities.
- **L15–L32 and Theorem D:** Mealy/stage structural reductions: section/activity/root-state reduction, level-quotient bounds, reduced state-set bounds, residual normal form, effective-state and state-alphabet bounds; used by F8 G1/G2/G3.
- **L33–L71:** finite-quotient screen toolkit:
  - central-series/nilpotent/lower-exponent bounds (L33, Cor 33.2/33.3);
  - Frattini/upper-central screens (L34);
  - normal-kernel additive lifts and abelian-quotient lifts (L35, Cor 35.1/35.2);
  - split/cyclic-by-abelian/metabelian exact affine-orbit formulas (L36, L37, L48, L53, Cor 53.3);
  - abelian-kernel ball bounds (L38, Cor 38.2);
  - joint-quotient and Sylow-product class-tuple screens (L39, L54);
  - class-function tuple/power-map separation (L40, L49);
  - kernel-orbit, centralizer-sharpened, class-fusion, stratified-lift, internal/wreath-base screens (L41, L42, L44, L45, L51, L57);
  - residual-loss/class-fiber identity and coset-fiber formulas (L43, Cor 43.1/43.2);
  - normal-series and stratified class-size bounds (L46, L50, L52);
  - class-size screen `E_cl^Q ≥ ceil(|B_Q|/|Q′|)` and extraspecial class-2 screens (L47);
  - abelian-root and lifted-root screens (L55, L56);
  - class-fiber factorization (L59);
  - stratified kernel-plus-quotient collision screens (L60, Cor 60.1, L61);
  - short kernel-word tariff (L63);
  - center-saturation/prime-index lift/abelian-root image screens (L65, L68);
  - central state-generator order and direct-factor screens (L71, Cor 71.1/71.2).
- **Theorems 58, 62, 64, 66, 67:** master quotient-family screen (max of ten lower bounds); normal-series collision layer; recursive derived-series screen for solvable quotients; radical–semisimple decomposition screen; chief-series recursive screen.
- **Cor 69/69.2:** surviving abelian quotients: generator images order ≤16; `|A|≤2^16·3^4·5·7·11·13`; exponent divides `720720`; `d(A)≤4`.
- **Cor 70:** nilpotent quotient Frattini/rank bounds.
- **Theorem 72:** precise gap disjunction.

Proof locations: `proof_ledger.md §2`, early `analytic_proof_worklog.md` sections.

---

## 2. Route A — type-poor structural route

### 2.1 Approach
If a group is type-rich (exponential cycle-type variety), distinct cycle types are distinct conjugacy classes ⇒ done. If type-poor, try to force virtually free or virtually solvable via derived length of level quotients (`ell_n`), Cover/branching, and ball-local type supply.

### 2.2 Major proved results
- **RA1–RA37** structural reductions: localization, multiset/support encodings, Coxeter/Fox/Lyndon modules, derived-series balance, Cover/Frattini reductions, restricted Burnside-type bounds.
- **CSPs settled for explicit automata:** Fox/Lyndon/Reidemeister–Schreier certificates for GS3, first Grigorchuk, FG, binary a3 candidates; e.g. `St(3)≤G''`, `St(5)≤K'`, `St(4)≤G''` etc. (A27/A28).
- **A29:** binary candidates `a3_b6433869c4`, `a3_cc0577ec6c`: infinite, level-transitive all `n`, contain `Z²`, not virtually free.
- **A31 (Basilica WB-R):** `ell(G_{n+3}) ≥ ell(G_n)+2`, `ell(P_n) ≥ ceil((2n-3)/3)`, hence `ell(G_n) ≥ ceil(2n/3)`.
- **A33/A34/A36:** binary a3 candidates. A34 `S_n=π0(Q_n')≥D_{n-2}'` ⇒ `ell(Q_n)≥ell_{n-2}-1`. A36 proves all-`n` `ell(S_n)≥ell(Q_{n-2})` for both candidates via normal-closure equality `Q_m=⟨⟨V⟩⟩` and root section calculus, hence
  `ell(Q_n) ≥ 1+ell(Q_{n-2})`, `ell(G_n) ≥ 1+floor(n/2)` all `n`. Both binary candidates are **non-solvable** with `δ(k)≤2k`; binary solvability closed positively.
- **A35:** small `p`-group/Burnside thresholds; `β(d)` multi-prime watershed; bounded-`ell` solvability; finite-abelianization obstruction; Cover/order dichotomy; linear-Cover bypass in `p`-group level quotients.
- **A37 (exact Basilica derived length, all `n`):** parity lemma `φ([x,y])≡α(x)β(y)+β(x)α(y) mod2`; `π0(K_m')=L_{m-1}`; derived-length equalities yield
  **`ell(B_n)=ceil(2n/3)`** and **`δ_B(k)=floor(3k/2)+1`**.
  This gives optimal linear D′-NF for Basilica.
- **A-O4 / S′-NF refuted:** by D37 + D35-6 + A37, Basilica is type-poor, exponential word growth, non-virtually-free, non-solvable, and has optimal linear D′-NF. Therefore:
  - S′-NF as stated is false;
  - D′-NF cannot repair S′-NF;
  - Recipe T-A is dead as stated;
  - A-O1/A-O2 necessarily fail for Basilica (they would imply type-richness).
- Classical towers all have proved linear D′-NF: Basilica exact; Grigorchuk `δ≤5t+1`; GS3/FG `δ≤3t+1`.

### 2.3 Open Route A gates
- **A-O1/A-O2:** ball-local localized type supply in shallow windows; regular branch/WS variants.
- **A-O3:** general D′-NF `δ(k)=O(k²)` along subsequences for arbitrary non-VF non-solvable towers; binary exact upper/plateau.
- **A-O5:** effective `L1′`/restricted Burnside rates.
- **A-G5:** unbounded-exponent `p`-group/regular-like branch.
- **Replacement for A-O4:** restrict S′-NF to finite-index regular branch / finite abelianization `St(r)≤K'`, or handle weakly branch infinite-index groups separately.

---

## 3. Route B — level-ball, lifting, typical-fiber route

### 3.1 Approach
Use iterated wreath quotients `W_j`, kernels `K_j`, and lift/fiber conjugacy classes across levels. Shell ratio or density/typical-fiber bounds plus product-sum control imply exponential classes.

### 3.2 Major proved results
- **Universal law `r0` of length 18** in every `W_j` (RB113).
- **First-failure / exact-depth machinery:** hit masks `S_j`, exact-last-depth `m(d)`, first-failure `J(w)`, kernel girth `g_j`, `D_δ(R)`, support localization, orbit-support/refinements (RB100–RB139).
- **B41:** suffix-cost lemma; recurrence `m(d)≥min(d-2,3+m(d-1),3+m(d-2))` ⇒ `m(d)≥d−2`; hence `J(w)≤2|w|+3`, `g_j≥ceil((j−3)/2)`, `D_δ(R)≤4R+3`, law decidability at `2L+3`; under SCP(C), `D_f(R)≤4(1+C)R+3`.
- **B43:** post-drop suffix bound `|R|≥min(j−4,1+m(j−4),1+m(j−3))`; strict-top-drop exact-depth words have `L≥2d−8` (`j=d`) or `2d−6` (`j=d+1`); below that constant top-chain branch remains, where `Y^{d+3}` saturates local `A_m` stability.
- **B42 (correction of RB62):** universal law `r0=A8B10` gives `A8=X^3YXYXY^-1` (cyclic length 8) and `C10=B10^-1=YXYXY^-1Y^-1XXXY` (cyclic length 10), equal in every `W_j` but distinct free classes. Left multiplication gives constant-fraction deficit `c_R(F2)−L(R)≥ε c_R(F2)`; RB62's free-saturation claim and RB34 transfer to stable `L(R)` are false. Need direct shell/retention estimate for `L(R)`.
- **B40:** centralizer ball filtration `|C_D(R)|≤|C_1(R)|∏_{j≥2}|K_j^α∩B_{2R}|` and high-height collapse `|C_D(R)|=|C_{8R+12}(R)|` for `D≥8R+12`; B40.1 orbit recurrence withdrawn/corrected.
- **B43 non-translation:** Mishra's infinite-girth/marked finite-quotient criterion (arXiv:2610.10925) cannot bound fixed-generator layer girth `g_j`/`D_δ`; `r(W_j)≤18` makes RB64 `g_D≥r(W_{D-1})` vacuous.
- **B38 qualification:** superlinear `m(d)` alone gives only `J≤L+3` branch and linear `g_j≥j−3` unless near-linear branch separately excluded.

### 3.3 Open Route B gates
- **B-G1:** shell inequality for stable `L(R)` or `SCP(C)`/`M(R)=o(R)`/superlinear girth, or exponential-shell counterexample; B42 correction means free shell count cannot transfer directly.
- **B-G2:** constant top-chain `m(d)` superlinearity, `g_j` superlinear/exponential, `D_δ=o(R)`, or exact small girths `g4∈[21,27],g5∈[21,35],g6∈[21,243]`.
- **B-G3:** kernel product-sum/low-window synthesis after B40 reductions.
- **B-G4:** large-`h`/uniform/m(d) product bound `Σ log|K_j^α∩B_{2R}| ≤ cR` with `c<β/2`.

---

## 4. Route C — scaled diagonal / commutator mass route

### 4.1 Approach
Choose geometric radii `R_j` and levels `n_j`; prove `E_cl^{G_{n_j}}(B_{R_j})≥e^{cR_j}`. Two halves: metric access (C-MH1′) and fusion/class survival (C-MH2a via centralizer defect, C-MH2b via collision/chief-layer term).

### 4.2 Major proved results
- **C18/C31:** Basilica finite quotients: exact `|B_8(B)|=7545` certified by C31 depth-10 separation (`λ_11>16`), `λ_n` monotonicity, explicit kernel words `w_{2k}=b^{2^{k-1}}`, `w_{2k+1}=a^{2^k}`, abelianization lower bounds, B′ excess lemma, `β_n≥2n−4`.
- **C35:** `β_n` values; C35-1 nonzero root-section branch; conditional all-`n` `λ_n=L_n` under H_lift; exact finite-level kernel recursion and kernel-ball entropy criterion `f_n(R+s)≥f_{n-1}(R)q_n(s)`, `f_n(R)≤q_n(2R)`; H2-`o` for Basilica equivalent up to radius factor 4 to kernel-ball entropy saturation `log₂|K_n∩B_{C2^{n-1}}|=r_n−o(2^n)`.
- **C38 (p-Basilica contraction):** from `λ=2/3,C=1` contraction: `λ_n≥max(λ_{n-1}, ceil(3(λ_{n-2}-1)/2))`, beta recurrence; consequences: `β_10≥26`, `β_11≥32`, **`λ_11=λ_12=32`**, exact `λ_n=L_n` for all `n≤12`; `λ_13∈[47,64]`, `λ_14∈[56,64]`, `λ_15∈[69,128]`, `λ_16∈[83,128]`; all-`n` exponential lower bound `λ_n≥ceil(3+29(3/2)^{floor((n-11)/2)})`; explicit lifts `W_k=[b,a^{2^k}]` sections `(1,[a,b^{2^{k-1}}])`, displayed length `C_{2k+1}`, giving `β_{2k+1}≤C_{2k+1}`.
- **C20/C22/C25:** `o_{Q'}≠4⇒≥8`; all-`n` Basilica S1–S3 and bounded center `|Z(N_n)|=4`; centralizer `|C_n^N|=2^{E_n}`, rate `5/12`; `C_n=C_{G_n}(A_n)` abelian all `n` (C37), `C_n^N` self-centralizing, improving fusion margin to `1/6 bits/R`; `d_{N5}(L32)≥128`.
- **C34:** mixed nonabelian family `A_n^mix`; center rate `3/8`, index 64, centralizer rate `5/12`, level-5 witness `d_N5≥16`; abelian-center reduction for subexponential `[A:Z]`.
- **C33/C36:** wreath lower-central series for `W=C_p wr C_{p^e}`; `Q_s=D_{2^s} wr C_2` with `o=8`, exponential inner defect `|Q_s''|=2^{2s-5}`, constant lower-central factor max 8, C12-1 stratified bound `≤8s−10=O(R)`, so inner-defect size alone cannot force exponential strata. Tree-wreath coloring orbit lemma gives exponential class terms under tree-aligned chief layer + ball-addressable two-colour product cube; `Sym(k)` fusion collapses; p-group towers have central chief factors.

### 4.3 Open Route C gates
- **C-MH1′:** H2/H2-`o`, kernel-ball entropy saturation, H_lift for odd `m≥9` (m9 target34 vs 22≤β9≤34; m11 target66 vs32≤β11≤66), exact `λ_n≥13`.
- **C-MH2a:** all-`n` centralizer-coset ball access; sufficient leaf-subset criterion `|S|≥17` with all-`n` mean lift length `≤(1−η)2^n` (budgets computed); N4 subgroup lattice unique optimum `A4`.
- **C-MH2b:** all-`e` tower realization / tree-aligned product cube / deep p-group strata; C12-3 family open; Q_s tower realization open.

---

## 5. Route D — structure trichotomy and the Basilica/Basilica-like campaign

### 5.1 Original idea
For level-transitive finite-state self-similar groups: classify by rigid stabilizers.
- Finite rigid stabilizers ⇒ virtually free or virtually solvable (`D-A′`).
- Infinite rigid stabilizers + not virtually solvable ⇒ type-rich (`D-C`).

### 5.2 D-A′ results
- **a2t_a15 resolved positively (D27/D28):** all-`n` trivial rigid stabilizers; exact relations include `u²=1,z²=1,[z,y]^3=1`; Γ-transitivity all `m` ⇒ `A=S3 *_<z> V4 → G` injective ⇒ `G≅A` virtually free non-elementary non-solvable. This is the sharp positive D-A′ test case.
- **D30-1:** binary section-surjective (`K_i=G`) finite-rigid groups cannot be non-elementary VF (Euler characteristic contradiction).
- **D32:** binary Goursat/Euler `[G:K_i]=2|rist(1−i)|`; Bellaterra is exact proper-`K` VF model (`K_i=H` index 2, trivial discrete rigid); if `K_i=G` and level-1 rigid trivial then `S≅G` is index-2 and `χ=0`, all L² Betti vanish (abstract `F2×Z` shows finite-state needed); unbounded levels with `R_n=1` ⇒ profinite `\hat R=1`; Bellaterra `R_n≠1` through `n≤10` despite trivial discrete rigid.
- **D33:** every f.g. residually-2 group acts faithfully level-transitively on a binary coset tree with regular levels; torsion non-VS with `log ρ(R)=o(R)` would give a conditional type-poor action (none found); bounded-exponent impossible via Restricted Burnside; Basilica `B'=<c,d,e>` is 3-generated and `B'→B` bilipschitz (correcting D29 localization-blocking claim); Basilica D-C reduces to local H5 for `B'`.
- **D38 (literature arXiv:1212.0605):** for all ≤3-state binary automata with trivial `Rist(1)`, D-A′ holds under literature hypotheses: 16 types all VF or VS (6 both, 8 VS not VF, 2 VF not VS `F3`, Bellaterra).
- Still open: binary ≥4 states, `d≥3`, finite nontrivial rigid stabilizers, M1 (proper `K_i`), M2 (non-VF non-solvable exclusion), L1 (profinite-to-discrete rigid lifting).

### 5.3 D-C refuted; Basilica type-poor and then disqualified
- **D33/D34/D35/D36/D37 — Basilica type-poorness proved:**
  - Unique-ray section budget: for Basilica `a=(1,b)σ,b=(1,a)`, depth-`d` sections partition letter occurrences with total length ≤|w|.
  - Descriptor decomposition: even-length `P(w)=#(a,A)=1` words are full `2^n`-cycles; terminal leaves `E,F,G_A,G_B`; cycle-type recursion.
  - Positive-word subfamily: `Ψ=log(A+1)+log(B+1)` drops ≥log(3/2) per split ⇒ `T⁺_B(R)=exp(O(log³R))`.
  - General D36-H proved D37 via `Φ=log2((U+1)(V+1))`; Lemma C: every cyclically reduced nonpure child satisfies `V(c)≤U(parent)/2`; Φ drops ≥log2(3/2) per nonpure split; pure/unary controlled ⇒ split depth `O(log R)` ⇒ **`T_B(R)≤exp(O(log³R))=exp(o(R))`**.
  - Therefore Basilica is type-poor; corrected D-C (even with exponential word growth) is **refuted** by Basilica. Also A-O4/S′-NF is refuted.
- **D39/D40/D41 correction chain:**
  - D39 weak-branch localization in `B'` (six localized generators length ≤12) + Fink-type recursion gives `f_B(R)≥exp(cR^σ)`, `σ=log2/log24≈0.218` (subexponential lower bound).
  - D39/D40 claimed abelianized section tree invariant and D40-8 `f_B(R)≥30·1.01^R`; **D41 refuted the conjugacy invariance** for root-swapping elements: `ab~ba` but `T1(ab)={0,(1,1)}≠T1(ba)={(1,0),(0,1)}`. D40-8 withdrawn; D39-2 weak-branch bound survives.
  - D41 also derived p-Basilica ordered section validity, word-level cyclic-tree injectivity on `S*` (not conjugacy), and single-ray binary variant degeneracies (even k collapses C2).
- **D42 — valid exponential class growth for Basilica:**
  - Genuine conjugacy invariant `K_d`: `K_0=v(g)` (or root perm in D43); root-fixing: `(v(g),F,{K_{d-1}(g0),K_{d-1}(g1)})`; root-swapping: `(v(g),S,K_{d-1}(g0g1))` (full cycle product). Respects `ab~ba`.
  - Balanced dyadic lifting: `M` distinct `K_d` values on balanced positive words length `L` with both start-letter reps lift to ≥`M(M+1)/2` distinct `K_{d+1}` values at length `2L`.
  - Exact base: 70 balanced length-8 words give 8 distinct `K_6` values (independently verified; `K_6(ab)=K_6(ba)`).
  - Iteration gives **`f_B(R)≥2^{R/8}` for `R≥8`**; Basilica genuinely disqualified as T-counterexample.

### 5.4 Basilica-like family campaign (D43–D51)
- **p-Basilica `G_p=Bas_2(O_p)` (D43):** proved cyclic-orbit cycle-product invariant `K_d`; base `w1=a²b^p`, `w2=aba b^{p-1}` nonconjugate all `p≥2`; `p`-ary multiset lifting `M→C(M+p−1,p)`; exponential conjugacy growth
  `f_{G_p}(R)≥2^{δ_p R/[p²(p+2)]}` for `R≥p(p+2)`, `δ_p=log2(p+1)−log2(p!)/(p−1)>0`.
  All `p`-Basilica disqualified; D43-5 matched-cost lifting criterion (`d` branching vs `q` length; exponential iff `d≥q`).
- **General `Bas_s(O_m)` d=1 (D44):** all `m≥2,s≥2` have exponential conjugacy growth via generalized pointer-section validity, base pair `w1,w2`, `m`-ary multiset lifting; `f≥2^{δ_m R/[m²(m+s)]}`. All d=1 generalized Basilica disqualified.
- **Ternary `(27,3^8)` family (D45):** `a=(1,1,a)σ3`, `b=(1,1,b)σ3²`: proved common-composition validity (valid iff u0 starts a or u1 starts b), root-fixing invariant, base `aabb` vs `abab`, ternary multiset lifting ⇒ `f_G(R)≥2^{δ R/36}` (`R≥12`), δ=½log2(8/3)>0. All four mirrors disqualified. Finite orders `3,3³,3⁸,3²²,3⁶³`.
- **Odd single-ray `F_k` (`a=(1,b)σ`, `b=(1,a^k)`, k odd) (D46/D47):**
  - D46-1: no infinite full binary positive multiset lifting; `T(r,q)=(2q/k,2r)`, `T^{2m}=(4^m/k^m)(r,q)` forces `k^m|r,q` all `m`.
  - D46 finite data: F_k mimics Basilica through level 6; level-5 embeddings distinct but conjugate in Sym(32); abelianizations differ for B? finite matches some invariants; balls R≤10 identical.
  - **D47: `F_k ≅ B` for every odd `k≥1`**, generator-preserving. Proof: every finite Basilica quotient `B_n` (finite 2-group) has automorphisms `α_n: a↦a^k,b↦b` and `β_n: a↦a,b↦b^k`, built via root stabilizer `P_n=<b,aba^-1,a²>` image `H=<(1,a),(bab^-1,1),(b,b)>`; natural maps `B_n→F_{k,n}` are well-defined isomorphisms by Schreier rewriting + α; pass to infinite faithful actions. Hence `f_{F_k}(R)=f_B(R)≥2^{R/8}`, `F_k^{ab}≅Z²`. All odd F_k disqualified; even k already C2.
- **Ternary `(81,2187)` family (D46+D48):**
  - 12/16 virtually abelian by index ≤3 abelian normal subgroup from τ-conjugates with disjoint supports (D46-5).
  - Remaining four `A=(1,1,d)σ`, `B=(1,1,d)σ²` (`d=A` or `B`) virtually abelian (D48-1): `c0=AB=(d,1,d)`, `c1=Ac0A^-1=(d,d,1)`, `c2=Ac1A^-1=(1,d,d)`; `K=<c0,c1,c2>` abelian normal, `A` permutes, `A^6=c0c1c2∈K`, `B=A^-1c0`, so `[G:K]≤6`. Polynomial word/conjugacy growth.
  - All 16 closed as non-candidates.
- **Binary 2-state single-ray automata (D44-4):** full classification; only Basilica `(b,a)` has exponential growth; all others finite/cyclic/virtually abelian polynomial.
- **`Bas_2(O_2²)` (`d>1`) — only remaining open family (D48–D51):**
  - Recursions `g0=(1,g1)σ`, `g1=(1,g2)`, `g2=(g3,g3)`, `g3=(1,g0)`; `G_ab≅Z⁴`.
  - D49-1 exact root-stabilizer section constraints: `x1=y1`, `x3=y3`, and `[h]=(2x1,x2+y2,x3,x0+y0)`; section image rank 6 in `Z⁸` infinite index; any `K` with `K×K⊆ψ(K)` has `[K]=0`.
  - D49-2 composition map `T(c)=(2c1,2c2,c3,2c0)`, `T⁴=8I`; four-phase full branching ~16 vs length factor 8 contradicts positive-word count ⇒ no full binary multiset lifting.
  - D49-3 exact cyclic gap criterion on `{g1,g3}`; D50-1 exact four-letter segment criterion via N/T/S projections and gap data `(a_i, e_i)`: active A valid iff `(a=b,f=0)` or `(a=b+1,e=0)`, symmetric for B; verified `L≤6` 5964 pairs.
  - D50-2 zero-coordinate obstruction: infinite common-composition lifting must start all-positive.
  - D50-3 general `Bas_s(O_m^d)`: weighted single `ds`-cycle `T`, `T^{ds}=m^{ds-d+1}I`; full lifting impossible all `d>1`; critical restricted per-phase exponent `m^{1-(d-1)/(sd)}` (`8^{1/4}` for `Bas_2(O_2²)`).
  - D51-1 clean zero-tail template one-step only; D51-2 tail-support disjointness `t(s)+t(s')≤m`; D51-3 finite clean family reaches exponent `log84/log14=1.6789` just below `8^{1/4}=1.6818`, then second lift has 2812 signatures all tails ≥4 and 0 compatible pairs. Max compatible necklaces grow exponentially (`3,48,1683`).
  - Open: restricted lifting ≥critical exponent + conjugacy invariant, or subexponential/class-poor proof for `d>1`.

### 5.5 Open Route D / family items
- `D-A′` general M1/M2/L1; binary ≥4 states, `d≥3`, finite nontrivial rigid stabilizers.
- `D-intrans`: non-level-transitive pro-2 quotient cases.
- Basilica/Basilica-like branch: only `Bas_s(O_m^d)` with `d>1`; GS3/Hanoi/a3_094 separate type-richness/direct class-growth questions.
- No class-poor counterexample has been found in the entire Basilica-like campaign.

---

## 6. F8 finite-window track

- **Universal F8 refuted (G1p):** 8 explicit 3-state D3 two-reflection counterexamples pass the window.
- **Literal level-local `m=1` F8-H8 refuted (G1r)** by a 3-state A7 automaton (`E_cl=9`).
- Under global H8: root-kernel words length ≤8 vanish; only `K∩B_8=1` and `|B_8|≤|B_4(P)|²`; `π_m` need not be injective on `B_8`; safe R2 adds `E_P(B_8(P))≥17`.
- **G1s:** cyclic-section level-2 cycle-sum invariant; explicit global-H8 non-finite `m=2` window lifts with delayed kernel words length 9 and 11: A9 lift `E_P=16, |B_8|=12097, E_cl≥582`; PSL2(11) lift `E_P=8, |B_8|=718, E_cl≥74`. Branch is nonempty/non-tight; not a counterexample. Root pairs have infinite `F/N8`, so short-presentation criterion weak.
- G1-D′ closed for odd primes `m≥17` and proper T; certificates `m=11,13`.
- Open: repaired F8-H8 delayed/tight/E_P≤16 branches; F8-G2/G3 conditional casework.

---

## 7. Proof-indexed interesting findings

- **Basilica is type-poor in cycle types but class-exponential:** `T_B(R)=exp(o(R))` whereas `f_B(R)≥2^{R/8}`. This decisively separates cycle-type richness from conjugacy-class richness and explains why Route D `D-C` failed while T still holds for Basilica.
- **Conjugacy invariants must respect root-swap coboundaries:** abelianized section data fails under root-swapping conjugators (`ab~ba`); full cycle products `g0g1` are needed. This was the central error/correction D39/D40/D41 and the key to D42/D43/D44/D45/D47.
- **Matched-cost branching criterion (D43-5):** branching exponent `d` vs length factor `q`; exponential class growth iff `d≥q`; otherwise only `exp(Θ(R^{log d/log q}))`. Explains Fink-type bottlenecks and all successful lifting proofs.
- **p-Basilica family isomorphism facts:** odd single-ray `F_k≅B` for all odd k; `Bas_2(O_m)=G_m`; all `Bas_s(O_m)` d=1 exponential class growth; `d>1` forces synchronized global letters and weighted-cycle obstruction.
- **Exact finite-group/derived-length identities:** Basilica `ell(B_n)=ceil(2n/3)`, `δ_B(k)=floor(3k/2)+1`; binary a3 `ell(G_n)≥1+floor(n/2)`; λ exact through 12 for Basilica.
- **Route B structural laws:** universal length-18 law `r0` forces constant-fraction deficit of stable class limit vs free classes; first-failure/exact-depth bounds and kernel girth linear improvements; infinite-girth literature (Mishra) does not translate to fixed-level layer girth.
- **Finite-quotient screens:** 3-state binary trivial-rigid classification all VF/VS; ternary 2-state screens completely closed as polynomial or disqualified; no class-poor family found.

---

## 8. Where the proofs live

- Full chronological worklog with proof sketches: `docs/analytic_proof_worklog.md`.
- Authoritative statuses/open gates/corrections: `docs/proof_ledger.md` (§§ 1–10).
- Audit addenda: `docs/lemma_audit_2026-12-16.md`.
- Proof plan / lemma ladder: `docs/no_automata_survives_proof_plan.md`.
- Dashboard: `docs/no_automata_survives_dashboard.md`.
- Detailed agent reports (191 files): `docs/agent_routeA*`, `agent_routeB*`, `agent_routeC*`, `agent_routeD*`, `agent_g1*`, etc.; all concatenated in `FULL_INTERNAL_DOCS_DUMP.md`.
- Verification scripts: `scripts/`.
