# Route D67 report: p-Basilica kernel-ball entropy and the p-ary `H_lift` obstruction

Date: 2026-12-21. Scope: universal Route C gate C-MH1' (kernel-ball entropy saturation / `H_lift`) for p-Basilica/Basilica congruence quotients, reusing C31/C35/C37/C38 and the p-Basilica literature. No shared docs edited.

Status labels: **PROVED** / **VERIFIED LITERATURE** / **PROVED UNDER HYPOTHESES** / **COMPUTATIONAL CERTIFICATE** / **DIAGNOSTIC** / **OPEN** / **REFUTED (of a proof step, not of the target)**.

Convention warning. This report uses the p-Basilica convention of Di Domenico-Fernandez-Alcober-Noce-Thillaisundaram:
\[
a=(1,\ldots,1,b),\qquad b=(1,\ldots,1,a)\sigma,\qquad
\sigma=(0\,1\cdots p-1).
\tag{0}
\]
At \(p=2\) this swaps the names \(a,b\) relative to C22/C31/C35/C38, where the binary Basilica was written \(a=(1,b)\sigma,\ b=(1,a)\). All word norms are symmetric and unchanged by the swap; the C35/C38 quantities \(L_n,C_n,\beta_n\) match the quantities \(L_n,C_n,\mu_n\) below. The exponent homomorphisms are
\[
\pi=(\alpha,\beta):G\longrightarrow Z^2,\qquad
\alpha(a)=1,\ \alpha(b)=0,\qquad \beta(a)=0,\ \beta(b)=1 .
\tag{1}
\]

## 1. Headline

