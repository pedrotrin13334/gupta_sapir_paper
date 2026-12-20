# Route D55 report: U3 binary a3 candidates, first-level section image, matched-cost block lifting, and classification IDs (2026-12-20)

Scope: focused Route D/A task on U3 candidates `a3_b6433869c4` (`b`) and
`a3_cc0577ec6c` (`cc`), using the D53 cycle-product invariant and
matched-cost criterion. Read D53, D42, A28/A29/A32/A34/A36, the
cross-route matrix, and the U3 recovery plan. No shared doc edited; only
this report written. Light single-threaded Python symbolic sections and
finite quotients up to depth 5; no heavy GAP/BFS; no parallel agents.
Labels: **PROVED**, **PROVED UNDER LITERATURE**, **COMPUTATIONAL
CERTIFICATE**, **COMPUTATIONAL**, **REFUTED / OBSTRUCTION**, **OPEN**.

## 0. Headline

1. **Exact recursions, root stabilizer and section pairs (PROVED).**
   With left action `g(xv)=rho_g(x)g_x(v)` and `(gh)_x=g_{rho_h(x)}h_x`,
   the A28/A29 recursions are verified. Both root images are `C_2`
   (`b`: swaps `B,C`; `cc`: swap `B`). Explicit five-generator Schreier
   sets of `St_G(1)` and all first-level section pairs are recorded in
   Section 1.
2. **First-level section image `L=psi(St_G(1))` (PROVED / COMPUTATIONAL
   / OBSTRUCTION).** `L <= G x G` is subdirect. Finite-level images have
   indices `b: 1,4,8,8,16` and `cc: 1,4,4,16,32` at levels `1..5`.
   `G' x G'` is **not** contained in `L`, and `L` is **not** the full
   preimage of its abelianization code or of any abelian quotient code
   (PROVED, with a level-4 finite certificate). The finite-level kernel
   `N_0` equals (for `m<=5`, except `cc,m=3`) the normal closure `H` of
   the supported section word `h`; `H x H <= L`. Thus finite index of `H`
   would imply finite index of `L`; whether `H` (equivalently `L`) has
   finite index is **OPEN**.
3. **A36 normal-closure identity does not give a regular-branch
   subgroup (REFUTED for the natural candidate).** A36's all-n
   `Q_m = <<V>>` is an irregular finite-level normal-generation identity
   used for derived length; it supplies no `K x K <= psi(K)` inclusion.
   For the natural infinite `K=<<V>>_G`, finite level 4 rules out
   regular branching over `K` (`|psi(K_4 cap St)|=64 < |K_3|^2=256`).
   Together with A32 (`G'`, `H` ruled out), no regular finite-index
   branching over these natural subgroups exists; branching over some
   other finite-index subgroup remains **OPEN**.
4. **Matched-cost block lifting: genuine new mechanism for `b`
   (PROVED one step, iterability OPEN).** In `b`, four length-2
   root-swapping blocks `q_0,q_1,q_2,q_3` form an exact recursive
   4-cycle with one-section recursions. Consequently, for every `k`,
   **every unordered pair** of block words over `{q_1,q_2}` of block
   length `k` lifts to a root-fixing parent of word length `<=4k`, i.e.
   matched cost `q=2` for children of word length `2k`. This proves one
   matched-cost lifting step at every scale. Iterability is blocked by a
   mixed-alphabet compatibility cycle; the exact missing ingredient is an
   iterable exponential clique/closure lemma at the mixed stages.
   No exponential conjugacy-growth claim is made.
5. **`cc` has no analogous 4-cycle (PROVED).** Its only length-2
   root-swap blocks with a trivial section are `A^{-1}B=(1,C^{-1}A)` and
   `B^{-1}A=(A^{-1}C,1)`; the nontrivial sections are root-fixing, so
   the root-swap block recursion closes immediately. Finite matched-cost
   lift cliques for `cc` are trivial or of size `<=2` nontrivial.
