# Route D53 report: general cycle-product invariant, matched-cost lifting criterion, and U2 probes GS3/Hanoi3 (2026-12-20)

Scope: focused Route D task on universal gate **D-C′** using U2 probes Gupta–Sidki 3 (GS3) and Hanoi3. Read `cross_route_transfer_matrix`, `strategic_research_frame_2026-12-20`, `route_recovery_plan_2026-12-20`, D42/D43/D49/D51/D34/D35/D5 (plus D41/D52 for audit). No shared doc edited. Light single-threaded Python only (`/tmp/d53`). Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESIS**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **REFUTED/OBSTRUCTION**, **OPEN**.

## 0. Headline

1. **D53-1 (PROVED): genuine finite-depth cycle-product invariant for any self-similar action.** For `g` with root permutation `σ`, the invariant is the conjugacy data of the **full products of sections around cycles of `σ`**, recursively; replacing the base point of a cycle changes the product by conjugacy by a section of `g`, and conjugation by `h` sends the product at cycle `O` to a conjugate (by a section of `h`) of the same product at cycle `ρ_h(O)`. This gives a clean sufficient non-conjugacy lemma and resolves the D41 `ab~ba` obstruction by retaining the full cycle product.
2. **D53-2 (PROVED): recursive lifting/selection criterion and exact cost dichotomy.** If a family of `M_k` classes at length `≤L_k` produces at least `M_k^δ/C` distinct parent `K`-values at length `≤qL_k+O(1)`, then `M_k ≥ exp(c L_k^{log δ/log q})` (after a base threshold). Cases: `δ>q` is **impossible** (pigeonhole against the ball), `δ=q` gives **exponential** conjugacy growth with explicit rate, `1<δ<q` gives only subexponential `exp(Θ(L^{log δ/log q}))`. Fink regular-branch lifting is `δ=d`, `q=dM` (`M` = localization length of branching copies): `M>1` gives only `σ=log d/log(dM)<1`, never exponential; matched `M=1` is required.
3. **D53-3 (PROVED UNDER LITERATURE HYPOTHESIS): exact first-level section-image theorem for GS3 and Hanoi3.** Using the Schreier generators of `St(1)` and the known regular-branch structure over `G'` (GS3, index 9) and `H'` (Hanoi3, index 8), for both groups the section image `L=ψ(St(1))≤G³` is the **full preimage of an explicit finite abelianization code**:
   - GS3: 3-dimensional code `W_3≤(F_3²)^3`, `|W_3|=27`, `[G³:L]=27`;
   - Hanoi3: 4-dimensional code `W_2≤(F_2³)^3`, `|W_2|=16`, `[H³:L]=32`.
   Thus validity of a root-fixing section triple is **purely a finite abelianization condition**; contrary to odd `F_k` (D43-F) or `Bas₂(O₂²)` (D49–D51), the validity language is structurally closed (every triple in the code has a unique parent in `St(1)`). The remaining obstruction is purely **word-length cost** (distortion of `ψ^{-1}:L→St(1)`).
4. **D53-4 (PROVED / COMPUTATIONAL CERTIFICATE / OBSTRUCTION): constant-cost cycle-product recursion does not close at the naive matched cost for the U2 probes; no exponential family obtained.**
   - Hanoi3: exact identity `|w|=Σ|s_i|+2c(w)` (`c`=number of section-word cancellations), so `q≥3`; matched `q=3` forces `c=0` (cancellation-free). Diagonal triples `(g,g,g)` are **impossible** in cancellation-free form (`g≠1`), and `(ab,ab,ab)` has exact minimal parent length **12** (`=6L`), certified by exhaustive search plus `H_3` finite-quotient exclusion. For exact representative-word lifting with `q=3`, no three section words may share their last letter, so a closed family has size `≤6` (PROVED under exact-word hypothesis). Finite max-clique checks (`L=4`: max `3`; no closed pair) confirm severe sparsity. Cancellation-free root-fixing words form a finite-state regular language with growth rate `≈1.69562^n`.
   - GS3: each `t/T` syllable contributes one letter to every coordinate, each `a/A` rotates coordinates; parent length `R=2m±1` (`m=#t/T` syllables) and every section length `≤m`, so naive cost `q≥2`; capacity counting forces `q≥3` for full lifting (`δ=3>q`). Diagonal `(t,t,t)` has exact minimal parent length **14** (`=14L` for `L=1`, word `taTAtAtAtATatA`), certified by exhaustive search plus `G_3` quotient exclusion. `q=3` is critical and not ruled out by our arguments; no simple no-cancellation criterion holds.
   - Both groups remain subject to Fink's subexponential regular-branch bound `exp(n^σ)` (`σ∈(0,1)`), and **no explicit exponential family** was found. Exact open remainder is the section-lifting distortion / restricted class-level cost at `q≈3`.

