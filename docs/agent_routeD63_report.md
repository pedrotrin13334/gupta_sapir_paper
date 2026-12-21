# Route D63 report: scale-invariant and finitely non-co-Hopfian groups vs D-A′ / D62-2 (2026-12-20)

Scope: focused Route D task **D63**. Read `route_recovery_plan_2026-12-20.md`, `strategic_research_frame_2026-12-20.md`, `cross_route_transfer_matrix.md`, and reports D32, D54, D59, D62. No shared docs edited; only this report written. All computation was light, single-threaded Python/SymPy/`fractions`; no GAP, no parallel agents, no heavy quotient BFS. Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESES**, **COMPUTATIONAL CERTIFICATE**, **COMPUTATIONAL**, **REFUTED**, **OPEN**.

---

## 0. Headline

**D-A′ is REFUTED**, already in the **binary finite-state level-transitive** class.

Let
\[
  B(2,\mathbb Z)=\left\{\begin{pmatrix}a&2c\\ d&e\end{pmatrix}\in \operatorname{GL}_2(\mathbb Z)\right\},
  \qquad G=B(2,\mathbb Z)\ltimes\mathbb Z^2 .
\]
Then:

1. \(G\) is finitely generated, finite-state, level-transitive on the binary rooted tree, and the action is faithful (Nekrashevych–Sidki 2004; independently, an explicit generating set has a closed **19-state** section set below).
2. **All discrete rigid stabilizers \(\operatorname{rist}_G(v)\) for non-root vertices \(v\) are trivial.** In particular \(R_0=R_1=1\).
3. \(G\) is **not virtually free** (it contains \(\mathbb Z^2\)) and **not virtually solvable** (it contains the finite-index non-virtually-solvable group \(B(2,\mathbb Z)\le\operatorname{GL}_2(\mathbb Z)\)).
4. Hence \(G\) is a counterexample to D-A′ under every finite-state/self-similar/fixed-alphabet level-transitive formulation, binary included. Since the root degree is \(2\), it also directly refutes the binary M2/trivial-rigid branch isolated in D54/D62.

The same phenomenon is visible in the simpler affine coset action of \(G_4=\operatorname{GL}_2(\mathbb Z)\ltimes\mathbb Z^2\) on the **4-ary** tree: its first-level rigid stabilizers are trivial, it is level-transitive and finite-state (15-state certificate for the standard generators), and it is non-VF/non-VS. The binary Nekrashevych–Sidki realization is the stronger statement.

This does **not** refute T: \(G\) has exponential conjugacy growth (projection to the linear part \(B(2,\mathbb Z)\) separates conjugacy classes of \((0,b)\), and the virtually free non-elementary group \(B(2,\mathbb Z)\) has exponentially many conjugacy classes).

Consequences for the gates:

- **M1 proper-\(K_i\) reduction (D62-2) is not refuted** by this example. Here \(K_0=K_1=G\), \(R_0=R_1=1\), \(Q=S\cong G\). It lies in **M2 / \(K_i=G\)**, not in the proper-\(K_i\) subcases.
- It **realizes the normal-chain obstruction** left open in D54/D62: the first self-copy \(S=\operatorname{St}_G(1)\cong G\) is normal of index \(2\), but the next iterate \(\theta^2(G)\cong (2\mathbb Z)^2\rtimes B(2,\mathbb Z)\) is **not normal** in \(G\). Moreover \(\bigcap_n\theta^n(G)=(0\times B(2,\mathbb Z))\) is **infinite**. Thus the natural \(\theta\)-chain is not a finite-intersection ambient-normal chain; the Nekrashevych–Pete scale-invariant chain uses non-normal ray stabilizers. Van Limbeek's theorem remains consistent and sharp.
- **Audit correction:** D54's parenthetical suggestion that essential freeness \(R_i=1\), self-replication \(K_i=G\), and scale-invariance make the nested \(\theta^n(G)\) have finite intersection is **REFUTED** by this group. Finite intersection of the actual chain used must be checked explicitly (as D62-2 correctly does).

Among the Nekrashevych–Pete Corollary 1.2 families, the lamplighter and Baumslag–Solitar examples are finite-state and (in the checked realizations) have trivial rigid stabilizers, but they are **virtually solvable**, so they satisfy D-A′'s conclusion. The affine non-amenable family is where D-A′ fails.

---

## 1. Exact literature verification

### 1.1 Nekrashevych–Pete, *Scale-invariant groups*

Verified via `https://arxiv.org/abs/0811.0220` and `https://ar5iv.labs.arxiv.org/html/0811.0220` (v4). Published: *Groups Geom. Dyn.* **5** (2011), no. 1, 139–167, DOI **10.4171/GGD/119**.