6. **Classification matched exactly (COMPUTATIONAL CERTIFICATE +
   PROVED UNDER LITERATURE).** Candidate `b` is automaton `4421`,
   minimally symmetric to and isomorphic to group **2423** of
   Bondarenko–Grigorchuk–Kravchenko–Muntyan–Nekrashevych–Savchuk–Šunić,
   arXiv:0803.3555; candidate `cc` is automaton `1554`, symmetric to and
   isomorphic to **866**. Both are recorded there as self-replicating,
   non-contracting, not free; exact quotient-size and growth-function
   entries are recorded below. No conjugacy-growth or type-poorness
   result for these groups was found.
7. **Finite type/K diagnostics only.** Cycle-type vocabularies at depths
   4,5 and on free-word balls `R<=5` stay small (`b`: 10/19 cumulative
   types; `cc`: 8/16). Coarsened `K_1,K_2,K_3` counts using finite
   quotient conjugacy classes remain small. These are finite-window
   clues only, not asymptotic type-poorness claims.

## 1. Recursions, root action, St(1), and L

### 1.1 Conventions and verification (PROVED)

Use left action `g(xv)=rho_g(x)g_x(v)`, so
`rho_{gh}=rho_g rho_h`, `(gh)_x=g_{rho_h(x)}h_x` (same convention as
D53/A28/A29). Lowercase denotes inverse. Generators:

- `b`: `A=(B,A)`, `B=(C,B)sigma`, `C=(A,A)sigma`.
- `cc`: `A=(C,B)`, `B=(B,A)sigma`, `C=(B,A)`.

Root images are both `C_2` (`b`: `varepsilon(A)=0`,
`varepsilon(B)=varepsilon(C)=1`; `cc`: `varepsilon(B)=1`,
`varepsilon(A)=varepsilon(C)=0`). Both are self-replicating and
level-transitive all `n` (A29). Exact symbolic runs reproduce all
recorded A29 identities, e.g. `b`: `hb=B C^{-1}=(p,q)` with
`p=B A^{-1}, q=C A^{-1}` and `wb=A B^{-1} A C^{-1}=(hb,1)`; `cc`:
`S=B C^{-1}` is the pure root swap with `S^2=1`, `h=C A^{-1}=(S,p)`,
`p=A B^{-1}` root swap with `s_1s_0=h`, and
`w=A B C^{-2} B C^{-1}=(h,1)`.

### 1.2 Explicit Schreier sets and section pairs (PROVED)

Transversal `{1,B}` for `St_G(1)` (index 2). Exact Schreier generating
sets and section pairs `(s_0,s_1)`:

**Candidate `b`:**
`St_G(1)=<A, B A B^{-1}, B^2, C B^{-1}, B C>`, with
```
A           -> (B, A)
B A B^{-1}  -> (B A B^{-1}, C B C^{-1})
B^2         -> (B C, C B)
C B^{-1}    -> (A B^{-1}, A C^{-1})
B C         -> (B A, C A)
```
(using free words after reduction; e.g. `C B C^{-1}` is `CBc`).

**Candidate `cc`:**
`St_G(1)=<A, B A B^{-1}, B^2, C, B C B^{-1}>`, with
```
A           -> (C, B)
B A B^{-1}  -> (A B A^{-1}, B C B^{-1})
B^2         -> (A B, B A)
C           -> (B, A)
B C B^{-1}  -> (A, B)
```
Hence `L=psi(St_G(1)) <= G x G` is generated as a subgroup by these five
pairs (and inverses). In both cases both coordinate projections are all
of `G` (directly checked from the words above), so `L` is subdirect.

### 1.3 Finite-level images of L (COMPUTATIONAL; exact small quotients)

Let `G_m` be the level-`m` quotient, `L_m <= G_m x G_m` the image of `L`.
Direct closure at `m<=4` (and level-5 kernel computation below) gives:

| `m` | `b`: `|G_m|, [G_m^2:L_m]` | `cc`: `|G_m|, [G_m^2:L_m]` |
|---|---|---|---|
| 1 | `2, 1` | `2, 1` |
| 2 | `8, 4` | `8, 4` |
| 3 | `32, 8` | `32, 4` |
| 4 | `256, 8` | `512, 16` |
| 5 | `16384, 16` (deduced) | `32768, 32` (deduced) |

The `m=5` entries follow from `N_{0,5}=N_{1,5}=H_5` and Goursat (Section
1.4); they were not obtained by a full `|G_5|^2` closure.

The images in finite abelianizations have indices
```
b:  m=1..4: 1, 4, 4, 4  in (G_m^ab)^2;
cc: m=1..4: 1, 4, 4, 8.
```
At `m=4`, `G_4^ab` is `C_2^3` for `b` (with independent `A,B,C` classes)
and has order 16 for `cc`. Thus `[G_4^2:L_4]` is twice the
abelian-image index in both cases: there is an extra nonabelian
restriction beyond abelianization. For `b`, the `F_2`-code at `m=4` in
coordinates `(x_a,x_b,x_c | y_a,y_b,y_c)` is cut out by
```
x_a + y_b + y_c = 0,     x_b + x_c + y_a = 0.
```
Its dimension is 4, index 4 in `(F_2^3)^2`.

### 1.4 Goursat kernels, `H`, and full-preimage obstruction

For a subdirect `L<=G x G`, let
`N_0={x:(x,1) in L}`, `N_1={y:(1,y) in L}`. Both are normal in `G`.
Finite-level computations give `N_{0,m}=N_{1,m}` for `m<=5`:

| `m` | `b`: `[G_m:N_{0,m}]`, `N_0` vs `H` | `cc`: `[G_m:N_{0,m}]`, `N_0` vs `H` |
|---|---|---|
| 2 | `4`, equal | `4`, equal |
| 3 | `8`, equal | `4`, larger than `H_m` |
| 4 | `8`, equal | `16`, equal |
| 5 | `16`, equal | `32`, equal |

Here `H=<<h>>_G`, `h=B C^{-1}` for `b` and `h=C A^{-1}` for `cc`.
At `m=5` the equality was proved by computing the image of `L` in
`(G_5/H_5)^2`: its kernel on either coordinate is trivial (sizes
`16`/`32` for `G_5/H_5`).

**PROVED (exact supported words):** `(h,1) in L` (from `wb`/`w`), and a
root-swap conjugate gives `(1,h') in L` with `<<h'>>_G=H`. Since `L`
projects onto each factor of `G`, conjugating by elements of `L` gives
all `G`-conjugates independently, so
```
H x H <= L.
```
Consequently, if `H` has finite index in `G`, then `L` has finite index
in `G x G`.

Finite-level orders of `G_m/H_m` from these computations (and A32 for
`m=6`) are
```
b:  m=2..6:  4, 8, 8, 16, 16
cc: m=2..6:  4, 4, 16, 32, 32
```
These are nondecreasing (`[G_m:H_m]=[G:H St(m)]`) and plateau every
other level. They suggest either eventual stabilization (if `H` is
closed finite index) or renewed doubling (if `H` has infinite index);
depth 6 alone does not decide it. Thus:

- **OPEN:** whether `H` (and hence whether `L`) has finite index.
- **PROVED (computational certificate at `m=4`):** `G' x G'` is **not**
  contained in `L`. Indeed `N_{0,4}` has the same size as `G_4'` but is
  not equal to it; choose `x in G_4'\N_{0,4}` and lift it to
  `g in G'` (surjectivity gives `pi_4(G')=G_4'`). If `(g,1)` were in
  `L`, then `(x,1)` would be in `L_4`, so `x in N_{0,4}`, contradiction.
