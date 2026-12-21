# Route D68 report: Bellaterra depth-Lipschitz GL3, all-`n` D54-B, and profinite rigid kernel (2026-12-21)

Scope: focused Route D/C task **D68** on the Bellaterra group, global depth-Lipschitz statement **(GL3)**, all-`n` **D54-B**, and consequent profinite rigid lifting for Bellaterra. Read `no_automata_survives_proof_plan.md`, `route_recovery_plan_2026-12-20.md`, `strategic_research_frame_2026-12-20.md`, `cross_route_transfer_matrix.md`, reports D32/D54/D66, and ledger rows D54/D66. No shared docs edited; only this report written. All finite computations were single-threaded and light. Labels: **PROVED**, **PROVED UNDER HYPOTHESIS**, **COMPUTATIONAL CERTIFICATE**, **REFUTED**, **OPEN**.

---

## 0. Headline

1. **GL3 is proved modulo an explicit Möbius coding of the Bellaterra tree action** (unrefereed 2026 preprints; all identities used here were independently rechecked symbolically and numerically). For every reduced word `w` in `{a,b,c}^*`,
   \[
     |\operatorname{depth}(\tau(w))-\operatorname{depth}(w)|\le 3,
   \]
   where `τ(a)=b, τ(b)=a, τ(c)=c`. No mathematical step remains open inside this model.
2. **D54-B follows for all `m≥4`:** `β(St_G(m))⊆St_G(m−3)`. In particular the constant `3` is attained (sharp): `abcabcbcbc` has `depth=5` and `depth(τ(w))=2`; the D66 H-generator example `cbacbcbabcbcbc` has depth `6→3`.
3. **Bellaterra L1 is settled:** `β` is continuous in the tree filtration, so by D54-4 `\hat R(0)=\hat R(1)=1` for Bellaterra.
4. **No counterexample** was found: exhaustive exact check of all 196,605 nonempty reduced words of length `≤16` gave max `|Δdepth|=3`; GAP checked the induced homomorphisms `G_{n+3}→G_n` for `n=5,6,7,8,9` (`G_8→G_5` through `G_{12}→G_9`), all true. These are corroboration only; the all-`n` proof is the 2-adic argument below.
5. **Does not close T/Gate D-E:** Bellaterra already exits Gate D-E via VF. L1 general, D62/M1 non-VF proper-`K_i`, residual (iv′), and T remain **OPEN**.

---

## 1. Conventions, depth, and the explicit Möbius model

### 1.1 Bellaterra action and depth

Use the D54/D66 convention
\[
  a=(c,c)\sigma,\qquad b=(a,b),\qquad c=(b,a),
\]
in `G=C_2*C_2*C_2=<a,b,c | a^2=b^2=c^2=1>`. Sections of a reduced word are computed by:
- append `a`: swap the two section words and append `c` to both;
- append `b`: append `a` to section 0 and `b` to section 1;
- append `c`: append `b` to section 0 and `a` to section 1;
then freely reduce. This reproduces D32/D54: `b↦(a,b)`, `c↦(b,a)`, `aba↦(cbc,cac)`, `aca↦(cac,cbc)`.

Define `depth(w)` as the least `n≥1` such that `w` moves a vertex of level `n` (empty word/identity has depth `∞`). Then `w∈St_G(m)` iff `depth(w)>m`.

### 1.2 Möbius coding — explicit input

The paper Bellaterra convention is
\[
  a'=(b',c'),\qquad b'=(c',b'),\qquad c'=(a',a')\sigma,
\]
which is the same rooted action after the relabeling
\[
  a=c',\qquad b=b',\qquad c=a'.
\tag{1}
\]
Under (1), our `τ` (`a↔b`, `c` fixed) becomes the paper-label automorphism
\[
  \tau': b'\leftrightarrow c',\qquad a'\ \text{fixed}.
\tag{2}
\]

Let `v=v_2` on `Q_2`, and let `ζ` be the root of `ζ^2+ζ+2=0` in `Z_2` with `ζ≡2 (mod 8)` (Hensel; discriminant `-7≡1 mod8`). The Möbius coding from [KV26] as verified in [Fer26, §3] assigns to `a',b',c'` matrices `M_a,M_b,M_c∈GL_2(Z_2)` (defined via the split quaternion matrices `ψ(i),ψ(j)`) such that:

- the tree boundary `∂T` is carried by an isometry `κ:∂T→Z_2` to Möbius action, and a binary word of length `n` corresponds to a residue class modulo `2^n`; consequently
  \[
    \text{level-}n\text{ vertices}\longleftrightarrow \mathbb Z/2^n,
  \]
  and for any `g∈G` represented by matrix `M_g`,
  \[
    \operatorname{depth}(g)=1+\min_{y\in\mathbb Z_2}v\bigl(M_g(y)-y\bigr).
  \tag{3}
  \]
  (The right side is the first congruence modulus `n` at which `M_g` fails to act trivially on all residues mod `2^n`.)
- Each `M_s` has entries in `Z_2`, lower-left entry in `4Z_2`, odd diagonal entries and unit determinant; products retain these properties. Write `I_4(Z_2)` for such matrices (with lower-left in `4Z_2`).
- `[Fer26, Lemma 3.2]` gives residues
  \[
    M_a\equiv\begin{pmatrix}3&4\\4&5\end{pmatrix},\quad
    M_b\equiv\begin{pmatrix}5&2\\0&3\end{pmatrix},\quad
    M_c\equiv\begin{pmatrix}7&1\\0&1\end{pmatrix}\pmod 8.
  \tag{4}
  \]

Only the explicit coding (3) and these integrality/congruence properties are used below; the closure theorem of [Fer26] is not needed.

### 1.3 Explicit conjugating matrix for `τ'`

