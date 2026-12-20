# Route D57 report: exact root-stabilizer section image, finite-index reductions, and K-distinct lifting audit for `Bas_s(O_m^d)` with `d>1` (2026-12-20)

Scope: focused Route D task D57 advancing unresolved probe **U1** (`Bas_s(O_m^d)`, especially `G=Bas_2(O_2^2)`) toward universal gate **D-C′**. Read `route_recovery_plan_2026-12-20` (U1), D49–D53, and `cross_route_transfer_matrix`; also D41/D44/D48/D56 for conventions/audit. No shared doc edited; only this report was written. All computations light, exact, single-threaded Python in `/tmp/d57`; no heavy GAP/BFS; no parallel agents.

Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESIS**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **OBSTRUCTION**, **OPEN/GOAL**.

## 0. Headline

1. **D57-1 (PROVED UNDER LITERATURE HYPOTHESIS; general `s=2, m, d`): exact section-image theorem.** For `G=Bas_2(O_m^d)`, root degree is `m` (so for `Bas_2(O_2^2)` it is **2**, not 4; 4 is the number of generators `ds=4`). In the abelianization `G^{ab}≅Z^{2d}`, the root-stabilizer section image is exactly
   \[
   \psi(\operatorname{St}_G(1))
   =\Bigl\{(u_0,\ldots,u_{m-1})\in G^m:
   [u_k]_{1,j}\ \text{is independent of }k\text{ for every }j=0,\ldots,d-1\Bigr\}. \tag{D57-1.1}
   \]
   Its abelianized lattice has rank `dm+d=2dm-d(m-1)` and is saturated. Combined with weak regular branching over `G'` (Petschick–Rajeev), this proves that validity of a section tuple is a **pure abelianization code**, not a positive-word language constraint. Consequently D50–D51 segment/tail restrictions concern distortion of positive representatives only.

2. **D57-2 (PROVED reductions).** `G=Bas_2(O_2^2)`.
   - If any finite-index subgroup `H≤G` has exponential conjugacy growth, then `G` does. Thus the finite-index search is safe for a positive proof and cannot evade a class-poor bound on `G`.
   - If any finite-index `H≤G` surjects onto a non-virtually-nilpotent `Q` (in particular the Basilica group), then D52 reduces the situation to a single open alternative: either a nontrivial `G`-normal core (impossible by D52), or a finite-index normal subgroup `N◁G` embeds into a finite direct product `Q_0^r` of finite-index subgroups of `Q`. The quotient route is not closed in this embedded case.
   - For every finite-index normal `N◁G`, there is a finite-index subgroup `C≤G'∩N` with `C^m≤ψ(N∩St_G(1))` (one-sided branch maps `τ_k:G'→G'`). This is only branching into `N`, not into `C`; it does not make `N` regularly branch.
   - Any `K≤G` with `K^m≤ψ(K)` has `[K]=0` in `G^{ab}`; in particular no finite-index subgroup of `G` can be regularly branch over itself.

3. **D57-3 (COMPUTATIONAL CERTIFICATE / COMPUTATIONAL).** The genuine D53 full-cycle-product invariant `K_n` separates at least `4, 10, 20, 44, 92, 207, 478, 1122` conjugacy classes among all positive words of lengths `1`,…,`8` (the last is a lower bound at `K_{13}`). This is a finite certificate only. Exact finite quotients: `|G_3|=64`, `k(G_3)=16`; `|G_4|=4096`, `k(G_4)=124`. Finite quotient and `K_n` screens also show severe conjugacy collapse of cyclic-word counts: e.g. at composition `(2,2,2,2)`, 318 necklaces give only `19` `G_4`-classes and `37` `K_{12}`-values; the D51 14-word clean family gives only `5` `K_{12}`-values and `5` `G_4`-classes (same partition).

4. **D57-4 (COMPUTATIONAL / OBSTRUCTION).** Audited restricted lifting on K-distinct classes:
   - At length 8, composition `(2,4,1,1)` gives `M=17` `K`-distinct classes and `132` realizable unordered K-pairs (`δ_1=log132/log17≈1.724`, just above `8^{1/4}=1.6818`); `(2,3,2,1)` gives `28→286` (`δ≈1.697`); `(2,2,2,2)` gives `37→223` (`δ≈1.497`).
   - For `(2,4,1,1)`, an **exhaustive all-lifts** pass gives `132` distinct `K_{13}` parents with `6300` parent words, and `516` K-distinct second lifts among 132 K-nodes, so there is an exact K-distinct two-phase chain `17→132→516` at lengths `8→15→26`. However the second branching exponent drops to `δ_2=log516/log132≈1.279`, and the two-phase log-exponent multiplier `2.205` is below the length factor `26/8=3.25`.
   - At the next phase (`length26`, composition `(4,2,4,16)`), one representative per each of the 516 `K_{14}` values gives 0 compatible pairs. This is **diagnostic only**: alternate representatives in the same `K_{14}` classes were not exhausted. No all-level iterable protocol is proved.
   - No exponential-growth proof and no class-poor/subexponential upper bound are obtained for `G`. `G` remains OPEN.