- **OBSTRUCTION:** `L` is **not** the full preimage of its image in any
  abelian quotient (in particular not a finite abelianization code as in
  D53-3). Any such preimage contains `G' x G'`, which is impossible.
  This sharply contrasts with GS3/Hanoi3 in D53-3.

At `m=5`, if `H_5` is the kernel on both sides and `H_5 x H_5 <= L_5`,
then Goursat says `L_5/(H_5 x H_5)` is the graph of an automorphism of
`G_5/H_5`, giving `|L_5|=|G_5||H_5|` and hence the deduced indices in
the table.

## 2. A36 normal-closure Q_m=<<V>> and branching

A36 Lemma A36-L proves for every finite `m`:
```
Q_m := pi_0(G_m') = <<V_b>>_{G_{m-1}}   (b),
Q_m := pi_0(G_m') = <<V_cc>>_{G_{m-1}}  (cc),
```
with `V_b={A^{-1}C^{-1}B^2, A^{-1}B^{-1}A^2}` and
`V_cc={C^{-1}B,B^{-1}A}`. A36 also gives exact section identities for
`x_b=C^{-1}B^{-1}A^2` and `x_cc=A^{-1}C` with sections `V_b`, `V_cc`,
and uses them to prove `Q_{n-2} <= pi_0(<<x>>)` and the derived-length
recurrence.

**What A36 does and does not give (PROVED / OBSTRUCTION).**
- It gives an all-n **finite-quotient normal-generation and
  section-projection** identity; it is an irregular/weak-type control
  of derived sections, not a self-similar branching inclusion
  `K x K <= psi(K)`.
- The natural infinite subgroup `K=<<V>>_G` (whose finite images are
  `K_m=Q_{m+1}`) is **not** regular branch over itself. At level 4 we
  computed `K_4=<<V>>_{G_4}` (order 128 for both), its root-fixing
  subgroup (order 64), and the section image
  `psi(K_4 cap St(1)) <= G_3 x G_3` (size 64). But `|K_3|=16`, so
  `|K_3 x K_3|=256>64`. If `K x K <= psi(K)` held in the infinite
  group, every pair in `K_3 x K_3` would appear among sections of
  elements of `K_4 cap St(1)`, impossible. Equivalently, the exact
  enumeration shows `K_3 x K_3` is not contained in the section image.
  (Same failure at level 3.)
- A32 already ruled out regular branching over `G'` and over
  `H=<<h>>` by finite certificates. Thus all natural candidates
  (`G'`, `H`, `K=<<V>>`) are ruled out. A finite-index `K` with
  `K x K <= psi(K)` for some other `K` remains **OPEN**; A36 does not
  construct one.

## 3. D53 matched-cost analysis for conjugacy growth

### 3.1 Binary cost setup (PROVED)

For a root-fixing parent `g in St(1)` with sections `(s_0,s_1)`, D53-1
gives
```
K_{n}(g) = (id, v(g), unordered_multiset{K_{n-1}(s_0), K_{n-1}(s_1)})
```
(up to the coarser class-function choice). With two children, the
maximum branching exponent is `delta<=2`. By D53-2, an iterable
multiset lifting can prove exponential conjugacy growth only when
matched `delta=q=2`; `q>2` gives at most `exp(R^{log 2/log q})`,
`delta>q` is impossible by ball-counting. Here each appending generator
adds one letter to each raw section word, so reduced sections of a
length-`R` parent satisfy `|s_0|,|s_1|<=R` and
`|s_0|,|s_1| ≡ R (mod 2)`. Thus `q>=1`; matched `q=2` corresponds to
parent length `R≈2L` for two children of length `L≈2k`.

### 3.2 Exact four-block transducer in candidate `b` (PROVED)

