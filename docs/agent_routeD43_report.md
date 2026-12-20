# Route D43 report: exponential conjugacy growth of p-Basilica and screening of generalized Basilica families (2026-12-19)

Scope: focused Basilica-like agent following D42. Read only D42/D41/D40/D37/C38/A37 reports and the corresponding ledger rows. No shared doc edited. Labels: **PROVED**, **OPEN**, **COMPUTATIONAL**.

## 0. Headline

**D43-4 (PROVED, uniform in p, no finite computation):** for every `p>=2`, the p-Basilica group
\[
G_p=\langle a,b\mid \psi(a)=(1,\ldots,1,b),\ \psi(b)=(1,\ldots,1,a)\sigma\rangle
\]
(tree arity `p`) has exponential conjugacy growth. For `R >= p(p+2)`,
\[
f_{G_p}(R)\ge 2^{\delta_p R/[p^2(p+2)]}
=\exp\!\Big(\frac{\log 2\,\delta_p}{p^2(p+2)}R\Big),
\]
where \(\delta_p=\log_2(p+1)-\frac1{p-1}\log_2(p!)=\frac1{p-1}\log_2\frac{(p+1)^{p-1}}{p!}>0\).
In particular **p-Basilica is disqualified for every p>=3**. The proof is simpler than the D42 `K_d` route: root-fixing parents are separated directly by multisets of child **conjugacy classes**, so no root-swapping cycle-product recursion is needed after the base certificate.

**Attempt 2 screening (partial):** `Bas_2(O_m)=G_m` is covered for all `m>=2` (including Basilica at m=2). For general `Bas_s(O_m^d)` (`s>2` or `d>1`) and odd single-ray `F_k` (`k>=3` odd), no exponential bound and no class-poor candidate is proved; exact validity/closure obstructions are isolated (D43-F; Section 2). **OPEN.**

## 1. p-Basilica: genuine invariant, base, and lifting

Use D41's ordered section recurrence: scanning a positive word left-to-right, append `a` adds `b` to section `p-1`; append `b` maps `(s_0,\ldots,s_{p-1})` to `(s_1,\ldots,s_{p-1},s_0a)`. Root permutation is \(\rho_g=\sigma^{k(g)}\), \(k(g)\equiv\#b(g)\pmod p\).

### D43-1 (cyclic-orbit section invariant `K_d^{(p)}`) — PROVED

Put \(K_0(g)=\rho_g\in C_p\). For `d>=1`, let \(k=k(g)\), and for each orbit `O` of \(y\mapsto y+k\) on `Z/p` choose \(x_0\in O\) and write \(x_j=x_0+jk\), `0<=j<q=|O|`. Define
\[
C_O(g;x_0)=g_{x_{q-1}}g_{x_{q-2}}\cdots g_{x_0},
\qquad
K_d(g)=\Big(\rho_g,\ \big\{\!\!\big\{K_{d-1}(C_O(g;x_0)):O\big\}\!\!\big\}\Big).
\]
For \(k=0\), every orbit is a singleton and \(C_O=g_x\).

- **Start independence:** replacing `x_0` by `x_0+k` cyclic-rotates the factors, so `C_O` changes by conjugation in `G_p`; `K_{d-1}` is unchanged by induction.
- **Conjugacy invariance:** using D41's formula \((hgh^{-1})_{\rho_h(y)}=h_{\rho_g(y)}g_yh_y^{-1}\), with \(x_j=x_0+jk\), \(y_j=\rho_h^{-1}(x_j)\), one gets
  \[
  (hgh^{-1})_{x_j}=h_{y_{j+1}}g_{y_j}h_{y_j}^{-1},\qquad
  (hgh^{-1})_{x_{q-1}}\cdots(hgh^{-1})_{x_0}
  =h_{y_0}\big(g_{y_{q-1}}\cdots g_{y_0}\big)h_{y_0}^{-1}.
  \]
  Hence the orbit-cycle products of `hgh^{-1}` are conjugate to those of `g` over a shifted orbit, and their `K_{d-1}` values give the same multiset. Also \(\rho_{hgh^{-1}}=\rho_g\) because \(C_p\) is abelian. ∎

This is the exact `p`-ary cycle-product replacement for D42; no abelianization of `G_p` is needed since `K_0=\rho`.

### D43-2 (two explicit base classes) — PROVED

