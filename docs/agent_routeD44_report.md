# Route D44 report: exponential conjugacy growth of `Bas_s(O_m)` (`d=1`, all `s>=3`), sharp `F_k` lifting obstruction, and 2-state automaton screening (2026-12-19)

Scope: focused Basilica-like agent following D43. Read D43/D42/D41/D40/D37/C38 and the D41/D42/D43/D37/C38 ledger rows. No shared doc edited. Labels: **PROVED**, **COMPUTATIONAL**, **OBSTRUCTION**, **OPEN**.

## 0. Headline

1. **D44-1 (PROVED, uniform in `m>=2` and `s>=2`):** the generalized group `Bas_s(O_m)=Bas_s(O_m^1)` has exponential conjugacy growth. In particular every `s>=3, d=1` case left open by D43 is now disqualified. For `R>=m(m+s)`,
   \[
   f_{\operatorname{Bas}_s(O_m)}(R)\ge
   2^{\delta_m R/[m^2(m+s)]},\qquad
   \delta_m=\log_2(m+1)-\frac{\log_2(m!)}{m-1}>0.
   \]
   This includes `s=2` (`G_m`, recovering D43-4) and all `s>=3`.
2. **D44-2 (OBSTRUCTION, partial):** for `d>1`, the all-coordinate generators introduce synchronized section letters `x_{s-1,k}` (`k<d-1`) which must be popped from all `m` coordinates simultaneously. A deterministic reverse algorithm is given; no iterated balanced lift or class-poor proof is obtained for `d>1`. **OPEN.**
3. **D44-3 (PROVED obstruction):** for odd single-ray `F_k` (`k>=3`), the compressed positive-word lifting of D43-F has a sharp self-pair obstruction: a word `u` can self-lift to a section-admissible parent only when `u=empty` or `u=b^{mk}`. Consequently no full binary multiset-lifting family of the D43-5 form has more than one class. Odd `F_k` remains open.
4. **D44-4 (PROVED/COMPUTATIONAL):** all 36 two-state binary single-ray automata are screened. Except for Basilica `(x,y)=(b,a)` (D42) and the already-covered `F_k` family, every infinite case is cyclic or virtually abelian (polynomial growth), and the rest are finite/trivial. An 81-case arity-3 two-state screen leaves one new 4-case exponential-looking family (both generators root-permuting with opposite 3-cycles and distinct self-sections); no class-poor candidate is found.

## 1. D44-1: `Bas_s(O_m)` for all `s>=2` (d=1)

Write the generators as `x_0,...,x_{s-1}` with
\[
x_0=\sigma_m(x_{s-1},1,\ldots,1),\qquad
x_i=(x_{i-1},1,\ldots,1)\quad(1\le i\le s-1),
\]
where `sigma_m` is the `m`-cycle. For `s=2` this is `G_m=Bas_2(O_m)` after coordinate reversal. Only `x_0` has nontrivial root permutation; the root permutation of a word is `sigma_m^{#x_0}`.

### D44-1a (valid section tuples) — PROVED

Scanning a positive word left-to-right:
- append `x_0`: `(u_0,\ldots,u_{m-1})\mapsto(u_1,\ldots,u_{m-1},u_0x_{s-1})`;
- append `x_i` (`i>=1`): append `x_{i-1}` to `u_{m-1}`.

Let `A_j=#` of the pointer letter `x_{s-1}` in `u_j`, `M=\sum A_j=qm+r` (`0\le r<m`), and `j_*=(m-1-r)\bmod m`. Then `(u_0,\ldots,u_{m-1})` is the ordered section tuple of a positive word iff
1. `A_j=q+1` for `m-r\le j\le m-1` (if `r>0`), and `A_j=q` otherwise;
2. for every `j\ne j_*`, `u_j` is empty or starts with `x_{s-1}`.

Nonpointer letters have no positional restriction. Proof: reverse the transducer. At the active coordinate, popping a nonpointer letter emits `x_{i+1}` and keeps the pointer; popping `x_{s-1}` emits `x_0` and moves the pointer cyclically. Since visits occur in the cyclic order `m-1,m-2,...`, the pointer counts must be `q/q+1` as in (1). Every coordinate except the final pointer position `j_*` must exit by a pointer pop, so its residual prefix is empty, i.e. it starts with `x_{s-1}`; `j_*` may keep an arbitrary nonpointer prefix. Conversely the reverse scan reconstructs the unique parent. Checked exhaustively for `(m,s)=(2,3),(2,4),(3,3)` (`M` up to 4, `R` up to 7; zero mismatches).