## 1. D57-1: exact section-image theorem for `Bas_2(O_m^d)`

### 1.1 Root degree and coordinate convention

Let `G=Bas_2(O_m^d)` (`m≥2`, `d≥1`). It has `2d` generators `x_{0,j},x_{1,j}` (`0≤j<d`), root degree **`m`**, and first-level sections indexed `0,…,m-1`. In the coordinate convention matching D49 (nonidentity section in the last coordinate), the recursions are
\[
x_{0,0}=(1,\ldots,1,x_{1,d-1})\sigma_m,\qquad
x_{1,j}=(1,\ldots,1,x_{0,j}),
\]
\[
x_{0,j}=(\underbrace{x_{1,j-1},\ldots,x_{1,j-1}}_{m})\quad(j\ge1), \tag{D57-1.2}
\]
where `σ_m` is the `m`-cycle on root coordinates. For `m=2,d=2` and
`x_{0,0}=g_0,x_{1,1}=g_1,x_{0,1}=g_2,x_{1,0}=g_3`, this is exactly
\[
g_0=(1,g_1)\sigma,\quad g_1=(1,g_2),\quad g_2=(g_3,g_3),\quad g_3=(1,g_0)
\]
of D49. Thus `[G:St_G(1)]=m` (index 2 for `G`), and **the root degree of `Bas_2(O_2^2)` is 2, not 4**; `g_0` is the only generator with nontrivial root permutation. This corrects the tentative "degree 4" in the task prompt.

### 1.2 Abelianization and Schreier generators

By the literature construction, `G^{ab}≅Z^{2d}=Z^{ds}` (`s=2`), freely generated by the `x_{i,j}`. Write `[u]_{i,j}` for the corresponding abelian coordinates.

Let `σ_m` be generated by `x_{0,0}`. A Schreier transversal for `St_G(1)` is `{1,x_{0,0},…,x_{0,0}^{m-1}}`. Since every generator except `x_{0,0}` is root-fixing, `St_G(1)` is generated by
\[
x_{0,0}^{m},\qquad x_{0,0}^{r}\,y\,x_{0,0}^{-r}
\quad(0\le r<m,\ y\in\{x_{1,j}:0\le j<d\}\cup\{x_{0,j}:1\le j<d\}). \tag{D57-1.3}
\]

For root-fixing `g` and `h=(x_{0,0})^r`, the wreath conjugation formula gives
\[
(hyh^{-1})_{\rho_h(z)}=h_{\rho_y(z)}\,y_z\,h_z^{-1}.
\]
Hence in abelianization, conjugation by `h` only **permutes coordinates**:
\[
[(hyh^{-1})_{\rho_h(z)}]=[y_z]. \tag{D57-1.4}
\]

Compute the abelianized section tuples of the pieces in (D57-1.3).

- For `y=x_{1,j}`: its only nontrivial section is `x_{0,j}` in coordinate `m-1`. Conjugating by `x_{0,0}^r` and cyclically shifting coordinates gives `e_{0,j}` in any single coordinate `k`. Thus the generated lattice contains every `e_{0,j}` independently in every coordinate `k` (`md` independent vectors).
- For `y=x_{0,j}` (`j≥1`): all `m` sections equal `x_{1,j-1}`, so its tuple is the diagonal vector `(e_{1,j-1},…,e_{1,j-1})`. This gives the `d-1` diagonal vectors for `j'=0,…,d-2`.
- For `x_{0,0}^{m}`: each section is conjugate to `x_{1,d-1}` (the nonidentity section is cycled through all coordinates and conjugated), so its section tuple is `(e_{1,d-1},…,e_{1,d-1})`. This gives the last diagonal vector.

Therefore the abelianized image `L_ab` is exactly the saturated lattice
\[
L_{\rm ab}=\Bigl\{(v^{(0)},\ldots,v^{(m-1)})\in(\mathbb Z^{2d})^m:
v^{(k)}_{1,j}\ \text{independent of }k,\ \forall j\Bigr\}. \tag{D57-1.5}
\]
It has basis the `md` singly-supported `e_{0,j}^{(k)}` plus the `d` diagonal `e_{1,j}^{\rm diag}`, hence rank `md+d=d(m+1)=2dm-d(m-1)`. For `m=2,d=2`, rank is `6` in `Z^8`, recovering D49-1.

