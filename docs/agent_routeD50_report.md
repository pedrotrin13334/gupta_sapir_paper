# Route D50 report: exact four-letter segment criterion, zero-coordinate obstruction, and general `Bas_s(O_m^d)` composition map (2026-12-20)

Scope: focused agent following D49/D48/D44/D43. Target `Bas_2(O_2^2)` and general `Bas_s(O_m^d)` with `d>1`. No shared doc edited. Labels: **PROVED**, **COMPUTATIONAL**, **OPEN**.

## 0. Headline

1. **D50-1 (PROVED, verified computationally `L<=6`): exact segment compatibility criterion for all four letters** in `Bas_2(O_2^2)` (common composition, at least one `g3`). It extends D49-3 from `{g1,g3}` to full alphabet and shows compatibility depends only on cyclic segment `T`-counts and zero/nonzero tail `N`-runs.
2. **D50-2 (PROVED): zero-coordinate obstruction.** For common-composition positive-word lifting, if any coordinate of the composition is `0`, then after at most four phases some phase has `c_1=0`; in that phase no nontrivial compatible pair exists (apart from trivial pure-`g3` classes). Hence any infinite common-composition lifting family must start with all four counts positive.
3. **D50-3 (PROVED): general composition map `T` for `Bas_s(O_m^d)`.** `T` is a weighted single permutation cycle on the `ds` coordinates: weight `m` except for `d-1` weight-`1` steps. Therefore
   `T^{ds}=m^{ds-d+1} I`, critical per-phase branching exponent `m^{1-(d-1)/(sd)}`, and full `m`-ary multiset lifting is impossible for every `d>1` (at `d=1` it matches exactly).
4. **Restricted lifting remains OPEN.** Zero-tail signature cliques exist and lift locally, but parent compatibility screens give effective exponents below `8^{1/4}`; no closed restricted family or exponential lower bound is proved. `Bas_2(O_2^2)` and all `d>1` remain OPEN; no class-poor claim is made.

## 1. D50-1: exact four-letter segment criterion

Use the D49 reverse scan for sections `(u,v)` of a positive parent: active `g1` pops and toggles active coordinate; paired `g3` pops from both and keeps active; active `g0` or `g2` pops and keeps active; failure if active is empty while the other word is nonempty, or if active `g3` faces non-`g3`.

Project letters to `N` (`g0,g2`), `T` (`g1`), `S` (`g3`). Validity depends only on this projection: `N` and `T` never inspect the other coordinate, and `S` requires both suffixes `S`.

Let `u,v` be cyclic words of common composition with `m=#S>=1`. Cut each cyclic word at its `S`'s; reading in reverse-scan direction, each gap between successive paired `S`'s is a word over `{N,T}`. Write it as
`(N* T)^{a_i} N^{e_i}`
(so `a_i=#T` in the gap and `e_i` is the trailing `N`-run before the next `S` in scan order). Align the `S`'s of `u,v` by a cyclic shift and fix active coordinate `A` or `B` at the start of a gap. Scanning a gap consists of alternating turns: the active coordinate consumes one `N*T` block (popping its `N`'s then its `T`, toggling active), or, if it has no `T` left, consumes its `e` trailing `N`'s and hits `S`. Thus:

- if active is `A` (word `u`): success in the gap iff
  - `a_i=b_i` and `f_i=0` (then active stays `A`), or
  - `a_i=b_i+1` and `e_i=0` (then active flips to `B`);
- if active is `B`: success iff
  - `b_i=a_i` and `e_i=0` (stays `B`), or
  - `b_i=a_i+1` and `f_i=0` (flips to `A`).

Any other case fails. Here `(b_i,f_i)` are the corresponding gap data of `v`. The criterion holds if some cyclic alignment, some initial active coordinate, and the (fixed cyclic) direction of traversal satisfy all `m` gap transitions. Since `sum a_i=sum b_i=c_1`, the number of `+1` and `-1` differences agrees, so the number of flips is even and cyclic state consistency is automatic.

**Verification (COMPUTATIONAL).** Exhaustive comparison with the deterministic reverse lift over all cyclic words of length `<=6` with common composition and at least one `g3` (5964 unordered pairs) gave 0 mismatches. At `m=0` (no `g3`) we retain D48-2.

**Consequence.** Validity depends only on the signature `((a_i, 1_{e_i>0}))`: internal `N`-placements, neutral flavours, and exact `e_i>0` values do not affect compatibility. In particular, if all `e_i=0`, the criterion reduces to the D49-3 alternating-gap rule.

## 2. D50-2: zero-coordinate obstruction

For `Bas_2(O_2^2)`, D49-2 gives
`T(c)=(2c_1,2c_2,c_3,2c_0)`, a weighted 4-cycle with product `8`; hence `T^4=8I`. If a common composition `c` has any zero coordinate, then the coordinate `c_1` equals zero at some phase within the next four iterations (`T` moves a zero cyclically among the four coordinates).

Suppose at that phase `c_1=0`. Then all words have no `g1` (`T=0`). In the reverse scan the active coordinate never toggles, so the inactive coordinate can be consumed only by paired `g3` pops; hence every word in a valid pair must have one coordinate consisting solely of `g3`'s. With common composition `c`:

- if `c_0+c_2>0`, both words contain an `N` letter, so neither can be pure `g3`; there are **no** valid pairs;
- if `c_0=c_2=0`, the words are powers `g3^k`; up to conjugacy there is only one positive class (and lifting gives the single class `g2^k`, then the single class `g1^{2k}`).