### D44-1b (two base classes, all `m>=2,s>=2`) — PROVED

Set
\[
w_1=x_0^{\,m}x_1^{\,2}x_2\cdots x_{s-1},\qquad
w_2=x_0^{\,m-1}x_1x_0x_1x_2\cdots x_{s-1}.
\]
Both have length `m+s`, contain every generator, have the same composition
\[
(\#x_0,\#x_1,\#x_2,\ldots,\#x_{s-1})=(m,2,1,\ldots,1),
\]
and are root-fixing (`#x_0=m`). Define `K_1(g)` for a root-fixing word `g` as the identity root permutation together with the unordered multiset of `#x_0`-mod-`m` values on its first-level sections. This is a conjugacy invariant: by the wreath formula, sections of root-fixing conjugates are individual `G`-conjugates, and the root permutation image is the abelian group `C_m`.

Direct scanning gives `K_1(w_1)` with multiset `{0^{m-1}, 2 mod m}` and `K_1(w_2)` with `{0^{m-2},1,1}`. These are distinct for every `m>=2` (`m=2`: `{0,0}` vs `{1,1}`; `m>=3`: `2` occurs only in the first). Hence `w_1,w_2` are nonconjugate.

### D44-1c (balanced `m`-ary multiset lifting) — PROVED

Suppose `S` is a set of `M` pairwise nonconjugate positive words with a common composition vector `(c_0,\ldots,c_{s-1})` all of whose entries are positive. Since every word contains `x_{s-1}`, cyclic rotation gives a representative starting with `x_{s-1}`; rotation is conjugacy (`uv=u(vu)u^{-1}`) and preserves composition.

For any unordered multiset of `m` classes from `S`:
1. choose a representative starting with `x_{s-1}` for each occurrence and order them as `(u_0,\ldots,u_{m-1})`;
2. all have the same pointer count `A=c_{s-1}`, so `M=sum A_j=mA`, `q=A,r=0,j_*=m-1`;
3. all `u_j` start with `x_{s-1}`, so D44-1a applies and produces a unique parent `w`;
4. `w` is root-fixing since `#x_0(w)=M=mA`, and its composition is common:
   \[
   \#x_0(w)=m c_{s-1},\qquad \#x_{j+1}(w)=m c_j\quad(0\le j\le s-2),
   \]
   all positive;
5. if two root-fixing parents are conjugate, their unordered multisets of first-level section conjugacy classes agree. Hence distinct child-class multisets give distinct parent classes.

Therefore
\[
M'\ge \binom{M+m-1}{m}\ge \frac{M^m}{m!}.
\]
Starting from `M_0=2` at length `L_0=m+s`, iteration gives `M_1>=m+1`, lengths `L_k=L_0m^k`, and with `a_k=\log_2M_k`, `d_m=\log_2(m!)`, `c_m=d_m/(m-1)`:
\[
a_{k+1}\ge m a_k-d_m,\qquad
a_k\ge m^{k-1}\delta_m\quad(k\ge1).
\]
For `R>=R_1=mL_0=m(m+s)`, choose `k` with `R_k<=R<R_{k+1}=mR_k`; then `m^{k-1}=R_k/(mL_0)>R/(L_0m^2)`, so
\[
f(R)\ge M_k\ge 2^{\delta_m R/[m^2(m+s)]}.
\]
This is **D44-1**. For `s=2`, `L_0=m+2` and the bound matches D43-4. ∎

## 2. D44-2: `d>1` synchronized-section obstruction

For general `Bas_s(O_m^d)`, the `ds` generators `x_{i,j}` satisfy
\[
x_{0,0}=\sigma_m(x_{s-1,d-1},1,\ldots,1),\quad
x_{i,j}=(x_{i-1,j},1,\ldots,1)\ (i\ge1),
\quad x_{0,j}=(x_{s-1,j-1},\ldots,x_{s-1,j-1})\ (j\ge1).
\]

### Reverse algorithm — PROVED

In the positive section tuple, the active coordinate is inspected from the right:
- suffix `x_{s-1,d-1}`: pop it, emit `x_{0,0}`, move the pointer cyclically;
- suffix `x_{i,j}` with `i<=s-2`: pop it, emit `x_{i+1,j}`, keep the pointer;
- suffix `x_{s-1,k}` (`0<=k<d-1`): **all `m` coordinates must end in `x_{s-1,k}` simultaneously**; only then pop it from every coordinate, emit `x_{0,k+1}`, and keep the pointer;
- if the active coordinate is empty while another is nonempty, the tuple is invalid.

This follows directly by reversing the three forward append rules. In particular, for every `k<d-1`, the counts of the “global” section letter `x_{s-1,k}` in all `m` sections must be equal (each all-coordinate input adds one copy to every coordinate, and no other input creates this letter).

### Screening status — OPEN

- The D41/D44-1 pointer criterion does not apply as written: global letters `x_{s-1,k}` (`k<d-1`) require suffix synchronization, and their positions relative to pointer pops are constrained.
- For `Bas_2(O_2^2)` (generators `g0=x_{0,0},g1=x_{1,1},g2=x_{0,1},g3=x_{1,0}`), compatible tuples exist. For example the rotations `(1,2,0,3),(0,2,1,3)` reconstruct uniquely to the parent `(3,1,0,1,3,0,2)`; both children have composition `(1,1,1,1)` and the parent has `(2,2,1,2)`. However, searching fixed-composition small words found few compatible pairs (length `<=6`), and no iterated family was isolated.
- No quotient/subgroup transfer to `Bas_s(O_m)` or `G_m` was found: killing the `j>0` generators in small finite quotients of `Bas_2(O_2^2)` gives order `8` at level 3 (not the level-3 `Bas_2(O_2)` quotient of order `64`), while in `Bas_3(O_2^2)` the normal closure is the full level-3 quotient. These finite checks are not used as an obstruction proof.
- No class-poor or type-poor behavior is proved. `s>2` or `d>1` with `d>1` remains **OPEN**.

## 3. D44-3: odd single-ray `F_k`, sharpened positive-lifting obstruction

Let `F_k=<a,b>` with `a=(1,b)\sigma`, `b=(1,a^k)` (`k>=3` odd). Every section word appearing as a coordinate of a positive word has all its maximal `a`-runs of length divisible by `k` (forward appends only `b` or `a^k`). Write `A` for a block `a^k` and `B` for the section letter `b`; then D43-F is the usual two-coordinate reverse criterion in the compressed alphabet `{A,B}`: `B` pops and switches the active coordinate, `A` pops and stays, with `#B(u)=#B(v)` and `u` empty or starting `B`, or `#B(v)=#B(u)+1` and `v` starting `B`.

Let `Lift(u,v)` be the compressed parent when the reverse scan succeeds and every `a`-run of the reconstructed parent has length divisible by `k`; otherwise it is inadmissible for the next lift.

### D44-3a (self-pair lemma) — PROVED

For nonempty compressed `u`, `Lift(u,u)` is admissible only if `u=B^r` and `k|r`. In that case the parent is the pure block `a^{2r}`, compressed as `A^{2r/k}`. Empty self-pairs give the empty word.

**Proof.** Case A validity forces `u` to start with `B`. If `u` contains an `A`:
- if `u` ends in `A`, reverse scanning pops a trailing `A`-run (emitting `b`'s), then pops a `B` (emitting one `a`) and switches; the other copy of `u` still ends in `A`, so the next step emits `b`. This produces an `a`-run of length `1`, not divisible by `k>=3`;
- if `u` ends in `B`, stripping the common trailing `B`-run alternates between the two copies and emits an even run of `B`-pops; both copies then face an `A` (because `u` starts with `B` and contains `A`). The active copy consumes its `A`-run (emitting `b`), then pops a `B` (emitting one `a`); the inactive copy still faces its `A`, so again an `a`-run of length `1` appears.
Thus `u` contains no `A`, so `u=B^r`; the reverse scan gives one run of `2r` `a`'s, admissible iff `k|2r`, i.e. `k|r` since `k` is odd. ∎

Consequently a family `S` closed under full binary multiset lifting (all unordered pairs, including self-pairs as required by D43-5) can contain only `empty` and pure `B^{mk}` words. But distinct pure `B`-powers then have `#B` counts differing by at least `k>=3`, so D43-F validity fails between them; pairing `empty` with a nonempty power also fails validity. Hence **no D43-5 full binary lifting with positive-section words has more than one class**. The naive closure failure of D43 is thereby sharpened to an all-self-pair obstruction.

### D44-3b (relaxed distinct-pair screen) — COMPUTATIONAL

Dropping self-pairs does not immediately give a family:
- for `k=3`, the family `A^pB^3` is pairwise compatible for `0<=p<=7`, with `Lift(A^pB^3,A^rB^3)` cyclic-equivalent to `A B^p A B^r`; its parent composition depends on `p+r`, so a fixed-composition lifting family cannot iterate this way;
- on fixed-composition cyclic necklaces, exhaustive compatibility-clique checks for `(p,q)=(1,3),(2,3),(3,3),(4,3),(2,6),(3,6),(4,6),(6,3)` gave maximum clique sizes `1,1,1,1,2,2,3,1`. These small searches do not prove a general upper bound.

No exponential bound or class-poor proof is obtained for odd `F_k`; **OPEN**.

## 4. D44-4: two-state single-ray automata screen

### 4.1 Binary tree, two states (PROVED classification of simple variants)

Write generators `a=(1,x)\sigma^\varepsilon`, `b=(1,y)\delta` with sections in `{1,a,b}` in the nontrivial coordinate. Up to coordinate reflection and generator naming:

- **Both root-fixing:** all generators act trivially at level 1 and their sections are again generators, so by induction they act trivially at every level; the group is trivial.
- **One root-permuting `a=(1,x)\sigma`, one root-fixing `b=(1,y)`:**
  - if `y=b`, then `b=(1,b)` acts trivially at every level, so `b=1`; the group is cyclic (adding machine `Z` if `x=a`, finite `C_2` if `x=1` or after `b=1`);
  - if `y=1`, `b=1`, again cyclic (`Z` if `x=a`, finite `C_2` otherwise);
  - `(x,y)=(b,a)`: Basilica; exponential word and conjugacy growth (D42);
  - `(x,y)=(1,a)`: `a=(1,1)\sigma`, `b=(1,a)`. Then `a^2=b^2=1` and `(ab)^4=1`, a dihedral group of order at most 8 (finite);
  - `(x,y)=(a,a)`: `a=(1,a)\sigma`, `b=(1,a)`. Direct section computation gives `a b a^{-1}=a^2 b^{-1}` and `b a^2=a^2 b`. Put `c=a^2b^{-2}=[a,b]`. Then `b` commutes with `c`, `a c a^{-1}=c^{-1}`, and `a^2=c b^2\in H:=\langle b,c\rangle`, where `H` is abelian. Hence `[G:H]<=2`, so the group is virtually abelian and has polynomial growth.
- **Both root-permuting `a=(1,x)\sigma`, `b=(1,y)\sigma`:**
  - finite: `(1,1)` (`C_2`), `(1,a)` and `(b,1)` (dihedral of order at most 8; e.g. for `(1,a)`, `a^2=1`, `b^4=1`, `(ab)^2=1`);
  - cyclic: the four cases with `x,y in {a,b}` have `a=b` at every finite level (unique self-similar solutions), hence generate a cyclic adding-machine group;
  - `(1,b)` and `(a,1)`: let `o=(1,o)\sigma` be the adding machine and `q=(1,o)`. Then `o q^{-1}=(1,1)\sigma`; conversely `q` is recovered from `o` and the pure swap. This is the same virtually abelian group as `(x,y)=(a,a)` above, hence polynomially growing.

Thus the only exponential-growth binary two-state single-ray case in this list is Basilica `(x,y)=(b,a)` (with its coordinate mirror/generator swap). The finite-level orders at levels 1–4 corroborate the table (e.g. Basilica `[2,8,64,4096]`; `x=a,y=a` `[2,8,32,128]`; finite cases stabilize at `8`).

### 4.2 Ternary arity 3, two states — COMPUTATIONAL screen

For 81 cases `a=(1,1,x)\sigma_3^{r_a}`, `b=(1,1,y)\sigma_3^{r_b}`, `r_a,r_b in {0,1,2}`, `x,y in {1,a,b}`, exact level-2/3 quotient orders (capped at 2500 at level 3) split as:
- `4` cases with level-2 order `27` and level-3 order `6561=3^8`: `(r_a,r_b)=(1,2)` or `(2,1)` with sections `(a,b)` or `(b,a)`. This is a new exponential-looking 4-case family (both generators root-permuting with opposite 3-cycles); it is **OPEN** and not yet classified as exponential or class-poor.
- `4` cases with level-2 order `81` and level-3 exceeding the cap: exactly the p-Basilica `G_3=Bas_2(O_3)` family `(0,b),(1,a)` and mirrors, already covered by D43-4.
- `16` cases `(81,2187)` (e.g. root-fixing section `b` and root-permuting section `b`): finite-level orders `3,3^4,3^7`, consistent with polynomial growth; not proved here.
- `20` cases `(3,3)`, `12` cases `(81,81)`, `16` cases `(9,27)`: finite/linear-order behavior, no exponential candidate among small quotients.
- `9` cases trivial.

No class-poor candidate is found. The new `(27,3^8)` ternary family is the main remaining unexplored 2-state case.

## 5. Three attempts and outcomes

1. **D=1 generalized `Bas_s(O_m)`:** SUCCESS. Proved exact section criterion (D44-1a), uniform two-class base (D44-1b), `m`-ary multiset lifting (D44-1c), and exponential conjugacy growth for all `m>=2,s>=2`; resolves every `s>2,d=1` case left open by D43.
2. **`d>1` generalized and odd `F_k`:** PARTIAL/OBSTRUCTION. Gave deterministic reverse algorithm and synchronization obstruction for `d>1`; proved sharp self-pair obstruction for `F_k` positive lifting (D44-3a); exact small screens; both remain open for conjugacy growth.
3. **Two-state single-ray automata:** SUCCESS on binary classification and ternary screen. Binary cases are fully separated: Basilica exponential, all others finite/cyclic/virtually abelian polynomial. Ternary screen isolates one new 4-case exponential-looking family and confirms p-Basilica `G_3`; no class-poor candidate.

## 6. Adversarial audit

- D44-1a was checked exhaustively against the forward transducer on all words up to length 7 (`m=2,s=3,4`; `m=3,s=3`) and conversely on all tuples of total length `<=4` (`m=2,s=3`) and `<=3` (`m=3,s=3`): 0 mismatches.
- D44-1b's `K_1` multisets were checked symbolically/parametrically for all `2<=m,s<=6`; no collision. `K_1` is conjugacy-invariant only on root-fixing elements, and both seeds are root-fixing.
- D44-1c uses all sections starting with the pointer `x_{s-1}`; when all children have equal composition, the pointer counts are automatically equal, so `r=0` and `j_*=m-1`, satisfying D44-1a. Distinct child-class multisets imply nonconjugacy of root-fixing parents because sections of a root-fixing conjugate are individually conjugate. The parent composition stays positive because every base word contains all `s` letters, so cyclic rotations remain available at every iteration.
- The rate in D44-1 is weak and not claimed optimal. For `s=2` it exactly recovers D43-4's rate with `L_0=m+2`.
- D44-2's reverse algorithm is a direct reversal of the three recursion types; the count-equality condition for global letters is necessary but not sufficient (position synchronization also matters). The `Bas_2(O_2^2)` compatible pair and finite-quotient normal-closure numbers are labelled computational, not used as proofs.
- D44-3a assumes a valid self-pair can be cyclically rotated to start `B`; if `u` starts with `A`, D43-F case A already rejects `(u,u)`. The argument distinguishing ending `A`/ending `B` exhausts all non-pure words. The conclusion depends on `k` odd so `k|2r` is equivalent to `k|r`; even `k` was already collapsed to `C_2` in D41-5b.
- D44-3b clique counts are only finite screens and are not claimed as a theorem; no class-poor claim is made for odd `F_k`.
- D44-4's binary classification was spot-checked by exact finite quotient orders at levels 1–4. The virtually abelian proof for `(a,a)` uses only section identities and the subgroup `H=<b,c>` of index at most 2. The ternary table is computational with a capped level-3 BFS, so the `(27,6561)` family is explicitly left open rather than overclaimed.

## 7. Exact open remainder

1. `Bas_s(O_m^d)` with `d>1` (all `s>=2`): prove exponential conjugacy growth via a synchronized lifting protocol or find a genuine class-poor/type-poor collapse. The global-section synchronization and position constraints are the missing input.
2. Odd single-ray `F_k` (`k>=3`): D44-3a rules out full positive self-pair lifting, and the naive `A^pB^3` family changes composition; a new patterned sublanguage, commutator/negative-word construction, or a conjugacy-collapse argument is needed.
3. Ternary two-state family `a=(1,1,a)\sigma_3,\ b=(1,1,b)\sigma_3^2` (and mirrors): decide exponential word/conjugacy growth vs class-poor behavior; finite level orders `3,27,6561` in levels 1–3.
4. Sharper classification of the ternary `(81,2187)` and `(9,27)` families (likely polynomial by analogy with the binary virtually abelian cases, but not proved here).

## Sources

- D43/D42/D41/D40/D37/C38 reports and Petschick–Rajeev, *On the Basilica operation*, arXiv:2103.05452 (definitions of `Bas_s(G)`, `O_m^d`).
