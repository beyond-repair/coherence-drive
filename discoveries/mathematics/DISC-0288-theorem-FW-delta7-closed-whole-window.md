# Discovery: Theorem FW, Δ₇ = G₈ − G₇ closed on its whole window; β₇ ∈ (−41/4, −81/8) is the ONLY zero of Δ₇ on (−64, 1)

## Discovery ID
DISC-0288

## Status
THEOREM (mathematical sense only) for FW.1–FW.2.
- FW.1 is a certified Arb cell enclosure (256 bit) produced by the new script scripts/gasket_fractional_n7_window.py, which reuses FU.3's MONO cells and FT's Taylor/Lagrange cells by import. The repo ran it once, locally (49800.7 s ≈ 13.8 h wall, 6 workers). The certificate is local only; CI runs only exact partition checks and float sanity checks. I re-ran 4 of the 361 cells (the tightest NEG, SLOPE and POS cells, plus the first pole cell) and both strict endpoint enclosures; all reproduced (Falsification Attempts, item 3).
- FW.2 is a short logical chain from FW.1 plus cited results: FU.1, FT.1, FL.2 and FF. I checked the chain against GASKET.md (item 1). The cited results were not re-run here.
- β₇ ≈ −10.1907109 and every float value below are OBSERVED.

The method is KNOWN: interval arithmetic with monotone and Taylor/Lagrange cells, a derivative (slope) cell to make the zero simple, and exact gap-free rational coverage. Novelty is UNRESOLVED. These are functions on a graph, not a flux and not thrust (the repo says the same).

**Status change:**
- DISC-0287 (FV) / DISC-0286 (FU): the open item "zero count of Δ_n for n ≥ 7 below −15/2" becomes THEOREM for n = 7: exactly one zero. FU.2's odd zero count at n = 7 is settled as 1. A dated note was added to DISC-0287; its text is otherwise unchanged.
- DISC-0285 (FT): "any β₇ < −15/2 OPEN" (already moved to "exists" by DISC-0286) now has a certified location: β₇ ∈ (−41/4, −81/8), unique and simple. The archive's earlier OBSERVED bracket (−10.19073486, −10.19067383) in DISC-0285 lies inside it. A dated note was added to DISC-0285; its text is otherwise unchanged.
- n ≥ 8 between the pole strip and −3 stays OPEN.

**What is notable, stated precisely.** For n = 4, 5, 6 and 7, the failure of monotonicity in n is exactly one sign change of Δ_n on its whole window (−2^{n−1}, 1). n = 7 is the first of these whose zero lies below −15/2 (β₄, β₅, β₆ > −15/2).

## Date Discovered
2026-12-06. The commit is from 2026-12-02 9:00 PM EST; it was filed at about 6:15 AM EST on 2026-12-06.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit b8bd81ef28923487d56bdcdefaeef368d47686f8 (2026-12-03T02:00:19Z = 2026-12-02 9:00 PM EST). Parent: ae140b715461 (Theorem FV, DISC-0287).

## Original Evidence
- The commit changes 4 files (+240 lines):
  - GASKET.md: new §Theorem FW (+11 lines: Assumptions, FW.0 OBSERVED, FW.1, FW.2, Kept limits) and a Reproduce line "python3 scripts/gasket_fractional_n7_window.py 6 # Theorem FW, 13.8 h wall on a loaded box (6 workers)".
  - CLAIM_STATUS.md: +1 row, status "THEOREM (FW.1 certified; FW.2 proved from FW.1 and the stated FU.1/FT.1/FL.2/FF); OBSERVED: float β₇ ≈ −10.1907; KEPT LIMIT: n ≥ 8".
  - scripts/gasket_fractional_n7_window.py (new, 203 lines). It imports gasket_fractional_pole_side_failure (FU), gasket_fractional_below_minus3_n7 (FT) and gasket_fractional_below_minus3_n5 (FR) and edits none of them.
  - tests/test_flux_identity.py: new class N7WindowTests (+24 lines): `joins()` exact partition checks, float Simpson signs at 18 points, two float values, float β₇.
