# Route D56 report: class-level `q=3` section lifting, conjugacy invariants, and distortion obstruction for GS3/Hanoi3 (2026-12-20)

Scope: focused Route D task advancing **U2 (GS3 and Hanoi3)** and universal gate **D-C′**, attacking the critical class-level `q=3` lifting problem left open by D53. Read D53 (especially D53-1..4), D42, D49, D34/D35/D41/D51/D55, `cross_route_transfer_matrix`, and `route_recovery_plan_2026-12-20` (U2). No shared doc edited; only this report written. Light single-threaded Python only (`/tmp/d56`, reusing `/tmp/d53`); no heavy GAP/BFS; no parallel agents.

Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESIS**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **REFUTED / OBSTRUCTION**, **OPEN**.

## 0. Headline

1. **Class-level lifting formalized and audited (PROVED).** For a root-fixing parent, the genuine first-level wreath invariant is the unordered multiset of child `G`-conjugacy classes; `G`-conjugacy of parents implies equality of this multiset. Converse holds in the full wreath product `G≀Sym(3)`, but inside `G` it requires the tuple of conjugators to lie in the section image `L` (or the appropriate root-permutation coset). Different child `K_n`-multisets always give different parent `K_{n+1}` values, so distinctness is safe at the `K`-level; equality of `K_n` or of cyclic free-product classes is **not** conjugacy.
2. **A severe distinctness warning found (COMPUTATIONAL).** In the cyclic free-product model one finds attractive class-level finite closures (`L=8` Hanoi has a 3-class full-multiset closure; `L=24` raises apparent cliques), **but D53 `K_n` merges many of these classes**. At Hanoi length 8, the 36 cyclic classes take only 12 `K_2=...=K_{12}` values; the above 3-class closure lies in one `K`-value, and two of its words are already conjugate in the finite quotient `H_2` (`|H_2|=648`). Requiring pairwise distinct `K`-values reduces the Hanoi `L=8` max full-multiset clique to **1** and max distinct-triple clique to **3**. GS3 is better behaved at short lengths (`K` separates all 10 classes at `L=4`, 14 values on 24 classes at `L=6`), but still has no growing closed family.
3. **Class conjugacy beats the exact diagonal obstructions (COMPUTATIONAL CERTIFICATE).** D53's exact-word obstruction `(ab,ab,ab)` minimal length 12 in Hanoi is bypassed at class level: the conjugacy class of `ab` has the cancellation-free diagonal lift
   `bababa` of length **6**, with sections `(ab,ba,ba)` (rotations of `ab`). Thus the D53-4 diagonal/no-cancellation certificates cannot be transferred to conjugacy classes as stated. This is the principal positive class-level phenomenon found.
4. **Quantitative distortion lower bound in the cancellation-free free-product model (PROVED / COMPUTATIONAL SPECTRAL BOUND).** For Hanoi the root-fixing cancellation-free parent words form the D53 finite-state language with Perron growth rate `λ=1.69562077…` (rigorously certified `<1.70` by an explicit integer Perron inequality on its 15 recurrent states). While there are `Θ(2^L/L)` cyclic reduced classes of length `L`, only `O(λ^{3L})` unordered class triples can admit a cancellation-free parent of length `3L` under arbitrary rotations. Hence their fraction is
   \[
   O\!\left((\lambda^3/8)^L L^3\right)\downarrow 0,\qquad
   \lambda^3/8\approx 0.60939<1.
   \]
   Thus almost every triple of cyclic classes fails exact matched-cost lifting in the free-product model, even allowing arbitrary rotations. This does **not** yet rule out a specially selected iterative family (the D53-2 `M^3/C` requirement only needs a constant fraction inside a self-selected family), nor does it directly bound `c>0` in the actual group metric.
5. **No exponential family proved; no all-protocol obstruction proved.** At critical `q=3`, a D53-2 instantiation still requires the single missing all-level inequality: a family of `M_k` distinct `G`-classes (or `K`-values) whose lifted parents contain a subfamily of size `≥M_k^3/(CC′)` which again has cheap `q=3` representatives. Finite one-step positive densities exist in the cyclic model, but K-collapse and iterability are unresolved. Both U2 groups remain **OPEN**.

## 1. Class-level `q=3` lifting: definitions and wreath invariants

### 1.1 Root-fixing parents and section multisets

