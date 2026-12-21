# Route D73 report: kernel-ball saturation vs joint section-routing diameter for p-Basilica (2026-12-21)

Scope: single focused main-track Route D73 agent on universal gate **C-MH1'**, attacking the remaining kernel-ball entropy saturation of D67-6 after D72 closed the `lambda`/`H_lift` half for p-Basilica. Read `docs/route_recovery_plan_2026-12-20.md`, `docs/strategic_research_frame_2026-12-20.md`, `docs/cross_route_transfer_matrix.md`, `docs/proof_ledger.md` rows C35/C38/D67/D72, and reports D67 and D72. Only this report was written; no shared doc, `main.tex`, or `ROUTE1.md` edited. Light single-threaded exact Python under `/tmp/d73` only (no GAP, no parallel processes, no web search; literature status is taken from the tick brief and D67/D72).

Labels: **PROVED** / **PROVED UNDER HYPOTHESIS** / **COMPUTATIONAL** / **COMPUTATIONAL CERTIFICATE** / **REFUTED** / **OPEN**.

---

## 0. Executive summary

1. **What the D72 routing normal form actually gives (PROVED audit).** On the all-`G'` branch (`alpha(w)=beta(w)=0`), a word `w` is a closed `beta`-walk on `C_p`; `a/A` letters at a vertex decorate the corresponding root-section word by `b/B`, and `b/B` steps cross cycle edges and append `a/A` to the corresponding root-section word. D72's Support Cost Lemma is a **lower bound** on the number of cycle steps needed to realize one prescribed reduced section word. It is not a parametrization with upper length, and D67-6 concerns quotient ball mass, not the minimum length of one kernel class. For general `St(1)` words the walk has winding number `beta(w)/p = alpha(root sections)`; D67-3/D67-4 handle that nonzero-visible branch separately.

2. **Sharp single-support lift formula (PROVED, D73-1).** If `u` is a freely reduced word with `alpha(u)=beta(u)=0` (`u in G'`), one can explicitly route `w in G'` whose root sections reduce to `(u,1,...,1)` with
   \[
   N_a(w)=N_b(u),\qquad N_b(w)=N_a(u)+(p-1)M(u),
   \]
   hence
   \[
   |w|_G=|u|_G+(p-1)M(u)\le p\,|u|_G.
   \tag{D73-1}
   \]
   This matches D72's lower bound and the decoration lower bound simultaneously. It covers only one active root coordinate. It also **REFUTES** any naive additive lift assertion `|w|<=sum_i |u_i|+O(1)` in the sparse branch: the factor `p` on `a/A` letters is genuine.

3. **Exact sufficient joint lift bound (OPEN) implies saturation.** Define:
   \[
   (\mathrm{RU}_p)\qquad
   \exists C_p<\infty\ \forall m\ge2,\ \forall (x_0,\dots,x_{p-1})\in\psi(K_m)\subset K_{m-1}^p,
   \]
   there is a lift `w in St_G(m-1)` of the corresponding `K_m`-class with
   \[
   |w|_G\le p\max_{0\le i<p}|x_i|_{G_{m-1}}+C_p .
   \tag{D73-2}
   \]
   **PROVED UNDER HYPOTHESIS `RU_p`:** the kernel diameters satisfy
   \[
   D_m^K:=\max_{x\in K_m}|x|_{G_m}\le \Big(p+\frac{C_p}{p-1}\Big)p^{m-1},
   \tag{D73-3}
   \]
   and `diam(G_m)=O_p(p^{m-1})`; in particular the entire kernel is in a ball of radius `C p^{m-1}` for a constant `C=C(p)`, so `q_m(Cp^{m-1})=1`. This would prove D67-6 (and even constant-fraction H2) immediately. No proof or refutation of `RU_p` was obtained.

4. **Exact missing inequality / cover form.** Without `RU_p`, the exact missing statement is the joint lift-cover inequality
   \[
   \#\Big\{(x_0,\dots,x_{p-1})\in\psi(K_m):
   \ \exists\text{ lift }w,\ |w|_G\le C p^{m-1}\Big\}
   \ \ge\ |K_m|\,p^{-o(p^{m-1})}.
   \tag{D73-4}
   \]
   A pointwise sufficient condition is `RU_p`. Any fixed positive-fraction cover at every level suffices for H2-o because `-\log_p q_m=O(1)=o(p^{m-1})`; constant-fraction H2 requires the full/summable version. A universal lower bound (D73-4) is `|w|_G >= sum_i |x_i|_{G_{m-1}}`, which only scales as `O(p^{m-1})` if section diameters do.

5. **Finite diagnostics (COMPUTATIONAL).** Exact checks show the pointwise bound `|w|<=p max_i|x_i|+O(p)` against **actual group section distances** is consistent at the first nontrivial levels: for all `64` elements of `K_4` at `p=2`, the maximum excess `|g|-2 max_i|x_i|` is `2` (7 elements exceed `2 max`, none by more than `2`); for all `2187` elements of `K_3` at `p=3`, the maximum excess `|g|-3 max_i|x_i|` is `6=2p` (1102 positive excesses). Exact BFS gives `p=3, n=3` quotient diameter `24`, kernel diameter `24`, and kernel distance histogram (see §5), refining D67's ball counts. These are finite diagnostics, not proofs.