- The per-cell output (361 cell lines, "covered True" ×3, "FW certified", runtime 49800.7 s) is NOT committed to the repo. A run log, run.log, sits on the shared research box at /workspace/flux-fw-notes/run.log (with work notes STATUS.md, grid.log, refine.log). Its job count (245 = 218 NEG + 4 SLOPE + 21 POS initial cells + 2 endpoints) matches the committed script, and the script in the box working copy is byte-identical to the committed one. I used that log for the tiling check (item 2), so the cell list's provenance is that box file, not the repo.

## Discovery
Setting (as in DISC-0284–0287): f_n is FL's product form; G_n(α) = ∫₀^∞ t^{−α} f_n dt is finite exactly on (−2^{n−1}, 1) (FS.2); Δ_n = G_{n+1} − G_n. For n = 7, K = 64 and ε₇ = 1/(inv_r(7) + L(7)) ≈ 0.0168318 (FU's exact rational; −64 + ε₇ = −665078139712/10394579683).

- **FW.1 (THEOREM; Arb, 256 bit).**
  - NEG: Δ₇ < 0 on [−64 + ε₇, −41/4]. 334 cells (160 MONO, 174 Taylor) at bisection depth ≤ 2, from 218 initial cells (dyadic next to the pole up to −63.5, then width 1/4). Largest upper bound ≤ −1.1004·10²⁷ (last cell [−165/16, −41/4]).
  - SLOPE: Δ₇′ > 0 on [−41/4, −81/8]. 5 Taylor cells (4 initial of width 1/32, the last split once), smallest lower bound ≥ 6.6629·10²⁷ (on [−649/64, −81/8]).
  - POS: Δ₇ > 0 on [−81/8, −15/2]. 22 Taylor cells (21 initial of width 1/8, the first split once), smallest lower bound ≥ 4.1121·10¹⁸ (on [−61/8, −15/2]).
  - Strict point enclosures: Δ₇(−41/4) < 0 and Δ₇(−81/8) > 0.
  - 334 + 5 + 22 = 361 cells; exact gap-free coverage of each interval; the pieces meet at the identical rationals −64 + ε₇, −41/4, −81/8, −15/2.
- **FW.2 (THEOREM).** Δ₇ < 0 on (−64, β₇) and Δ₇ > 0 on (β₇, 1), where β₇ ∈ (−41/4, −81/8) is a simple zero and the only zero of Δ₇ on (−64, 1).
- **FW.0 (OBSERVED).** β₇ ≈ −10.1907109; one sign change on a 1/8 grid over the window and a 1/64 grid on [−13, −15/2]; Δ₇ peaks near −10.06 and then decreases while staying positive down to ≈ 5.94·10¹⁸ at −15/2.

## Why It Matters
- It closes, for n = 7, FU's kept limit "zero count for n ≥ 7 below −15/2" and FT's "β₇ OPEN".
- The "exactly one crossing" picture now holds on full windows for n = 4, …, 7. This is the base for asking whether β_n is unique for every n ≥ 8, and how β_n moves (observed β₆ ≈ −7.32, β₇ ≈ −10.19; no rate claimed).

## Derivation
FW.2 coverage of (−64, 1), checked against GASKET.md and the script at b8bd81e:
- (−64, −64 + ε₇]: FU.1, Δ₇ < 0 (hand proof for every n, checked in DISC-0286). The left end of FW.1 equals FU.1's right end exactly: `joins()` checks `LO == -64 + 1/(fu.inv_r(7) + fu.L(7))`.
- [−64 + ε₇, −41/4]: FW.1 NEG, Δ₇ < 0.
- [−41/4, −81/8]: FW.1 SLOPE, Δ₇′ > 0. With Δ₇(−41/4) < 0 (the NEG cells cover the closed endpoint, and the point enclosure repeats it) and Δ₇(−81/8) > 0 (the POS cells cover it too), Δ₇ is strictly increasing there and has exactly one zero, which is simple (Δ₇′(β₇) > 0).
- [−81/8, −15/2]: FW.1 POS, Δ₇ > 0. Right end = FT.1's left end exactly (`END == ft.POS[0]`).
- [−15/2, −3]: FT.1, Δ₇ > 0 (36 cells, ≥ 1.1821·10⁴; DISC-0285).
- [−3, −1]: FL.2, which covers n ∈ {4, …, 11}, so it includes n = 7 (DISC-0277).
- [−1, 1): FF, which covers 2 ≤ n ≤ 10, so it includes n = 7 (DISC-0271).

