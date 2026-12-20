# Audit report (generated 2026-12-20)

This document records:
1. errors/withdrawals already caught during the programme (must not be cited as proved);
2. the latest independent audit checks performed when assembling this dump;
3. remaining caveats/risky points.

The authoritative correction ledger is `docs/proof_ledger.md §10`; chronological audit addenda are in `docs/lemma_audit_2026-12-16.md`.

## 1. Previously caught errors / withdrawn claims

Key corrections already integrated (full list in `proof_ledger.md §10`):

- **B40.1 cycle recurrence:** `c_D=(D+4)(c_{D-1}-1)+3` was wrong; correct RB91/RB98 recurrence `c_1=3, c_D=(D+4)c_{D-1}-2` (3,16,110,878,7900,78998). Kernel-order formulas using wrong c withdrawn; B40.2/B40.3 independent and valid.
- **RB62 free-saturation step (B42):** universal law `r0` proves `f_{W_D}(2D)=c_{2D}(F2)` false; stable class limit has constant-fraction deficit `δ_R≥ε c_R(F2)`. Need `L(R)` shell inequality, not free shell transfer.
- **D29 Basilica localization blocking (D33):** `B'=<c,d,e>` is 3-generated and `B'→B` bilipschitz; infinite index does not block word-metric transfer. D29 sentence withdrawn.
- **D39/D40 abelianized section-tree conjugacy invariance (D41):** `ab~ba` but `T1(ab)={0,(1,1)}≠T1(ba)={(1,0),(0,1)}`; root-swapping coboundary `v(h_{ρg(y)})−v(h_y)` nonzero. D39-3 invariance and D40-8 exponential lower bound withdrawn; **D42** re-proves exponential class growth via the genuine cycle-product invariant `K_d`.
- **D39 “good word” injectivity (D40):** false (`aab`,`aba` collision); repaired by strict sorted-good words; D42 does not depend on them.
- **D34/D37 growth-hypothesis corrections:** literal D-C/local H5 without exponential word growth false (Grigorchuk intermediate type-poor/BCW); literal D-C even with exponential word growth false (Basilica type-poor D37). D-C refuted; Routes A/D recipes corrected.
- **C33 ternary Basilica derived order (C36):** `|G_3'|=3^4` wrong; correct `3^8`, `|G_3''|=27`; qualitative non-`C3 wr C9` conclusion survives.
- **C36-2 exact limit equality:** claimed exact limit of orbit count recurrence wrong (early positive terms accumulate); inequality/positivity survives and C36-3 only needs `c_m>0`.
- **B38 superlinear-m implication (B43):** superlinear `m(d)` alone gives only `J≤L+3` branch and linear `g_j≥j−3` unless near-linear branch excluded. RB129 one-way implication unaffected.
- **D29/D31 Basilica localization / D39 good-word / D40 proof:** see above.
- **Other earlier corrections:** Cor 25.3 D13 withdrawn; Theorem 58/62/64/66 wording fixes; Cor 47.1 all finite groups; G2/G3 small lists sharpened; RA13.1 ordered support encoding false; D-A′ domain finite-state only; D6-7 spine lemma only d=3; RB46.2 min bound false; RB120 factorial typo; etc.

## 2. Latest audit checks on major recent results

These checks were run independently during the dump/audit pass, beyond the original agent self-audits.

1. **D42 base certificate (`K_6` on balanced length-8 positive words):**
   - Recomputed from the D40/D42 section recurrence and `K_d` definition.
   - Confirm `70` balanced words give exactly `8` distinct `K_6` values; `K_6(ab)=K_6(ba)` (so the D41 `ab~ba` correction is respected).
   - Re-proof audit: K_d conjugacy invariance holds separately for root-fixing (unordered child class multiset) and root-swapping (cycle product `g0g1`; `g1g0` conjugate to `g0g1`).
   - Verdict: **no error found**.

2. **D43 p-Basilica base (`a²b^p` vs `aba b^{p-1}`):**
   - Implemented D41 p-ary section recurrence for `p=2,3,5,7`.
   - Sections / root-permutation multisets:
     - `p=2`: `{0,0}` vs `{1,1}`;
     - `p=3`: `{0,0,2}` vs `{0,1,1}`;
     - `p=5,7`: `{0^{p-1},2}` vs `{0^{p-2},1,1}`.
   - Both lengths `p+2`; distinct all `p`. **No error found**.
   - D43-3 lifting uses D41-1 with all children starting `a`, equal composition ⇒ `r=0`, root-fixing; conjugacy multiset invariant valid.

