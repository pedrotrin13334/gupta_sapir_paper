# Route D47 report: odd single-ray `F_k` is isomorphic to Basilica and has exponential conjugacy growth (2026-12-20)

Scope: target `F_k=<a,b>`, `a=(1,b)σ`, `b=(1,a^k)`, `k>=3` odd. Read only D46/D43/D42/D41/D37 reports and ledger rows D42/D43/D46. Light single-threaded Python/GAP checks only; no shared doc edited. Labels: **PROVED**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**.

## 0. Headline

1. **D47-3 (PROVED): `F_k ≅ B` for every odd `k>=1`, by the generator-preserving isomorphism `a_B↦a_F`, `b_B↦b_F`.** The proof is uniform in `k,n`, not inferred from finite tests. It proves natural isomorphisms between every binary level quotient `B_n → F_{k,n}` by a simultaneous induction using the extra finite-2-group odd-power automorphisms of `B_n` (D47-1, PROVED).
2. **D47-4 (PROVED, via D42-4):** because the isomorphism preserves the standard generators, it preserves word length. Hence `F_k` inherits D42's exponential conjugacy growth bound
   \[
   f_{F_k}(R)\ge 2^{R/8}\qquad(R\ge 8).
   \]
   Thus **all odd `F_k`, in particular odd `k>=3`, are DISQUALIFIED** as T-counterexamples. This also proves `F_k^{ab}≅Z^2` and settles the D46 open abelianization/word-growth questions. (Even `k` already collapses to `C2`, D41-5b.)
3. Route 1 succeeded; routes 2 and 3 were stopped early as instructed. No contradiction with D46-1: the positive-lifting obstruction is a statement about `F_k`'s own section transducer, whereas D42's balanced lifting is performed in Basilica and transported through the generator-preserving isomorphism.

## 1. Level quotients and a section lemma for Basilica

Let `B=B_∞=<a,b>` with `a=(1,b)σ`, `b=(1,a)`, and let `B_n` be its faithful quotient on the binary tree of height `n`. Put `F_{k,n}` for the analogous level-`n` quotient of `F_k`. Each `B_n` is a finite 2-group.

Let `P_n=ker(B_n→C_2)` be the root stabilizer (root action: `a↦1`, `b↦0`). By Reidemeister–Schreier on the free group `<a,b>`, the kernel of parity `#a mod 2` has free basis
\[
b,\qquad d=aba^{-1},\qquad e=a^2.
\]
Thus `P_n=<b,d,e>`. The section map
\[
\sigma:P_n\longrightarrow B_{n-1}\times B_{n-1}
\]
is injective (trivial root and trivial sections at height `n-1` imply trivial action at height `n`), with image
\[
H=\sigma(P_n)=\langle u=(1,a),\ v=(bab^{-1},1),\ w=(b,b)\rangle. \tag{1}
\]
Indeed the generator sections are `σ(b)=(1,a)`, `σ(d)=(bab^{-1},1)`, `σ(e)=(b,b)`. Consequently
\[
|B_n|=2\,|H|. \tag{2}
\]
Conjugation by `a` on `P_n` corresponds under `σ` to
\[
\gamma_a(x_0,x_1)=(b x_1 b^{-1},\,x_0). \tag{3}
\]
(This is immediate from `a=(1,b)σ`, or from `σ(aba^{-1})=(bab^{-1},1)`.)

## 2. D47-1: odd-power automorphisms of every `B_n` — PROVED

Fix odd `k=2m+1`. We prove simultaneously for all `n>=1`:

- `α_n∈Aut(B_n)` with `α_n(a)=a^k`, `α_n(b)=b`;
- `β_n∈Aut(B_n)` with `β_n(a)=a`, `β_n(b)=b^k`.

**Base `n=1`:** `B_1≅C_2`, `a` is the root swap and `b=1`; both maps are the identity.

