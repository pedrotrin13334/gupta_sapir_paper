# Route D65 report: mixed-alphabet cliques, phase-complement obstruction, and K-collapse for binary a3 candidate `b` (2026-12-20)

Scope: focused Route D/U3 task on `b=a3_b6433869c4` (group 2423, automaton
4421) with contrast `cc=a3_cc0577ec6c` (group 866, automaton 1554). Read the
renewed plan, strategic frame, transfer matrix, D55, D56, D53, and ledger rows
D53/D55/D56/D64. Only this report written; no shared doc edited. Light
single-threaded Python only (`/tmp/d65`), bounded exact computations.

Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESIS**, **COMPUTATIONAL
CERTIFICATE**, **COMPUTATIONAL**, **REFUTED / OBSTRUCTION**, **OPEN**.

## 0. Headline

1. **The mixed P0/P1 obstruction is not total: exponential all-pairs lift
   cliques exist (PROVED).** At the mixed alphabet `P0={q0,q1}`, every pair of
   equal-weight binary words that start/end in `0` and contain no `11` lifts
   (in either order).
   The same holds for the dual family (start/end `1`, no `00`).
   The family has size `C(k-m-1,m)` for block length `k` and weight `m`, hence
   is exponential for any fixed `0<alpha<1/2`, `m~alpha k`. This supplies a
   genuine infinite family of mixed-alphabet cliques; D55's finite clique
   sequence was not an all-level obstruction.
2. **One-step matched-cost lifting is thereby proved on exponentially large
   subfamilies at every scale (PROVED).** Every pair in such a clique lifts
   to a root-fixing parent in `U1={q3,q0}` of length `<=4k=2*(2k)`, i.e.
   matched `q=2` in block-cost normalization. It does **not** by itself give
   D53-2 iteration.
3. **The four-phase cycle has a rigid weight-complement law (PROVED).**
   `q0=q2^{-1}` and `q3=q1^{-1}`. Under one mixed lift followed by the next
   unrestricted lift, the normalized `P0` weight `p=m/k` becomes `1-p` in
   `P1`; a full four-phase cycle returns `p` (block-length factor 16).
   Hence a low-weight `P0` clique necessarily becomes high weight in `P1`.
4. **Naive closure fails at small levels; whether a dense sub-protocol
   survives is OPEN (COMPUTATIONAL, not an obstruction).** Starting from the
   explicit low-weight clique and taking all possible parents, the generated
   `P1` words have compatibility density `0.306` at `(k=6,m=2)` and `0.119`
   at `(k=7,m=2)` (exact finite graphs); allowing all compatible paths at
   `k=6` gives 3969 `P1` words with sampled density `~0.057`. Finite-level
   densities cannot rule out a selected dense core.
5. **K/finite-quotient distinctness is the second unresolved bottleneck
   (PROVED collapse examples + COMPUTATIONAL).** Besides D55's relation
   `q1 q2^2 q1=q2 q1^2 q2` (which induces a length-7 relation in `P0`), the
   distinct length-3 words `q1^2 q2` and `q1 q2 q1` have identical full
   cycle-product words, hence equal `K_n` for every `n` (and likewise
   `q1 q2^2` and `q2 q1 q2`). Coarsened `K` values using level-5 finite
   quotient classes or depth-6 leaf cycle types collapse the explicit clique:
   all 10 words at `(k=9,m=3)` have one coarsened value; the 56 words at
   `(k=12,m=3)` have only 4--5. This does not prove actual conjugacy and may
   be cured by a finer class function, but it prevents certifying distinctness
   from the present `K` diagnostics.
6. **`cc` still has no analogous mechanism up to bounded block length
   (COMPUTATIONAL CERTIFICATE).** No reduced root-swapping word of length
   `<=5` has a one-sided section that is again a root-swapping block; its
   length-2 one-sided sections are root-fixing. Finite quotient conjugacy
   classes are `2,5,11,41,200` at levels 1--5 (more than `b`'s
   `2,5,11,25,124`), so finite class data do not suggest `cc` is class-poor.