- **Scale-invariant definition:** a finitely generated infinite group with a nested sequence of finite-index subgroups, all isomorphic to the group, whose intersection is finite.
- **Strongly scale-invariant (Question 1.1):** there is a single injective endomorphism \(\varphi\) with \(\bigcap_n\varphi^{\circ n}(G)\) finite; Nekrashevych–Pete ask whether this forces polynomial growth.
- **Theorem 1.1 (exact structure):** let \(H\) be a countable scale-invariant group with a descending chain
  \[
    H=H_0>H_1>\cdots,\qquad [H:H_n]<\infty,\ H_n\cong H,\ \bigcap_nH_n=1,
  \]
  and let \(A\) be a countable automorphism group of \(H\) leaving all \(H_n\) invariant, acting faithfully on each \(H_n\), with \(A\ltimes H_n\cong A\ltimes H\). Then \(G:=A\ltimes H\) is scale-invariant; in fact it has a subgroup chain of finite-index copies with trivial intersection.
  The proof takes the right coset tree of \((H_n)\), acts by affine transformations \((H_nx)^{(\alpha,h)}=H_n\,\alpha(x)h\), and chooses a boundary ray with trivial stabilizer by Baire category. The \(G_n\)'s are stabilizers \(\operatorname{St}_G(H_nx_n)\cong A\ltimes H_n\), and **normality is not assumed or generally true**. The action is transitive on every level; existence of a ray with trivial stabilizer implies faithfulness.
- **Corollary 1.2 (exact examples):** the following are scale-invariant:
  1. lamplighter groups \(F\wr\mathbb Z\), \(F\) finite abelian;
  2. solvable Baumslag–Solitar groups \(\operatorname{BS}(1,m)=\langle a,b\mid bab^{-1}=a^m\rangle\), \(m>1\);
  3. \(\operatorname{GL}(\mathbb Z,d)\ltimes\mathbb Z^d\) and every subgroup \(A\ltimes\mathbb Z^d\) with \(A\le\operatorname{GL}(\mathbb Z,d)\), \(d>1\).

The three constructions use a single injective \(\psi\) on an abelian \(H=A\)-module; hence the coset-tree degrees are constant in the examples:

| family | \(H\) | \(\psi\) | \(A\) | first-level degree |
|---|---|---|---|---|
| \(F\wr\mathbb Z\) | finite-support \(F[[t]]\) | multiplication by \(t\) | \(\mathbb Z\) via \(1+t\) | \([H:H_1]=|F|\) |
| \(\operatorname{BS}(1,m)\) | \(\mathbb Z[1/m]\) additive | multiplication by \(\ell\), \(\gcd(\ell,m)=1\) | \(\mathbb Z\) via multiplication by \(m\) | \(\ell\) |
| \(A\ltimes\mathbb Z^d\) | \(\mathbb Z^d\) | multiplication by \(2\) | \(A\le\operatorname{GL}_d(\mathbb Z)\) | \(2^d\) |

The paper remarks that most of these are finite-state self-similar, and cites:
- Grigorchuk–Żuk / Grigorchuk–Nekrashevych–Sushchanskii for \(F\wr\mathbb Z\);
- Bartholdi–Šunić, *Some solvable automaton groups*, for \(\operatorname{BS}(1,m)\);
- Brunner–Sidki (1998) for the affine action on the \(2^d\)-ary tree.

### 1.2 The affine finite-state realizations (exact scope)

- **Brunner–Sidki 1998:** A. M. Brunner and S. Sidki, *The generation of \(\operatorname{GL}(n,\mathbb Z)\) by finite state automata*, Internat. J. Algebra Comput. **8** (1998), no. 1, 127–139, DOI **10.1142/S0218196798000077**. Verified metadata: \(\operatorname{GL}(n,\mathbb Z)\) embeds as a group of finite-state automorphisms of the one-rooted regular \(2^n\)-ary coset tree for \(\mathbb Z^n\). The affine/dyadic extension is also stated in Brunner's research summary.
- **Nekrashevych–Sidki 2004 (binary tree):** V. Nekrashevych and S. Sidki, *Automorphisms of the binary tree: state-closed subgroups and dynamics of \(1/2\)-endomorphisms*, LMS Lecture Note Series **311** (2004), 375–404. Exact statement as reproduced in S. Sidki's 2018 slides, Theorem 19:
  > Let \(B(n,\mathbb Z)\) be the (pre-Borel) subgroup of finite index in \(\operatorname{GL}_n(\mathbb Z)\) consisting of matrices whose entries above the main diagonal are even integers. The affine linear groups \(\mathbb Z^n\rtimes B(n,\mathbb Z)\) are realizable faithfully as transitive automata groups acting on the binary tree.
  This is also recalled in Kochloukova–Sidki, *Self-similar groups of type FP\(_n\)*, arXiv:1710.04745, §4(1), with the index-2 subgroup \(H=(2\mathbb Z\times\mathbb Z^{n-1})\rtimes B(n,\mathbb Z)\) and the virtual endomorphism
  \[
    f:H\to G,\qquad f(wb)=A(w)\,A b A^{-1},
  \]
  where for \(n=2\), \(A=\begin{pmatrix}0&1\\1/2&0\end{pmatrix}\). The paper states \(G\) is a finite-state self-similar group (an automata group).
