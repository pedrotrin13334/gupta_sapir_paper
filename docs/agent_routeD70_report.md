# Route D70 report: critical-exponent audit, alternating-tail K-distinct chains, and weighted-cycle/tail obstruction for `Bas_2(O_2^2)` (2026-12-21)

Scope: single focused Route D70 agent on universal gate **U1**, target `G=Bas_2(O_2^2)` (and general `Bas_s(O_m^d)`, `d>1`), following D50/D51/D57 and auditing against D41/D49/D50/D52/D57/D65/D69. Work in `/home/pedro/Documents/code/geometry_cohomology_gap`; no shared doc, `main.tex`, or `ROUTE1.md` edited; only this report written. All computations were light, single-threaded exact Python reusing `/tmp/d57` modules (`core.py`, `invariants.py`, `lifts.py`, `sigcompat.py`); no GAP, no parallel processes; the one search that became heavy was stopped.

Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESIS**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **REFUTED**, **OPEN**.

## 0. Executive summary

1. **D70-1 (audit; PROVED).** The weighted-cycle map is `T(c_0,c_1,c_2,c_3)=(2c_1,2c_2,c_3,2c_0)`, `T^4=8I`, Perron eigenvalue `lambda=8^{1/4}=2^{3/4}`. For a fixed seed the correct one-phase comparison is `delta_k=log M_{k+1}/log M_k` against the **phase-specific** length factor `q_k=|T(c_k)|/|c_k|`, not against `lambda`. Over a four-phase cycle the geometric mean of the `q_k` is `lambda` and the critical total branching factor is `8`. Consequently the D57-4.2 sentence that the two length-8 rows `(2,4,1,1)`, `(1,4,2,1)` "exceed critical at the first phase" is misleading: their `delta_1=1.723 < q_1=15/8=1.875`, and **all five** D57 length-8 seeds have decreasing class density `sigma=log M/L` after one lift. D57's own two-phase budget `2.205<3.25` is correct. K-distinct counts (`17,132,516`; new `7,28,231,...`) are certified lower bounds on conjugacy classes; raw necklace/signature counts (D51 `14,84,105,2812`) are diagnostic and overcount (D51 clean 14 words collapse to 5 `K_12` values and 5 `G_4` classes).
2. **D70-2 (new alternating-tail K-distinct chain; COMPUTATIONAL / COMPUTATIONAL CERTIFICATE).** The best positive common-composition seed found is the K-max clique at `c_0=(1,1,2,4)` (7 of 13 `K_12` classes, all 28 unordered pairs including loops liftable). Exact all-lifts gives a K-distinct positive lifting chain
   `7 -> 28 -> 231` at lengths `8 -> 12 -> 22` (`c_1=(2,4,4,2)`, `c_2=(8,8,2,4)`), with densities `0.243 -> 0.278 -> 0.247` (the first two phases **increase** density over the seed's 0.243; two-phase branching `231 > 7^{22/8}`). At phase 3 (`c_3=(16,4,4,16)`, length 40) exact-compatible-signature-pair lifting certifies `>=5434` K-distinct classes with one representative per compatible signature pair, and fixed-seed random word representatives certify `>=13184` (`7 -> 28 -> 231 -> 13184`, density `0.237`). Thus alternating-tail families do avoid the D51 zero-tail/clean obstruction and keep near-critical density for three phases. However, a phase-4 sample of 80 K15 classes (up to 3 signature pairs x 2 word reps each) gives **0/3240** compatible pairs, with parent tail count distribution at `m=16`: `7:3, 8:7, 9:16, 10:34, 11:26, 12:53, 13:29, 14:11, 15:1` (170/180 signatures have `t>8`). This is the same tail-explosion mechanism as D51; the sample is **diagnostic**, not an all-representative proof.
3. **D70-3 (structural obstruction; PROVED partial).** Besides phase-specific density budgeting, the reusable obstruction is the **tail-sum edge cap** (quantitative D51-2): any compatible signature pair of length `m` needs `t(s)+t(t)<=m`; hence the compatibility graph is a subgraph of `{t_i+t_j<=m}`, and a family all of whose signatures have `t>m/2` has zero edges. Combined with `T^4=8I`, clean/zero-coordinate obstructions and the exact section-image theorem D57-1 (validity in `G` is pure abelianization, so the positive segment/tail obstruction is distortion-only), this gives a reusable screening/budget criterion for synchronized multi-coordinate lifting. No universal all-protocol subexponential upper bound and no iterable above-critical (or critical) K-distinct family is proved; signed-word, finite-index embedding, and `d>2` remain **OPEN**.
4. **Exact open remainder:** conjugacy growth of `Bas_2(O_2^2)` is still **OPEN**; the sharpest live positive-word question is whether the `(1,1,2,4)` K-chain's phase-4 tail explosion is universal across all representatives (would kill the best alternating-tail protocol), or a low-tail K15 subfamily survives. One next step is specified in Sec. 6.

## 1. Definitions, critical-exponent audit, and certification status (D70-1)

### 1.1 Composition map, Perron arithmetic, phase-specific length factors

Use the D49/D50/D57 generator convention `g_0=(1,g_1)sigma`, `g_1=(1,g_2)`, `g_2=(g_3,g_3)`, `g_3=(1,g_0)` and composition `c=(c_0,c_1,c_2,c_3)` counting letters `g_0,g_1,g_2,g_3` in positive words. For two positive words of common composition `c` and a root-fixing positive parent, reverse counting gives (D49-1, D57-1.6)
\[
T(c)=(2c_1,\;2c_2,\;c_3,\;2c_0),\qquad T^4=8I_4.
\tag{D70-1.1}
\]
The matrix is nonnegative irreducible, with characteristic polynomial `lambda^4=8`; its Perron eigenvalue is
\[
\lambda=8^{1/4}=2^{3/4}\approx1.68179283,\qquad
v=(1,\lambda/2,\lambda^2/4,\lambda^3/4)
\tag{D70-1.2}
\]
up to scale. For a seed `c` let `c_k=T^k c`, `L_k=|c_k|_1`, and for a K-distinct family of `M_k` classes at phase `k` define density `sigma_k=log M_k/L_k`. Along an iterable family `M_{k+1}<=M_k(M_k+1)/2`; writing `delta_k=log M_{k+1}/log M_k` (when `M_k>1`),
\[
\frac{\sigma_{k+1}}{\sigma_k}=\frac{\delta_k}{q_k},\qquad q_k=\frac{L_{k+1}}{L_k}.
\tag{D70-1.3}
\]
Thus the critical branching comparison at phase `k` is against `q_k`, the actual length factor of that phase; `lambda` is only the geometric mean over the four-cycle, `q_0q_1q_2q_3=8` because `L_{k+4}=8L_k`. Over an iterable four-phase cycle, to avoid geometric decay of density one needs `prod_{j=0}^3 delta_{k+j} >= 8`; a persistent strict inequality `>8` is impossible by the word-count bound (`M_k <= 4^{L_k}`; D49-2/D53-2, generalized by `T^{ds}=m^{ds-d+1}I`). Hence "meets or exceeds `8^{1/4}`" must be read as a **cycle-average** condition; a single phase with `delta_k>q_k` (or even `>lambda`) is only transient. For general `Bas_s(O_m^d)`, `T` is a single weighted `ds`-cycle with weights `m` except `d-1` unit steps, `T^{ds}=m^{ds-d+1}I`, and `lambda=m^{1-(d-1)/(ds)}`; the same phase-specific `q_k` audit applies.

### 1.2 Audit of D57-4.2 and D57-4.3

D57-4.2 compares the first-phase K-edge exponent `delta_1=log E/log M` to `lambda=1.6818`. Correcting to the actual `q_1`:

| composition `c_0` (`L_0=8`) | `c_1=T c_0` (`L_1`) | K nodes `M` | K edges `E` (incl. loops) | `delta_1` | `q_1=L_1/L_0` | `sigma_0 -> sigma_1` |
|---|---|---|---:|---:|---:|---|
| `(2,2,2,2)` | `(4,4,2,4)` (14) | 37 | 223 | 1.4975 | 1.750 | 0.4514 -> 0.3862 |
| `(2,3,2,1)` | `(6,4,1,4)` (15) | 28 | 286 | 1.6974 | 1.875 | 0.4165 -> 0.3771 |
| `(2,3,1,2)` | `(6,2,2,4)` (14) | 23 | 195 | 1.6817 | 1.750 | 0.3919 -> 0.3766 |
| `(2,4,1,1)` | `(8,2,1,4)` (15) | 17 | 132 | 1.7234 | 1.875 | 0.3542 -> 0.3255 |
| `(1,4,2,1)` | `(8,4,1,2)` (15) | 17 | 132 | 1.7234 | 1.875 | 0.3542 -> 0.3255 |

**All five length-8 seeds lose density after one lift.** The D57-4.3 chain `(2,4,1,1)`: `17 (L=8) -> 132 (L=15) -> 516 (L=26)` is K-certified and exact at K-level; densities are
`sigma = (0.3542, 0.3255, 0.2402)`, phase exponents `(1.7234, 1.2792)`, product `2.2046 < 26/8=3.25`. To recover the initial density by phase 4 (`L_4=64`, `T^4 c=8c`) would require `M_4 >= 17^8 = 6,975,757,441`; even full pair lifting from `M_2=516` gives at most `M_{3,max}=133386`, `M_{4,max}=8,895,979,191`, so **78.4% of the absolute maximal pair count in both remaining phases** would be needed. D57's statement that the first phase exceeds critical is superseded; its two-phase budget conclusion is correct.

### 1.3 K-certified versus raw counts (D41/D65/D69 audit)

`K_n` here is the D53-1/D57 invariant using full cycle products and abelianization, not the D41-refuted abelianized section tree. Two safe implications were used throughout:
- `K_n(u) != K_n(v) => u,v` nonconjugate in `G`; for a root-fixing parent, distinct unordered child `K_n` multisets yield distinct parent `K_{n+1}`. Common-composition parents have `#g_0=2c_1` even, so they are root-fixing. Thus each compatible unordered pair of `K_n` classes certifies one distinct parent `K_{n+1}` class.
- Raw cyclic-word/necklace/signature counts do **not** certify conjugacy classes and can overcount arbitrarily. D57-3 shows the D51 clean family of 14 cyclic words has only 5 `K_{12}` values (same partition as `G_4` classes). Recomputing the K-distinct clean transition gives `5 -> 15 -> 111` then a sampled phase-3 graph with 0 edges (lengths `8 -> 14 -> 24 -> 40`, densities `0.201 -> 0.193 -> 0.196 -> collapse`); the raw D51 exponent `log 84/log 14 = 1.6789` is not a class count, and the K-level first exponent `log15/log5=1.6826` is still below `q_1=14/8=1.75`.
- Raw compatible-family maxima and K-distinct maxima differ sharply: at `(1,1,1,1)`, D51 raw maximum 3 versus K max clique 2; at `(2,2,2,2)`, D51 raw maximum 48 versus K max clique 16 (37 K nodes, 223 K edges incl. 16 loops). At `(2,4,1,1)`, K max clique is 12 of 17.

No asymptotic conclusion may be drawn from finite K counts (D65/D69 warnings); they are finite certificates/lower bounds only.

## 2. Alternating-tail and multi-phase K-distinct protocols (D70-2)

### 2.1 Small exact scans and max-K-clique seeds

All-positive compositions were scanned for K-distinct first-phase density increase using the D50-1 signature criterion with full-cycle-product `K_n` nodes and unordered pairs including loops:
- Lengths `4..7`: no composition has `delta_1>q_1` (exhaustive all-positive scan; exact K depth `L+3`).
- Length `8` (35 all-positive compositions, depth 12): using all K nodes, only `(1,1,1,5)`, `(1,2,1,4)`, `(1,3,1,3)` have `delta_1>q_1` (all with small K counts); using the K max clique as seed, 11 compositions have clique exponent `delta_1>q_1`. The strongest are `(2,3,1,2)` clique 17/23 with 153 edges (`q_1=1.75`), `(2,2,2,2)` clique 16/37 with 136 edges, `(1,3,2,2)` clique 13/19 with 91 edges, and `(1,1,2,4)` clique 7/13 with 28 edges.

Exact all-word-lift two-phase tests for the small density-increasing cliques `(1,1,1,5)` (`4->9->15`), `(1,2,1,4)` (`5->15->22`), `(1,3,1,3)` (`7->27->44`), `(2,1,1,4)` (`7->28->73`), `(1,1,2,4)` (`7->28->231`) show all phase-2 densities collapse except `(1,1,2,4)`. Sampled one-representative-per-signature-pair tests for the larger clique seeds `(2,3,1,2)` (`17->153->244`), `(2,2,2,2)` (`16->136->1455`), `(1,3,2,2)` (`13->91->1266`), `(2,2,1,3)` (`11->66->107`) also drop in density by phase 2 (`(2,2,2,2)`: `0.347 -> 0.351 -> 0.304`; `(2,3,1,2)`: `0.354 -> 0.359 -> 0.229`). These counts are K-certified where actual lifts are generated, but the one-rep choices are sampling bounds, not exact maxima.

### 2.2 The `(1,1,2,4)` alternating-tail chain

Seed: `c_0=(1,1,2,4)`, `L_0=8`; K-max clique of 7 `K_{12}` classes (all 28 pairs incl. loops have compatible reps). Phase compositions and lengths:
\[
\begin{array}{c|c|c}
k & c_k=T^k c_0 & L_k\\ \hline
0 &(1,1,2,4)&8\\
1 &(2,4,4,2)&12\\
2 &(8,8,2,4)&22\\
3 &(16,4,4,16)&40\\
4 &(8,8,16,32)&64
\end{array}
\]
Results:
- **Phase 1 (exact all word lifts):** 28 distinct `K_{13}` parent classes (all 28 clique pairs, including loops, lift; 1455 parent words at `c_1`). Density `log28/12=0.2777`, up from `log7/8=0.2432`.
- **Phase 2 (exact signature-pair graph over the 28 classes, using all 1455 parent words; K-certified):** 231 unordered compatible pairs among the 28 `K_{13}` classes, hence 231 distinct `K_{14}` parent classes at `c_2` (`L=22`). Density `log231/22=0.2474`; two-phase branching `231 > 7^{22/8}=211.0`. This **avoids** both D51 tail-disjointness collapse (tails at `c_2` have length `m=c_{2,3}=4`, distribution `0:16,1:83,2:279,3:445,4:210` over sampled parent signatures) and clean-template failure.
- **Phase 3 (K-certified lower bounds at `c_3`, `L=40`, `m=16`):** using every compatible signature pair of the `c_2` classes with one fixed word representative per signature pair gives 2437 signature pairs and **>=5434** distinct `K_{15}` classes (`sigma=0.2150`). With fixed-seed random word representatives: 1 rep gives 7549; 4 reps per signature pair gives **>=13184** (`sigma=0.2372`). These counts rely on the proved D50-1 signature criterion to guarantee a positive parent word for each compatible signature pair (exhaustive all-word representatives were not run).
- **Phase 4 (diagnostic sample):** from 80 sampled `K_{15}` classes (up to 3 signature pairs x 2 word reps per class, seed 20261221), the parent signatures at `c_3` (`m=16` gaps) have tail counts `t=7..15`, distribution `7:3, 8:7, 9:16, 10:34, 11:26, 12:53, 13:29, 14:11, 15:1`. Pairwise compatibility among these 80 nodes gives **0/3240**. By D51-2, any two signatures with `t>8` are rigorously incompatible; 170/180 sampled signatures have `t>8`, leaving only 10 signatures with `t<=8`. The zero is not an all-representative exclusion, but it is the D51/D57 tail-explosion signature again.
- **Recovery budget:** to match initial density from `M_0=7` by phase 4 (`L_4=64`) requires `M_4>=7^8=5,764,801`. Maximum pair lifting from `M_3` gives `M_4,max=M_3(M_3+1)/2`: fractions needed are `39.0%` at `M_3=5434`, `20.2%` at `7549`, and only `6.6%` at `13184`. Thus the phase-3 K-chain remains potentially recoverable in count, but the sampled phase-4 compatibility is zero, so no asymptotic conclusion follows.

### 2.3 Zero-tail/clean diagnostic checks and D51-1 scope clarification

- **D51-1 proof scope (audit).** As proved, D51-1 says a valid lift of a zero-tail pair with `c_1>0` is either nonzero-tail or zero-tail **nonclean** (some N-block starts with `g_0`), so the *clean* condition cannot persist two lifts. It does not by itself forbid finite alternating/zero-tail nonclean chains; the D51 headline "zero-tail lifting cannot iterate indefinitely" is stronger than the written proof.
- **Computational checks (diagnostic):** (i) The clean K-chain `5->15->111` has a sampled phase-3 graph with 0 edges. (ii) Exhaustive lifting of all all-positive zero-tail necklaces of lengths 4, 5, 6 produced 954 zero-tail parent words (lengths 7..11); exhaustive compatibility among those parents grouped by `(length, c_3)` gave 0 zero-tail second-generation lifts. This supports finite termination for small seeds but is not an all-length proof. All counts are raw cyclic words except where K values were used; they are diagnostics, not conjugacy lower bounds.

## 3. Structural upper-bound attempt and reusable obstruction (D70-3)

### 3.1 PROVED lemmas

**Lemma D70-3a (phase-cycle density budget; PROVED).** For a common-composition positive lifting protocol with K-distinct counts `M_k` and lengths `L_k=|T^k c|`,
`sigma_{k+1}/sigma_k = delta_k/q_k`, `sigma_k=log M_k/L_k`, `delta_k=log M_{k+1}/log M_k`, `q_k=L_{k+1}/L_k`. Over four phases `prod q_k=8`; an iterable protocol can be exponential only if `limsup sigma_k>0`; a single phase with `delta_k<q_k` loses density, and `prod_{j=0}^3 delta_{k+j}<8` loses a fixed density factor per cycle. `prod delta>8` over every cycle contradicts `M_k<=4^{L_k}` and cannot iterate. For general `Bas_s(O_m^d)`, replace `T^4` by `T^{ds}=m^{ds-d+1}I` and `lambda` by `m^{1-(d-1)/(ds)}`. ∎

**Lemma D70-3b (tail-sum edge cap; PROVED, quantitative D51-2).** Let a phase family have `M` signatures of length `m` (number of `g_3` gaps) with tail counts `t_1,...,t_M` (number of gaps with a nonzero trailing N-run). Every compatible pair `(i,j)` — including a loop `i=j` — has `t_i+t_j<=m` after their aligning shift, and `t` is rotation-invariant. Hence the compatibility graph has at most
\[
E\le \sum_{1\le i\le j\le M}\mathbf 1[t_i+t_j\le m]
\tag{D70-3.1}
\]
edges. In particular, if all `t_i>m/2` then `E=0`; if `R` signatures have `t_i>m/2` and `M-R` have `t_i<=m/2`, then every edge has at least one endpoint among the `M-R` low-tail nodes, so `E <= (M-R)M - (M-R)(M-R-1)/2` (loops included adjust similarly). ∎

**Lemma D70-3c (weighted-cycle + clean/zero-coordinate constraints; PROVED).** Combining D50-2 and D51-1 with Lemma D70-3a: any infinite common-composition positive lifting protocol must have all four coordinates positive at every phase (`T` cycles zeros to `c_1=0` within at most four phases, where only pure-`g_3` lifts exist); a lift of a zero-tail pair with `c_1>0` is never clean (D51-1), so clean behavior from clean children cannot persist; and if a phase's parent signatures all fall in `t>m/2`, the next phase has zero edges by Lemma D70-3b. Thus any surviving common-composition protocol must be strictly all-positive, cannot repeat the clean template, and must repeatedly keep a positive fraction of signatures with `t<=m/2` while satisfying `prod delta >=8` over every four-phase cycle. ∎

**Lemma D70-3d (scope separation; PROVED under D57-1 weak-branch literature hypothesis).** For `G=Bas_2(O_m^d)` the root-stabilizer section image is the pure abelianization code `{[u_k]_{1,j}` independent of `k`}`, so positive-word segment/tail conditions (D50-1, D51, and the tail cap above) are restrictions on positive representatives/word length, not on existence of a parent in `G`. Any negative result from these lemmas does not apply to signed/commutator representatives. ∎

### 3.2 What is NOT proved, and the sharp general obstruction statement

- No universal upper bound `M_{k+1}=o(M_k^{q_k})` or subexponential conjugacy upper bound is proved for positive protocols; D51 already found exponentially growing raw compatible families at fixed compositions, and the `(1,1,2,4)` K-chain proves that K-distinct alternating-tail families can survive three lifts near critical density. The obstruction is at present a **screening criterion** (D70-3a-c): phase-specific budgets + tail-support edge cap + K-certification, not a closure theorem.
- The sharpest reusable criterion is therefore: *For any synchronized multi-coordinate weighted-cycle recursion, compute the Perron cycle and the actual phase length factors `q_k`; count child classes only by a certified conjugacy invariant (`K_n` or finite quotient); before lifting, inspect the tail/defect support distribution and apply the tail-sum cap; any phase with all supports `>m/2` kills the next phase, and any four-cycle product of branching exponents `<8` is subcritical.* It applies verbatim to general `d>1` with the `ds`-cycle `T` and to other branching/product protocols, but proving that every positive family eventually violates one of the conditions remains **OPEN**.
- D70 does not decide whether a signed-word protocol using arbitrary `G`-parents (D57-1) can have linear distortion; it does not close the finite-index embedded case `N hookrightarrow B_0^r` (D57-2b) or the gap `C^m<=psi(N)` versus `C^m<=psi(C)` (D57-2c); and it does not rule out `d>2`.

## 4. Cross-route transfer implications

1. **All multi-phase lifting budgets (Routes B/C/D, U2/U3):** Use D70-3a: compare each phase's class branching to its actual length factor `q_k`, not to a global Perron `lambda`. D57-4.2 and any similar single-phase "above `8^{1/4}`" claim must be read as transient unless the four-phase product reaches 8. This applies to D53/D56/D65/D69 budgets.
2. **Tail/defect support cap as a universal pruning rule:** D70-3b is the support-count analogue of the D69 burst-defect DFA: before expensive lifting, kill classes whose support count exceeds half the available gaps/positions, and prune by pairwise disjointness. It directly transfers to Route C-MH2b tree-aligned product cubes, Route B kernel product sums, and U2 GS3/Hanoi zero-block families.
3. **Certified finite chains must be K/class-certified:** D70-2's `(1,1,2,4)` chain and the audit of D51 clean 14->5 reinforce D65/D69 warnings: raw signature/necklace maxima and one-representative zero-edge checks are not theorems. The new chain is a reusable exact testbed for testing any proposed all-level `K_n`/defect invariant.
4. **No quotient/finite-index shortcut:** D52 remains intact (all proper quotients of `Bas_2(O_2^2)` virtually nilpotent); D57-1/D70-3d says positive obstructions are distortion-only, so Route D progress on U1 requires either a genuine distortion theorem for `psi^{-1}` or the open finite-index embedding resolution, not another positive-signature screen.

## 5. Adversarial audit

- **Critical exponent:** D70-1's phase-specific `q_k` correction is exact; `T^4=8I` and `lambda^4=8`. No prior D57 conclusion about the two-phase budget is overturned; only the single-phase "above critical" phrasing is corrected.
- **K invariant:** all K computations used D53-1 full cycle products and abelianization (D57 implementation), not the D41-refuted abelianized tree. Distinct `K_n` values are sufficient, never necessary, for nonconjugacy.
- **Parent root-fixing:** common-composition parents have `#g_0=2c_1` even, so all parents used for K-lifting are root-fixing; distinct unordered child K-class pairs yield distinct parent `K_{n+1}` values. Sampled counts (7549/13184/phase-4 zero) are lower bounds/diagnostics, not exhaustive maxima.
- **Tail counts:** D51-2 is a pairwise necessary condition after an aligning shift; it does not by itself bound multi-node families globally. The tail-sum edge cap D70-3b is valid as an upper bound on compatible pairs but can be loose when only some nodes have low tails.
- **D57-1 hypothesis:** the full section-image theorem uses weak regular branching over `G'` (Petschick-Rajeev literature hypothesis); the abelianized lattice statement is unconditional. The separation of positive-word obstructions from `G`-validity relies on this hypothesis.
- **No overclaim:** no exponential conjugacy lower bound, no class-poor/subexponential upper bound, no virtual solvability, and no `d>2` resolution is proved. The `(1,1,2,4)` phase-4 sample zero is diagnostic and could change with exhaustive representatives.

