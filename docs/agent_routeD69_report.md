# Route D69 report: GS3 exact conjugator code, K-parent diagnostics, and a burst-defect entropy obstruction (2026-12-21)

Scope: focused Route D task on universal gate **D-C′ / U2 (GS3)**. Read `docs/route_recovery_plan_2026-12-20.md` (U2, Route D), `docs/strategic_research_frame_2026-12-20.md`, `docs/cross_route_transfer_matrix.md`, `docs/proof_ledger.md` rows D53/D56/D65, reports D53, D56, D65; D62/D63/D64/D66 context as cited below. No shared doc edited; only this report written. Light single-threaded exact Python under `/tmp/d69` (no GAP, no parallel processes, no literature fetch this tick; literature status taken from the tick brief and ledger).

Labels: **PROVED**, **PROVED UNDER LITERATURE HYPOTHESIS**, **COMPUTATIONAL**, **COMPUTATIONAL CERTIFICATE**, **REFUTED**, **OPEN**.

Conventions: $G=\mathrm{GS3}=\langle a,t\rangle$ with $a=(1,1,1)\sigma$, $\sigma=(0\,1\,2)$, $t=(a,a^{-1},t)$, $a^3=t^3=1$, left action $g(xv)=\rho_g(x)g_x(v)$. Write $A=a^{-1}$, $T=t^{-1}$. Free-product model $F=C_3*C_3$ in $a,t$; $\psi:\mathrm{St}_G(1)\to G^3$ is the first-level section map and $L=\psi(\mathrm{St}_G(1))$. Abelianization coordinate $v(w)=(x,y)\in G^{ab}\cong\mathbb F_3^2$ ($a\mapsto(1,0)$, $t\mapsto(0,1)$). The GS3 section code $W_3\le(\mathbb F_3^2)^3$ of D53-3 has the three constraints
$$x_1+2y_1+x_2+y_2=0,\qquad y_0+2y_1+x_2=0,\qquad x_0+y_1+2y_2=0. \tag{D69.1}$$
$|W_3|=27$, $[G^3:L]=3^{6-3}=27$ under the D53-3 regular-branch hypothesis.

---

## 0. Executive summary

1. **Exact class-level lift condition audited (PROVED under D53-3 literature hypothesis).** For GS3 the root image is the abelian group $C_3$, the root generator $a$ has trivial sections, and every element $h\in G$ (any root permutation) has section tuple in $L$. Hence there is **no coset shift** for root-rotating conjugators: the conjugator code is $W_3$ for every root permutation. Root-fixing $g,g'$ are $G$-conjugate iff some cyclic rotation $\pi\in C_3$ and conjugators $h_0,h_1,h_2\in G$ satisfy $g'_{\pi(i)}=h_i g_i h_i^{-1}$ and $(v(h_0),v(h_1),v(h_2))\in W_3$. Consequences: (i) $G$-conjugacy preserves the **cyclically ordered** child-class triple up to cyclic rotation (not merely the unordered multiset); (ii) for a fixed child class triple there are at most $|G^3/L|=27$ parent classes, indexed by $(G^{ab})^3/W_3\cong C_3^3$; (iii) root$(\rho(G))=C_3$ contains no transpositions, so transposed parents with the same unordered multiset are non-conjugate (exhibited conditionally on D53-3).
2. **Three lifting notions separated, with counterexamples.** (a) free-product cyclic class lifting overcounts $G$-classes (at $L=6$, 24 free-product cyclic classes occupy 18 $G_3$-conjugacy classes; 4 of the 10 $K_6$-collision pairs are non-conjugate already in $G_3$); (b) $K_n$-value lifting is safe for distinctness (distinct $K_n$ implies distinct $G$-class) but coarse: 14 $K_3$ values on the 24 $L=6$ classes, and the 112 valid $L=6$ triples yield only 32 distinct child $K_3$-multisets / parent $K_4$-values; (c) actual $G$-class lifting requires both the section code $W_3$ and the conjugator code/cyclic order. Exact $G$ relations exist early: $(at)^5=(TA)^4$ ($10=8$) is PROVED, and there are 368 exact equality classes among reduced words of length $\le 12$.
3. **Exact $L=4,6$ finite diagnostics (COMPUTATIONAL CERTIFICATES).** $L=4$: 10 classes, all distinct $G_3$-classes; 6 valid unordered triples, all with parent reduced length exactly $12=3L$ (no shorter parent); all 6 parent $K_3$ values distinct; D56-1 root/multiset formula verified with 0/6 mismatches for $n=1..4$. $L=6$: 24 classes, 18 $G_3$-classes; 112 valid unordered triples, all with parent length exactly $18=3L$ (1664 parent words); all 112 selected parents distinct in $G_4$ (hence distinct in $G$); only 22 $G_3$-conjugacy classes occupied (14 collision groups); certified 18-class subset gives 36 valid triples.
4. **New structural lemma (PROVED).** In a free-product reduced root-fixing word with $m$ $t/T$ syllables and symbolic section reduced lengths $l_0,l_1,l_2$, one has $l_0+l_1+l_2\le 2m+1$, hence in $G$ word metric
   $$|w|_G\ge \ell(s_0)+\ell(s_1)+\ell(s_2)-2$$
   for every $w\in\mathrm{St}_G(1)$ with sections $s_i$ ($\ell$ = minimal $G$-word length). Proof uses the unique reduced $u$-word in $\mathrm{St}_F(1)=\langle u_0,u_1,u_2\rangle$, $u_i=a^it a^{-i}$, and isolated $t$-positions in each of the three coordinate raw words. Consequences: equal child length $L$ forces parent length $\ge 3L-2$ (all $L$), and $\ge 3L-1$ for even $L$; matched $q=3$ is sharp, with $q<3$ impossible asymptotically. Equality/near-equality is rigid: writing $D=2m+1-\sum l_i\ge0$, one has $D=Z+R$ (terminal/interior zero $a$-blocks plus cascades); in the free-product model for even $L$ and parent length $\le 3L$, necessarily $m=3L/2$, $D=1$, and the unique defect is a terminal zero $a$-block (in $G$ the same holds unless an $L\leftrightarrow L+1$ relation makes a section free length $L+1$, giving $D=0$; excluded at $L=4,6$).