Let
\[
w_1=a^2b^p,\qquad w_2=aba\,b^{p-1}.
\]
Both are positive words of length `p+2`, with `#a=2`, `#b=p`; both contain both letters; both are root-fixing (`p≡0 mod p`). Direct use of the section recurrence gives
\[
\psi(w_1)=(a,\ldots,a,bba)\quad(p-1\text{ copies of }a),
\]
\[
\psi(w_2)=(ab,a,\ldots,a,ba)\quad(p-2\text{ copies of }a).
\]
Their section root-permutation multisets are respectively
\[
\{0^{\,p-1},\,2\bmod p\},\qquad \{0^{\,p-2},\,1,\,1\}.
\]
They differ for every `p>=2` (for `p=2`: `{0,0}` versus `{1,1}`; for `p>=3`: `2 mod p` occurs in the first only). Since both words are root-fixing, `K_1(w)` is exactly the identity root permutation together with the multiset of section root permutations, so `K_1(w_1) != K_1(w_2)`. By D43-1, `w_1` and `w_2` are **nonconjugate in `G_p`**. ∎

### D43-3 (`p`-ary multiset lifting recurrence) — PROVED

Suppose a set `S` of `M` pairwise nonconjugate elements of `G_p` is represented by positive words of common length `L` and common `a`-count `A`, with `0<A<L`. Every such class has representatives starting with `a` and with `b`: cyclic rotation `uv -> vu = u^{-1}(uv)u` is conjugation and preserves counts.

