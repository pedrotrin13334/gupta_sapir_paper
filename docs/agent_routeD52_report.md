# Route D52 report: quotient obstruction for `Bas_2(O_2^2)` via weak regular branching (2026-12-20)

Scope: focused follow-up to D44/D48-D51 on `G=Bas_2(O_2^2)` and `Bas_s(O_m^d)`, `d>1`. No shared doc edited. Labels: **PROVED (literature-based)**, **COMPUTATIONAL**, **OPEN**.

## 0. Headline

1. **D52-1 (PROVED, literature-based): `G=Bas_2(O_2^2)` is just non-(virtually nilpotent).** Every proper quotient of `G` is virtually nilpotent. Consequently **no epimorphism from `G` onto the Basilica group `Bas_2(O_2)`** (or onto any group with exponential conjugacy growth) exists. This closes Route 1's quotient transfer sharply.
2. **D52-2 (COMPUTATIONAL): finite subgroup/self-similarity screens.** No exact self-similar Basilica pair `A=(1,B)σ, B=(1,A)` exists in `G_n` for `n=2,3,4`; no section-preserving hom `G→Bas_2(O_2)_n` lifts to level 3; `G_4'` is not isomorphic to `B_4'`, and `G_5'` has abelianization `C_2^{10}` (needs at least 10 generators, versus 6 at level 4).
3. **Route 2 (new lower bound) and Route 3 (class-poor) remain OPEN.** No rigorous exponential conjugacy lower bound or subexponential upper bound is proved.

## 1. D52-1: no non-virtually-nilpotent quotients — PROVED (literature-based)

Use two published facts.

- **Petschick–Rajeev, *On the Basilica operation* (arXiv:2103.05452), Lemma 7.3(i).** For `B=Bas_s(O_m^d)` with `s=2` (all `m,d`), letting `ψ:St_B(1)→B^m` be the first-level section map,
  \[
  B''=\psi^{-1}\bigl(\gamma_3(B)^m\bigr). \tag{1}
  \]
  In particular this applies to `G=Bas_2(O_2^2)` with `m=2`, so
  `G''=ψ^{-1}(γ_3(G)×γ_3(G))`.

Since `ψ` is injective and `ψ(G'')=ψ(St_G(1))∩(γ_3(G)×γ_3(G))`, it induces an embedding
\[
\operatorname{St}_G(1)/G'' \hookrightarrow
(G/\gamma_3(G))\times(G/\gamma_3(G)).
\]
The quotient `G/γ_3(G)` is nilpotent of class at most 2, so `St_G(1)/G''` is nilpotent. As `[G:St_G(1)]=2`, this proves `G/G''` is virtually nilpotent.