Let `G≤Aut(T_d)` be faithful self-similar with generating set `X` and word metric `|·|_X`. Write `ψ:St_G(1)→G^d` for the first-level section map. Conjugation formula (D53-1/1a, left action): for `h∈G` with root permutation `π=ρ_h`, and root-fixing `g∈St_G(1)` with sections `(g_y)`:
\[
(hgh^{-1})_{\pi(y)}=h_y\,g_y\,h_y^{-1}. \tag{D56-1.1}
\]

**Lemma D56-1 (root-fixing wreath invariant; PROVED).**
Let `g,g'∈St_G(1)`.
1. If `g,g'` are conjugate in `G`, then the unordered multisets of `G`-conjugacy classes of their first-level sections are equal.
2. In the full wreath product `G≀Sym(d)`, equality of these unordered multisets is also sufficient for conjugacy.
3. Inside `G`, equality is sufficient iff there are a permutation `π` and elements `h_0,…,h_{d-1}∈G` conjugating the sections according to (D56-1.1) such that `(π;h_0,…,h_{d-1})` belongs to the wreath image of `G`; for `π=id` this is exactly the condition `(h_0,h_1,h_2)∈L=ψ(St_G(1))` (for `d=3`).

*Proof.* (1)-(2) are the elementary wreath-product conjugacy classification for cycle type `1^d`: each singleton cycle product is the section itself. (3) is the definition of the subgroup embedding. For `d=3` and root-fixing conjugator, `h∈St_G(1)` iff its section tuple lies in `L`; for `GS3/Hanoi3`, `L` is described by the abelianization codes `W_3,W_2` of D53-3. ∎

**Audit (D41).** At a non-root-fixing node the analogue is the conjugacy class of the full cycle product around each cycle, not individual section abelianizations; D41's `ab~ba` example shows abelianized section trees are not conjugacy invariant. In our lifting recursion parents are required to be root-fixing, so Lemma D56-1 applies. Child classes themselves may have nonidentity root permutations; their own conjugacy invariants are then the D53-1 tree `K_n` built from full cycle products.

**Corollary D56-1a (`K_n` distinctness; PROVED).** For root-fixing parents,
\[
K_{n+1}(g)=\bigl(\mathrm{id},\,v(g),\,\{\!\{K_n(s_0),K_n(s_1),K_n(s_2)\}\!\}\bigr).
\]
Consequently distinct unordered multisets of child `K_n`-values give distinct parent `K_{n+1}`-values and therefore non-conjugate parents in `G`.

### 1.2 The class-level lift relation and its cost

Let `C` be a `G`-conjugacy class, and define its minimal word length
\[
\ell(C):=\min\{|h|_X:h\in C\}.
\]
More generally one may replace `G`-classes by distinct values of a fixed conjugacy invariant `K_n`; the only change is that a "child object" is a `K_n`-value and one may choose any representative realizing it. Since `K_n` values are coarser than classes, this is more flexible but still safe for parent distinctness by Corollary D56-1a.

**Definition D56-2 (class-level `q=3` lift; PROVED definition).** Fix depth/scale `L` and a family `S` of distinct child objects (`G`-classes or `K_n`-values), each with a representative of word length `≤L`. An unordered multiset `{A,B,C}` from `S` is **`(3,C_0)`-liftable** if there exist representatives `a∈A,b∈B,c∈C` such that:
- `(v(a),v(b),v(c))` lies in the relevant first-level code (`W_3` for GS3, `W_2` for Hanoi3);
- there is a root-fixing parent `w=ψ^{-1}(σ(a,b,c))` (`σ` any coordinate ordering) of length `≤3L+C_0`.

The resulting parent class `P` is recorded. Different child `K_n`-multisets give distinct parent `K_{n+1}`-values.

Notice explicitly that the three representatives `a,b,c` may be chosen independently inside their classes; this is precisely where class-level lifting can beat D53's exact-word cap.

### 1.3 Critical costs from the two recursions

**Lemma D56-3 (Hanoi3 exact length identity; PROVED, group metric version of D53-4.1).**
For any word `w` over `{a,b,c}` of length `R` with first-level sections `s_0,s_1,s_2∈H`, scanning the word appends one involutive generator to exactly one section and permutes coordinates. In the Cayley graph of `H` with `{a,b,c}`, multiplication by an involution changes length by `±1` (its parity changes because every generator has odd total parity). Hence
\[
R=\sum_{i=0}^2 |s_i|_H+2c(w),\qquad c(w)\in\mathbb Z_{\ge0}. \tag{D56-3.1}
\]
For a parent class whose child classes are `C_i` and whose word length is minimal:
\[
|w|_H\ge \ell(C_0)+\ell(C_1)+\ell(C_2).
\]
Equality holds iff (up to ordering) each section has minimal length `ℓ(C_i)` and `c(w)=0`. In particular, for three child classes of common minimal length `L`, class-level `q=3` requires a cancellation-free parent using minimal-length conjugates; `q=3` with additive overhead `C_0` allows only `c≤C_0/2` cancellations.

