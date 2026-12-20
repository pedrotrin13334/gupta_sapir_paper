# Route D41 report: Basilica-like families, p-Basilica computations, and a conjugacy-invariance obstruction to D40's section tree (2026-12-19)

Scope: single focused Basilica + Basilica-like screening agent. Read D40/D37/D36/D35/C38/A37 and D35-D40/A37/C38 ledger rows. Three attempts; light single-threaded Python only; no shared doc edited. Labels: **PROVED**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **REFUTED**, **GOAL/OPEN**.

## 0. Headline (must be read before using D40/D41 conclusions)

1. **Attempt 1 (p-Basilica and generalized single-ray p-ary families).** Substantial structure was obtained: an exact ordered-section validity criterion (D41-1, PROVED), a cyclic-order abelianized section-tree invariant, a recursively orientable subfamily `S*` on which the cyclic tree determines the positive word (D41-3, PROVED), and an exact integer recurrence whose p=3 counts grow like `exp(0.634 R)` (D41-4, COMPUTATIONAL). **However**, adversarial audit found a fatal obstruction: **the abelianized section tree is not a conjugacy invariant when the root permutation is nontrivial** (D41-2, REFUTED). Explicit Basilica counterexample: the positive words `ab` and `ba` are conjugate (`b(ab)b^{-1}=ba`) but have different depth-1 abelianized section trees (D41-7). Thus the section-tree injectivity does **not** give a conjugacy-class lower bound for p-Basilica, and the same invariance step in D40 (used to disqualify Basilica B) is invalid as written.
2. **Attempt 2 (single-ray 2/3-state binary/ternary variants).** Degenerate variants are rigorously classified: `b=(1,b)` is trivial; `a=(1,b)σ,b=(1,a^k)` with even `k` collapses to `C2`; `a=(1,a)σ,b=(1,b)` is the cyclic adding-machine group `Z` (linear growth). Odd-`k` variants have Basilica-like finite-quotient growth up to levels 4-5; no class-poor candidate was found, and the same D41-2 obstruction blocks the elementary section-tree method.
3. **Attempt 3 (structural screening).** Proved the exact wreath-conjugation formula and the cocycle obstruction (D41-2/D41-6): for root-fixing `g`, abelianized section labels are permuted; for root-swapping `g`, they shift by the nonzero coboundary `v(h_{ρ_g(y)})-v(h_y)`. The genuine wreath invariant at a root-swapping node is the conjugacy class of the cycle product of sections, whose abelianization is only the total abelianization of `g` (the type-poor collapse direction). This isolates the missing ingredient for any D40-style repair.

## 1. p-Basilica: setup and exact section structure

Use the paper convention from C38 with our section recurrence fixed by generators
`ψ(a)=(1,...,1,b)`, `ψ(b)=(1,...,1,a)σ` (`σ` the p-cycle), `p≥2`; for `p=2` this is isomorphic to Basilica B by `a↔b`. For positive words `w∈{a,b}^*`, scanning left-to-right:
- append `a`: append `b` to section `p-1`;
- append `b`: rotate `(s_0,...,s_{p-1}) -> (s_1,...,s_{p-1},s_0 a)`.
This gives ordered first-level sections `(s_0,...,s_{p-1})`; summing lengths gives `Σ|s_i|=|w|` (each occurrence follows one ray, no cancellation for positive words).

### D41-1 (validity criterion for p-ary positive section tuples) — PROVED

Given words `s_0,...,s_{p-1}`, let `A_i=#a(s_i)`, `M=ΣA_i`, `M=qp+r` (`0≤r<p`), and `i*=(p-1-r) mod p`. Then `(s_0,...,s_{p-1})` is the ordered section tuple of a positive word `w` iff:
1. `A_i=q+1` for `p-r≤i≤p-1` (if `r>0`) and `A_i=q` otherwise;
2. for every `i≠i*`, `s_i` is empty or starts with `a`;
3. no condition on `s_{i*}`.
The parent is unique; its first letter is `a` iff `s_{i*}` is nonempty and starts with `b`, else `b`; `#a(w)=R-M`.

**Proof.** Reverse the transducer. Start pointer at `p-1`; inspect the last letter of the active section. If it is `b`, pop it (emits input `a`, pointer unchanged); if it is `a`, pop it (emits input `b`, pointer decrements mod `p`). Each visit consumes a maximal `b`-suffix then one `a`; the `a`-counts must therefore follow the cyclic visit order `p-1,p-2,...` with excess `r` positions, giving (1). All sections except the final pointer position (after `M` moves) must be exhausted by `a`-pops, so their leading residual must be empty or start `a` (a leading `b`-run can only be consumed in the final extra visit); this gives (2)-(3). Conversely the reverse scan reconstructs `w`. Checked exhaustively against all positive words for `p=3, R≤9` and `p=5, R≤7` (0 mismatches). ∎

### D41-2 (conjugacy obstruction for the abelianized section tree) — PROVED / REFUTED invariant

