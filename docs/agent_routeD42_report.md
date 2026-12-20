# Route D42 report: repaired cycle-product section invariant and exponential conjugacy growth of Basilica B (2026-12-19)

Scope: single focused agent on Basilica `B=<a,b>`, `a=(1,b)σ`, `b=(1,a)`. Read D41/D40/D39/D37 reports and D39/D40/D41/D-C ledger rows. No shared doc edited. Labels: **PROVED**, **COMPUTATIONAL CERTIFICATE**, **COMPUTATIONAL**, **REFUTED / OBSTRUCTION**.

## 0. Headline

**D42-4 (PROVED, with the exact finite base certificate D42-3):** Basilica has exponential conjugacy growth,
\[
 f_B(R)\ \ge\ 2^{R/8}=\exp\!\Big(\frac{\log 2}{8}R\Big)\qquad (R\ge 8).
\]
This repairs D40's invalid conjugacy argument by replacing the abelianized section tree with a genuine cycle-product section invariant (D42-1), and uses balanced positive section lifting (additive cost, no localization factor). Thus **Basilica B is disqualified as a counterexample to T**: D41's reopening is closed in the positive direction. D40's original conclusion was correct, but D40-8's proof via the abelianized tree remains withdrawn; D41-2 remains true and is respected by the new invariant.

## 1. D42-1: genuine cycle-product section invariant — PROVED

Let `v:B→B^{ab}=Z²` be abelianization (`a↦(1,0)`, `b↦(0,1)` in token counts; positive word `w` has `v(w)=(#a,#b)`). For `g∈B` write `ρ_g∈{id,σ}` for root permutation and `g_0,g_1` for its first-level sections. Define nested tuples `K_d(g)` (`d≥0`) by
\[
 K_0(g)=v(g),\qquad
 K_d(g)=
 \begin{cases}
 (v(g),\,\mathrm F,\, \operatorname{sort}\{K_{d-1}(g_0),K_{d-1}(g_1)\}),&\rho_g=\mathrm{id},\\[1mm]
 (v(g),\,\mathrm S,\,K_{d-1}(g_0g_1)),&\rho_g=\sigma.
 \end{cases}
\]
`sort` makes the two-element multiset canonical.

**Proof of B-conjugacy invariance.** `v(g)` is a class function. For `k=hgh^{-1}`, D41-1 gives
`k_{ρ_h(y)}=h_{ρ_g(y)}g_yh_y^{-1}`.
If `ρ_g=id`, then `k_{ρ_h(y)}=h_yg_yh_y^{-1}`; the two sections of `k` are conjugates of the two sections of `g`, in permuted coordinates, so the unordered multiset of `K_{d-1}` values is unchanged by induction. If `ρ_g=σ`, then:
- for `ρ_h=id`, `k_0k_1=h_1(g_0g_1)h_1^{-1}`;
- for `ρ_h=σ`, `k_0k_1=h_0(g_1g_0)h_0^{-1}`, and `g_1g_0` is conjugate to `g_0g_1` (`g_1g_0=g_0^{-1}(g_0g_1)g_0`).
Hence `K_{d-1}(k_0k_1)=K_{d-1}(g_0g_1)`. ∎

Thus distinct `K_d` values imply distinct `B`-conjugacy classes. This replaces D41's abelianized-leaf tree (which failed for root-swapping elements); at a root-swapping node the **full product element** `g_0g_1` is retained recursively, not only its abelianization.

## 2. D42-2: balanced dyadic lifting recurrence — PROVED

Use the positive-word section map `φ(w)=(s_0,s_1)` with D40 conventions: append `b`: `(s_0,s_1)↦(s_0,s_1a)`; append `a`: `(s_0,s_1)↦(s_1,s_0b)`.

Recall from D40 (PROVED):
- **D40-1:** a pair `(u,v)` of positive words is `φ(w)` for a unique positive word `w` iff either (A) `#b(u)=#b(v)` and (`u` empty or starts `b`), or (B) `#b(v)=#b(u)+1` and `v` starts `b`.
- **D40-2:** in case (A), `first(w)=opp(first(v))`.