- **Francoeur, *On maximal subgroups of infinite index in branch and weakly branch groups* (arXiv:2004.01696), Theorem 4.10.** A self-similar weakly branch group regular weakly branch over a normal `K` has every proper quotient virtually `P` iff `G/K'` is virtually `P`, for any `P` closed under finite direct products, quotients, and subgroups. Take `K=G'` (so `K'=G''`) and `P=nilpotent`. Petschick–Rajeev Theorem 1.6(vi) gives weakly regular branching over `G'`, equivalent to Francoeur's regular weakly branch condition here. Since `G/G''` is virtually nilpotent, every proper quotient of `G` is virtually nilpotent. (Terminology check: `G'×G'≤ψ(St_{G'}(1))` says every `(x,1)`/`(1,x)` with `x∈G'` is a section of an element of `St_{G'}(1)` supported at one first-level subtree, which is exactly `G'≤φ_v(Rist_{G'}(v))` for the two vertices `v`.)

**Consequence (no quotient to Basilica).** Suppose `φ:G→B` is a surjection onto the Basilica group `B=Bas_2(O_2)`. If `ker φ=1`, then `G≅B`, contradicting `G^ab≅Z^4` and `B^ab≅Z^2`. If `ker φ≠1`, then `B` is virtually nilpotent, contradicting the exponential word growth of `B`. Hence no such epimorphism exists. More generally, any quotient of `G` with a nontrivial kernel is virtually nilpotent, hence finitely generated polynomial word growth and polynomial conjugacy growth; thus no quotient of `G` can witnesses exponential conjugacy growth. ∎

## 2. D52-2: finite-level subgroup/self-similarity screens — COMPUTATIONAL

All exact, single-threaded scripts under `/tmp`; not used as infinite obstructions.

1. **Self-similar Basilica pair inside `G_n`.** Enumerated all of `G_2` (8), `G_3` (64), `G_4` (4096) and searched for `A,B∈G_n` satisfying `A=(1,B)σ` or `(B,1)σ` and `B=(1,A)` or `(A,1)` modulo level `n-1`: **0 solutions** for `n=2,3,4`. (An abstract embedding of `Basilica` into `G` is not excluded.)
2. **Section-preserving hom `G→Basilica_n`.** Starting from the unique level-1 assignment, the section-preserving lifting equations have 1 solution at level 2 generating `B_2`, and **0 solutions at level 3**. Thus no tree-section-preserving homomorphism onto `B_3` exists.
3. **Finite quotients/derived subgroups.** `G_4` has 36 epimorphisms onto `B_2` and none onto `B_3` (rechecking D49). `|G_4'|=|B_4'|=256` but they are not isomorphic: `G_4'^{ab}≅C_2^6`, while `B_4'^{ab}≅C_2^2×C_4`; in particular no surjection `G_4'→B_4'`.
4. **Growing derived generator rank.** `G_n'` abelianizations/minimal generator counts: `n=2: C_2` (1); `n=3: C_2^3` (3); `n=4: C_2^6` (6); `n=5: C_2^{10}` (10). Hence the abstract `G'` requires at least 10 generators (any quotient needs no more generators). The triangular pattern is noted as diagnostic only; unbounded rank as `n→∞` is not proved here.

## 3. Attempts and outcomes

1. **Route 1 (quotient/subgroup/direct-product):** PARTIAL/SUCCESS on quotients. D52-1 proves every proper quotient of `G` is virtually nilpotent, ruling out quotient transfer to Basilica or any exponentially-growing group. Finite screens rule out obvious exact self-similar copies and section-preserving maps. Abstract subgroup/finite-index-subgroup embeddings remain OPEN.
2. **Route 2 (alternative invariant/lower bound):** NO theorem. Found short commutator lifts (`[g3,g1]` has sections `(1,[g0,g2])`, `[g0,g2]` has sections `([g1,g3],1)`, etc.) and explicit one-sided lifts of all basic commutators of length `≤6`, but the basic commutators do not generate `G'`, and `G'` needs `≥10` generators at level 5. Thus no finite localization/matched-cost Fink recursion follows. Finite-level conjugate class counts `k(G_3)=16`, `k(G_4)=124` (and `k(B_3)=13`, `k(B_4)=64`) were computed but give no all-level lower bound.
3. **Route 3 (class-poor/upper bound):** OPEN. No subexponential conjugacy upper bound or centralizer-collapse argument found. D52-1 does not imply class-poorness; `G` itself has exponential word growth.

## 4. Adversarial audit

- D52-1 relies on two published theorems. Lemma 7.3(i) of Petschick–Rajeev is stated for `Bas_s(O_m^d)` with `s=2` for all `m,d`; in our case the exponent on `γ_3(G)` is the tree arity `m=2`, not `d=2`. Verify notation when citing. The proof of the virtual nilpotency of `G/G''` uses only injectivity of `ψ` and `[G:St_G(1)]=2`.
- Francoeur Theorem 4.10 is quoted for `P=nilpotent`; continuity with `G'` requires identifying Petschick–Rajeev's "weakly regular branch" with Francoeur's "regular weakly branch". The one-line support argument above checks the equivalence. If one refuses the terminology transfer, the fallback is only `G/G''` virtually nilpotent, not the full just-non-VN statement.
- D52-1 concerns **quotients of `G`**, not quotients of finite-index subgroups or abstract subgroups. It does not rule out `H→Basilica` for a finite-index `H≤G`, nor a direct-product/conjugacy-injection embedding.
- The computational self-similarity/quotient screens are finite-level only. Absence of a map `G_n→B_m` is not an obstruction to an abstract infinite map (especially without the `2`-CSP for `s=2,d>1`, which Petschick–Rajeev leave as additional work). D52-1 makes these screens redundant for the quotient question.
- `d(G')≥10` is valid: `G→G_5` induces a surjection `G'→G_5'`, and `G_5'^{ab}≅C_2^{10}` forces `d(G_5')=10`. The triangular pattern beyond `n=5` is not claimed.
- No exponential conjugacy lower bound and no class-poorness are claimed. D52-1 is an obstruction to one route, not a decision of the target question.

## 5. Exact open remainder

1. Decide the conjugacy growth of `G=Bas_2(O_2^2)`: prove exponential growth (a restricted/signed-word lifting or other conjugacy invariant) or prove a subexponential upper bound/class-poor behavior.
2. Subgroup route: determine whether a finite-index subgroup `H≤G` (or an abstract subgroup) maps onto `Bas_2(O_2)` or contains a controlled direct product yielding exponential conjugacy classes in `G`.
3. General `Bas_s(O_m^d)`, `d>1`: the quotient obstruction may extend wherever Lemma 7.3(i) applies (`s=2`); restricted lifting/class-poor remains open, and `2`-CSP for `s=2,d>1` is not established.

## Sources

- J. M. Petschick, K. Rajeev, *On the Basilica operation*, Groups Geom. Dyn. 17 (2023), arXiv:2103.05452 (Theorem 1.6, Theorem 1.9, Lemma 7.3).
- D. Francoeur, *On maximal subgroups of infinite index in branch and weakly branch groups*, J. Algebra 560 (2020), arXiv:2004.01696 (Theorem 4.10).
- D42–D51 reports and ledger rows; local exact scripts `/tmp/d52_*`.
