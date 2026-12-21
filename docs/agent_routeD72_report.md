# Route D72 report: all-prime proof of `H1`/`H2` and exact kernel-layer lengths for p-Basilica (2026-12-21)

Scope: single focused main-track Route D72 agent on universal gate **C-MH1′**, specifically the multi-support `H2` gap left by D67 for p-Basilica. Read `docs/route_recovery_plan_2026-12-20.md`, `docs/strategic_research_frame_2026-12-20.md`, `docs/cross_route_transfer_matrix.md`, `docs/proof_ledger.md` rows C31/C35/C38/D67, and reports D67, D53, D69, D70. Only this report was written; no shared doc, `main.tex`, or `ROUTE1.md` edited. Light single-threaded exact Python under `/tmp/d72` only (no GAP, no parallel processes, no web search; literature status taken from the tick brief/D67).

Labels: **PROVED** / **PROVED UNDER HYPOTHESIS** / **COMPUTATIONAL** / **COMPUTATIONAL CERTIFICATE** / **REFUTED** / **OPEN**.

---

## 0. Executive summary

1. **Exact D67 conventions/definitions audited (PROVED audit).** Yes/no answers to the prompt's audit: `K_n=St_G(n-1)/St_G(n)` is a quotient, so `G'∩K_n` must mean the image `K_n^{G'}=((G'∩St_G(n-1))St_G(n))/St_G(n)` (not a set-theoretic intersection; for `n≥2`, `G'` is not contained in `St_G(n)`). Root sections of a representative `w∈G'∩St_G(n-1)` lie in `St_G(n-2)`; changing `w` by `St_G(n)` changes them by `St_G(n-1)`, so the **root-section classes in `K_{n-1}`** are well-defined. The phrase "at least two nontrivial root sections" in D67 must be read as **at least two nonzero coordinates in `K_{n-1}=St_G(n-2)/St_G(n-1)`**, not as "nonidentity as elements of `G`". The exact H2 inequality is (D72-1)/(D72-2) below.
2. **`H1` and `H2` are PROVED for every prime `p` and every odd level `m≥3`.** A new exact root-cycle **Support Cost Lemma** (D72-2) plus mutual induction on **letter-count bounds** for `G'`-kernel layers (Lemma D72-3) proves:
   - every `w∈G'∩St_G(m-1)` with nonzero image in `K_m` and exactly one active root section has `|w|_G≥C_m`;
   - every such `w` with at least two active root sections has `|w|_G≥C_m`, and in the all-sections-in-`G'` branch (`β(u_i)=0` for all `i`) the stronger bound `|w|_G≥C_m+2`.
   This closes the multi-support gap left by D67 for all `p` (in particular `p=3,m=7`, all `p≥5,m=5`, and the binary `H_lift` target `m≥9` simultaneously). No counterexample exists.