Define reduced length-2 words
```
q_0=C^{-1}A,  q_1=A^{-1}B,  q_2=A^{-1}C,  q_3=B^{-1}A.
```
Exact symbolic sections in candidate `b`:
```
q_0=(q_1,1) sigma,
q_1=(q_2,1) sigma,
q_2=(1,q_3) sigma,
q_3=(1,q_0) sigma.
```
Thus every `q_i` is a root swap of word length 2, and each contributes
one block to exactly one of the two sections. For a word in the
`q`-blocks read left-to-right, the section pair transforms by:
```
i in {0,1}:  (s_0,s_1) -> (s_1 q_{i+1}, s_0),
i in {2,3}:  (s_0,s_1) -> (s_1, s_0 q_{i+1})     (indices mod 4).
```
This is an exact transducer on formal block words; group multiplication
may identify some block words (see below), but every transducer identity
is an identity in `G`.

**Theorem D55-1 (one-step matched-cost pair lifting; PROVED).**
Fix `k>=1` and let `S_k={q_1,q_2}^k` be the set of block words of length
`k` over `{q_1,q_2}`. Each word has reduced group-word length `2k`
(boundaries `B a`/`C a` do not cancel). For every unordered pair
`(u,v) in S_k x S_k`, there is a root-fixing parent `w in G`,
represented by `2k` blocks from `{q_0,q_1}`, whose first-level sections
are `(u,v)` (in one of the two orders). Hence
```
|w| <= 2*(2k) = 4k = 2 L,     L=2k.
```
*Proof.* Reverse the transducer from target `(u,v)`. Since all symbols
of `u` and `v` lie in `{1,2}`, the last symbol of the first coordinate
is always `q_1` or `q_2`, and is peeled by parent block `q_0` or `q_1`
respectively, producing predecessor `(v, u minus its last block)`; this
alternates coordinates. Equal lengths ensure the process never gets
stuck and ends at `(1,1)` after `2k` steps. Reversing the chosen block
sequence gives the parent over `{q_0,q_1}`. Even block count makes it
root-fixing. ∎

In particular this is a genuine all-`k` matched-cost `q=2` lifting step
with `M=2^k` formal child words, realized at parent length `<=4k`.

**Obstruction/relation (PROVED).** The map from formal block words to
`G` is not injective. The earliest collision is at block length 4:
```
q_1 q_2^2 q_1 = q_2 q_1^2 q_2
```
both sides have root trivial and literally the same reduced sections
`(B^{-1} C, A^{-1} C B^{-1} A)=(bC,aCbA)`, hence are equal in `G`.
Finite level images of all 16 words of `{q_1,q_2}^4` give 15 distinct
elements at levels 4..7 (the pair above is the collision). This
collapse must be controlled in any all-`k` distinct-class count.

### 3.3 Why iterability is not yet closed (OPEN)

Under the block transducer, source alphabets cycle:
```
U_0={1,2} --all pairs valid--> P_0={0,1}
P_0 --needs mixed compatibility--> U_1={3,0}
U_1 --all pairs valid--> P_1={2,3}
P_1 --needs mixed compatibility--> U_0={1,2}.
```
When the target alphabet is contained in `{1,2}` (peelable from
coordinate 0) or in `{3,0}` (peelable from coordinate 1), arbitrary
equal-length pairs are valid; this is the theorem above. At the mixed
alphabets `P_0={0,1}` and `P_1={2,3}`, an arbitrary pair can get stuck:
a necessary condition is equal numbers of `1` symbols, and further
ordering constraints remain. Thus the parent words produced after two
steps fall into a mixed alphabet where not all pairs are valid. This is
the exact missing ingredient for D53-2 iteration.

Finite diagnostic (COMPUTATIONAL, free cyclic conjugacy classes over the
mixed alphabet `{0,1}`): for block lengths `k=4..10`, the largest
computed pairwise-compatible cyclic cliques (allowing rotations) have
sizes
```
k:       4   5   6   7   8   9   10
clique:  2   2   3   4   7   11  16
```
(total binary necklace counts at `k=8,9,10`: 36, 60, 108). The selected
classes at `k=10` all have four `1` symbols. These are small finite
graphs; they do not prove an exponential clique, nor that such a clique
is closed under the preceding uniform lifting. No exponential-growth
claim is made.