### 1.3 Full preimage via weak regular branching

By Petschick–Rajeev, `G=Bas_2(O_m^d)` is weakly regular branch over `G'` for all `m,d` in range: `(G')^m⊆ψ(St_{G'}(1))⊆L:=ψ(St_G(1))`. Consider the abelianization map `π:G^m→(G^{ab})^m`. It sends `L` onto `L_ab` by (D57-1.5). For any tuple `u∈G^m` with `π(u)∈L_ab`, choose `ℓ∈L` with `π(u)=π(ℓ)`; then `uℓ^{-1}∈ker π=(G')^m⊆L`, so `u∈L`. This proves (D57-1.1).

**Theorem D57-1 (PROVED under weak-branch literature hypothesis).** For every `m≥2,d≥1`, an arbitrary tuple `(u_0,…,u_{m-1})∈G^m` is the first-level section tuple of a unique element of `St_G(1)` iff the `d` coordinates `[u_k]_{1,j}` are independent of `k`. ∎

### 1.4 Parent abelianization and branch-subgroup obstruction

Let `h∈St_G(1)` have sections `u_0,…,u_{m-1}`. Counting reverse generator emissions (or applying the generator types) gives
\[
[h]_{0,0}=\sum_{k=0}^{m-1}[u_k]_{1,d-1},\qquad
[h]_{0,j}=[u_0]_{1,j-1}\ (j\ge1),
\]
\[
[h]_{1,j}=\sum_{k=0}^{m-1}[u_k]_{0,j}\quad(0\le j<d), \tag{D57-1.6}
\]
where the middle term is well-defined on `St_G(1)` because `[u_k]_{1,j-1}` is common to all `k`. For `m=2,d=2` this is equivalent to D49-1's
`[h]=(2[u]_1,[u]_2+[v]_2,[u]_3,[u]_0+[v]_0)` in D49's generator order.

**Corollary D57-1a (PROVED; generalizes D49-1).** If `K≤G` satisfies `K^m≤ψ(K∩St_G(1))`, then `[K]=0` in `G^{ab}`.

*Proof.* Fix `x∈K`. For each coordinate `k`, put `x` in slot `k` and `1` elsewhere; by hypothesis this tuple is `ψ(h)` for some `h∈K`. The equality constraints in (D57-1.1) force `[x]_{1,j}=0` for all `j`. Applying the same argument to the element `h∈K`, the constraint on its own section tuple forces `[h]_{1,j}=0`, and (D57-1.6) then gives `[x]_{0,j}=0` for all `j` (all other sections are `1`). Hence `[x]=0`. ∎

In particular, if `K≤G` has finite index then its image in `G^{ab}=Z^{2d}` has rank `2d≠0`, so `K^m≤ψ(K)` is impossible. D49-1's conclusion extends to all `m,d` and all `s=2`.

**Consequence for D49–D51.** The segment/tail criteria of D50–D51 are criteria for compatible **positive section words** and remain valid in that setting. They are not an obstruction to section existence in general: by D57-1, once `[u_k]_{1,j}` agree, a parent exists in `G`; only its word length (distortion of `ψ^{-1}`) can obstruct a matched-cost lifting argument. In particular, commutator or signed-word representatives are not covered by the positive-zero-coordinate/tail obstructions.

## 2. D57-2: finite-index subgroup and quotient transfer

Let `G=Bas_2(O_2^2)`. The results below hold for any binary `m=2` weakly branch group with D52; the `m`-version is immediate.

### 2.1 Conjugacy-growth transfer from finite-index subgroups — PROVED

**Lemma D57-2a.** Let `H≤G` have finite index. If `H` has exponential conjugacy growth (with respect to any finite generating set of `H`), then `G` has exponential conjugacy growth.

*Proof.* Let `N=core_G(H)=∩_{g∈G}gHg^{-1}◁G`; it has finite index. Word metrics on `G` and `N` are bi-Lipschitz up to constants because `N` is finite index. Conjugation by a fixed coset representative identifies `H`-conjugacy classes in the finitely many cosets of `N` in `H` (up to bounded length shift). Hence some coset contributes exponentially many `H`-classes in `N`. Each `H`-class in `N` splits into at most `[H:N]` `N`-classes, so `N` has exponentially many `N`-conjugacy classes in balls. Since `N◁G`, each `G`-conjugacy class in `N` is a union of at most `[G:N]` `N`-classes (conjugation by the finitely many cosets). Hence `G` has exponentially many `G`-classes in balls. ∎