Therefore no infinite common-composition lifting family with at least two classes can pass through a zero-coordinate composition. In particular, any infinite common-composition family must have `c_0,c_1,c_2,c_3>0` from the start. This explains structurally why D48-2's no-global family stalls after two phases.

## 3. D50-3: general composition map `T` for `Bas_s(O_m^d)`

Write the generators as `x_{i,j}` (`0<=i<s`, `0<=j<d`) with the D44-2 recursions. Take an `m`-tuple of positive sections all of common composition `c=(c_{i,j})`. Reverse counting (D44-2) gives:

- parent `x_{0,0}` count: `m c_{s-1,d-1}`;
- parent `x_{i+1,j}` count (`0<=i<=s-2`): `m c_{i,j}`;
- parent `x_{0,j+1}` count (`0<=j<=d-2`): `c_{s-1,j}` (synchronized global pops consume one copy from each of the `m` coordinates).

Thus `T` is a weighted permutation of the `ds` coordinates with source-to-target map
`(i,j)->(i+1,j)` (`i<s-1`), `(s-1,j)->(0,j+1)` (`j<d-1`), `(s-1,d-1)->(0,0)`.
This is a single cycle of length `ds`, with weight `m` except at the `d-1` steps `(s-1,j)->(0,j+1)` (`j<d-1`), of weight `1`. Hence
`T^{ds}=m^{ds-d+1} I`. Therefore:

- full `m`-ary multiset lifting over common positive compositions has branching exponent `m` per phase, product `m^{ds}` over `ds` phases, while length scales by `m^{ds-d+1}`; for every `d>1` this contradicts the word-count bound exactly as in D49-2 (generalized);
- for `d=1`, `T^s=m^s I` matches D44-1 (`m`-ary lifting), recovering the known exponential proof;
- the critical restricted per-phase exponent on the Perron direction is
  `m^{1-(d-1)/(sd)}` (for `m=2,s=2,d=2`: `8^{1/4}=2^{3/4}`).

The positive Perron eigenvector of `T` has proportions `p_{i,j}` following the cycle weights `m,1`; it has irrational ratios for `d>1` in general. This gives a uniform framework for all `d>1`; no reduction of `d>2` to `d=2` was found.

## 4. Restricted lifting screens and attempts

### Route 1: restricted lifting for exponential class growth — OPEN

- Exact segment criterion permits signature-level counting. A family with a fixed all-zero-tail signature is a full compatibility clique, with weight from internal neutral placements/flavours.
- Example (COMPUTATIONAL): composition `(2,2,2,2)` has a zero-tail signature `((0,0),(2,0))` of weight `30`; lifting all its unordered pairs gives `465` pairs and `900` distinct parent words (multiple lifts per pair; classes counted via distinct child multisets are `>=465`). Among the parent words, signature-weighted compatibility has effective exponent about `1.60`, below the critical `8^{1/4}=1.682`.
- Composition `(1,2,1,1)` max clique size `7` lifts to `42` parent words with clique size `6`; diagnostic only.
- No closed restricted family across four phases or exponential lower bound was obtained.

### Route 2: upper bound / class-poor bypass — OPEN

No rigorous subexponential upper bound, virtual abelianity, direct product decomposition, or class-poor argument was found. D49-1's infinite-index branch obstruction remains valid but does not rule out weak branching or class-poor behavior. No class-poor claim is made.

### Route 3: general constraints for `d>1` — PARTIAL (D50-3 PROVED)

The general `T` formula and weighted-cycle critical exponent were proved; full lifting obstruction generalizes uniformly to all `d>1`. Whether restricted lifting achieves the critical exponent, or whether any `d>1` case is class-poor, remains open.

## 5. Adversarial audit

- D50-1 was proved by the gap-turn analysis and checked exhaustively only up to `L<=6`; the finite check is corroborative, not the proof. The criterion assumes common composition and `m>=1`; `m=0` is separate. Orientation of "tail" is the trailing `N`-run in reverse-scan order.
- D50-2 applies to common-composition families whose sections are positive words and whose pairs are all lifted via the reverse algorithm; it does not address protocols with varying compositions or negative/commutator words.
- D50-3 assumes an `m`-tuple of sections of one common composition `c`. The weight-`1` steps are exactly the synchronized `x_{s-1,j}` (`j<d-1`) rules; no other coordinate is synchronized. The contradiction for full lifting uses only `T^{ds}=m^{ds-d+1}I` and the positive-word count `(ds)^L`.
- The numerical effective exponents are diagnostic screens on small compositions and do not constitute a theorem. Multiple parent words from one child pair need not be distinct conjugacy classes; lower-bound reasoning for future work should count distinct child-class multisets or prove separation.

## 6. Exact open remainder

1. Decide conjugacy growth of `Bas_2(O_2^2)`: find a restricted lifting family with matched average branching exponent `>=8^{1/4}` (ideally a four-phase signature/block scheme), or prove a subexponential/class-poor bound.
2. Extend the segment criterion or a block/macro-word construction to iterate across all four composition phases; the zero-coordinate obstruction forces an all-positive base.
3. General `Bas_s(O_m^d)`, `d>1`: attack the critical exponent `m^{1-(d-1)/(sd)}` or find a collapse; no reduction `d>2` to `d=2` known.