Call a positive word **balanced** if its length is `2p` and `#b=p` (`#a=p`). Let `C_d(2p)` be the number of distinct `K_d` values realized by balanced words of length `2p`. Every balanced word contains both letters, and any cyclic rotation of it is conjugate in `B` (`x^{-1}(xy)x=yx`), hence has the same `K_d` value. Therefore every such `K_d` value has a representative starting with `a` and one starting with `b`.

**Lemma.** Let `L` be even and suppose a set `S` of `M` distinct `K_d` values is realized by balanced words of length `L`, each with both start-letter representatives. Then there are at least `M(M+1)/2` distinct `K_{d+1}` values realized by balanced words of length `2L`, each also having both start-letter representatives.

**Proof.** For each unordered pair (multiset) `{x,y}` of elements of `S`, choose a representative `u_x` of `x` starting with `b` and a representative `v_y` of `y` starting with `a`. Both have length `L` and `#b=L/2`, and `u_x` starts with `b`; hence D40-1 case (A) gives a positive word `w=w_{x,y}` with `φ(w_{x,y})=(u_x,v_y)`. Its length is `2L`, and by D40-2 its counts are
\[
\#a(w)=(\#b(u_x)+\#b(v_y))=L,\qquad \#b(w)=2L-L=L,
\]
so `w` is balanced (and `L` is even, hence `#a(w)=L` is even, so `w` is root-fixing). Its invariant is
\[
 K_{d+1}(w)=\big(v(w),\mathrm F,\{K_d(u_x),K_d(v_y)\}\big)
          =\big(v(w),\mathrm F,\{x,y\}\big),
\]
which depends only on the unordered pair `{x,y}`; distinct pairs give distinct `K_{d+1}` values. The construction has `v_y` starting `a`, so by D40-2 `w` starts `b`. Since `w` is balanced it contains an `a`, and rotating to an `a` gives a start-`a` representative with the same `K_{d+1}`. ∎

Iterating the lemma with `L=8·2^k` gives `M_0=8` and `M_{k+1}≥M_k(M_k+1)/2`.

## 3. D42-3: base certificate at length 8 — COMPUTATIONAL CERTIFICATE

Exact enumeration of the `binom(8,4)=70` balanced positive words of length 8 gives exactly **8** distinct `K_6` values. Representatives starting with `b`:
`bbbbaaaa, bbbabaaa, bbbaabaa, bbabbaaa, bbababaa, bbabaaba, bbaabbaa, babababa`.
Their `K_6` class sizes among the 70 words are `8,16,8,8,16,8,4,2` (sum 70); each class contains start-`a` and start-`b` representatives (also guaranteed by cyclic rotation). Definition used:
```python
phi(w) = scan w: b -> (s0, s1+'a'); a -> (s1, s0+'b')
K(w,0) = (w.count('a'), w.count('b'))
K(w,d): if #a(w) even: (v(w),'F',sorted((K(s0,d-1),K(s1,d-1))))
        else:            (v(w),'S',K(s0+s1,d-1))
```
This is a deterministic exact-integer check (no search/heuristic). `K_6` and `K_7` give the same 8 classes on length 8. As a one-step corroboration, pairing the 8 classes at length 8 yields 64 ordered pairs; all lift via D40-1 and produce exactly `8·9/2=36` distinct `K_7` values at balanced length 16 (exhaustive check, 12870 balanced words give 137 distinct `K_8` values overall).

## 4. D42-4: exponential conjugacy growth — PROVED

Let `M_0=8` and `M_{k+1}≥M_k(M_k+1)/2≥M_k²/2`. With `a_k=log_2 M_k`, `a_{k+1}≥2a_k-1`; since `a_0=3`, induction gives
\[
 M_k\ \ge\ 2^{\,1+2^{k+1}}.
\]
At `R_k=8·2^k`, D42-2 and D42-3 produce `M_k` distinct `K_{6+k}` values, hence `M_k` pairwise non-`B`-conjugate positive words of length `R_k`. Thus
\[
 f_B(R_k)\ge M_k\ge 2^{\,1+R_k/4}.
\]
For `R≥8`, choose `k` with `R_k≤R<2R_k`; then `R_k>R/2` and `f_B(R)≥f_B(R_k)>2^{R/8}`. ∎