## 6. Exact open remainder and next step

1. **Decide conjugacy growth of `Bas_2(O_2^2)`** (`OPEN`): either construct an iterable K-distinct family whose four-phase branching product meets the length cycle budget (>=8, while remaining compatible with `4^L`), or prove a subexponential/class-poor upper bound for all protocols.
2. **Positive common-composition protocol** (`OPEN`): D70-2 shows alternating-tail K-distinct families can survive three lifts (`7->28->231->>=5434/13184`) and avoid the clean obstruction, but the best seed's sampled phase 4 collapses via tail explosion. Need exhaustive phase-3/4 all-representative computation or a structural tail lower bound.
3. **Signed/arbitrary `G`-parent protocol** (`OPEN`): by D57-1 validity is abelianization equality; need a word-length distortion bound or lower bound for `psi^{-1}`. Positive-word criteria do not apply.
4. **Finite-index embedding** (`OPEN`): `N hookrightarrow B_0^r` (D57-2b) and the gap `C^m<=psi(N)` versus branching over `C` (D57-2c) remain unresolved.
5. **General `Bas_s(O_m^d)`, `d>1`** (`OPEN`): the `ds`-cycle critical exponent `m^{1-(d-1)/(ds)}`, phase-specific budget (D70-3a) and tail cap (D70-3b) transfer, but no construction or universal upper bound is proved; no reduction of `d>2` to `d=2`.

