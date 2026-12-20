# Route D40 report: exponential conjugacy growth lower bound for Basilica B; D39 good-word injectivity refuted and repaired (2026-12-19)

Scope: focused push on `f_B(R) >= exp(cR)` for Basilica `B=<a,b>` using the D39 abelianized section-tree invariant. Read D39/D37/D35 reports only; no shared doc edited. Labels: **PROVED**, **COMPUTATIONAL CERTIFICATE**, **REFUTED**, **GOAL/OPEN**.

## 0. Headline

1. **PROVED: `f_B(R) >= c * (1.01)^R` for all sufficiently large R** (explicitly for `R >= 59`, with `c=30`; hence `f_B(R) >= exp(c' R)` for all R with an absolute `c'>0`). Thus Basilica has **exponential conjugacy growth** in the word ball and is **disqualified as a counterexample to T**.
2. **REFUTED (D39 good-word claim as stated):** `T` is *not* injective on D39's "good" positive words. Example: `aab` and `aba` are both good, but their first-level sections are `(b,ba)` and `(ba,b)`, so their unordered abelianized section trees `T_3` coincide. There are further collisions (e.g. `aabb`/`abba` at R4, 6 at R5, 10 at R6 among good words).
3. **Repair:** use the stronger class of *sorted-good* words (`|s0|<|s1|` at every internal node until length <= 2). On this class `T_d` is injective. A subset with no unary sections (`S°`, defined below) has an exact finite-attribute recurrence, and a band induction proves exponential growth.

## 1. Definitions and section-pair facts

For a positive word `w` (letters `a,b`), let `(s0,s1)=phi(w)` be its first-level sections under the D39 recurrence: append `b`: `(s0,s1)->(s0,s1 a)`; append `a`: `(s0,s1)->(s1,s0 b)`.

### D40-1 (section pair validity criterion) — PROVED

For positive words `u,v`, let `p=#b(u)`, `q=#b(v)`. The pair `(u,v)` equals `phi(w)` for a (unique) positive word `w` iff one of:

- **(A)** `q=p` and (`u` is empty or `u` starts with `b`);
- **(B)** `q=p+1` and (`v` is nonempty and starts with `b`).

**Proof.** Reverse the forward transducer. Writing `w=c_1...c_R`, the token `opp(c_i)` lies in `s0` iff the suffix `c_{i+1}...c_R` contains an odd number of `a`'s, else in `s1`. Reversing both sections gives a deterministic process starting with parity `h=0`: while `h=0` consume from the end of `v`; while `h=1` consume from the end of `u`; consuming token `b` (input `a`) flips `h`, consuming `a` keeps `h`. Thus the `b`-events alternate between `v` and `u`. Let `p,q` be the numbers of `b`'s in `u,v`. The process can exhaust both strings iff `q=p` (last `b`-event in `u`; the remaining suffix of `u` after its last `b` must be empty, i.e. `u` empty or starts with `b`) or `q=p+1` (last `b`-event in `v`; the remaining suffix of `v` after its last `b` must be empty, i.e. `v` starts with `b`). All other counts force a request from an empty section. Conversely these conditions give a valid merge. ∎

### D40-2 (parent attributes) — PROVED

For a valid pair `(u,v)` with `w=phi^{-1}(u,v)`:

- `#b(w) = (|u|+|v|) - (#b(u)+#b(v))` (sections swap `a<->b`);
- in case (A), `first(w)=opp(first(v))`;
- in case (B), `first(w)=opp(first(u))` if `u` is nonempty (and `first(w)=a` if `u` empty).

Proof: the last token consumed in the reverse merge is the first letter of `w`; in case (A) it comes from the leading run of `v`, in case (B) from the leading run of `u` (or is the last `b` of `v` if `u` is empty). ∎

### D40-3 (first-letter symmetry) — PROVED