**Step `n-1→n`.** Assume `α=α_{n-1}`, `β=β_{n-1}` exist. Put `T=Inn(b^{-m})∘β`, i.e. `T(y)=b^{-m}β(y)b^m`; this is an automorphism of `B_{n-1}`.

*Construction of `β_n`.* Since `α×α` maps the generators (1) of `H` to
\[
u=(1,a)\mapsto(1,a^k)=u^k,\qquad
v=(bab^{-1},1)\mapsto(b a^k b^{-1},1)=v^k,\qquad
w=(b,b)\mapsto(b,b)=w,
\]
it maps `H` into `H`. Being injective on the finite group `H`, its restriction is an automorphism `H`; define `h_β=σ^{-1}∘(α×α)∘σ∈Aut(P_n)`. We extend by setting `β_n(a)=a`. Compatibility holds:
- `a²=e=h_β(e)` since `(α×α)(b,b)=(b,b)`;
- for `σ(x)=(x0,x1)`, using (3) and `α(b)=b`,
  \[
  \sigma(a h_\beta(x)a^{-1})=(b\,\alpha(x_1)\,b^{-1},\,\alpha(x_0))
  =h_\beta(a x a^{-1}).
  \]
Thus `β_n` extends to an endomorphism of `B_n=<P_n,a>`, with `h_β(b)=b^k`. Its images `a,b^k` generate `B_n`: `B_n` is a 2-group, so `b` has 2-power order and `gcd(k,|b|)=1` gives `<b^k>=<b>`. Hence `β_n` is an automorphism.

*Construction of `α_n`.* Since `β` fixes `a`, `T` and `β` give an ambient automorphism `T×β` of `B_{n-1}²`. On the generators (1),
\[
(T\times\beta)(u)=u,\qquad
(T\times\beta)(v)=\big(b^{m+1}a b^{-(m+1)},1\big)
=w^m v w^{-m}\in H,\qquad
(T\times\beta)(w)=(b^k,b^k)=w^k\in H.
\]
Again the restriction to the finite group `H` is an automorphism, so `h_α=σ^{-1}∘(T×β)∘σ∈Aut(P_n)`. Extend by `α_n(a)=a^k`. First,
\[
(a^k)^2=a^{2k}=e^k,\qquad
h_\alpha(e)=\sigma^{-1}(T(b),\beta(b))=(b^k,b^k)=\sigma(e^k),
\]
so `α_n(a)^2=h_α(a²)`.

For compatibility, the sections of `a^k` are `(b^m,b^{m+1})σ` (from `a²=(b,b)`), so conjugation by `a^k` on `P_n` corresponds to
\[
\Gamma_k(x_0,x_1)=\big(b^{m+1}x_1b^{-(m+1)},\ b^m x_0 b^{-m}\big). \tag{4}
\]
For `σ(x)=(x0,x1)`, `σ(h_α(x))=(T(x0),β(x1))`, and using `T(x)=b^{-m}β(x)b^m`, `β(b)=b^k`, `k-m=m+1`, equation (4) gives
\[
\Gamma_k\big(T(x_0),\beta(x_1)\big)
 =\big(b^{m+1}\beta(x_1)b^{-(m+1)},\,\beta(x_0)\big)
 =\big(T(bx_1b^{-1}),\,\beta(x_0)\big)
 =h_\alpha\big(\sigma(a x a^{-1})\big).
\]
Hence `a^k h_α(x)a^{-k}=h_α(a x a^{-1})` for all `x∈P_n`. Therefore `α_n` extends to an endomorphism of `B_n`, with `h_α(b)=b` (as `(T×β)(1,a)=(1,a)`). Its images `a^k,b` generate `B_n` since `a` has 2-power order and `k` is odd. Thus `α_n` is an automorphism. ∎

## 3. D47-2: natural level isomorphisms `B_n≅F_{k,n}` — PROVED