5. **Defect DFA and entropy obstruction (PROVED with exact rational/charpoly certificate).** The defect-free $u$-word language has a 24-state DFA with Perron growth $\rho=1+\sqrt5\approx3.2361$ (exact charpoly factorization; integer vector $4A_0v\le13v$ certifies $\rho\le 13/4$). Words of length $m$ with $D\le D_{\max}$ number at most $O((m+1)^{D_{\max}}\rho^m)$. Therefore the number of $q=3$ liftable triples of length-$L$ free-product cyclic classes with any fixed additive overhead $C_0$ is at most $O_{C_0}(\mathrm{poly}(L)\,\rho^{3L/2})$, so their fraction among all length-$L$ triples decays like $O_{C_0}(\mathrm{poly}(L)\,( (1+\sqrt5)^{3/2}/8)^L)=O_{C_0}(\mathrm{poly}(L)\,0.7277^L)\to0$. An absolute version holds in $G$: the number of liftable unordered triples of $G$-classes of common minimal length $L$ is at most $O_{C_0}(\mathrm{poly}(L)\,5.821^L)$. This extends D56-7 from cancellation-free Hanoi to **all** minimal GS3 parents, but (as in D56) it does not by itself rule out an exponentially sparse self-selected iterative family.
6. **No positive structural family found; U2 remains OPEN.** Diagonal lifts are structurally explained by cubes $g^3$ of root-rotating elements (their three sections are conjugate to the cycle product $C(g)$), but give only diagonal triples (rank one). Odd-$L$ exceptional families with $R=3L-2$ exist ($L=1,3,5,\dots$) but for $L\ge3$ their odd-length sections are not cyclically reduced and do not lift length-$L$ classes. GS3 word growth remains OPEN (Bartholdi v3); a D53-2 $q=3$ family would prove exponential word growth of GS3, so no claim of exponential or intermediate growth is made.

---

## 1. Exact class-level lift condition for GS3

### 1.1 Conjugator code has no coset shift (PROVED under D53-3)

**Lemma D69-1.** Assume D53-3a: $L=\psi(\mathrm{St}_G(1))$ is the full preimage of $W_3$ in $G^3$.
1. For every $h\in G$ with any root permutation $\rho_h\in C_3$, its section tuple $(h_0,h_1,h_2)$ lies in $L$, i.e. $(v(h_0),v(h_1),v(h_2))\in W_3$.
2. Let $g,g'\in\mathrm{St}_G(1)$ have section tuples $(g_0,g_1,g_2)$ and $(g'_0,g'_1,g'_2)$. Then $g,g'$ are conjugate in $G$ iff there exist a cyclic rotation $\pi\in C_3=\{\mathrm{id},\sigma,\sigma^2\}$ and $h_0,h_1,h_2\in G$ such that
   $$g'_{\pi(i)}=h_i g_i h_i^{-1}\quad(i=0,1,2),\qquad (v(h_0),v(h_1),v(h_2))\in W_3. \tag{D69.2}$$
   In particular, if $g,g'$ are conjugate then the **cyclically ordered** triple of child $G$-classes of $g$ is carried to that of $g'$ by a cyclic rotation.

*Proof.* (1) Write $h=a^k \ell$ with $k\in\{0,1,2\}$ and $\ell\in\mathrm{St}_G(1)$ (since $\rho_h=\sigma^k$). The element $a^k$ has trivial sections (definition of $a$), so $(a^k\ell)_x=(a^k)_{\rho_\ell(x)}\ell_x=\ell_x$; hence $(h_0,h_1,h_2)\in L$. (2) If $g'=hgh^{-1}$ with root permutation $\pi=\rho_h$, D53-1a gives $g'_{\pi(i)}=h_i g_i h_i^{-1}$; (1) gives the code. Conversely such data define $h=(\pi;h_0,h_1,h_2)\in\mathrm{Aut}(T_3)$; the tuple lies in $L=\psi(\mathrm{St}_G(1))$, so $h\in G$, and the section formula gives $g'=hgh^{-1}$. $\square$

**Corollary D69-1a (cyclic order and finite parent multiplicity).** Fix an ordered child class triple $(A_0,A_1,A_2)$ whose abelianization vector lies in $W_3$. The set of $G$-classes of root-fixing parents with these ordered sections is the orbit of one such parent under $G^3/L\cong(\mathbb F_3^2)^3/W_3\cong C_3^3$; it has cardinality at most $27$. Transposing two coordinates is not realized by $\rho(G)=C_3$ and is not achieved by a root-fixing conjugator. Consequently the unordered child-class multiset of D56-1(1) is a valid necessary invariant but is **not complete**: it must be refined to the cyclically ordered triple up to cyclic rotation, plus the conjugator code (D69.2).

**Counterexample (PROVED under D53-3).** Take three pairwise non-conjugate elements $A,B,C\in G'$ with $v=0$; explicit certified choices are $A=\texttt{ATATAT}$, $B=\texttt{AtAtAt}$, $C=\texttt{TaTaTa}$, which lie in distinct $G_3$-conjugacy classes (hence distinct $G$-classes). Both triples $(A,B,C)$ and $(C,B,A)$ have abelianization vector $0\in W_3$, so by D53-3 there exist unique root-fixing $w=\psi^{-1}(A,B,C)$ and $w'=\psi^{-1}(C,B,A)$. They have the same unordered child-class multiset, but by D69.2 no cyclic rotation carries $(A,B,C)$ to $(C,B,A)$ and the classes are pairwise distinct, so $w,w'$ are non-conjugate in $G$. This **refutes** "unordered multiset determines a parent class in $G$".