1. **Literature audit (VERIFIED LITERATURE).** The arXiv/journal statements of the p-Basilica paper are confirmed: weak regular branching over \(G'\), \(\operatorname{Rist}_G(n)=\operatorname{St}_G(n)'\) (\(n\ge2\)), \(\psi_n(\operatorname{St}_G(n)')=(G')^{p^n}\), exact quotient orders and abelianisations, the layer formula for \(\operatorname{St}_{G'}(n)\), contraction \(\lambda=2/3,C=L=1\), and the precise p-CSP/CSP/weak-CSP separation. None of these gives a word-length or diameter estimate in \(\operatorname{St}_G(n)\) or in \(K_n\); in particular they do not give kernel-ball mass.
2. **Exact p-ary kernel structure (PROVED, D67-1--D67-3).** The C35-4 recursion generalises exactly:
   \[
   r_n=\begin{cases}
   p\,r_{n-1},&n\ \text{even},\\
   p\,r_{n-1}-(p-1),&n\ \text{odd},
   \end{cases}
   \qquad r_1=1,
   \tag{2}
   \]
   so \(K_n\cong(C_p)^{r_n}\) is elementary abelian for every \(n\ge1\) (with the appropriate interpretation at \(n=1\)), and \(r_n\sim \frac{p}{p+1}p^{n-1}\). The exact section image is determined by equality of first-level \(\alpha\)-classes.
3. **All-p `B'` kernel lower bound in the visible-section branch (PROVED, D67-4).** If \(w\in G'\cap K_n\) has a root section with nonzero \(\beta\), then
   \[
   |w|_G\ge C_n:=2p^{\lfloor(n-1)/2\rfloor}+2 .
   \tag{3}
   \]
   This generalises C35-1 to all primes and also works at odd primes without the binary parity-specific equality case.
4. **Sharp reduction of `H_lift` and a new multi-support obstruction (PROVED reduction, OPEN target).** For \(p=2\), C35's induction works with the one-coordinate hypothesis `H_lift` alone. For every prime \(p\ge3\), the old comparison \(2C_{n-1}\ge C_n\) fails eventually (already at \(n=3\) for \(p\ge5\), and at \(n=5\) for \(p=3\)). Consequently, for \(p\ge3\) a second, separate input is required: a lower bound for lifts with **at least two** nontrivial \(G'\)-sections. With `H_lift` plus this multi-support bound one gets \(\mu_n\ge C_n\) for all \(n\), hence \(\lambda_n=p^{\lfloor(n-1)/2\rfloor}\) for all \(n\).
5. **Kernel-ball equivalence (PROVED, D67-6).** C35-5 generalises with radius scale \(p^{n-1}\): up to a constant factor in the radius, subexponential ball deficit (H2-o) is equivalent to
   \[
   -\log_p q_n(Cp^{n-1})=o(p^{n-1}),\qquad
   q_n(s):=\frac{|K_n\cap B_s(G_n)|}{|K_n|},
   \tag{4}
   \]
   equivalently \(\log_p|K_n\cap B_{Cp^{n-1}}|=r_n-o(p^{n-1})\). No proof or refutation was obtained.
6. **Exact finite certificates (COMPUTATIONAL CERTIFICATE).**
   - \(p=3\), full quotient \(G_3\) of order \(3^{11}=177147\): \(\lambda_3=3\), \(\mu_3=C_3=8\), diameter \(24\), and kernel-ball fractions \(59/2187\) at radius \(9\), \(1475/2187\) at radius \(18\).
   - \(p=3\), depth-5 meet-in-the-middle over all reduced words of length \(\le20\): no word of length \(\le18\) lies in \(G'\cap K_5\) modulo level-5 abelianisation; exactly 40 words of length \(20\) occur, all conjugate/cyclic versions of \([a,b^9]\) and all of one-coordinate root support. Hence \(\mu_5=C_5=20\) and `H_lift` holds at level \(5\) for \(p=3\).
   - \(p=5\): no \(G'\) word of length \(\le10\) lies in \(K_3\); \([a,b^5]\) has length \(12=C_3\). Hence `H_lift` and the \(G'\) threshold hold at level \(3\) for \(p=5\).
   These are finite-level certificates only, not asymptotic claims.
7. **C-MH2a independence.** C37's centralizer subgroup \(C_n^N\) is not \(K_n\) (at \(n=4\), \(|K_4\cap C_4^N|=16\), while both have order 64 and are distinct). Kernel saturation does not imply the C-MH2a centralizer-coset ball access, and no combination closes C-MH2a. The only cross-route transfer is methodological (section-lifting distortion); see §8.

## 2. Literature audit

### 2.1 Sources verified

- E. Di Domenico, G. A. Fernandez-Alcober, M. Noce, A. Thillaisundaram, **"p-Basilica groups"**, *Mediterranean Journal of Mathematics* **19** (2022), article 275, DOI `10.1007/s00009-022-02187-z`; arXiv `2105.12443`, HTML at `https://ar5iv.labs.arxiv.org/html/2105.12443`.
- E. Di Domenico, PhD thesis, University of Trento (`iris.unitn.it`): repeats the order/formula and contraction statements.
- D. D'Angeli, E. Rodaro, **"Non-closed products in branch and weakly branch groups"**, arXiv `2611.14127`: Lemma 5.1 proves finite generation of \(B_p'\) using the \(2p-1\) commutators
  \[
  [a,b^p],\qquad [a,b^r],\qquad [a,b^{r-p}]\quad(1\le r<p).
  \tag{5}
  \]
  This is an algebraic finite-generation statement; it contains no word-length lower bound for \(K_n\) or \(H_{\rm lift}\).
- K. Rajeev / Petschick-Rajeev, arXiv `2103.05452` (*On the Basilica operation*): layer stabiliser formulas and Hausdorff dimensions for iterated Basilica operations, not metric bounds for p-Basilica kernels. No kernel-ball theorem found.
- Bernhardt-Niemeyer-Rober-Wollenhaupt, arXiv `2107.04645`: conjugacy/centraliser structure in wreath products, no contribution to kernel-ball entropy. Fink, arXiv `1409.8222`: branch-group conjugacy lower bounds only, irrelevant to ball entropy.

No diameter or word-length theorem for \(\operatorname{St}_G(n)\) or \(G_n\) of p-Basilica/Basilica was found. Bradford's uniform diameter bounds concern Grigorchuk and Gupta-Sidki branch groups, not the weakly branch p-Basilica groups.

### 2.2 Exact statements used

For every prime \(p\), with \(\beta(m)=\lceil m/2\rceil\) as in the paper:

1. **Orders / abelianisations (Theorem 4.4).**
   \[
   |a\operatorname{St}_G(n)|=p^{\lceil(n-1)/2\rceil},\qquad
   |b\operatorname{St}_G(n)|=p^{\lceil n/2\rceil},
   \tag{6}
   \]
   \[
   |G_n:G_n'|=p^n,\qquad
   G_n/G_n'\cong C_{p^{\lceil(n-1)/2\rceil}}\times C_{p^{\lceil n/2\rceil}},
   \qquad G/G'\cong Z^2.
   \tag{7}
   \]
   Hence
   \[
   \Lambda_n:=\pi(\operatorname{St}_G(n))
   =p^{\lceil(n-1)/2\rceil}Z\times p^{\lceil n/2\rceil}Z.
   \tag{8}
   \]
2. **Congruence quotient orders (Theorem C).** For \(n=2m+e\), \(e\in\{0,1\}\),
   \[
   d_n:=\log_p|G:\operatorname{St}_G(n)|
   =\frac{p^{n+1}-p^{1+e}}{p^2-1}+m+e.
   \tag{9}
   \]
3. **Weak regular branching / rigid stabilisers (Theorem 3.5, Theorem 4.7).** With \(A=\langle a\rangle^G\) and \(B=\langle b\rangle^G\), \(\operatorname{Rist}_G(1)=A\), \(\psi(A)=B^p\), and
   \[
   \psi(\operatorname{St}_G(1)')=(G')^p,\qquad
   \psi_n(\operatorname{St}_G(n)')=(G')^{p^n}\quad(n\ge1),
   \tag{10}
   \]
   \[
   \operatorname{Rist}_G(n)=\operatorname{St}_G(n)'\quad(n\ge2).
   \tag{11}
   \]
4. **Layer stabiliser formula (Lemma 4.8).** With
   \[
   C=\{(b^{i_1},\ldots,b^{i_p}):i_1+\cdots+i_p=0\},
   \tag{12}
   \]
   one has
   \[
   \psi(\operatorname{St}_{G'}(n))
   =\bigl(\operatorname{St}_{G'}(n-1)\times\cdots\times
   \operatorname{St}_{G'}(n-1)\bigr)C^{p^{\lceil(n-1)/2\rceil}}.
   \tag{13}
   \]
   For a tuple \((1,\ldots,1,u)\) with \(u\in G'\), the \(C\)-component is trivial, so (13) reduces to \(u\in\operatorname{St}_{G'}(n-1)\): it is a membership identity, with no metric content.
5. **Contraction (Theorem 3.8).** The group is contracting for \(\{a^{\pm1},b^{\pm1}\}\) with \(\lambda=2/3,\ C=L=1\), and
   \[
   \ell_2(g)\le \frac23|g|+1\qquad(g\in G).
   \tag{14}
   \]
   For odd \(p\), the positive semigroup generated by \(a,b\) is free (Section 6.1 of the ar5iv text), giving exponential word growth.
6. **CSP statements.** \(G\) has the **p-CSP** (Theorem 5.3): every normal subgroup of \(p\)-power index contains some \(\operatorname{St}_G(n)\). It does **not** have the full CSP, because \(G/G'\cong Z^2\) while every congruence quotient \(G/\operatorname{St}_G(n)\) is a finite \(p\)-group. It does **not** have the weak CSP (Theorem 5.4): taking \(q\ne p\) and \(N=\langle a^q,b^q,[a,b]^q\rangle\gamma_3(G)\), one has \(G/N\cong H_3(q)\), and no \(\operatorname{St}_G(n)'\) is contained in \(N\). In particular, "p-CSP" is not "CSP" and does not assert that every finite quotient factors through a congruence quotient.
7. **Heisenberg quotients (Theorem 4.10, Corollary 4.11).** \(G/\gamma_3(G)\cong H_3(Z)\), \(G'/G''\cong Z^{2p-1}\), \(\gamma_3(G)/G''\cong Z^{2p-2}\). Lemma 4.9 gives a lower bound \(p^{\lceil(n-1)/2\rceil}\) for the order of \([a,b]\) modulo \(\gamma_3(G)\operatorname{St}_{G'}(n)\). These are algebraic quotient facts, not word-length bounds.

## 3. Exact p-ary kernel structure and section constraints

### 3.1 Theorem D67-1 (exact first-level section image) -- PROVED

For \(g\in\operatorname{St}_G(1)\), write its first-level sections as \((g_0,\ldots,g_{p-1})\in G^p\). Then
\[
\psi(\operatorname{St}_G(1))
=\{(g_0,\ldots,g_{p-1})\in G^p:\alpha(g_0)=\cdots=\alpha(g_{p-1})\}.
\tag{15}
\]
Moreover, for every \(g\in\operatorname{St}_G(1)\),
\[
\sum_{i=0}^{p-1}\alpha(g_i)=\beta(g),\qquad
\sum_{i=0}^{p-1}\beta(g_i)=\alpha(g).
\tag{16}
\]

Proof. The inclusion \(\subseteq\) in (15) is checked on the generators of \(\operatorname{St}_G(1)\): \(\psi(a)=(1,\ldots,1,b)\) (all coordinate \(\alpha\)'s are 0), and \(\psi(b^p)=(a,\ldots,a)\) (all coordinate \(\alpha\)'s are 1); conjugates by powers of \(b\) and products preserve equality. The same generators verify (16), and both sides of (16) are homomorphisms on \(\operatorname{St}_G(1)\).

Conversely, let \(g_i\in G\) have \(\alpha(g_i)=t\) for all \(i\). Since \(G/\!/ \langle\!\langle b\rangle\!\rangle\cong Z\) generated by \(a\), the normal closure of \(b\) is \(\ker\alpha\). The tuples \(\psi(a)\) and its conjugates by elements of \(\operatorname{St}_G(1)\) place arbitrary conjugates of \(b\) in any chosen coordinate while acting trivially in the others; coordinate projections of \(\operatorname{St}_G(1)\) onto \(G\) are surjective because they contain \(b\) (from \(a\)) and \(a\) (from \(b^p\)). Hence every tuple \((k_0,\ldots,k_{p-1})\) with \(k_i\in\ker\alpha\) lies in \(\psi(\operatorname{St}_G(1))\). For general \(t\), multiply by \(\psi(b^p)^t=(a^t,\ldots,a^t)\) and apply this to \(g_i a^{-t}\in\ker\alpha\). QED.

In particular, for \(w\in G'\cap\operatorname{St}_G(1)\) with root sections \(u_i\), equations (15)-(16) specialize to
\[
\alpha(u_0)=\cdots=\alpha(u_{p-1})=0,\qquad
\sum_{i=0}^{p-1}\beta(u_i)=0.
\tag{17}
\]

### 3.2 Theorem D67-2 (all-p kernel recursion) -- PROVED

Put \(K_n=\operatorname{St}_G(n-1)/\operatorname{St}_G(n)\) for \(n\ge1\) (with \(K_1=G/\operatorname{St}_G(1)\)) and \(r_n=\log_p|K_n|\). Then \(K_n\) is elementary abelian for every \(n\ge1\), and for \(n\ge2\),
\[
\psi(K_n)\cong
\begin{cases}
K_{n-1}^{\,p},&n\ \text{even},\\[1mm]
\{(x_0,\ldots,x_{p-1})\in K_{n-1}^{\,p}:\
\bar\alpha(x_0)=\cdots=\bar\alpha(x_{p-1})\},&n\ \text{odd},
\end{cases}
\tag{18}
\]
where for odd \(n\) the map \(\bar\alpha:K_{n-1}\to C_p\) is the nonzero class induced by \(\alpha\). Consequently
\[
r_1=1,\qquad
r_n=\begin{cases}
p\,r_{n-1},&n\ \text{even},\\
p\,r_{n-1}-(p-1),&n\ \text{odd},
\end{cases}
\tag{19}
\]
and
\[
r_{2m}=\frac{p(p^{2m-1}+1)}{p+1},\qquad
r_{2m+1}=\frac{p(p^{2m}-1)}{p+1}+1.
\tag{20}
\]
Asymptotically \(r_n\sim \frac{p}{p+1}p^{n-1}\), while \(d_n\sim \frac{p^2}{p^2-1}p^{n-1}\).

Proof. An element \(g\in\operatorname{St}_G(n-1)\) fixes level \(n-1\), so its sections \(u_i\in\operatorname{St}_G(n-2)\). It lies in \(\operatorname{St}_G(n)\) exactly when every \(u_i\in\operatorname{St}_G(n-1)\). By (15), the \(u_i\) must have equal \(\alpha\); in the quotient \(K_{n-1}=\operatorname{St}_G(n-2)/\operatorname{St}_G(n-1)\) this becomes equality modulo
\(\alpha(\operatorname{St}_G(n-1))=p^{\lceil(n-2)/2\rceil}Z\).
Since \(\alpha(\operatorname{St}_G(n-2))=p^{\lceil(n-3)/2\rceil}Z\), the quotient is trivial for \(n=2k\) and has order \(p\) for \(n=2k+1\). This yields (18). Base \(K_1\cong C_p\); inductively \(K_n\) is a subgroup of \(K_{n-1}^p\) defined by a linear equation, hence elementary abelian. Counting gives (19), and solving gives (20). (One also has the direct check \(r_n=d_n-d_{n-1}\) from (9), agreeing with (20).) QED.

This recovers C35-4 at \(p=2\): \(r_n=2r_{n-1}\) for \(n\) even and \(2r_{n-1}-1\) for \(n\) odd.

### 3.3 Commutation with rigid stabilisers -- PROVED

Since \(\operatorname{Rist}_G(n-1)=\operatorname{St}_G(n-1)'\) for \(n-1\ge2\), and \(\operatorname{Rist}_G(n-1)\le\operatorname{St}_G(n)\) (the rigid stabiliser at level \(n-1\) acts, in each vertex below level \(n-1\), by \(A\subseteq\operatorname{St}_G(1)\)), one has \(\operatorname{St}_G(n-1)'\le\operatorname{St}_G(n)\). Hence \(K_n\) is abelian already from the rigid-stabiliser identity. The induced images of \(\operatorname{Rist}_G(n-2)\) lie in \(K_n\) and commute there with all of \(K_n\) because \(K_n\) is abelian. This commutativity is purely algebraic and gives no estimate on word balls.

## 4. C-MH1' in p-Basilica: exact target and reduction

Define
\[
L_n:=p^{\lfloor(n-1)/2\rfloor},\qquad
C_n:=2L_n+2,
\tag{21}
\]
and
\[
\lambda_n:=\min\{|w|_G:1\ne w\in K_n\},
\qquad
\mu_n:=\min\{|w|_G:1\ne w\in G'\cap K_n\},
\tag{22}
\]
where \(K_n\) elements are represented by words in the infinite group \(G\). At \(p=2\), \(\lambda_n,\mu_n,C_n\) coincide with C35's \(\lambda_n,\beta_n,C_n\) (the generator swap does not change the word norm).

### 4.1 Lemma D67-3 (visible abelianisation) -- PROVED

Let \(1\ne w\in K_n\).
1. If \(\pi(w)\notin\Lambda_n\), then \(|w|_G\ge L_n\).
2. If \(0\ne\pi(w)\in\Lambda_n\), then \(|w|_G\ge L_n\).
3. Explicit kernel words of length \(L_n\) exist: \(a^{p^{\lfloor(n-1)/2\rfloor}}\) for \(n=2k\), and \(b^{p^{(n-1)/2}}\) for \(n=2k+1\), lie in \(K_n\setminus\{1\}\).

Proof. Every letter changes exactly one of \(\alpha,\beta\) by \(\pm1\), so \(|w|_G\ge|\alpha(w)|+|\beta(w)|\). Use (8). At \(n=2k\), \(\Lambda_{2k-1}\) requires \(\alpha\in p^{k-1}Z,\beta\in p^kZ\) and \(\Lambda_{2k}\) requires both in \(p^kZ\); a class outside \(\Lambda_{2k}\) forces \(|\alpha|\ge p^{k-1}=L_{2k}\). At \(n=2k+1\), the new condition is \(\beta\in p^{k+1}Z\), forcing \(|\beta|\ge p^k=L_{2k+1}\). A nonzero element of \(\Lambda_n\) has \(|\alpha|+|\beta|\ge\min(\alpha\Lambda_n,\beta\Lambda_n)\ge L_n\) (strictly larger at even levels). The power words follow from (6) and (7). QED.

Thus, once \(\mu_n>L_n\) for all \(n\), one gets \(\lambda_n=L_n\) for all \(n\).

### 4.2 Lemma D67-4 (nonzero-\(\beta\) section branch) -- PROVED for all primes

Let \(n\ge3\) and \(w\in G'\cap K_n\). Suppose that for the root sections \(u_0,\ldots,u_{p-1}\in\operatorname{St}_G(n-2)\) at least one \(\beta(u_i)\) is nonzero. Then
\[
|w|_G\ge C_n=2p^{\lfloor(n-1)/2\rfloor}+2.
\tag{23}
\]
(For \(n=2\) one has \(\mu_2=4=C_2\) directly.)

Proof. By (17), \(\alpha(u_i)=0\) and \(\sum_i\beta(u_i)=0\). Since \(u_i\in\operatorname{St}_G(n-2)\) and \(\beta(\operatorname{St}_G(n-2))=p^{\lceil(n-2)/2\rceil}Z\), every nonzero \(\beta(u_i)\) has absolute value at least
\[
q_n:=p^{\lceil(n-2)/2\rceil}
=\begin{cases}p^{k-1},&n=2k,\\ p^k,&n=2k+1.\end{cases}
\]
Because the \(\beta(u_i)\) sum to zero, at least two are nonzero, so
\[
|w|_G\ge\sum_i|u_i|_G\ge\sum_i|\beta(u_i)|\ge 2q_n=C_n-2.
\tag{24}
\]
Also \(|w|_G\) is even: modulo 2 every letter contributes 1 to \(\alpha+\beta\), so \(|w|_G\equiv\alpha(w)+\beta(w)\equiv0\pmod2\). It remains to exclude equality \(|w|=2q_n\).

If equality held in (24), exactly two sections would be nontrivial, with \(\beta=\pm q_n\), and each would satisfy \(|u_i|=q_n=|\beta(u_i)|\). Any shortest word for such \(u_i\) must use only \(b^{\pm1}\) with no cancellation, so \(u_i=b^{\pm q_n}\). Similarly equality in the section inequality \(|w|\ge\sum_i|u_i|\) forces the raw first-level section words of \(w\) to have total length \(2q_n\) and to be pure \(b^{\pm q_n}\) in those two coordinates, empty in the others. Since only \(a^{\pm1}\) letters contribute \(b^{\pm1}\) to first-level raw sections, a shortest word for \(w\) would use only \(a^{\pm1}\), and being reduced would be \(a^m\) with \(m=\alpha(w)\). But \(w\in G'\) forces \(\alpha(w)=0\), hence \(m=0\) and \(w=1\), contradiction. Thus \(|w|>2q_n\), and evenness gives \(|w|\ge2q_n+2=C_n\). QED.

This is the all-p version of C35-1. The binary proof used the fact that exactly two coordinates exist; the argument above works for every \(p\) because the vanishing sum forces at least two nonzero \(\beta\)-coordinates.

### 4.3 What remains: one-coordinate and multi-support lifts

Suppose now \(w\in G'\cap K_n\) and all root sections satisfy \(\alpha(u_i)=\beta(u_i)=0\), i.e. \(u_i\in G'\). Since \(w\in\operatorname{St}_G(n-1)\setminus\operatorname{St}_G(n)\), at least one \(u_i\) is a nonidentity element of \(G'\cap K_{n-1}\).

Define for odd \(m\ge3\):
- **(H1)\(_m\) (one-coordinate lift):** if \(w\in G'\cap K_m\) has exactly one nontrivial root section, then \(|w|_G\ge C_m\).
- **(H2)\(_m\) (multi-support lift):** if \(w\in G'\cap K_m\) has at least two nontrivial root sections, then \(|w|_G\ge C_m\).

These are the p-ary forms of C35's `H_lift`; `H1` is the direct one-coordinate statement. Note that `H1`+`H2` say \(\mu_m\ge C_m\) at odd levels through the root-section dichotomy (together with D67-4).

### 4.4 Theorem D67-5 (conditional all-`n` exact `lambda_n`) -- PROVED UNDER HYPOTHESES

Assume `(H1)` and `(H2)` for every odd \(m\ge3\). Then
\[
\mu_n\ge C_n=2p^{\lfloor(n-1)/2\rfloor}+2\quad(n\ge2),
\tag{25}
\]
and hence
\[
\lambda_n=L_n=p^{\lfloor(n-1)/2\rfloor}\quad(n\ge2).
\tag{26}
\]

Proof. Base \(\mu_2\ge4=C_2\) (a nonidentity \(G'\)-word has even length and no reduced length-2 word has \(\pi=0\)). Suppose a counterexample to (25) exists, and choose a nonidentity \(w\in G'\cap K_n\) with \(|w|<C_n\) minimizing the pair \((|w|,n)\) lexicographically. Put \(u_i\) for its root sections.

If some \(\beta(u_i)\ne0\), D67-4 gives \(|w|\ge C_n\), contradiction. Hence all \(u_i\in G'\). Let \(r\) be the number of nontrivial \(u_i\ge1\). At least one, say \(u_0\), lies in \(K_{n-1}\).

If \(n\) is even, then \(C_{n-1}=C_n\). The element \(u_0\) cannot have \(|u_0|<C_{n-1}\): if so, \(u_0\) is a counterexample at level \(n-1\), and either \(|u_0|<|w|\) or \(|u_0|=|w|\) with \(n-1<n\), contradicting the choice of \((|w|,n)\). Thus \(|w|\ge|u_0|\ge C_{n-1}=C_n\), contradiction.

Now let \(n\) be odd. If \(r=1\), `(H1)` gives \(|w|\ge C_n\), contradiction. If \(r\ge2\), `(H2)` gives \(|w|\ge C_n\), again contradiction. (The binary proof needed only the numerical fact that \(r\ge2\) implies \(|w|\ge2C_{n-1}\ge C_n\); see §4.5 below.) Therefore (25) holds. Then for any \(1\ne w\in K_n\): if \(\pi(w)\ne0\), Lemma D67-3 gives \(|w|\ge L_n\); if \(\pi(w)=0\), (25) gives \(|w|\ge C_n>L_n\). Together with the explicit power words of Lemma D67-3, \(\lambda_n=L_n\). QED.

### 4.5 Why the binary induction does not extend to \(p\ge3\) -- REFUTED STEP

In the \(r\ge2\) case, pure section subadditivity gives \(|w|\ge rC_{n-1}\ge2C_{n-1}\). The binary C35 proof used \(2C_{n-1}\ge C_n\). Here
\[
C_{2k}=2p^{k-1}+2,\qquad C_{2k+1}=2p^k+2,
\tag{27}
\]
so for odd \(n=2k+1\),
\[
2C_{n-1}\ge C_n
\quad\Longleftrightarrow\quad
2\ge (p-2)p^{k-1}.
\tag{28}
\]
This holds for \(p=2\) (all \(k\)), and for \(p=3,k=1\) only. It fails for \(p=3,k\ge2\) (already at \(n=5\): \(2C_4=16<20=C_5\)), and for every \(p\ge5\) already at \(k=1\) (e.g. \(p=5,n=3\): \(2C_2=8<12=C_3\)). Hence for all odd primes the proof based only on `H1` and subadditivity fails. In particular, an argument for \(p\ge9\) cannot be a specialization of the binary comparison; it must control multi-support lifts or exploit additional structure.

The multi-support case is not a vacuous formality: a tuple of two arbitrary \(G'\)-sections is allowed by (15) (both have \(\alpha=0\)), and \(\psi(G')=(G')^p\rtimes C\) (Theorem 4.1) allows arbitrary \(G'\)-sections. The missing point is purely metric: bounding the shortest word realizing a tuple of at least two nontrivial deep \(G'\)-sections.

## 5. Kernel-ball entropy saturation for p-Basilica

### 5.1 Proposition D67-6 (p-ary C35-5) -- PROVED

Let \(G_n=G/\operatorname{St}_G(n)\), \(K_n=\ker(G_n\to G_{n-1})\), \(R\ge s\ge0\), and
\[
q_n(s):=\frac{|K_n\cap B_s(G_n)|}{|K_n|},\qquad
f_n(R):=\frac{|B_R(G_n)|}{|G_n|}.
\tag{29}
\]
Then
\[
f_n(R+s)\ge f_{n-1}(R)\,q_n(s),\qquad
f_n(R)\le f_{n-1}(R)\,q_n(2R)\le q_n(2R).
\tag{30}
\]
Taking \(R_n=Cp^n\) and \(s=(p-1)Cp^{n-1}\), iteration gives
\[
f_n(Cp^n)\ge f_m(Cp^m)
\prod_{k=m+1}^{n}q_k\bigl(C(p-1)p^{k-1}\bigr).
\tag{31}
\]
Consequently:
- **Sufficient for H2-o:** if for some \(C'>0\),
  \[
  -\log_p q_k(C'p^{k-1})=o(p^{k-1}),
  \tag{32}
  \]
  then (31) gives \(f_n(Cp^n)\ge 2^{-o(p^n)}=e^{-o(p^n)}\), i.e. H2-o along the geometric radius scale \(p^n\).
- **Sufficient for constant-fraction H2:** if the deficits \(\delta_k:=-\log_p q_k(C'p^{k-1})\) satisfy \(\sum_k\delta_k<\infty\), then \(f_n(Cp^n)\ge\theta>0\).
- **Necessary:** H2-o at radius \(Cp^n\) implies via (30)
  \[
  -\log_p q_n(2Cp^n)=o(p^n).
  \tag{33}
  \]
  Since \(2Cp^n\) and \(p^{n-1}\) are within a constant factor \(2Cp\), this is equivalent to (32) up to changing \(C'\).
- **Exact saturation form:** (32) is equivalent to
  \[
  \log_p|K_n\cap B_{C'p^{n-1}}(G_n)|
  =r_n-o(p^{n-1}).
  \tag{34}
  \]

Thus, up to a constant factor in the radius, H2-o for p-Basilica is equivalent to the kernel-ball entropy saturation (34). For constant-fraction H2 one needs the stronger summable-deficit condition.

### 5.2 What the p-Basilica algebra does and does not supply

- \(\operatorname{St}_G(n-1)'\le\operatorname{St}_G(n)\) (from (11)) gives exact abelianity of \(K_n\), and (18)-(20) give its exact rank and recursive coordinates. These are the algebraic inputs needed to define \(q_n\).
- The identities \(\psi_n(\operatorname{St}_G(n)')=(G')^{p^n}\) and \(\operatorname{Rist}_G(n)=\operatorname{St}_G(n)'\) are membership/order statements. They do not bound the shortest word for a tuple of sections. In particular, for a one-coordinate tuple \((1,\ldots,1,u)\), the layer formula (13) is automatically satisfied whenever \(u\in\operatorname{St}_{G'}(n-1)\); it gives no lower bound on the ambient word length.
- The p-CSP theorem says every normal \(p\)-power quotient factors through a level stabiliser; it is a statement about normal subgroups, not about balls. The failure of weak CSP uses the non-\(p\) quotient \(H_3(q)\) and does not obstruct any \(p\)-quotient ball estimate.
- Contraction (14) gives upper bounds on section lengths of a given word; it is in the wrong direction to lower-bound \(|K_n\cap B_R|\). Iterating contraction gives, for a kernel element with a deep nonidentity section, only \(|w|\ge\frac32(\lambda_{n-2}-1)\), which grows like \(p^{(n-3)/2}\), far below \(p^{n-1}\) and also below \(C_n\) for \(p>2\).
- No diameter theorem for \(G_n\) is available. Small-level exact BFS (including binary \(G_5\) diameter \(36\), comparable to \(2^5\)) is compatible with diameter \(O(p^n)\), but there is no all-\(n\) proof; if such a bound held, (34) would follow immediately by taking the constant large enough.

## 6. Finite exact certificates

All computations were single-threaded, exact, and bounded; they are certificates/diagnostics at fixed small \(p,n\), not asymptotic statements.

### 6.1 p=3 full quotient at depth 3 -- COMPUTATIONAL CERTIFICATE

Exact BFS on the depth-3 permutation action (\(27\) leaves; generators \(a,b,a^{-1},b^{-1}\)):

- order \(3^{11}=177147\), matching (9) for \(p=3,n=3\);
- diameter \(24\);
- \(|K_3|=3^7=2187\);
- \(\lambda_3=3=L_3\) (pure \(b^3/B^3\));
- among elements whose finite-level abelianisation is zero, the first nonidentity at distance \(8\); exact words of length \(8\) with \(\alpha=\beta=0\) in \(K_3\) exist (e.g. \(a b^3 A B^3=[a,b^3]\)), so \(\mu_3=C_3=8\). All 16 exact length-8 candidates found by reduced-word DFS have one nontrivial root section.
- kernel-ball counts:
  \[
  |K_3\cap B_9|=59,\qquad
  |K_3\cap B_{18}|=1475,\qquad
  |K_3\cap B_{24}|=2187,
  \tag{35}
  \]
  giving fractions \(0.02698\) and \(0.67444\) at radii \(p^{n-1}=9\) and \(2p^{n-1}=18\). The full kernel is reached at radius \(24<3p^{n-1}\). This is consistent with saturation at a small constant multiple of \(p^{n-1}\), but the quotient is tiny.

### 6.2 p=3 depth-5 MITM search -- COMPUTATIONAL CERTIFICATE

Reduced words in \(G\) of length \(\le20\) were split into two halves of length \(\le10\) (118096 reduced halves, hashed by their exact depth-4 action and abelianisation modulo the level-5 orders \(3^2,3^3\)). A pair was retained only if its concatenation fixed depth 4 and lay in the level-5 abelianisation kernel; every candidate was checked on the exact depth-5 action (243 leaves).

- No candidate of length \(\le18\) satisfied the level-4-fixing and abelianisation conditions.
- Exactly 40 reduced words of length \(20\) occurred; all have exactly one nontrivial first-level section, and all are cyclic/conjugate versions of
  \[
  [a,b^9]=a b^9 A B^9
  \tag{36}
  \]
  (displayed length \(2+2\cdot9=20\)).
- Since a genuine \(w\in G'\) would in particular lie in the finite-level abelianisation kernel, this certifies no \(w\in G'\cap K_5\) of length \(\le18\); parity of genuine \(G'\)-words excludes \(19\); (36) supplies length \(20\). Hence
  \[
  \mu_5=C_5=20,\qquad \text{and `H1` holds at }m=5\text{ for }p=3.
  \tag{37}
  \]

This search does not examine the full quotient \(G_5\) and cannot rule out a shorter word at another level.

### 6.3 p=5 small-level certificates -- COMPUTATIONAL CERTIFICATE / DIAGNOSTIC

- Exact BFS on depth 2 (25 leaves) gives \(|G_2|=5^6=15625\) (matching (9)), diameter \(15\), \(|K_2|=5^5=3125\), minimum kernel length \(1\). Kernel-ball counts \(|K_2\cap B_5|=41\), \(|K_2\cap B_{10}|=1197\), \(|K_2\cap B_{15}|=3125\) (fractions \(0.01312,0.38304,1\)).
- Exhaustive DFS over all reduced words of even length \(\le10\) with exact abelianisation zero modulo the level-3 orders \(5,25\): no nonidentity word fixes depth 2. Since genuine \(G'\)-words are even, no \(G'\cap K_3\) word has length \(\le10\) or \(11\); and
  \[
  [a,b^5]=a b^5 A B^5
  \tag{38}
  \]
  has length \(12=C_3\), so \(\mu_3=C_3=12\) and `H1` holds at \(m=3\) for \(p=5\).
- These are diagnostics/certificates only; \(p\ge5,n\ge5\) remains untested and the full quotient \(G_3\) for \(p=5\) has order \(5^{27}\), far beyond light computation.

### 6.4 Binary comparison data

At \(p=2\), C35/C38 already certify \(\mu_n=C_n\) for \(n\le8\) (values \(4,6,6,10,10,18,18\)), C38's contraction gives \(\mu_{10}\ge26,\mu_{11}\ge32\), and exact \(\lambda_{11}=\lambda_{12}=32\). C22's exact \(G_5\) BFS gives diameter \(36\) and \(|B_{32}(G_5)|/|G_5|=0.99938\). These finite data show no contradiction to the suspected saturation, but they do not prove it.

## 7. Sharp obstruction and exact open remainder

### 7.1 What is now reduced

- The nonzero-\(\beta\) root-section branch is settled for all primes by D67-4.
- Visible abelianisation classes are settled for all primes by D67-3.
- Therefore, assuming the odd-level one-coordinate and multi-support bounds `H1`+`H2`, the exact all-\(n\) formula \(\lambda_n=L_n\) follows (Theorem D67-5).
- For \(p=2\), `H2` is redundant because \(2C_{n-1}\ge C_n\), recovering C35's conditional theorem.
- For every odd prime \(p\), `H2` is genuinely needed in the binary-style induction; see (28).

### 7.2 Exact missing inequalities

The minimal unresolved statement for the `lambda`/`H_lift` half of C-MH1' is either of the following equivalent-form targets:

1. **One-coordinate lifts.** For every odd \(m=2k+1\):
   - \(p=2\): \(m\ge9\) (binary `H_lift`; current target \(C_9=34\)).
   - \(p=3\): \(m\ge7\) (levels \(3,5\) certified here).
   - \(p\ge5\): \(m\ge5\) (level \(3\) certified at \(p=5\); other odd primes not computed).
   Claim: every \(w\in G'\cap K_m\) with exactly one nontrivial root section satisfies \(|w|_G\ge 2p^k+2\).
2. **Multi-support lifts.** For all odd \(m=2k+1\) satisfying \(2\ge(p-2)p^{k-1}\) fails, i.e. all \(p\ge5,k\ge1\) and \(p=3,k\ge2\): every \(w\in G'\cap K_m\) with at least two nontrivial root sections satisfies \(|w|_G\ge 2p^k+2\).

Equivalently, one may aim directly at \(\mu_m\ge 2p^{\lfloor(m-1)/2\rfloor}+2\) for all \(m\ge2\). No counterexample was found; no all-\(n\) proof was found. The binary naive section-distortion inequality \(|w|\ge p(|u|-2)+2\) is already false at \(p=2\) (C35's length-12 one-coordinate lift with section length \(8\)), so any proof must use the **level lower bound** on \(u\), not merely \(|u|\).

### 7.3 Kernel-ball entropy saturation

The exact open target is (34):
\[
\exists\,C>0:\qquad
\log_p|K_n\cap B_{Cp^{n-1}}(G_n)|
=r_n-o(p^{n-1}).
\tag{39}
\]
Equivalently \(q_n(Cp^{n-1})=p^{-o(p^{n-1})}\). For constant-fraction H2 one needs the stronger summable deficits \(\sum_n-\log_p q_n(Cp^{n-1})<\infty\). No proof or refutation was obtained.

Known:
- exact K_n rank and recursion (Theorem D67-2);
- equivalence with H2-o (Proposition D67-6);
- finite-level ball fractions (35), all small and consistent with a constant-radius saturation;
- no known implication between (39) and `H1`/`H2`: they are two separate metric access statements. A single short lift does not control entropy, and entropy saturation does not force a sharp minimal length at one fixed level.

### 7.4 Why no p>=9 shortcut emerged

The threshold \(p\ge9\) does not improve the binary comparison; (28) is already false for every \(p\ge5\) at \(n=3\) and worsens with \(k\). Contraction (14) also has fixed factor \(2/3\), while the p-ary shell scale grows like \(p^{k}\); iterated contraction is weakest exactly for large \(p\). Thus any proof for \(p\ge9\) must be genuinely p-ary: either a multi-support section-lift inequality, a root-cycle counting argument, or a kernel-ball entropy construction. No such argument was found.

## 8. Relation to C-MH2a and proposed transfer-matrix update

C-MH1' and C-MH2a remain independent:

- C-MH2a uses \(C_n^N=C_{N_n}(A_n)\le N_n\) (C37). C37 already certified at \(n=4\) that \(K_4\) and \(C_4^N\) are distinct elementary abelian subgroups of order \(64\) with \(|K_4\cap C_4^N|=16\). Hence even exact knowledge of \(K_n\) balls would not give centralizer-coset balls.
- C37-2 requires mean lifted-word length \(\le(1-\eta)2^n\) for all elements of a leaf subset \(S_n\subseteq A_n\subset C_n^N\). This is an upper-bound/mean construction, whereas C-MH1' needs lower-bound/sharp section distortion (`H_lift`) and kernel-ball mass. No implication runs either way with what is proved here.
- The only shared resource is methodological: the p-ary section-image identity (15) and the root-cycle/lift-distortion phenomenon. If a multi-support upper/lower lift theorem were proved, it might inform the mean-lift budgets of C37-2, but no such bound was obtained. Therefore D67 is route-local to C-MH1'.
- Proposed cross-route matrix entry (for later integration, not edited here):
  "D67 p-Basilica K_n recursion + H1/H2 obstruction: exact \(r_n\), \(K_n\cong(C_p)^{r_n}\), visible/\(\beta\)-branch lower bounds all \(p\), p-ary kernel-ball criterion \(q_n(Cp^{n-1})\); warns that the binary \(2C_{n-1}\ge C_n\) comparison fails for \(p\ge3\) and that p-CSP/weak-CSP give no metric bound; C-MH2a remains independent since \(K_n\ne C_n^N\)."

## 9. Adversarial audit

1. **Generator convention.** At \(p=2\) formula (0) swaps \(a,b\) relative to C22/C31/C35/C38. The exponent coordinate called \(\alpha\) here is the exponent of the paper's root-fixing generator \(a\); in the binary reports this is \(\beta_{\rm ours}\) (or conversely). Equations (8), (18), (20) were checked against C22/C35 after the swap: \(r_2=2,r_3=3,r_4=6,r_5=11,\ldots\) at \(p=2\) match C35/C22. No comparison mixes the two conventions.
2. **p-CSP vs CSP vs weak CSP.** The paper proves only the p-CSP (normal \(p\)-power quotients); full CSP fails because \(G/G'\cong Z^2\) while congruence quotients are \(p\)-groups; weak CSP fails via \(H_3(q)\), \(q\ne p\). None is used as a metric statement.
3. **"Kernel ball" vs full ball.** \(q_n\) normalizes by \(|K_n|\), not \(|G_n|\); \(f_n\) normalizes by \(|G_n|\). The equivalences (30)-(34) were derived with these normalizations and constant factors; H2-o is subexponential deficit, not constant-fraction H2.
4. **Finite abelianisation checks.** A finite-quotient check "abelianisation zero modulo level \(n\)" only proves membership in \(G'\operatorname{St}_G(n)\), not in the infinite \(G'\). Such checks are used only for **lower bounds** (a genuine \(G'\)-word would be in the finite kernel, so absence rules it out), and claimed witnesses are displayed as words with exact exponent sums \((\alpha,\beta)=(0,0)\). The p=3 full BFS count 729 is a finite-level kernel count, not claimed to be \((G'\cap K_3)/\) in the infinite group, although in this small case exact witnesses give the same minimum.
5. **Computations are bounded.** The p=3 depth-3 BFS visits the whole quotient \(177147\). The p=3 depth-5 MITM only rules out lengths \(\le18\); it does not bound \(\mu_5\) via lower levels alone; the length-20 witnesses give the matching upper bound. The p=5 DFS only covers lengths \(\le10\) at depth 3. None of these is an asymptotic argument.
6. **Comparison failure.** The step \(2C_{n-1}\ge C_n\) is refuted only as a proof step for \(p\ge3\), not as a statement about the true value of \(\mu_n\). The response was to isolate `(H2)`, not to claim `H_lift` false.
7. **Naive section distortion.** The inequality \(|w|\ge p(|u|-2)+2\) for arbitrary sections is not asserted; it is explicitly falsified at \(p=2\) by C35's length-12 word with section length 8. Conditional proofs use minimal-counterexample level bounds, not arbitrary section lengths.
8. **Contraction constant.** The p-Basilica paper's contraction is \(\lambda=2/3,C=L=1\), applied at level 2; it holds for every prime \(p\), including odd. It does not supply any kernel-ball lower count.
9. **Rigid stabilisers.** \(\operatorname{St}_G(n)'=\operatorname{Rist}_G(n)\) is used only to infer commutativity/rigid images in \(K_n\); no unproved metric identification with rigid stabilisers is made.
10. **C-MH2a independence.** The C37 \(n=4\) intersection check is cited as a finite diagnostic; no all-\(n\) claim that \(K_n\cap C_n^N\) stays proper is needed for the independence conclusion, because the defining objects and target inequalities are different.

## 10. Exact open remainder and next step

- **Open (C-MH1' \(\lambda\)/H_lift):** prove `(H1)` and `(H2)` (or directly \(\mu_n\ge C_n\)) for all odd levels not yet certified. Current certificates: \(p=2\) through level 8/11; \(p=3\) levels 3 and 5; \(p=5\) level 3. Exact missing inequalities are displayed in §7.2.
- **Open (C-MH1' kernel saturation):** prove or refute (39), or the stronger summable-deficit condition for constant-fraction H2. No obstruction to (39) was found.
- **Next focused step (suggested):** attack `(H2)` first via the root-cycle/commutator normal form. The p=5 level-5 case has target \(C_5=52\) while \(2C_4=24\), so it is the sharpest small test of whether a non-commutator word can lift two \(G'\)-sections below target. A structured depth-4 meet-in-the-middle for length \(<52\) is too large for a full free-word sweep, but restricting to words that fix the root and whose raw section abelianisations satisfy (17) could sharply prune it; alternatively use the Heisenberg/deeper derived quotient plus the known finite generators (5) to bound the minimal length of multi-support lifts. A counterexample there would refute \(\mu_n\ge C_n\) for \(p\ge5\); a proof pattern could then be checked against \(p=3,n=5\) (where the exact MITM search already certifies no counterexample).

## Sources

- [p-Basilica groups, arXiv:2105.12443 (ar5iv HTML)](https://ar5iv.labs.arxiv.org/html/2105.12443)
- [p-Basilica Groups, Mediterranean Journal of Mathematics 19 (2022) 275, DOI 10.1007/s00009-022-02187-z](https://link.springer.com/article/10.1007/s00009-022-02187-z)
- [Elena Di Domenico PhD thesis, University of Trento](https://iris.unitn.it/retrieve/e3835199-a079-72ef-e053-3705fe0ad821/PhD%20thesis_Elena%20Di%20Domenico.pdf)
- [Non-closed products in branch and weakly branch groups, arXiv:2611.14127](https://arxiv.org/abs/2611.14127)
- [Petschick-Rajeev, On the Basilica Operation, arXiv:2103.05452](https://ar5iv.labs.arxiv.org/html/2103.05452)