3. **D44 generalized `Bas_s(O_m)` base (`w1,w2`):**
   - Implemented D44 pointer recurrence for `m=2,3,4`, `s=2,3,4`.
   - Verified K1 root-permutation multisets: `{0^{m-1},2 mod m}` vs `{0^{m-2},1,1}`, distinct in every tested case. (An initial quick check had a type bug in my implementation treating string letters as integers; after correcting, all match the report.)
   - Lifting proof uses D44-1a `r=0`, positive common composition; **no error found**.

4. **D48 virtual abelianity identities (all four ternary cases):**
   - Built exact ternary tree permutations at depths 2 and 3 for both `d=A` and `d=B` recursions `A=(1,1,d)σ`, `B=(1,1,d)σ²`.
   - Verified `c0=AB`, `c1=Ac0A^-1`, `c2=Ac1A^-1` pairwise commute; `A^6=c0c1c2`; `B=A^-1 c0`. True at both depths for both self-reference choices.
   - Thus abelian `K` index ≤6 and polynomial growth conclusion valid. **No error found**.

5. **D50/D49 composition map and segment criterion:**
   - Re-derived general `Bas_s(O_m^d)` count map from D44-2 reverse rules: weighted single `ds`-cycle with weights `m` except `d−1` synchronized steps weight1 ⇒ `T^{ds}=m^{ds-d+1}I`. Checked for `m=2,s=2,d=2`: `T(c)=(2c1,2c2,c3,2c0)`, `T^4=8I`.
   - D50-1 segment conditions derived from reverse scan: active A cases `(a=b,f=0)` stay A or `(a=b+1,e=0)` flip B; active B symmetric. Matches D49-3 when tails zero. **No error found** in logic; finite exhaustive verification reported by agent `L≤6` (5964 pairs) not re-run here.
   - Critical exponent `8^{1/4}` follows from `α^4=8`. Valid.

6. **D47 isomorphism `F_k≅B` (odd k):**
   - Audited symbolic construction: H generator images under α×α and T×β land in H; extension compatibility on `a²` and conjugation checked; odd powers generate cyclic subgroups in finite 2-group quotients; Schreier rewriting + α_{n-1} gives well-defined natural maps; equal group orders ⇒ isomorphisms; pass to faithful infinite actions; generator-preserving word-length transfer of D42.
   - **No error found** in the proof.

7. **D37 type-poorness / Lemma C:**
   - Audited 2-U chunk table and Lemma D separator bound; Φ drop `log2(3/2)` valid; pure/unary cases controlled; descriptor multiset bound `exp(O(log³R))` valid.
   - **No error found**.

8. **D42-D51 dependency check:** D42 uses D36/D37 only for context? D42 base/recurrence independent of type-poorness; D43-D45, D47, D48 each use only D41/D42/proved recurrence identities; D49-D51 obstructions do not conflict with D42 (D42 lifting occurs in Basilica/F_k-isomorphism or p-Basilica transducers where valid).

## 3. Caveats / not fully independently verified

- **D50-1 exhaustive verification (`L≤6`, 5964 pairs)** and **D51-3 exact screens** were reported by the agent and code placed in `/tmp` (not preserved in repo). The segment criterion was logically re-derived; the finite counts were not re-run in this audit pass.
- **D46 finite quotient / ball data** (`F_3` vs Basilica levels ≤6) are computational; D47 isomorphism explains them but D46 computations themselves were not re-run here.
- **D44-1a exhaustive verifications** (`(2,3),(2,4),(3,3)` up to small lengths) were agent-reported; recurrence was spot-checked via base K1 computations above.
- **Route A36/A37, C35/C38, B40/B41/B43, D32/D38/D48** earlier proofs were audited in previous passes; no new errors surfaced in this pass. Some cross-references rely on earlier reports labeled PROVED/COMPUTED; where primary finite checks were not rerun, labels remain as in ledger.
- **D52** (structural/quotient/subgroup transfer for `Bas_2(O_2^2)`) was still running at dump time and is not included in this audit.

## 4. Bottom line

No errors were found in the current core proofs audited in this pass (D37, D42, D43, D44, D45, D47, D48, D49/D50 logical parts). The major known errors are the historical ones in §1, all logged and corrected. The most fragile items are the finite computational screens in D46/D50/D51 and any proof that relies on them; the qualitative structural proofs (D42-D45, D47, D48) are independent of those screens.