3. **Exact all-`n` kernel-layer lengths follow (PROVED).** With D67-4 and the now-unconditional D67-5 induction:
   \[
   \mu_n=\min\{|w|_G: w\in G'\cap St_G(n-1),\ w\notin St_G(n)\}
   =C_n=2p^{\lfloor(n-1)/2\rfloor}+2\qquad(n\ge2),
   \]
   witnessed by explicit commutators `[b,a^{p^{k-1}}]` (`n=2k`) and `[a,b^{p^k}]` (`n=2k+1`), and
   \[
   \lambda_n=\min\{|w|_G: w\in St_G(n-1)\setminus St_G(n)\}
   =L_n=p^{\lfloor(n-1)/2\rfloor}\qquad(n\ge2).
   \]
   Thus the `lambda`/`H_lift` half of **C-MH1′ is CLOSED for p-Basilica all primes/all levels**.
4. **What remains of C-MH1′.** The **kernel-ball entropy saturation** of D67-6 is untouched and remains **OPEN**:
   `∃C>0: log_p |K_n∩B_{Cp^{n-1}}(G_n)|=r_n-o(p^{n-1})`, equivalently `q_n(Cp^{n-1})=p^{-o(p^{n-1})}` (and the stronger summable-deficit condition for constant-fraction H2). Exact minimal lengths do not count ball mass. C-MH2a independence (D67) is unchanged.
5. **Literature boundary unchanged.** As recorded in the brief/D67, the p-Basilica literature gives algebraic layer/contraction/CSP statements, and Lu–Quick / Petschick–Rajeev / Bernhardt–Niemeyer–Rober–Wollenhaupt give no kernel-ball/word-diameter theorem. The proof below is purely internal word combinatorics and needs no literature hypothesis beyond the p-Basilica presentation and layer facts already verified in D67.
6. **Small exact diagnostics (COMPUTATIONAL DIAGNOSTIC/CERTIFICATE).** For `p=5` the 24 free-reduced length-12 words in `G'∩K_4` are exactly cyclic rotations of `a^5xA^5y` (`x,y` the two `b`-signs); exhaustive length-12 computation gives minimum routing cost `50 b/B`-steps + `2` decorations = `52`; length-14 and length-16 K4 words give minimum lift cost `54`/`56`, and the minimum over words of the routing cost is `50` `b/B`-steps in both cases. Exact depth checks confirm witnesses `[a,b^{25}]∈K_5` (`p=5`, length 52), `[b,a^9]∈K_6`, `[a,b^{27}]∈K_7` (`p=3`, lengths 20 and 56). These are consistency checks, not premises of the proof.

---

## 1. Exact definitions, quotient levels, and audit of D67 wording

### 1.1 Convention (same as D67) — PROVED/VERIFIED

Use the paper convention
\[
a=(1,\ldots,1,b),\qquad b=(1,\ldots,1,a)\sigma,\qquad \sigma=(0\,1\cdots p-1),
\tag{D72-0}
\]
\[
\alpha(a)=1,\ \alpha(b)=0,\qquad \beta(a)=0,\ \beta(b)=1,
\tag{D72-1}
\]
with left action and right-multiplication section rules
\[
(ga)_x=g_xa_x,\quad (gb)_x=g_{\sigma(x)}b_x,
\]
giving the routing rules used in §2:
- `a^ε` appends `b^ε` to root-section coordinate `p-1`;
- `b^+` rotates sections left and appends `a` at coordinate `p-1`;
- `b^-` rotates sections right and appends `A` at coordinate `0`.
(Here `A=a^{-1}, B=b^{-1}`.)

**Convention warning (re-audited).** At `p=2` this swaps `a↔b` relative to C22/C31/C35/C38, where binary Basilica was written `a=(1,b)σ, b=(1,a)`. Word norms are unchanged by the swap. D67's `L_n,C_n,r_n` match C35/C38's `L_n,C_n,\beta_n` after the swap. The exponent coordinates also swap names relative to C31/C35: D67 `α` is the exponent of the paper's root-fixing `a`; at `p=2` C31/C35's kernel powers `w_{2k}=b^{2^{k-1}}`, `w_{2k+1}=a^{2^k}` become D67's `a^{p^{k-1}}` (even `n`) and `b^{p^k}` (odd `n`). No comparison below mixes conventions.

### 1.2 Layers `K_n` and `G'`-classes — PROVED audit

Let `St_G(n)=\ker(G→G_n)` and
\[
K_n:=St_G(n-1)/St_G(n)\quad(n\ge1),\qquad K_1=G/St_G(1).
\]
For `n≥2`, define the **`G'`-part of `K_n`**
\[
K_n^{G'}:=\frac{(G'\cap St_G(n-1))St_G(n)}{St_G(n)}\le K_n.
\tag{D72-2}
\]
This is the exact reading of D67's "`G'∩K_n`" when `K_n` is a quotient. Set
\[
\mu_n:=\min\{|w|_G:\ w\in G'\cap St_G(n-1),\ w\notin St_G(n)\}
\]
(the minimum of `|w|_G` over actual representatives; equivalently over nonzero classes of `K_n^{G'}`).

**Root sections and quotient level.** Let `w∈G'\cap St_G(n-1)` (`n≥3`) represent a nonzero class in `K_n^{G'}`. Its first-level sections are `u_0,\ldots,u_{p-1}∈St_G(n-2)` and satisfy (D67 (17))
\[
\alpha(u_0)=\cdots=\alpha(u_{p-1})=0,\qquad \sum_{i=0}^{p-1}\beta(u_i)=0.
\tag{D72-3}
\]
If `w` is replaced by `w s` with `s∈St_G(n)∩G'`, the sections change by elements of `St_G(n-1)`, hence the **classes**
\[
\bar u_i:=u_iSt_G(n-1)\in K_{n-1}=St_G(n-2)/St_G(n-1)
\]
are unchanged. Define the well-defined support number
\[
r(\bar w):=\#\{\,i\in\{0,\ldots,p-1\}:\bar u_i\ne 1\ \text{in }K_{n-1}\,\}.
\tag{D72-4}
\]
Note: `u_i∈St_G(n-1)\setminus\{1\}` may be nonidentity as an element of `G` while `\bar u_i=1` in `K_{n-1}`; such sections must **not** be counted in "nontrivial root sections" for H1/H2. Conversely, `r(\bar w)` is the only reading compatible with D67 §4.3's sentence "at least one `u_i` is a nonidentity element of `G'∩K_{n-1}`" and with the D67-5 induction.

### 1.3 Exact H1/H2 inequalities

For odd `m=2k+1≥3`, put `C_m=2p^k+2`.
- **(H1)_m:** for every `w∈G'\cap St_G(m-1)` with nonzero image in `K_m` and `r(\bar w)=1`, one has
  \[
  |w|_G\ge C_m.
  \tag{D72-5}
  \]
- **(H2)_m:** for every `w∈G'\cap St_G(m-1)` with nonzero image in `K_m` and `r(\bar w)\ge2`, one has
  \[
  |w|_G\ge C_m.
  \tag{D72-6}
  \]
  In the branch where every root section lies in `G'` (i.e. all `\beta(u_i)=0`), our proof gives the sharpened bound `|w|_G\ge C_m+2`.

These are the exact inequalities used in D67-5. Off-by-one check: sections of `K_m` live in `K_{m-1}`; `m` odd means `m-1=2k` is even, and the active sections are classes in `K_{2k}` represented by `u_i∈St_G(2k-1)\setminus St_G(2k)` with `u_i∈G'`.

---

## 2. Root-cycle Support Cost Lemma

Let a word be over `{a,A,b,B}`. Put
\[
N_a(w)=\#\{a,A\text{ letters in }w\},\qquad
N_b(w)=\#\{b,B\text{ letters in }w\}.
\tag{D72-7}
\]
For a nonempty word `u`, define
\[
M(u):=N_a(u)-\mathbf1_{\mathrm{last}(u)=A}-\mathbf1_{\mathrm{first}(u)=a}
       +\mathbf1_{\{(\mathrm{last}(u)=A)\oplus(\mathrm{first}(u)=a)\}},
\tag{D72-8}
\]
so that for `α(u)=0`:
\[
M(u)=
\begin{cases}
N_a(u)-2,&\text{if }u\text{ starts }a\text{ and ends }A,\\
N_a(u),&\text{otherwise.}
\end{cases}
\tag{D72-9}
\]

**Lemma D72-1 (root-cycle routing; PROVED).** Let `w` be any word with `β(w)=0` (exact exponent sum). Let `u` be the **free reduction** of one first-level raw section word of `w`, and assume `u≠∅` and `α(u)=0` (for example `w` represents an element of `G'`). Then
\[
N_b(w)\ \ge\ N_a(u)+(p-1)M(u).
\tag{D72-10}
\]
In particular `N_b(w)≥pN_a(u)` except in the special first-`a`/last-`A` case, where `N_b(w)≥pN_a(u)-2(p-1)`.

**Proof.** The `β`-walk of `w` is a closed walk on the cycle `C_p` (`b`=+1, `B`=-1); exact `β(w)=0` gives the same start/end vertex. Fix the section coordinate `j` whose raw section freely reduces to `u`. Label the edge associated to section `j` as `e={p-1,0}` (tail `p-1`, head `0`) so that:
- each `a/A` letter of the raw section is produced by a `b/B` step of `w` crossing `e` (`a` forward `p-1→0`, `A` backward `0→p-1`);
- each `b/B` letter of the raw section is produced by an `a/A` letter of `w`, which does not move the `β`-walk and must occur at head `0` (a "decoration");
- all other `b/B` steps of `w` move along the complement path `C_p\setminus e`, of length `p-1`.

Cancel removed subwords in the free reduction of the raw section. Between two consecutive surviving letters of `u`, the intervening raw section subword freely reduces to the identity, so its `a`-exponent (net number of crossings of `e`) is zero; the `β`-walk can nevertheless move along the complement path. Every surviving `a/A` letter of `u` requires at least one `b/B` crossing of `e`: at least `N_a(u)` steps total.

Now count forced complement moves between consecutive letters of `u`. After a letter of `u`, the walk is at head `0`, except after `A` when it is at tail `p-1`. Before the next letter it must be at tail if the next letter is `a`, and at head otherwise. Because `u` is freely reduced, `A` is never followed by `a`. Hence a complement traversal of length at least `p-1` is forced:
- after every `A` that is not the last letter: `\#A-\mathbf1_{\mathrm{last}=A}` moves;
- before every `a` that is not the first letter: `\#a-\mathbf1_{\mathrm{first}=a}` moves (the preceding letter cannot be `A`, since `Aa` is not reduced).

For the prefix before the first surviving letter and the suffix after the last, let `v` be the common start/end vertex of the `β`-walk. Removing `e` leaves a path of length `p-1`; the minimum of `dist_{\rm path}(v,\text{req(first)})+dist_{\rm path}(v,\text{end(last)})` over `v` is `0` if `req(first)=end(last)` and `p-1` otherwise. Now `req(first)=tail` iff `first=a`, and `end(last)=tail` iff `last=A`; the mismatch indicator is exactly the last term of (D72-8). Adding the forced moves gives `M(u)` complement traversals, each requiring at least `p-1` `b/B` steps of `w`. Using `α(u)=0` (`\#a=\#A`) simplifies (D72-8) to `M=N_a` except first-`a`/last-`A`, where it is `N_a-2`. ∎

**Corollary D72-2 (two-direction use).** Applying D72-1 to free reductions of sections:
1. every `b/B` letter in a raw section of `w` is produced by a unique `a/A` letter of `w` at that section's decoration vertex; hence for any collection `S` of root sections,
   \[
   N_a(w)\ge \sum_{j\in S} N_b(\mathrm{red}(u_j));
   \tag{D72-11}
   \]
2. `N_b(w)` is bounded below by (D72-10) for **any one** chosen section.

---

## 3. Letter-count bounds on `G'`-kernel layers

For a group element `z`, write "any word `w` representing `z`" to mean the bound holds for **every** word representative (so it is robust under group relations).

**Lemma D72-3 (layer letter-count bounds; PROVED).** For every prime `p`:
- **(E_r)** For `r≥1`: if `z∈St_G(2r-1)\setminus St_G(2r)` and `α(z)=0`, then every word `w` representing `z` satisfies
  \[
  N_a(w)\ge 2p^{\,r-1}.
  \tag{D72-12}
  \]
- **(D_r)** For `r≥2`: if `q∈St_G(2r-2)\setminus St_G(2r-1)` and `β(q)=0`, then every word `w` representing `q` satisfies
  \[
  N_b(w)\ge 2p^{\,r-1}.
  \tag{D72-13}
  \]

**Proof.** Use routing of any word representative; exponent sums `α,\beta` of raw sections equal those of the group sections. Recall `β(St_G(n))=p^{\lceil n/2\rceil}\mathbb Z`.

**Base `E_1`.** Let `z∈St_G(1)\setminus St_G(2)` with `α(z)=0`. Any word has `\#a=\#A`, so `N_a` is even. If `N_a=0`, the word uses only `b,B`; its element is `b^m` where `m=\#b-\#B=β(z)`. Since `z∈St_G(1)`, `p\mid m`. But `b^p∈St_G(2)` (its sections are `(a,\ldots,a)` and `a∈St_G(1)`), so `b^m∈St_G(2)`, contradiction. Hence `N_a(w)≥2=p^0·2`.

**Induction step.** Assume `E_{r-1}` for some `r≥2`.

*Proof of `D_r`.* Let `q∈St_G(2r-2)\setminus St_G(2r-1)` with `β(q)=0`, and let `w` be any word representing `q`. Since `q∈St_G(2r-2)⊂St_G(1)`, its root sections `r_j` satisfy `α(r_j)=t` for all `j` with `p\,t=β(q)=0`, so `t=0`; moreover `r_j∈St_G(2r-3)`, and some `r_j∉St_G(2r-2)` because `q∉St_G(2r-1)`. Let `v` be the free reduction of the raw `j`-th section word of `w`. Then `v` represents an element of `St_G(2r-3)\setminus St_G(2r-2)` with `α=0`, so by `E_{r-1}`
\[
N_a(v)\ge 2p^{\,r-2}.
\]
Apply Lemma D72-1 to `w` and `v`. In the non-special case, `N_b(w)≥pN_a(v)≥2p^{r-1}`. In the special case `v=a v'A`, the element of `v'` is `a`-conjugate to that of `v`, hence still lies in `St_G(2r-3)\setminus St_G(2r-2)` (level stabilizers are normal) and has `α=0`; applying `E_{r-1}` to `v'` gives `N_a(v')≥2p^{r-2}`, so `N_a(v)≥2p^{r-2}+2` and
\[
N_b(w)\ge p(2p^{r-2}+2)-2(p-1)=2p^{r-1}+2.
\]
Thus `D_r` holds.

*Proof of `E_r`.* Let `z∈St_G(2r-1)\setminus St_G(2r)` with `α(z)=0`, and let `w` be any word representing `z`. Its root sections `q_j` lie in `St_G(2r-2)`, satisfy `\sum_j\beta(q_j)=\alpha(z)=0`, and some `q_j∉St_G(2r-1)`. Each `a/A` letter of `w` contributes exactly one `b/B` letter to a raw section `q_j`, so
\[
N_a(w)=\sum_j N_b(\text{raw }q_j)\ge \sum_j |\beta(q_j)|.
\]
If some `\beta(q_j)\ne0`, then `\beta(q_j)` is a nonzero multiple of `β(St_G(2r-2))=p^{r-1}`; since the sum is zero, at least two terms are nonzero and `\sum_j|\beta(q_j)|\ge2p^{r-1}`. If all `\beta(q_j)=0`, apply `D_r` to the raw word `q_j` for one `j` with `q_j∉St_G(2r-1)`: `N_b(\text{raw }q_j)\ge2p^{r-1}`, hence `N_a(w)\ge2p^{r-1}`. ∎

**Corollary D72-4.** For `k≥1`:
\[
u\in G'\cap K_{2k}\ (u\ne1)\ \Longrightarrow\ N_a(v)\ge 2p^{k-1}
\quad\text{for every word }v\text{ representing }u;
\tag{D72-14}
\]
\[
v\in G'\cap K_{2k-1}\ (v\ne1,\ k\ge2)\ \Longrightarrow\ N_b(w)\ge 2p^{k-1}
\quad\text{for every word }w\text{ representing }v.
\tag{D72-15}
\]
(Use `α=0` for `E_k`, `β=0` for `D_k`.)

---

## 4. Proof of `H1`/`H2` and exact all-level `μ_n,λ_n`

**Theorem D72-5 (`H1`/`H2` all primes/all odd levels; PROVED).** Let `p` be prime, `m=2k+1≥3`, and `w∈G'\cap St_G(m-1)` represent a nonzero class in `K_m`. Put `r=r(\bar w)` as in (D72-4). Then:
1. if `r=1`, `|w|_G\ge C_m=2p^k+2`;
2. if `r\ge2`, `|w|_G\ge C_m`; moreover, if all root sections satisfy `β(u_i)=0` (equivalently all `u_i∈G'`), then
   \[
   |w|_G\ge C_m+2.
   \tag{D72-16}
   \]

**Proof.** Root sections `u_i∈St_G(2k-1)` satisfy (D72-3). If some `\beta(u_i)\ne0`, D67-4 applies at `n=m` (with `q_m=p^k`) and gives `|w|_G\ge C_m`; D67-4's proof already excludes equality through parity. This covers both support counts.

Assume now `β(u_i)=0` for all `i`; then (D72-3) gives `u_i∈G'`. Let `r` be the number of indices with `u_i∉St_G(2k)`, so `1≤r≤p`; each active `u_i` represents a nontrivial element of `G'\cap K_{2k}`. By Corollary D72-4 (E_k), for an active section whose raw word freely reduces to `v`,
\[
N_a(v)\ge 2p^{k-1}.
\]
Apply Lemma D72-1 to `v` as a section of `w` (valid since `w` represents an element of `G'`, so `β(w)=0` and `α(v)=0`):
\[
N_b(w)\ge N_a(v)+(p-1)M(v).
\]
In the non-special case `M(v)=N_a(v)` gives `N_b(w)≥pN_a(v)≥2p^k`; in the special first-`a`/last-`A` case, the middle `v'` is conjugate in the same kernel layer and `E_k` gives `N_a(v')\ge2p^{k-1}`, so `N_a(v)≥2p^{k-1}+2` and `N_b(w)≥p(2p^{k-1}+2)-2(p-1)=2p^k+2`, even stronger.

Every active section element `u_i∈G'` is nonidentity, so its free reduction `v` has `α(v)=β(v)=0` and `v\ne1`. A freely reduced nonempty word with `α=β=0` cannot have `N_b(v)\le1`: `N_b=0` would be a pure `a/A` word with exponent zero, hence empty; `N_b=1` would give `β(v)=\pm1\ne0`. Thus `N_b(v)\ge2`, and the raw section has at least `2` `b/B` letters. Different root sections receive disjoint raw `b/B` letters, sourced bijectively from `a/A` letters of `w` (Corollary D72-2(1)); hence
\[
N_a(w)\ge 2r.
\tag{D72-17}
\]
Combining,
\[
|w|_G=N_a(w)+N_b(w)\ge 2r+2p^k.
\tag{D72-18}
\]
For `r=1` this is `2p^k+2=C_m`; for `r≥2` it is `2p^k+4=C_m+2`. ∎

**Remark (sharpness/equality).** Equality in (D72-18) for `r=1` requires `N_a(w)=2`, `N_b(w)=2p^k`, and non-special section word (or special with slightly higher cost); the explicit commutators in Theorem D72-6 attain `C_m`. For `r≥2` equality is impossible; every multi-support lift in the all-`G'` branch is at least `C_m+2`.

**Theorem D72-6 (exact `μ_n`, `λ_n` all `n≥2`; PROVED).** For every prime `p` and every `n≥2`,
\[
\mu_n=C_n=2p^{\lfloor(n-1)/2\rfloor}+2,\qquad
\lambda_n=L_n=p^{\lfloor(n-1)/2\rfloor}.
\tag{D72-19}
\]

**Proof.**
*Lower bounds.* D67-4 handles the nonzero-`β` root-section branch at every `n≥3`; Theorem D72-5 supplies `H1` and `H2` at every odd `m≥3`; base `n=2` is `|[b,a]|=4=C_2` lower (no nonzero `G'` word of length `<4` has `α=β=0`). The D67-5 minimal-counterexample induction now runs unconditionally: at even `n`, use `C_{n-1}=C_n` and minimality of an active section; at odd `n`, use `H1`/`H2`. Hence `\mu_n≥C_n` for all `n≥2`. For any nonzero class in `K_n`, if its image in `G/G'` is nonzero or it lies in `G'`, D67-3 gives `|w|≥L_n` or `≥C_n>L_n` respectively; explicit power words give `\lambda_n≤L_n`, so `\lambda_n=L_n`.

*Upper bounds (explicit witnesses).* The depth identities
\[
b^{p^m}\in St_G(2m)\setminus St_G(2m+1),\qquad
a^{p^m}\in St_G(2m+1)\setminus St_G(2m+2)\qquad(m\ge0)
\]
(with `a^{p^0}=a`, `b^{p^0}=b`) follow by induction from `a=(1,\ldots,1,b)`, `b^p=(a,\ldots,a)`: `a^{p^m}=(1,\ldots,1,b^{p^m})` and `b^{p^{m+1}}=(a^{p^m},\ldots,a^{p^m})` up to coordinate position. Section routing then gives:
- for `n=2k`, `w=[b,a^{p^{k-1}}]` has length `2p^{k-1}+2=C_{2k}`, lies in `G'\cap K_{2k}` and has nonzero image in `K_{2k}`;
- for `n=2k+1`, `w=[a,b^{p^k}]` has length `2p^k+2=C_{2k+1}`, lies in `G'\cap K_{2k+1}`, with exactly one active root section (the `K_{2k}` commutator above; other raw sections reduce to `a^pA^p=1`).
Thus `\mu_n≤C_n`. Combined with D67-3, `\lambda_n=L_n`. ∎

**Consequences for D67/C35/C38.**
- D67-5 becomes unconditional: `\mu_n≥C_n`, `\lambda_n=L_n` all `n`.
- The previously open binary `H_lift` target (`m≥9`, `C_9=34`, etc.) is proved; C38's explicit lifts and contraction bounds are consistent but not needed for the lower bound.
- D67's comparison failure `2C_{n-1}<C_n` for `p≥3` is **bypassed**: although that proof step remains false, `H1` and `H2` are proved directly, so the multi-support gap it created is closed. The failure itself is not refuted as a numerical statement.
- For `p=3,m=5` this predicts the all-`G'` multi-support lower bound `≥22`; D67's MITM found none `<20` and all length-20 words one-coordinate, consistent. For `p=5,m=5`, `H1` gives `\mu_5=52` (attained by `[a,b^{25}]`) and `H2` gives `≥54` in the all-`G'` branch, resolving D67's sharp open target `C_5=52`.

---

## 5. Small exact computations (diagnostics; not used as proof)

All routines were single-threaded and exact under `/tmp/d72` (`sim.py` implements the raw-section routing (D72-0); `enum_k4_len.py`/`minlift.py` enumerate free-reduced words and compute shortest closed `β`-routing cost; depth checks use the recursive stabilizer criterion with no group reduction needed, since root permutation is `β mod p`).

1. **Length-12 K4 classification, `p=5` (COMPUTATIONAL CERTIFICATE at length 12).** Exhaustive over all `4·3^{11}` free-reduced words of length 12: exactly `24` represent nonzero classes in `G'\cap K_4`; all have `(N_a,N_b)=(10,2)` and are the cyclic rotations of `a^5xA^5y` with `{x,y}={b,B}` (two cyclic orbits). None exist with `N_a<10` at length 12.
2. **Length-14/16 K4 diagnostics, `p=5` (COMPUTATIONAL DIAGNOSTIC).** Exhaustive length-14 scan gives `300` words, all with `N_a≥10`, minimum over words of the routing cost `50` `b/B`-steps (`+2` decorations minimum gives `52` for length 12; length-14 minimum lift total `54`). Length-16 scan gives `1384` words (`1,071,000` balanced nodes checked in 12.5 s), all with `N_a≥10`, minimum routing cost `50` `b/B`-steps, minimum lift total `56`. A targeted scan (`search_k3_D2.py`, lengths 12–40) found no `G'\cap K_3` word with only two `b/B` letters and no `K_4` word with exactly one `a` and one `A` (`search_even_N2.py`, lengths 4–30), matching Lemma D72-3.
3. **Exact depth witness checks (COMPUTATIONAL CERTIFICATE for displayed words).** Verified with exact depth recursion:
   - `p=5`: `[b,a^5]` `St3\St4` (length 12, `K_4`); `[a,b^{25}]` `St4\St5` (length 52, `K_5`), root section `[b,a^5]`.
   - `p=3`: `[b,a^9]` `St5\St6` (length 20, `K_6`); `[a,b^{27}]` `St6\St7` (length 56, `K_7`).
   - Pure powers: `p=3`: `a^3∈St3\St4`, `a^9∈St5\St6`, `b^3∈St2\St3`, `b^9∈St4\St5`, matching the induction used for upper witnesses.
4. **Shortest path DP vs Lemma D72-1 (DIAGNOSTIC).** For all length-12 K4 words, the closed routing DP gives minimum `50` `b/B`-steps, exactly `p·N_a=5·10`; length-14/16 words with `N_a=10` likewise `50`; patterns with more decorations cost more, as D72-1 predicts.

No heavy sweep (no full p=5 G3/G4 BFS, no GAP, no parallel run) was performed. The proof of Theorem D72-5/6 is independent of these computations.

---

## 6. Cross-route transfer implications

1. **Route C C-MH1′.** The `λ`/`H_lift` component is closed for p-Basilica (`λ_n=L_n`, `μ_n=C_n`, `H1`/`H2` all primes). The remaining C-MH1′ target is exactly D67-6 kernel-ball entropy saturation; it must not be conflated with `μ_n` (D67's warning stands).
2. **Universal word-metric method (new reusable criterion).** Lemma D72-1 ("root-cycle support cost") generalizes to any self-similar/iterated-wreath group with a cyclic root permutation `σ` of order `p` and a section routing where `b±` crosses one edge of `C_p` and root letters decorate a vertex: for a closed `β`-walk, realizing a section word `u` of `α=0` forces `N_b(w)≥N_a(u)+(p-1)M(u)` with `M(u)` from (D72-8). This is the exact analogue for kernel-layer word metrics of the D69 burst-defect bound and D70 phase/tail cost cap: local transition accounting yields linear (not vague contraction) distortion. It transfers directly to:
   - p-Basilica-type towers with other `p` and generalized `Bas_s(O_m)`/wreath recursions whose root-action graph is a cycle (replace cycle `C_p` by root-action cycles; complement distance becomes the relevant metric);
   - Route B kernel girth/product-sum estimates (letter-count bounds on `G'`-layers constrain short kernel word relations);
   - Route C-MH2b tree-aligned product-cube budgets (same "opposite-letter count vs crossing cost" bookkeeping);
   - any finite-level word-identity screen where a root-cycle lower bound on active sections is needed.
3. **Audit rule for quotient root sections.** D67's phrase "nontrivial root sections" must always be interpreted in `K_{n-1}`, not in `G`; any future Route C/D lifting lemma based on root-section patterns should state counts of classes in `K_{n-1}` and note that `St_G(n-1)`-elements are invisible. This is a reusable audit rule analogous to D41's full-cycle-product rule.
4. **No quotient/CSP transfer warning.** The p-Basilica p-CSP/weak-CSP statements remain algebraic quotient facts and give no metric bounds; the present proof is a direct word-routing argument, not a quotient lower bound.
5. **C-MH2a independence unchanged.** D67's `K_4∩C_4^N` diagnostic (distinct order-64 subgroups, intersection 16) and the different target inequalities (mean lifted-word length upper bound vs kernel minimal lower bounds) still block any C-MH1′→C-MH2a implication. The new support-cost method is structural for cyclic root actions and may inform centralizer-lift budgets only heuristically; no formal implication is proved here.
6. **Route D / U2–U3.** The mutual-induction template `E_r`/`D_r` (letter-count bounds on two adjacent kernel layers using routing plus support cost) is a reusable pattern for any group with a cyclic-root section recursion and homomorphism layers; it is the kind of exact distortion lower bound D53/D69 identified as the missing input in branch-group matched-cost lifting, though here it is specialized to p-Basilica.

Proposed transfer-matrix update for later integration (not edited here):
"D72 proves D67 `H1`/`H2` for all primes and odd levels, with Support Cost Lemma `N_b(w)≥N_a(u)+(p-1)M(u)` and layer letter-count bounds `E_r/D_r`; hence `μ_n=C_n`, `λ_n=L_n` all `n≥2`, closing the λ/H_lift half of C-MH1′ for p-Basilica (including binary `H_lift`). Kernel-ball saturation D67-6 and C-MH2a remain OPEN/independent. Reusable root-cycle metric lower-bound template for cyclic-root wreath/kernel towers."

---

## 7. Exact open remainder and one next step

**Closed (PROVED here).**
- Exact `H1`/`H2` at all odd levels for all primes; D67-4 β-branch and D67-3 visible-abelianization bounds were already all-prime.
- Exact `μ_n=C_n` and `\lambda_n=L_n` for all `n≥2` and all primes, with explicit minimal witness commutators.

**Open (unchanged).**
1. **Kernel-ball entropy saturation (D67-6), the remaining C-MH1′ target.**
   \[
   \exists C>0:\quad
   \log_p|K_n\cap B_{Cp^{n-1}}(G_n)|=r_n-o(p^{n-1})
   \ \Longleftrightarrow\
   q_n(Cp^{n-1})=p^{-o(p^{n-1})},
   \tag{D72-20}
   \]
   and the stronger summable-deficit condition `\sum_n -\log_p q_n(Cp^{n-1})<\infty` for constant-fraction H2. No implication from `\mu_n=C_n` to (D72-20) is proved; a single shortest kernel element does not control ball mass.
2. **C-MH2a** centralizer-coset ball access (D67 §8; independent of `K_n`).
3. **C-MH2b** unaffected by this report.

**One next step.** Attack (D72-20) using the exact routing normal form behind Lemma D72-1: every `K_n`-class can be represented by a closed `β`-walk on `C_p` plus vertex decorations modulo `St_G(n)`; build a finite-state/transfer-matrix count of such `β`-walks with total length `≤Cp^{n-1}` whose section tuple lies in `St_G(n)` (using the recursive layer coordinates (D67 (18))). Concretely, start at fixed small `p=2,3` and `n≤6` with exact generating counts by `(N_a,N_b,M, section depth)` and compare against `r_n`; this determines whether the routing normal form has enough multiplicity to reach `p^{-o(p^{n-1})}` at radius `Cp^{n-1}`, or exposes a polynomial deficit that refutes saturation/forces a larger constant. Equivalently, prove or refute a uniform diameter bound `diam(G_n)≤Cp^n` via the routing normal form, which would imply (D72-20) by D67-6.

---

## 8. Adversarial audit

1. **Generator/section convention.** All routing identities use D67's `a=(1,\ldots,1,b)`, `b=(1,\ldots,1,a)\sigma`. At `p=2` this swaps names relative to C22/C31/C35/C38; `L_n,C_n` values and exact `λ_n=L_n` match after the swap. Explicit witnesses in C35/C38 notation correspond under the swap to `[a,b^{p^{k-1}}]`/`[b,a^{p^k}]`; no convention mixing occurs in formulas.
2. **Quotient level of "root sections".** The report explicitly defines `K_n^{G'}` and `r(\bar w)` via classes in `K_{n-1}`; this resolves the ambiguity in D67 §4.3 ("`w∈G'∩K_m`"). Section elements in `St_G(n-1)\setminus\{1\}` are not counted. Without this reading H1/H2 would not even be invariant under changing the representative in `St_G(n)`.
3. **Use of D67-4.** The nonzero-β branch is cited only at `n=m` with `q_m=p^k` and its parity argument; it was proved all-prime in D67 and independently rechecked: `β(St_G(2k-1))=p^k`, `\alpha(u_i)=0`, `\sum\beta=0` force two nonzero sections of absolute value `≥p^k`, and equality `|w|=2p^k` is excluded by parity/pure-section analysis. No circular use with H1/H2.
4. **Support Cost Lemma.** Valid for any word with `β(w)=0` and `α(u)=0`; free reduction of the raw section is essential (canceled subwords may cross the active edge but have net crossing zero and only add length). The special first-`a`/last-`A` case has `M=N_a-2`; in all uses where `N_a` is only bounded below, conjugation by `a` preserves the kernel layer and yields the extra `+2` for the special case, so no loss of lower bound. Prefix/suffix complement distances are minimized over the common start/end vertex; the resulting minimum is exactly the xor indicator. The lemma gives a **lower** bound on `N_b(w)`; it is not asserted as an equality for arbitrary `w`.
5. **Letter-count induction.** `E_r`/`D_r` are stated for every word representative of a group element in the indicated level, not only free-reduced/geodesic words, so they are invariant under group relations. Base `E_1` uses only `b^p∈St_G(2)` and that a pure `b/B` word equals `b^{\beta}`. The induction uses `\beta(St_G(n))=p^{\lceil n/2\rceil}` (D67 (8)); no unproved metric identifications.
6. **No hidden assumption from H1/H2 in Lemma D72-3.** Support Cost and `E_r/D_r` use only routing, `St` inclusion `b^p∈St_G(2)`, `St` normality, and D67-1/D67-2 identities; they do not use `H1`/`H2` or `μ_n` bounds. Hence the proof of `H1`/`H2` is non-circular.
7. **Finite-level data vs all-`n` proof.** D67's p=3 depth-5 MITM and p=5 depth-3 DFS remain finite-level certificates; the new results are all-`n` proofs. The p=5 length-12/14/16 enumerations and depth witness checks are diagnostics/certificates only and are not premises of any theorem. No p=5 depth-5 sweep was attempted (would be heavy); none is needed.
8. **C35/C38 conventions/binomial data.** No binomial-coefficient or square-counting assertion is used; ranks `r_n` are taken verbatim from D67-2 (already checked against C22/C35 at `p=2`). The C35/C38 binary values `β_2..β_{11}` and C38 explicit `W_k` are consistent with `\mu_n=C_n`; the new proof closes the open binary `H_lift` target rather than contradicting finite-level certificates.
9. **p-CSP/weak-CSP warning.** No p-CSP/CSP result is used for any metric bound. The proof is direct word combinatorics in the infinitely generated? (no—2-generated) group `G`, not a quotient argument; the failure of weak CSP is irrelevant here.
10. **C-MH1′ scope.** Closing `λ_n/H_lift` does not close C-MH1′: kernel-ball entropy saturation (D72-20) is a separate statement and remains open. Conversely, no claim is made that exact `\mu_n=C_n` implies entropy; the report separates them explicitly.
11. **No counterexample.** None of the attempted short multi-support constructions (e.g. 21+21 forward/backward walks with 2 decorations of length 44/46) lies in `K_5`/`K_4`; the structural reason is isolated in Lemma D72-1 and the `E_r/D_r` bounds. Hence the earlier D67 "no counterexample" status is upgraded to a proof, not a refutation.

---

## 9. Reproducibility note

Temporary single-threaded scripts (not in the repository; no shared docs touched): `/tmp/d72/sim.py` (exact raw-section routing + recursive `St` tests), `/tmp/d72/enum_k4_len12.py`, `/tmp/d72/enum_k4_len.py`, `/tmp/d72/minlift.py` (shortest closed routing DP), `/tmp/d72/search_k3_D2.py`, `/tmp/d72/search_even_N2.py`, `/tmp/d72/trace_min.py`. All computations were tiny/time-capped and single-threaded; no GAP or parallel processes were used.