- **Lamplighter general \(F\):** P. Silva and B. Steinberg, *On a class of automata groups generalizing lamplighter groups*, Internat. J. Algebra Comput. **15** (2005), 1213–1234: \(F\wr\mathbb Z\) is a transitive finite-state automaton group of degree \(|F|\) (degree 2 for \(F=C_2\), the Grigorchuk–Żuk action \(a=(b,a)\sigma,\ b=(b,a)\)).
- **BS(1,m):** Nekrashevych–Pete's formulas with \(m,\ell\) coprime give an \(\ell\)-ary action with \(m\) states \(s_0,\ldots,s_{m-1}\):
  \[
    (jw)^{s_i}=(mj+i\bmod\ell)\,w^{s_{\lfloor(mj+i)/\ell\rfloor}} .
  \]
  Thus \(\ell=2\) gives a binary finite-state action exactly when \(m\) is odd; for even \(m\) one needs an odd \(\ell\ge3\) (or another prime to \(m\)). For \(\ell=2\), \(m=3\), this is the binary \(\operatorname{BS}(1,3)\) action in the D38 3-state classification.

### 1.3 Van Limbeek, *Structure of normally and finitely non-co-Hopfian groups*

Verified via `https://arxiv.org/abs/1710.02179` and `https://ar5iv.labs.arxiv.org/html/1710.02179` (v4); *Groups Geom. Dyn.* **15** (2021), 465–489, DOI **10.4171/GGD/603**.

- **Theorem 1.1:** if finitely generated \(\Gamma=\Gamma_0\supsetneq\Gamma_1\supsetneq\cdots\) with each \(\Gamma_k\triangleleft\Gamma\) of finite index and \(\Gamma_k\cong\Gamma\), then for \(\Gamma_\infty=\bigcap_k\Gamma_k\), the quotient \(\Gamma/\Gamma_\infty\) is nilpotent and, modulo torsion, free abelian. No finiteness of \(\Gamma_\infty\) is assumed here.
- **Corollary 1.15:** if additionally \(\Gamma_\infty\) is finite, then \(\Gamma\) is virtually abelian.
- Normality in the **ambient** \(\Gamma\), and the whole infinite chain, are essential. A single proper finite-index subgroup isomorphic to \(\Gamma\) is only “finitely non-co-Hopfian”.

### 1.4 Hurder–Lukina–van Limbeek and Dannenberg

- **Bibliographic correction:** *Cantor dynamics of renormalizable groups*, Groups Geom. Dyn. **15** (2021), no. 4, 1449–1487, DOI **10.4171/GGD/636**, arXiv:2002.01565, is by **Steven Hurder, Olga Lukina, and Wouter van Limbeek** (not Hurder–Lukina).
- Verified definitions: a group is *finitely non-co-Hopfian* / *renormalizable* if it admits an injective endomorphism with proper finite-index image. A renormalization \(\varphi\) has a discriminant group \(\mathcal D_\varphi\); Theorem 1.1: if \(\mathcal D_\varphi\) is trivial (resp. finite), then \(\Gamma/C(\mathcal G_\varphi)\) is nilpotent (resp. virtually nilpotent). The theorem needs finite generation.
- Section 7.2 (Propositions 7.6–7.7) connects renormalizable actions to self-replicating tree groups; finite-state is not required there, and the tree action is assumed minimal/level-transitive. It does **not** assert that every self-similar group with an injective section map has finite discriminant or finite rigid stabilizers.
- **Dannenberg 2022 Stony Brook thesis** (not merely a note), Definition 3.2.3/3.2.4: if a self-similar group \(G\le\operatorname{Aut}(T_d)\) is self-replicating (transitive on the first level and \(g\mapsto g|_i\) onto \(G\) for each \(i\)) and some section map \(g\mapsto g|_k\) is **injective**, then \(G\) is finitely non-co-Hopfian (indeed the section map is an isomorphism from a finite-index subgroup onto \(G\)). Our counterexample satisfies this at both first-level branches.

---

## 2. The binary counterexample to D-A′ — detailed proof

### 2.1 The group and its finite-index subgroup

Let
\[
  B:=B(2,\mathbb Z)=\left\{\begin{pmatrix}a&2c\\ d&e\end{pmatrix}\in\operatorname{GL}_2(\mathbb Z)\right\},
  \qquad G=B\ltimes\mathbb Z^2 .
\]
Here \(B\) has index \(3\) in \(\operatorname{GL}_2(\mathbb Z)\). In fact \(B\) is generated by
\[
  u=\begin{pmatrix}1&2\\0&1\end{pmatrix},\quad
  l=\begin{pmatrix}1&0\\1&1\end{pmatrix},\quad
  s_1=\begin{pmatrix}-1&0\\0&1\end{pmatrix},\quad
  s_2=\begin{pmatrix}1&0\\0&-1\end{pmatrix}.
\]
Proof: \(u\), \(l^2\), and \(-I=s_1s_2\) generate the principal congruence subgroup \(\Gamma(2)=\ker(\operatorname{GL}_2(\mathbb Z)\to\operatorname{GL}_2(\mathbb F_2))\); \(l\) supplies the nontrivial reduction mod \(2\), so the generated group is all of \(B\).

Consequences:

- \(B\) contains a finite-index free non-elementary subgroup (since \(\operatorname{GL}_2(\mathbb Z)\) is virtually free non-elementary). Hence \(B\), and therefore \(G\), is **not virtually solvable**.
- \(G\) contains \(\mathbb Z^2\) as a subgroup. A finitely generated subgroup of a virtually free group is virtually free, and \(\mathbb Z^2\) is not; hence \(G\) is **not virtually free**.
- \(G\) is finitely generated (six generators: \(u,l,s_1,s_2\), and the two translation generators \(e_1,e_2\)).

### 2.2 The Nekrashevych–Sidki binary action

Put \(H:=\{(w,b)\in G:w_1\text{ even}\}=(2\mathbb Z\times\mathbb Z)\rtimes B\). Then \([G:H]=2\) and \(H\) is normal. Let
\[
  f:H\to G,\qquad f(w,b)=\left(Aw,\theta(b)\right),\quad
  A=\begin{pmatrix}0&1\\1/2&0\end{pmatrix},
\]
where for \(b=\begin{pmatrix}a&2c\\ d&e\end{pmatrix}\),
\[
  \theta(b)=A b A^{-1}=\begin{pmatrix}e&2d\\ c&a\end{pmatrix}.
\]
The map \(A:(2\mathbb Z\times\mathbb Z)\to\mathbb Z^2\) is a bijection:
\((2a,b)\mapsto(b,a)\), with inverse \((x,y)\mapsto(2y,x)\). The map \(\theta\) is an involutive automorphism of \(B\). Therefore
\[
  f:H\longrightarrow G \quad\text{is a group isomorphism.}
\]

