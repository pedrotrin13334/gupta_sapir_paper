# Route D51 report: iterated restricted lifting screens and tail obstruction for `Bas_2(O_2^2)` (2026-12-20)

Scope: focused agent following D50/D49/D48/D44. Target `Bas_2(O_2^2)` and `Bas_s(O_m^d)` with `d>1`. No shared doc edited. Labels: **PROVED**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE** (finite exact screen), **OPEN**.

## 0. Headline

1. **D51-1 (PROVED): zero-tail lifting cannot iterate indefinitely.** A valid lift of a zero-tail compatible pair with `c_1>0` always has either a nonzero tail gap or an `N`-block beginning with `g_0`; hence it cannot again satisfy the block-start-`g_2` condition that was sufficient to produce zero-tail parents. The zero-tail clique template is a one-step device only.
2. **D51-2 (PROVED necessary condition): tail-support disjointness.** In any compatible aligned gap, the two tails cannot both be nonzero. Hence compatible signatures of length `m` satisfy `t(s)+t(s') <= m` for tail-support sizes `t`. If every lifted parent signature has `t>m/2`, the next compatibility graph has no edges. This explains the exact collapse observed below.
3. **D51-3 (COMPUTATIONAL): local near-critical but non-iterating family.** At composition `(2,2,2,2)`, the union of all zero-tail words whose `N`-blocks start with `g_2` has 14 classes. All pairs lift to zero-tail parents; a compatible parent signature set covers 84 of the 105 child pairs, giving effective exponent `log(84)/log(14)=1.6789`, just below the critical `8^{1/4}=1.6818`. However, lifting the 84 parent classes to `(8,4,4,8)` produces 2812 parent signatures, all with at least 4 of 8 tails nonzero (2485 with >=5), and the compatibility graph has **0 edges**.
4. **Route 2 upper bound and Route 3 `d>2` remain OPEN.** Max pairwise-compatible family sizes still grow exponentially at fixed compositions (`3, 48, 1683` at `(1,1,1,1),(2,2,2,2),(3,3,3,3)`), so no subexponential clique bound is proved. No `d>2` reduction or construction is found.

## 1. D51-1: zero-tail continuation obstruction — PROVED

D50-1 gap data uses `N` (`g_0,g_2`), `T` (`g_1`), `S` (`g_3`). In a zero-tail word, every gap is `(N*T)^{a_i}` with no trailing `N` run. Within a gap, every `N`-block before a `T` is followed by a `T`-pop emitting parent `N^{(0)}` (a `g_0`), and at the end of each gap the paired `S`-pop emits parent `N^{(2)}` (a `g_2`).

Call a word *clean* if it has zero tails and every nonempty `N`-block starts with `g_2`. If both children are clean (common zero-tail compatible composition, `m=c_3>=1`), no child `g_0` is immediately preceded in the pop stream by an emitted `N`; hence every lifted parent has zero tails.

Now take any valid lift of a zero-tail pair with `c_1>0`. At some gap boundary there is a block `T`-pop emitting `N^{(0)}`, followed by the paired `S`-pop emitting `N^{(2)}`, followed by the next gap. If the next parent event is `T` (from a child `g_2`), the parent `N`-run before it begins with `N^{(0)}=g_0`, so the parent block is not start-`g_2`. If the next parent event is `S` (child `g_0`), it is immediately preceded by `N^{(2)}`, giving a nonzero tail. Consecutive zero-`T` gaps only insert more `N^{(2)}` emissions and do not remove the earlier `N^{(0)}`. Thus no parent is clean. Therefore the zero-tail cleaning condition cannot hold for two consecutive lifts. ∎

## 2. D51-2: necessary tail-support condition — PROVED

From the D50-1 gap transitions:
- equal `T`-counts require the inactive coordinate's tail to vanish;
- difference `+/-1` requires the `T`-larger coordinate's tail to vanish.

In every valid aligned gap at most one tail is nonzero. Hence for compatible signatures `s,t` of length `m`, after their aligning shift the nonzero-tail supports are disjoint, so `t(s)+t(t) <= m`. In particular, a set of signatures all having `>m/2` nonzero tails is pairwise incompatible (no edges). ∎

## 3. D51-3: exact finite screens and non-iterating near-critical family — COMPUTATIONAL

Scripts in `/tmp/d51` (single-threaded exact Python). The D50-1 criterion implementation was re-verified against the deterministic reverse lift on all 5964 unordered pairs of cyclic words of length `<=6` with common composition and `c_3>=1`: 0 mismatches.

### Max compatible families at fixed compositions (D50-1 signature graph, node weight = #classes for zero-tail signatures, 1 for nonzero-tail signatures)

Exact necklace enumeration + weighted max clique (`networkx`):

| composition | length | classes | signatures | max compatible family |
|---|---|---|---|---|
| (1,1,1,1) | 4 | 6 | 3 | 3 |
| (2,2,1,2) | 7 | 90 | 16 | 20 |
| (4,2,2,4) | 12 | 17340 | 530 | 279 |
| (2,2,2,2) | 8 | 318 | 24 | 48 |
| (3,3,3,3) | 12 | 30804 | 282 | 1683 |

These grow exponentially in length; no subexponential clique bound is available from the segment criterion.

### One-step lifts and compatible parent subfamilies