*Proof.* At each appended letter exactly one section is right-multiplied by a generator and the other two are permuted. Thus the sum of the three section lengths changes by `+1` or `-1`; let `c` be the number of `-1` steps. Starting from total `0`, after `R` steps total is `R-2c`, giving (D56-3.1). Minimum over the parent class gives the inequality. ∎

**Lemma D56-3a (Hanoi `q≥3`; PROVED).** If the three child classes have minimal length `L`, every parent has length `≥3L`; class-level matched cost is exactly `q=3` up to bounded additive `C_0`.

**Lemma D56-4 (GS3 syllable bound; PROVED).** In a reduced syllable word for GS3 over `{a,A,t,T}`, let `m` be the number of `t/T` syllables and `n` the number of `a/A` syllables. Syllables alternate between the two factors, so `|m-n|≤1` and `|w|=m+n≥2m-1`. Each `t/T` appends one letter to every section; each `a/A` only permutes coordinates. Therefore
\[
|s_i|_G\le m\quad(i=0,1,2),\qquad
|w|_G\ge 2m-1\ge 2\max_i\ell(C_i)-1. \tag{D56-4.1}
\]
For full ternary class lifting `δ=3`, the capacity bound of D53 (number of parent words of length `R` is `O(2^R)`) already gives `q≥3`; thus `q=3` is again the unique possible matched value. Unlike Hanoi, the length change when a `t/T` letter is reduced in a section can be `-1,0,+1`, so `q=3` does not force cancellation-freeness in a simple finite-state language.

## 2. Abelianization-code freedom and its limits

D53-3 gives `L=preimage(W_3)` for GS3 and `L=preimage(W_2)` for Hanoi (against the literature regular-branch hypotheses). Conjugation preserves abelianization, so the abelianization of a class is intrinsic.

### 2.1 GS3 code constraints

Let `v=(x,y)` in `G^{ab}≅F_3^2` (coordinates `a`-exponent, `t`-exponent). The constraints (D53-3.2) for an ordered triple `v_0,v_1,v_2` are
\[
x_1+2y_1+x_2+y_2=0,\quad
y_0+2y_1+x_2=0,\quad
x_0+y_1+2y_2=0. \tag{D56-2.1}
\]
**Lemma D56-5 (GS3 diagonal and common-line triples; PROVED).**
1. `(v,v,v)∈W_3` iff `x=0`; thus the diagonal-valid abelianizations are exactly `(0,0),(0,1),(0,2)`.
2. If all three `v_i=(0,y_i)` lie on this line, then `(v_0,v_1,v_2)∈W_3` iff `y_0=y_1=y_2`.

*Proof.* Substitute `(x,y)` into (D56-2.1): the first equation gives `2x=-x=0`. With `x_i=0`, the equations become `y_0-y_1=0`, `-y_1+y_2=0`, `y_1-y_2=0`. ∎

### 2.2 Hanoi code constraints

Let `v=(a,b,c)∈H^{ab}≅F_2^3` (letter parities). The five constraints (D53-3.4) are
\[
\begin{aligned}
a_0+b_0+a_1+b_1&=0,& b_0+c_0+b_1+c_1&=0,\\
c_0+b_1+a_2&=0,& a_1+b_1+a_2+b_2&=0,\\
b_1+c_1+b_2+c_2&=0.
\end{aligned} \tag{D56-2.2}
\]
**Lemma D56-6 (Hanoi diagonal and even-parity triples; PROVED).**
1. `(v,v,v)∈W_2` iff `a+b+c=0`, i.e. `v` lies in the even-weight subspace `E={000,110,101,011}`.
2. If `v_0,v_1,v_2∈E`, then `(v_0,v_1,v_2)∈W_2` iff `v_0=v_1=v_2`.

*Proof.* For `v_i=v`, the first two and last two equations vanish identically and the third reduces to `a+b+c=0`. If `v_i∈E`, use `c_i=a_i+b_i`; the first equation gives `c_0=c_1`, the second gives `a_0=a_1`, hence `v_0=v_1`; equations 4-5 similarly give `v_1=v_2`. The third equation is then automatic. ∎