**Conjugator-code example.** The tuple $(a,1,1)$ has abelianization vector $((1,0),(0,0),(0,0))\notin W_3$ (check (D69.1): $x_0+y_1+2y_2=1$). Hence no element $h\in G$ has sections $(a,1,1)$, and the obvious one-coordinate replacement $t\mapsto a t a^{-1}$ cannot be realized by conjugating the first coordinate by $a$; it changes the parent class unless a compensating conjugator tuple in $W_3$ exists. This is exactly the extra condition missing from the existence-only code check in D56-2.

### 1.2 The three lifting notions: precise differences

Let $\mathcal C$ be the set of reduced words of length $L$ (even $L$: all are cyclically reduced in $F=C_3*C_3$).

- **(a) Free-product cyclic class lifting.** Child objects are cyclic conjugacy classes in $F$ (D56 §3.1): rotations of reduced words, no $G$-relations, arbitrary free-product conjugacy. A triple lifts if some parent $F$-word with reduced length $\le 3L+C_0$ has section words in the three cyclic classes.
  - *Differs from (c) by overcounting classes*: $F$-classes can merge in $G$. At $L=6$, of the 24 free-product cyclic classes, 6 pairs are already conjugate in $G_3$ (so at most 18 $G$-classes among them; see §2). Exact $G$ relations start below length 10: $(at)^5=(TA)^4$ PROVED in §2.1.
  - *Differs by metric*: free-product length can exceed minimal $G$ length (relations shorten); conversely a free-product conjugate has length $>L$.
- **(b) $K_n$-value lifting.** Child objects are distinct values of the actual finite-depth cycle-product invariant $K_n$ (D53-1, full cycle products, D41-compliant). Distinct $K_n$ values imply non-conjugate elements, so distinct child $K_n$-multisets give distinct parent $K_{n+1}$-values (D56-1a). It is **safe but coarse**:
  - Equal $K_n$ does not imply conjugacy. Among the $L=6$ classes, four pairs share actual $K_5$ and $K_6$ (computed at depth 6/7) but are non-conjugate already in $G_3$: $(\texttt{ATATAT},\texttt{TaTaTa})$, $(\texttt{ATATAt},\texttt{TaTata})$, $(\texttt{ATAtAt},\texttt{Tatata})$, $(\texttt{AtAtAt},\texttt{atatat})$ (COMPUTATIONAL CERTIFICATE, $G_3$ conjugacy; see §2.2).
  - Parent $K_{n+1}$ depends only on the child $K_n$-multiset, so it is blind to the up to 27 conjugator-coset parent classes of D69-1a.
  - On the 112 valid $L=6$ triples, only 32 distinct child $K_3$-multisets occur, giving only 32 parent $K_4$-values (vs 112 class triples).
- **(c) Actual $G$-class lifting with conjugator code.** Child objects are $G$-conjugacy classes of minimal length $L$. A triple $(\mathcal A,\mathcal B,\mathcal C)$ is $(3,C_0)$-liftable iff there are representatives $a\in\mathcal A,b\in\mathcal B,c\in\mathcal C$ with $(v(a),v(b),v(c))\in W_3$ (depending only on the classes) and a root-fixing parent $w\in G$ of length $\le 3L+C_0$ with $(a,b,c)$ (up to cyclic rotation) as sections. Distinct child class multisets give non-conjugate parents by D56-1(1); same-multiset parent classes are governed by D69.1. Our exact enumeration in §2 uses this notion (with completeness justified by the relation audit).

Thus (a)$\Rightarrow$(c) only after merging/identifying $F$-classes and replacing $F$-length by $G$-length; (b) is a coarser quotient of (c) adequate for lower-bound distinctness but overcounting nothing; and (c) requires the cyclically ordered triple and the $W_3$ conjugator code for exact parent counts.

---

## 2. Small exact diagnostics for GS3 at $L=4$ and $L=6$

All computations are exact, single-threaded, in `/tmp/d69`; "valid triple" means realized by a root-fixing free-product reduced parent word of reduced length $r\le 3L$ with all three symbolic section reduced words of length exactly $L$. The $L=8$ case was not enumerated: the minimal even-$L$ parent $u$-word length is $3L/2=12$ (25.2M $u$-words), not genuinely small; §3 replaces it by an exact regular-language analysis.

### 2.1 Exact $G$-relations affecting the free-product model

**PROVED relation:** $\texttt{(at)^5=(TA)^4}$ in $G$, i.e. $\texttt{atatatatat}$ (length 10) equals $\texttt{TATATATA}$ (length 8). Proof: both have root permutation $\sigma^2$ and identical symbolic section words $(\texttt{t},\texttt{TA},\texttt{aT})$. More generally, exact recursive equality in $G$ is decidable by descending on section lengths (for a reduced word of syllable length $R\ge2$, each section word has length $\le\lfloor(R+1)/2\rfloor<R$; base $R\le1$). Using exact equality inside depth-4 quotient buckets, **368 nontrivial equality classes** occur among reduced words of length $\le12$ (COMPUTATIONAL CERTIFICATE; each class has size 2, so 368 exact pairs; e.g. $\texttt{ATATAT}=\texttt{tatatatatata}$ length $6=12$, with sections $(\texttt{aTA},\texttt{T},\texttt{T})$). On all 368 pairs, free-product $K_n$ and actual $G$ $K_n$ agreed for $n\le4$ (COMPUTATIONAL). No relation equates a word of length $L\in\{4,6\}$ to a word of length $L+1,\dots,9$ (verified exactly): this makes the “sections have free length exactly $L$” filter complete for the $r\le3L$ enumeration at $L=4,6$.

### 2.2 Classes, valid triples, and K-values

$K_n$ below is the **actual** invariant computed on the depth-6 quotient $G_6$ (determined by depth $n+1$; $K_n$ depends on $G_{n+1}$ because $v$ factors through $G_2$), with full cycle products (D41).