**For `cc` (PROVED structural contrast).** Enumerating all reduced
length-2 root-swapping words, the only ones with a trivial section are
```
B C^{-1}, C B^{-1}  (pure root swaps, sections (1,1)),
A^{-1}B=(1,C^{-1}A),  B^{-1}A=(A^{-1}C,1).
```
The nontrivial sections `C^{-1}A` and `A^{-1}C` are root-fixing, so the
root-swap block recursion does not close into a cycle. Finite
free-conjugacy class lift graphs for `cc` at cost `q=2` gave a maximal
loop-clique with only the identity plus two nontrivial classes
(`C A^{-1}`, `A^{-1}C` in one normalization), versus a four-class
nontrivial clique for `b`; no matched block mechanism was found for
`cc`.

## 4. Finite K-invariant and cycle-type diagnostics

### 4.1 D53 cycle-product diagnostics (COMPUTATIONAL only)

Using the genuine D53 cycle-product recursion (at root-swap nodes use
the full product `s_1s_0`, never an abelianized section tree; D41
compliant), coarsened by conjugacy classes in the exact finite quotient
`G_4` as base invariant, the numbers of distinct values on free-reduced
words of exact length `R` are:

| candidate | `R` | `K_1` | `K_2` | `K_3` |
|---|---|---|---|---|
| `b` | 1 | 4 | 5 | 5 |
| `b` | 3 | 8 | 16 | 28 |
| `b` | 4 | 15 | 21 | 24 |
| `b` | 5 | 8 | 25 | 111 |
| `cc` | 1 | 6 | 6 | 6 |
| `cc` | 3 | 10 | 16 | 26 |
| `cc` | 4 | 25 | 44 | 53 |
| `cc` | 5 | 12 | 22 | 60 |

These use finite-quotient conjugacy classes as a valid coarse base, not
the full infinite-group conjugacy relation; they are lower diagnostics,
not asymptotic bounds.

### 4.2 Cycle-type vocabulary at small depth (COMPUTATIONAL only)

On all free-reduced words of length `R<=5`, full permutation cycle types
on level 4 and level 5 give cumulative counts:

| candidate | depth 4, `R<=5` | depth 5, `R<=5` |
|---|---|---|
| `b` | 10 types | 19 types |
| `cc` | 8 types | 16 types |

Exact-length counts are small and nonmonotone because of parity
constraints. These windows are too small to support any asymptotic
type-poor or type-rich claim; moreover D37/D42 warn that type-poorness
does not imply class-poorness.

## 5. Classification identification (arXiv:0803.3555)

Using the numbering in §6 of Bondarenko–Grigorchuk–Kravchenko–Muntyan–
Nekrashevych–Savchuk–Šunić, *On classification of groups generated by
3-state automata over a 2-letter alphabet* (Algebra Discrete Math. 2008;
arXiv:0803.3555; source tables §§6–8), with states `0=A,1=B,2=C`:

- `b` recursion `A=(B,A), B=(C,B)sigma, C=(A,A)sigma` has automaton
  number `4421`; the full 24-element symmetry orbit contains `2423`, and
  the classification table gives `4421 ~ 2423 ≅ 2423`.
- `cc` recursion `A=(C,B), B=(B,A)sigma, C=(B,A)` has automaton number
  `1554`; its symmetry orbit contains `866`, with
  `1554 ~ 866 ≅ 866`.

The classification representative recursions and recorded data are:

- **Group 2423 (`b`):**
  `a=sigma(b,a), b=sigma(c,c), c=(c,a)`.
  Contracting: **no**. Self-replicating: **yes**.
  Quotient factor sizes `|G/St(n)|`, `n=0..8`:
  `2^0,2^1,2^3,2^5,2^8,2^14,2^25,2^47,2^90`.
  Growth-function values `gamma(n)`, `n=0..5`:
  `1,7,37,187,937,4687`.
  Proof note: `ac` and `c` have infinite order; non-contracting; not
  free. Relators listed there are not claimed to form a presentation.
- **Group 866 (`cc`):**
  `a=sigma(b,a), b=(a,c), c=(b,a)`.
  Contracting: **no**. Self-replicating: **yes**.
  Quotient factor sizes `n=0..8`:
  `2^0,2^1,2^3,2^5,2^9,2^15,2^26,2^48,2^92`.
  Growth-function values `n=0..5`:
  `1,7,35,165,769,3575`.
  Proof note: `c^{-1}b` and `b^{-1}a` have infinite order;
  non-contracting.

The quotient-size sequences match our exact finite orders (`b` through
`n=8`, `cc` through `n=8`), confirming the symmetry/convention match.
The classification tables contain no conjugacy-growth or type-poorness
verdict for 2423 or 866; those remain OPEN. (No claim from growth
function's first five values is made.)

## 6. Attempts and outcomes

1. **Root stabilizer/section image:** SUCCESS on exact generators,
   section pairs, subdirectness, level-4 nonabelian restriction and
   non-preimage obstruction; finite-index question reduced to `H` and
   left OPEN.
2. **Branching over A36 subgroups:** OBSTRUCTION. `Q_m=<<V>>` does not
   yield regular branching; `K=<<V>>` is refuted at level 4, joining A32
   refutations for `G'` and `H`.
3. **Matched-cost cycle-product lifting:** PARTIAL BREAKTHROUGH.
   Exact 4-block one-sided transducer for `b` gives all-pairs matched
   `q=2` lifting for every block length `k`; iteration across mixed
   alphabets is the exact remaining gap. `cc` lacks the 4-cycle. No
   exponential family proved.
4. **Type/K diagnostics:** COMPUTATIONAL finite windows; no asymptotic
   conclusion.
5. **Classification:** EXACT IDENTIFICATION to 2423 and 866 with
   verified finite data.

## 7. Adversarial audit

- **Conventions:** all symbolic sections use the D53/A29 left-action
  formula `(gh)_i=g_{sigma_h(i)}h_i`; finite-level orders reproduce A27/
  A29/A32 data, and classification quotient sizes match exactly, so the
  4421/1554 matching is convention-consistent.
- **Group word length vs free reduced word length:** free-word
  enumeration was used only for diagnostics unless explicitly stated.
  The block theorem's length bounds hold in the actual group because
  each block has word length 2 and parent length is at most sum of block
  lengths; exact relations can only shorten words. The relation
  `q_1q_2^2q_1=q_2q_1^2q_2` shows formal block words are not group
  elements injectively.
- **Finite level is not all-n:** finite indices, `N_0` identifications,
  K counts, cycle types and clique data are labeled COMPUTATIONAL.
  Finite-index statements for `L`/`H` and asymptotic class growth are
  not overclaimed. The all-n statements are only exact symbolic
  identities, Schur/Goursat deductions, the 4-block transducer theorem,
  and finite-obstruction certificates (which are decisive when they
  contradict a hypothetical infinite inclusion via projection).
- **Free conjugacy vs G-conjugacy:** class-graph diagnostics initially
  overcounted cyclically non-reduced representatives (e.g.
  `A^{-1}(C B C^{-1})A` is conjugate to `C B C^{-1}`). All reported
  class/clique numbers use cyclically reduced canonical free conjugacy;
  they are still only free-conjugacy diagnostics, not claims of
  distinctness in `G`.
- **D41 compliance:** the `K` diagnostics use full cycle products at
  root-swap nodes, not abelianized section trees. Block lifting uses
  root-fixing parents and unordered child multisets, so no root-swap
  coboundary issue arises.
- **D53 threshold:** no exponential rate is claimed; a one-step matched
  lift alone is not iterable, and D53-2 requires iterability plus
  distinct `K` values above the binomial/fixed-point threshold.

## 8. Exact open remainder and cross-route reuse

**Open.**
1. Decide whether `H=<<h>>_G` has finite index (equivalently whether its
   finite-level quotient orders `4,8,8,16,16` / `4,4,16,32,32` keep
   jumping or stabilize). If `H` is finite index, then `L` is finite
   index; if one can prove `N_0=H` and `H` infinite index, then `L` is
   infinite index. This also decides whether the Goursat quotient is
   finite.
2. Prove/refute existence of an iterable exponential clique at the
   mixed block alphabets `P_0={0,1}`, `P_1={2,3}` in the `b` block
   transducer, and control the block-word collapse relation and
   `K`-value distinctness. Either closes exponential conjugacy growth
   for `b` (disqualifying the U3 candidate) or yields an exact
   obstruction.
3. Identify whether any finite-index `K` (other than `G'`, `H`,
   `<<V>>`) satisfies `K x K <= psi(K)`.
4. Determine type-poor/type-rich and conjugacy growth for both
   classified groups 2423 and 866; no literature result found.

**Cross-route reuse.**
- The exact 4-block one-sided section transducer is a reusable template
  for any binary automaton having length-2 root-swap blocks with
  one-sided sections: it gives a direct matched-cost `q=2` pair-lifting
  mechanism, generalizing the Basilica positive-word lifting.
- The Goursat/finite-level kernel method (`N_0` vs `H`, `G'` inclusion
  certificate) is reusable for any Route D candidate: finite
  non-containment of `(G',1)` immediately rules out full-abelianization
  section codes, and the `H x H <= L` criterion reduces finite index of
  `L` to finite index of a single normal closure.
- The level-4 finite-section obstruction to `K x K <= psi(K)` is a cheap
  certificate reusable whenever an all-n normal-generation identity
  might be mistaken for a branching inclusion (A36-type reductions).
- For Route A/B/C: the classification IDs 2423/866 and their exact
  quotient sequences give exact testbeds for derived-length, shell and
  kernel-ball work; the block transducer is a source of exact short
  section formulas.

## 9. Reproducibility

Temporary single-threaded Python scripts (no shared files edited):
- `/tmp/d55/core.py`: exact symbolic section recursion, generator and
  inverse sections, free reduction.
- `/tmp/d55/finite.py`: exact binary tree permutations and finite
  quotient closures (levels 1..5).
- `/tmp/d55/Lcheck.py`, `/tmp/d55/Lab.py`, `/tmp/d55/N0_mod_H.py`:
  Schreier pairs, finite-level `L_m`, abelianized images, kernels modulo
  `H` (levels 2..5).
- `/tmp/d55/group_utils.py`, `/tmp/d55/quotient_probe.py`,
  `/tmp/d55/KH_probe.py`, `/tmp/d55/level5_probe.py`: finite
  abelianizations, Goursat quotients, `K` vs `H` comparisons.
- `/tmp/d55/K_branch_check.py`: level 3/4 check refuting regular
  branching over `K=<<V>>`.
- `/tmp/d55/block_transducer.py`: formal `q`-block transducer and
  compatibility cliques; `/tmp/d55/reverse_solver.py`: reverse lift
  search; `/tmp/d55/iter_proper.py`: canonical free-conjugacy lift
  graphs for `b`/`cc`.
- `/tmp/d55/cycle_types.py`, `/tmp/d55/K_diag.py`,
  `/tmp/d55/K_conj_diag.py`: finite cycle-type and coarsened `K_n`
  diagnostics.
- `/tmp/d55/lit/src/`: extracted arXiv:0803.3555 source used only to
  read the classification tables and numbering; no code was executed
  from it.