Consequence: a positive proof through any finite-index subgroup suffices; conversely, if `G` were class-poor/subexponential then no finite-index subgroup could have exponential class growth.

### 2.2 Quotient transfer and the exact embedded alternative — PROVED reduction

Suppose `φ:H→Q` is a surjection from a finite-index subgroup `H≤G` onto a finitely generated group `Q` that is not virtually nilpotent. For example `Q` could be the Basilica group. Let `N=core_G(H)` and `Q_0=φ(N)◁Q`; `Q_0` has finite index in `Q` and is also not virtually nilpotent (if a finite-index subgroup of `Q` were virtually nilpotent, so would `Q`). Let `L=ker(φ|_N)◁N`. Since `N◁G` and `[G:N]<∞`, the conjugates `L^g` (`g∈G`) fall into finitely many distinct groups; thus
\[
L_G:=\bigcap_{g\in G}L^g
\]
is the intersection of finitely many conjugates of `N`-normal subgroups, is normal in `G`, and `N/L_G` embeds into `∏_{g\in G/N} N/L^g`, a finite direct product whose every factor is isomorphic to `Q_0`.

- If `L_G≠1`, then `G/L_G` is a proper quotient of `G`; D52 makes it virtually nilpotent, hence its subgroup `N/L_G` is virtually nilpotent. But `N/L_G` projects onto `Q_0`, contradicting that `Q_0` is not virtually nilpotent. Therefore `L_G=1`.
- Hence `L=1`, and `N` embeds into `Q_0^r` (`r≤[G:N]`).

**Lemma D57-2b (PROVED reduction).** For every finite-index `H≤G` and every non-virtually-nilpotent quotient `H↠Q`, either `G` has a proper quotient that is not virtually nilpotent (impossible by D52), or a finite-index normal subgroup `N◁G` injects into a finite direct product of finite-index subgroups of `Q`. In particular, a Basilica quotient of `H` forces `N↪B_0^r` for a finite-index subgroup `B_0≤B`. ∎

This does **not** rule out the embedded alternative. For `Q=B` (Basilica) and `r≥2`, even rational abelianization ranks do not separate the two sides: `N` has abelianization rank `4` (finite-index subgroups of `G` have rank at least `4` by transfer), while `B_0^r` can have rank at least `2r`. No theorem available here forbids a finite-index branch-like subgroup of `G` from embedding into a product of Basílicas. This is a genuine remaining case.

### 2.3 One-sided branch maps inside finite-index normal subgroups — PROVED

For `G` with root degree `2` (or `m` generally), define for `x∈G'` the unique elements `τ_k(x)∈St_{G'}(1)` by
\[
\psi(\tau_0(x))=(x,1),\qquad \psi(\tau_1(x))=(1,x) \tag{D57-2.1}
\]
(existing because `G'×G'≤ψ(St_{G'}(1))`), and in general `ψ(τ_k(x))` is `x` in coordinate `k`, `1` elsewhere. The maps `τ_k:G'→G'` are injective homomorphisms; they have commuting images in `St_{G'}(1)` because root-fixing sections multiply coordinatewise. They land in `G'` by (D57-1.6): all abelian section coordinates of `x∈G'` are zero, so `τ_k(x)` has zero abelianization.

**Lemma D57-2c.** Let `N◁G` have finite index. Set `N'=N∩G'`, which has finite index in `G'`, and
\[
C=N'\cap\bigcap_{k=0}^{m-1}\tau_k^{-1}(N').
\]
Then `C` has finite index in `G'`, `C≤N`, and `C^m≤ψ(N∩St_G(1))` (coordinatewise: for every `x_0,…,x_{m-1}∈C`, the element `∏_k τ_k(x_k)` lies in `N` and has sections `(x_0,…,x_{m-1})`).

*Proof.* Each `τ_k^{-1}(N')` has finite index in `G'` because `[G':N']<∞`; the intersection is finite index. For `x_k∈C`, `τ_k(x_k)∈N'⊂N`, so their product lies in `N`; root-fixing section multiplication gives the tuple. ∎

**Limitation.** Lemma D57-2c puts branching into `N`, not into `C`: it gives `C^m≤ψ(N∩St)`, while regular branching over `C` would need `C^m≤ψ(C∩St)`. The parent elements `∏τ_k(x_k)` need not belong to `C`. Thus this does not prove `N` weakly regular branch over a finite-index subgroup of `G'`, and does not by itself make D52's quotient theorem apply to `N`. This is the exact structural gap on the subgroup side.