| $L$ | free cyclic classes | $G_3$ conjugacy classes | $K_1$ | $K_2$ | $K_3$ | $K_4$ | $K_5$ | valid unordered triples | parent classes in $G_3$ |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 4 | 10 | 10 | 9 | 10 | 10 | 10 | 10 | 6 | 6 |
| 6 | 24 | 18 | 9 | 10 | 14 | 14 | 14 | 112 | 22 (112 parents) |

Additional exact data:
- **$L=4$:** 10 free cyclic classes, all pairwise non-conjugate in $G_3$ (so 10 certified distinct $G$-classes). All 6 valid triples lift with minimal parent reduced length exactly $12=3L$; total 48 parent words (8 per triple); 4 triples have three distinct classes, 2 have a repeated class. All 4 distinct-class triples (indeed all 6) have pairwise distinct child $K_2$-values; parent $K_3$ takes 6 distinct values on the 6 triples. No parent with $r<12$ exists.
- **$L=6$:** 24 free cyclic classes occupy 18 $G_3$-conjugacy classes; the 6 $G_3$-conjugate pairs are $\{\texttt{ATATaT},\texttt{AtAtat}\}$, $\{\texttt{ATATat},\texttt{ATAtaT}\}$, $\{\texttt{ATaTaT},\texttt{Atatat}\}$, $\{\texttt{ATaTat},\texttt{AtaTaT}\}$, $\{\texttt{ATatAt},\texttt{AtAtaT}\}$, $\{\texttt{ATatat},\texttt{AtataT}\}$. No short conjugator of length $\le4$ was found in $G$ for these six pairs; actual $G$-conjugacy is OPEN, so we retain 18 certified distinct $G$-classes. All 112 valid triples have minimal parent reduced length exactly $18=3L$; total 1664 parent words; 108 triples have three distinct classes and 4 are diagonal. Distinct child $K_3$-multisets among the 112 triples: 32; distinct parent $K_4$-values: 32; parent $K_5$-values: 32. Restricting to one representative per $G_3$-conjugacy class (18 certified classes) leaves 36 valid triples.
- **K-collapse non-conjugacy (COMPUTATIONAL CERTIFICATE):** $K_3,K_4,K_5$ (and $K_6$ at depth 7 on the checked pairs) give the same value on the four pairs $(\texttt{ATATAT},\texttt{TaTaTa})$, $(\texttt{ATATAt},\texttt{TaTata})$, $(\texttt{ATAtAt},\texttt{Tatata})$, $(\texttt{AtAtAt},\texttt{atatat})$, but each pair lies in distinct $G_3$-conjugacy classes, hence is non-conjugate in $G$. Thus $K$-value lifting merges genuinely distinct $G$-classes.

### 2.3 The root construction $R(s)$ and D56-1 data

For each valid triple $s=\{C_1,C_2,C_3\}$ choose the lexicographically first parent word $w_s$ (e.g. $L=4$: $s=(\texttt{ATAT},\texttt{ATAt},\texttt{AtAt})$, $w_s=\texttt{ATaTatatAtAT}$ with sections $(\texttt{tAtA},\texttt{TAtA},\texttt{ATAT})$ and cyclic classes $(\texttt{AtAt},\texttt{ATAt},\texttt{ATAT})$; $L=6$: $s=(\texttt{ATATAT},\texttt{ATATat},\texttt{ATataT})$, $w_s=\texttt{ATaTaTAtATATaTAtAT}$, sections $(\texttt{TATatA},\texttt{TATATA},\texttt{ATataT})$). For every $s$ we verified:
- $w_s$ is root-fixing and its section cyclic classes are exactly $s$ (0 mismatches out of 6 and 112).
- **D56-1 formula preserved:** $K_{n+1}(R(s))=(\mathrm{id},v(w_s),\{\!\{\text{child }K_n\text{ values}\}\!\})$ with 0 mismatches for all $n=1,2,3,4$ (6/6 and 112/112).
- **Cross-level comparison with predecessors:** for $L=4$, parent $K_3$ vs child $K_3$ overlaps in 2 of 6 parents; parent $K_4,K_5$ vs child $K_4,K_5$ overlap 0. For $L=6$, parent $K_2$ vs child $K_2$ overlaps in 4 values / 28 of 112 parents; parent $K_3,K_4,K_5$ vs child $K_3,K_4,K_5$ overlap 0.
- **Finite-quotient collisions:** $L=4$: the 6 chosen parents are distinct in $G_3$ and $G_4$ and occupy 6 distinct $G_3$-conjugacy classes; no collisions. $L=6$: all 112 chosen parent words are distinct in $G_4$ (0 equality groups, hence distinct in $G$); in $G_3$ there are 16 equality groups (all resolved in $G_4$) and 14 conjugacy groups, so 112 parent elements occupy only 22 $G_3$-conjugacy classes. Child $G_3$-classes: 18 among 24, and 36 of the 112 triples share a child $G_3$-conjugacy-class multiset with another triple (48 distinct multisets).

**Finite interpretation.** At $L=4$, the six triples form a sparse hypergraph (6 of $\binom{12}{3}=220$ multisets); max distinct-triple clique is 3 and max full-multiset clique is 0 (no diagonal). At $L=6$, 112 of $\binom{26}{3}=2600$ multisets (4.3%); max distinct-triple clique 3; max full-multiset clique 1. These finite cliques are not used asymptotically (D65 warning).

---

## 3. Burst–defect structure and entropy obstruction

### 3.1 Reduced $u$-words and the burst bound

Let $w\in F=C_3*C_3$ be reduced and root-fixing (a-exponent $0\bmod3$). Then $w$ has a unique reduced expression as a word of length $m$ in $u_0=t$, $u_1=a t a^{-1}$, $u_2=a^2 t a^{-2}$ and their inverses, because $\mathrm{St}_F(1)=\ker(F\to C_3)$ is the free product of the three cyclic subgroups $\langle u_i\rangle\cong C_3$; $m$ equals the number of $t/T$ syllables of $w$. Expanding back gives
$$|w|_F = 2m-1+\varepsilon_0+\varepsilon_1\in\{2m-1,2m,2m+1\}, \tag{D69.3}$$
where $\varepsilon_0=1$ if the first $u$-index is nonzero and $\varepsilon_1=1$ if the last $u$-index is nonzero. (PROVED; checked exhaustively for $m\le4$.)

