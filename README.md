# gupta-sapir working paper directory

This directory is a self-contained dump of the internal work on the no-automaton-survives / exponential-word-growth vs exponential-conjugacy-growth programme (working title; the original folder was `guba_sabir_paper`, renamed to `gupta-sapir` on request).

## Contents

- `ALL_LEMMAS_PROOFS_AND_FINDINGS.md` — curated master overview: targets, definitions, all major proved lemmas/reductions, key proofs, refutations/corrections, open gates, and interesting structural findings.
- `AUDIT_REPORT.md` — adversarial audit record: historical errors caught and fixed, plus the latest audit checks (including independent re-verification of computational certificates and identity checks).
- `FULL_INTERNAL_DOCS_DUMP.md` — one concatenated file containing every markdown file from `docs/` at copy time (≈4.1 MB): proof ledger, analytic worklog, lemma audit, programme status, proof plan, dashboard, and all 191 `agent_route*_report.md` / `agent_g1*_report.md` reports.
- `docs/` — the original markdown documents, individually browsable.
- `scripts/` — all 434 verification / computation scripts from the working repository (light single-threaded Python/GAP checks, certificates, scanners).

## Primary entry points

1. `docs/proof_ledger.md` — authoritative ledger: status taxonomy, targets, shared lemmas, route ledgers, open-gate board (§8), assembly recipes (§9), corrections ledger (§10).
2. `docs/analytic_proof_worklog.md` — chronological worklog with detailed proof sketches.
3. `docs/lemma_audit_2026-12-16.md` — chronological audit addenda.
4. `docs/no_automata_survives_proof_plan.md` — strategy / ladder of lemmas.
5. Latest major reports: `docs/agent_routeD42_report.md` (Basilica exponential conjugacy growth), `agent_routeD43_report.md` (p-Basilica), `agent_routeD44_report.md` (Bas_s(O_m)), `agent_routeD47_report.md` (odd F_k ≅ Basilica), `agent_routeD48_report.md` (remaining ternary cases virtually abelian), `agent_routeC38_report.md` (Basilica λ_n), `agent_routeA37_report.md` (exact Basilica derived length), `agent_routeD37_report.md` (Basilica type-poorness), `agent_routeB43_report.md`, `agent_routeG1s_report.md`.

## Status snapshot (as of 2026-12-20, before the currently running D52 tick)

- **Main theorem T is not proved.** All core routes still have open gates (see `proof_ledger.md §8`).
- **Basilica is no longer a counterexample candidate:** D37 proves it type-poor in cycle types (refuting `D-C`/`A-O4`), but D42 proves exponential conjugacy growth `f_B(R) ≥ 2^{R/8}` for `R≥8` via the genuine cycle-product invariant `K_d` + balanced dyadic lifting.
- The broader **Basilica-like family campaign** disqualified all `p`-Basilica, all `d=1 Bas_s(O_m)`, odd single-ray `F_k` (all isomorphic to Basilica), the ternary `(27,3^8)` family, and closed all 16 ternary `(81,2187)` cases as virtually abelian/polynomial.
- **Only remaining Basilica-like open item:** `Bas_s(O_m^d)` with `d>1` (especially `Bas_2(O_2^2)`), where full lifting is obstructed and the critical restricted per-phase exponent is `m^{1-(d-1)/(sd)}` (`8^{1/4}` for `d=2`).
- Earlier campaign results: exact Basilica derived length `ell(B_n)=ceil(2n/3)` (A37); binary a3 non-solvability and all-n `ell(G_n)≥1+floor(n/2)` (A36); exact `λ_n` up to 12 and `λ_11=λ_12=32` (C38); WB-R projection bounds (A31); `B` exact `|B_8(B)|=7545` (C31/C18); Route B suffix/girth bounds (B41/B43) and RB62 correction (B42); 3-state binary trivial-rigid D-A′ via literature (D38).
- **Important corrections:** D40’s abelianized section tree is NOT a conjugacy invariant (`ab~ba` counterexample, D41); D42 is the valid replacement. See `AUDIT_REPORT.md` and `proof_ledger.md §10` for all withdrawn claims.