## 1. D53-1: general finite-depth cycle-product invariant — PROVED

Let `G≤Aut(T_d)` be self-similar (all sections of elements of `G` again lie in `G`), faithful action, with left action convention `g(xv)=ρ_g(x)\,g_x(v)`. Then
\[
\rho_{gh}=\rho_g\rho_h,\qquad (gh)_x=g_{\rho_h(x)}h_x,\qquad \rho_{g^{-1}}=\rho_g^{-1},\qquad (g^{-1})_x=(g_{\rho_g^{-1}(x)})^{-1}.
\]
For `k=hgh^{-1}` and `y∈{0,…,d-1}`,
\[
\rho_k=\rho_h\rho_g\rho_h^{-1},\qquad
k_{\rho_h(y)}=h_{\rho_g(y)}\,g_y\,h_y^{-1}. \tag{D53-1a}
\]
Let `v:G→G^{ab}` be abelianization (a conjugacy invariant; may be omitted when `G^{ab}` is trivial). For `g∈G` let the cycles of `ρ_g` be `O=(x_0\,x_1\,\dots\,x_{q-1})` with `x_j=ρ_g^j(x_0)` and define the **cycle product**
\[
C_O(g;x_0):=g_{x_{q-1}}g_{x_{q-2}}\cdots g_{x_0}\in G
\]
(equivalently the section of `g^q` at `x_0`). Replacing the base point by `x_j` conjugates `C_O` by a section of `g`:
`C_O(g;x_1)=g_{x_0}C_O(g;x_0)g_{x_0}^{-1}` (indices mod `q`).

Define recursively the finite-depth invariant `K_n(g)` (`n≥1`) in the root group `ρ(G)` (conjugacy class in `ρ(G)`; if `ρ(G)` is abelian, the element itself; for `ρ(G)=S_d`, cycle type suffices):
\[
K_1(g)=\bigl([\rho_g]_{\rho(G)},\,v(g)\bigr),\qquad
K_n(g)=\Bigl([\rho_g]_{\rho(G)},\,v(g),\,
  \bigl\{\!\!\bigl\{(|O|,\,K_{n-1}(C_O(g;x_O))\bigr):O\text{ cycle of }\rho_g\bigr\}\!\!\bigr\}\Bigr)\quad(n\ge2),
\]
where `x_O` is any base point of `O`, and the outer braces are a sorted multiset.

**Theorem D53-1 (PROVED).** `K_n` is invariant under `G`-conjugacy for every `n≥1`. Hence `K_n(g)≠K_n(h)` implies `g,h` are not conjugate in `G`.

**Proof.** `v` is a class function and `[ρ_{hgh^{-1}}]_{\rho(G)}=[\rho_g]`. Let `O=(x_0\cdots x_{q-1})` be a cycle of `ρ_g`, and write `y_j=x_j` for clarity. By (D53-1a), for `k=hgh^{-1}` the cycle `ρ_h(O)=(ρ_h(x_0)\cdots ρ_h(x_{q-1}))` has
\[
C_{\rho_h(O)}(k;\rho_h(x_0))
 =k_{\rho_h(x_{q-1})}\cdots k_{\rho_h(x_0)}
 =(h_{x_0}g_{x_{q-1}}h_{x_{q-1}}^{-1})
  (h_{x_{q-1}}g_{x_{q-2}}h_{x_{q-2}}^{-1})\cdots
  (h_{x_1}g_{x_0}h_{x_0}^{-1})
 =h_{x_0}\,C_O(g;x_0)\,h_{x_0}^{-1}. \tag{D53-1b}
\]
The inner factors telescope. By induction on `n`, `K_{n-1}` agrees on conjugate elements, and the cycles of `ρ_k` are exactly the permuted cycles of `ρ_g`, preserving lengths and multisets. Start-point independence follows from the `g_{x_0}`-conjugacy above. ∎

**Corollary D53-1a (root-fixing multiset).** If `ρ_g=id`, all cycles are singletons and
\[
K_n(g)=\bigl(\mathrm{id},\,v(g),\,\{\!\{K_{n-1}(g_x):x\in\{0,\dots,d-1\}\}\!\}\bigr).
\]
Thus for a root-fixing parent, distinct unordered multisets of child `K_{n-1}`-values force distinct `K_n`-values and non-conjugate parents.