**One next step:** For the `(1,1,2,4)` K-chain at `c_2=(8,8,2,4) -> c_3=(16,4,4,16)`, prove or refute a parent tail lower bound (or run an exhaustive K-distinct phase-4 compatibility check only on the K15 classes that admit a signature with `t<=m/2=8`; D70-3b rigorously kills all pairs among classes whose signatures all have `t>8`). If the phase-4 graph is empty under all representatives, this closes the strongest known alternating-tail positive protocol and pins the obstruction to tail propagation; if it is nonempty, extend the surviving low-tail K-subfamily and compute its four-phase branching product against D70-3a.

## 7. Reproducibility note

All computations used exact single-threaded Python under `/tmp` importing `/tmp/d57` (`core.py`, `invariants.py`, `lifts.py`, `sigcompat.py`); key scripts written this tick: `/tmp/d70_scan.py`, `/tmp/d70_scan8.py`, `/tmp/d70_kclique_scan.py`, `/tmp/d70_clean.py`, `/tmp/d70_clean4.py`, `/tmp/d70_zt_gen.py`, `/tmp/d70_clique_lift.py`, `/tmp/d70_1124_phase2.py`, `/tmp/d70_1124_phase3b.py`, `/tmp/d70_1124_phase3c.py`, `/tmp/d70_1124_phase4.py`, `/tmp/d70_clique_sampler.py`. No shared docs edited.