For odd `k`, define on generators `φ_n(a_{B,n})=a_{F,n}`, `φ_n(b_{B,n})=b_{F,n}`. We prove by induction on `n` that `φ_n` is a well-defined isomorphism `B_n→F_{k,n}`.

Base `n=1`: both quotients are `C_2` generated by the root swap. Assume `φ_{n-1}` is an isomorphism.

**Well-definedness.** Let `w(a,b)` be a word that is identity in `B_n`. Its root parity is even, so in the free group it is a word `W(b,d,e)` in the Schreier basis `b,d=aba^{-1},e=a²`. Under the Basilica section homomorphism, `W` maps to a pair `(U,V)` of words in `a,b`, obtained by substituting
\[
b\mapsto(1,a),\quad d\mapsto(bab^{-1},1),\quad e\mapsto(b,b).
\]
Because `w=1` in `B_n`, the evaluations of both `U,V` are trivial in `B_{n-1}`.

Under `F_k`'s section homomorphism, the same Schreier generators have sections
\[
\sigma_F(b_F)=(1,a_F^k),\qquad
\sigma_F(a_F b_F a_F^{-1})=(b_F a_F^k b_F^{-1},1),\qquad
\sigma_F(a_F^2)=(b_F,b_F).
\]
These are precisely the words `(U,V)` with every `a` replaced by `a^k`. Let `τ` be the free substitution `a↦a^k`, `b↦b`. By D47-1, `α_{n-1}∈Aut(B_{n-1})` sends `a↦a^k,b↦b`, so evaluation of `τ(U),τ(V)` in `B_{n-1}` equals `α_{n-1}` applied to the evaluation of `U,V`, hence is `1`. By the induction hypothesis `φ_{n-1}`, the evaluations of `τ(U),τ(V)` in `F_{k,n-1}` are also `1`. Its root parity is even (`k` odd preserves parity). Hence the image word in `F_{k,n}` is trivial. Thus `φ_n` is a well-defined homomorphism.

**Surjectivity and order.** It is surjective because `a_{F,n},b_{F,n}` generate `F_{k,n}`. For orders, the root stabilizer of `F_{k,n}` has section image
\[
H^F=\langle (1,a^k),\ (b a^k b^{-1},1),\ (b,b)\rangle
   \subseteq F_{k,n-1}\times F_{k,n-1}.
\]
Applying `φ_{n-1}×φ_{n-1}` identifies `H^F` with
\[
H'_k=\langle (1,a^k),\ (b a^k b^{-1},1),\ (b,b)\rangle
   \subseteq B_{n-1}\times B_{n-1}.
\]
By D47-1, `α_{n-1}×α_{n-1}` sends the three generators (1) of `H` exactly to the three generators of `H'_k`; hence `|H'_k|=|H|`. Using (2) for both groups,
\[
|F_{k,n}|=2|H^F|=2|H'_k|=2|H|=|B_n|.
\]
A surjective map between finite groups of equal order is an isomorphism. ∎

## 4. D47-3/D47-4: infinite isomorphism and exponential conjugacy growth — PROVED

For any word `w` equal to the identity in the infinite Basilica group `B`, its image acts trivially in every finite quotient `B_n`. By D47-2, the same word acts trivially in every `F_{k,n}`; since the action on the infinite binary tree is faithful (intersection of the level stabilizers is trivial), it is the identity in `F_k`. Therefore the generator assignment `a↦a_F`, `b↦b_F` defines a homomorphism `Φ:B→F_k`; it is surjective because `a_F,b_F` generate `F_k`. If `x∈B` is nontrivial, then `x∉St_B(n)` for some `n`, and D47-2 gives `Φ(x)∉St_F(n)`, so `Φ(x)≠1`. Thus `Φ` is an isomorphism.