Define **sorted-good** `P(w)` on positive words (including empty) by: `P(w)` is true if `|w|<=2`; if `|w|>=3`, `P(w)` iff `|s0|<|s1|`, `P(s0)`, `P(s1)`. Then for all positive `w` and every single letter `c`,

`P(a w) = P(b w)`.

**Proof.** By induction on the section height `h(w)` (`h(w)=0` for `|w|<=2`, else `1+max(h(s0),h(s1))`); the finitely many `|w|<=2` cases are checked directly. For `w=c' u`, `P(c w)` reduces to the condition on the two sections of `c w`; using the prepend formulas (valid because sections of `w` are `(w0,w1)`): if `#a(w)` is even, `phi(cw)=(w0, opp(c) w1)`; if odd, `phi(cw)=(opp(c) w0, w1)`. The only dependence on `c` is in `P(opp(c) w_i)` for a child `w_i` with `h(w_i)<h(w)`, which is independent of `c` by induction. ∎

Consequently, replacing the first letter `a<->b` is a bijection on sorted-good words of each length, shifting the `b`-count by 1.

## 2. Refutation of D39 good-word injectivity (and repair)

D39's "good" condition only requires `|s0| != |s1|` recursively. Take `w=aab` and `w'=aba` (both length 3, hence both good). Their sections are `(b,ba)` and `(ba,b)`. Their abelianizations are `alpha(b)=(0,1)`, `alpha(ba)=(1,1)`, and the deeper sections of `b` and `ba` are isomorphic as unordered trees, so `T_3(aab)=T_3(aba)`. Hence the claimed injection on good words is false. (Exhaustive check: distinct canonical trees among good words vs good-word counts: R3 7/8, R4 6/8, R5 20/26, R6 18/28, R7 52/84, R8 77/128, R9 124/238, R10 152/296.)

The repair is `P`-sorted-good: at every internal node require the *strict inequality* `|s0|<|s1|`. Then the unordered tree determines the lengths of the two child subtrees (length = sum of leaf lengths below the node; this is unaffected by the deterministic coordinate swap `alpha(parent)=swap(sum alpha(children))`), hence determines which child is `s0` and which is `s1`; recursively the ordered section pairs, and hence `w`, are recovered. More precisely:

### D40-4 (`T` injectivity on sorted-good words) — PROVED

For every `d >= |w|`, `T_d` is injective on sorted-good words of length `<= d`.

**Proof.** `T_d(w)` determines `|w|` (sum of all depth-`d` leaf label lengths) and the lengths of every section subtree. For `|w|<=2`, `T_1` already separates the words (`a,b` and `aa,ab,ba,bb` have distinct unordered pairs of section abelianizations, and coarsening `T_d` to `T_1` is deterministic). For `|w|>=3`, equal trees force the same unordered pair of child trees; strict length inequality identifies the `s0` and `s1` subtrees, and induction on `d` (children have smaller length and remaining depth `d-1 >= |s_i|`) gives equality of both sections; `phi` is injective. ∎

## 3. Exact recurrence for sorted-good words

Let `S°` be the subset of sorted-good words defined recursively by:

- all words of length `<=2` are in `S°`;
- for `|w|>=3`, `w in S°` iff its sections `u=s0,v=s1` are both nonempty, `|u|<|v|`, and `u,v in S°`.

Let `C_R(P)` be the number of words `w in S°` of length `R` whose first letter is `a` and with `#b(w)=P`.

Base: `C_1(0)=1`; `C_2(0)=C_2(1)=1`; all other entries zero.

### D40-5 (recurrence) — PROVED

For `R>=3`, with `x<y` ranging over positive integers `x+y=R`:

\[
 C_R(P)=
 \begin{cases}
 \sum_{x<y} C_x(i)C_y(i), & P\equiv R \pmod 2,\quad i=(R-P-2)/2,\\[2mm]
 \sum_{x<y} C_x(i)C_y(i+1), & P\not\equiv R \pmod 2,\quad i=(R-P-3)/2,
 \end{cases}
\]
(terms with `i<0` are zero; the sum is over `1<=x<y`, `x+y=R`).