Let `v:G→Z²` be abelianization (`a↦(1,0)`, `b↦(0,1)` in the p=2 case; counts are additive in general). Let `T_d(g)` be the depth-`d` tree of leaf labels `v(g_v)` with child indices retained **cyclically** (up to cyclic rotation at each node). With left action `g(xv)=ρ_g(x)g_x(v)`, for `g,h∈G_p` one has `ρ_{hgh^{-1}}=ρ_g` (root permutations lie in the abelian group `C_p`) and, putting `y=ρ_h^{-1}(x)`,
\[
(hgh^{-1})_{\rho_h(y)}=h_{\rho_g(y)}\,g_y\,h_y^{-1},
\qquad
v\big((hgh^{-1})_{\rho_h(y)}\big)=v(g_y)+v(h_{\rho_g(y)})-v(h_y).
\tag{D41-1}
\]
**Consequences.** If `ρ_g=id` (root-fixing), the labels are merely permuted by `ρ_h`, so `T_1` is invariant; recursively `T_d` is invariant only as long as all intermediate sections used are root-fixing (i.e. `g∈St(d-1)`). If `ρ_g≠id`, the labels shift by the coboundary `v(h_{\rho_g(y)})-v(h_y)`, which is nonzero in general (`h` with sections of unequal abelianization exists, e.g. `h=b` in B). Hence `T_d` is **not** a conjugacy invariant for root-swapping elements.

**Explicit refutation for B (`p=2`).** In B=`<a,b>`, `a=(1,b)σ`, `b=(1,a)`, the positive words `ab` and `ba` are conjugate: `b(ab)b^{-1}=ba`. Using the section recurrence of D40:
`ab` has sections `(1, ba)`, so `T_1(ab)={v(1), v(ba)}={0,(1,1)}`;
`ba` has sections `(a,b)`, so `T_1(ba)={(1,0),(0,1)}`.
These multisets are different. Both words have length 2 and lie in D40's base `S°`; `T_R` for every `R≥2` retains the distinct `T_1`. This directly refutes the statement in D39 that the abelianized section tree is a `B`-conjugacy invariant, and breaks the inference in D40-8 ("distinct `T_R` hence non-conjugate"). ∎

**Genuine replacement (PROVED).** In the wreath product, conjugacy of an element with root permutation a `p`-cycle is classified (at the first level) by the conjugacy class of the cycle product of its sections, not by the individual section abelianizations. Its abelianization is only the total abelianization of `g`; no branching information survives at root-swapping nodes. This is the structural reason the type-poor collapse of D35/D37 is compatible with conjugacy classification, and why the abelianized leaf multiset cannot be used there.

### D41-3 (word-level injectivity on an orientable subfamily `S*`) — PROVED (but not a conjugacy theorem)

Define `S*` recursively on positive words: `S*` contains all words of length `≤2`; for `|w|≥3`, with sections `s_i` and `A_i=#a(s_i)`, require all `s_i∈S*`, and exclude the case `first(w)=b` and all `A_i` equal. Then the cyclic ordered tree determines the word: at a node starting with `a`, exactly one section starts with `b` (the final section `i*`), which fixes the cyclic orientation; at a node starting with `b` with nonconstant `A_i`, the `q/q+1` block fixes the orientation; base `T_1` separates length `≤2`. Proof by induction on length using D41-1 (validity gives unique parent from the ordered tuple). Verified by brute force on `p=3, R≤12` and `p=5, R≤10`: number of distinct cyclic trees on `S*` equals `|S*|`.

**Warning.** This is injectivity of a word map, not a conjugacy invariant; by D41-2 it cannot be converted into distinct conjugacy classes without a new invariant. E.g. `S*` contains `ab,ba` (length `≤2`), which are conjugate.

### D41-4 (exact recurrence and counts for `S*`) — COMPUTATIONAL

Using D41-1, the counts `C_R(A,f)` of `S*`-words of length `R`, `#a=A`, first letter `f` satisfy an exact convolution over the `p` section states; two same-length children (`a^R` from `b^R`, and `b a^{R-1}` from `a b^{R-1}`) are added explicitly. Implementation matches brute force exactly for `p=3, R≤12`. Totals for `p=3`:
`R=1..14: 2,4,6,12,24,46,91,176,326,603,1104,1996,3622,6560`;
asymptotic base `|S*_R|^{1/R}→~1.63` (`log base 0.634` at R=60, exact integers to R=140). A balanced-band induction in `(R,A)` was set up (all band states nonzero for `R≥27` with radius `2√R`; min ratio `C_R(A,f)/1.01^R≥0.85` over the band; children lengths `≈R/3`). These are **COMPUTATIONAL / conditional word-count certificates**, not a conjugacy lower bound because of D41-2.

**p-Basilica type signal (COMPUTATIONAL).** Exact level cycle-type counts for `p=3` positive words of length `R≤10` are tiny (`≤12` at level 4), consistent with type-poorness; no type-rich route.

## 2. Attempt 2: simple single-ray binary variants

All on the binary tree, single nonidentity section per generator, finite-state.