**D41 audit (`ab~ba`).** In Basilica `B=<a,b>`, `a=(1,b)σ`, `b=(1,a)`, the words `ab` and `ba` are conjugate. Sections: `ab` has `(1,ba)`, cycle product along the root swap is `(ba)\cdot1=ba`; `ba` has `(a,b)`, cycle product `b\cdot a=ba`. Thus `K_n(ab)=K_n(ba)` for every `n`, while the abelianized section trees differ (D41-2). At any root-swapping node the invariant retains only the full cycle product, never individual section abelianizations. The genuine wreath invariant at a cycle `O` is the conjugacy class of `C_O(g;x_0)`; our recursive `K_{n-1}` is a coarser class function used for separating families, not the complete wreath conjugacy invariant.

## 2. D53-2: recursive lifting/selection criterion and cost trichotomy — PROVED

**Criterion D53-2 (root-fixing multiset lifting).** Let `G≤Aut(T_d)` be self-similar with sections in `G`. Suppose there are finite sets `S_k` (`k≥0`) of pairwise non-conjugate elements, represented by words of length `≤L_k`, with `M_k=|S_k|`, and constants `δ>1`, `q≥1`, `C≥1`, `C_0≥0` such that for every `k`:

1. **(Lift)** at least `M_k^δ/C` pairwise distinct unordered `d`-multisets of classes from `S_k` are realized as the first-level section multisets of root-fixing elements `g` of word length `≤qL_k+C_0`; different multisets give different `K_{n_k+depth}`-values (automatic from Corollary D53-1a once sections carry distinct `K_{n_k}`-values, with invariant depth increasing by 1 per lift);
2. **(Iterability)** the lifted parent classes again admit such representatives, or a constant fraction `1/C'` does (absorbing `C'` into `C` and `δ-ε`).

