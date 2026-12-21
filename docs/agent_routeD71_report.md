# Route D71 report: Fink recursion audit, intrinsic branching dilation, and matched-cost closure for D-C′ (2026-12-21)

Scope: focused Route D task on universal gate **D-C′** for infinite-rigid regular branch groups. Read `docs/route_recovery_plan_2026-12-20.md` (Route D, U2, D-C′), `docs/strategic_research_frame_2026-12-20.md`, `docs/cross_route_transfer_matrix.md`, `docs/proof_ledger.md` rows D53/D56/D62/D64/D66/D69 and reports D53/D56/D69 (plus D34/D39/D42 for Fink and Basilica comparison). No shared doc edited; only this report written. One exact source verification was performed on arXiv:1409.8222v3; no search. One tiny Python computation was used for the Grigorchuk comparison constant. Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESIS**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **REFUTED / OBSTRUCTION**, **OPEN**.

Conventions: $d$ is the tree degree; the finite-index normal branching subgroup is called $H$ (Fink's notation) or $K$ where matching the prompt; to avoid collision, Fink's index $[G:\mathrm{St}_G(1)]$ is written \(K_{\mathrm{Fink}}\). All word lengths are in a finite symmetric generating set \(X\) of \(G\) unless stated.

---

## 0. Executive summary

1. **Exact Fink v3 statement verified (PROVED UNDER SOURCE VERIFICATION), with corrections to the tick summary.** In arXiv:1409.8222v3 the numbering is Definition 4.1, **Lemma 4.2**, **Theorem 4.3** (there is no Theorem 4.2). Theorem 4.3 states \(e^{n^\sigma}\precsim f(n)\) for some \(0<\sigma<1\), with the proof using
   \[
   f(dMn)\ge \frac{1}{TK_{\mathrm{Fink}}}\,f(n)^d,\qquad Q=TK_{\mathrm{Fink}},\qquad \sigma=\frac{\log d}{\log(dM)}.
   \]
   Here \(H\) is the branching subgroup, \(y_1,\dots,y_s\) generate \((H,1,\dots,1)_1\), the \(l=sd\) coordinate copies generate \((H,\dots,H)_1\), \(M=\max_j |y_j|_X\), \(K_{\mathrm{Fink}}=[G:\mathrm{St}_G(1)]\), and \(T\) is a constant for ball density in \(\mathrm{St}_G(1)\). No polynomial factor \(p(n)\) of degree \(2(d-1)\), and no \(K^{-2}\) factor, appear in v3; if \(T\) is chosen comparable to \(K_{\mathrm{Fink}}\), \(K^{-2}\) is plausible, but the exact \(p(n)\)-form was not verified.
2. **Printed proof gap (REFUTED as written; theorem repairable).** Fink's \(f(n)\) counts \(G\)-conjugacy classes represented by arbitrary \(X\)-words, while the recurrence constructs elements of \((H,\dots,H)_1\le H\); the text neither restricts to \(H\)-classes nor converts arbitrary \(X\)-length into \(H\)-generator length. The density assertion is about elements of \(\mathrm{St}_G(1)\), not \(H\)-classes. The theorem is nevertheless repairable: counting \(G\)-classes meeting \(H\) and using a Schreier generating set \(Z\) of \(H\) with \(|h|_Z\le |h|_X\) gives rigorously
   \[
   F_H(dM_Z n)\ge \binom{F_H(n)+d-1}{d}\ge \frac{F_H(n)^d}{d!},
   \]
   hence \(f_G(n)\ge F_H(n)\ge \exp(cn^\sigma)\) with \(\sigma=\log d/\log(dM_Z)\). No \(T,K_{\mathrm{Fink}}\) factors are needed.
3. **\(M\) is not intrinsic; literal compatible \(M=1\) is impossible for infinite \(H\).** \(M\) depends on \(X\) and on the chosen generators of \(H\). Enlarging \(X\) to contain coordinate lifts makes Fink's displayed \(M\) equal 1, but then the \(X\)-length to \(H\)-generator length conversion fails (otherwise Grigorchuk would get exponential classes, contradicting its intermediate word growth). With Schreier compatibility \(|h|_Z\le |h|_X\), any finite \(Z\) for infinite \(H\) has \(M_Z\ge2\) (support-depth argument), so literal \(M=1\) cannot drive the valid recurrence. Matched exponential growth needs additive unit dilation (constant 1 up to \(O(1)\)), not literal generator length 1.
4. **Exact missing input = unit branching dilation \(D_H=1\), globally or on the iterated family.** Define
   \[
   D_H(X):=\inf\{q\ge0:\exists C_0,\ \forall (k_1,\dots,k_d)\in H^d,\ |\psi^{-1}(k_1,\dots,k_d)|_X\le q\sum_i|k_i|_X+C_0\}.
   \]
   This is finite automatically by finite generation/Schreier. One always has \(D_H(X)\ge1\) (ball pigeonhole). If \(D_H(X)=1\) is attained, the corrected Fink recursion is matched (\(\delta=d,q=d\)) and gives exponential classes. If only \(D_H\le1+\varepsilon\) for every \(\varepsilon>0\), no single exponential rate follows. Mere finiteness of branching distortion—e.g. bounded \(K\)-word length of coordinate lifts of finite \(K\)-generators—is automatic and is **not** the missing input; bound 1 in the \(K\)-metric is impossible (indeed \(C_{\mathrm{br}}\ge2\) for any finite symmetric generating set of infinite \(K\)).
5. **D53-2 \(\delta\)-\(q\) audit and cumulative closure (PROVED).** With \(M_{k+1}\ge M_k^\delta/C\), \(L_{k+1}\le q_kL_k+C_0\): \(\delta>q\) is impossible for unbounded full lifting; \(\delta=q\) gives exponential classes; \(\delta<q\) gives only the guaranteed lower bound \(\exp(cR^{\log\delta/\log q})\), not an upper bound on the group unless lengths actually saturate \(q^k\). For varying costs, define \(D_k=q_k/\delta\). Exponential classes follow if the **cumulative product** \(P_k=\prod_{i<k}D_i\) stays bounded along a subsequence (or, more exactly, if \(\delta^k\ge cL_k\) along a subsequence). Merely having \(D_k=1\) at infinitely many individual levels is insufficient if intervening costs have unbounded product; if \(D_k\ge1+\varepsilon\) at every level with geometric length scaling, the recursion gives only \(\exp(\Theta(R^\sigma))\), \(\sigma=\log\delta/\log(\delta(1+\varepsilon))<1\).
6. **Named/general implications.** GS3 and Hanoi3 are regular branch over \(G'\) (index 9) and \(H'\) (index 8) under literature hypotheses, with \(d=3\), finite Fink cost, standard-generator \(M\ge2\), and global dilation only bounded below by \(D\ge1\). In GS3, D69 proves \(q<3\) impossible and constrains \(q=3\) lifts to a bounded-defect 24-state language, with generic \(q=3\) triple fraction \(\to0\); sparse self-selected iterability remains OPEN. In Hanoi, \(R=\sum|s_i|+2c(w)\) gives \(q\ge3\); class rotations beat exact diagonals, but iterability remains OPEN. For neither group is \(D=1\) proved or refuted. For Grigorchuk intermediate growth, matched \(D=1\) is **impossible**; quantitatively \(D\ge2^{1/0.767-1}\approx1.2344\) for any \(d=2\) regular-branch recursion. Failure of Fink's recursion never proves a group class-poor; quotient/virtual-quotient exits (D63/D64/D66) remain prior and independent.

---

## 1. Fink Theorem 4.3: reconstruction and audit

### 1.1 Verified v3 definitions, constants, and inequality (PROVED UNDER SOURCE VERIFICATION)

Source checked: https://arxiv.org/html/1409.8222v3 (E. Fink, *Conjugacy Growth and Conjugacy Width of Certain Branch Groups*, v3, 16 Dec 2014).

- **Branch group (Def. 2.1):** level-transitive action on a rooted regular tree with finite-index rigid level stabilizers.
- **Regular branch over normal \(H\) (Def. 2.3):** \([G:H]<\infty\), \((H,\dots,H)_1\le H\), and this inclusion has finite index. No congruence-subgroup property is required.
- **Conjugacy growth (Def. 4.1):** \(f_X(n)=|\{[c]_G:l_X(c)\le n\}|\).
- **Branching generators:** \((H,1,\dots,1)_1\) is generated by \(y_1,\dots,y_s\); all \(d\) coordinate copies give \(l=sd\) elements \(y_1,\dots,y_l\) generating \((H,\dots,H)_1\). Thus
  \[
  M:=\max_{1\le j\le l}l_X(y_j).
  \]
  Equivalently, if \(Z=\{z_1,\dots,z_s\}\) projects to generators of \(H\) and \(\iota_j(z)\) denotes the element supported in coordinate \(j\), then \(M=\max_{z\in Z,1\le j\le d}l_X(\iota_j(z))\).
- **Root and density constants:** \(K_{\mathrm{Fink}}=[G:\mathrm{St}_G(1)]\); \(T\) is asserted to satisfy \(|B_G(n)\cap\mathrm{St}_G(1)|\ge|B_G(n)|/T\). A proof of existence up to a radius shift is elementary: choose coset representatives \(r_1,\dots,r_{K_{\mathrm{Fink}}}\) of \(\mathrm{St}_G(1)\), let \(R=\max|r_i|_X\); then \(|B_G(n)|\le K_{\mathrm{Fink}}|B_G(n+R)\cap\mathrm{St}_G(1)|\). The source does not carry out this shift or give \(T\).
- **Printed recurrence:**
  \[
  f(dMn)\ge \frac{1}{TK_{\mathrm{Fink}}}\,f(n)^d.
  \]
  Iteration gives
  \[
  f((dM)^i n)\ge Q^{-(1+d+\cdots+d^{i-1})}f(n)^{d^i}\ge\left(\frac{f(n)}{Q}\right)^{d^i},\qquad Q=TK_{\mathrm{Fink}}.
  \]
  Choose \(N\) with \(f(N)>Q\) (Lemma 4.2), set \(C=f(N)/Q>1\); for \(k=(dM)^i\), \(d^i=k^\sigma\) with
  \[
  \sigma=\frac{\log d}{\log(dM)},
  \]
  giving \(f(kN)\ge C^{k^\sigma}\) and hence \(f(n)\ge\exp(cn^\sigma)\). In v3 there is no polynomial denominator; the theorem is stated as \(e^{n^\sigma}\precsim f(n)\). The prompt's \((1/p(n))2^{n^\sigma}\) with \(\deg p\le2(d-1)\) is not in v3 and is marked **OPEN/unverified as a version-specific refinement**.

**Dependence of \(M\).** \(M\) depends explicitly on \(X\) and on the choice of generators \(y_j\) of \(H\). Fink does not assert invariance. If \(M>1\), then \(\sigma<1\). The source says \(0<\sigma<1\) and does not discuss \(M=1\).

### 1.2 What the printed proof does not justify (REFUTED as written; theorem not refuted)

Four gaps/compressions:

1. **\(H\)-membership gap.** \(f(n)\) counts classes of all elements of \(G\), but the lift construction uses tuples in \((H,\dots,H)_1\le H\). Classes represented in non-\(H\) cosets need not yield sections in \(H\). The text's density estimate concerns \(\mathrm{St}_G(1)\), not \(H\).
2. **Metric-conversion gap.** A class counted by \(f_X(n)\) has a representative of \(X\)-length \(\le n\). To build \(\iota_j(h)\) one needs a word for \(h\) in a generating set of \(H\), not an arbitrary \(X\)-word. The estimate \(l_X(\iota_j(z))\le M\) controls only the expansion of an \(H\)-generator word; it does not imply that an arbitrary \(X\)-word of length \(n\) representing an \(H\)-element has \(H\)-generator length \(\le n\). The source's phrase “we write a word of length \(n\) on each of the \(d\) subtrees” silently assumes this compatibility.
3. **Element-density vs class-density.** Even if \(|B_G(n)\cap\mathrm{St}_G(1)|\ge|B_G(n)|/T\) holds, no argument is supplied that a positive fraction of conjugacy classes of \(B_G(n)\) are represented in \(\mathrm{St}_G(1)\).
4. **Distinctness.** The source says different combinations of subtree conjugacy classes give different elements/classes. This is repairable: conjugation in \(G\) of a root-fixing parent permutes coordinates and conjugates each section by a section of the conjugator. Hence the unordered multiset of \(G\)-classes of the sections is invariant (D56-1). No abelianized section tree is used, so D41 is respected. The printed factor \(1/K_{\mathrm{Fink}}\) for root permutations is harmless but unnecessary when counting unordered multisets; \(d!\) is a universal constant.

**Decisive audit test of treating \(M=1\) as intrinsic.** Fix a regular branch group and generators \(z_i\) of \(H\) with coordinate lifts of \(X\)-length \(M\). Enlarge \(X\) to \(X'=X\cup\{\iota_j(z_i)^{\pm1}\}\). Then the displayed Fink \(M\) for \(X'\) is 1. If the printed recurrence with \(dM=d\) were valid for f_{X'}, every regular branch group—including Grigorchuk—would have exponential conjugacy growth, contradicting its word-growth upper bound \(e^{R^{0.767}}\). The error is exactly gap 2: under \(X'\) the chosen \(z_i\) are no longer Schreier-compatible with \(X'\)-length for arbitrary \(H\)-elements. Thus \(M=1\) is not a group property and cannot by itself imply exponential classes.

### 1.3 Repaired Fink branching lemma (PROVED)

Let \(G\le\mathrm{Aut}(T_d)\) be finitely generated and regular branch over finite-index normal \(H\), with \(X\) finite symmetric. Define
\[
F_H(n):=\#\bigl\{\,[g]_G:g\in H,\ |g|_X\le n\,\bigr\}.
\]
Then \(F_H(n)\le f_G(n)\).

**Lemma D71-1 (unbounded \(F_H\); PROVED).** \(F_H(n)\to\infty\).
*Proof.* Choose \(1\ne h\in H\). Since the action on \(T_d\) is faithful, let \(r\) be minimal with \(h\notin\mathrm{St}_G(r)\). Put \(h^{(0)}=h\) and \(h^{(n+1)}=\iota_1(h^{(n)})\in(H,\dots,H)_1\le H\). Then \(h^{(n)}\) is the element supported at the vertex \(0^n\) with local action \(h\); its first non-fixed level is \(n+r\). Since every \(\mathrm{St}_G(m)\) is normal in \(G\), membership in \(\mathrm{St}_G(m)\) is conjugacy-invariant, so the \(h^{(n)}\) are pairwise nonconjugate in \(G\). They lie in \(H\) and have unbounded word length because the \(X\)-ball of any fixed radius is finite. \(\square\)

**Lemma D71-2 (repaired recursion; PROVED).** Choose a finite Schreier generating set \(Z\subset H\) relative to a coset transversal of \(H\) in \(G\); by Schreier rewriting,
\[
|h|_Z\le |h|_X\qquad(h\in H).
\]
Let
\[
M_Z:=\max_{z\in Z,\ 1\le j\le d} l_X(\iota_j(z))<\infty.
\]
Then for every \(n\ge0\),
\[
F_H(dM_Z n)\ge \binom{F_H(n)+d-1}{d}\ge \frac{F_H(n)^d}{d!}. \tag{D71.1}
\]
*Proof.* Take the \(F_H(n)\) distinct \(G\)-classes of elements of \(H\) that have representatives of \(X\)-length at most \(n\). For every unordered multiset of \(d\) of these classes, choose representatives \(h_1,\dots,h_d\in H\) (for repeated classes repeat a representative). Then \(|h_i|_Z\le n\). Express each \(h_i\) as a product of at most \(n\) elements of \(Z^{\pm1}\). Product over coordinates of the corresponding coordinate lifts \(\iota_i(z)\in(H,\dots,H)_1\le H\) gives the unique parent \(g=\psi^{-1}(h_1,\dots,h_d)\in H\), of \(X\)-length at most \(M_Z\sum_i|h_i|_Z\le dM_Z n\). Different unordered multisets of \(G\)-classes give different \(G\)-classes of parents by the root-fixing wreath invariant D56-1(1): a conjugator in \(G\) permutes coordinates and conjugates sections, preserving the section \(G\)-class multiset. The number of \(d\)-multisets from \(F_H(n)\) classes is \(\binom{F_H(n)+d-1}{d}\). \(\square\)

Iterating (D71.1): put \(q=dM_Z\), \(C=d!\), \(a_k=\log F_H(q^kN)\), \(a^*=\log C/(d-1)\). For \(F_H(N)>(d!)^{1/(d-1)}\), \(a_0>a^*\) and
\[
a_k\ge d^k(a_0-a^*) + a^*.
\]
With \(N_k=q^kN\) and \(\sigma=\log d/\log q\),
\[
F_H(N_k)\ge \exp\bigl(c\,N_k^\sigma\bigr),\qquad c>0,
\]
and monotonicity gives \(f_G(n)\ge F_H(n)\ge\exp(c'n^\sigma)\) for all large \(n\). This proves the Fink lower bound without \(T,K_{\mathrm{Fink}}\) and without the printed proof gap. If \(M_Z=1\), then \(\sigma=1\), but literal compatible \(M_Z=1\) is impossible (Lemma D71-4 below); matched exponential conclusions must instead come from additive dilation \(D=1\) (Section 2).

**Audit label.** Fink Theorem 4.3 is **PROVED** (under its stated finite-generation and regular-branch hypotheses) via this repair; its printed recurrence for \(f(n)\) as written is **INCOMPLETE AS A PROOF** for the reasons above, not refuted as a theorem statement. For named groups, the regular-branch hypothesis itself remains literature-based (D34/D53-3).

---

## 2. Intrinsic branching dilation and the exact missing input

### 2.1 Ambient branching dilation \(D_H(X)\)

For \(H\le G\) regular branch and \(X\) finite symmetric, define
\[
D_H(X):=\inf\left\{q\ge0:\ \exists C_0\ge0\ \text{with}\ 
|\psi^{-1}(k_1,\dots,k_d)|_X\le q\sum_{i=1}^d|k_i|_X+C_0
\ \text{for all }(k_1,\dots,k_d)\in H^d\right\}. \tag{D71.2}
\]
Here \(\psi^{-1}(k_1,\dots,k_d)\) is the unique element of \((H,\dots,H)_1\le H\le G\) with those sections.

**Lemma D71-3 (basic properties; PROVED).**
1. \(0\le D_H(X)<\infty\); indeed \(D_H(X)\le M_Z\) for every Schreier \(Z\), with no additive constant needed.
2. \(D_H(X)\ge1\).
3. If \(D_H(X)=1\) is attained (there exist \(C_0\) with \(q=1\) in (D71.2)), then \(G\) has exponential conjugacy growth. More generally, if any \(q\) works in (D71.2), then \(F_H(qdn+C_0)\ge F_H(n)^d/d!\) and \(F_H(n)\ge\exp(cn^\sigma)\) with \(\sigma=\log d/\log(qd)\le1\); for \(q=1\), \(\sigma=1\).

*Proof.* (1) is Lemma D71-2. For (2), suppose \(q<1\) works. Set \(\delta=d\) and \(q'=qd<d\); the recursion yields \(\log F_H(n_k)\ge c d^k\) with \(n_k\le(q')^kN_0+C_0\sum_{j<k}(q')^j\). If \(q'<1\), the \(n_k\) are bounded but \(F_H(n_k)\) grows without bound (indeed \(\log F_H(n_k)\ge c d^k\to\infty\)), contradicting finiteness of a ball. If \(q'=1\), \(n_k=O(k)\) while \(\log F_H(n_k)\ge c d^k\) grows exponentially in \(k\); if \(q'>1\), \(n_k=O((q')^k)\) and iteration gives \(\log F_H(n_k)\ge c' n_k^{\log d/\log q'}\) with exponent \(>1\). Both contradict \(|B_G(R)|\le(2|X|+1)^R\). (3) is the same recurrence with \(q'=qd\); \(q=1\) gives \(q'=d\) and the base-threshold iteration. \(\square\)

**Remark (infimum not attained).** If \(D_H(X)=1\) only as an infimum (for every \(\varepsilon>0\) a bound with \(q=1+\varepsilon\)), one gets \(\exp(c_\varepsilon n^{\sigma_\varepsilon})\) with \(\sigma_\varepsilon\to1\), but no single \(\exp(cn)\). Additive matched cost must be attained to conclude exponential growth.

### 2.2 Bounded \(K\)-metric distortion: automatic; bound 1 impossible

Let now the branching subgroup be denoted \(K\), with finite symmetric generating set \(S\) of \(K\), and let
\[
C_{\mathrm{br}}(K,S):=\max_{s\in S,\ 1\le j\le d} |\iota_j(s)|_S
\]
where the length on the right is the \(S\)-word metric inside \(K\). This is the quantity “preimages of \(K^d\) generators in \(K\) measured in the \(K\)-metric.”

**Lemma D71-4 (PROVED).** If \(K\) is infinite, then \(C_{\mathrm{br}}(K,S)<\infty\) is automatic, but \(C_{\mathrm{br}}(K,S)\ge2\). In particular \(C_{\mathrm{br}}=1\) is impossible for any finite symmetric \(S\).

*Proof.* Finiteness: \(\iota_j(s)\in(K^d)_1\le K\) and \(K\) is finitely generated. If \(C_{\mathrm{br}}\le1\), then for every \(s\in S\) and \(j\), \(\iota_j(s)\in S^{\pm1}\). Fix \(s\ne1\) and iterate \(\iota_1\): the elements \(s_n=\iota_1^n(s)\) are supported at the vertex \(1^n\) and have distinct first non-fixed levels (if \(s\) first moves level \(r\), \(s_n\) first moves level \(n+r\)), hence are pairwise distinct. But \(C_{\mathrm{br}}\le1\) implies every \(s_n\in S^{\pm1}\cup\{1\}\), a finite set, contradiction. Thus some coordinate lift has \(S\)-length at least 2. \(\square\)

Consequences for task 2:

- **Uniform boundedness is not the missing input.** It is automatic for every finite-index f.g. branching subgroup and every finite generating set.
- **\(C_{\mathrm{br}}=1\) is not available globally in the subgroup metric.** Thus “\(M=1\)” cannot be interpreted literally as every coordinate lift being a one-letter word in the same finite metric.
- **What is missing is additive unit dilation.** In ambient \(G\)-metric this is \(D_H(X)=1\) up to \(O(1)\); in \(K\)-metric, even if \(C_{\mathrm{br}}\ge2\), long words can in principle have average linear dilation 1 because coordinate lifts of different generators are concatenated and may cancel or share letters. The exact criterion is \(D_H(X)=1\) (global all-tuples), or its family-restricted version in Section 3.
- **Relation to Fink's \(M\).** With arbitrary \(Z\), let \(\kappa_{H,X,Z}:=\sup_{h\in H}|h|_Z/|h|_X<\infty\); then \(D_H(X)\le \kappa_{H,X,Z}M_Z\). Fink's recurrence uses only \(M_Z\) and implicitly \(\kappa=1\). If \(Z\) is Schreier, then for every \(z\in Z\) and \(j\), \(\iota_j(z)\in H\) and \(|\iota_j(z)|_Z\le|\iota_j(z)|_X\le M_Z\); if \(M_Z\le1\), this would give \(C_{\mathrm{br}}\le1\), contradicting Lemma D71-4. Hence a compatible \(Z\) has \(M_Z\ge2\). Enlarging \(X\) can make a fixed non-Schreier \(M=1\) while \(\kappa\) increases, leaving the product and \(D_H\) constrained.

### 2.3 Finite-index subgroup changes

Let \(K'\le G\) be finite index and also regular branch (over some \(K''\)). Changing \(K\) to \(K'\):

1. **Metrics:** On a finite-index subgroup, any two finite generating sets give bi-Lipschitz word metrics: \(A^{-1}|h|_Y\le|h|_Z\le A|h|_Y\) for some \(A\). Hence \(D_{K'}\) changes only within multiplicative constants when generating sets change; \(D=1\) success is metric-independent in the qualitative sense (if it holds in one finite metric, exponential classes follow; if the subgroup is intermediate-growth, it cannot hold in any).
2. **Conjugacy in \(G\) vs internal classes:** Counting \(G\)-classes contained in \(K'\) directly yields \(G\)-classes, so no internal/external gap. If one counts \(K'\)-classes instead, each \(G\)-class intersecting \(K'\) splits into at most \([G:K']\) \(K'\)-classes (proved in D56-6), so exponential \(K'\)-classes still imply exponential \(G\)-classes. The converse need not hold. However, using internal \(K'\)-classes as sections is only valid if conjugators preserve the class; D39's warning for Basilica \(B'\) (sections of \(B'\)-conjugators can leave \(B'\)) shows why one should use \(G\)-classes or require normality plus the full conjugator structure. Here \(H\) is normal in \(G\).
3. **Can a different finite-index branching subgroup lower \(M\) or \(D\)?** Yes in principle: \(M\) and \(D\) depend on \(H\), its generators and the ambient metric; no monotonicity theorem exists. A matched-cost recursion over any finite-index regular branching \(K'\) is a valid proof of exponential \(G\)-classes. Choosing a different \(K'\) neither preserves \(M=1\) automatically nor is forbidden. There is no general result lowering \(D\) to 1; for intermediate-growth groups it is impossible.
4. **Quotient transfer (D64-2/D66-1):** If \(G\) or a finite-index subgroup has an exponential-class quotient (virtually free non-elementary, non-VN virtually solvable, or non-VN linear image), exponential \(G\)-classes are already proved and Fink's recursion is unnecessary. Failure of a Fink recursion says nothing against such exits.

---

## 3. D53-2 matched-cost criterion, varying costs, and comparison with D42/D69

### 3.1 Precise \(\delta\)-\(q\) statement and audit caveat

Let \(S_k\) be finite sets of distinct \(G\)-conjugacy classes represented by words of length \(\le L_k\), \(M_k=|S_k|\), with
\[
M_{k+1}\ge \frac{M_k^\delta}{C},\qquad L_{k+1}\le qL_k+C_0,\qquad \delta>1,\ q>1,\ C\ge1. \tag{D71.3}
\]
Put \(a^*=\log C/(\delta-1)\). If \(\log M_0>a^*\), iteration gives
\[
\log M_k\ge \delta^k(\log M_0-a^*)+a^*,\qquad
L_k\le q^k\left(L_0+\frac{C_0}{q-1}\right).
\]
Hence at \(R=L_k\),
\[
M_k\ge \exp\!\bigl(cL_k^{\log\delta/\log q}\bigr). \tag{D71.4}
\]
Cases:
- \(\delta>q\): exponent \(>1\); all classes lie in the ball \(B_G(L_k)\), whose size is at most \((2|X|+1)^{L_k}\). This contradicts (D71.4) for large \(k\) whenever \(L_k\to\infty\). Thus no unbounded full iterable protocol with \(\delta>q\) exists. **PROVED.**
- \(\delta=q\): exponent 1; \(M_k\ge\exp(cL_k)\), giving exponential conjugacy growth at radii \(L_k\), and after interpolation at all radii. **PROVED** with the base threshold.
- \(1<\delta<q\): (D71.4) gives the subexponential lower bound \(\exp(cL_k^\alpha)\), \(\alpha<1\). **Audit clarification:** this is not an upper bound on the group. If actual shortest representative lengths grow much slower than \(q^k\), then \(\delta^k\) may be comparable to or larger than \(L_k\), and the same protocol could be exponential. Thus “\(\delta<q\) gives only subexp” means “this recurrence, with geometric length scaling \(L_k\asymp q^k\), guarantees only \(\exp(\Theta(R^\alpha))\)”; an upper/closure argument or lower bound on \(L_k\) is needed to rule out exponential growth from all mechanisms.
- \(\delta=1\): linear-in-log iteration only.

**Fink specialization.** In the repaired Fink recursion, \(\delta=d\) and \(q=dM_Z\) (or more generally \(q=dD\) for a valid dilation constant \(D\)). Thus
\[
\sigma=\frac{\log d}{\log(dD)}.
\]
\(D=1\) gives exponential classes; \(D>1\) gives exponent \(\sigma<1\). \(D<1\) is impossible (Lemma D71-3). Literal compatible \(M_Z=1\) is impossible (Lemma D71-4), so \(\sigma=1\) from Fink's generator recursion cannot be achieved literally; one needs the additive \(D=1\) version or a restricted family.

### 3.2 Varying cost factors: exact cumulative closure (PROVED)

Now let the length factor vary by level:
\[
M_{k+1}\ge \frac{M_k^d}{C},\qquad L_{k+1}\le q_kL_k+C_0,\qquad D_k:=\frac{q_k}{d}. \tag{D71.5}
\]
Assume \(q_k\ge2\) for simplicity (otherwise absorb finitely many levels or use the general product sum). Let \(P_k:=\prod_{i=0}^{k-1}D_i\), so \(\prod_{i<k}q_i=d^kP_k\). Unrolling,
\[
L_k\le C_1\,d^kP_k,\qquad C_1:=L_0+C_0\sum_{j\ge1}(2d)^{-j}.
\]
Also \(\log M_k\ge d^k(\log M_0-a^*)+a^*\) with \(a^*=\log C/(d-1)\), once \(\log M_0>a^*\).

**Closure theorem D71-5 (PROVED).**
1. If there is an infinite set of levels \(k_j\) with \(P_{k_j}\le C_*<\infty\), then
   \[
   d^{k_j}\ge L_{k_j}/(C_1C_*),
   \]
   so \(M_{k_j}\ge\exp(cL_{k_j})\). Hence \(G\) has exponential conjugacy growth.
2. More precisely, exponential growth at the constructed radii occurs iff \(\delta^k/L_k\) stays bounded below along a subsequence; (1) is the sufficient condition obtained from the cumulative cost bound.
3. If \(D_i\ge1+\varepsilon\) for all \(i\ge i_0\) (so \(q_i\ge d(1+\varepsilon)\)) and the lifts are length-tight in the sense \(L_k\ge c_0\prod_{i<k}q_i\) (and the family at level \(k+1\) is contained in the lifts of level \(k\), so \(M_{k+1}\le C_dM_k^d\)), then
   \[
   d^k\ge c'[(d(1+\varepsilon))^{-k}L_k],\qquad
   \log M_k=O(d^k)\asymp O(L_k^\sigma),\qquad
   \sigma=\frac{\log d}{\log(d(1+\varepsilon))}<1,
   \]
   giving \(\exp(\Theta(R^\sigma))\) at the constructed radii. **No exponential rate comes from this recursion.**
4. Merely having \(D_k=1\) at infinitely many individual levels does **not** suffice. Example: let \(D_i=1\) on even \(i\) and \(D_i=2\) on odd \(i\). Then \(D_i=1\) infinitely often, but \(P_k\asymp2^{k/2}\to\infty\) and \(d^k/L_k\asymp2^{-k/2}\to0\); the guaranteed rate is \(\exp(cL_k^{1-o(1)})\) or worse, not exponential.
5. **Scope:** (3) is a statement about the iterated Fink/D53 family, not a proof that the group has no exponential classes by other invariants or quotients. Failure of (1) only says this product-lifting recursion cannot certify exponential growth.

This cumulative-product criterion sharpens D53-2 and matches the phase-budget lesson of D70: compare each level's own factor \(q_k\), not a single global geometric mean, and require the full product budget to meet \(d^k\).

### 3.3 D42 Basilica and D69 GS3: must they have \(M_{\mathrm{eff}}=1\)?

- **D42 Basilica is outside Fink's theorem.** \(B\) is weakly branch over infinite-index \(B'\), not regular branch over any finite-index normal \(H\); Fink Thm. 4.3 does not apply. D42-2 constructs an exact additive positive-word lift \(\varphi^{-1}(u,v)\) with \(|\varphi^{-1}(u,v)|=|u|+|v|\) on balanced positive words, \(q=2=d\) matched in the positive-word metric, and uses the full cycle-product invariant \(K_d\) (D41-compliant) to separate unordered child pairs. This is a **restricted matched-cost mechanism**: it achieves unit dilation on a special positive cone, not a global finite-index branching generator condition. It therefore does not contradict Fink's \(M>1\) subexp bound. (Attempt 3 of D42 also showed no cheap finite-index localization norm exists.)
- **D69 GS3 is inside Fink's hypotheses.** Any exponential conclusion from root-fixing multiset lifting must give an effective \(q\approx3\) iterable family (since \(d=3\)); by D69-2, \(|w|_G\ge\sum\ell(s_i)-2\), so fixed \(q<3\) is asymptotically impossible. D69-4/D69-5 show any \(q=3\) lift with fixed overhead \(C_0\) is confined to the bounded-defect 24-state regular language, whose generic fraction decays as \(O(\mathrm{poly}(L)0.7277^L)\to0\) (absolute \(G\)-count \(\lesssim5.821^L\)). This does **not** exclude a sparse self-selected iterative family; such a family would be exactly the restricted additive matched-cost case \(P_k=O(1)\) of D71-5, not necessarily global \(D_H=1\).
- **Can another mechanism bypass Fink without matched cost?** Yes in principle. Fink's recursion is only one lower-bound construction on root-fixing products of classes. D69-1 shows the exact conjugator code can create at most \(|G^3/L|=27\) parent classes per ordered child triple, a constant that cannot change the branching exponent \(\delta=3\); refining conjugacy data beyond multisets cannot amplify the exponent. But class growth coming from non-root-fixing elements (cycle products around cycles), other tree levels, quotients, linear representations, or VF/VS behavior is not captured by Fink's product recursion. Thus “GS3 escapes Fink's subexp bound” does not logically force global \(D=1\); within the root-fixing lifting family it forces restricted cumulative unit cost, while outside that family another class-separation mechanism is possible.

---

## 4. GS3, Hanoi3, and general finite-state regular branch implications

### 4.1 GS3

Under the literature hypothesis (D34/D53-3): \(G=\mathrm{GS3}\) is regular branch over \(G'\) of index 9, \(d=3\). Thus Fink's recursion applies with some finite \(M_Z\) and \(D_G(X)\).

Known exact cost/dilation facts:

1. **Global lower bound:** D69-2 proves for every \(w\in\mathrm{St}_G(1)\) with sections \(s_0,s_1,s_2\),
   \[
   |w|_G\ge \ell(s_0)+\ell(s_1)+\ell(s_2)-2.
   \]
   Hence any all-tuples dilation constant \(D\) satisfies \(D\ge1\) (if \(D<1\), choose equal large \(L\), then parent length \(\le3DL+C_0<3L-2\) eventually, contradiction). **PROVED.**
2. **\(q<3\) impossible:** for equal child length \(L\), parent length \(\ge3L-2\), so no fixed linear factor \(q<3\) works asymptotically (D69-2). **PROVED.**
3. **Exact validity closure:** D53-3a gives \(L=\psi(\mathrm{St}_G(1))\) as the full preimage of a rank-3 code \(W_3\le(\mathbb F_3^2)^3\), index 27 in \(G^3\); validity of a triple is purely abelianization. Thus no synchronization/validity obstruction exists; cost is the only obstruction.
4. **Exact class conjugacy:** D69-1 gives cyclic-order plus \(W_3\) conjugator code; at most 27 parent classes per ordered child triple. \(K_n\) distinctness is safe but equality is not conjugacy (four \(K_5/K_6\)-collision pairs at \(L=6\) are nonconjugate already in \(G_3\)).
5. **\(q=3\) sparsity:** D69-4/5 as above; generic triples do not admit \(q=3+O(1)\) parents, and any possible \(q=3\) family must be sparse/self-selected recursively inside a 24-state defect language. **OPEN** whether such an all-level family exists.
6. **Fink \(M\)/dilation status:** \(M_Z<\infty\) is proved abstractly; for standard \(\{a,t\}\), no length-1 word lies in \(G'\) (both generators have nonzero image in \(G^{ab}\)), so every nonidentity coordinate lift in \((G')^3\) has length \(\ge2\), hence \(M_Z\ge2\). A numerical minimal \(M_Z\) is not known; D34's supported commutator length \(\le16\) (D53 length 14) gives one coordinate branch element but not a full generating set. **Global \(D=1\): OPEN. Global \(D<1\): REFUTED. Restricted matched family: OPEN.** GS3 word growth remains OPEN (Bartholdi v3); any D53-2 \(q=3\) full exponential family would imply exponential word growth and settle it.

### 4.2 Hanoi3

Under the literature hypothesis: \(H=\mathrm{Hanoi3}\) is regular branch over \(H'\), index 8, \(d=3\); word growth is exponential (D5/D66). Fink applies with finite \(M_Z\).

1. **Exact group-metric identity (D56-3):** for every word \(w\) with sections \(s_0,s_1,s_2\),
   \[
   |w|_H=\sum_{i=0}^2|s_i|_H+2c(w),\qquad c(w)\ge0.
   \]
   Therefore for classes, \(q\ge3\) and global \(D\ge1\) (indeed exact-representative parent length \(\ge\sum\ell(C_i)\)). **PROVED.**
2. **Validity closure:** D53-3b gives \(L=\psi(\mathrm{St}_H(1))\) as full preimage of rank-4 parity code \(W_2\le(\mathbb F_2^3)^3\), index 32; again cost is the only obstruction at the existence level.
3. **Class rotations matter:** exact diagonal \((ab,ab,ab)\) has minimal parent length 12 (D53), but at class level `bababa` has sections `(ab,ba,ba)` and length 6 = 3L, so the class of `ab` has a matched \(q=3\) diagonal lift (D56-3a). D53's exact-word diagonal obstruction does not refute class-level \(D=1\).
4. **Entropy and finite-clique warnings:** free-product cancellation-free class triples lift with fraction \(O(0.60939^L L^3)\to0\) (D56-7); the apparent Hanoi \(L=8\) three-class cyclic closure collapses under \(K_n\) (36 cyclic classes, 12 \(K\)-values, closure in one \(K\)-value; two words conjugate in \(H_2\)) and \(K\)-distinct clique size drops to 1 full / 3 distinct-triple. Bounded \(c>0\) and actual group classes remain OPEN.
5. **Fink \(M\)/dilation status:** finite abstractly; for standard \(\{a,b,c\}\), all generators have odd parity and lie outside \(H'\), so every nonidentity coordinate lift in \((H')^3\) has length \(\ge2\), \(M_Z\ge2\). D34's conditional numerical bound \(M\le14\) relied on the three pairwise commutators generating \(H'\), checked only at depth 2 and not proved all \(n\); treat as **COMPUTATIONAL/conditional**, not established. **Global \(D=1\): OPEN. Restricted all-level matched family: OPEN.** Hanoi class growth remains OPEN.

### 4.3 General finite-state regular branch groups; Grigorchuk exclusion

- For every finitely generated finite-state regular branch group (under regular-branch literature hypotheses), the repaired Fink lemma gives **PROVED** \(f_G(n)\ge\exp(cn^\sigma)\) with \(\sigma=\log d/\log(dD)\in(0,1)\) unless additive \(D=1\). Thus Fink alone never certifies exponential class growth in the literal generator regime; it certifies only a subexponential regular-branch lower bound.
- **Grigorchuk intermediate-growth exclusion (PROVED USING LITERATURE WORD-GROWTH BOUND):** for the Grigorchuk group, \(d=2\) and word growth is at most \(e^{R^{0.767}}\). If a dilation bound with constant \(D\) held, the repaired recursion would give \(F_H(R)\ge\exp(cR^{\log2/\log(2D)})\), which cannot exceed word growth if the exponent \(>0.767\). Hence every valid \(D\) must satisfy
  \[
  \frac{\log2}{\log(2D)}\le0.767
  \quad\Longrightarrow\quad
  D\ge 2^{\,1/0.767-1}\approx1.2344.
  \]
  In particular matched \(D=1\) is impossible for Grigorchuk, and any claimed finite-index/generator “\(M_{\mathrm{eff}}=1\)” proof for it must have a hidden metric or conjugacy error. This is a useful adversarial test for all regular-branch criteria. Fink's improved Lemma 4.4 for Grigorchuk gives the stronger lower exponent \(1/2\) and \(e^{n^{0.5}}\precsim f(n)\); it is compatible with \(1/2\le0.767\).
- For exponential-word-growth finite-state regular branch groups, Fink gives only subexp unless a matched restricted mechanism or another exit applies. The universal D-C′ work therefore needs either (i) a structural theorem producing additive unit dilation on an iterable family, or (ii) a non-Fink class-growth mechanism (quotients, non-root-fixing cycles, etc.), or (iii) a counterexample with intermediate growth (outside T) or with exponential growth but subexp classes.
- **D63/D66 warnings:** D63's affine \(B(2,\mathbb Z)\ltimes\mathbb Z^2\) has trivial rigid stabilizers and is outside regular branch; it is harmless because of the linear/virtually free exit. D66's residual gate reminds that finite quotients cannot decide class growth and that any exponential-class quotient/virtual quotient already finishes the job. Conversely, failure of a Fink calculation on a regular branch group does not say the group is class-poor.

---

## 5. Reusable closure/no-go statement and audit

### 5.1 Closure statement

**Theorem D71-6 (Fink-recursion closure; PROVED in the D53-2 framework).** Let \(G\) be f.g. and regular branch over finite-index \(H\), \(d\ge2\), and suppose an iterated family of distinct \(G\)-classes satisfies (D71.5) with \(M_0\) above the threshold.
1. If the cumulative effective cost \(P_k=\prod_{i<k}(q_i/d)\) is bounded along a subsequence, then \(G\) has exponential conjugacy growth.
2. If \(D_i=q_i/d\ge1+\varepsilon\) for every sufficiently large \(i\), and lengths are length-tight with a closed lift family, then the recursion yields only \(\exp(\Theta(R^\sigma))\), \(\sigma=\log d/\log(d(1+\varepsilon))<1\).
3. Infinitely many individual levels with \(D_i=1\) do not suffice unless the cumulative product remains bounded (alternating \(1,1+\varepsilon\) is a counterexample).
4. “Fink recursion cannot upgrade to exponential” means the product-lifting recursion fails to certify it; it does not imply the group lacks exponential classes by other mechanisms.

### 5.2 Audit against prior results

- **D41 full cycle product:** D71-1/2 distinctness uses unordered multisets of full \(G\)-classes of root-fixing sections, never abelianized leaf data. D69's exact cyclic-order/conjugator code only strengthens separation; equal \(K_n\) is never treated as conjugacy.
- **D53-2 \(\delta\)-\(q\):** retained with two clarifications: (i) Fink's effective length factor is \(q=dD\), with compatible literal \(M_Z\ge2\), not automatically \(dM\) from an arbitrary generator choice; (ii) \(\delta<q\) gives a guaranteed subexp lower bound, not a group upper bound; varying q requires cumulative product \(P_k\), per D70's phase-budget warning.
- **D53-3 regular branch hypotheses:** used explicitly for GS3/Hanoi code statements; unconditional parts are only containment/rank spans. No numerical Fink \(M\) for these groups is claimed as unconditional.
- **D56/D69 class-level warnings:** distinct child multisets give nonconjugate parents (safe lower bound); equal multisets/K-values do not imply conjugacy. D69's 27 parent classes per ordered triple is a constant and cannot change \(\delta=3\). D69's \(0.7277^L\) generic decay and absolute \(5.821^L\) bound do not exclude sparse iterative families.
- **D65 warnings:** finite cliques/densities are not treated as asymptotic; K-collapse and refined nonconjugacy are required before counting lifted parents as distinct. Our positive Fink recursion counts actual \(G\)-classes, so it does not use free/quotient saturation (B42).
- **D63/D64/D66:** any non-VN linear/virtual quotient, VS non-VN quotient, or non-elementary VF quotient gives exponential classes before branching; Fink failure is not group obstruction.
- **D42 Basilica:** outside regular branch; matched positive-cone lift is a restricted additive-cost mechanism, not a violation of Fink.
- **Class growth in \(G\) vs subgroup/internal classes:** repaired Fink counts \(G\)-classes in \(H\); using internal \(K\)-classes is also safe for implication to \(G\) up to finite index, but internal conjugacy can invalidate section multisets when conjugators do not preserve \(K\) (D39). No invalid abelianized section-tree invariant is used.

---

## 6. Exact open remainder and one next step

**Open.**
1. **Version check of the polynomial form:** the prompt's Fink Theorem 4.2/4.3 bound \(f(n)\gg 2^{n^\sigma}/p(n)\), \(\deg p\le2(d-1)\), and \(K^{-2}\) factor were not found in arXiv v3 (which has Lemma 4.2, Theorem 4.3, no polynomial denominator, and \(1/(TK_{\mathrm{Fink}})\)). If needed, verify against the published IJAC version; this does not affect the \(\sigma\)-threshold or the matched-cost analysis.
2. **Global normalizing constants for GS3/Hanoi:** neither the exact Fink \(M_Z\) nor the ambient dilation \(D_H(X)\) is computed. Only \(D\ge1\), standard-generator \(M\ge2\), and finiteness are proved. Whether \(D=1\) (with additive \(O(1)\)) holds globally is OPEN for both; global \(D<1\) is REFUTED.
3. **Family-restricted matched cost:** decide whether GS3 or Hanoi3 has an all-level iterable family with effective \(P_k=O(1)\) (for GS3, inside the D69 bounded-defect 24-state language; for Hanoi, with bounded \(c\) and genuine class separation). D69's generic entropy bound and D56's finite closures do not settle this. Positive resolution gives exponential class growth (and exponential word growth for GS3); negative resolution requires a closure/density obstruction or a different class-separation mechanism.
4. **Finite-index branching subgroup search:** whether some finite-index regular branching subgroup and generating set has \(D=1\) where the ambient standard recursion has \(D>1\); no general theorem and no named example currently.
5. **Grigorchuk-type quantitative bounds:** D71's \(D\ge1.2344\) uses word-growth exponent \(0.767\); sharpening word-growth or dilation bounds for intermediate branch groups would calibrate how far \(D=1\) can be.

**One next step.** For GS3, attack the exact sparse-iterability question inside the D69 24-state defect language: construct the \(D\le2\) terminal/bounded-defect parent words at the next even scale \(L=8\) (\(m=12\)) via DFA path enumeration only (not full \(u\)-word enumeration), map them to \(G\)-classes using the D69-3 cyclic-order/conjugator code, and test whether the \(L=4\) or \(L=6\) certified \(q=3\) triples propagate to \(q=3\) parents at \(L=12/18\) with positive internal triple density. Either a propagation mechanism or an exact density-decay law inside the defect language would advance the matched-cost gate; the generic entropy bound alone cannot decide it.

---

## 7. Reproducibility

No scripts or shared docs were written. Exact Fink source was checked once at https://arxiv.org/html/1409.8222v3. The only numerical evaluation was single-line Python for \(2^{1/0.767-1}\approx1.234375\). No GAP, no heavy BFS, no parallel processes.