## 3. D57-3: K-invariant and finite-quotient computations

### 3.1 Implementation and conjugacy safety

Computations implement the D53-1 invariant with **full cycle products**:

- `K_1(w)=([ρ_w]_{S_2},v(w))`, where `ρ_w∈S_2` is the root permutation class and `v(w)∈Z^4` is the abelianization, computed as composition for positive words.
- For `n≥2`, `K_n(w)` appends the multiset of `(|O|,K_{n-1}(C_O(w)))` over root cycles `O`, where `C_O` is the full product of sections around `O`. For a root-fixing word this is the unordered pair of `K_{n-1}`-values of its two sections; for a root-swapping word it is the single length-2 cycle product `g_1g_0`.
- No abelianized leaf tree is used; this respects D41 (`ab~ba` has equal cycle product, whereas their abelianized section trees differ).

Forward/reverse transducers for (D57-1.2) were cross-checked against the D44 example `(1,2,0,3),(0,2,1,3)`, whose reverse lift is `(3,1,0,1,3,0,2)` and whose forward sections are exactly those words. Finite quotients `G_n` acting on `2^n` leaves were generated by the four automorphisms; `G_3` has order 64 with 16 conjugacy classes, `G_4` has order 4096 with 124 conjugacy classes, matching D49/D52.

Both `K_n`-distinctness and `G_n`-class-distinctness are **safe sufficient** non-conjugacy tests:
\[
K_n(g)\ne K_n(h)\quad\Longrightarrow\quad g\not\sim_G h,\qquad
[g]_{G_n}\ne[h]_{G_n}\quad\Longrightarrow\quad g\not\sim_G h.
\]
Equality in either never implies conjugacy in `G`.

### 3.2 Number of K-distinct classes among short positive words — COMPUTATIONAL CERTIFICATE

Exhaustive enlargement over all `4^L` positive words of exact length `L` gives the following numbers of distinct `K_n`-values (hence pairwise nonconjugate elements of `G`):

| `L` | words | depth used | distinct `K` values |
|---:|---:|---:|---:|
| 1 | 4 | 1 | 4 |
| 2 | 16 | 2 | 10 |
| 3 | 64 | 3 | 20 |
| 4 | 256 | 6 | 44 |
| 5 | 1024 | 6 | 92 |
| 6 | 4096 | 9 | 207 |
| 7 | 16384 | 10 | 478 |
| 8 | 65536 | 13 | **1122** |

The length-8 value `1122` is a lower bound (the partition was still refining slightly at depth 13); depths 9+ for `L≤7` are already stable in count. These are finite computational certificates, not an asymptotic theorem and not by themselves a lower bound for all large `L`; they do show that `G` has at least 1122 pairwise nonconjugate positive elements of length 8.

### 3.3 Finite quotient and K-collapse screens — COMPUTATIONAL

| composition / family | cyclic necklaces (or linear words) | `G_4` classes | `K` values |
|---|---:|---:|---:|
| `(1,1,1,1)`, `L=4` | 6 necklaces (24 words) | 2 | 2 (`K_4`) |
| `(2,1,1,1)`, `L=5` | 60 linear words | 2 | 3 (`K_5`) |
| `(2,2,2,2)`, `L=8` | 318 necklaces | 19 | 37 (`K_{12}` stable) |
| D51 clean family at `(2,2,2,2)` | 14 necklaces | 5 | 5 (`K_{12}`; same partition) |

For `(2,2,2,2)`, adding the `G_4` class at each node to the recursive invariant (`KQ`) gives only `48` values at depth 5, still far below 318.

The last row is an important audit of D51-3: the "14-class" clean block family used to report local exponent `log84/log14≈1.6789` has only 5 `K_{12}`-classes and only 5 `G_4`-classes (and the two partitions coincide). This does not prove the 14 cyclic words represent only 5 `G`-classes (same `G_4`/same `K` may still split in `G`), but only 5 can be certified as nonconjugate by these invariants. Any exponent count based on the raw 14 must be re-audited class-by-class.

## 4. D57-4: K-distinct restricted-lifting audit

### 4.1 K-level lift graph definition

Fix a common composition `c=(c_0,c_1,c_2,c_3)` with `c_3>0` and a depth `N` at which `K_N` has stabilized on the words of that composition. Let the nodes be the distinct `K_N`-values of positive cyclic words of composition `c`. Form the unordered-pair graph (loops allowed): `{i,j}` is an edge iff some representatives from classes `i,j` are compatible under (D50-1) / the exact reverse transducer.