**Lemma D69-2 (burst bound; PROVED).** Let $w$ be a reduced root-fixing word with $m$ $t/T$ syllables and symbolic section words of free reduced lengths $l_0,l_1,l_2$. Then
$$l_0+l_1+l_2\le 2m+1. \tag{D69.4}$$
Consequently, for any $w\in\mathrm{St}_G(1)$ with sections $s_0,s_1,s_2\in G$ and minimal $G$-word lengths $\ell(s_i)$,
$$|w|_G\ge \ell(s_0)+\ell(s_1)+\ell(s_2)-2. \tag{D69.5}$$

*Proof.* The six $u$-letter triples are the three cyclic rotations of $(a,A,t)$ and their inverses $(A,a,T)$:
$u_0^{\pm}\mapsto(a,A,t)/(A,a,T)$, $u_1^{\pm}\mapsto(t,a,A)/(T,A,a)$, $u_2^{\pm}\mapsto(A,t,a)/(a,T,A)$.
In coordinate $c\in\{0,1,2\}$ the letter is $t$-type exactly when the $u$-index is $i=c+1\bmod3$ (independent of sign). Since adjacent $u$-indices are distinct, the $t$-type positions in each coordinate are isolated. Partition the raw coordinate word (length $m$) into maximal nonempty $a$-type blocks separated by single $t$-type letters; let $n_t(c)$ be the number of $t$-type letters and $b_c$ the number of $a$-blocks. Then $b_c=n_t(c)+1-\delta^{\rm first}_c-\delta^{\rm last}_c$, and summing over $c$ gives $\sum_c n_t(c)=m$ (each $u$-letter contributes a $t$-type letter to exactly one coordinate) and $\sum_c b_c=m+3-1-1=m+1$ (the first and last $u$-indices each contribute one $t$-type endpoint across the three coordinates). Each $a$-block is a word in $C_3$ and reduces to either the identity or one $a/A$ letter; keeping the $t$-type letters gives an intermediate word of length $\le n_t(c)+b_c$, whose free reduction has length $l_c\le n_t(c)+b_c$. Summing yields (D69.4). For (D69.5), choose a shortest $G$-word $w$ representing the element; it is free-product reduced and root-fixing, so (D69.3)-(D69.4) apply. The symbolic section words represent the same $G$-elements $s_i$, hence each has free reduced length $\ge\ell(s_i)$; thus $|w|_G=|w|_F=2m-1+\varepsilon_0+\varepsilon_1\ge l_0+l_1+l_2-2\ge\sum\ell(s_i)-2$. $\square$