It maps the standard positive alphabet `{a,b}` letter-for-letter to `{a_F,b_F}`, so it preserves the word length of every positive word. Applying D42-1–D42-4 (or directly transporting the balanced `K_d` families), for all `R>=8`,
\[
f_{F_k}(R)\ge f_B(R)\ge 2^{R/8}=\exp\!\Big(\frac{\log 2}{8}R\Big).
\]
In particular `F_k` has exponential conjugacy growth and is disqualified for every odd `k>=1`. Also `F_k^{ab}≅B^{ab}≅Z^2`; the exponent sums `(#a,#b)` used diagnostically in D46-4 are now proved well-defined. ∎

## 5. Computational corroboration (COMPUTATIONAL)

Single-threaded GAP/Python checks, consistent with the proof:
- natural homomorphisms `B_n→F_{3,n}` and `B_n→F_{5,n}` sending standard generators are bijective at levels `n<=7`; for `k=1,3,5,7`, level-7 orders all equal `2^88`; for `k=1,3` level 8 both `2^174`;
- `a↦a^3,b↦b` and `a↦a,b↦b^3` extend to automorphisms of `B_n` for `n<=6` (also `k=5`);
- level-5 tree/permutation data from D46 (distinct subgroups in `Aut(T_5)`, conjugate in `Sym(32)`) are fully compatible: the isomorphism is abstract, not inclusion in the same level permutation group.

## 6. Attempts and outcomes

1. **Route 1 (isomorphism/generator transfer): SUCCESS.** Proved `B_n≅F_{k,n}` for every `n` and every odd `k` via the finite-2-group automorphisms D47-1, then passed to the infinite groups and transferred D42 exponential conjugacy growth.
2. **Route 2 (direct exponential conjugacy growth for `F_k`): NOT NEEDED.** Stopped early after route 1 proved the stronger isomorphism and exponential bound.
3. **Route 3 (obstruction/class-poor route): NOT NEEDED.** All odd `F_k` are disqualified; even `k` already collapses to `C2` (D41-5b).

## 7. Adversarial audit

- D47-1 uses only that `B_n` is a finite 2-group (so odd powers preserve generated cyclic subgroups) and exact wreath identities. The restrictions `H→H` are injective ambient restrictions into a finite set; hence surjective onto `H`. The extension conditions checked (`a'^2=h(a²)` and `a'h(x)a'^{-1}=h(axa^{-1})` on generators/all `x∈P_n`) are sufficient for a homomorphism on the index-2 extension `B_n=<P_n,a>`.
- D47-2 does not use D46's unproved abelianization labels: the section argument works in the free Schreier basis and uses D47-1 on `B_{n-1}`. Finite equal orders plus well-defined surjection give isomorphism. No assumption that the level embeddings in `Aut(T_n)` coincide is made.
- D47-3 uses faithfulness of both tree actions (intersection of level stabilizers is trivial), not residual finiteness in arbitrary groups. The isomorphism preserves the standard generators, so the word-length-dependent D42 bound transfers verbatim; no metric distortion factor is hidden.
- No contradiction with D46-1/D46-2: D46 excludes full *positive multiset lifting through `F_k`'s section transducer*. D42's lifting is defined through Basilica's section transducer; after applying `Φ` it certifies distinct `F_k`-conjugacy classes represented by the same positive words, without asserting that those words' `F_k`-sections form a lifting family. D46-4's observed equality of positive-word `K_d` counts/labels is consistent with (and now explained by) the isomorphism, although `K_d` defined from the two different section actions need not coincide.
- D46-3's observation that `a_F∉B_5` is not contradicted: `B_n→F_{k,n}` is an abstract isomorphism, not the identity inclusion of permutation subgroups.

## 8. Exact open remainder

- Odd single-ray `F_k`, `k>=3`, is **closed**: isomorphic to Basilica, exponential conjugacy growth `f_{F_k}(R)>=2^{R/8}` for `R>=8`, `F_k^{ab}≅Z^2`.
- Unchanged from D46 and outside this target: generalized `Bas_s(O_m^d)` with `s>2` or `d>1`; the four remaining ternary `(81,2187)` cases; and unrelated Route D/GS3 items.