Every edge produces a root-fixing parent: its `g_0`-count is `2c_1` (D49-2), hence even, so its root permutation is trivial. Therefore different unordered child `K_N` multisets give different parent `K_{N+1}`-values by D53-1. Thus the number of edges `E(c)` is a **certified** lower bound for the number of distinct parent classes at composition `T(c)`. No distinctness is inferred from cyclic words alone.

### 4.2 Length-8 screens — COMPUTATIONAL

Exact necklace enumeration and `K`-stable graphs for the strongest length-8 positive compositions:

| composition `c` | necklaces | `K`-nodes `M` | K-edges `E` | `log E/log M` |
|---|---:|---:|---:|---:|
| `(2,2,2,2)` | 318 | 37 | 223 | 1.497 |
| `(2,3,2,1)` | 210 | 28 | 286 | 1.697 |
| `(2,3,1,2)` | 210 | 23 | 195 | 1.682 |
| `(2,4,1,1)` | 105 | 17 | 132 | **1.724** |
| `(1,4,2,1)` | 105 | 17 | 132 | **1.724** |

The critical per-phase exponent from D50-3 is `8^{1/4}≈1.6818`. The last two rows exceed it at the first phase in the K-distinct model; several other rows are just below. Note that `(2,4,1,1)` has parent composition `T(c)=(8,2,1,4)` (length 15), while `(2,3,2,1)` has parent `(6,4,1,4)` (length 15).

### 4.3 Exhaustive first/second lift for `(2,4,1,1)` — COMPUTATIONAL

For `c=(2,4,1,1)`, `K_{12}` and `K_{13}` induce the same partition of the 105 necklaces into 17 classes. All `4530` compatible necklace pairs were lifted with every cyclic rotation/initial-active choice, yielding `6300` parent words of composition `(8,2,1,4)`, grouped into the `132` distinct `K_{13}` values indexed by the 132 K-edges.

- All compatible signature pairs over the 132 parent `K_{13}` classes give `516` compatible `K_{13}`-unordered pairs (`24` loops), hence `516` distinct realizable `K_{14}` parent classes of composition
  `T^2(c)=(4,2,4,16)`, length 26. This is an **exact all-lifts** count at the K-level.
- The graph on the 132 `K_{13}` nodes has 516 edges; degree distribution: min 0, max 97, average `7.64`; 24 loops; graph degeneracy/core number 19. It is sparse overall but has a nonempty dense core.
- For each of the 516 `K_{14}` classes, one actual parent word of length 26 was constructed (all 516 distinct words); their signatures at composition `(4,2,4,16)` (`m=16`) have tail-count distribution `t=4:12, 5:71, 6:197, 7:187, 8:49`. Thus all have `t≤m/2`, so D51-2 tail-disjointness alone does not eliminate them.
- Applying the D50 signature criterion to this one representative per each of the 516 classes gave **0 compatible pairs**. This is **diagnostic only**: alternate representatives within the same `K_{14}` classes were not exhausted, so it is not an obstruction proof.

**Budget check of the exact two-phase chain.** The certified counts are `M_0=17` at `L_0=8`, `M_1=132` at `L_1=15`, `M_2=516` at `L_2=26`. The phase exponents are
\[
\delta_1=\frac{\log132}{\log17}\approx1.724,\qquad
\delta_2=\frac{\log516}{\log132}\approx1.279,\qquad
\delta_1\delta_2\approx2.205<L_2/L_0=26/8=3.25.
\]
Equivalently `log M_0/L_0≈0.354` drops to `log M_2/L_2≈0.241`. Thus the first phase's above-critical margin is more than lost in the second phase; this two-phase chain is subcritical overall. It does not by itself forbid later phases from recovering (the maximum possible remaining two-phase factor is `2^2=4`, whereas `8/2.205≈3.63`), but no all-level protocol is established.

The one-representative zero-edge screen at length 26 is consistent with the D51/D56 pattern: finite-stage K-distinct separation is fragile and must be recomputed with all reps at every phase.

### 4.4 What is not ruled out

The results of this section only concern **positive common-composition** lifts and the specific finite seeds enumerated. They do not rule out:
- varying-composition positive families;
- signed or commutator families (see D57-1: these can use arbitrary section pairs satisfying (D57-1.1));
- families with non-root-fixing parents;
- alternative conjugacy invariants finer than `K_n`;
- restricted protocols whose first phases are subcritical followed by a high-density phase.