- **D41-5a (loops trivial) — PROVED.** If `b=(1,b)` (or its mirror), then `b` acts trivially on every finite level by induction on level, hence `b=1` in the faithful action. Thus `a=(1,a)σ,b=(1,b)` collapses to `<a>` = the adding machine `Z` (linear word growth, not a T-candidate); `a=(1,b)σ,b=(1,b)` collapses to `C2` (finite).
- **D41-5b (even power collapse) — PROVED.** For `F_k: a=(1,b)σ, b=(1,a^k)` with even `k=2m`, we have `a^{2m}=(b^m,b^m)` (since `a²=(b,b)`), so `b=(1,(b^m,b^m))`. Induction shows `b∈St(n)` for every `n` (base `n=1,2` from evenness; step uses sections `b^m` and `b∈St(n-2)`). Faithfulness gives `b=1`, hence `a^k=1`, `a=(1,1)σ` has order 2, and `G≅C2`.
- **D41-5c (odd power finite-quotient screening) — COMPUTATIONAL.** For odd `k=1,3,5`, level-4/5 quotient ball counts for `R≤7` are identical to Basilica `[1,5,15,39,89,181,343,607]` / `[1,5,16,46,119,289,679,1535]` (even though `b` permutations differ at level 4; groups are not yet proven isomorphic). Coordinate-swapped and `a=(1,a)σ,b=(1,a)` variants have much slower small-quotient growth (saturating `128` or `16` at level 4); no exponential/class-poor classification proved. **No class-poor candidate found.**

## 3. Attempt 3: structural screening summary

1. **Root-permutation dichotomy (D41-2).** In a single-ray `C_p`-automaton group, abelianized first-level section data are conjugacy-invariant only at root-fixing nodes. Root-swapping nodes require cycle products; at abelianization level these collapse to the total abelianization. Hence no abelianized section-tree injection can prove exponential conjugacy growth for any family containing root-swapping words conjugate by root-fixing elements. This applies to B, p-Basilica `p≥2`, and odd `F_k`.
2. **For root-fixing elements** (e.g. `B'⊂St(1)` in D39-2), unordered conjugacy classes of sections are a true invariant; however lifting pairs costs a factor (`12` in D39-2), producing the Fink exponent `σ=log2/log24<1`, not exponential. A matched-cost or unshared branch construction is missing.
3. **D40 audit (critical).** D40-4 (word-level `T_R` injectivity on sorted-good words) is a valid combinatorial statement, but D40-8 uses the false conjugacy invariance of `T_d`. The explicit conjugate pair `ab~ba` in D40's own base `S°` shows `T_1(ab)≠T_1(ba)`. Therefore **D40's proof that `f_B(R)≥30·1.01^R` is invalid as written**, and Basilica B's status as "disqualified" must be re-opened until either (i) a genuine conjugacy invariant refines these trees, or (ii) sorted-good words are proved to be a conjugacy transversal with a separate argument (not provided). This also invalidates using D41-3/D41-4 as a p-Basilica disqualification.

## 4. Adversarial audit

- D41-1 was tested exhaustively against all positive words (`p=3,R≤9`; `p=5,R≤7`); the reverse-pointer argument is exact. The recurrence D41-4 matches brute force for all states at `p=3,R≤12`.
- D41-2 formula (D41-1) was verified on the explicit B example `h=b,g=a` both symbolically and at finite level 4 (`sections(baB)=(a,ba^{-1})`). The conjugate pair `ab,ba` lies in D40's base class, so the refutation does not depend on any convention subtlety (the relation `b(ab)b^{-1}=ba` is universal group algebra).
- No overclaim: D41-3/D41-4 are labelled word-level/computational; they do **not** establish exponential conjugacy growth. D41-5 degeneracy proofs are uniform in `n`. Odd-`F_k` and ternary variants remain open.
- The genuine invariant at root-swapping nodes is the cycle-product conjugacy class; its abelianization collapses, consistent with the previously proved type-poorness D37 (so no contradiction with finite cycle-type counts).

## 5. Exact open remainder

1. **Repair or replace D40's conjugacy invariant.** Find a conjugacy-invariant section-tree quantity that survives root-swapping nodes (e.g. cycle-product conjugacy data at the first non-root-fixing level) and is still injective on an exponential word family; or prove a conjugacy-transversal property of `S°` (D40) directly. Without this, the status of B and p-Basilica for T is OPEN.
2. **p-Basilica conjugacy growth.** p-Basilica `p≥3` remains finite-state with (literature) exponential word growth and non-exponential cycle-type signal; use p-Basilica's branching structure (regular branch? `St(1)=<a,b^p>`?) for a genuine invariant or matched-cost branch recursion.
3. **Single-ray classification.** Prove exponential conjugacy growth or find class-poor behavior for odd `F_k` (`k≥3`) and ternary single-ray variants; all currently open. A class-poor candidate, if any, must avoid the root-permutation conjugate-pair mechanism and the degenerate collapses D41-5.
4. **Ternary/single-ray p-ary with other `σ` actions**: untested beyond the p-Basilica convention.