Define
\[
  J=\begin{pmatrix}2&\zeta+1\\ 4\zeta&-2\end{pmatrix}\in M_2(\mathbb Z_2).
\tag{5}
\]
Direct exact algebra over `Q(α,ζ)` (and modulo powers of `2`) verifies
\[
  J M_{a'}+M_{a'}J=0,\qquad
  J M_{b'}+M_{c'}J=0,\qquad
  J M_{c'}+M_{b'}J=0.
\tag{6}
\]
Thus in `PGL_2(Q_2)`, conjugation by `J` fixes `M_{a'}` and swaps `M_{b'},M_{c'}`. Since `ζ^2+ζ+2=0`,
\[
  \det J=4,\qquad J^2=-4I.
\tag{7}
\]
In particular `J` is an involution in `PGL_2(Q_2)`, and projective signs in (6) disappear after multiplying words; for every reduced `w`,
\[
  M_{\tau'(w)}=J\,M_w\,J^{-1}\quad\text{in }PGL_2(Q_2).
\tag{8}
\]

Set `S={t∈Q_2 : v(t)=-1}`. Because `ζ≡2 (mod8)`, `v(2)=v(-2)=1`, `v(ζ+1)=0`, `v(4ζ)=3`, and:
- for `x∈Z_2`, the numerator `2x+ζ+1` is odd and the denominator `4ζ x−2` has valuation `1`, so `J(x)∈S`;
- for `s∈S`, writing `s=u/2` with `u∈Z_2^×`, the numerator `u+ζ+1` is even and the denominator `2(ζ u−1)` has valuation `1`, so `J(s)∈Z_2`.

Hence
\[
  J(\mathbb Z_2)=S=\tfrac12+\mathbb Z_2,\qquad J(S)=\mathbb Z_2.
\tag{9}
\]

---

## 2. Proof of GL3

### 2.1 Quadratic valuation lemma — **PROVED**

Let `P(x)=A x^2+B x+C∈Z_2[x]` with `A∈4Z_2` and `B∈2Z_2`. Define
\[
  m_0=\min_{x\in\mathbb Z_2}v(P(x)),\qquad
  m_1=\min_{x\in\mathbb Z_2}v\bigl(P(x+\tfrac12)\bigr).
\]
Then
\[
  |m_0-m_1|\le 3.
\tag{10}
\]

Proof. First, for any `F(x)=A x^2+B x+C∈Z_2[x]`, the finite-difference identity
\[
  F(x)=F(0)+x\bigl(F(1)-F(0)\bigr)+A x(x-1),
\]
together with the fact that `x(x−1)` is even for all `x∈Z_2`, gives the exact criterion
\[
  \min_{x\in\mathbb Z_2}v(F(x))
   =\min\{v(F(0)),\,v(F(1)),\,v(2A)\}.
\tag{11}
\]
(Necessity uses `F(2)-2F(1)+F(0)=2A`.)

Let `P_0=P(0)=C`, `P_1=P(1)=A+B+C`, `q=v(2A)`. Since `A∈4Z_2`, `q≥3`. By (11),
\[
  m_0=\min(v(P_0),v(P_1),q).
\]
Because `B/2∈Z_2`, the polynomial `x↦P(x+1/2)` has integral coefficients, and interpolation at `0,1` gives
\[
  P(\tfrac12)=\frac{P_0+P_1}{2}-\frac A4,\qquad
  P(\tfrac32)=\frac{-P_0+3P_1}{2}+\frac{3A}{4}.
\tag{12}
\]
If `v(P_0),v(P_1),q≥r`, then (12) gives `v(P(1/2)),v(P(3/2))≥min(r−1,r−3)=r−3` (since `v(A/4)=v(2A)−3=q−3≥r−3`). Hence `m_1≥r−3`; with `r=m_0`, `m_1≥m_0−3`.

Conversely, solving (12) gives
\[
  P_0=\frac{3P(\tfrac12)-P(\tfrac32)}{2}+\frac{3A}{4},\qquad
  P_1=\frac{P(\tfrac12)+P(\tfrac32)}{2}-\frac A4.
\tag{13}
\]
If `v(P(1/2)),v(P(3/2)),q≥r`, then (13) gives `v(P_0),v(P_1)≥r−3`, while `q≥r≥r−3`; hence `m_0≥r−3`. With `r=m_1`, `m_0≥m_1−3`. Combining gives (10). ∎

### 2.2 Displacement comparison under `J` — **PROVED**

Let `g∈G`, represented by `M_g=[[a,b],[c,d]]` with `c∈4Z_2`, `a,d` odd. For `x∈Z_2` or `x∈S`,
\[
  M_g(x)-x
  =\frac{-c x^2+(a-d)x+b}{cx+d}.
\tag{14}
\]
On both `Z_2` and `S`, `cx+d` is a unit (`d` odd, `cx∈2Z_2`), so (14) has the same valuation as
\[
  P_g(x)=-c x^2+(a-d)x+b,
\]
whose quadratic coefficient `-c` lies in `4Z_2`, and whose linear coefficient `a-d` is even. Therefore, by (10),
\[
  \left|\min_{x\in\mathbb Z_2}v(P_g(x))
        -\min_{t\in S}v(P_g(t))\right|\le 3.
\tag{15}
\]

Now put `f=J g J^{-1}` (equivalently `M_{\tau(w)}` by (8)). For `y∈Z_2`, let `t=J^{-1}(y)∈S`. Then
\[
  f(y)-y=J(g(t))-J(t).
\]
Because `g∈I_4(Z_2)` preserves `S` (`g(t)` has numerator of valuation `−1` and denominator a unit, hence `v(g(t))=−1`), and because for every `s∈S` the denominator `4ζ s−2` of `J` has valuation `1`, the Möbius difference formula
\[
  J(u)-J(v)=\det(J)\,\frac{u-v}{(4\zeta u-2)(4\zeta v-2)}
\]
yields
\[
  v\bigl(f(y)-y\bigr)
  =v(4)+v\bigl(g(t)-t\bigr)-1-1
  =v\bigl(g(t)-t\bigr).
\tag{16}
\]
As `y` runs over `Z_2`, `t` runs over `J(Z_2)=S` by (9). Hence
\[
  \min_{y\in\mathbb Z_2}v\bigl(M_{\tau(w)}(y)-y\bigr)
  =\min_{t\in S}v\bigl(M_w(t)-t\bigr).
\tag{17}
\]
Combining (3), (15), (17):
\[
  \bigl|\operatorname{depth}(\tau(w))-\operatorname{depth}(w)\bigr|\le 3.
\tag{18}
\]
This proves **GL3** for every nonidentity reduced word; the identity is trivial. ∎

**Status:** **PROVED UNDER HYPOTHESIS (explicit Möbius coding (3)–(6))**; equivalently unconditional once the explicitly stated matrix identities are accepted as checked. All subsequent steps are elementary.

---

## 3. All-`n` D54-B and Bellaterra profinite rigid kernel

For `m≥4`, let `w∈St_G(m)`, so `depth(w)>m`, i.e. `depth(w)≥m+1`. By (18),
\[
  \operatorname{depth}(\tau(w))\ge (m+1)-3=m-2>m-3,
\]
so `τ(w)∈St_G(m−3)`. Since `τ|_H=β` and `St_G(m)⊆H` for `m≥3` (D32 level-3 certificate), this is exactly
\[
  \beta\bigl(St_G(m)\bigr)\subseteq St_G(m-3)\qquad\text{for all }m\ge4.
\]
**D54-B is PROVED** (under the same Möbius-coding hypothesis).

Equivalently, for every `n≥1`,
\[
  \tau\bigl(St_G(n+3)\bigr)\subseteq St_G(n).
\tag{19}
\]
The constant `3` is sharp: `w=abcabcbcbc` has `depth(w)=5` and `depth(τ(w))=2` (so `St_G(4)` maps into `St_G(1)` but not `St_G(2)`); also the D66 length-8 H-generator word expands to `cbacbcbabcbcbc` (reduced `a,b,c` length 14), with depths `6→3`.

By D54-4, continuity of `β=π_0∘π_1^{-1}:H→H` in the tree filtration is equivalent to `\hat R(0)=1` (and continuity of `β^{-1}=β` to `\hat R(1)=1`). Since `St_G(n)⊆H` for `n≥3`, (19) gives
\[
  \beta\bigl(St_G(n+3)\bigr)\subseteq St_G(n)
  \qquad(n\ge1).
\]
At `n=1,2` this follows directly from (19); at `n=3,4,...` as stated. Thus `β` is continuous and `β^{-1}` is continuous. Therefore
\[
  \boxed{\ \hat R(0)=\hat R(1)=1\ \text{for Bellaterra}\ }
\]
(D54-4 and D54-B). This settles the Bellaterra instance of L1.

---

## 4. Can D54-B be proved weaker than GL3? Exact remaining condition

Because `St_G(m)⊆H` for `m≥3`, D54-B for all `m≥4` is precisely the one-sided inclusion (19) for all `n≥1`, i.e. the deep-word half of GL3. Since `τ^2=id`, applying (19) to `τ(w)` gives the opposite inequality; shallow cases (`depth≤3`) are finite/elementary (generator depths `1,2,2`). Thus D54-B all-`n` and GL3 are equivalent up to the shallow check. There is **no weaker residual condition** left to prove: our proof establishes both.

If one wanted to avoid the full Möbius model, the exact missing condition was `τ(St_G(n+3))⊆St_G(n)` for all `n`; it is now proved for all `n` by (18)–(19).

---

## 5. Computational corroboration

All computations below are exact, bounded, single-threaded.

1. **Reduced words of length `≤16` — COMPUTATIONAL CERTIFICATE.** Using the exact section recursion over `G=C_2*C_2*C_2` and the fixed-level predicate `w∈St(m)`, all `1+3(2^{16}-1)=196,606` reduced words (including the empty word) were evaluated for `w` and `τ(w)`. The maximum of `|depth(w)−depth(τ(w))|` is `3`. Examples:
   - loss 3: `abcabcbcbc`, depth `5→2`;
   - gain 3: `abacacbcac`, depth `3→6`;
   - D66 H-basis example `(3,2,1,3,2,3,1,3)` expands to reduced word `cbacbcbabcbcbc` of length 14, depth `6→3`.
   This extends D66’s length-`≤10` check (3,070 words) and finds no counterexample.

2. **Finite quotient homomorphisms — COMPUTATIONAL CERTIFICATE.** In GAP (permutation degree `2^n`), the assignment `a↦b, b↦a, c↦c` defines a homomorphism `G_{n+3}→G_n` for `n=5,6,7,8,9` (i.e. `G_8→G_5` through `G_{12}→G_9`); `GroupHomomorphismByImages` returned a homomorphism in every case. Together with D54’s `n=1..4` checks, this verifies (19) modulo `St(n)` for `n≤9`. These finite checks are not used in the all-`n` proof.

---

## 6. Cross-route implications

- **L1 / profinite rigid lifting.** This settles the concrete Bellaterra test: discrete `rist_G(v)=1` and finite-level `R_n(v)≠1` through `n=10` nevertheless yield trivial profinite inverse limit `\hat R(v)=1`. It gives a worked example where the profinite closure (`Γ′`/PGL-like 2-adic group) makes the section isomorphism continuous. It does **not** prove general L1 (no general profinite continuity theorem for arbitrary finite-state groups is obtained).
- **D62 / M1.** Bellaterra is the allowed `m=2` VF proper-`K_i` model (`K_i=H` index 2); this proof does not exclude or close non-VF proper-`K_i` cases. The D62-1 quotient extraction and the open M1 subcases are unchanged. It reinforces that finite-level nontrivial `R_n` cannot rule out `\hat R=1`.
- **Gate D-E residual / T.** Bellaterra exits Gate D-E via VF (D3); resolving Bellaterra L1 does not affect residual (iv′), the sharp binary obstruction A, or T. T remains **OPEN**.

---

## 7. Adversarial audit

1. **Source status.** The Möbius coding comes from 2026 unrefereed preprints ([Fer26], using explicit data of [KV26]); [Fer26] notes AI assistance in [KV26]. All identities actually used here — (3)–(6), integrality/congruence properties, and the sign conventions — were independently symbolically checked over `Q(α,ζ)` and numerically modulo powers of 2. The closure theorem of [Fer26] is not used. Under a strict peer-reviewed-only policy this is **PROVED UNDER UNREFEREED EXPLICIT MODEL HYPOTHESIS**; the remaining step is literature verification, not a mathematical gap.
2. **Convention check.** The map (1) between [Fer26]’s Bellaterra labels and the D54/D66 labels was checked to preserve all generator sections; under it, our `τ` is `b'↔c', a'` fixed as used in (2). The symmetries swapping `b↔c` in our convention are not the same automorphism as our `τ`.
3. **Depth check.** `depth(g)=1+\min_{y\in Z_2}v(M_g(y)-y)` follows because level-`n` vertices correspond to residues modulo `2^n`; a word fixes level `n` iff its Möbius map is congruent to identity modulo `2^n` on all residues. Identity/depth `∞` is handled trivially.
4. **No dependence on closure equality.** Even if `H=Γ` in [Fer26] were not used, the proof only needs the explicit tree-to-Möbius coding (3) and matrix relations (6). The matrices act on `Z_2` and preserve the relevant balls/sphere as checked.
5. **Quadratic lemma assumptions.** `A∈4Z_2` and `B∈2Z_2` hold for `P_g(x)=-c x^2+(a-d)x+b`: products of the generator matrices retain `c∈4Z_2` and odd diagonals `a,d`. The identity `J(Z_2)=S=1/2+Z_2` and the valuation computation for `J` denominators were checked directly from `ζ≡2 (mod8)`, `det J=4`.
6. **Computations.** Word evaluation used exact free reduction and the exact section recursion; no random sampling. GAP used only small permutation degrees `≤4096` and tiny groups relative to the relevant quotients; no heavy BFS was performed. Finite checks are labeled computational certificates only and are not promoted to all-`n` proofs.
7. **No overclaim beyond Bellaterra.** No claim is made that general L1, D62/M1, residual (iv′), or T is proved or refuted.

---

## 8. Status and next step

**Proved/reduced this tick.** GL3 and D54-B (modulo explicit Möbius coding); sharpness at 3; Bellaterra `\hat R(0)=\hat R(1)=1`; finite corroboration through `n=9` and words length `≤16`.

**Exact open remainder.** General L1/profinite rigid lifting beyond Bellaterra; D62/M1 proper-`K_i` non-VF/non-VS cases; Gate D-E residual (iv′); T.

**Next step.** Either (i) verify/formalize the explicit Möbius coding independently if peer-reviewed input is required, or (ii) use the 2-adic Möbius model as a template to identify other finite-state groups whose profinite closure is 2-adic analytic and test continuity/topological rigidity there; do not transfer the Bellaterra result to arbitrary proper-`K_i` groups.

---

## Sources used/verified

- A. Ferudun, *On Bartholdi's Conjecture on the Closures of the Aleshin and Bellaterra Groups*, 2026 (unrefereed preprint), DOI 10.5281/zenodo.23585820, https://zenodo.org/records/23585820 ; PDF https://eulersolve.org/papers/owr-1274-007/paper.pdf (explicit Möbius matrices, Lemmas 2.1–2.3, 3.1–3.2, Prop. 3.3, Theorem B).
- O. Kharlampovich and A. Vdovina, *The Bellaterra graphs are Ramanujan*, arXiv:2610.25324 (2026), https://arxiv.org/abs/2610.25324 (original Möbius data, unrefereed).
- D32, D54, D66 internal Route D reports and ledger rows D54-4, D54-B, D66 as cited above.