## 5. D57-5: class-poor/subexponential upper bound and general `d`

### 5.1 No subexponential/class-poor bound obtained — OPEN

No rigorous upper bound `f_G(R)=exp(o(R))`, virtual-solvability/collapse proof, or finite-cover argument is obtained. The following are the exact negative/structural results relative to this target:

1. **Quotient route (D52 + D57-2b):** every proper quotient of `G` is virtually nilpotent; any non-VN quotient of a finite-index subgroup would force an embedding `N↪Q_0^r`, which remains open.
2. **Regular branching obstruction (D57-1a):** no `K≤G` with `K^m≤ψ(K)` can have nonzero abelianization, so no finite-index subgroup can be regularly branch over itself. This eliminates an easy branch-subgroup collapse into an abelian/nilpotent quotient but does not address weak branching over a proper finite-index subgroup.
3. **Positive positive-word obstructions (D50–D51 + D57-3/4):** zero-coordinate obstruction, weighted composition cycle `T^4=8I`, tail-support disjointness, clean-template one-step obstruction, and K/G4 collapse invalidate naive and clean protocols. They do not bound all families.
4. **Contrary finite evidence:** the K-norm counts of Section 3.2 grow rapidly (`478` at length 7, at least `1122` at length 8) and do not look polynomial; this is diagnostic only and cannot replace an asymptotic proof.

### 5.2 General `d>1`

D57-1 extends the exact section-image theorem to every `m≥2,d≥1` for `s=2`; D57-1a gives the branch obstruction uniformly. The D50-3 weighted cycle remains
\[
T^{2d}=m^{2d-d+1}I,\qquad
\text{critical per-phase exponent }m^{1-(d-1)/(2d)}.
\]
No restricted lifting construction or class-poor proof is obtained for `d>2`. No reduction `d>2` to `d=2` is found. The added abelianization code has codimension `d(m-1)` (for `m=2`, `d` equalities), so section validity becomes richer in constraints as `d` grows, but the positive-word distortion problem remains.

## 6. Attempts and outcomes

1. **D53-1/D53-2 on `Bas_2(O_2^2)` with full-cycle-product audit:** SUCCESS. Proved general exact section image (D57-1), derived branch obstruction, computed `K_n` counts and finite quotient classes, and showed massive collapse of naive cyclic-word counts (D57-3).
2. **Restricted lifting protocol:** PARTIAL. Found K-distinct first-phase graphs exceeding the critical exponent at length 8, and an exact two-phase K-distinct chain `17→132→516` using all lifts for `(2,4,1,1)`; the chain loses the critical margin by phase 2 and one-representative phase-3 graph has 0 edges. No iterable exponential family obtained.
3. **Subgroup/finite-index transfer:** PARTIAL / REDUCTION. Proved finite-index exponential-class transfer to `G`, exact reduction of any Basilica/non-VN quotient to the embedded `N↪Q_0^r` alternative, and constructed one-sided branch reservoirs `C^m≤ψ(N)` inside finite-index normal subgroups; the key gap (branching into `C` itself) remains.
4. **Class-poor/subexponential collapse:** NO PROOF. Only structural obstructions and finite screens; explicit open remainder below.
5. **General `d>1`:** D57-1/D57-1a proved uniformly for `s=2`; no restricted construction or collapse for `d>2`.

## 7. Adversarial audit

- **Root degree correction.** `Bas_2(O_2^2)` has root degree 2 and 4 generators; `O_2^2` / `ds` refers to the generator index count, not root arity. All recursions match D49/D44.
- **K invariant.** D53-1 was implemented with full cycle products and only abelianization as the base class function. No abelianized section tree (D41-refuted) is used. `K_n` distinctness is sufficient, never necessary; equality of `K_n` is not claimed to imply conjugacy.
- **Finite quotients.** Different `G_4`-classes certify nonconjugacy in `G`; equal classes do not imply conjugacy. `k(G_4)=124` rechecked.
- **Cyclic rotations.** Cyclic rotation of a positive word is conjugation in any group (`a^{-1}(ab)a=ba`), so necklaces are a valid way to collapse rotations of one word, and `K_n` is unchanged under rotation. Distinct necklaces still can be conjugate in `G`; the `K`/`G_4` collapse counts show this occurs.
- **D57-1 hypotheses.** The abelianized lattice calculation (D57-1.2–D57-1.5) is unconditional. Upgrading equality of abelianized image to full preimage uses weak regular branching over `G'` (`(G')^m≤ψ(St_{G'}(1))`). If that literature hypothesis is refused, only `L_ab=...` and `(G')^m≤L` are registered.
- **D57-2b embedded alternative.** The core-intersection argument uses finiteness of `G/N` to make the intersection defining `L_G` finite; the conclusion `N↪Q_0^r` is exact. It does not claim an obstruction to such an embedding.
- **D57-2c.** The reservoir lemma proves only `C^m≤ψ(N∩St)`, not `C^m≤ψ(C)`; no false regular-branch claim is made.
- **D57-4 counts.** The `17→132→516` counts use K-distinct nodes and full unordered-pair graphs; the step `132→516` used **all** lifted words/signature sets of the 132 classes, so it is exact at the K-level. The test `516→0` used one representative per K-class and is explicitly not exhaustive. The phase-2 parent signatures all satisfy `t≤m/2`, so the zero cannot be attributed to D51-2 alone.
- **Finite data not asymptotic.** The counts `1122` at length 8, graph exponents, and budget comparisons are finite diagnostics/certificates only. No exponential-growth conclusion and no class-poor conclusion is drawn from them.
- **No overclaim on class-poor.** No virtual solvability, polynomial-growth, or subexponential-class result is proved for `G`.