Use the right transversal \(t_0=1\), \(t_1=e_1=(1,0)\) of \(H\) in \(G\). The coset-tree action is
\[
  H t_i g=H t_{i\oplus(w_1\bmod2)}\quad\text{for }g=(w,b),
\]
with sections (at input \(i\))
\[
  g_i=f\bigl(t_i g t_{i\oplus(w_1\bmod2)}^{-1}\bigr)\in G,
\]
where the argument lies in \(H\). Explicitly, if \(i'=i\oplus(w_1\bmod2)\),
\[
  g_i=\left(A\bigl(w+i e_1-i' b e_1\bigr),\ \theta(b)\right).
\]
For \(h=(w,b)\in H\) (so \(w_1\) is even), the two sections are
\[
  \pi_0(h)=f(w,b),\qquad
  \pi_1(h)=f(t_1 h t_1^{-1})=f\bigl(w+e_1-b e_1,\ b\bigr).
\]
Both are isomorphisms \(H\to G\) because \(f\) is an isomorphism and \(H\triangleleft G\).

### 2.3 Finite-state certificate: 19 states

Take the generating set
\[
  e_1,e_2,\ u,\ l,\ s_1,\ s_2
\]
and their inverses, where \(e_1=((1,0),I)\), \(e_2=((0,1),I)\). Applying the section formula recursively to all generators and inverses gives exactly the following 19 affine pairs \((w,b)\); the set is closed under both sections, proving the action is finite-state:

| linear part \(b\) | translation vectors \(w\) |
|---|---|
| \(\begin{pmatrix}-1&0\\0&1\end{pmatrix}\) | \((0,0),(1,0)\) |
| \(\begin{pmatrix}1&-2\\0&1\end{pmatrix}\) | \((0,0),(1,0),(2,0)\) |
| \(\begin{pmatrix}1&0\\-1&1\end{pmatrix}\) | \((0,0),(0,1)\) |
| \(\begin{pmatrix}1&0\\0&-1\end{pmatrix}\) | \((0,0),(0,1)\) |
| \(I\) | \((-1,0),(0,-1),(0,0),(0,1),(1,0)\) |
| \(\begin{pmatrix}1&0\\1&1\end{pmatrix}\) | \((0,-1),(0,0)\) |
| \(\begin{pmatrix}1&2\\0&1\end{pmatrix}\) | \((-2,0),(-1,0),(0,0)\) |

The counts are \(2+3+2+2+5+2+3=19\). For example \(e_1=(1,e_2)\sigma\) and \(e_2=(e_1,e_1)\). **COMPUTATIONAL CERTIFICATE**, independently matching the Nekrashevych–Sidki theorem.

### 2.4 Faithfulness and all-level transitivity

- **Faithfulness** is part of the Nekrashevych–Sidki theorem quoted above.
- **All-level transitivity** can also be proved directly. Let \(W=\mathbb Z^2\le G\) be the translation subgroup. Let \(V_n\le W\) be the stabilizer of the all-zero vertex at level \(n\). Then
  \[
    V_1=2\mathbb Z\times\mathbb Z,\qquad
    V_{n+1}=\{w\in V_1:Aw\in V_n\}.
  \]
  Induction gives
  \[
    V_{2k}=2^k\mathbb Z\times 2^k\mathbb Z,\qquad
    V_{2k+1}=2^{k+1}\mathbb Z\times 2^k\mathbb Z,
  \]
  so \([W:V_n]=2^n\), exactly the number of level-\(n\) vertices. Hence \(W\), and thus \(G\), is transitive on every level. (The finite-level check through level \(5\) performed computationally is only a calibration; this lattice computation is the all-\(n\) proof.)

### 2.5 Trivial rigid stabilizers (all vertices)

The first-level stabilizer is
\[
  S:=\operatorname{St}_G(1)=H=(2\mathbb Z\times\mathbb Z)\rtimes B.
\]
As computed in §2.2, the section maps \(\pi_0,\pi_1:S\to G\) are both **isomorphisms**. In a rooted tree,
\[
  \operatorname{rist}_G(i)=\ker(\pi_{1-i}|_S)\quad(i=0,1),
\]
because an element fixing the root and having trivial section outside branch \(i\) is exactly an element supported in branch \(i\). Thus
\[
  \operatorname{rist}_G(0)=\operatorname{rist}_G(1)=1.
\]
Every deeper rigid stabilizer is contained in the first-level rigid stabilizer of its first-level ancestor: an element supported inside a smaller subtree also fixes everything outside the larger first-level subtree. Therefore
\[
  \operatorname{rist}_G(v)=1\quad\text{for every non-root vertex }v.
\]
This is an exact discrete statement, not a finite-level observation.

### 2.6 Not virtually free or virtually solvable; conjugacy growth

Already proved in §2.1: \(G\) contains \(\mathbb Z^2\) and the non-virtually-solvable subgroup \(B\), so \(G\notin\mathrm{VF}\cup\mathrm{VS}\). Thus all D-A′ hypotheses are met and its conclusion fails: **D-A′ REFUTED**.

Nevertheless \(G\) is not a counterexample to T. For \(b\in B\), consider \((0,b)\in G\). If \((0,b)\) and \((0,b')\) are conjugate in \(G\) by \((v,c)\), then
\[
  (v,c)(0,b)(v,c)^{-1}=((I-cbc^{-1})v,\ cbc^{-1}),
\]
so \(b'=cbc^{-1}\) is \(B\)-conjugate to \(b\). Hence distinct \(B\)-conjugacy classes give distinct \(G\)-conjugacy classes of elements \((0,b)\). Word length in \(G\) is at most word length in the generating set of \(B\subset G\). Since \(B\) is virtually free non-elementary, it has exponential conjugacy growth (D3). Therefore \(G\) has exponential conjugacy growth.

### 2.7 The 4-ary affine realization (backup / geometric intuition)

If instead one uses the direct affine action of \(\operatorname{GL}_2(\mathbb Z)\ltimes\mathbb Z^2\) on \(\mathbb Z_2^2\) (identified at level \(n\) with \((\mathbb Z/2^n\mathbb Z)^2\)), the first-level vertex set is \((\mathbb F_2)^2\), so the degree is \(4=2^2\). The action \(x\mapsto Ax+v\) is faithful, and translations by \(\mathbb Z^2\) are transitive on every level. It is finite-state for standard generators \(e_1,e_2,S,T,D\): section closure has 15 states. Any nonidentity affine map \(x\mapsto Ax+v\) fixing an open ball pointwise in \(\mathbb Z_2^2\) satisfies \((A-I)2^m y=0\) for all \(y\in\mathbb Z_2^2\), hence \(A=I\) and \(v=0\); therefore all vertex rigid stabilizers are trivial. Non-VF/non-VS are as above. This gives a 4-ary counterexample without invoking \(B(2,\mathbb Z)\), though the binary N-S realization is decisive for the binary problem.

---

## 3. Testing every Nekrashevych–Pete Corollary 1.2 family against D-A′

| family | finite-state / degree | level-transitive + faithful | rigid stabilizers | VF/VS? | D-A′ status |
|---|---|---|---|---|---|
| \(F\wr\mathbb Z\), finite abelian \(F\) | degree \(|F|\); finite-state (Silva–Steinberg; degree 2 for \(F=C_2\) via \(a=(b,a)\sigma,b=(b,a)\)) | yes (coset tree; translations act transitively) | trivial in the binary \(C_2\) case (D38); no nontrivial rigid needed for conclusion | solvable, hence **VS**; exponential growth | satisfies conclusion |
| \(\operatorname{BS}(1,m)\), \(\gcd(m,\ell)=1\) | \(\ell\)-ary with \(m\) states \(s_i\); \(\ell=2\) exactly for odd \(m\) | yes; affine maps \(u\mapsto m^n u+c\) on \(\mathbb Z_\ell\), translations by \(\mathbb Z\) dense | **trivial**: fixing an open ball forces \(m^n=1\) and \(c=0\) | metabelian, **VS**; exponential growth | satisfies conclusion |
| \(A\ltimes\mathbb Z^d\), \(d\ge2\), arbitrary \(A\le\operatorname{GL}_d(\mathbb Z)\) | direct affine action degree \(2^d\); finite-state at least for \(\operatorname{GL}_d(\mathbb Z)\) (Brunner–Sidki) and for \(B(2,\mathbb Z)\); not automatic for arbitrary infinitely generated/non-automata \(A\) | faithful for integer affine action; level-transitive via translations; finite generation requires f.g. \(A\) | **trivial** in the affine \(\mathbb Z_2^d\) coordinate action (same open-ball argument); binary N-S action also trivial | if \(A\) is non-virtually-solvable (e.g. \(B(2,\mathbb Z)\)), then **neither VF nor VS** | **REFUTES D-A′** |
| Nekrashevych–Sidki binary \(B(n,\mathbb Z)\ltimes\mathbb Z^n\) | degree 2, finite-state (19 states for \(n=2\)) | yes (N–S theorem; all-level proof above) | **trivial** for \(n=2\) (\(f:H\to G\) iso) | neither VF nor VS | **REFUTES binary D-A′** |

Notes:

- For \(A\le\operatorname{GL}_d(\mathbb Z)\) finite or virtually solvable (e.g. finite \(A\), triangular \(A\)), the affine group is VS and cannot refute D-A′. Non-virtually-solvable \(A\) is essential.
- Arbitrary \(A\le\operatorname{GL}_d(\mathbb Z)\) in Nekrashevych–Pete Corollary 1.2 is only guaranteed scale-invariant abstractly; the N–S binary finite-state statement is specifically for \(B(n,\mathbb Z)\) (or subgroups with suitable finite-state generators). The counterexample uses \(A=B(2,\mathbb Z)\) and therefore falls inside the verified automata theorem.
- "Finite rigid" here is genuinely **trivial**, not infinite or merely finite-level. There is no infinite-rigid escape.

---

## 4. D62-1/D62-2 and the normal-chain obstruction

For the binary counterexample \(G=B(2,\mathbb Z)\ltimes\mathbb Z^2\):

- \(R_0=R_1=1\), \(S=\operatorname{St}_G(1)=H\), and
  \[
    K_0=K_1=\pi_i(S)=G,\qquad F=R_0R_1=1,\qquad Q=S/F=H\cong G.
  \]
- Thus it is in the **\(K_i=G\) (M2)** case, not the proper-\(K_i\) M1 case. D62-1 is consistent: \(Q\cong G\); the finite-normal exclusion D54-1/D59-1 correctly forces \(R_i=1\) since \(K_i=G\).
- The section-based injective endomorphism of D32/D54 is \(\theta:=\pi_0^{-1}=f^{-1}:G\to S\subset G\):
  \[
    \theta(x,B)=\left(A^{-1}x,\theta^{-1}(B)\right),\qquad
    A^{-1}(x_1,x_2)=(2x_2,x_1).
  \]
  It has index \(2\): \(\theta(G)=S=H\) is normal (all index-2 subgroups are normal). But
  \[
    \theta^2(G)=\theta(H)=(2\mathbb Z)^2\rtimes B.
  \]
  This subgroup is **not normal in \(G\)**: \(l=\begin{pmatrix}1&0\\1&1\end{pmatrix}\in B\), so \((0,l)\in\theta^2(G)\), while for \(t=(e_1,I)\),
  \[
    t(0,l)t^{-1}=((e_1-l e_1),\,l)=((0,-1),\,l)\notin (2\mathbb Z)^2\rtimes B.
  \]
- Iterating,
  \[
    \bigcap_{n\ge1}\theta^n(G)=\{0\}\times B,
  \]
  which is **infinite**, not finite. (Every \((0,b)\) remains because \(\theta\) preserves pure matrices; the translation coordinate must be divisible by arbitrarily high powers of \(2\), hence is zero.)
- Therefore:
  1. D54-2's conditional theorem (ambient-normal infinite chain **with finite intersection** ⇒ virtually abelian/VS) is not contradicted; rather its hypotheses fail at step \(2\) and in the intersection.
  2. The Nekrashevych–Pete scale-invariant chain for this group is formed by stabilizers of a generic boundary ray; its terms are finite-index copies of \(G\) with trivial intersection, but they are **not normal** in \(G\). Indeed, by van Limbeek, since \(G\) is not virtually abelian, no infinite descending chain of ambient-normal finite-index copies of \(G\) with finite intersection can exist.
  3. This gives an exact realization of the D62-2 normal-chain obstruction in the M2 setting: the first self-copy is normal, the iterated self-copy is not, and the intersection is infinite.

For the N–P Corollary 1.2 families, no **proper** \(K_i\cong S\) M1 pattern arises in the binary realizations checked:

- lamplighter \(C_2\wr\mathbb Z\): \(K_i=G\) (D62 calibration);
- \(\operatorname{BS}(1,3)\) binary: root stabilizer sections generate \(s_0,s_1\), hence \(G\) (verified via Schreier generators; also matches D38);
- binary \(B(2,\mathbb Z)\ltimes\mathbb Z^2\): \(K_i=G\).

So the scale-invariant/finitely-non-co-Hopfian examples do not refute D62-2 M1; the decisive counterexample is in M2.

---

## 5. Proper-\(K_i\) finite-index / m>2 two-index exploration (light computation)

D62-2's residual trivial-rigid proper \(K_i\) subcases are still not resolved by this literature. Light checks are as follows.

1. **VF constrains m to 2:** D32-1(5): if \(G\) is non-elementary VF, \(R_i=1\), and \(m=[G:K_i]<\infty\), then \(m=2\). Bellaterra realizes \(m=2\). Hence no VF \(m>2\) example can exist.
2. **Finite trivial-rigid groups also force \(m=2\):** D62-1(3) gives \(m=2|R|=2\) when \(R=0\).
3. **D58 open bireversible 4-state binary classes** (15 classes, trivial \(R(1)\) under Grigorchuk–Savchuk Prop. 3.9/3.7, group type open):
   codes
   `11996, 12029, 14075, 14199, 14291, 16307, 20987, 22011, 24429, 45786, 45910, 48018, 53722, 54746, 56140`.
   Using the exact signed-state Schreier generator construction and finite-level permutation group orders (calibration: Bellaterra gives section image index \(2\) at level \(3\); lamplighter gives index \(1\)):
   - At finite level \(3\) (section generators evaluated as level-3 tree automorphisms), **five** classes have strict index \(2\) on both branches: `16307, 24429, 48018, 53722, 56140`; the other ten are level-3 surjective.
   - At level \(4\), those same five still have strict index \(2\) on both branches; no index \(>2\) appeared.
   - Since a strict finite-level image proves \(K_i<G\) exactly, these five are exact proper-\(K_i\) examples (with trivial rigid under literature hypotheses); but their true index (2 or a larger multiple) and group type remain open. No \(m>2\) or two-index \(K_i\not\le S\) pattern is certified.
   This is **COMPUTATIONAL** finite-level evidence only; no claim of finite index in \(G\) is inferred from the level indices.
4. **Ternary / Stage 3–4 open proper-\(K\) classes:** D62 found 69 exact proper minimal-2 ternary open classes and 69 all-proper D60 bireversible classes, none with finite-rigid/non-VF/VS certified. They remain open.

**Exact open residual:** construct or rule out a binary finite-state level-transitive \(G\) with trivial rigid stabilizers, proper finite-index \(K_i\), and \(G\) non-VF/non-VS; in particular the \(m>2\) trivial-rigid subcases \(K_i\le S\) (proper finite-index self-copy of \(S\)) and \(K_i\not\le S\) (two indices \(m\) and \(2\) inside \(Q\)), plus the \(m=2\) non-Bellaterra/non-VS possibility. None is supplied by the scale-invariant/non-co-Hopfian literature at present.

---

## 6. Adversarial audit

1. **No circularity in the refutation.** The group \(G=B(2,\mathbb Z)\ltimes\mathbb Z^2\) is finitely generated, finite-state on a binary tree (19-state exact section closure; N–S theorem confirms faithfulness), level-transitive (all-\(n\) lattice proof), and has trivial discrete rigid stabilizers (section maps are isomorphisms). It is non-VF (contains \(\mathbb Z^2\)) and non-VS (contains \(B\supset\) free subgroup). All D-A′ hypotheses are met. This is not a finite-level coincidence.
2. **Binary vs \(2^d\)-ary vs arbitrary A.** The N–S theorem is specifically for \(B(n,\mathbb Z)\) and the binary tree. The direct affine action of \(A\ltimes\mathbb Z^d\) has degree \(2^d\), not binary. We used the correct subgroup \(B(2,\mathbb Z)\); full \(\operatorname{GL}_2(\mathbb Z)\) has matrices with odd upper entry, so its direct \(A\le\operatorname{GL}_2(\mathbb Z)\) scale-invariant action is 4-ary, while N–S's binary construction uses the even-upper-entry subgroup. Both are valid; the binary one is decisive.
3. **Finite-state vs self-similar.** N–P says "most examples are finite-state"; their general self-similarity alone is insufficient. We verified finite state by exact 19-state closure and by the N–S theorem, not merely self-similarity. Arbitrary countable \(A\le\operatorname{GL}_d(\mathbb Z)\) may not be finitely generated or finite-state; we do not assert otherwise.
4. **Faithfulness, residual finiteness, level-transitivity.** Faithfulness is part of the N–S theorem; the action is on finite quotients, so \(G\) is residually finite. Level-transitivity is proved for all levels via \([W:V_n]=2^n\); finite level-5 checks were diagnostic only.
5. **Rigid stabilizers: discrete vs finite-level.** The proof that \(R_i=1\) uses injectivity of the exact section isomorphisms on \(S\); it is not a finite-level absence claim. Compared with Bellaterra (D32/D54: discrete rigid trivial but finite-level \(R_n\ne1\) through \(n=10\)), here the all-level structure is controlled directly.
6. **Audit of D54-2 finite-intersection wording.** D54's statement that \(R_i=1\), \(K_i=G\), and scale-invariance force the nested \(\theta^n(G)\) to have finite intersection is false for this \(G\): the intersection is \(B\cong\{0\}\times B\), infinite. Scale-invariance supplies *some* finite-intersection chain (N–P generic-ray stabilizers), not the natural \(\theta\)-chain. D62-2 already states the finite-intersection condition explicitly and is unaffected; future uses of D54-2 must do the same.
7. **Normality audit.** Index-2 subgroups are normal, so one might misread this as a normal self-copy chain. The second iterate is not normal; conjugation by the translation \(e_1\) moves it outside \((2\mathbb Z)^2\rtimes B\). Van Limbeek's theorem requires normality of every term in the ambient group; one normal step is insufficient.
8. **Hurder–Lukina–van Limbeek scope.** Their finite-discriminant theorem is about a renormalization of the group and the quotient by the contraction kernel; it does not say that every self-replicating finite-state tree group has trivial rigid stabilizers or finite discriminant. No such inference is used. Also corrected author list (three authors, including van Limbeek).
9. **Dannenberg citation.** It is a 2022 Stony Brook thesis. Its criterion (self-replicating + injective section map ⇒ finitely non-co-Hopfian) is consistent with our example and highlights why finite-state/self-similar alone does not prevent the affine construction.
10. **Caps/diagnostics.** The finite-state closure is exhaustive, not capped: all sections of six generators and their inverses lie in the displayed 19-state set. The level-3/4 index computations used exact finite permutation groups (SymPy) and are labelled computational; no all-\(n\) infinite-index claim is inferred. The level-transitivity calibration through level 5 was superseded by the all-\(n\) proof.
11. **T not refuted.** Projection to the linear part separates conjugacy classes \((0,b)\); \(B\) virtually free non-elementary has exponential conjugacy growth. Thus this counterexample to D-A′ is class-exponential and does not touch T. This is important: D-A′ is false, but the Route-D universal strategy must be repaired, not abandoned as a route to T.

---

## 7. Cross-route implications, exact open remainder, next step

### Cross-route implications

- **Universal gate D-A′ must be withdrawn as stated**, including its binary/trivial-rigid/M2 subcase. Any Route A/B/C/D argument that invokes D-A′ to split off finite-rigid groups must handle the new affine class \(B(2,\mathbb Z)\ltimes\mathbb Z^2\) (and its finite-index/semidirect relatives). Fortunately this class has exponential conjugacy growth via its virtually free linear quotient, so a modified Route D can split “scale-invariant affine/virtually-free-by-abelian” from the rest.
- **D62-1 (finite-normal quotient reduction \(Q=S/(R_0R_1)\)) is untouched** and correctly identifies the counterexample: \(Q=S\cong G\), \(K_i=G\). The failure of D-A′ is not a failure of the Goursat reduction; it is a false structural conclusion about the abstract quotient/group.
- **D62-2 (proper-\(K_i\) M1) and its normal-chain criterion remain open/valid.** The counterexample realizes the M2 normal-chain obstruction and shows why the ambient-normal + finite-intersection hypotheses cannot be dropped. D54-2 should be cited only with finite intersection explicit.
- **Van Limbeek/Hurder–Lukina–van Limbeek/Dannenberg** are useful diagnostics (normal chains force virtual abelianity; injective self-replication gives finite non-co-Hopfianity), but none can prove D-A′: the affine group itself is finitely non-co-Hopfian and has trivial rigid stabilizers.
- **Route B/C:** the explicit 19-state binary group and its 15-state 4-ary sibling are new exact finite-state testbeds. They also warn that “finite-state + small finite quotient at low levels + trivial rigid” does not force VF/VS; however, their 6-state/19-state size lies outside the completed ≤4-state binary sweeps, so those sweeps remain valid (and their finite-rigid classifications do not contradict this finding).

### Exact open remainder

1. **Repair Route D's structural gate:** replace D-A′ by a property that excludes the affine scale-invariant groups or classifies them. Candidate ingredients suggested by this example: finitely co-Hopfian (or no finite-index self-copy), non-scale-invariant, absence of infinite virtually-free quotient with abelian kernel, or a direct theorem that finite-rigid non-VF/non-VS groups built from self-replications have exponential conjugacy growth. This is the new core gate.
2. **M1 proper-\(K_i\) D62-2:** still open: the finite-index trivial-rigid \(m=2\) non-VF case, \(m>2\) self-copy/two-index pattern, and infinite-index \(K_i\); the five D58 bireversible candidates with exact finite-level index \(2\) (`16307, 24429, 48018, 53722, 56140`) are concrete testbeds, as are D62's ternary proper-\(K_i\) classes.
3. **D54-2 normal chain:** exact conditional statement with finite intersection remains; no unconditional normality can be inferred in the M2 case (shown false here).
4. **L1 profinite rigid lifting:** separate, still open; the new affine binary action has trivial discrete rigid and is a useful addition to Bellaterra-type finite-level tests.
5. **Strongly scale-invariant:** our group is scale-invariant via a non-normal trivial-intersection chain; the natural \(\theta\)-chain has infinite intersection. No claim about strong scale-invariance of this group or N–P Question 1.1 is made.

### Next step

Use the newly refuted D-A′ as a pivot: (i) record the exact counterexample \(B(2,\mathbb Z)\ltimes\mathbb Z^2\) in the shared ledger/matrix and revise Route D to split off the affine/scale-invariant class; (ii) prove exponential conjugacy growth for the full affine class \(A\ltimes\mathbb Z^d\) with non-virtually-solvable \(A\) using the same virtually-free quotient projection, so it is harmless for T despite refuting D-A′; (iii) continue D62-2 on the five exact proper-\(K_i\) 4-state bireversible testbeds and the remaining M1 obstruction.