6. **Literature/transfer boundary.** p-Basilica is contracting with `lambda=2/3` and weakly regular branch over the infinite-index subgroup `G'`, not regular branch over a finite-index subgroup. Profinite Solovay-Kitaev/branch-diameter arguments for Grigorchuk/Gupta-Sidki (Bradford) do not directly transfer: their finite-index branch expansion and bounded commutator distortion are unavailable uniformly, and a generic polylog bound `(log |G_n|)^a` with `a>1` would not imply fixed-radius saturation anyway. Contraction gives upper bounds on section lengths from a word, the wrong direction for `RU_p`; p-CSP gives no metric bound; C-MH2a remains independent.

---

## 1. Exact conventions, quotient levels, and metric distinctions

### 1.1 D67/D72 convention — VERIFIED

Use throughout
\[
a=(1,\dots,1,b),\qquad b=(1,\dots,1,a)\sigma,\qquad \sigma=(0\,1\,\cdots\,p-1),
\tag{D73-5}
\]
with `alpha(a)=1, alpha(b)=0, beta(a)=0, beta(b)=1` and right-multiplication routing
`(ga)_x=g_x a_x`, `(gb)_x=g_{\sigma(x)}b_x`. Thus:
- `a^eps` appends `b^eps` to root-section coordinate `p-1`;
- `b` rotates sections left and appends `a` at coordinate `p-1`;
- `B=b^{-1}` rotates sections right and appends `A` at coordinate `0`.

At `p=2` this swaps `a,b` relative to C22/C31/C35/C38 (`a=(1,b)sigma,b=(1,a)`); norms and the values `L_n,C_n,r_n` agree after the swap. No formula below mixes conventions.

### 1.2 Quotient-level audit and a D72 wording caveat

Let `G_n=G/St_G(n)`, `K_n=St_G(n-1)/St_G(n)`, and
\[
K_n^{G'}:=\frac{(G'\cap St_G(n-1))\,St_G(n)}{St_G(n)}=K_n\cap G_n'.
\tag{D73-6}
\]
For `w in G'\cap St_G(n-1)` its root sections `u_0,...,u_{p-1}` lie in `St_G(n-2)` with
\[
\alpha(u_0)=\cdots=\alpha(u_{p-1})=0,\qquad \sum_i\beta(u_i)=\alpha(w)=0,
\tag{D73-7}
\]
and changing `w` by an element of `St_G(n)\cap G'` changes the sections by `St_G(n-1)`. Therefore only the classes
\[
\bar u_i:=u_i St_G(n-1)\in K_{n-1}
\tag{D73-8}
\]
are intrinsic; an element of `St_G(n-1)\setminus\{1\}` may be invisible in `K_{n-1}`. This is D72's audited support convention and is used below.