## 8. Exact open remainder

1. **Conjugacy growth of `G=Bas_2(O_2^2)`:** prove exponential growth or a subexponential/class-poor bound.
   - Positive common-composition route: find an iterable K-distinct family whose average branching over four phases satisfies the D53-2/D50-3 critical budget. The exact seed `(2,4,1,1)` gives `17→132→516` but is subcritical after two phases; its length-26 continuations require an all-representative (not one-representative) compatibility computation.
   - General-word route: by D57-1, validity is pure abelianization equality, so the remaining problem is the word-length distortion of `ψ^{-1}:L→St_G(1)`. A matched-cost family in `G'` (parent length `≤2L+C` for enough pair classes) would close the positive direction; no such family or distortion lower bound is known.
2. **Finite-index/embedded alternative:** decide whether a finite-index normal subgroup `N◁G` can embed into a finite product `B_0^r` of finite-index subgroups of the Basilica group (or more generally contain a non-virtually-nilpotent finite-index subgroup quotient). Equivalently, close the gap in Lemma D57-2c between `C^m≤ψ(N)` and branching over a subgroup actually lying in `N`.
3. **Class-poor/subexponential upper bound:** no method currently beats the structural obstructions of D50–D51/D57; an all-protocol upper bound would have to control arbitrary signed/commutator representatives and contraction beyond positive words.
4. **General `m,d`:** D57-1 settles section validity for `s=2`; restricted lifting or a class-poor theorem for `d>2` (and `m>2`) remains open, with critical exponent `m^{1-(d-1)/(2d)}`.
5. **Sharper invariant:** close the gap between D53 `K_n` values and true `G`-conjugacy classes; at length 8 the `K` lower bound is 1122, while finite quotients up to `G_4` give only 124 total classes. A finer finite-level or symbolic conjugacy invariant could strengthen certified counts.

## 9. Cross-route reuse and reproducibility

- **Route A/D finite-index arguments:** D57-2a (finite-index exp-class transfer), D57-2b (core/embedding reduction), and D57-2c (one-sided branch reservoirs) apply to any weakly regular branch group with the D52 quotient theorem; they give reusable templates for U2/U3 subgroup analyses.
- **Route B/C kernel and product cubes:** D57-1's exact abelianization code (equality of top-row section coordinates) is a general validity test for synchronized multi-coordinate trees and finite-index subgroup section images. The branch obstacle `K^m≤ψ(K)⇒[K]=0` constrains product-cube constructions modeled on tree sections.
- **D49–D51 / D53–D56 audit:** K-distinct lift graphs (Section 4) and the all-lifts vs one-representative distinction are directly reusable. In particular, raw cyclic-word counts can overstate certified classes by a large factor (D51 clean family 14→5 under both `K` and `G_4`), and one-representative zero-edge screens do not prove collapse.
- **Fink/δ-q budget:** the two-phase budget comparison `δ_1δ_2` versus `L_2/L_0` is the multi-phase analogue of D53-2; it prevents mistaking a single above-critical phase (`1.724`) for sustained exponential growth.

All computations used exact single-threaded Python under `/tmp/d57` (`core.py`, `invariants.py`, `lifts.py`, `sigcompat.py`, `signedcore.py`, `reverse_signed.py`, `general_ab.py`, `phase2_24411.py`), plus finite action checks through tree level 4 only. No GAP, no heavy BFS, no shared doc edits.