**Proof.** In `S°` with `R>=3`, both sections are nonempty and `|u|<|v|`. By D40-1 a valid pair is in case (A) or (B). Count words of length `x,y` with first letter `b` and a given `b`-count: by D40-3 this equals `C_x(p-1)` etc. In case (A), `q=p`, `first(u)=b`, and `first(w)=a` forces `first(v)=b`, giving product `C_x(p-1)C_y(p-1)` and parent `b`-count `P=R-2p`; put `i=p-1`. In case (B), `q=p+1`, `first(v)=b`, and `first(w)=a` forces `first(u)=b`, giving `C_x(p-1)C_y(p)` and `P=R-2p-1`; put `i=p-1`. ∎

The recurrence was checked against brute force for all positive words up to length 11 (exact match for `S°` counts and all first-letter/`b`-count states). Exact integer iteration gives exponential growth (e.g. `|S°_R|` ~ `1.32^R` at R100; not needed for the proof).

## 4. Exponential lower bound by a central band

Let `lambda = 1.01` and `B_R = { P in Z : |P - R/2| <= sqrt(R) }`.

### D40-6 (band closure) — PROVED

For `R >= 120`, every `P in B_R` maps under the recurrence of D40-5, using the single balanced split `x0=floor((R-1)/2)`, `y0=R-x0`, to child indices `z in B_{x0} cap B_{y0}` (for both parity cases and both children, where in case (B) the pair is `(i,i+1)`).

**Proof.** Write `x0,y0`; one checks `|L-R/2|<=1` for `L in {x0,y0}`, hence `|L/2-R/4|<=1/2`. In case (A), `i=(R-P-2)/2`, so `|i-R/4|<=sqrt(R)/2+1`; in case (B), `i=(R-P-3)/2`, and for `z in {i,i+1}`, `|z-R/4|<=sqrt(R)/2+3/2`. Hence for any `z in {i,i+1}` and `L in {x0,y0}`,
`|z-L/2| <= sqrt(R)/2+2`. Since `L >= (R-2)/2`, for `R>=120` one has `sqrt(L) >= sqrt((R-2)/2) >= sqrt(R)/2+2` (squaring reduces to `R-8 sqrt(R)-20 >= 0`, true for `R>=120`); thus `z in B_L`. ∎

### D40-7 (base certificate) — COMPUTATIONAL CERTIFICATE

The recurrence D40-5 was iterated with exact integers up to `R=119`. For every `59 <= R <= 119` and every `P in B_R`, `C_R(P) >= 1.01^R`; the minimum ratio `C_R(P)/1.01^R` over this range is `2069.26...`, attained at `(R,P)=(59,37)` with `C_59(37)=3722` (vs `1.01^59 = 1.7987...`). Recurrence snippet:
```python
C[1][0]=1; C[2][0]=1; C[2][1]=1
for R in range(3,120):
  for i in range(0, R//2+2):
    P=R-2*i-2
    if 0<=P<=R: add sum(C[x][i]*C[R-x][i] for x in 1..(R-1)//2) to C[R][P]
    P=R-2*i-3
    if 0<=P<=R: add sum(C[x][i]*C[R-x][i+1] for x in 1..(R-1)//2) to C[R][P]
```
(For `R<59` no base claim is needed; induction for `R>=120` has `x0 >= (R-2)/2 >=59`.)

### D40-8 (main lower bound) — PROVED (with the finite certificate D40-7)

