# Route D39 report: Basilica conjugacy growth after D37/D33; bounded weak-branch localization, e^{cR^σ} lower bound, exponential section-tree signal (2026-12-19)

Scope: single focused agent on Basilica `B=<a,b>`, `a=(1,b)σ`, `b=(1,a)`, after D33/D37. Read D33-D37 reports and the D-C/D33-D37 ledger rows. No shared doc edited. Labels: **PROVED**, **PROVED UNDER LITERATURE**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **GOAL/OPEN**.

## 0. Headline

1. D37 proved Basilica is type-poor (`T_B(R)=exp(O(log^3 R))`) but did **not** bound conjugacy growth. Whether Basilica is a counterexample to `T` (exponential word growth => exponential conjugacy growth) remained open.
2. **PROVED**: weak branching is enough for a Fink-type conjugacy-growth recursion when the branch embedding has bounded word cost. For Basilica `B'=<c,d,e>` the embedding `B' x B' <= ψ(B')` has explicit localization cost `<=12` in the `B'`-generators. Hence
   `f_B(R) >= exp(c R^σ)` for some `c>0`, `σ=log 2/log 24 ≈0.218`.
   Finite-index regular branching is **not** essential for this recursion; bounded localization plus an invariant multiset of conjugacy classes of sections suffices.
3. **COMPUTATIONAL / strong positive evidence**: the abelianized depth-`d` section tree is a rigorous `B`-conjugacy invariant. For positive words `{a,b}^R`, the exact number of distinct canonical colored section trees grows exponentially-looking up to `R=14`: `2,4,7,14,25,48,89,169,317,601,1125,2120,3977,7483` (versus `2^R`). In particular there are at least 7483 distinct `B`-conjugacy classes in the positive-word ball at length 14. No asymptotic injectivity/exponential proof was completed.
4. **OPEN**: no exponential lower bound `f_B(R)>=exp(cR)` and no subexponential upper bound were proved. Basilica is therefore not certified as a counterexample to `T`; present exact invariant data point against subexponential conjugacy growth.

## 1. Attempt 1: bounded localization in the weakly branch subgroup B' (PROVED)

Use D33 generators and identities (`c=abAB`, `d=aa b AA B`, `e=A d a = abAABa`, all free-reduced; `B`-lengths 4,6,6; `B'=<c,d,e>`, 3-generated).
Sections at level 1:
`c=(u,a^{-1})`, `u=bab^{-1}`, `d=(1,c^{-1})`, `e=(c^{-1},1)`,
`b c b^{-1}=c`, `b e b^{-1}=e`, `b d b^{-1}=c^{-1}dc`,
`a c a^{-1}=d c^{-1}`, `a d a^{-1}=e`, `a^{-1} c a=c^{-1}e`.

From these:
`u c u^{-1}=c^{-1}d`, `u d u^{-1}=c^{-1} d e d^{-1} c`.

Explicit words in `{c,d,e,C,D,E}` (length in the intrinsic `B'`-metric) with the indicated first-level sections (checked symbolically against the section homomorphism and by finite-depth permutation checks at depth 7):

| localized element | word | length |
|---|---|---|
| `(c,1)` | `E` | 1 |
| `(d,1)` | `E c E C` | 4 |
| `(e,1)` | `c e C c E c E C C c E C` | 12 |
| `(1,c)` | `D` | 1 |
| `(1,e)` | `D c D C` | 4 |
| `(1,d)` | `c D c D C C` | 6 |

Derivation of the non-obvious ones: `c e c^{-1}=(d^{-1}c,1)`, hence `E c E C` gives `(d,1)`; putting `q=(d^{-1}c,1)=c e c^{-1}` and `r=(c^{-1} d e d^{-1} c,1)=c(d,1)c^{-1}`, then `q r q^{-1}=(e,1)` (length 12). For the second coordinate, `c d c^{-1}=(1,e^{-1}c)`, so `(c d c^{-1}d)^{-1}=(1,e)`; and conjugating `(1,e)` by `c`, whose section at 1 is `a^{-1}`, gives `(1,a^{-1}ea)=(1,d)` using `a^{-1}e a=d`.

**D39-1 (PROVED).** Every pair `(x,y) in B' x B'` has a lift in `B'` of intrinsic `B'`-word length at most `12(|x|_{B'}+|y|_{B'})`. Consequently, for the intrinsic `B'` ball, pair-lifts of two words of length `<=n` have length `<=24n`.

## 2. Weak-branch conjugacy recursion (PROVED)

