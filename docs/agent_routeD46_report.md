# Route D46 report: odd single-ray `F_k` structure/lifting obstruction, K_d counts, and ternary `(81,2187)` virtual abelianity (2026-12-20)

Scope: target odd `F_k = <a,b>`, `a=(1,b)σ`, `b=(1,a^k)`, `k>=3` odd. Read D41–D45 reports and ledger D41–D45. Light single-threaded Python/sympy + small GAP calls only; no shared doc edited. Labels: **PROVED**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **OBSTRUCTION**, **OPEN**.

## 0. Headline

1. **No infinite full positive multiset lifting for `F_k` (`k>=3`)** (D46-1, PROVED): stronger than D44-3a. In compressed block composition `(#A,#B)=(r,q)` (`A=a^k`), any binary lift of a good common-composition family has parent composition `T(r,q)=(2q/k, 2r)`; iterating forces `k^m | r,q` for all `m`, impossible for positive `r,q`. Together with the block-necklace clique screen (max clique `<=2` at block length `<=6`, D46-2, COMPUTATIONAL), the D43-5 positive lifting route is dead for `F_k`.
2. **`F_k` is unexpectedly close to Basilica in every finite-level test** (D46-3, COMPUTATIONAL): level quotient orders for `k=1,3,5` agree through level 5 and `k=1,3` through level 6 (`2,2^3,2^6,2^12,2^23,2^45`); level-5 `F_3` and Basilica groups are distinct index-2 subgroups of a join of order `2^24` but are **conjugate in Sym(32)**, with identical abelianization `[4,8]`, derived series, center, and `776` conjugacy classes; level-6 balls `R<=10` agree (`37439` at `R=10`). Word growth is strongly exponential-looking. Isomorphism to Basilica is NOT proved; level-5 embeddings differ.
3. **Conjugacy invariant `K_d` gives exponential-looking counts but no analytic rate yet** (D46-4): root-permutation-only `K_6` separates at least `96` conjugacy classes among positive words of length `14` (COMPUTATIONAL CERTIFICATE); with abelianization labels, counts and partitions of positive words match Basilica exactly through `R=14`/`R=12` (diagnostic; `v` well-definedness for `F_k` unproved). No class-poor evidence for `F_k`; no analytic exponential bound proved.
4. **Ternary `(81,2187)` family**: 12 of the 16 cases are proved **virtually abelian** (polynomial word/conjugacy growth, not T-candidates), including `a=(1,1,b)`, `b=(1,1,b)σ^r` and all cases with one trivial-section root-3-cycle generator (D46-5). Remaining 4 (isomorphic to `(1,2,'a','a')`) OPEN.

## 1. D46-1 fixed-composition positive lifting obstruction — PROVED

Use D43-F/D44-3 compressed alphabet: sections of positive `F_k` words are words over blocks `A=a^k`, `B=b`. A "good" compressed word represents a valid section string. For two good compressed children with equal `#B` (case A) or diff 1 (case B), reverse scan pops `B` (emits input `a`, swaps active) or `A` (emits input `b`, no swap).

Suppose `S` is a family of good compressed words with common composition `(r,q)=(#A,#B)` and is closed under full binary multiset lifting to good parents. Parent actual counts are `(#a,#b)=(2q,2r)` (one input `a` per popped `B`, one `b` per popped `A`). For the parent to be good it is necessary that `k | 2q`, hence `k | q` (`k` odd). If good, its compressed composition is
`T(r,q) = (2q/k, 2r)`.
After two steps `T^2(r,q) = (4r/k, 4q/k)`; inductively `T^{2m}(r,q) = (4^m/k^m)(r,q)`. Integrality for all `m` with `gcd(4,k)=1` forces `k^m | r` and `k^m | q` for all `m`, impossible for positive `r,q`. Pure `A`/pure `B` boundary cases die in at most one/two steps (validity requires a starting `B`, and pure `A` cannot satisfy case A). Thus there is **no infinite full binary positive multiset lifting of common composition** for any odd `k>=3`. This strengthens D44-3a (which only excluded self-pairs) and explains D44-3b composition drift. ∎

## 2. D46-2 good-parent block-necklace screen — COMPUTATIONAL