By strong induction on `R`, using D40-5, D40-6 and the single balanced split `x0,y0`:
`C_R(P) >= C_{x0}(z0) C_{y0}(z1) >= 1.01^{x0} 1.01^{y0} = 1.01^R`
for all `R>=59` and all `P in B_R`. (The base `59<=R<=119` is D40-7; for `R>=120`, `x0,y0<R` and `x0,y0>=59`.) By D40-3,
\[
 |S°_R| = 2 \sum_P C_R(P) \ge 2 |B_R|\, 1.01^R \ge 30\cdot 1.01^R \qquad (R\ge59),
\]
since `|B_R| = 2 sqrt(R)+O(1) >= 15`. By D40-4 all `T_R(w)` (`w in S°_R`) are pairwise distinct and hence the words are pairwise non-conjugate in `B` (`T_d` is a conjugacy invariant, D39). Therefore
\[
 f_B(R) \ge |S°_R| \ge 30\cdot 1.01^R \quad (R\ge59),
\]
which implies `f_B(R) >= exp(c R)` for all `R` with some absolute `c>0` (take `c=min(log(1.01), log(30)/59)` or similar). ∎

## 5. Attempts and outcomes

1. **Attempt 1 (D39 good-word injection).** Audited the D39 claim; **REFUTED** as stated (`aab` vs `aba`, and further collisions). Repaired by canonical sorted-good words with strict length orientation at every node; proved `T` injective on them (D40-4).
2. **Attempt 2 (section-pair characterization and exact recurrence).** Discovered the exact validity criterion D40-1 (depends only on `b`-counts and first letters), first-letter symmetry D40-3, and the exact attribute recurrence D40-5. This bypasses the need to understand arbitrary section content.
3. **Attempt 3 (band induction and finite certificate vs. upper-bound route).** Proved D40-6/D40-8 and verified the finite base D40-7: **exponential lower bound proved** (`f_B(R)>=30*1.01^R` for `R>=59`). The subexponential-upper-bound route is now moot (it would contradict D40-8); it was not pursued beyond noting the D39 tree counts and our recurrence are consistent with exponential growth (empirical base ~1.32).

## 6. Audit

- **D39 correction.** The good-word injectivity statement is false; this report does not rely on it. The repaired sorted-good class is strictly stronger (`|s0|<|s1|`), and the injectivity proof (D40-4) uses all node lengths recoverable from depth-`d` leaf labels despite the `alpha -> swap` relation.
- **Validity criterion.** D40-1 was checked exhaustively against the reverse algorithm on all pairs of total length <=7 (0 mismatches) and proved via the alternating `b`-event argument.
- **Recurrence.** D40-5 was checked against brute-force enumeration of all positive words up to length 11 for every state `C_R(P)`. It is an exact integer recurrence; the finite base D40-7 is a deterministic exact-arithmetic check (not a heuristic).
- **No overclaim.** The explicit constant `1.01` is very weak; the true exponential rate is not claimed (empirical `log |S°_R|/R` stabilizes near `0.28`, i.e. base ~`1.32`, up to R=130). The finite base certificate is isolated as D40-7; without it, the analytic part gives the conditional statement "if the band values are bounded away from 0 at lengths 59..119 then ...". All other steps are proved. The `T_R` invariance is D39's already-proved invariant. No shared doc edited.
- **Consequence.** Since Basilica has exponential word growth (D35-6, literature), D40-8 shows Basilica has exponential conjugacy growth and aligns with T; it is no longer a counterexample candidate.

## 7. Exact open remainder

1. Sharpen the exponential rate (our proof gives `log lambda = log 1.01 ~ 0.00995`; recurrence data suggest ~`0.28`).
2. Determine the exact growth rate / finite-state transfer structure of `C_R(P)` (not needed for the qualitative theorem).
3. If desired, replace the finite base check D40-7 by a purely analytic small-R argument; and check whether the original broader good class or all sorted-good words have an exact analogous recurrence.
4. No obstruction to T remains from Basilica; other candidate groups in Route D are separate.

## 8. Reproducibility

All computations were inline single-threaded Python with exact integers; no GAP, no heavy BFS. Main checks: brute enumeration of `S°` and `T` collisions up to R=10; recurrence vs brute through R=11; base check for D40-7 across `59<=R<=119`; exact recurrence iteration to R=130 for growth diagnostics.