**Corollary D69-2a (matched-cost lower bounds).**
- If all three sections have common minimal length $L$, then $3L\le 2m+1$, so $m\ge(3L-1)/2$ and $|w|_G\ge 3L-2$ for all $L$.
- For **even** $L$: $m\ge 3L/2$, so $|w|_G\ge 3L-1$. If $w$ is free-product reduced with symbolic sections in length-$L$ cyclic classes and $|w|_F\le3L$, then $m=3L/2$, $\varepsilon_0+\varepsilon_1\in\{0,1\}$, and $\sum l_i=3L$ exactly (each $l_i\ge L$ has the same parity as $L$), hence $D=1$. In the $G$ metric, a geodesic word with $|w|_G\le3L$ has $m=3L/2$, $\varepsilon_0+\varepsilon_1\in\{0,1\}$ and $\sum l_i\le3L+1$, so $D\in\{0,1\}$; $D=0$ would require a section whose free reduced length is $L+1$, i.e. a $G$-relation between lengths $L$ and $L+1$ (excluded for $L=4,6$ by the relation audit, not in general). For **odd** $L$, $|w|=3L-2$ is possible only with $m=(3L-1)/2$, $\varepsilon_0=\varepsilon_1=0$.
- Any $D53$-2 protocol with a fixed cost $q<3$ is impossible asymptotically: $3L-2>qL+C_0$ for large $L$ (a direct metric proof parallel to D53-2's $\delta>q$ pigeonhole).

### 3.2 Defect decomposition and the DFA

Define $D(w)=2m+1-\sum_c l_c\ge0$. Decompose each coordinate's raw word into $a$-blocks as above; let $Z$ be the total number of $a$-blocks (across all coordinates, including terminal open blocks) whose $C_3$-product is the identity, and let $R\ge0$ be the remaining length reduction when the intermediate word (each block replaced by its $C_3$ product) is reduced. Then
$$D(w)=Z+R. \tag{D69.6}$$
In particular $D=0\iff Z=0$ (all $a$-blocks non-identity); and $D=1\iff Z=1$ and the unique zero $a$-block is **terminal** (a leading or trailing block of one coordinate), with all other blocks non-identity. (PROVED; verified exhaustively for $m\le6$, 2508 words with $D=1$, 0 exceptions.)

*Proof of the $D=1$ characterization.* If $Z=0$, the intermediate word is reduced (nonempty $a$-blocks separate the isolated $t$-letters), so $R=0$. If $Z=1$ and the zero block is interior, removing it makes two $t$-letters adjacent; reducing them reduces length by at least $1$, so $R\ge1$, and $D\ge2$. If it is terminal, no adjacency is created and $R=0$, so $D=1$. If $Z\ge2$, $D\ge2$. $\square$

**DFA construction (COMPUTATIONAL CERTIFICATE).** Scan the reduced $u$-word; state $=$ (last $u$-index, and for each coordinate either ``not in an a-block'' or the running $C_3$ exponent sum mod $3$). There are 24 reachable non-start states. Let $A_0$ be the $24\times24$ integer matrix counting transitions that close no zero $a$-block; let $A_1$ count transitions closing one zero block. Exact computations give:
- the characteristic polynomial of $A_0$ factors as $\lambda^{15}(\lambda-1)^2(\lambda+2)(\lambda^2-2\lambda-4)(\lambda^2+\lambda-4)^2$, so the Perron root is $\rho=1+\sqrt5\approx3.23606798$;
- an explicit positive integer vector $v$ (24 entries; `dfa_defect.py`) satisfies $4A_0v\le13v$ coordinatewise, giving the rational certificate $\rho\le 13/4=3.25$;
- zero-defect $u$-word counts for $m=1,\dots,15$ are $6,12,48,144,480,1536,4992,16128,52224,168960,546816,1769472,5726208,18530304,59965440$, ratio $\to1+\sqrt5$.

**Lemma D69-3 (bounded-defect count; PROVED with spectral certificate).** For every fixed $D_{\max}$, the number of reduced $u$-words of length $m$ with $Z\le D_{\max}$ (hence with $D\le D_{\max}$) is at most $C_{D_{\max}}(m+1)^{D_{\max}}\rho^m$ with $\rho=1+\sqrt5<13/4$.

*Proof.* Since $D\ge Z$, $D\le D_{\max}$ implies at most $D_{\max}$ internal zero-block transitions. A path with at most $D_{\max}$ transitions from $A_1$ splits into at most $D_{\max}+1$ segments governed by $A_0$; using the vector certificate $A_0v\le\frac{13}{4}v$, every $A_0$-segment of length $\ell$ from any fixed source has at most $C(13/4)^\ell$ paths. Summing over defect positions and boundary states gives the stated bound (with $\rho$ exact, or $13/4$ rationally). $\square$

### 3.3 Entropy obstruction to generic $q=3$ lifting

**Theorem D69-4 (PROVED in the free-product model; spectral certificate).** Let $L\ge2$ be even and fix $C_0\ge0$. Let $\mathrm{Cyc}_L$ be the set of cyclic conjugacy classes of reduced length-$L$ words in $F=C_3*C_3$ (so $|\mathrm{Cyc}_L|\ge2^{L+1}/L$). Let $N_{L,C_0}$ be the number of unordered triples from $\mathrm{Cyc}_L$ admitting a root-fixing parent word of reduced length $\le 3L+C_0$ with sections in the three classes (arbitrary conjugates allowed). Then
$$N_{L,C_0}\le C_{C_0}\,\mathrm{poly}(L)\,(1+\sqrt5)^{3L/2}, \tag{D69.7}$$
and the fraction among all unordered triples of $\mathrm{Cyc}_L$ is
$$O_{C_0}\!\left(\mathrm{poly}(L)\left(\frac{(1+\sqrt5)^{3/2}}{8}\right)^L\right)
=O_{C_0}\!\left(\mathrm{poly}(L)\,0.7277^L\right)\longrightarrow0. \tag{D69.8}$$
(Using the rational certificate gives the same with $0.7324$.)

*Proof.* For each liftable unordered triple choose a witnessing parent reduced word $w$ of length $R\le3L+C_0$ (after free reduction, which only shortens and preserves the $G$-element and sections). Its symbolic section words $s_0,s_1,s_2$ lie in the three cyclic classes of cyclically reduced length $L$, so their reduced lengths $l_i\ge L$; D69-2 gives $\sum l_i\le R+2\le3L+C_0+2$. Hence $D=2m+1-\sum l_i\le2m+1-3L\le C_0+2$ because $R=2m-1+\varepsilon_0+\varepsilon_1$. Lemma D69-3 bounds the number of such words by $C_{C_0}(L+1)^{C_0+2}\rho^{(3L+C_0+1)/2}$. Different liftable triples require different witnessing words (a word determines the unordered multiset of its section classes), so this bounds $N_{L,C_0}$. Dividing by $\binom{|\mathrm{Cyc}_L|+2}{3}\ge|\mathrm{Cyc}_L|^3/6\ge(2^{L+1}/L)^3/6$ gives (D69.8). $\square$

**Absolute bound in $G$ (PROVED with the same certificate).** Let $N^G_{L,C_0}$ be the number of unordered triples of $G$-conjugacy classes of common minimal $G$-word length $L$ that admit a parent $w\in G$ of length $\le3L+C_0$. The same argument using a geodesic word for the parent (free reduced, with symbolic section free lengths $\ge$ their minimal $G$-lengths $\ge L$) gives
$$N^G_{L,C_0}\le C_{C_0}\,\mathrm{poly}(L)\,5.821^L. \tag{D69.9}$$
Thus even with all $G$-relations, the number of cheaply liftable triples is at most a constant times $5.821^L$ (versus the trivial $8^L$ scale of all reduced section triples). **Caveat (important, same as D56):** (D69.8)-(D69.9) are absolute/generic bounds; D53-2 requires only a constant fraction of triples *inside a self-selected family*, so a specially selected sparse iterative family is **not** excluded by Theorem D69-4. In $G$, the fraction statement would additionally need a lower bound on the number of length-$L$ classes comparable to $2^L/L$, which is equivalent to near-exponential word growth of GS3 and hence OPEN.

**Sharpened criterion D69-5 (finite-state reduction).** Any $q=3$ class-level lifting step with overhead $C_0$ from common-length-$L$ classes is confined to parent $u$-words with $D\le C_0+2$. For $C_0=0$ and even $L$: in the free-product model $D=1$, $m=3L/2$, $\varepsilon_0+\varepsilon_1\in\{0,1\}$, and the unique defect is a terminal zero $a$-block; in $G$ the same holds except that $D=0$ is possible only via an $L\leftrightarrow L+1$ relation (excluded at $L=4,6$). Thus any all-level $q=3$ protocol is a recursively self-similar path confined at every level to this 24-state plus finite-defect regular language. This is the sharp finite-state remainder of the problem.

### 3.4 Diagonal cubes and odd-$L$ exceptions

**Lemma D69-6 (diagonal cube lifts; PROVED).** If $g\in G$ has root permutation a 3-cycle (order $3$ in $C_3$), then $g^3\in\mathrm{St}_G(1)$ and its three first-level sections are pairwise conjugate to the cycle product $C(g)=g_{\rho^2(x)}g_{\rho(x)}g_x$. Hence if $C(g)$ belongs to a class of minimal length $L$ and $|g|_G\le L$, then the diagonal triple $([C(g)],[C(g)],[C(g)])$ has a $q=3$ diagonal lift of length $\le3L$.

This explains all four diagonal valid triples at $L=6$ (e.g. the parent of $(\texttt{ATATAt})^3$ is the cube of $\texttt{atATAT}$); it gives only diagonal triples (rank one) and no branching.

**Odd-$L$ exceptions (COMPUTATIONAL up to $m=10$).** Exhaustive $u$-word enumeration up to $m=10$ gives equal-section-length words with parent length $R=3L-2$ for odd $L=1,3,5,7$ ($m=1,4,7,10$, counts $2,4,88,2616$; e.g. $L=3,R=7$: $\texttt{taTataT}$ with sections $(\texttt{aTa},\texttt{ata},\texttt{tAT})$, and $L=5,R=13$: $\texttt{tatAtATAtataT}$). For $L\ge3$ these sections have odd length and are **not cyclically reduced**; their free-product cyclic reductions have shorter lengths (e.g. $L=3$: $2,2,1$; $L=5$ example: $4,1,2$). Hence they do not give $q<3$ lifts of classes of minimal length $L$ and do not contradict even-$L$ $R\ge3L-1$. For even $L=4,6$ no equal-length parent with $R<3L$ exists ($R=3L$ is minimal); the parametrization of all odd-$L$ exceptional families is COMPUTATIONAL/OPEN.

---

## 4. Cross-route transfer-matrix implications

- **D53-2 / Route B/C lifting budgets.** The burst–defect method (D69-2/3) is a reusable template: in any self-similar group with a local additive section-length bound and a finite automaton controlling the defect from equality, matched-cost ($q$ equal to the maximal section-length multiplier) lifting forces bounded defect, yielding an explicit rational Perron bound. Here it converts the GS3 matched-cost question into a 24-state defect language. Route B shell counting and Route C kernel-ball lifts can use the same "inequality + defect DFA + rational vector certificate" pattern.
- **Distortion barriers for U1/U2/U3.** The lower bound $|w|_G\ge\sum\ell(s_i)-2$ (D69-2) is a sharp local distortion inequality: any $q=3$ protocol must be additive-cost-optimal up to $2$, and any fixed $q<3$ protocol is asymptotically impossible without appealing to ball-size pigeonhole. This strengthens the D53-2 cost analysis for every group where an analogous bound can be proved.
- **Conjugator code / finite parent multiplicity.** For any group with abelian root image $C_3$ and root generator with trivial sections, the section/conjugator code has no coset shift and the parent classes over a fixed ordered child class triple form a quotient of $(G^{ab})^3/W$ (here order $27$), with cyclicity of root permutations forbidding transpositions. This is a reusable audit rule for Route D/D65 class counts: unordered multisets and $K_n$-multisets are lower-bound-safe but not conjugacy-complete; finite-quotient class merges (e.g. 112 parents $\to$ 22 $G_3$-classes) must be tracked.
- **Absolute upper bound on liftable triples.** (D69.9) gives $N^G_{L,C_0}\lesssim5.821^L$ for GS3. Any proposed Route B/C/D lifting scheme for GS3 that claims to lift a fraction of all ball triples at $q=3$ is bounded by this rate; in particular generic-triple protocols cannot reach the $8^L$ scale.
- **Word growth implication.** A positive D53-2 instantiation ($M_{k+1}\ge M_k^3/C$, $L_{k+1}\le3L_k+C_0$) for GS3 would give exponentially many conjugacy classes at radius $L_k$ and hence exponential **word** growth, settling the Bartholdi-open intermediate-vs-exponential question. This makes a purely U2-positive result unlikely without new structural input; a negative/obstruction theorem at the level of sparse self-selected families is the realistic route to close U2 if GS3 is intermediate.

---

## 5. Exact open remainder and one next step

**Open.**
1. **Sparse iterability in the defect language (main U2 gap).** Decide whether there exist constants $C,C_0$ and, for all $k$, families $S_k$ of $M_k$ distinct $G$-classes represented by words of length $\le L_k$ such that at least $M_k^3/C$ unordered triples from $S_k$ are $(3,C_0)$-liftable and a constant fraction of the resulting parent classes again forms such a family. By D69-5 every parent must lie in the bounded-defect regular language ($D\le C_0+2$; for $C_0=0$, even $L$, $D=1$ terminal zero block). Proving either an all-level density decay/path obstruction inside this recursive language or exhibiting a dense subfamily closes the gap. The generic entropy bound (D69-4) does not decide this because D53-2 only needs internal density.
2. **Actual $G$-conjugacy and class count.** The six $G_3$-conjugate $L=6$ pairs may or may not be conjugate in $G$; 18 vs 24 classes remain. Likewise the four non-$G_3$-conjugate $K_6$-collision pairs are certified distinct $G$-classes with equal $K_n$.
3. **Free-product vs $G$ metric/relations.** Exact $G$ relations begin at length $8/10$; analytic transfer of the free-product entropy statement to a fraction of actual $G$-classes requires a lower bound on the number of length-$L$ $G$-classes (word growth OPEN). The absolute bound (D69.9) already transfers.
4. **GS3 word growth** remains OPEN in the literature; U2 and D-C′ remain OPEN. No counterexample to T is produced.

**One next step.** Attack (1) directly inside the 24-state defect language: lift the DFA state to the self-similar class tree and test whether the recursive map "low-defect parent $\mapsto$ child classes" preserves positive internal triple density. Concretely, enumerate the $D=1$ terminal-defect words for the next even scale $L=8$ ($m=12$) **only inside the DFA** (not all $4^{11}$ $u$-words) by constructing all paths with exactly one terminal defect and mapping them to section classes; check (i) the number of distinct child-class triples available at $L=8$ versus the $L=8$ D$=1$ parent supply, and (ii) whether the $L=4$ or $L=6$ certified triples' parents can be lifted at $L=12/18$ to length $36/54$ within the defect language. This is a bounded finite-state search at the next scale, not an exhaustive word scan, and will either find a propagation mechanism or expose the exact density decay law needed for an obstruction.

---

## 6. Adversarial audit

- **D41 (full cycle product).** All $K_n$ values used are the D53-1 full cycle-product recursion (computed on actual tree sections in $G_6$/$G_7$); no abelianized section tree is used. For non-root-fixing children the single $C_3$ 3-cycle product is retained. The D41 $ab\sim ba$ warning is respected.
- **D53 ($\delta$–$q$).** Matched cost is $\delta=3$, $q=3$. Lemma D69-2 gives the local obstruction $q\ge3-2/L$ ($q\ge3-1/L$ for even $L$), so no fixed $q<3$ protocol exists asymptotically. D53-3's literature hypothesis (regular branch over $G'$, index $9$) is explicitly retained whenever $L=\text{preimage}(W_3)$ is used; the D69-1 conjugacy criterion and Section 2 code checks are conditional on it (except the unconditional forward containment $L\subseteq\text{preimage}(W_3)$ and the rank/span of $W_3$).
- **D56.** D56-1(1) is true as a necessary multiset invariant but is sharpened here to cyclic order plus conjugator code. D56-2's existence-only code check is replaced by the exact $W_3$ conjugator condition and finite parent multiplicity $\le27$. D56's finite numbers (10 classes/6 triples at $L=4$; 24 classes/112 triples and 14 $K_6$ values at $L=6$) are reproduced exactly; its $L=6$ K-collapse warning is extended (K_3/K_4/K_5 actual values 14; 32 K-multisets; four non-conjugate K-collision pairs; $G_3$ collapse 112 parents$\to$22 classes). D56-7's entropy obstruction is extended from Hanoi cancellation-free words to all minimal GS3 parents via D69-4, with the same limitation (no exclusion of sparse self-selected families) stated explicitly.
- **D65 warnings.** Finite cliques are not treated as asymptotic evidence; the $L=4,6$ clique sizes are only diagnostics. K-collapse is explicitly demonstrated at $L=6$ (and by D65 in the binary a3 setting); K-distinctness is used only in the safe direction (distinct K $\Rightarrow$ non-conjugate). The four-phase/weight-complement phenomenon is absent here (GS3 root image $C_3$ and abelianization code $W_3$ are analyzed directly).
- **Literature boundary.** GS3 word growth intermediate-vs-exponential is OPEN (Bartholdi arXiv:math/0201293 v3 withdrawal; taken from tick brief/ledger). Fink's regular-branch bound is only subexponential; no conjugacy-growth theorem for GS3 was found. We make no claim that GS3 is exponential or intermediate; Theorem D69-4 does not settle growth.
- **Computational scope.** All scripts single-threaded and bounded: exhaustive reduced-word scans only at $L=4$ ($R\le12$) and $L=6$ ($R\le18$, 174k rootfix words, ~5 s); $u$-word scans up to $m=10$ (~1.57M leaves, 4 s); no $L=8$ full scan and no GAP. Spectral claims use exact charpoly factorization and an integer vector certificate, not floating-point only. Finite-quotient facts are labeled COMPUTATIONAL; every non-conjugacy claim in $G$ is certified by non-conjugacy in a quotient ($G_3$) or by D69.2; every exact equality in $G$ is certified by the recursive section test (or by D53-3 for abstract existence).
- **Scope of "valid triples".** For $L=4,6$ our enumeration over free reduced rootfix words of length $r\le3L$ with symbolic section lengths exactly $L$ is complete for $G$-lifts at $C_0=0$ because exact relation enumeration through length 12 shows no word of length $L\in\{4,6\}$ is equal in $G$ to a word of length $L+1,\dots,9$; and every $G$-element of length $\le3L$ has a free-reduced representative of length $\le3L$. This completeness statement is COMPUTATIONAL CERTIFICATE (uses the exhaustive relation classes through length 12).