For every unordered multiset of `p` classes from `S`:
1. choose a representative word starting with `a` for each occurrence and order them as `(s_0,\ldots,s_{p-1})`;
2. their `a`-counts are all `A`, so \(M_0:=\sum_i\#a(s_i)=pA\equiv0\pmod p\);
3. by D41-1, with \(q=A\), \(r=0\), \(i^*=p-1\), the tuple is valid: all `s_i` start with `a`, so in particular every `i!=p-1` is empty or starts with `a`;
4. let `w` be the unique parent positive word. Then `|w|=pL`, \(\#b(w)=pA\), \(\#a(w)=p(L-A)\), so `w` is root-fixing and still has positive counts of both letters. Its sections are exactly the selected children.

Distinct unordered multisets give nonconjugate parents: if a root-fixing element `w` is conjugated by `h`, D41 gives that the section multiset of `hwh^{-1}` consists of `G_p`-conjugates of the sections of `w`, in permuted coordinates. Hence the unordered multiset of section conjugacy classes is a conjugacy invariant. Therefore
\[
M_{k+1}\ge \binom{M_k+p-1}{p}.
\]
The parent classes again have common length `pL`, common `a`-count `p(L-A)`, and contain both letters, so the construction iterates. ∎

### D43-4 (exponential conjugacy growth for every p>=2) — PROVED

Start with `M_0=2` from D43-2, at `L_0=p+2`. Iterating D43-3 gives \(M_{k+1}\ge M_k^p/p!\) and lengths \(L_k=(p+2)p^k\). Put \(a_k=\log_2 M_k\), \(d_p=\log_2(p!)\), \(c_p=d_p/(p-1)\). Then \(a_{k+1}\ge p a_k-d_p\). Also `M_1>=binom(p+1,p)=p+1`, so
\[
a_1\ge\log_2(p+1)=c_p+\delta_p,\qquad
\delta_p:=\log_2(p+1)-\frac{\log_2(p!)}{p-1}>0
\]
(the positivity is \(p!<(p+1)^{p-1}\), immediate from AM-GM on `1,...,p`). For `k>=1`,
\[
a_k\ge c_p+p^{k-1}(a_1-c_p)\ge p^{k-1}\delta_p,
\qquad M_k\ge 2^{p^{k-1}\delta_p}.
\]
At `R_k=(p+2)p^k`, D43-1 implies these `M_k` elements lie in pairwise distinct `G_p`-conjugacy classes. For any `R>=R_1=p(p+2)`, choose `k>=1` with `R_k<=R<R_{k+1}=pR_k`; then `R_k>R/p` and
\[
p^{k-1}=\frac{R_k}{p(p+2)}>\frac{R}{p^2(p+2)}.
\]
Thus
\[
f_{G_p}(R)\ge f_{G_p}(R_k)\ge M_k
\ge 2^{\delta_p R/[p^2(p+2)]}
=\exp\!\Big(\frac{\log 2\,\delta_p}{p^2(p+2)}R\Big).\qquad\blacksquare
\]

## 2. Attempt 2: generalized Basilica and odd single-ray screening

### 2.1 Generalized `Bas_s(O_m^d)`

Definition (Petschick–Rajeev, arXiv:2103.05452): for the `m`-adic odometer `O_m` and its `d`-fold product `O_m^d`, the generalized group is
\[
\operatorname{Bas}_s(O_m^d)=\langle b_{i,j}=\beta_i^s(p_j):0\le i<s,\ 0\le j<d\rangle,
\]
with recursions
\[
b_{i,j}=(b_{i-1,j},1,\ldots,1)\ (i\ge1),\quad
b_{0,0}=\sigma(b_{s-1,d-1},1,\ldots,1),\quad
b_{0,j}=(b_{s-1,j-1},\ldots,b_{s-1,j-1})\ (j\ge1).
\]
Literature facts: exponential word growth, torsion-free, \(B^{ab}\cong\mathbb Z^{ds}\), weakly regular branch over the commutator.

- **Covered:** `d=1,s=2` is exactly `G_m` (after reversing coordinates and swapping generator names), hence **D43-4 covers all `m>=2`**. This also includes the original Basilica at `m=2`, recovering D42 by a simpler lifting proof.
- **Not covered:** `s>2` or `d>1`. Only `b_{0,0}` has nontrivial root permutation; `b_{1,j}` has a single-ray section; `b_{0,j}` (`j>=1`) has all `m` coordinates equal. A D41-style ordered-section validity criterion for the `ds`-letter alphabet is not available, and the all-coordinate generators synchronize coordinates, so the two-letter multiset lift D43-3 does not directly apply. No class-poor behavior is proved; no quotient/subgroup transfer to `G_m` was found. Status: **OPEN** (class growth and type-poorness both not decided here).

### 2.2 Odd single-ray `F_k`: exact positive-section criterion — PROVED

Let \(F_k=\langle a,b\rangle\) on the binary tree with \(a=(1,b)\sigma\), \(b=(1,a^k)\), `k>=1`. Positive sections satisfy
\[
w\mapsto (s_0,s_1):\quad \text{append }a:(s_0,s_1)\mapsto(s_1,s_0b),\quad
\text{append }b:(s_0,s_1)\mapsto(s_0,s_1a^k).
\]
Reversing the transducer gives the following exact criterion.

**D43-F (valid pairs).** Write \(\#_b\) for the number of `b` letters. A pair `(u,v)` is the ordered section pair of a positive word iff all maximal `a`-runs except possibly a leading `a`-run of one designated coordinate have lengths divisible by `k`, and one of:
- (A) \(\#_b(u)=\#_b(v)\), `u` is empty or starts with `b`, and the leading `a`-run of `v` is divisible by `k` (the leading run of `u` is zero);
- (B) \(\#_b(v)=\#_b(u)+1\), `v` starts with `b`, and the leading `a`-run of `u` is divisible by `k` (the leading run of `v` is zero).

(For `k=1` every run is divisible by `1`, recovering D40-1.) Proof: reverse-scan the active coordinate: pop a trailing `b` (emit input `a`, switch active coordinate) or pop `k` trailing `a`'s (emit `b`, stay active); `b`-events alternate, giving (A)/(B), and leftover leading `a`'s must be in multiples of `k`. ∎

**Why the naive lift stalls:** root-fixing parents require case (A) (`#a(parent)=#_b(u)+#_b(v)` even). Even if both children have all cyclic `a`-runs divisible by `k`, the parent need not. For `k=3`, take
\[
u=ba^6b,\qquad v=a^3ba^3b
\]
(length `8`, `#a=6`, `#b=2`, both cyclic `a`-runs divisible by `3`, `u` starts `b`): D43-F(A) produces the parent word `babbabaa`, whose `a`-runs have lengths `1,1,2`, not multiples of `3`. Thus the admissible language is not closed under lifting.

Status: `k=1` is Basilica (D42/D43); even `k` collapses to `C_2` (D41-5b); odd `k>=3` has neither an exponential class bound nor a class-poor proof. **OPEN.** No class-poor candidate was found.

## 3. Attempt 3: structural criterion for balanced single-ray lifting

### D43-5 (matched-cost section-lifting criterion) — PROVED

Let `G<=Aut(T_p)` have root-permutation image in `C_p` (abelian). Suppose there is a sequence of sets `S_k` of `M_k` pairwise nonconjugate elements, represented by positive words of lengths `L_k`, such that:

1. **Base:** `M_0>=2`.
2. **Balanced `p`-lift:** every unordered `p`-multiset of classes from `S_k` is realized as the first-level section multiset of a root-fixing element of `G` whose word length is `<=q L_k+O(1)`.
3. **Rotation/count closure:** cyclic rotations preserve the representing language (or every class has the needed coordinate-start representatives).

Then the root-fixing section-multiset argument gives \(M_{k+1}\ge\binom{M_k+p-1}{p}\ge M_k^p/p!\), hence, if \(q\ge p\),
\[
M_k=\exp(\Theta(p^k)),\qquad R_k=q^k L_0,
\]
and \(f_G(R)\succeq\exp(\Theta(R^{\log p/\log q}))\). In particular:

- **Matched cost `q=p`** gives exponential conjugacy growth.
- **Overhead `q>p`** gives only power exponent `log p/log q<1` — the same Fink-type bottleneck as D34/D39.
- If only a restricted family of multisets lifts, with growth `M_{k+1}\succeq M_k^d`, replace the branching exponent `p` by `d`; exponential still requires `d>=q`.

The criterion does not require the root-swapping cycle-product invariant `K_d` for parents: root-fixing parents are distinguished by child class multisets directly. `D43-1` is needed only if one wants a recursive invariant to certify base classes (as in D43-2) or if a lift constructs non-root-fixing parents. The D41-2 obstruction remains: at root-swapping nodes one must retain the full cycle product, not its abelianization; abelianizing collapses it to the total abelianization. A second obstruction, independent of cycle products, occurs when section-validity imposes a language constraint not closed under lifting (the `a`-run divisibility by `k` in D43-F).

Applications: `G_p=Bas_2(O_p)` satisfies the criterion with `p` replaced by tree arity `p`, base `M_0=2`, `L_0=p+2`, `q=p`, yielding D43-4. Odd `F_k` fails closure (D43-F example); generalized `Bas_s(O_m^d)` with `s>2` or `d>1` has synchronized multi-coordinate sections and no verified balanced lift.

## 4. Three attempts and outcomes

1. **p-Basilica invariant/lifting:** SUCCESS. Proved genuine orbit-cycle-product invariant D43-1, analytic two-class base D43-2, `p`-ary multiset lift D43-3, and exponential lower bound D43-4 for every `p>=2` (hence all `p>=3`). No finite computation used.
2. **Generalized `Bas_s(O_m^d)` and odd `F_k` screening:** PARTIAL. Covered `Bas_2(O_m)` entirely; proved exact `F_k` validity D43-F and a concrete closure failure; left `s>2`/`d>1` and odd `k>=3` OPEN; no class-poor candidate found.
3. **Structural criterion:** SUCCESS. D43-5 isolates balanced section lifting, matched cost `q=p`, multiset branching exponent, and the two obstructions (cycle-product collapse under abelianization; non-closed section-validity languages).

## 5. Adversarial audit

- D43-1's conjugacy invariance was checked directly from D41's section formula; the only subtlety is running through the shifted orbit and cyclic rotation, both accounted for. No abelianization assumption on `G_p` is used (`K_0=\rho`).
- D43-2 uses `K_1` only on root-fixing words, where it is simply the multiset of section root permutations; `w_1,w_2` have unequal multisets for all `p>=2`. The section formulas were verified symbolically and for `p=3,...,11` by the D41 recurrence.
- D43-3 uses only D41-1 `PROVED`; condition `r=0` is met because all `#a(s_i)` are equal `A`; the parent contains both letters because `0<A<L`; root-fixing because `#b(w)=pA`. Distinct multisets of child **conjugacy classes** give nonconjugate parents, so no unproved "K separates group elements" step remains.
- The rate in D43-4 is deliberately weak and not claimed optimal. The positivity inequality `p!<(p+1)^{p-1}` holds for all `p>=2`.
- Literature facts on `Bas_s(O_m^d)` (definitions, exponential word growth, abelianization, torsion-free, weak branch) are from Petschick–Rajeev and are used only in the screening section, not in D43-1..4.
- No class-poor claim is made for `F_k` or general `Bas_s(O_m^d)`; D43-F is an existence criterion, not a lower bound.

## 6. Exact open remainder

1. General `Bas_s(O_m^d)` with `s>2` or `d>1`: prove exponential conjugacy growth (a balanced lift or quotient/subgroup transfer) or find a genuine class-poor/type-poor counterexample.
2. Odd single-ray `F_k` (`k>=3` odd): prove whether conjugacy growth is exponential/subexponential; D43-F shows the simple positive-word lift is not closed, so a new idea (patterned sublanguage, commutator localization, or a conjugacy-invariant upper bound) is needed.
3. Type-poorness/cycle-type vocabulary for p-Basilica `p>=3` and generalized families is not addressed here; note p-Basilica is now disqualified by class growth regardless of type-poorness.

## Sources

- J. M. Petschick, K. Rajeev, *On the Basilica operation*, Groups Geom. Dyn. 17 (2023) 331–384, arXiv:2103.05452, https://ar5iv.labs.arxiv.org/html/2103.05452 (definitions of `Bas_s(G)`, `O_m^d`, `Bas_s(O_m^d)`, abelianization and word-growth statements).