**Consequence.** Any family closed under all repeated triples must consist of classes with one fixed diagonal-valid abelianization (`(0,y)` for GS3, `v∈E` for Hanoi). In particular, algebraic validity imposes **no further obstruction** inside such a fixed coset: every unordered triple of classes in that coset is algebraically realizable (D53-3). Only metric cost remains. (For D53-2 only a constant fraction of triples including repetitions is needed asymptotically, so cross-coset triples must be checked separately; in the finite Hanoi `L=8` enumeration all 278 valid triples had equal parity.)

## 3. Finite class-level lift graphs and the `K`-distinctness audit

All computations are single-threaded exact integer/free-product computations in `/tmp/d56`. "Cyclic class" below means a conjugacy class in the free product model (`C_3*C_3` for GS3, `C_2*C_2*C_2` for Hanoi), i.e. a cyclic word up to rotation; this is an **upper model** for actual `G`-conjugacy classes (relations may merge them, and actual `G` may have additional conjugates).

### 3.1 Exhaustive cyclic-class lift graphs at small lengths

For Hanoi, a triple of cyclic classes length `L` is an edge if some rotations of the three words form the section triple of a cancellation-free root-fixing parent of length `3L`. Exhaustive enumeration was done via the D53 cancellation-free automaton through `L=8` (all rotations considered).

| Hanoi `L` | cyclic classes | valid unordered class triples | diagonal edges | max full-multiset closed subset | max distinct-triple subset |
|---|---:|---:|---:|---:|---:|
| 2 | 3 | 3 | 3 | 1 | 2 (vacuous) |
| 4 | 6 | 4 | 3 | 1 | 3 |
| 6 | 14 | 22 | 6 | 1 | 3 |
| 8 | 36 | 278 | 15 | 3 | 5 |

("Full-multiset closed" means every multiset of size 3 from the subset, including repetitions, is an edge; "distinct-triple subset" means every 3 distinct elements form an edge.)

For GS3, exhaustive enumeration of all reduced parent words of length `3L` (root-fixing, sections of length `L`, canonical cyclic class) gives:

| GS3 `L` | cyclic classes | valid unordered class triples | diagonal edges | max full-multiset closed | max distinct-triple subset | distinct `K_6` values |
|---|---:|---:|---:|---:|---:|---:|
| 4 | 10 | 6 | 0 | 0 | 3 | 10 |
| 6 | 24 | 112 | 4 | 1 | 3 | 14 |

At `L=4` all 10 GS3 cyclic classes are separated by `K_6`, so the `L=4` table is genuinely `K`-distinct; there is a `K`-distinct triple lift, but no diagonal and no iterable family.

### 3.2 The Hanoi `L=8` positive closure and its collapse under `K`

At Hanoi `L=8` the 3-class full-multiset closure is
\[
S_0=\{\texttt{ababacbc},\ \texttt{ababcabc},\ \texttt{ababcacb}\}.
\]
All 10 unordered multisets from `S_0` lift cancellation-free at `q=3`; one parent witness per multiset has length 24. In the cyclic-word model, the 10 multisets produce 26 distinct cyclic parent classes (2,4,2,2,5,2,1,2,4,2 per multiset); among a chosen set of 10 one-per-multiset reps, 85 of the 120 distinct class triples were verified liftable by explicit rotation witnesses (bounded rotation search; positives are exact, unfound cases not claimed negative).

However, this cannot be promoted to a `G`-class lifting theorem:

- `K_n` at depth `n=2,4,6,8,10,12` gives only **12 distinct values** on all 36 Hanoi `L=8` cyclic classes. In particular, all three classes in `S_0` lie in the same `K`-value.
- In the exact finite quotient `H_2` (depth-2 action, order 648), `ababacbc` and `ababcacb` are already conjugate (one conjugacy orbit of size 72 contains both); `ababcabc` is in a different `H_2` orbit.
- Even without `K` separation, cyclic words are not a safe count of `G`-classes: actual conjugacy can merge them and actual group relations can shorten or provide extra conjugates.

When the `L=8` edges are grouped by the 12 `K_6`-values, there are 19 `K`-edges, the maximum full-multiset closed subset of `K`-values has size **1**, and the maximum subset all of whose three distinct `K`-values lift has size **3**. Thus the apparent growth `3 -> ...` in the cyclic model is not a D53-2 `K`-distinct construction.