For a **good parent word** `W=σ_k(w')` (`w'` over block letters `A,B`), the forward macro rules on compressed section pairs are:
`A: (s0,s1)->(s1 B, s0 B^2)`, `B: (s0,s1)->(s0, s1 A)`.
Hence a pair `(u,v)` of block words is the section pair of a good parent iff the deterministic reverse rewrite succeeds:
- if `v` ends `A`: pop it (emit `B`);
- else if `v` ends `BB` and `u` ends `B`: pop `BB` from `v`, pop `B` from `u`, swap (emit `A`);
- else fail.
This was checked against D43-F/D44 lift on examples. Enumerating cyclic block necklaces of block length `L=1..6` and allowing all rotations of both words, the compatibility graph (edge iff some rotations rewrite successfully) has **max clique size `<=2`** for every `L` (`L=6`: 14 necklaces, self-compatible 2, max degree 2). Thus no pairwise-closed subfamily beyond size 2 appears in small block lengths. Finite screen only; not an infinite upper bound.

## 3. D46-3 finite-level relation of `F_k` and Basilica — COMPUTATIONAL

Building level `n` permutations directly from `a=(1,b)σ`, `b=(1,a^k)` and computing exact permutation-group invariants:

- **Level quotient orders** (sympy/GAP): for `k=1,3,5`, levels `1..5` all `2, 8, 64, 4096, 8388608`; for `k=1,3`, level 6 both `35184372088832 = 2^45`. (Exponent sequence `1,3,6,12,23,45`.)
- **Level 5**: the two groups are distinct subgroups of `Aut(T_5)` (`a_F notin B_5`, `b_F in B_5`) with join order `2^24`; they are **conjugate in Sym(32)** (GAP `RepresentativeAction` succeeds). Common invariants: abelianization `[4,8]`, derived series orders `[2^23,2^18,2^12,2^2,1]`, center order `2`, conjugacy class count `776`. Level 6 abelianizations both `[8,8]`.
- **Ball counts in level 6 up to `R=10`**: identical for `k=1` and `k=3`: `[1,5,17,53,151,407,1059,2683,6623,15939,37439]` (ratios falling from `2.35^R` range; local exponential word growth). These are quotient counts; not an infinite-group proof.

Interpretation: `F_3` and Basilica share all tested quotient/class invariants and look exponentially growing, but the level-5 embeddings differ, so no isomorphism or conjugacy theorem is claimed.

## 4. D46-4 `K_d` conjugacy counts for `F_k` — PROVED invariant + COMPUTATIONAL CERTIFICATE / DIAGNOSTIC

The D42/D43 binary cycle-product invariant `K_d` applies verbatim to `F_k`: root permutation image is `C_2` (abelian), so with `K_0(g)=ρ_g`, `K_d(g)=(ρ_g, sort{K_{d-1}(g0),K_{d-1}(g1)})` for root-fixing and `(ρ_g, K_{d-1}(g0 g1))` for root-swapping is a genuine `G`-conjugacy invariant. Distinct `K_d` values imply nonconjugate.

- **Root-permutation-only counts** (rigorous invariant) on positive words of length `R=1..14` for `k=3` (`d=6`): `[2,3,4,5,8,9,16,15,29,28,52,49,94,96]`. In particular `f_{F_3}(14)>=96` by distinct `K_6` values. Counts roughly double every two lengths (exponential-looking), but no asymptotic proof.
- **With abelianization labels `K_0(w)=(#a,#b)`** (diagnostic only: exponent-sum homomorphism to `Z^2` for `F_k` is not proved well-defined): counts on positive words `R=1..14` for `k=3` equal Basilica's exactly: `[2,3,4,6,8,11,18,21,38,39,80,75,168,155]`; the induced partitions of all positive words of lengths `R<=12` coincide with Basilica's. This explains why the D42 balanced-lifting proof cannot simply be transferred: the words separate identically, but no positive self-lifting family survives D46-1.

## 5. D46-5 ternary `(81,2187)` family — complement to D45

D44-4 listed 16 ternary cases with level orders `3,81=3^4,2187=3^7`; D46 rescan (`a=(1,1,x)σ^{r_a}`, `b=(1,1,y)σ^{r_b}`) finds exactly 16, including the sample `(0,1,b,b)`.