7. **Verdict:** neither exponential conjugacy growth nor a subexponential
   class bound is proved for `b` or `cc`; U3 remains **OPEN**. The exact
   missing inequality is stated in Section 6.

## 1. Exact block transducer, relations, and phase cycle

### 1.1 Recursions and block identities (PROVED)

Use D53/D55 left-action conventions `g(xv)=rho_g(x)g_x(v)`,
`(gh)_x=g_{rho_h(x)}h_x`, lower case for inverse. For `b`:
```
A=(B,A),   B=(C,B)sigma,   C=(A,A)sigma.
```
Define the D55 length-2 root-swap blocks
```
q0=C^{-1}A,  q1=A^{-1}B,  q2=A^{-1}C,  q3=B^{-1}A.
```
Exact symbolic sections reproduce D55:
```
q0=(q1,1)sigma,  q1=(q2,1)sigma,  q2=(1,q3)sigma,  q3=(1,q0)sigma.
```
Two immediate group identities simplify the four alphabets:
```
q0 = q2^{-1},    q3 = q1^{-1}.                    (D65-1.1)
```
Put `x=q1`, `y=q2`. Then the phase alphabets are
```
U0={q1,q2}={x,y},
P0={q0,q1}={y^{-1},x},
U1={q3,q0}={x^{-1},y^{-1}},
P1={q2,q3}={y,x^{-1}}.
```
The D55 collision is (PROVED by exact symbolic sections)
```
q1 q2^2 q1 = q2 q1^2 q2.                          (D65-1.2)
```
It induces a length-7 relation in `P0`: the two block words
```
q0^2 q1 q0 q1 q0^2  and  q1 q0^5 q1
```
have the same root permutation and their first sections are respectively
`q1 q2^2 q1` and `q2 q1^2 q2`, equal by (D65-1.2); their second sections are
literally the same free word. Hence (PROVED)
```
q0^2 q1 q0 q1 q0^2 = q1 q0^5 q1.                  (D65-1.3)
```
After free reduction in `A,B,C`, the left word has length 10 and the right
length 12; `q0 q1` cancels one `A^{-1}A` boundary. Thus `P0` block words need
not be geodesic, but every `k`-block word still has `A,B,C`-length `<=2k`.

### 1.2 Reverse peel rule and phase transitions (PROVED)

For a root-fixing parent read as a block sequence over `{q0,q1,q2,q3}`, D55's
forward transducer gives the following exact reverse rule for an ordered
target pair `(u,v)` of block words. Write `u^R=s_1...s_k`,
`v^R=t_1...t_k` and process `t=0,1,...,2k-1`:

- at even `t`: peel `s_i` from the first word if `s_i in {q1,q2}`, or peel
  `t_j` from the second if `t_j in {q3,q0}`;
- at odd `t`: in the fixed coordinates, peel first-coordinate `q3` or `q0`,
  or second-coordinate `q1` or `q2` (the swapped coordinate rule).

For `P0` encode `q1 -> 1`, `q0 -> 0`. Then with `U=u^R`, `V=v^R`, a lift
exists iff one can reach `(k,k)` by the moves
```
even t:  consume next U symbol if it is 1,  or next V symbol if it is 0;
odd  t:  consume next U symbol if it is 0,  or next V symbol if it is 1.
                                                           (D65-1.4)
```
The required parent block is read in reverse peel order:
`target 1 -> q0`, `target 0 -> q3` (indices `s -> s-1 mod 4`).
For `P1={q2,q3}` the normalized encoding `q2 -> 1`, `q3 -> 0` satisfies the
same rule (D65-1.4). For `U0` and `U1` the rule is unrestricted and gives
D55's all-pairs theorem:
- target in `U0={q1,q2}`: forced alternating peels, parent forward is the
  perfect interleaving of the mapped children;
- target in `U1={q3,q0}`: likewise forced alternating peels, with the other
  starting coordinate.

Thus the alphabet cycle is
```
U0 --all pairs--> P0 --restricted--> U1 --all pairs--> P1 --restricted--> U0.
```
Each lift sends two length-`k` block words to one length-`2k` block word,
and word length is at most doubled (`<=4k`).