**Audit note.** The level-24 parent-class tests and the `K`-collapse observation are why this report does not claim a class-level exponential family. The cyclic model remains useful as a diagnostic and as a source of exact finite witnesses, but every positive count must be re-checked at the `G`/`K` level.

## 4. Distortion of `ψ^{-1}` on conjugacy classes

### 4.1 What class-level lifting can and cannot shorten

1. **Exact diagonal obstructions do not pass to classes.** In Hanoi, D53 proved that the exact triple `(ab,ab,ab)` has minimal parent length `12` (and that exact cancellation-free diagonals are impossible). At class level,
   \[
   \psi(\texttt{bababa})=(\texttt{ab},\texttt{ba},\texttt{ba}),\qquad |\texttt{bababa}|=6=3\cdot2.
   \]
   Since `ba` is conjugate to `ab` in the free product (cyclic rotation), the conjugacy class of `ab` has a `q=3` diagonal parent of length 6. Thus the D53-4 diagonal lower bound is a statement about fixed representatives only.
2. **But `q=3` still requires minimal conjugates and no (or bounded) cancellation.** By Lemma D56-3, if the child classes have minimal lengths `L_i`, any parent has length `≥ΣL_i`. Equality forces all chosen conjugates to have minimal length and `c(w)=0`. Hence a class-level `q=3` protocol must find, for every required multiset of classes, a *minimal-length conjugate from each class* whose concatenated section triple admits a cancellation-free pop sequence.
3. **No uniform bounded-conjugator shortening mechanism found.** The `L`-code freedom (D53-3) only solves existence of a parent for each triple of abelianizations; it says nothing about the word length of the unique parent or of conjugates. Conjugation in `G` gives only the constrained simultaneous action (D56-1.1): for `h∈St_G(1)`, its three section conjugators must themselves form a valid `L`-triple; for root-permuting `h`, the tuple lies in a fixed coset. Cheaper independent shortening of three child classes is therefore not available. No proof was found that arbitrary classes admit bounded-length representatives inside their conjugacy classes.

### 4.2 Quantitative free-product distortion bound (cancellation-free model)

The D53 cancellation-free Hanoi automaton tracks the triple of last letters in `{∅,a,b,c}^3` and forbids a transition that would cancel the target section's last letter. Of the 64 states, 25 are reachable from the empty state and 15 form the recurrent support.

**Theorem D56-7 (entropy obstruction to generic cancellation-free class lifting; PROVED IN THE FREE-PRODUCT MODEL, spectral certificate).**
Let `λ` be the Perron growth rate of root-fixing (indeed any) cancellation-free reduced Hanoi parent words. Then
\[
\lambda=1.6956207695\ldots<1.70.
\]
(An explicit integer Perron vector on the 15 recurrent states gives `(Av)_i/v_i≤1.695622` for every `i`, certifying `λ<1.70`.) Let `C_L` be the set of cyclic reduced words of length `L` in `C_2*C_2*C_2`, and let `T_L` be the set of unordered triples from `C_L` that admit a cancellation-free parent of length `3L` after arbitrary rotations. Then
\[
|T_L|\le N_{3L}\le C\,\lambda^{3L}, \qquad
|C_L|=\Theta(2^L/L),
\]
and therefore
\[
\frac{|T_L|}{\binom{|C_L|+2}{3}}
\le O\!\left(\left(\frac{\lambda^3}{8}\right)^L L^3\right)
=O\!\left(0.60939^L L^3\right)\longrightarrow 0. \tag{D56-7.1}
\]

*Proof.* A cancellation-free parent word of length `3L` determines one unordered triple of cyclic section classes, so distinct liftable triples need distinct parent words (one parent per triple at least). The automaton counts all such parent words by `≤C λ^{3L}`. The number of cyclic reduced words length `L` is `Θ(2^L/L)` (reduced words in `C_2*C_2*C_2` number `3·2^{L-1}`; rotation orbits have size `≤L`). Cubing and dividing by `6` gives the denominator; `λ^3/8≈0.60939`. ∎

**Consequence.** In the free-product model, almost every triple of minimal-length conjugacy classes has no cancellation-free parent of length `3L`, even allowing arbitrary cyclic rotations. Thus generic classes cannot be lifted at exact matched cost; any potential `q=3` family must be exponentially sparse, of size at most `O(λ^L)` among `Θ(2^L/L)` cyclic classes.