If the base logs satisfy `a_{k_0}:=\log M_{k_0}>\log C'/(\delta-1)` (or `M_{k_0}` above the explicit binomial threshold for repetitions), then
\[
\log M_k\ \ge\ \delta^{\,k-k_0}\Bigl(a_{k_0}-\frac{\log C'}{\delta-1}\Bigr)+\frac{\log C'}{\delta-1},
\qquad
L_k\le q^{k-k_0}\Bigl(L_{k_0}+\frac{C_0}{q-1}\Bigr), \tag{D53-2a}
\]
so with `L_k\asymp q^k` and `R=\Theta(L_k)`,
\[
M_k\ \ge\ \exp\!\Bigl(c\,R_k^{\,\log\delta/\log q}\Bigr) \qquad(c>0). \tag{D53-2b}
\]

**Proof.** From (Lift), `M_{k+1}≥M_k^δ/C`. Put `a_k=\log M_k` and `C_1=\log C`. Then `a_{k+1}≥δ a_k-C_1`; subtracting the fixed point `a^*=C_1/(δ-1)` gives `a_{k+1}-a^*≥δ(a_k-a^*)`, yielding (D53-2a). The length recursion gives `L_k≤q^{k-k_0}(L_{k_0}+C_0/(q-1))`. If `L_k\asymp q^k`, write `q^k=L_k^{log?}`: more precisely `R_k=L_k` and `δ^{k-k_0}=(q^{k-k_0})^{log δ/log q}=(L_k/L_{k_0})^{log δ/log q}`, giving (D53-2b) after adjusting the constant. ∎

**Immediate cases.**
- **`δ>q`**: `α=log δ/log q>1`, so (D53-2b) would give `f_G(R)≥M_k≥exp(cR^α)`, impossible since a finitely generated group on `s` generators has `|B_G(R)|≤(2s)^R`. Hence no infinite lifting protocol with `δ>q` can exist (pigeonhole obstruction). This is the general form of D49-2 (there the four-phase composition map has length factor `8` and full pair-lifting exponent `2^4=16>8`).
- **`δ=q` (matched cost)**: `α=1`, giving **exponential** conjugacy growth. From (D53-2a) with `δ=q`, `\log M_k≥(\log M_{k_0}-a^*)R_k/R_{k_0}+a^*`; for `R_k≤R<qR_k`, `f_G(R)≥M_k≥exp(\frac{\log M_{k_0}-a^*}{q R_{k_0}}R)`. In the clean common-length case `L_k=q^kL_0`, the rate is `(\log M_0-a^*)/L_0`.
- **`1<δ<q`**: `α<1`, giving only subexponential power growth `exp(cR^α)`; this is the Fink/branching bottleneck.
- **`δ=1`**: the recurrence gives only polynomial factors in `R` (no exponential).

**D43-5 specialization.** With `d` children and every unordered `d`-multiset liftable at length `≤qL`, `M_{k+1}≥\binom{M_k+d-1}{d}≥M_k^d/d!`, so `δ=d`, `C=d!`. Matched cost is `q=d` (p-Basilica: `q=p`, base `M_0=2` or `p+1`, D43-4 gives `σ=1`). When the lifting is restricted to a subfamily of size `M_k^{d'}`, use `δ=d'`.

**Fink regular-branch model.** Let `G` be regular branch over a finite-index normal `H` on the `d`-ary tree, with branching generators of `(H,\dots,H)_1` of `X`-length `≤M` (Fink arXiv:1409.8222 Thm 4.3). Fink's recursion is `f_G(dMn)≥(1/Q)f_G(n)^d` (`Q=TK` finite); iterating gives
\[
f_G((dM)^i n)\ge (f_G(n)/Q)^{d^i},
\qquad \sigma=\frac{\log d}{\log(dM)}\in(0,1]\quad(M\ge1),
\]
hence `f_G(R)≳\exp(R^\sigma)`. In D53-2 terms `δ=d`, `q=dM`:
- if `M>1`, then `q>d`, `α=log d/log(dM)=σ<1`: **never exponential**, even if word growth is exponential;
- if `M=1`, then `q=d`, matched cost, and Fink's recursion already becomes exponential `exp(cR)`.
Thus the only way a regular-branch recursion can prove exponential conjugacy growth is a **matched-cost (M=1 or constant-overhead) lifting lemma**.

**Where the obstruction criteria bite.**
- **D41 root swap**: a non-root-fixing parent does not give independent child invariants; `K_n` only sees the full cycle product `C_O` (and its conjugacy class). Abelianizing `C_O` loses branching information (`ab~ba`). Any lifting protocol must therefore use root-fixing parents (all cycles singleton) or encode ordered data into distinct full cycle products.
- **D49–D51 weighted-cycle**: synchronized multi-coordinate validity imposes a phase-composition map `T`; if over one phase cycle the forced branching exponent exceeds the length factor, it is a `δ>q` impossibility (D49-2 `T^4=8I` gives `16>8`). At critical `δ=q`, tail-support/segment constraints can still kill iteration (D51-1/D51-2; D51-3 local exponent `1.6789 < 8^{1/4}=1.6818` and exact second-lift collapse to 0 edges).
- **D52 quotient**: for `Bas₂(O₂²)` every proper quotient is virtually nilpotent, so quotient transfer cannot supply an exponential-class witness; D53-2 is a direct-class criterion, not quotient-based.
- **B42 warning**: the criterion counts actual conjugacy classes via `K_n`-separated parents, not free-section classes or quotient classes, so no free-saturation assumption is used.

## 3. D53-3: exact first-level section image for GS3 and Hanoi3 — PROVED UNDER LITERATURE HYPOTHESIS

All computations exact and single-threaded; recursions verified symbolically and against depth-4 tree permutations.

### 3.1 GS3

Use D35 convention (prompt's `b` is `t`):
\[
G=\langle a,t\rangle,\qquad a=(1,1,1)\tau\ \ (\tau=(0\,1\,2)),\qquad
t=(a,a^{-1},t),\qquad a^3=t^3=1.
\]
Root image `ρ(G)=⟨τ⟩≅C_3`, `[G:G']=9`, `G^{ab}≅C_3^2` (`a↦(1,0)`, `t↦(0,1)`). Root stabilizer index 3. Schreier transversal `{1,a,a^2}` gives
\[
\mathrm{St}_G(1)=\langle t,\ a t a^{-1},\ a^2 t a^{-2}\rangle
\]
and, with `A=a^{-1}`, `T=t^{-1}`, the exact section triples
\[
\psi(t)=(a,A,t),\qquad \psi(a t a^{-1})=(t,a,A),\qquad
\psi(a^2 t a^{-2})=(A,t,a). \tag{D53-3.1}
\]
Thus `L=ψ(St_G(1))` is generated as a subgroup of `G³` by `u_0,u_1,u_2` (and inverses). GS3 is regular branch over `G'` with `[G:G']=9` (D34/D35 literature), so `(G')^3≤ψ(G'∩St(1))≤L`. Reducing the three `u_i` in `(G/G')^3=(F_3²)^3` gives a 3-dimensional subspace `W_3` of `(F_3^2)^3` (coordinates `(a_0,t_0,a_1,t_1,a_2,t_2)∈F_3^6`) spanned by
\[
(1,0,2,0,0,1),\quad(0,1,1,0,2,0),\quad(2,0,0,1,1,0).
\]
Equivalently, `W_3` is defined by the three linear constraints (in `F_3`)
\[
a_1+2t_1+a_2+t_2=0,\qquad
t_0+2t_1+a_2=0,\qquad
a_0+t_1+2t_2=0. \tag{D53-3.2}
\]
Since `(G')^3=ker(G^3→(G/G')^3)` is contained in `L` and `L` maps onto `W_3`, **L is the full preimage of `W_3`**. Hence `[G^3:L]=3^{6-3}=27`, and:

**Theorem D53-3a (GS3 section criterion, PROVED UNDER LITERATURE HYPOTHESIS).** An ordered triple `(s_0,s_1,s_2)∈G^3` is the first-level section triple of a unique element of `St_G(1)` iff its abelianization vector lies in `W_3`. Uniqueness holds because `ψ` is injective on `St_G(1)` (faithful action).

In particular `W_3` contains the diagonal vector `(0,1,0,1,0,1)` (so `(t,t,t)` is valid as an element of `L`) and `(0,2,0,2,0,2)`; the valid length-1 triples realized by length-1 root-fixing words are the 2 ordered triples `(a,A,t),(A,a,T)`, while all 6 cyclic rotations `u_i^{±1}` occur as section triples of words of length ≤8.

### 3.2 Hanoi3

Use D34 convention:
\[
H=\langle a,b,c\rangle,\quad a^2=b^2=c^2=1,
\]
\[
a=(1,1,a)(01),\qquad b=(1,b,1)(02),\qquad c=(c,1,1)(12). \tag{D53-3.3}
\]
Root image `ρ(H)=S_3`, `[H:H']=8`, `H^{ab}≅C_2^3` (letter parities), `[H:St_H(1)]=6`. A Schreier transversal for `S_3` (`1,a,b,c,ab,ac`) gives 8 root-fixing generators with section triples
\[
(a,bc,a),\ (b,b,ca),\ (cb,a,a),\ (c,c,ba),\ (bc,a,a),\ (b,b,ac),\ (a,cb,a),\ (c,c,ab).
\]
The subgroup `L=ψ(St_H(1))` is generated by these eight triples. Hanoi3 is regular branch over `H'` (`[H:H']=8`, D34 literature), so `(H')³≤L`. The parity images of the eight triples span a 4-dimensional subspace `W_2` of `(F_2^3)^3` (coordinates `(a_0,b_0,c_0,a_1,b_1,c_1,a_2,b_2,c_2)∈F_2^9`), e.g. with basis
\[
\begin{aligned}
&(1,0,0,\,0,1,1,\,1,0,0),\quad (0,1,0,\,0,1,0,\,1,0,1),\\
&(0,1,1,\,1,0,0,\,1,0,0),\quad (0,0,1,\,0,0,1,\,1,1,0),
\end{aligned}
\]
with five defining constraints
\[
\begin{aligned}
&a_0+b_0+a_1+b_1=0,\qquad b_0+c_0+b_1+c_1=0,\\
&c_0+b_1+a_2=0,\qquad a_1+b_1+a_2+b_2=0,\qquad b_1+c_1+b_2+c_2=0.
\end{aligned} \tag{D53-3.4}
\]
Thus **L is the full preimage of `W_2`**, `[H^3:L]=2^{9-4}=32`, and:

**Theorem D53-3b (Hanoi3 section criterion, PROVED UNDER LITERATURE HYPOTHESIS).** An ordered triple `(s_0,s_1,s_2)∈H^3` is the section triple of a unique element of `St_H(1)` iff its parity vector lies in `W_2`.

The diagonal vector `(1,1,0,1,1,0,1,1,0)` lies in `W_2`, so `(u,u,u)` is algebraically valid for every word `u` with parity `(1,1,0)` (e.g. `ab`).

### 3.3 Consequence: validity closure, cost is the only obstruction

For both U2 probes the section-validity condition is a **linear code on finite abelianizations**, hence:
- choosing any family `S` of classes with common abelianization `v` such that the diagonal `(v,v,v)` lies in `W` (GS3: `v=(0,1)`; Hanoi: `v=(1,1,0)`) makes **every unordered triple of classes algebraically realizable** as a root-fixing section triple;
- there is no D43-F-style non-closed language obstruction and no D49–D51 synchronization obstruction at the existence level;
- the only obstruction to D53-2 is the **word-length cost** `|ψ^{-1}(s_0,s_1,s_2)|` relative to the child word lengths. Finite index of `L≤G^3` implies by Schreier rewriting that this cost is at most linear with some finite constant (the Fink-type `q_F`), but it is strictly larger than `3` for diagonal examples below.

## 4. D53-4: cost obstructions and light computations for GS3/Hanoi3

### 4.1 Hanoi3: exact length identity, cancellation-free obstruction, diagonal certificate

For `w∈H` of reduced word length `R` with sections `(s_0,s_1,s_2)` and `S=Σ|s_i|`, each appended generator multiplies exactly one section by a generator; in the Cayley graph of `H` with involutive generating set `{a,b,c}` the word length of that section changes by `±1`. Hence
\[
R=S+2c(w),\qquad c(w)\in\mathbb Z_{\ge0}. \tag{D53-4.1}
\]
Consequently, if three child sections each have minimal word length `L`, any parent has length `R≥3L`, so `q≥3`. If `q=3`, equality forces `c(w)=0`: **every section multiplication is cancellation-free**.

**Lemma D53-4a (diagonal obstruction, PROVED).** No cancellation-free root-fixing parent has three equal nonidentity sections `(g,g,g)`.

*Proof.* Work with the reduced section words `(s,s,s)` and the reverse transducer for (D53-3.3): a pop is allowed from coordinate 0 if the word ends in `c`, from coordinate 1 if it ends in `b`, from coordinate 2 if it ends in `a`; popping removes that letter and swaps the other two coordinates. Let `ℓ` be the last letter of the nonempty reduced word `s`. If `ℓ=a`, the only possible first pop is an `a`-pop from coordinate 2, giving state `(s,s,s^-)`. Now coordinates 0 and 1 both end in `a`, but require `c` and `b`; and `s^-` is reduced so it does not end in `a`, so coordinate 2 cannot pop either. Stuck. The cases `ℓ=b,c` are symmetric (pop from coordinate 1 or 0, leaving two copies at mismatched coordinates). ∎

**Computational certificate (diagonal cost).** `(ab,ab,ab)` is not realizable with `R=6` (`c=0`); exhaustive check of all reduced root-fixing words of even length `≤10` in the exact finite quotient `H_3` (depth-3 action, `|H_3|` quotient evaluation) gives **0** parents with sections `(ab,ab,ab)` in `H_3`. The word
\[
w=ababcbcacbcb\quad(|w|=12)
\]
has symbolic sections `(ab,ab,ab)` (computed by the exact free-product transducer and verified forward), so the exact minimal parent length is **12** (`=6L` for `L=|ab|=2`). This is a **COMPUTATIONAL CERTIFICATE**.

**Exact-word `q=3` cap (PROVED under exact-representative hypothesis).** Suppose a family `S` of reduced section words of common minimal length `L` is such that every triple of **distinct** words of `S` is the section triple of a cancellation-free parent of length `3L` with sections equal to those words. In any cancellation-free valid triple, the three section words cannot all end in the same letter: if they do, the first pop removes the last letter of one copy and leaves two unchanged copies at the two positions requiring the other two letters, with the altered word ending in a different letter; no move is possible (same argument as Lemma D53-4a). Therefore, for each letter `ℓ∈{a,b,c}`, at most two words of `S` can end in `ℓ`; hence `|S|≤6`. In particular a full exact-word `q=3` recursive triple-lifting protocol cannot iterate with growing `M_k`. (The class-level version, where each class may choose a conjugating cyclic rotation per occurrence, is **OPEN**.)

**Finite diagnostic screens.**
- For `L=2`, the only cancellation-free all-length-2 triples at `R=6` are six unordered triples of the form `(u,u,u^{-1})` on the three pairs `{ab,ba}`, `{ac,ca}`, `{bc,cb}`; no diagonal and no three-distinct-word triple.
- For `L=4` (all 24 reduced words), there are 20 valid unordered all-length-4 triples at `R=12`, 14 with three distinct words; the largest set of distinct words all of whose triples are valid has size **3** (e.g. `{abab,acac,bcbc}`). No pair is closed under repeated/multiset lifting.
- Cancellation-free words form a finite-state regular language: tracking the last letters of the three sections (`∅,a,b,c`) under append rules `a:(s_1,s_0,s_2a)`, `b:(s_2,s_1b,s_0)`, `c:(s_0c,s_2,s_1)`, a transition is forbidden exactly when the target section ends in the appended letter. Exact DP counts of root-fixing cancellation-free words `N_R` for even `R`: `N_4=12, N_6=24, N_8=60, N_{10}=234, N_{12}=576, N_{14}=1710, N_{16}=5076, N_{18}=14088, N_{20}=41244`; the geometric ratio `N_R/N_{R-2}→2.8751298` (base per letter `≈1.69562 <2`). These are diagnostic; they show no-cancellation parent words are exponentially sparse, but an asymptotic bound on closed subfamilies is not proved.

### 4.2 GS3: syllable cost, minimal diagonal certificate, critical exponent

Write a canonical reduced word in `C_3*C_3` with `m` syllables from `{t,T}` and `n` syllables from `{a,A}`; syllables alternate, so `|m-n|≤1` and the word length is `R=m+n=2m±1`. Each `t/T` syllable contributes one letter to each of the three sections (`(a,A,t)` or `(A,a,T)`), each `a/A` syllable only cyclically permutes coordinates. Therefore every first-level section has reduced length `≤m`, and if three child sections have common minimal length `L`, a parent has `m≥L` and `R≥2L-1` (`q≥2`). Counting the possible section triples from parents of length `R`: there are `≤6^m` products of the six generator triples `u_i^{\pm1}` with `m≈R/2`, so the number of section triples is at most `6^{R/2+O(1)}`; combined with the pigeonhole in D53-2, full triple lifting with `q<3` is impossible (`δ=3>q`). The critical value is `q=3`; unlike Hanoi3, the length change under multiplication in `C_3*C_3` can be `-1,0,+1`, so `q=3` does not force a simple cancellation-free condition.

**Computational certificate (diagonal cost).** The triple `(t,t,t)` has an exact parent word of length **14**:
\[
w=taTAtAtAtATatA,\qquad \psi(w)=(t,t,t),\quad |w|=14.
\]
Exhaustive check of all reduced root-fixing words of length `≤13` in the exact depth-3 quotient `G_3` gives no parent of `(t,t,t)`; hence the exact minimal parent length is **14** (`=14L` for `L=1`). Label **COMPUTATIONAL CERTIFICATE**.

**Diagnostic K-values.** With the refined invariant `K_n` using `v(g)` at each node (D53-1), distinct `K_n` values on all reduced GS3 words of length `≤13` are small: e.g. at length 13 (`16384` words), `|K_1|=9`, `|K_2|=17`, `|K_3|=66`, `|K_4|=190`, `|K_5|=232`; for Hanoi at length 9 (`768` words), `|K_1|=4`, `|K_2|=16`, `|K_3|=19`, `|K_4|=19`. These are free-product-model counts (no extra `H`/`G` relations applied) and are diagnostic only: they show that constant-depth `K_n` is very coarse, as expected from finite base alphabet (unlike Basilica's unbounded `v(g)∈Z²`). Exponential separation requires depth growing with `R`, exactly the matched-cost regime.

### 4.3 What is proved for U2 and what remains

- **PROVED / PROVED UNDER LITERATURE:** exact section-image codes D53-3a/b; algebraic closure of triple lifting in fixed abelianization cosets; Hanoi length identity and diagonal no-cancellation lemma; exact-word `q=3` cap `|S|≤6`; Fink regular-branch subexponential lower bounds apply to both (GS3 regular branch over `G'`, Hanoi over `H'`).
- **COMPUTATIONAL CERTIFICATES:** minimal parent lengths `12` for `(ab,ab,ab)` (Hanoi) and `14` for `(t,t,t)` (GS3), using exact finite-quotient exclusion up to one less length; Hanoi L=4 clique max `3`; cancellation-free automaton growth rate `≈1.69562`.
- **OPEN:** (i) distortion lower bound for `ψ^{-1}:L→St(1)` on generic triples; (ii) whether a class-level conjugate-representative lifting at `q=3` or any constant `q` can give exponential classes; (iii) exponential conjugacy growth of Hanoi3 and GS3; (iv) GS3 word growth intermediate vs exponential (as flagged in D35; an exponential class lower bound would imply exponential word growth, so this is not accessible by a formal finite-state argument alone).

## 5. Attempts and outcomes

1. **General invariant:** SUCCESS. D53-1 proved the full cycle-product invariant and exact conjugation twist; checked on D41 `ab~ba`.
2. **General lifting criterion and cost comparison:** SUCCESS. D53-2 gave the recurrence, the `δ` vs `q` trichotomy, matched-cost exponential rate, the `δ>q` impossibility, and the Fink comparison `q=dM`.
3. **GS3/Hanoi3 exact section structure:** SUCCESS. D53-3a/b proved the section image is the full preimage of an explicit finite abelianization code; this closes the validity question and isolates distortion as the obstruction.
4. **Constant-cost closure test for U2:** PARTIAL/OBSTRUCTION. Diagonal minimum-length certificates, Hanoi no-cancellation language and exact-word `q=3` cap, GS3 capacity bound `q≥3`, finite clique/closure checks. No exponential family; no subexponential class upper bound either. The core matched-cost problem is open.

## 6. Adversarial audit

- **D41:** all non-root-fixing statements use full cycle products; no abelianized leaf labels are used. `K_n` is coarser than the full wreath conjugacy class but is a genuine class function; equality of `K_n` is never claimed to imply conjugacy.
- **D43-5:** the rate formula uses `M_k^δ/C` and requires a base above the fixed-point threshold; without a base lower bound above `log C/(δ-1)` (or enough binomial counts) the recursion can collapse. We state the threshold and do not overclaim from small `M_0`. The unordered `d`-multiset count has binomial exponent `d`; constant `d!` losses only shift additive logs and preserve the exponential rate when `δ=q` provided the base is above threshold.
- **D49–D51:** the `δ>q` case is a pigeonhole impossibility; it does not rule out restricted protocols dominated by `δ≤q` or `δ=q` with tail obstructions. D51-1/D51-2 are additional obstructions at critical cost; D53-3 shows U2 does not have a synchronization/tail obstruction at existence level, only distortion.
- **D52:** U2 groups are not `Bas₂(O₂²)`; no quotient transfer was attempted or used.
- **B42:** no free-class/quotient saturation assumption; distinctness uses `K_n` values of actual parents.
- **Regular branch hypotheses:** D53-3a/b rely on the literature claims GS3 regular branch over `G'` (index 9) and Hanoi3 regular branch over `H'` (index 8), as recorded in D34/D35 (Bartholdi–Grigorchuk survey; Grigorchuk–Šunić; D34 explicit branch witnesses). If one refuses the Hanoi `(H')³≤ψ(H'∩St(1))` inclusion, D53-3b reduces to `W_2`-containment for the subgroup generated by the eight Schreier triples; the eight-triple span and rank calculation are unconditional.
- **Computational certificates:** the exclusion searches enumerate all reduced words in the free product presentation (`C_3*C_3` for GS3, `C_2*C_2*C_2` for Hanoi; every group element has such a reduced word of no greater length) and compare sections in the exact finite quotient `G_3`/`H_3`; if no shorter parent exists in the quotient, none exists in the infinite group. The positive parents were verified symbolically (free-product section computation matches tree depth-4 checks). The `K_n` counts and clique/growth numbers are diagnostic only and not used in proofs.
- **No overclaim:** no exponential family or class-poor upper bound is claimed for either probe; "cost obstruction" refers to the naive matched-cost multi-coordinate lifting protocols and diagonal/exact-word settings, not a proof that all restricted lifting is impossible.

## 7. Exact open remainder and cross-route reuse

**Open.**
1. For GS3 and Hanoi3: determine whether the section-lifting distortion of `ψ^{-1}:L→St(1)` admits a constant-cost triple lifting (possibly using restricted class families/conjugates) with `q≤3`; equivalently, decide whether D53-2 can be instantiated with `δ=3,q=3`.
2. Determine conjugacy growth of Hanoi3 (exponential vs subexponential) and of GS3; determine GS3 word growth (intermediate vs exponential).
3. Extend the code criterion D53-3 to other U2/U3 self-similar regular-branch groups (e.g. `a3_094` once branch structure known) and to arbitrary finite-index branching subgroups: compute `L=ψ(St(1))` as preimage of `L_ab` and quantify distortion.

**Cross-route reuse.**
- **Route B/C:** D53-1 gives a reusable finite-depth conjugacy-invariant test for shell/class counts and centralizer-fusion sanity checks; D53-2's `δ`–`q` trichotomy is a universal diagnostic for any kernel/product-sum lifting (`q` = length factor, `δ` = branching exponent). The exact section-image preimage method (Schreier + finite abelianization code) is reusable in Route C kernel-ball/fusion analyses of finite-index subgroups.
- **Route A:** D53-3's preimage description gives exact finite-level section-validity for GS3/Hanoi towers, useful for derived-length/congruence-quotient computations.
- **Fink/regular branch:** D53-2 restates the `M=1` matched-cost necessity; any new branch group with `M=1` automatically gets exponential classes, while `M>1` can only give `exp(n^σ)`.

## 8. Reproducibility

Scripts (temporary, single-threaded Python, no shared docs changed): `/tmp/d53/explore.py` (depth-4 tree group ops and generator checks), `/tmp/d53/symbolic.py` (free-product section transducers verified against tree ops), `/tmp/d53/abimage.py` + `/tmp/d53/check_W.py` (code spans and membership checks), `/tmp/d53/gs3_L_bfs.py` (minimal St-factor word for `(t,t,t)`), `/tmp/d53/gs3_minquot.py` and `/tmp/d53/hanoi_minquot.py` (finite-quotient exclusion certificates at minimal parent lengths), `/tmp/d53/hanoi_diag.py` (diagonal search), `/tmp/d53/hanoi_nocancel_lang.py` + `/tmp/d53/hanoi_ratio.py` (cancellation-free automaton counts/growth), `/tmp/d53/hanoi_clique4.py` (max clique at `L=4`), `/tmp/d53/kinv_ab.py` (refined `K_n` counts). No heavy GAP/BFS; all runs kept single-threaded and light.