**Audit caveat on D72's “equivalently over classes of `K_n^{G'}`”.** D72 defines
\[
\mu_n=\min\{|w|_G:\ w\in G'\cap St_G(n-1),\ w\notin St_G(n)\}
\tag{D73-9}
\]
over **actual** words in `G'`. It is not automatic that this equals the minimum quotient word metric of nonzero classes in `K_n^{G'}`: a representative of a class in `((G'\cap St(n-1))St(n))/St(n)` may be `w=gs` with `g in G'\cap St(n-1)`, `s in St(n)`, so `w` need not lie in `G'` and can have `pi(w)=pi(s)\in\Lambda_n` (where `\Lambda_n=\pi(St(n))`). D67-3 shows such visible pieces can in principle be shorter than `C_n`. The proofs of D72's H1/H2 are unaffected because they lower-bound words actually lying in `G'`, and the exact `lambda_n` statement is unaffected (any shortest word for a nonzero class in `K_n` lies in `St(n-1)\setminus St(n)` and is handled by D67-3 if its exact `pi` is nonzero). But the parenthetical “equivalently over nonzero classes of `K_n^{G'}`” in D72 §1.2 should be read as a statement about actual `G'`-representatives, not quotient geodesics. D73's saturation target uses quotient ball metrics of `G_n`, so this distinction must be kept.

### 1.3 What D67-6 actually asks

D67-6 defines
\[
q_n(s)=\frac{|K_n\cap B_s(G_n)|}{|K_n|},\qquad
f_n(R)=\frac{|B_R(G_n)|}{|G_n|},
\tag{D73-10}
\]
with `B_s(G_n)` the word ball in the finite quotient for the images of `a,b`. Since `G_n` is generated by the images of `a,b`, the quotient distance is
\[
|g|_{G_n}=\min\{|w|_G:\ w\mapsto g\ \text{in }G_n\}.
\tag{D73-11}
\]
For `g in K_n`, any such word lies in `St_G(n-1)` as an actual element (preimage of `St(n-1)/St(n)`), so `K_n` ball distance is a minimum over actual `St(n-1)` words. This is **not** a statement about the infinite-index subgroup `St_G(n)` as a group with its own word metric, nor about minimum representatives forced to have exact `pi=0`.

The remaining C-MH1' statement is
\[
\exists C>0:\quad \log_p|K_n\cap B_{Cp^{n-1}}(G_n)|=r_n-o(p^{n-1})
\quad\Longleftrightarrow\quad
q_n(Cp^{n-1})=p^{-o(p^{n-1})},
\tag{D73-12}
\]
up to a constant factor in `C` for the necessary direction (D67-6). Constant-fraction H2 needs the stronger summable deficits `sum_m -log_p q_m(Cp^{m-1})<infty`. Any bound `q_m(Cp^{m-1})=1` simultaneously settles both.

---

## 2. D72 routing normal form and K_n: what is, and is not, controlled

### 2.1 General routing description — PROVED

Let `w` be a word over `{a,A,b,B}`. Its `beta`-walk moves `+1` on `b` and `-1` on `B` on the cycle `C_p`. For `w in St_G(1)` (`beta(w) divisible by p`) the walk closes modulo `p` with winding number `t=beta(w)/p`. Fix a root coordinate and label the corresponding edge `e`. Then in the raw section word for that coordinate:

- each traversal of `e` by a `b/B` step of `w` appends one `a/A` letter (direction encodes exponent sign);
- each `a/A` letter of `w` placed while the walk is at the decoration vertex appends one `b/B` letter;
- `b/B` steps along other edges do not touch this coordinate.

If `w in St_G(1)` has root sections `u_0,...,u_{p-1}` (actual elements, or raw words), D67-1 gives
\[
\alpha(u_0)=\cdots=\alpha(u_{p-1})=t,\qquad
\sum_i\beta(u_i)=\alpha(w),\qquad
\beta(w)=p\,t.
\tag{D73-13}
\]
Consequently the net number of `a` minus `A` crossings of each edge equals the common winding `t`; the walk visits each edge with that net flow, and the total number of cycle steps is `N_b(w)`.

### 2.2 The all-`G'` branch

When `w in G'` (`alpha(w)=beta(w)=pi(w)=0`), one has `t=0`, so (D73-13) specialises to (D73-7), and D72's Support Cost Lemma applies to the free reduction `u` of any chosen section:
\[
N_b(w)\ \ge\ N_a(u)+(p-1)M(u),
\tag{D73-14}
\]
with `M(u)=N_a(u)-2` if `u` starts `a` and ends `A`, and `M(u)=N_a(u)` otherwise (`N_a` counts all `a/A` letters). For a word `w` whose raw reduced root sections are `u_0,...,u_{p-1}`, the exact identities are:
\[
N_a(w)=\sum_{i=0}^{p-1} N_b(\text{raw section }i)\ \ge\ \sum_{i=0}^{p-1} N_b(u_i)
\tag{D73-15}
\]
(each `a/A` letter of `w` is a decoration in exactly one root coordinate), and
\[
N_b(w)=\sum_{i=0}^{p-1} N_a(\text{raw section }i)\ \ge\ \sum_{i=0}^{p-1} N_a(u_i)
\tag{D73-16}
\]
(each `b/B` letter crosses exactly one edge and appends to exactly one raw section). Here reduction can only decrease letter counts, so inequalities with the reduced sections `u_i` hold. Combining with (D73-14) for every coordinate gives the useful (still lower) bound
\[
N_b(w)\ \ge\ \max\Big\{\sum_i N_a(u_i),\ \max_i\big(N_a(u_i)+(p-1)M(u_i)\big)\Big\}.
\tag{D73-17}
\]
D72's H1/H2 proofs use (D73-14)–(D73-17) together with the layer letter-count bounds `E_r,D_r`.

### 2.3 Why D72 cannot give an upper bound

`K_n` is elementary abelian of rank `r_n~p/(p+1)p^{n-1}` with exact recursive tuple description (D67-2):
\[
\psi(K_n)=
\begin{cases}
K_{n-1}^{\,p},&n\ \text{even},\\[1mm]
\{(x_0,\dots,x_{p-1})\in K_{n-1}^{\,p}:\ \bar\alpha(x_0)=\cdots=\bar\alpha(x_{p-1})\},&n\ \text{odd},
\end{cases}
\tag{D73-18}
\]
where `\bar\alpha:K_{n-1}\to C_p` is the visible class map when `n-1` is even. D72's minimal lengths `lambda_n~p^{n/2}` and `mu_n~p^{n/2}` are far below the D67-6 radius scale `p^{n-1}`. They show that at least one nonzero kernel class is short, not that a positive-entropy fraction of the `r_n` directions is reachable. The lower-bound inequalities (D73-14)–(D73-17) forbid short representatives; they give no construction that covers all/sufficiently many admissible tuples in (D73-18). Upgrading them to an upper bound requires solving the joint routing/surjectivity problem stated in §4.

“Short” in D67-6 means a quotient witness `w` with `|w|_G<=Cp^{n-1}` for a fixed constant `C=C(p)>0`, or for the weaker H2-o cover condition length `Cp^{n-1}` covering all but `p^{o(p^{n-1})}` logarithmic deficit. It does **not** mean short relative to `lambda_n` or relative to the sum of section lengths alone.

---

## 3. Sharp single-support lift formula

The first multi-level case that can be settled completely is a tuple with one nonzero root coordinate in the all-`G'` branch.

**Lemma D73-1 (single-support routing is sharp; PROVED).** Let `u` be a nonempty freely reduced word with `alpha(u)=beta(u)=0` (`u` represents an element of `G'`). For every coordinate `j in {0,...,p-1}` there exists a word `w` representing an element of `G'` whose first-level root sections freely reduce to `(1,...,1,u,1,...,1)` (with `u` in coordinate `j`) and satisfy
\[
N_a(w)=N_b(u),\qquad
N_b(w)=N_a(u)+(p-1)M(u).
\tag{D73-19}
\]
In particular
\[
|w|_G=|u|_G+(p-1)M(u)\le p\,|u|_G.
\tag{D73-20}
\]
The bound is sharp against D72: `N_b(w)` and `N_a(w)` both attain the lower bounds (D73-15) and (D73-14) for this `u`.

**Proof.** Work in the coordinate `j`, label its edge with tail `s` and head `s+1` so that an `a` crossing goes tail-to-head and an `A` goes head-to-tail, and let decorations for coordinate `j` be appended when the walk is at the head (as in D72's proof). Read `u` from left to right. Whenever the next letter of `u` is `a` or `A`, place the walk at the required tail/head and cross edge `e_j` in the required direction, appending that letter. Whenever the next letter is `b/B`, stand at the head of `e_j` and append it as a decoration (`a` or `A` letter of `w`). If the walk is not at the required vertex, travel along the complement path `C_p\setminus\{e_j\}` of length `p-1`; this does not touch edge `e_j`. Choose the initial vertex (head or tail) to minimise the prefix-plus-suffix complement distance; the minimum is `0` if the required start vertex equals the final end vertex, and `p-1` otherwise. Between consecutive surviving letters of `u`, because `u` is freely reduced, `A` is never immediately followed by `a`; the forced complement traversals are exactly the count in D72's definition of `M(u)`:
- after each `A` that is not the last letter;
- before each `a` that is not the first letter;
- plus the prefix/suffix mismatch indicator.

Thus total edge crossings on `e_j` are `N_a(u)`, and total complement steps are `(p-1)M(u)`. All occurrences of `a/A` in `w` are the decorations for `u`, so `N_a(w)=N_b(u)`. Every `b/B` step of `w` crosses some edge; on `e_j` its net exponent is `alpha(u)=0`. Since the walk starts and ends at the same vertex, every edge has the same net flow, so every other edge has net flow `0`. On every other coordinate `i\ne j`, only `b/B` steps of `w` crossed its edge, and no decorations were inserted there; hence its raw section word is a pure `a/A` word of net exponent `0`. The free group on one generator is abelian (`<a>≅Z`), so every pure `a/A` word of net exponent `0` freely reduces to the empty word. Therefore all other sections reduce to `1`, and the section of `w` in coordinate `j` is exactly `u` (no cancellation occurs inside `u` because `u` is freely reduced and decorations/edge letters are inserted in its exact order). Finally `beta(w)=0` because the cycle has winding `0` (`alpha(u)=0`), and `alpha(w)=sum_i beta(section_i)=beta(u)=0`; hence `w in G'`. This proves (D73-19)–(D73-20). ∎

**Corollary D73-2 (single-active lift upper).** For a `K_m`-class whose admissible tuple in `K_{m-1}^p` has at most one nonzero coordinate `x in K_{m-1}^{G'}` (represented by a reduced `u`), there is a lift of length at most `p|x|_{G_{m-1}}`. Hence `RU_p` holds for all tuples with support `<=1`.

**Limits.** D73-1 does not address tuples with `r>=2` active coordinates, which is where dense kernel entropy lives. It also shows that the factor `p` in (D73-15) is genuinely multiplicative on `a/A` letters in the sparse branch, so a hypothetical bound of the form `|w|_G<=sum_i |u_i|+O(1)` is **REFUTED** (already by `u=a^m`-type words with large `N_a`, where (D73-19) has length `~p N_a` while `|u|~N_a`). The point of `RU_p` is that `p max_i|u_i|`, unlike `sum_i |u_i|`, accommodates both the sparse factor `p` and the dense `p`-coordinate sum.

---

## 4. Joint lift bound, conditional diameter, and exact open cover inequality

### 4.1 Universal lower bound on lifts

**Lemma D73-3 (section-sum lower bound; PROVED).** Let `t=(x_0,...,x_{p-1}) in \psi(K_m)` and let `w in St_G(m-1)` be any word projecting to the corresponding class in `K_m`. Then
\[
|w|_G\ \ge\ \sum_{i=0}^{p-1}|x_i|_{G_{m-1}}.
\tag{D73-21}
\]
**Proof.** The raw first-level section words of `w` have total length exactly `|w|_G`: every letter of `w` contributes exactly one letter (`a/A` contributes `b/B`, and `b/B` contributes `a/A`) to exactly one raw section word. Reducing a raw section gives an actual section element whose image in `G_{m-1}` is `x_i`; its group quotient norm is at most its reduced word length, which is at most the raw length. Summing over `i` gives (D73-21). ∎

For `p=2` this is C22-5. It shows that a tuple whose coordinates all have length about `D_{m-1}` needs at least `p D_{m-1}` letters; this is consistent with the target `Cp^{m-1}` if `D_{m-1}=O(p^{m-2})` and shows why sparse and dense tuples have different optimal routing overheads.

### 4.2 The missing joint upper bound `RU_p`

Define `(\mathrm{RU}_p)` as (D73-2): for every `m>=2` and every admissible tuple `(x_0,...,x_{p-1}) in \psi(K_m)`, there exists a lift `w in St_G(m-1)` of the corresponding `K_m` class with
\[
|w|_G\le p\max_i |x_i|_{G_{m-1}}+C_p,
\tag{D73-22}
\]
where `C_p` is independent of `m`. This interpolates between the two necessary behaviours:
- one active coordinate: cost `~p|x|` (D73-1);
- `p` dense coordinates of equal size: `sum_i |x_i|=p max_i|x_i|`, so the bound reduces to the natural additive lower bound up to lower-order `C_p` (D73-3).

**Theorem D73-4 (`RU_p` implies diameter bound and saturation; PROVED UNDER HYPOTHESIS `RU_p`).** Assume `(\mathrm{RU}_p)` for all `m>=2`. Let
\[
D_m^K:=\max_{x\in K_m}|x|_{G_m}.
\]
Then
\[
D_m^K\le \Big(p+\frac{C_p}{p-1}\Big)p^{m-1}\qquad(m\ge1),
\tag{D73-23}
\]
and consequently `diam(G_m)=O_p(p^{m-1})`. In particular, for
\[
C_*:=p+\frac{C_p}{p-1},
\tag{D73-24}
\]
one has `K_m \subseteq B_{C_* p^{m-1}}(G_m)`, hence
\[
q_m(C_*p^{m-1})=1
\tag{D73-25}
\]
for every `m>=1`. Thus D67-6 holds with `C=C_*` (and the summable-deficit condition for constant-fraction H2 holds trivially, with zero deficits).

**Proof.** The base `m=1` has `K_1=G/St(1)≅C_p`, all elements represented by `b^r` with `0<=r<p`, so `D_1^K<=p-1<p`. For `m>=2`, a class `x in K_m` corresponds bijectively by (D73-18) to an admissible tuple in `\psi(K_m)`. Choose a lift `w` from `RU_p`; each coordinate satisfies `|x_i|_{G_{m-1}}<=D_{m-1}^K`, so
\[
|x|_{G_m}\le |w|_G\le pD_{m-1}^K+C_p.
\tag{D73-26}
\]
Taking the maximum over `x` gives `D_m^K<=p D_{m-1}^K+C_p`. Set `E_m=D_m^K/p^{m-1}`; then
\[
E_m\le E_{m-1}+\frac{C_p}{p^{m-1}},
\]
so `E_m<=E_1+C_p\sum_{j=2}^{m}p^{-(j-1)} <= 1+C_p/(p-1)` (using `D_1^K/p^0<=p-1<p`; absorb `1` into `p`). This yields (D73-23) after checking constants; explicitly, use the stronger base `D_1^K/p^0 <= p`, then `C_* = p + C_p/(p-1)` works.

For `diam(G_m)`, let `D_m^G=\operatorname{diam}(G_m)`. Any `g in G_m` projects to `\bar g in G_{m-1}`. Choose a shortest word of length `<=D_{m-1}^G` representing `\bar g`, lift it to `w in G_m`, and write `g=w k` with `k in K_m` (or `k w`; `K_m` normal). Then `|g|_{G_m}<=|w|+|k|<=D_{m-1}^G+D_m^K`. Summing over levels with `D_1^G<=p` gives `D_m^G<=p+\sum_{j=2}^{m}D_j^K=O_p(p^{m-1})`. Finally (D73-25) is immediate from `D_m^K<=C_*p^{m-1}` and `q_m` definition. ∎

**Remarks on constants and weaker hypotheses.**
- If one proves only `diam(G_m)<=A p^m`, then `K_m\subseteq B_{A p^m}=B_{A p\cdot p^{m-1}}`, so D67-6 follows with `C=A p`; both `O(p^{m-1})` and `O(p^m)` are acceptable because `C` is allowed to depend on `p` but not on `m`.
- The same conclusion follows if `RU_p` is replaced by `|w|<=K_p p\max_i|x_i|+C_p` only when `K_p=1`; any fixed `K_p>1` iterates to `K_p^m p^{m-1}`, which is **not** `O(C_p p^{m-1})` and does not directly give fixed-radius saturation. This is why the coefficient `p` in (D73-22) must be exact, not `(1+eps)p`.
- A fixed positive-fraction cover at every level is already enough for H2-o, since `q_m>=p^{-O(1)}` gives `-\log_p q_m=O(1)=o(p^{m-1})`. Constant-fraction H2 requires `\sum_m -\log_p q_m<infty`, so the bounded/`p^{-O(1)}` cover is not enough there; `q_m=1` from `RU_p` is.

### 4.3 The exact open lift-cover inequality

For an admissible tuple `t=(x_0,...,x_{p-1}) in \psi(K_m)`, define its quotient lift length
\[
\Lambda_m(t):=\min\{|w|_G:\ w\in St_G(m-1),\ w\text{ projects to the }K_m\text{-class of }t\}.
\tag{D73-27}
\]
Then the exact kernel-ball count is
\[
|K_m\cap B_R(G_m)|=\#\{t\in\psi(K_m):\ \Lambda_m(t)\le R\}.
\tag{D73-28}
\]
Thus D67-6 saturation is exactly the surjectivity/covering inequality
\[
\#\{t\in\psi(K_m):\Lambda_m(t)\le C p^{m-1}\}
\ge|\psi(K_m)|\,p^{-o(p^{m-1})}.
\tag{D73-29}
\]
This is the precise missing upper-bound/surjectivity statement. `RU_p` is a pointwise sufficient condition; the cover inequality (D73-29) is weaker and could hold even if exceptional tuples violate `RU_p` by more than `C_p`. The universal lower bound (D73-21) is compatible with both; no obstruction to (D73-29) is known.

**Why a no-excess routing claim is false (COMPUTATIONAL diagnostic on the abstract edge-sequence model).** Even at the level of closed walks on `C_3`, exact target edge sign sequences (`++--`, `++--`, `-+-+`) of equal net `0` (realisable as `a/A` projections of freely reduced words separated by `b` decorations, e.g. `aabAA`, `aabAA`, `AbAbAba` with `alpha=0`) admit **no** closed walk consuming exactly those `12` crossings; a tiny exhaustive state check finds zero exact schedules. Adding canceling excursions makes a route possible (minimum `14` in a bounded cancellation model). So any proof of `RU_p` must use representative flexibility/decorations/cancellation; exact edge-by-edge scheduling alone fails. This is a finite combinatorial diagnostic, not a statement about a p-Basilica kernel element.

---

## 5. Finite exact diagnostics

All computations here are single-threaded exact Python under `/tmp/d73` and are certificates/diagnostics at fixed small `p,n`, not all-`n` arguments.

### 5.1 `p=2, n=4`

Exact BFS on depth-4 leaves gives `|G_4|=4096`, `diam(G_4)=16=2^4`, and `|K_4|=64`. Kernel distance histogram:
\[
\{0:1,\ 2:1,\ 4:2,\ 6:3,\ 8:6,\ 10:11,\ 12:12,\ 14:15,\ 16:13\}.
\tag{D73-30}
\]
Thus `diam(K_4)=16=2\cdot 2^{n-1}`; ball at radius `p^{n-1}=8` contains `13/64` and radius `2p^{n-1}=16` contains all. This reproduces C35/D67.

**Actual-section check of `RU_p` at `p=2,n=4` (COMPUTATIONAL DIAGNOSTIC).** For every one of the `64` kernel elements `g in K_4`, extract its two first-level sections as elements of `G_3`, compute their exact `G_3` distances `d_0,d_1`, and compare with `|g|_{G_4}`. The excess `|g|-2 max(d_0,d_1)` has histogram
\[
\{-6:1,\ -4:10,\ -2:22,\ 0:24,\ 2:7\}.
\tag{D73-31}
\]
Hence `|g|<=2 max_i|x_i|+2` for all `g in K_4`; 7 elements violate the additive-zero bound by exactly `2=p`. Consistent with `RU_p` with `C_2>=2`, but finite.

### 5.2 `p=3, n=3`

Exact full BFS on the depth-3 permutation action gives `|G_3|=3^{11}=177147`, `diam(G_3)=24`, `|K_3|=3^7=2187`. Exact kernel distance histogram:
\[
\begin{array}{c|rrrrrrrrrr}
d&0&3&5&7&8&9&10&11&12&13\\\hline
\#&1&2&4&8&24&20&40&24&128&96
\end{array}
\]
\[
\begin{array}{c|rrrrrrrrrrr}
d&14&15&16&17&18&19&20&21&22&23&24\\\hline
\#&196&166&294&238&234&286&250&98&60&12&6 .
\end{array}
\tag{D73-32}
\]
This refines D67's cumulative counts: `diam(K_3)=24`, `|K_3\cap B_9|=59`, `|K_3\cap B_{18}|=1475`, `|K_3\cap B_{24}|=2187`. Thus at fixed `C=8/3` (radius `24`) the kernel is covered; `24/3^{n-1}=24/9=8/3`.

**Actual-section check at `p=3,n=3` (COMPUTATIONAL DIAGNOSTIC).** For all `2187` elements of `K_3`, extract three first-level sections in `G_2` (`|G_2|=81`) and compare `|g|_{G_3}` with `3 max_i|x_i|_{G_2}`. The excess `|g|-3 max` ranges from `-6` to `6`; 1102 elements have positive excess and the maximum, attained by 6 elements of distance `24` whose three sections all have distance `6`, is `6=2p`. All satisfy `|g|<=3 max_i|x_i|+6`. Again consistent with `RU_p`, not a proof.

### 5.3 Other small data (from D67/C22, not rerun)

- `p=5,n=2`: `|G_2|=5^6`, `diam(G_2)=15`; `K_2` ball counts `41/3125` at `R=5`, `1197/3125` at `R=10`, `3125/3125` at `R=15` (D67). Diameter ratio to `p^{n-1}=5` is `3`.
- `p=2,n=5` (C22 exact BFS): `|G_5|=2^{23}=8,388,608`, `diam(G_5)=36` (`1.125\cdot 2^5`), the `A_5` subgroup has max distance `32=2\cdot 2^4`, and `|B_{32}(G_5)|/|G_5|=0.99938`. This is consistent with `O_p(p^{n-1})` (constant `2`) but again finite.
- The observed exact kernel diameters relative to `p^{n-1}` at `n=3,4` are constant (`2` at `p=2`; `24/9=2.67` at `p=3`; `<=3` at `p=5,n=2`), not visibly growing with `n`. This is evidence for `RU_p`/saturation, not proof.

---

## 6. Cross-route transfer, and why SK/branch-diameter methods do not immediately transfer

1. **Route C C-MH1'.** The remaining gate is exactly (D73-29). D72's `lambda_n/H_lift` closure and D67's `mu_n` exactness do not imply it. If a future tick proves `RU_p` (or a constant-fraction pointwise cover), D73-4 gives `q_m(C_*p^{m-1})=1` or `p^{-O(1)}` and closes H2-o; `q=1` also closes constant-fraction H2. C-MH2a is untouched (D67's `K_4\neq C_4^N` diagnostic and mean-lift vs lower/lift-mass difference).
2. **Reusable templates.** (i) Lemma D73-1 gives a sharp single-support routing construction for any cyclic-root weakly branch tower: the route cost is exactly `|u|+(p-1)M(u)` when the other sections are forced trivial and `alpha(u)=0`. (ii) Lemma D73-3 (`|w|>=sum_i |x_i|`) is a general section-sum lower bound for any tree automorphism group whose generator sections have total letter weight one; it constrains any Route B/C/D lift-budget protocol. (iii) The quotient audit (D73-6) and the D72 `mu_n` caveat apply to any Route C/D argument that conflates exact `G'`-representatives with quotient ball geodesics.
3. **p-CSP / quantitative CSP warning.** p-Basilica has the p-CSP but not the weak CSP; neither statement bounds word length in a ball. Even a quantitative congruence statement controls which normal subgroups occur, not the radius needed to fill `K_n`. D73 uses none.
4. **Solovay-Kitaev / Bradford / regular branch.** The literature theorem recalled in the brief (Bradford, arXiv:1703.05852) proves uniform polylogarithmic diameter bounds for level-stabilizer quotients of Grigorchuk/Gupta-Sidki p-groups using profinite Solovay-Kitaev plus a finite-index regular branch structure; arXiv:1509.01372 similarly uses quantitative CSP for regular branch p-groups. p-Basilica is **weakly regular branch over `G'`**, and `G'` has infinite index in `G` (`G/G'≅Z^2`), not regular branch over a finite-index subgroup; it is contracting with `lambda=2/3` but not known to have the finite-index branch expansion those arguments require. Passing to the finite-index image `G_n'` inside each finite quotient `G_n` has index `|G_n:G_n'|=p^n` growing with `n`, so SK inside `G_n'` does not give a uniform diameter recursion. Moreover, a generic bound `diam(G_n)<=(log |G_n|)^a` is `p^{a n}` up to constants; `a>1` is far above the fixed radius `Cp^{n-1}` needed for D67-6. Only an exponent `a<=1` (linear in `log_p|G_n|~p^{n-1}`) would suffice. No such p-Basilica theorem exists in the sources checked (Petschick-Rajeev, p-Basilica arXiv:2105.12443).
5. **Contraction `lambda=2/3`.** The contraction inequality `ell_2(g)<=(2/3)|g|+1` bounds section lengths above in terms of a word representing `g`. `RU_p` needs the inverse direction: given long section tuples, produce a short ambient lift. Iterating contraction only gives lower bounds of order `(3/2)^n` or `p^{n/2}` for single deep sections (D67 §5.2), far below the `p^{n-1}` scale needed to fill the kernel. It does not supply the missing joint lift bound.
6. **No direct transfer of weak-branch SK.** A speculative weak-branch SK would need: (a) a uniform finite-index-up-to-level mechanism to place independent sections in `G'^p` with cost at most `p max` (this is essentially `RU_p`), and (b) control of the growing index `p^n` of `G_n'` in `G_n`. D72's Support Cost Lemma shows the local distortion has exact factor `p` on `a/A` letters, consistent with the coefficient `p` in `RU_p` but does not prove the multi-coordinate sharing needed for dense tuples.

---

## 7. Exact open remainder and one next step

**Proved here.**
- Quotient/metric audit of D72's `mu_n` and its “equivalently over classes” wording (D73 §1.2).
- Sharp single-support lift formula `|w|=|u|+(p-1)M(u)<=p|u|` (D73-1) and single-active case of `RU_p` (Corollary D73-2).
- General section-sum lower bound `|w|>=sum_i |x_i|` (D73-3).
- Conditional theorem: `RU_p` implies `D_m^K<= (p+C_p/(p-1))p^{m-1}`, `diam(G_m)=O_p(p^{m-1})`, and `q_m(C_*p^{m-1})=1`, hence D67-6 and constant-fraction H2 (D73-4).
- Exact finite diagnostics: `p=2,n=4` and `p=3,n=3` kernel histograms and actual-section `RU_p` excess checks.

**Open.**
1. Prove or refute `(\mathrm{RU}_p)` (D73-22) for arbitrary admissible tuples, especially dense/multi-support tuples. Equivalently, prove the lift-cover inequality (D73-29).
2. No rigorous obstruction to saturation was found. D72's lower bounds and the section-sum lower bound (D73-21) are compatible with `RU_p`; finite kernel diameters scale like a fixed constant times `p^{n-1}` at all computed levels. D72's exact `mu_n` does not imply saturation (D67's warning remains).
3. Constant-fraction H2 additionally needs `sum_m -log_p q_m(Cp^{m-1})<infty`; `RU_p` would give `q_m=1` eventually and close it, while a mere fixed-fraction cover only closes H2-o.

**One next step.** Extend D73-1 from one active coordinate to **two active `G'` coordinates**. Precisely, let `u_0,u_1` be freely reduced words with `alpha=beta=0` and total `beta` sum `0`, and seek a closed `beta`-walk whose raw sections reduce to `(u_0,u_1,1,...,1)` with at most `p max(|u_0|,|u_1|)+C_p` letters. D72's `M(u_i)` support-cost bounds give the lower target; the obstacle is sharing complement traversals between the two edges. A proof would identify the exact additive correction `C_p` and generalize to `r` active coordinates, yielding `RU_p`. A counterexample at `p=2,n=5` or `p=3,n=4` (for an actual `K_m` class, not an abstract sign sequence) would refute `RU_p` and provide the first rigorous obstruction to fixed-radius kernel saturation. This is a clean, bounded next step.

---

## 8. Adversarial audit

1. **Conventions.** All routing uses (D73-5); at `p=2` it is the paper-convention swap of C22/C31/C35/C38. Norms are symmetric and `L_n,C_n,r_n` match after the swap. No formula mixes conventions.
2. **Quotient level.** `K_n=St(n-1)/St(n)` is a quotient; root sections of a lift live in `K_{n-1}`. Lemma D73-1 constructs an actual `w in G'` whose raw sections are `1,...,u,...,1`, so no hidden quotient ambiguity there. The D72 `mu_n` caveat in §1.2 flags the one place where exact `G'` and quotient geodesic minima are not automatically equal.
3. **Single-support formula.** The construction's other sections are pure `a/A` words of net winding `0`; in a one-generator free group such a word reduces to empty regardless of order. Decorations are inserted only at the active coordinate's head vertex and in the exact order of `u`. `w` has `beta=0` by winding zero and `alpha=0` because the only section has `beta=0`. The achieved counts match both D72 lower bounds, so no lower bound is violated.
4. **`RU_p` coefficient.** The conditional theorem requires coefficient exactly `p` in `p max_i|x_i|`; `K_p p` with fixed `K_p>1` iterates to `K_p^m`, which does not yield constant-radius saturation. The additive `C_p` is harmless (summable after dividing by `p^{m-1}`). This exact sensitivity is stated in D73-4.
5. **Diameter vs kernel radius.** `diam(G_m)<=A p^m` is sufficient with `C=Ap`; `diam(G_m)<=A p^{m-1}` with `C=A`. `diam(St_G(m))` in the infinite-index subgroup's own metric is not the relevant object. For kernel classes quotient distance equals minimum over actual `St_G(m-1)` words (D73-11), which is what (D73-27) uses.
6. **Finite diagnostics.** `p=2,n=4` and `p=3,n=3` checks are exhaustive at those levels only. The actual-section excess check uses extracted sections in `G_{m-1}` and exact BFS distances in `G_{m-1}`; no finite-level heuristic is promoted to an all-`n` claim.
7. **Abstract routing counterexample.** The `p=3` sign-sequence no-excess failure is labelled combinatorial/computational only and is not asserted to correspond to an actual `K_m` tuple. It only shows that a proof of `RU_p` cannot ignore decorations/cancellation and rely on exact edge scheduling.
8. **D72 exact `mu_n`.** D72's all-prime proofs of H1/H2 and `lambda_n=L_n` remain valid. The caveat here concerns only the identification of actual `G'`-word minima with quotient geodesic minima of classes in `K_n^{G'}`; it does not reopen the λ/H_lift closure.
9. **No overclaim.** `RU_p` is **OPEN**; no all-`n` diameter bound or kernel-ball saturation is claimed. No refutation is claimed either. Finite data are consistent with `RU_p`.

---

## 9. Reproducibility note

Temporary single-threaded scripts under `/tmp/d73` (not in the repository; no shared docs touched): `p2g4.py`, `p2g4_coords2.py`, `check_HU_p2n4.py`, `p3g3_hist.py`, `check_HU_p3n3.py`, `route_min2.py`, `route_stack.py`, `sections_word.py`. All were tiny/time-capped and run single-threaded; no GAP or parallel processes were used.