**Two limits of Theorem D56-7 (important).**
1. It counts **cyclic classes in the free product**, not actual `H`-conjugacy classes or group-reduced lengths. Additional group relations could in principle merge classes or provide non-cyclic minimal conjugates; conversely they cannot increase actual classes, but they can change the free-product section calculus. The theorem is exact for the formal free-product transducer model, not yet a group-metric lower bound.
2. It covers `c=0` only. The D53-2 criterion permits a fixed additive `C_0` in `3L+C_0`, i.e. `c≤C_0/2`. Extending the entropy bound to bounded or linearly growing `c` requires controlling free-product reductions inside the stacks; the simple last-letter automaton does not retain the letters uncovered after a cancellation.

Even if the `c=0` fraction obstruction were extended, it would not by itself rule out a specially selected iterative family: D53-2 requires only `M_k^3/C` lifts inside `S_k`, and `M_k≤Cλ^{L_k}` is still an exponential amount. The missing point is closure/iterability of such a sparse family.

## 5. Matching with D53-2 and exact missing inequality

### 5.1 D53-2 specialization

With `d=3` children and root-fixing parents, the maximal branching exponent is `δ=3`. For Hanoi `q≥3` (Lemma D56-3); for GS3 full lifting has `q≥3` by capacity (D53-4.2). Therefore:

- `δ=3,q=3`: if an iterable class-level protocol exists with base `M_0` above the threshold, D53-2 gives exponential conjugacy growth.
- `δ=3,q>3`: only subexponential `exp(Θ(R^{log 3/log q}))`.
- `δ>q`: impossible by pigeonhole.
- `δ<3` or a lift fraction decaying exponentially in `L` gives subcritical/exponential-decay effective branching and cannot yield exponential growth via this route.

Precisely, suppose at each level `k` there is a family `S_k` of `M_k` distinct `G`-conjugacy classes (or distinct `K`-values), represented by words of length `≤L_k`, such that:
\[
M_{k+1}\ge \frac{M_k^3}{C},\qquad L_{k+1}\le 3L_k+C_0 \tag{D56-5.1}
\]
for constants `C,C_0`, and the lifted parents used in `S_{k+1}` again satisfy the same hypothesis (possibly after discarding a constant fraction, absorbed into `C`). Then with `a_k=\log M_k`,
\[
a_k\ge 3^k\Bigl(a_0-\frac{\log C}{2}\Bigr)+\frac{\log C}{2},
\]
so if `a_0>(\log C)/2`, then `f_G(R)≥\exp(cR)` with
\[
c\ge \frac{\log M_0-(\log C)/2}{L_0}>0. \tag{D56-5.2}
\]
Equivalently, if every level only lifts a fraction `exp(-γL_k)` of triples, the effective branching exponent drops below 3 and the conclusion degrades to subexponential.

### 5.2 Finite evidence and why it does not instantiate D56-5.1

- In the cyclic-word model, Hanoi `L=8` parity class `(0,1,1)` has 9 classes and 87 valid unordered triples (within that parity `C(11,3)=165`, density ≈0.53). Taking `M=9,C≈8.4`, `log M≈2.20` vs `(log C)/2≈1.06`, so the numerical base-threshold condition is met locally. But these 9 classes are not `K`-distinct (all classes at `L=8` occupy only 12 `K`-values), and no all-level closure of lifted length-24 parents was proved.
- In GS3 `L=4`, 10 `K`-distinct classes give only 6 valid triples (3 in a distinct-triple clique); with `M=10,C≈1000/6≈167`, `(log C)/2≈2.56>\log 10≈2.30`, so the base is below the conservative threshold. At `L=6` the cyclic count is larger (`M=24`, 112 triples) but only 14 `K`-values remain.
- The apparent level-2 Hanoi cyclic closure (10 parents, 85/120 distinct triples liftable) is a one-step cyclic-model observation. It fails two audit tests: same-`K` collisions and missing iterability. The level-3 constructed witnesses tested only partially (`9/120` distinct triples found within a bounded circular-pop search among first 10 reps), and failures were search-limited, so this is diagnostic only.

### 5.3 Exact missing inequality

To close U2 positively via D53-2 one must prove the existence of constants `C,C_0,C'` and, for all sufficiently large `k`, families `S_k` of `M_k` **distinct `G`-classes or `K`-values** with:
1. a representative of each class in `S_k` of length `≤L_k`;
2. at least `M_k^3/(CC')` distinct multisets from `S_k` realized by `(3,C_0)`-liftable triples;
3. the resulting parent classes contain an iterable subfamily of the same form at length `≤3L_k+C_0`;
4. `M_0` above the explicit threshold `exp((log(CC'))/2)` after discarding duplicates.