All endpoints are shared exactly and every sign is strict, so there is no gap in the chain and there are no other zeros. FW.2 also agrees with FU.2's parity statement (an odd number of zeros in (−64 + ε₇, −15/2)): the count is 1.

Taylor cell form (FT's `enclose`, read at b8bd81e): Δ(c + h) ∈ Δ(c) + Δ′(c)[−r, r] + Δ″([a₀, a₁])·[0, r²]/2 for value cells, and Δ′(c) + Δ″([a₀, a₁])[−r, r] for slope cells, with Δ^{(j)} enclosed by Arb integration on [5^{EPS_EXP}, 5^M], a head bound on (0, 5^{EPS_EXP}] and FS.1 tails evaluated at the left endpoint α = a₀ (the worst case for t^{−α}). This is the standard Lagrange form; the "neg" branch of `certified()` (strict upper < 0) is used for the first time at n = 7 by FW.

## Assumptions
- Everything FU and FT assume: FL's product form, FS.1 tails, FS.2 window and derivatives under the integral.
- FU.1 (DISC-0286), FT.1 (DISC-0285), FL.2 (DISC-0277), FF (DISC-0271). All are cited, not re-run here (FU.1's proof was checked in DISC-0286; FU.1/FS.1 exact checks at n = 7, 8 are re-run inside FW's own script and printed True in the run log).
- Software: Arb's rigorous integrator (python-flint, as on this box).

## New Results
- THEOREM (repo): FW.1–FW.2 as above.
- OBSERVED (this archive, independent mpmath at 50 digits; see item 4):
  - Δ₇(−41/4) ≈ −3.95704181713·10²⁷; Δ₇(−81/8) ≈ +1.41175050429·10²⁷;
  - Δ₇(−10.19072) ≈ −3.540·10²³ < 0 < Δ₇(−10.1907) ≈ +4.254·10²³, so β₇ ∈ (−10.19072, −10.1907), consistent with FW.0's −10.1907109;
  - Δ₇′(−41/4) ≈ 1.0267·10²⁹, Δ₇′(−81/8) ≈ 8.7005·10²⁷;
  - Δ₇(−64 + ε₇) ≈ −6.725·10³¹⁷.

## Prior Art
Interval-arithmetic cell certification of the sign of a parameter integral, with a derivative cell to isolate a simple zero, is standard. Novelty is UNRESOLVED; no literature search was done.

## Novelty Analysis
The method is KNOWN, and the constants belong to this corpus. Novelty is UNRESOLVED. No world-first or patentability claim is made.

## Falsification Attempts
1. **Diff read and claim check.**
   - I read the full diff of b8bd81e (GASKET §Theorem FW, CLAIM_STATUS row, the new script, the new test) and FT's `I`/`enclose`/`certified` at the same commit.
   - Endpoints agree across the commit message, GASKET, CLAIM_STATUS, the script and the run log: −64 + ε₇ (ε₇ = 0.0168318), −41/4, −81/8, −15/2.
   - Counts agree everywhere: NEG 334 (160 MONO + 174 Taylor), SLOPE 5, POS 22; 334 + 5 + 22 = 361. Bounds −1.1004·10²⁷, 6.6629·10²⁷, 4.1121·10¹⁸; runtime 49800.7 s (13.8 h); 6 workers.
   - The FW.2 chain (FU.1 | FW.1 NEG | SLOPE | POS | FT.1 | FL.2 | FF) is as in Derivation, with shared exact endpoints. No gap.
2. **Tiling check from the run log** (`tiling.py`, repo code at b8bd81e for the partitions).
   - Initial partitions: NEG 218, SLOPE 4, POS 21; `joins()` True; `LO == -64 + eps(7)` True.
   - I parsed all 361 cell lines in run.log (endpoints printed to 8 decimals). Each matched, within 6·10⁻⁹, a unique exact dyadic sub-cell at its stated depth of an initial cell of its kind.
   - The repo's `covered()` on the reconstructed exact cells returned True for all three intervals.
   - Tallies: NEG depths 0/1/2 = 106/220/8 (112 of the 218 initial cells split; 106 + 112 = 218); MONO cells lie in [−64 + ε₇, −31.5], Taylor cells in [−31.5, −41/4]; every Taylor cell satisfies `taylor_ok(7, x0)`. SLOPE depths 0/1 = 3/2; POS depths 0/1 = 20/2.
   - Every NEG upper bound < 0, every SLOPE/POS lower bound > 0.
3. **Partial certificate re-run** (repo's own `job()` from gasket_fractional_n7_window.py at b8bd81e, called directly on the exact sub-cells; box load about 8–12 on 8 cores, 6 processes in parallel). Each cell certified on the required side:

   | Cell | Kind / method | My bound | Log | Wall |
   |---|---|---|---|---|
   | [−165/16, −41/4], tightest NEG | Taylor | ≤ −1.100390689845494·10²⁷ | −1.100390689845494·10²⁷ (identical) | 83 s |
   | [−649/64, −81/8], tightest SLOPE | Taylor, Δ₇′ | ≥ 6.662916389026807·10²⁷ | 6.662916389026807·10²⁷ (identical) | 64 s |
   | [−61/8, −15/2], tightest POS | Taylor | ≥ 4.1121508656426947·10¹⁸ | 4.1121508656426947·10¹⁸ (identical) | 79 s |
   | [−64 + ε₇, −64 + 2ε₇], first pole cell | MONO | Arb upper −2.3577510·10³¹⁷ (finite ball) | printed "−inf" | 81 s |
   | Δ₇(−41/4), point | Arb point | mid −3.9570418171318545·10²⁷, < 0 | mid −3.957·10²⁷ | 36 s |
   | Δ₇(−81/8), point | Arb point | mid 1.4117505042946904·10²⁷, > 0 | mid 1.412·10²⁷ | 30 s |

   The other 357 cells were not re-run, and the bisection decisions were not re-run either: I evaluated the logged sub-cells directly and did not reproduce the failure of their parent cells. The full 13.8 h certificate was not attempted.
4. **Independent sign sampling** (my own mpmath code at 50 digits, FL's product form re-typed, no repo code in the evaluation; integration in u = ln t over [−300, 100] with unit breakpoints plus an analytic leading-order tail; same evaluator as DISC-0287, which was cross-checked against the repo's exact f_n for n = 6, 7).
   - 30 equispaced points on [−64 + ε₇, −15/2] plus 11 extra points: Δ₇ < 0 at every point ≤ −10.19072 (from −6.7248·10³¹⁷ at −64 + ε₇ to −3.957·10²⁷ at −41/4), Δ₇ > 0 at every point ≥ −10.1907 (up to 1.565·10²⁷ at −10.0625, down to 5.9367·10¹⁸ at −7.5). One sign change, inside (−41/4, −81/8), at (−10.19072, −10.1907).
   - Δ₇′ > 0 at −41/4, −163/16, −649/64, −81/8 (1.0267·10²⁹ … 8.7005·10²⁷), matching FW.0's 1.03·10²⁹ … 8.70·10²⁷.
   - Each sampled value is on the right side of the certified bound of its cell: Δ₇(−41/4) = −3.957·10²⁷ ≤ −1.10·10²⁷; Δ₇′(−649/64) = 1.352·10²⁸ and Δ₇′(−81/8) = 8.70·10²⁷ ≥ 6.66·10²⁷; Δ₇(−61/8) = 1.629·10¹⁹ and Δ₇(−15/2) = 5.937·10¹⁸ ≥ 4.11·10¹⁸.
   - The point values at −41/4 and −81/8 agree with the repo's Arb point midpoints to 12 digits; Δ₇(−7.5) matches FT.3's 5.9367·10¹⁸.
5. **Tests.**
   - `pytest -k "N7Window or theorem_ft or theorem_fu_pole"`: 3 passed (1.4 s).
   - Full `tests/test_flux_identity.py`: 50 passed in 12.7 s.
6. **Doc vs code, minor items (not math issues).**
   - The run log prints the bound of the 7 NEG MONO cells nearest the pole (up to [−63.25, −63]) as "Delta_7 <= -inf". This is a float overflow in the printout only (`float(d.upper())` of a value below −1.8·10³⁰⁸); the certification test is done in Arb before conversion. I confirmed on the first cell that the Arb upper bound is the finite −2.3577510·10³¹⁷ ± 4.05·10³⁰⁸. The GASKET text does not quote these bounds, so nothing is misstated, but a reader of the log could take "−inf" for a non-finite enclosure.
   - The commit message says "FU.3 MONO cells + FT Taylor cells"; FT's Taylor `enclose` had been used only for "pos" (and FS-style "slope") before. FW is the first use of its "neg" branch. That branch is the same Lagrange form with the strict `upper() < 0` test, so this is accurate, just new code-path usage.
   - The work notes on the box (/workspace/flux-fw-notes/STATUS.md) still describe the repo as at ae140b7 with "Nothing committed"; they predate the commit. Not repo text.
   - As with FV, the per-cell log is not committed to the repo.

No contradiction found.

## Experimental Validation
Not applicable (pure mathematics).

## Mathematical Status
- THEOREM: FW.1–FW.2. β₇ ∈ (−41/4, −81/8) is the unique zero of Δ₇ on (−64, 1), and it is simple.
- OPEN:
  - the number of zeros of Δ_n, n ≥ 8, between the pole strip and −3;
  - the location and asymptotics of β_n;
  - complex α.
- OBSERVED: β₇ ≈ −10.1907109 and the mpmath values above.

## Patent Relevance
None.

## Related Discoveries
- DISC-0287 (FV) → DISC-0288. Label: mathematical. Same pipeline one step up; closes FV's kept limit "zero count n ≥ 7 below −15/2" for n = 7.
- DISC-0286 (FU) → DISC-0288. Label: mathematical. FU.1 supplies the pole strip (−64, −64 + ε₇]; FU.3's MONO cells are reused; FU.2's odd count at n = 7 is settled as 1.
- DISC-0285 (FT) → DISC-0288. Label: mathematical. FT.1 supplies [−15/2, −3]; FT's Taylor cells are reused; FT's "β₇ OPEN" now located.
- DISC-0277 (FL) → DISC-0288. Label: mathematical. FL.2 gives Δ₇ > 0 on [−3, −1].
- DISC-0271 (FF) → DISC-0288. Label: mathematical. FF gives Δ₇ > 0 on [−1, 1).

## Open Questions
- Is β_n unique on (−2^{n−1}, 1) for n ≥ 8? DISC-0286 observes a single sign change of Δ₈ in (−15.98, −7.98).
- Where does β_n go as n → ∞?
- Complex α.

## Next Experiments
- Run the same pipeline at n = 8 (pole at −128). Cell counts and the per-cell cost both grow; n = 7 already took 13.8 h on a loaded box.
- Commit the per-cell log (or a hash of it) to the repo, so the 361-cell list has repo provenance.
- Print Arb bounds as strings (not floats) in the log so the near-pole MONO cells do not show "−inf".

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout b8bd81ef28923487d56bdcdefaeef368d47686f8
python3 scripts/gasket_fractional_n7_window.py 6   # ~13.8 h wall on a loaded box (repo), expect 361 cells, "covered True" x3, "FW certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k "N7Window"
```
Single-cell spot check (as in item 3): `python3 -c "import sys; sys.path.insert(0,'scripts'); import gasket_fractional_n7_window as fw; from fractions import Fraction as F; print(fw.job(('neg', F(-165,16), F(-41,4))))"` (about 83 s here).

## Evidence Log
- 2026-12-06 ~5:58–6:15 AM EST:
  - Read the diff, the script and FT's enclosure code; claim check.
  - Tiling check against /workspace/flux-fw-notes/run.log.
  - 4-cell + 2-endpoint re-run with the repo code.
  - 45-point mpmath sampling (41 values of Δ₇, 4 of Δ₇′).
  - pytest subset and full suite.
  - Scratch: /workspace/corpus-discovery-fw/ (tiling.py, cellrun.py, polecell.py, indep.py, c_*.out, indep.out, tiling.out, pytest.out, pytest_full.out).
  - Total compute about 12 min wall, spread over up to 9 processes.

## Change History
- 2026-12-06 ~6:15 AM EST: created.