- Max clique 20 at `(2,2,1,2)` -> 409 parent words at `(4,2,2,4)` -> max compatible parent subfamily 25; exponent `log 25/log 20 = 1.07`.
- Zero-tail signature `((0,0),(2,0))` (30 classes) at `(2,2,2,2)` -> 900 parent words (reproducing D50) -> max compatible parent subfamily 72; exponent `1.257`.
- Max clique 48 at `(2,2,2,2)` -> 2373 parent words -> max compatible parent subfamily 209; exponent `1.380`.
- **Clean block family:** union of all zero-tail words in the two zero-tail signatures `((0,0),(2,0))`, `((1,0),(1,0))` whose nonempty `N`-blocks start with `g_2`: 14 classes. All 105 unordered pairs (including self-pairs) lift to zero-tail parents at `(4,4,2,4)` (203 parent words). A compatible subset of four parent zero-tail signatures covers 84 of the 105 child-pair multisets; `log(84)/log(14)=1.6789` versus critical `8^{1/4}=1.6818` (short by one pair).
- Lifting one representative from each of those 84 parent classes to `(8,4,4,8)`: 1,399,440 rotation/active scans, 167,112 valid, 2812 distinct parent signatures. Tail-count distribution (number of nonzero-tail gaps out of `m=8`): `4:327, 5:1123, 6:1050, 7:276, 8:36`. There are no zero-tail signatures and no signatures with `<4` tails. By D51-2 the only possible compatible pairs would be among the 327 `t=4` signatures with complementary supports; exact check gives **0 compatible pairs** (and hence maximum compatible subfamily size 1). This template dies at the second lift.

All numbers above count cyclic necklaces/words; they do not yet account for possible extra conjugacies inside `G` (see audit), so they are diagnostic upper-model counts, not lower bounds on conjugacy classes.

## 4. Attempts and outcomes

1. **Explicit restricted lifting using D50-1 signatures / block macro:** FAILED to iterate. The clean zero-tail block macro improves the local exponent to 1.679 (near critical) but D51-1 proves the condition cannot persist, and the exact second lift collapses to a compatibility graph with no edges.
2. **Rigorous upper bound / class-poor bypass:** PARTIAL obstruction only. D51-2 gives the tail-disjointness constraint and rules out any family whose signatures all have `t>m/2`; it also explains the exact collapse in D51-3. No general subexponential bound or class-poor proof was obtained. Maximum compatible families themselves grow exponentially at fixed compositions, so a fixed-composition clique bound cannot give subexponential growth.
3. **`d>2`:** OPEN, no reduction. From D50-3 the critical per-phase exponent `m^{1-(d-1)/(sd)}` decreases with `d` for fixed `m,s` (`2^{3/4}=1.6818` at `d=2`, `2^{2/3}=1.5874` at `d=3`, limit `2^{1/s}`). A lower exponent is numerically easier for branching, but the number of synchronized `x_{s-1,j}` (`j<d-1`) rules grows with `d`; no explicit construction or collapse was found.

## 5. Adversarial audit

- D51-1 assumes zero-tail children of common composition with `m>=1` and `c_1>0`; it shows the clean condition cannot hold on two consecutive lifts, not that no nonzero-tail protocol can iterate. It does not rule out alternating tail-support families.
- D51-2 uses tail-support disjointness *after an aligning shift*; for a family of more than two signatures, pairwise alignments can differ, so the condition is pairwise necessary only, not a global bound. The count `t>m/2` argument is exact for a single pair.
- The finite screens use necklace counts as if distinct cyclic words were distinct conjugacy classes. For `Bas_2(O_2^2)` no positive-word conjugacy invariant (analogue of D42 `K_d`) is known; actual conjugacy classes can only merge. Thus the numbers in Section 3 are upper-model/diagnostic counts, not an exponential lower bound. Conversely, the `0 edges` collapse is on the same cyclic-word model, so it rules out only lifting families using these signatures, not all conjugacy-collapsed images.
- The effective exponent `1.6789` is a single finite transition at `(2,2,2,2)` and is not a sustained per-phase rate. It is close to but below `8^{1/4}`; no asymptotic claim is made.
- `c_3=0` (`m=0`) phases are excluded by D50-2 (zero-coordinate obstruction); all calculations above use `c_3>0`.
- Max-clique computations use exact weighted clique over signature compatibility where nonzero-tail nodes receive weight 1 (two distinct words with the same nonzero-tail signature cannot form a compatible pair). Zero-tail nodes receive full necklace count. This is an exact optimization over the signature model, not an approximation.

## 6. Exact open remainder

1. Decide conjugacy growth of `Bas_2(O_2^2)`: construct an iterated restricted lifting family with matched critical growth (requires handling nonzero tails across phases and a conjugacy separation invariant), or prove a subexponential/class-poor upper bound for all positive-word families.
2. General `Bas_s(O_m^d)`, `d>1`: no reduction to `d=2`; critical exponent `m^{1-(d-1)/(sd)}` is lower for `d>2`, but multi-coordinate synchronization is stronger. Concrete restricted lifting or class-poor proof remains open.
3. Establish whether distinct necklaces in these positive-word families can be conjugate in `Bas_2(O_2^2)` (needed to convert any future pair-count into a conjugacy-class lower bound).