Neither step (2) with `K`-distinctness nor step (3) is proved. In particular, no claim of exponential class growth for GS3 or Hanoi3 follows from the present computations.

## 6. Finite-index branching subgroups

Let `K⊲G` be finite index. Every `G`-conjugacy class intersected with `K` splits into at most `[G:K]` `K`-classes (conjugation by the finitely many `G/K` cosets). Hence
\[
\#\{\text{`K`-classes}\}\le [G:K]\,\#\{\text{`G`-classes}\},
\]
so exponential `K`-conjugacy growth implies exponential `G`-conjugacy growth. (PROVED.)

However, passing to `K=G'` (GS3) or `K=H'` (Hanoi3) or to `St(1)` changes the word metric and the section budget. In particular, Hanoi's clean identity `R=Σ|s_i|+2c` uses the single-coordinate generator actions of `{a,b,c}`; a Schreier generating set mixes several letters and invalidates it. No finite-index subgroup was found that improves the critical cost ratio to `q<3` or yields a matched-cost closure. The problem remains **OPEN**; the only proved transfer is the implication to `G` once classes in a finite-index subgroup are separated.

## 7. Attempts and outcomes

1. **Formalize class-level lifting and wreath invariants:** SUCCESS (D56-1, D56-1a, D56-2). Exact subgroup constraint for conjugators clarified; D41 cycle-product warning respected.
2. **Build finite class-level lift graphs:** PARTIAL. Exact cyclic-class graphs for Hanoi `L≤8` and GS3 `L≤6`; positive finite closures found. Audit then showed `K`-collapse and finite-quotient conjugacy (`H_2` merges two seed classes), preventing promotion to `G`-classes.
3. **Exploit conjugates/rotations to beat exact obstructions:** SUCCESS in a limited sense (Hanoi `bababa` gives class-level diagonal lift length 6, beating exact length 12). No iterable family obtained.
4. **Distortion lower bound:** PARTIAL/OBSTRUCTION. Proved exact entropy obstruction to generic cancellation-free class lifting in the free-product model (`λ<1.70`, almost all triples require `c>0`), plus group-metric identities `R=Σ|s_i|+2c` and syllable bounds. Missing: control of `c>0`, group relations, and sparse iterative subfamilies.
5. **D53-2 application:** NOT CLOSED. Threshold calculus and exact missing iterability/density inequality stated; no exponential conjugacy growth claim.

## 8. Adversarial audit

- **Finite-level class graphs are not iterability proofs.** We do not claim exponential growth from any finite clique or density. The largest cyclic full closure (Hanoi `L=8`, size 3) is explicitly demoted because it fails `K`-distinctness.
- **Free-word/conjugacy length vs group length.** The entropy theorem D56-7 is stated for the free-product transducer/cyclic classes. Actual `H` has additional relations; the group-metric statement has only the general identity Lemma D56-3 and lower bound `q≥3`. No free-product class count is presented as a count of actual `H`-conjugacy classes without a `K`- or quotient-separation certificate.
- **Wreath conjugation formulas.** For root-fixing parents only the child-class multiset is used; for non-root-fixing children the full cycle product/D53 `K_n` is retained. D41's `ab~ba` obstruction is not repeated.
- **Subgroup conjugacy constraints.** We note explicitly that equality of child-class multisets guarantees conjugacy in `G≀Sym(3)` but not necessarily in `G`; the `L`-constraint (D56-1(3)) is part of the definition. We use only the forward implication (G-conjugacy ⇒ invariant) for distinctness, so no false converse is assumed.
- **`K` invariant coarseness.** D53-1 `K_n` is a sufficient separator, never a conjugacy criterion. The Hanoi `L=8` computations show how coarse it is; the report uses this to refute claims of distinctness from cyclic words, not to assert actual conjugacies beyond the finite quotient `H_2` statement.
- **D53-2 threshold/distinctness.** The threshold `log M_0>(log C)/2` is stated. The finite cyclic counts that appear to exceed it are not used as evidence of exponential growth because they fail `K`-distinctness or iterability.
- **Hanoi identity.** Lemma D56-3 uses the group Cayley metric and parity flip; it does not assume the free product. It is stronger than D53's free-product derivation for the inequality `R≥Σ|s_i|_G`. The equality case requires minimal-length conjugates and `c=0`.
- **GS3 section lengths.** `|s_i|≤m` is a free-product/syllable bound; additional group relations can only shorten sections, so it remains valid (upper bound on section length) in the quotient.
- **No overclaim of obstruction.** Theorem D56-7 rules out generic exact cancellation-free lifting in the free-product model and forces any such family to be exponentially sparse; it does **not** rule out all class-level iterative families, nor protocols with bounded/linear cancellations, nor uses non-cyclic group conjugates.