**PROVED virtually abelian (12 of 16):**
- Cases `(0,±1,b,b)` and mirrors `(±1,0,a,a)`: let `a=(1,1,b)` root-fixing, `b=(1,1,b)σ^r`. Then `τ=b a^{-1}=(1,1,1)σ^r` has `τ^3=1` and `b=τ a`. Let `a_i=τ^i a τ^{-i}`; their sections are `(1,1,b)`, `(b,1,1)`, `(1,b,1)`. Since at each ternary coordinate at most one `a_i` has section `b` (others `1`), they **pairwise commute** by coordinatewise multiplication. Thus `A=<a_0,a_1,a_2>` is abelian; `τ` normalizes `A` cyclically and `a=a_0∈A`, `b=τ a`, so `G=A<τ>`, `A` normal, `[G:A]<=3`. Hence `G` is abelian-by-finite (virtually abelian), polynomial growth and polynomial conjugacy growth, not a T-candidate. The `(±1,0,a,a)` mirrors follow by swapping generator names.
- All 8 cases having a generator with trivial section `1` and root exponent `±1` (cases `(1,1,'1','b')`, `(1,1,'a','1')`, `(1,2,'1','b')`, `(1,2,'a','1')` and mirrors): that generator is `τ=(1,1,1)σ^{±1}` with `τ^3=1`. For the other generator `g` of root exponent `s`, choose `k∈{0,1,2}` so `c=g τ^{-k}` is root-fixing (exists since `±1` invertible mod 3). Because `τ` has trivial sections, `c` has sections a permutation of `(1,1,y)`, i.e. supported on one ray. Its `τ`-conjugates have supports on the three distinct rays and pairwise commute coordinatewise; `A=<τ^i c τ^{-i}>` is abelian normal of index `<=3`, and `G=<c,τ>`. Same conclusion.

**OPEN (4 of 16):** `(1,2,'a','a')`, `(1,2,'b','b')`, `(2,1,'a','a')`, `(2,1,'b','b')` (isomorphic up to tree reflection and `a↔b`). Level-3 quotient has nilpotency class 5, derived length 2; not settled here. (For the proved case `(0,1,b,b)`, level-3 quotient has class 5, order `3^7`; level 4 order `3^10`; balls level 4 `R<=10`: `[1,5,17,51,129,277,521,885,1393,2069,2937]`, consistent with polynomial growth.)

## 6. Attempts and outcomes

1. **Structure/word growth:** mostly diagnostic. Found the macro/finite-level similarity with Basilica; no isomorphism, abelianization, or asymptotic word-growth proof completed. Obtained the fixed-composition obstruction and small-quotient/ball data.
2. **Conjugacy growth:** positive lifting routed out (D46-1/2); rigorous finite certificate `f_{F_3}(14)>=96`; exponential-looking `K_d` counts and Basilica partition match; analytic exponential lower bound remains open. Negative-letter/commutator lifted sublanguage not constructed.
3. **Ternary screen:** closed 12/16 of the `(81,2187)` family as virtually abelian; 4 isomorphic cases remain.

## 7. Adversarial audit

- D46-1 uses only necessary count conditions plus integrality; it assumes full multiset closure and common compressed composition. It does not rule out variable-composition lifting or negative words; stated as an obstruction, not a class-poor theorem.
- D46-2 max-clique screen is finite (`L<=6`) and checks good parents only; rotations are allowed for both children, so the small cliques are not an artifact of orientation. No asymptotic conclusion.
- D46-3 level-6 orders were computed independently (sympy n<=5, GAP n6); level-5 conjugacy was checked in `Sym(32)`, not `Aut(T_5)`; conjugacy in `Sym(32)` only proves abstract isomorphism of that finite quotient, not of infinite groups. `a_F notin B_5` verified in both sympy and GAP.
- D46-4 root-perm-only `K_d` invariance is the D43-1 proof specialized to `C_2`; the code uses product `s0 s1` whereas D43's orbit product is `s1 s0`; these are conjugate (`g1g0=g0^{-1}(g0g1)g0`) so `K_{d-1}` agrees by induction. The `v=(#a,#b)` labeled counts are only diagnostic until `F_k^ab` is proved.
- D46-5 virtual abelianity proofs use exact infinite-group wreath identities, checked against finite permutations. Pairwise commuting `τ`-conjugates rely on coordinatewise multiplication of root-fixing elements and disjoint supports (at most one nonidentity section `b` or `y` per coordinate). The 8 trivial-section cases require the chosen root exponent `±1` invertible mod 3. The remaining 4 cases are not claimed.

## 8. Exact open remainder

1. Odd `F_k` (`k>=3` odd): decide exponential vs subexponential conjugacy growth. Missing: variable-composition/negative-word lifted family, or an analytic upper/lower bound; whether `F_k` is isomorphic to Basilica is not decided (all finite tests match through level 6).
2. Prove `F_k` abelianization (is exponent-sum to `Z^2` well-defined?) and asymptotic word growth.
3. Four ternary `(81,2187)` cases isomorphic to `a=(1,1,a)σ, b=(1,1,a)σ^2`: settle virtual abelianity/polynomial growth or exponential conjugacy growth.
4. `Bas_s(O_m^d)`, `d>1` unchanged by this route.