---

## 7. Reproducibility

Single-threaded scripts under `/tmp/d69` (no shared files written):

- `/tmp/d69/tools.py`: leaf-permutation tree automorphisms, composition, sections, truncation.
- `/tmp/d69/quot3.py`, `/tmp/d69/conj3.py`: $G_2$/$G_3$ tables (orders $27$, $2187$; $v$ factorization through $G_2$), $G_3$ conjugacy orbits (59 classes; sizes $1,3,9,27,81$).
- `/tmp/d69/diag1.py`, `/tmp/d69/diag2.py`, `/tmp/d69/diag3.py`: $L=4,6$ cyclic classes, valid triples, actual/free $K_n$, $R(s)$ comparisons, finite-quotient collisions.
- `/tmp/d69/relations.py`, `/tmp/d69/relations_G.py`, `/tmp/d69/wordprob.py`, `/tmp/d69/conj_search.py`: quotient relation lengths, exact recursive equality in $G$, 368 equality classes $\le12$, short conjugator search.
- `/tmp/d69/valid_triples_budget.py`: all $r\le3L$ valid triples ($L=4,6$).
- `/tmp/d69/ulength.py`, `/tmp/d69/uequal.py`, `/tmp/d69/uequal_even.py`, `/tmp/d69/reduction_profile.py`: $u$-word length statistics up to $m=10$, equal-length families, reduction profiles.
- `/tmp/d69/dfa_defect.py`, `/tmp/d69/dfa_counts.py`: 24-state defect DFA, charpoly factorization $\rho=1+\sqrt5$, integer vector certificate $4A_0v\le13v$, exact $Z$-counts.