## 9. Exact open remainder

1. **Iterability/distortion:** Decide whether there exist `G`-classes or `K`-values for Hanoi3 or GS3 satisfying the four conditions of Section 5.3 at `q=3`. The key quantitative missing inequality is a uniform lower bound on the fraction of `(3,C_0)`-liftable triples inside the iterated parent families (or an entropy/closure argument showing this fraction decays exponentially, which would give a sharp obstruction).
2. **Hanoi `c>0` control:** Extend the D56-7 entropy bound from `c=0` to `c≤C_0` and to linear `c=εL`, and transfer it from the free-product model to actual `H`-conjugacy classes/group word lengths.
3. **Actual conjugacy of cyclic classes:** Determine whether the D53 `K_n` collisions at Hanoi `L=8` are genuine `H`-conjugacies (e.g. whether `ababacbc~ababcacb` already in `H`); construct stronger conjugacy invariants or prove separate conjugacy transversals.
4. **Conjugacy growth of GS3/Hanoi3:** Still open; GS3 word-growth type remains open in the literature, so an exponential class lower bound would also settle GS3 word growth.
5. **Finite-index subgroups:** Check whether any finite-index branching subgroup (with its own generating set) admits a matched-cost schedule not visible in the ambient generators.

## 10. Cross-route reuse

- **Route B/C class and shell counting:** Lemma D56-1 is the reusable audit template for any root-fixing parent class count: count unordered child-class multisets, then separately check conjugator-code constraints in `G`. The `K`-distinctness test catches overcounts from cyclic/free-product models (as happened with the Hanoi `L=8` seed).
- **D53-2 users:** The threshold formula (D56-5.2) and the distinction between full closure, constant positive triple density, and exponentially decaying density is directly reusable for Route C kernel-product/kernel-ball lifting and Route B shell lifting. Full clique is stronger than necessary; what matters is a lower bound on the fraction of lifted multisets inside the iterated family.
- **Regular-language entropy obstruction:** The method of pairing a finite-state cancellation-free parent language`λ^R` with the `2^L` class supply gives a reusable sharp test for matched-cost protocols in any group with a finite-state section transducer. It turns a heuristic "sparse" observation into a quantitative distortion lower bound, and identifies `c>0`/group-relation control as the exact extension needed.
- **Finite quotient audit:** The `H_2` conjugacy merge of two cyclic seed classes is a warning for all finite-level class graphs: finite quotient conjugacy can only merge real classes; conversely cyclic/free-product classes are not automatically real classes.

## 11. Reproducibility

Light single-threaded Python scripts in `/tmp/d56` (reusing `/tmp/d53` symbolic transducers):

- `/tmp/d56/hanoi_classes.py`, `/tmp/d56/hanoi_cliques.py`, `/tmp/d56/hanoi_classes6.py`: exhaustive cyclic-class lift graphs for Hanoi `L=2,4,6`.
- `/tmp/d56/hanoi_L8_save.py`, `/tmp/d56/hanoi_L8_edges.pkl`, `/tmp/d56/hanoi_L8_inspect2.py`: cancellation-free enumeration and exact class triple graph at Hanoi `L=8`.
- `/tmp/d56/hanoi_seed_L8.py`, `/tmp/d56/hanoi_seed_classes.py`: level-24 parents from the `L=8` seed.
- `/tmp/d56/hanoi_K_seed.py`, `/tmp/d56/hanoi_conj_check.py`: `K_n` collapse and `H_2` conjugacy audit.
- `/tmp/d56/gs3_class_analysis.py`: exhaustive GS3 class graphs `L=4,6`.
- `/tmp/d56/lift_long.py`, `/tmp/d56/witness_lift.py`, `/tmp/d56/circular_lift.py`: reverse-pop cancellation-free lift check and circular-rotation search.
- `/tmp/d56/nocancel_pf.py`, `/tmp/d56/nocancel_pf3.py`: cancellation-free automaton spectral radius and integer Perron upper-bound certificate.

No heavy GAP/BFS; all runs bounded and single-threaded.