Let `N(n)` be the number of **`B`-conjugacy classes** meeting the intrinsic radius-`n` ball of `B'`. Conjugation by an element of `B` either fixes or swaps the two first-level subtrees and conjugates the two first-level sections by elements of `B`. Hence the unordered multiset of the two `B`-conjugacy classes of the sections is invariant under `B`-conjugation.

Choose one representative `x_i` for each of the `N(n)` classes. By D39-1, lift each unordered pair `{x_i,x_j}` to `w_{ij} in B'` with first-level sections `(x_i,x_j)`, of `B'`-length `<=24n`. If `w_{ij}` and `w_{kl}` were `B`-conjugate, the invariant multisets would force `{i,j}={k,l}`. There are `N(n)(N(n)+1)/2` unordered pairs, hence

\[
  N(24n) \ge \frac{N(n)(N(n)+1)}{2}.
\]

**D39-2 (PROVED).** `N(1)>=2` (identity and `c` are non-conjugate). Iterating the recurrence:
`N(24)>=3`. With `M_k=N(24^k)/2`, for `k>=1` we get `M_{k+1}>=M_k^2`, `M_1>=3/2`, so `N(24^k)>=2(3/2)^{2^{k-1}}`. Therefore for an absolute `c>0` and

\[
  \sigma=\frac{\log 2}{\log 24}\approx 0.2181,
  \qquad N(R)\ge \exp(c R^\sigma).
\]

Using `B'`-generators of `B`-length `<=6`, `B'_n <= B_{6n}`, so for `f_B(R)` = number of `B`-conjugacy classes meeting the `B`-ball `B_R`:

\[
  f_B(R)\ge N(\lfloor R/6\rfloor)\ge \exp(c' R^\sigma).
\]

**Audit / scope.** (i) This does **not** use finite index of `B'` in `B`; `B/B'≅Z²` is irrelevant to the recursion. (ii) It does not claim `N` and `B'`-conjugacy coincide: using `B`-conjugacy classes and the section multiset is precisely what makes the invariant valid under conjugation by all of `B`. (iii) The exponent `σ<1` is the same Fink bottleneck: every branching step costs constant factor `24>1`; hence this argument cannot give exponential growth. (iv) Applying the recursion to `B'`-conjugacy classes directly would be invalid because sections of conjugators in `B'` live in general in `B`, not in `B'`.

## 3. Attempt 2: abelianized section-tree conjugacy invariant and exponential finite-range signal

Let `α:B→B^{ab}≅Z²` be abelianization (`a→(1,0)`, `b→(0,1)`). For `g in B` and depth `d`, let `g_v` be its section at vertex `v in {0,1}^d` and label `v` by `α(g_v) in Z²`. Under conjugation `hgh^{-1}`, sections are conjugated by sections of `h` and their vertices are permuted by the rooted binary-tree automorphism induced by `h` on level `d`; abelianization is conjugacy-invariant. Therefore the isomorphism class `T_d(g)` of the rooted binary tree of depth `d` with leaf labels `α(g_v)` is a rigorous `B`-**conjugacy invariant**.

For positive words `w in {a,b}^*`, no cancellation occurs in section recursion. Scanning `w` left-to-right, the first-level sections `(s0,s1)` evolve by
- append `b`: `(s0,s1) -> (s0, s1 a)`;
- append `a`: `(s0,s1) -> (s1, s0 b)`.
Repeating recursively to depth `R` and taking leaf counts `(#a,#b)` gives `T_R(w)` exactly. Empty subtrees are represented by a single zero symbol (for positive words a nonempty section never has both children empty, so this loses no tree information).

Exact enumeration of canonical unordered colored trees for all `2^R` positive words of length `R` (depth `R`) gives:

`R=1..14: 2, 4, 7, 14, 25, 48, 89, 169, 317, 601, 1125, 2120, 3977, 7483`.

([Counts computed single-threaded; exact exhaustive enumeration.]) Distinct canonical trees give distinct `B`-conjugacy classes, so in particular there are at least 7483 distinct `B`-conjugacy classes represented by positive words of length 14. Growth up to `R=14` has ratio `~1.88` per letter; maximum fiber of the tree map at `R=14` is 16, average `~2.19`. This is **COMPUTATIONAL**, not a proof of exponential asymptotic growth.

A possible route to an asymptotic injection was isolated: call a positive word `w` **good** if `|w|<=2`, or if its first-level section lengths differ and both sections are good. If all sibling section lengths are unequal, the unordered tree recovers the ordered section pairs recursively; the recurrence `φ(w)=(s0,s1)` is invertible from ordered pairs (the last letter is read from the last letter of `s1`), so `T` is injective on good words. Exact counts of good words are exponential-looking (`R=1..15`: `2,4,8,8,26,28,84,128,238,296,724,1220,2436,3040,8276`), but a closed-form/substitution lower bound or valid family proof was not completed. This is the cleanest remaining route to `f_B(R)>=exp(cR)` via section trees.

## 4. Attempt 3: finite level quotients (COMPUTATIONAL, weak)

For the actual permutation action on depth `n` (`2^n` leaves), quotient orders computed were `|B_2|=8`, `|B_3|=64`, `|B_4|=4096` (exponents `3,6,12`; `|B_5|=2^23≈8.4e6`, too heavy, skipped). This differs from the prompt's listed "`G4=128,G5=1024,G6=8192`"; the latter appears to refer to a different quotient/indexing, while these are exact level quotients of the given wreath recursion.

For `B_4` (order 4096):
- total conjugacy classes in the quotient: `64`;
- cumulative number of quotient conjugacy classes met by the image of the radius-`R` ball for `R=0..16`:
  `1,5,11,15,23,29,33,39,45,47,51,53,56,58,62,62,64`.
- quotient ball diameter `16`; ball layer sizes: `1,4,10,24,50,92,162,264,381,492,580,618,580,446,258,108,26`.

For levels 2 and 3 total quotient class counts are `5` and `13`. Each quotient conjugacy class count gives a lower bound on the number of `B`-conjugacy classes meeting the ball (non-conjugate images imply non-conjugate preimages), but these bounds saturate at 64 and are far weaker than the section-tree invariant (7483 at length 14). They do not settle the asymptotic question.

## 5. Adversarial audit

1. **Localization identities.** All six localized words were checked by exact root-section formulas and by finite permutation evaluation at depth 7. The group identities `u c u^{-1}=c^{-1}d`, `u d u^{-1}=c^{-1}d e d^{-1}c` follow algebraically from D33; finite checks only corroborate.
2. **Conjugacy invariance.** D39-2 uses `B`-conjugacy (not `B'`-conjugacy) and the multiset of first-level `B`-classes. The `B`-action on level 1 has order 2, so it only preserves/swaps coordinates. No finite-index assumption is hidden.
3. **Lower-bound transfer.** `B'`-word length `n` gives `B`-word length `<=6n` using the fixed expressions of `c,d,e`. Constants tracking does not change the exponent `σ=log2/log24`.
4. **Section-tree computation.** Positive words have no inverse cancellation, so the recurrence is exact; a computational check against direct wreath products was performed earlier (D35/D37) and the recurrence agrees. A distinct canonical abelianized tree implies non-conjugacy in `B`, independent of whether the two expressions equal in `B` (equality would force equal abelianized section trees).
5. **No overclaim.** The counts `T_R` through `R=14` are finite-range computational evidence only. The good-word injectivity lemma is conditional on proving exponentially many good words. No exponential conjugacy lower bound and no subexponential upper bound is asserted.
6. **Finite quotient discrepancy.** The level quotient orders found are `8,64,4096` for n=2,3,4; the prompt's values would require clarification of indexing/quotient before using them. The computation here is from the explicit tree permutations.

## 6. Exact open remainder

1. **Basilica vs T.** Prove `f_B(R)>=exp(cR)` (for example by proving exponentially many good positive words, or another matched-cost conjugacy injection), or prove `f_B(R)=exp(o(R))` to refute T. Neither is established.
2. **Weak-branch exponent.** The proved bound is `exp(cR^{log2/log24})`; optimizing the localization constant does not change `σ<1`. A genuinely matched-cost branching argument or a non-multiset invariant is needed for exponential growth.
3. **Section-tree injectivity.** Proving exponential lower growth for the recursively asymmetric ("good") words, or finding a substitute injective family over `{a,b}`, would settle into a rigorous exponential lower bound using the already-proved conjugacy invariant `T_d`.
4. **Divisors.** No upper bound on conjugacy growth beyond `|B_R|`; D37 type-poorness of cycle types does not constrain conjugacy classes.

## 7. Reproducibility

All computations were inline, single-threaded Python (bytes permutations up to level 4; exhaustive canonical-tree enumeration for positive words up to length 14; memoized section recurrence). No GAP, no heavy BFS, no files written except this report. Runtime under a few seconds per script; the level-5 quotient was recognized as order `2^23` and skipped to keep the desktop light.