## 2. Exponential mixed-alphabet cliques (PROVED)

### 2.1 Low-weight clique theorem

**Theorem D65-1 (PROVED).** Let `u,v in {0,1}^k` have equal numbers of `1`s,
both start and end in `0`, and contain no substring `11`. Then the ordered
pair `(u,v)` is liftable under (D65-1.4). Consequently every unordered pair
from the family
\[
\mathcal C^0_{k,m}:=\{u\in\{0,1\}^k:\ u_1=u_k=0,\ \#1(u)=m,\ u\text{ avoids }11\}
\]
is liftable to a root-fixing `P0`-parent in `U1` of length `<=4k=2\cdot 2k`.

*Proof.* Set `U=u^R`, `V=v^R`; reversal preserves all hypotheses. Use the
greedy rule:
```
even t: if next U=1 consume U; else consume next V (must be 0);
odd  t: if next V=1 consume V; else consume next U (must be 0).
```
We show it never gets stuck.

First suppose both words are nonempty. At an even step with next `U=0`, we
must have next `V=0`, not `1`. Indeed if next `V=1`, look at the preceding
odd move: if it consumed `V=1`, the no-`11` condition forces the following
`V` symbol to be `0`, contradiction; if it consumed `U=0`, the odd greedy
rule checks `V=1` first, so it would have consumed `V`, again contradiction.
(The initial even step has `V_1=0` by the endpoint hypothesis.) The odd-step
assertion is symmetric: if next `V=0` and next `U=1`, the preceding even move
was either `U=1` (forcing next `U=0` by no `11`) or `V=0` (which the even
greedy rule only chooses when next `U!=1`, contradiction). Hence the process
continues while both words are nonempty.

If `V` becomes empty first: its last symbol is `0`, so it is consumed on an
even step `t=2r`. At that moment all `m` ones of `V` and all `k-m` zeros of
`V` are consumed. If `x` of the `r+1` even slots consumed `U=1`, then
`r+1-x=k-m`, so `x=r+1-k+m`; the remaining `U` suffix has
`m-x=k-r-1` ones and length `2k-(2r+1)=2(k-r-1)+1`. It still starts in `0`
(because the even greedy rule chose `V=0` over `U=1`) and ends in `0`, and
avoids `11`. The maximum number of `1`s in a no-`11` word of odd length `L`
starting and ending in `0` is `(L-1)/2`, attained only by `0101...0`; our
suffix attains equality, so it is alternating and all remaining moves are
forced and legal.

If `U` becomes empty first, its last symbol `0` is consumed on an odd step
`t=2r+1`. If `V` were still nonempty, `V`'s next symbol would have to be `0`
(otherwise the odd greedy rule would have taken `V=1`), and a count identical
to the previous case shows the remaining `V` suffix has equal numbers
`k-r-1` of zeros and ones, has even length `2(k-r-1)`, ends in `0`, and
avoids `11`. A no-`11` word of even length `2s` ending in `0` with `s` ones
and `s` zeros must be `1010...10` and starts in `1`, contradicting that its
first symbol is `0`. Hence `U` cannot empty strictly before `V`; if `U`
empties on the final step, both are empty. This proves the theorem. ∎

**Corollary D65-1a (dual high-weight clique; PROVED).** If `u,v` have equal
weight, start/end in `1`, and contain no `00`, then `(u,v)` is liftable. Apply
D65-1 to the complement-swapped pair `(1-v,1-u)`; its reversed strings are
`1-v^R` and `1-u^R`, and complement plus coordinate swap interchanges the
even and odd move rules of (D65-1.4), transporting the path back to `(u,v)`.
Equivalently, the dual greedy rule prefers `V=0` at even steps and `U=0` at
odd steps.

### 2.2 Family size and examples (PROVED / COMPUTATIONAL)

Choosing `m` nonadjacent positions from the `k-2` internal slots gives
\[
|\mathcal C^0_{k,m}|=\binom{k-m-1}{m}.
\]
For `m~alpha k`, `0<alpha<1/2`, this is `exp(Theta(k))`; e.g. at
`alpha=1/3` the binary logarithm is `~(2k/3)`, i.e. natural exponent
`~(2k/3) log 2` (finite `-1` constants are absorbed). All pairs in the family lift;
no compatibility-graph selection is needed. Values checked exactly:

| `k` | `m` | family size | all pairs lift? |
|---|---:|---:|---|
| 9 | 3 | 10 | yes |
| 12 | 3 | 56 | yes |
| 12 | 5 | 6 | yes |

The statement is all-`k` (Theorem D65-1); only the displayed sizes are finite
instances. D55's finite clique numbers are not contradicted: they used
cyclically reduced free-conjugacy classes rather than ordered binary words.

## 3. Four-phase iteration, weight complement, and finite diagnostics

### 3.1 Weight complement law (PROVED)

Let a `P0` word have weight `p=m/k` in the encoding `q1=1,q0=0`. If two
equal-weight `P0` words (`m` ones each, length `k`) lift to a `U1` parent of
length `2k`, the parent has
- `2m` occurrences of `q0` (from target `q1`), and
- `2(k-m)` occurrences of `q3` (from target `q0`).

Now take a pair of such `U1` words and apply the unrestricted `U1` lift. In
the `P1` normalization `q2=1,q3=0`, a `U1` `q3` becomes parent `q2` (bit `1`)
and `q0` becomes `q3` (bit `0`). Hence the resulting `P1` word of length `4k`
has `4(k-m)` ones and weight
\[
p'=\frac{4(k-m)}{4k}=1-p.
\]
The second half of the cycle similarly sends `p'` to `1-p'=p`. Thus over one
four-lift cycle (`k->2k->4k->8k->16k`) the weight returns to `p` and total
block length scales by 16. This is a pure count identity independent of path
choices (`q0=q2^{-1}`, `q3=q1^{-1}` are not even needed for the count).

Consequence: a low-weight `P0` clique (`p<1/2`) becomes a high-weight `P1`
family (`p'>1/2`), and conversely. One cannot remain inside the low-weight
`no11` cliques at both mixed phases; the dual `no00` high-weight cliques are
the only same-type candidate at the next mixed phase.

### 3.2 Naive closure diagnostics (COMPUTATIONAL; not an obstruction)

For the low-weight clique `C^0_{k,m}`, lift every pair by the greedy path to a
`U1` parent set `X`, then form all `U1` parent interleavings `Z` in `P1`
(normalized bits), and measure how many ordered pairs of `Z` are `P1`-liftable
by the exact DP (D65-1.4):

| `k,m` | `|C^0|` | `|X|` (`U1`) | `|Z|` (`P1`) | ordered `P1`-compatible density in `Z` |
|---|---:|---:|---:|---:|
| 6,2 | 3 | 6 | 36 | `396/1296 = 0.3056` |
| 7,2 | 6 | 21 | 441 | `23103/194481 = 0.1188` |

At `k=6,m=2`, allowing **all** paths (not only greedy) from all compatible
pairs in the slightly larger family of all equal-weight endpoint-0 words
(`|S|=6`) gave `|X|=63`, `|Z|=3969`; a 20,000-pair deterministic sample gave
`P1`-compatible density `~0.057`. At `k=7,m=2` the 441 generated `P1` words
have max out-degree 238 and min degree 1 (average 52.4), so the graph is
highly non-uniform; bounded density alone does not exclude a dense subset.
At `k=6` the naive generated `Z` set contains no no-`11` word and no no-`00`
word; at `k=7,m=2` only 7 of 441 avoid `00`, and all 441 start/end in `1`.
These counts are finite diagnostics only.

**Why this does not instantiate D53-2.** D53-2 requires an all-level family
`S_j` with at least `M_j^2/C` liftable unordered pairs and an iterable
subfamily after each lift. The table shows that the particular greedy
construction "take all pairs, then all interleavings" loses density
exponentially between `k=6` and `k=7`, but it neither proves that every
selected subfamily loses density nor excludes a positive-density core at
larger scales. The exact unresolved combinatorial problem is to prove either
(i) existence of a sequence of subsets `Z_j` with constant compatible pair
density across all four phases, or (ii) an upper bound showing every such
subset has density decaying exponentially.

### 3.3 Collision and `K`-collapse audit

**Distinctness of block elements (COMPUTATIONAL).** Exact finite-quotient
images at depth 6 give:
- `P0={q0,q1}` words of block length `1..7`: `2,4,8,16,32,64,120` out of
  `2,4,8,16,32,64,128`. The proved relation (D65-1.3) accounts for one of the
  8 length-7 collapses; that pair was also verified equal through depth 10.
  The remaining 7 collapses were observed at depth 6 only (computational).
- `U0={q1,q2}` words of block length `1..7`: `2,4,8,15,28,52,96` (the
  D65-1.2 relation at length 4 and its context extensions account for the
  losses; all collisions checked had literally equal symbolic sections).

Thus the relation does collapse exponentially many formal words at larger
lengths, but distinct images still grow exponentially in these finite
windows. It does not by itself kill an exponential class count; it does
prevent treating formal block words as injective.

**Exact `K_n`-collapse for all `n` (PROVED).** Let
```
u=q1 q1 q2,  v=q1 q2 q1,
u'=q1 q2 q2, v'=q2 q1 q2.
```
All four are distinct elements of `G` (their depth-6 images are distinct).
The root-swapping `K_n` recursion uses the full cycle product `s_1 s_0`; direct
symbolic sections give the identical free-word cycle products
```
s_1 s_0(u) = s_1 s_0(v) = a C b C,
s_1 s_0(u') = s_1 s_0(v') = b C b A.
```
Also `u,v` have identical `A,B,C` abelianizations (and likewise `u',v'`).
Therefore, for every `n`, every conjugacy-invariant class function built from
abelianization and cycle products satisfies
```
K_n(u)=K_n(v),   K_n(u')=K_n(v').
```
Whether these pairs are genuinely conjugate in `G` is **OPEN**; the point is
that no depth of this cycle-product `K_n` can separate them.

**Coarsened `K` diagnostics on the explicit clique (COMPUTATIONAL).** Using
legitimate coarse class functions (conjugacy class in the exact level-5
quotient, or leaf-permutation cycle type at depth 5/6) inside the D53
recursion:
- `(k=9,m=3)` clique size 10: only **1** value of `K_1..K_4` at either
  base class function, although all 10 elements have distinct depth-6 and
  depth-7 quotient images.
- `(k=12,m=3)` clique size 56: `3--4` cycle-type values at `K_1`, at most
  `4--5` values of `K_4`; the level-5 group-conjugacy base gives at most 5.
These coarsened invariants do not certify pairwise nonconjugacy of the clique.
A finer class invariant (or a direct proof of distinct `G`-classes) is
required before any clique can feed D53-2.

## 4. Alternatives, `cc`, and finite quotient data

### 4.1 `cc` bounded structural contrast (COMPUTATIONAL CERTIFICATE / OPEN)

For `cc` (`A=(C,B), B=(B,A)sigma, C=(B,A)`):
- length-2 root-swapping words with one trivial section are
  `Bc,Cb -> (1,1)` (pure root swaps) and
  `aB -> (1,cA)`, `bA -> (aC,1)`. The nontrivial sections `cA,aC` are
  root-fixing, so there is no length-2 recursive cycle (D55).
- exhaustive reduced word search length `<=5` finds no root-swapping word
  with a one-sided section that is itself root-swapping. At length 4 there
  are 8 one-sided root-swap words (e.g. `ABcc -> (1,Ca)`, `CBca -> (Ac,1)`,
  `aaBC -> (1,ccAA)`), but their sections are root-fixing; length 3 and 5
  have zero one-sided root-swap words.
This proves the absence of a direct block cycle only through length 5; longer
blocks, multi-block cycles, or `q>=3` protocols remain **OPEN**.

### 4.2 Quotient/invariant alternatives (PROVED/CCOMPUTATIONAL limits)

- **Quotient transfer (D64-2):** an epimorphism `b -> Q` or `cc -> Q` with
  exponential conjugacy growth of `Q` would settle elimination. No such
  quotient was found. All recorded finite quotients have 2-power order
  (D55), and finite-level abelianizations have order 8 at depths 3--5.
  Normal-closure computations at depth 3--4 give quotients of order `4--8`
  after killing `A`, `B`, or `C`; no large non-solvable quotient is visible.
  This does not exclude an infinite quotient.
- **Abelianization/finite classes:** at level 5, `b` has 124 conjugacy
  classes among 16,384 elements (largest classes 512); `cc` has 200 among
  32,768 (largest classes 1024). The centers are both order 2. Generator
  centralizer sizes in `G_5` are `[64,32,128]` for `b` and `[64,32,64]` for
  `cc`. Thus finite quotients are far from abelian but have very large
  classes; these data neither prove exponential word-ball class growth nor
  prove class-poorness.
- **`q>=3` lifting:** for a binary root-fixing parent, full pair lifting has
  `delta=2`; by D53-2 any `q>2` protocol gives at most
  `exp(O(R^{log 2/log q}))`, not exponential, and `delta>q` is impossible by
  pigeonhole. Hence only `q=2` matched-cost (or a different invariant) can
  yield exponential classes via D53-2.

## 5. Could `b` or `cc` be class-poor? Exact unresolved condition

**Possibility not excluded.** Exponential word growth of `2423`/`866` is
recorded in the classification tables (D55), and neither group is virtually
solvable (A36 non-solvability all levels). A proof of exponential conjugacy
growth would eliminate them; a certified subexponential *upper bound* on
actual `G`-conjugacy classes in word balls would be a counterexample to T.
No such upper bound exists here. Finite quotient class counts and large class
sizes show that conjugacy classes in finite quotients are large, but this is
compatible with either asymptotic behavior and cannot decide it.

**Exact missing positive statement (D53-2/D65).** For `b`, one needs constants
`C,C_0,C'` and, for all sufficiently large scales, families `S_j` of pair­wise
non-conjugate elements (or pair­wise distinct values of a genuine `K`
invariant) represented by words of length `<=L_j`, with `M_j=|S_j|` above the
D53-2 base threshold, such that:
1. at least `M_j^2/(CC')` unordered pairs from `S_j` lift to root-fixing
   parents of length `<=2L_j+C_0` (matched `q=2`);
2. a constant fraction of those parents again belongs to an admissible
   family `S_{j+1}` of the same form;
3. the four-phase alphabet/weight cycle is respected (the weight-complement
   law must be compatible with the chosen families);
4. distinctness is certified by actual nonconjugacy or a finer invariant
   than the coarsened `K_n` that collapses the explicit clique.

**Exact missing negative statement.** A proof that every iterable `q=2`
family through this block transducer has compatible-pair density decaying
exponentially (or that all lifted parent words fall into boundedly many
actual conjugacy classes) would obstruct this mechanism; it would **not** by
itself prove subexponential conjugacy growth for all word balls of `b`.
No such all-level bound was proved.

## 6. Adversarial audit

- **Conventions:** all section identities use D53/D55 left action; `q_i`
  recursions and (D65-1.2--1.3) were rechecked symbolically; the reverse peel
  rules were verified against direct parent sections on sample pairs.
- **Mixed-clique proof:** D65-1 was checked computationally for all pairs up
  to `k=12` in the stated family, but the statement is proved all-`k` by the
  greedy invariant argument; it does not rely on those finite checks.
- **Cost:** a parent from `2k` blocks has `A,B,C`-length at most `4k`; any
  cancellation (`q0q1`, `q3q2`) only shortens it. The bound `<=4k=2*(2k)` is
  therefore a valid upper bound even though some block words are non-geodesic.
- **No finite-level extrapolation:** the density table, quotient class
  counts, centralizer data, clique K counts, and `cc` length-5 search are all
  labelled computational; none is used as an asymptotic claim.
- **K invariance:** all `K` diagnostics use full cycle products at
  root-swapping nodes; no abelianized section tree is used (D41 rule).
  Coarsened `K` values can only merge, never falsely separate, true classes;
  a single coarsened value therefore is not evidence of actual conjugacy.
- **Collision relations:** the relation `q1q2^2q1=q2q1^2q2` and the induced
  `P0` relation are handled explicitly; formal block words are never assumed
  injective.
- **D55 comparison:** D65-1 refines, not contradicts, D55's diagnostic: D55
  did not claim no mixed cliques exist; it observed arbitrary mixed pairs can
  fail and finite cyclic clique counts were small. We now prove explicit
  exponential ordered-word cliques but show they still do not iterate.
- **`cc` statement:** only bounded non-existence of block cycles is certified;
  longer blocks and all other lifting mechanisms remain open.

## 7. Exact open remainder and next step

**Open.**
1. **Iterability/density:** decide whether the four-phase `P0/P1`
   compatibility graphs admit an all-level family with constant compatible
   pair density and matched `q=2` parent length, or prove an all-level
   exponential-decay obstruction. The naive all-pairs construction fails in
   small exact windows; its generated sets have high-degree outliers and
   their dense core is untested.
2. **Conjugacy distinctness:** replace the coarsened `K`/cycle-type
   diagnostics by an invariant that separates the exponential clique words
   (or prove the clique collapses only by bounded factors). Exact all-`n`
   `K`-collapse pairs `q1^2q2 ~_K q1q2q1` and `q1q2^2 ~_K q2q1q2` must be
   kept separate from actual conjugacy, which is unknown.
3. **`cc`:** search longer block cycles / multi-block transducers and decide
   whether any matched `q=2` mechanism exists; the length-2 cycle absent and
   length<=5 one-sided search are only finite facts.
4. **Class growth verdict:** prove exponential conjugacy growth for 2423 or
   866, or a subexponential upper bound; U3 remains open. No quotient or
   finite-index subgroup route has been found.

**Next step (single focused tick).** Attack the iterability/density question
at the `P0/P1` mixed graphs directly: on the explicit `P0` clique, determine
whether the generated `P1` graph contains a dense core of size exponential
in `k` (e.g. via a structured subfamily, not just finite cliques), and in
parallel test one finer conjugacy invariant (e.g. cycle product in a deeper
finite quotient or a second-level section invariant) on the 56-word
`(k=12,m=3)` clique. If no structured core appears, try to prove a
degeneracy/entropy bound for the generated `P1` graph; that would turn the
finite density drop into a reusable obstruction for four-phase matched
lifting.

## 8. Reproducibility

Temporary single-threaded scripts under `/tmp/d65` (no shared files edited):

- `tools.py`: symbolic section recursion in `A,B,C`; verification of `q_i`
  recursions and D55 collision.
- `compat.py`, `analyze_compat.py`, `compat_counts.py`, `degrees.py`,
  `cliques.py`: exact `P0` compatibility DP, counts, degrees, cliques.
- `test_no11_boundary.py`: verification of D65-1 on all no-`11` endpoint-0
  equal-weight families `k<=12`; dual high-weight check separately.
- `phase_sim.py`, `phase_sim_high.py`, `phase_general.py`, `all_parents.py`,
  `phase_density.py`: phase transitions, greedy/all-path lifts, `P1`
  compatibility densities.
- `block_words.py`, `block_distinct_deep.py`, `find_collisions.py`:
  finite-quotient distinctness and collision relations.
- `Kmod.py`, `K_blocks.py`, `K_blocks_m5.py`, `K_counts_big.py`,
  `K_cycletype.py`: coarsened `K_n` diagnostics and exact collapse examples.
- `quotient_classes.py`, `centralizers.py`, `ab_n.py`: finite quotient class
  counts, centers, centralizers, abelianization sizes.
- `search_blocks.py`: one-sided root-swap block search for `b`/`cc` up to
  reduced length 5.

No heavy GAP/BFS; finite quotient closures only up to level 5 (order 32,768),
with all runs bounded and single-threaded.