Explicit constant: `c0=(log 2)/8≈0.08664`.

## 5. Attempts and outcomes

1. **Attempt 1 (genuine wreath/cycle-product invariant and injective subfamily): SUCCESS.** Constructed `K_d` (D42-1); exact class counts for all positive words (`R=1..16`) grew exponentially-looking (`2,3,4,6,8,11,18,21,38,39,80,75,168,155,370,319`). Isolated the balanced section-closure mechanism and proved additive-cost dyadic recurrence (D42-2), giving the theorem above.
2. **Attempt 2 (finite quotients / exact positive conjugacy): NO asymptotic gain, but corroborating collapse diagnostics.** Rebuilt level-4 quotient `B_4` (order 4096, 64 conjugacy classes). Positive-word images hit all 64 classes by `R=16`, so quotient-class bounds saturate and are far weaker than `K_d`. Cycle types at levels up to 8 and `B_4` classes did not separate several non-rotation `P^2` pairs (`P(w)=s_0s_1` for root-swapping `w`), while `K_d` did separate exponential families. Also observed computationally that `P` is a bijection on odd-`#a` positive words of length `R≤10` onto opposite parity words; not needed for the proof.
3. **Attempt 3 (matched-cost / weighted norm / cheap subgroup search): simple routes obstructed, bypassed by Attempt 1.** D39's `B'` localization table cannot be made non-expanding by positive generator weights: `(1,c)=D` forces `w_d≤w_c`, while `(d,1)=EcEC` would require `2w_e+2w_c≤w_d`, impossible. Free-section search to length 11 found cheap exact localizations of `a, baB` (`Aba, b, abA, aabAA`); the generated subgroups `K=<a,baB>` and `H=<b,Aba,aabAA,abA>` both have order 1024 in `B_4`, are not conjugate, and their cheap localizations do not close inside one subgroup. Thus no cheap self-similar `B'`-style norm was found. Attempt 1 avoids this bottleneck because positive section lifting is exact at zero overhead (`|φ^{-1}(u,v)|=|u|+|v|`).

## 6. Adversarial audit

- `K_d` invariance was proved directly using D41-1; it does **not** assert invariance of the abelianized leaf tree (refuted in D41-2). `ab~ba` now has equal `K_d` for all `d`.
- D40-1/D40-2 are prior PROVED facts; the parent construction respects case (A) (`#b(u)=#b(v)`, `u` starts `b`), and `v` starting `a` makes the parent start `b` (needed only for the next start-b representative, supplied by construction).
- Counts in D42-2: parent is balanced `(L,L)` and root-fixing since `L` is even (`L=8·2^k`); `K_{d+1}` contains the unordered pair of child `K_d` values and fixed `v(w)`, so distinct multisets give distinct invariants.
- Depth bookkeeping: base uses `K_6`; after `k` dyadic lifts the invariant is `K_{6+k}`, still a finite-depth B-conjugacy invariant. Distinct values at that finite depth imply non-conjugacy in `B`.
- D42-3 is an exact finite base certificate; if one prefers no computation, the analytic proof is conditional only on the explicit check that the eight listed balanced words have distinct `K_6` values.
- No overclaim: the rate `1/8` is weak and not claimed optimal.

## 7. Exact open remainder

1. Sharpen the exponential rate (our proof gives only `c0=log2/8`; section-tree counts and recurrence data suggest a larger rate).
2. Determine whether Basilica conjugacy growth has an exact exponential rate / growth series, or stronger upper/lower asymptotics.
3. Update shared ledger/docs (not edited here): close the D41 open item; record D42-1..4; D40-8 remains withdrawn as written but its conclusion is re-proved by a different invariant.
4. No Basilica obstruction to T remains. Separate p-Basilica/other candidate questions are outside this target.
