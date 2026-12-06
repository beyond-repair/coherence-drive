# Discovery: Theorem FT, the n = 7 step below −3: Δ₇ = G₈ − G₇ > 0 on all of [−15/2, −3] (monotonicity in n HOLDS there at n = 7; no crossing on this window, unlike n = 4, 5, 6)

## Discovery ID
DISC-0285

## Status
THEOREM (mathematical sense only) for FT.1–FT.2.
- FT.1 is a certified Arb cell enclosure (256 bit, Taylor expansion with Lagrange remainder, FS.1 tails). The repo ran it; I did not re-run the full certificate (see Falsification Attempts, item 3).
- FT.2 follows from FT.1 together with FL.2 and FF, which are cited, not re-run.
- FT.3 (float values Δ₇(−3) ≈ 1.42985·10⁴, Δ₇(−7.5) ≈ 5.9367·10¹⁸) is OBSERVED only.

The method is KNOWN: interval arithmetic with Taylor/Lagrange cells. Novelty is UNRESOLVED. These are functions on a graph, not a flux and not thrust (the repo says the same).

**Status change:**
- DISC-0284 (FS): the kept limit "n ≥ 7 steps below −3" is settled for n = 7 on [−15/2, −3] (THEOREM: Δ₇ > 0 there). Still OPEN: Δ₇ below −15/2 (down to −64), steps n ≥ 8 below −3, Δ₄, Δ₅, Δ₆ below −15/2, and complex α.

**What is notable, stated precisely.** For n = 4, 5, 6 the step Δ_n = G_{n+1} − G_n has a certified zero β_n on [−15/2, −3] (β₄ ≈ −3.380, β₅ ≈ −5.1037764, β₆ ≈ −7.3246765; DISC-0281/0282, DISC-0283, DISC-0284). n = 7 is the first n ≥ 4 whose step has NO zero on [−15/2, −3]. So the n = 4, 5, 6 failure pattern does not continue into this window. That is all FT proves. It does not say β₇ is absent. The repo keeps "any β₇ < −15/2" OPEN and does not claim one exists. My own mpmath run (OBSERVED, not certified; Falsification Attempts, item 4) finds that Δ₇ changes sign between −11 and −10, so a crossing below −15/2 is likely; bisection gives β₇ ≈ −10.1907. The leftward drift of the crossings may simply continue past the window edge.

## Date Discovered
2026-11-29. The commit is from 9:57 PM EST; it was filed at about 11:30 PM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit 9adacd70c1093046f5c10ce83c3ba402663766b9 (2026-11-30T02:57:10Z = 2026-11-29 9:57 PM EST). Parent: e5cb2bc21a3a (Theorem FS, DISC-0284).

## Original Evidence
- GASKET.md §Theorem FT (new section, +12 lines including a Reproduce line).
- scripts/gasket_fractional_below_minus3_n7.py (new, 199 lines; exits 1 on failure).
  - `fs1_check(n)` repeats FS.1's exact-rational coefficient checks for n ≤ 8, with a negative control (C = 10⁻⁶ must be rejected at n = 3).
  - Evaluator `I(j, a0, a1)` and the Taylor/Lagrange enclosure are FS's, now for f₇, f₈. FS.1 tails use C₇, C₈ with k₇ = 65, k₈ = 129 and T = 5^{60}. Head: t ≤ 5^{−30}. Blocks [5^m, 5^{m+1}], m = −30..59, by `acb.integral` (rel_tol 2^{−34}).
  - POS = (−15/2, −3, 9): 9 initial cells of width 1/2, adaptively bisected up to MAXD = 6. A cell is accepted only if the whole enclosure has lower bound > 0. Coverage is checked exactly with rational endpoints.
- CLAIM_STATUS.md: one new row.
- tests/test_flux_identity.py: +14 lines (`BelowMinus3N7Tests.test_theorem_ft_n7_step_positive`).
  - `fs1_check(7)`.
  - Float Simpson signs of Δ₇ at 9 points in [−7.5, −3].
  - Values at −3 (14298.5446) and −7.5 (5.93667138·10¹⁸), each to 6 places.

## Discovery
Setting (FL's product form, as in DISC-0284): Z₀ = 5^{−n}t, Z_{k+1} = Z_k(Z_k + 5), P = ∏_{k<n} (5/3)(Z_k+3)/(Z_k+5), 1/R = 3P + (t/2)·3^{−n}·(1 + (3/5)^n P), f_n = 1/(2·(1/R)·(5 + Z_{n−1})), G_n(α) = ∫₀^∞ t^{−α} f_n dt, Δ_n = G_{n+1} − G_n. By FS.2, G₇ is finite on (−64, 1) and G₈ on (−128, 1), so Δ₇ is real-analytic on (−64, 1).
- **FT.1 (THEOREM; Arb, 256 bit).** Δ₇ > 0 on all of [−15/2, −3].
  - Per the repo: 36 cells of width 1/8 (9 initial cells of width 1/2, each bisected twice).
  - Lower bounds run from ≥ 1.51·10¹⁸ (cell [−15/2, −59/8]) down to ≥ 1.1821·10⁴ (cell [−25/8, −3], the minimum).
  - Enclosure, as in FR.1/FS.3: Δ ∈ I₀(c) + I₁(c)[−r, r] + ½I₂(cell)[0, r²].
- **FT.2 (THEOREM, consequence).** FL.2 gives G_{n+1} > G_n for n = 4..11 on [−3, −1], and FF covers [−1, 1). Together with FT.1: G₈ > G₇ on all of [−15/2, 1), and Δ₇ has no zero on [−15/2, −3]. Any β₇ lies below −15/2 (OPEN; not claimed to exist).
- **FT.3 (OBSERVED).** Repo float Simpson values: Δ₇(−3) ≈ 1.42985·10⁴, Δ₇(−7) ≈ 1.0698·10¹⁷, Δ₇(−7.5) ≈ 5.9367·10¹⁸.

## Why It Matters
FT is the first step at n ≥ 4 where the certified picture on [−15/2, −3] is monotone: G₈ > G₇ all the way from −15/2 to 1. For n = 4, 5, 6 the corresponding steps fail somewhere in this window. FT shows that this failure does not happen at n = 7 inside [−15/2, −3]. It does not show that the failure stops for good. This is about functions on a graph; it says nothing about flux or thrust.

## Derivation
- **Tiling.** [−15/2, −3] has length 9/2. 9 initial cells of width 1/2 (9·1/2 = 9/2), each bisected twice, give 36 cells of width 1/8 (9/2 ÷ 1/8 = 36). These tile the interval with no gaps or overlaps: the endpoints are −15/2 + i/8, i = 0..36, and the last cell is [−25/8, −3]. The code does not fix the cell count; the adaptive rule produces it. So "36 cells of width 1/8" describes the repo's run. The run log is not committed, and I did not reproduce the full run.
- **Tail.** |f₈ − f₇| ≤ f₈ + f₇ ≤ C₈t^{−129} + C₇t^{−65} on t ≥ T = 5^{60} by FS.1. The script takes p = a₀ + k (a₀ = left cell end), which is the worst case on t ≥ T > 1. The smallest p − 1 is 64 − 7.5 = 56.5 > 0, so `assert p > 1` holds.
- **Head.** As in FS: |f₈ − f₇| is enclosed on the ball [0, 5^{−30}], and t^{−α} ≤ ε^{−α} there because −α > 0.
- **FT.2.** Concatenating the three intervals [−15/2, −3], [−3, −1] and [−1, 1) on which Δ₇ > 0 is certified.

## Assumptions
- FL's product form of f_n, and that it equals FL's exact rational form N_n/D_n (the script evaluates N/D by Horner).
- FS.1 and FS.2 (DISC-0284), FE.3's differentiation under the integral.
- FL.2 and FF for FT.2. Both are cited, not re-run here.
- Software: Arb's rigorous integrator (python-flint 0.9.0 on this box).
- As in FO–FS, the integrand uses `z.log()` without `analytic=an`. DISC-0284 found the strict variant gave byte-identical results at n = 6. I did not re-test that at n = 7.

## New Results
- Δ₇ > 0 on [−15/2, −3] (THEOREM), and hence G₈ > G₇ on [−15/2, 1).
- Observed in my run (not certified): Δ₇ is decreasing in α across [−7.5, −3] (Δ₇′ < 0 at 5 sample points), so on this window its smallest value is at −3, Δ₇(−3) = 14298.5446468912.
- Observed (not certified, outside FT): Δ₇(−10) ≈ +1.3232·10²⁷, Δ₇(−11) ≈ −5.1844·10³¹, Δ₇(−12) ≈ −1.2964·10³⁶. A bisection on (−11, −10) (14 steps, 40 digits) brackets a sign change in (−10.19073486, −10.19067383), so β₇ ≈ −10.1907 is observed. It is not certified, and the repo does not claim it.

## Prior Art
This is standard interval-analysis sign certification with Taylor/mean-value forms. Novelty is UNRESOLVED; no literature search was done.

## Novelty Analysis
The method is KNOWN, and the constants belong to this corpus. Novelty is UNRESOLVED.

## Falsification Attempts
1. **Doc vs code.**
   - The cell count and width in the commit message, GASKET.md, CLAIM_STATUS.md and the script docstring agree with each other (36 cells of width 1/8, from 9 initial cells of width 1/2 bisected twice) and with POS = (−15/2, −3, 9).
   - Minor slip: the test docstring says "cells of width <= 1/2". That is true but loose; the reported cells have width 1/8. No numerical claim depends on it.
   - Timing wording in GASKET.md: "2344.8 s wall" in one place and "39 min wall" in the Reproduce comment agree (2344.8 s ≈ 39.1 min). The "~150 s CPU per initial cell was measured at width 1/16" remark refers to a different cell width than the final run. This is a wording oddity, not a claim.
   - No count/width contradiction like the one in FR's GASKET.md was found.
2. **pytest** `-k BelowMinus3N7`: 1 passed (1.57 s). `fs1_check(n)` returned all-True for n = 1..8.
3. **Repo certificate.**
   - The full run (repo: 2344.8 s wall, 56 min CPU) was not re-run, given the time box and a box at load ~27–30.
   - Instead I ran two initial cells of the repo's own `job()` separately (my wrapper imports the repo script at 9adacd7): cell 0 = [−15/2, −7] and cell 8 = [−7/2, −3], the latter containing the minimum. Both reproduced exactly, each at depth 2 (4 cells of width 1/8):
     - Cell 0 lower bounds: 1.5100911717480847·10¹⁸, 5.556187984571482·10¹⁷, 2.048881900661241·10¹⁷, 7.57420406439263·10¹⁶ (cells [−15/2, −59/8], [−59/8, −29/4], [−29/4, −57/8], [−57/8, −7]).
     - Cell 8 lower bounds: 144146.657, 62134.448, 26993.042, 11821.287 (cells [−7/2, −27/8], …, [−25/8, −3]).
     - These match the repo's extreme bounds ≥ 1.51·10¹⁸ and ≥ 1.1821·10⁴. Each is below my mpmath values at the corresponding cell endpoints (e.g. 11821.3 < Δ₇(−3) = 14298.5, 26993.0 < Δ₇(−3.125) = 32823.4).
     - Wall time: 918 s and 990 s (single process each, box load ~28).
     - The other 7 initial cells (on [−7, −7/2]) were not re-run. For them I rely on the repo's run and my mpmath grid.
4. **Independent mpmath check** (40 digits; no repo code imported). Same definition and method as DISC-0284 item 6, for n = 7, 8.
   - Method: integration in u = ln t over [−300, 80] with breakpoints, plus an analytic leading-order tail beyond e^{80}. The tail is ≤ 10^{−1600} in size. Leading coefficients: 1.504460293·10³¹⁶ (n = 7, k = 65; same as DISC-0284) and 1.824838698·10⁷¹⁹ (n = 8, k = 129).
   - Grid: 45 points (step 1/8 on [−7.5, −3], plus −7.4375 and step 1/64 on [−3.125, −3]). All values are > 0, and there is no sign change.
   - Endpoints against FT.3 and the test values:
     - Δ₇(−3) = 14298.5446468912 (FT.3 ≈ 1.42985·10⁴; test 14298.5446; certified ≥ 1.1821·10⁴).
     - Δ₇(−7.5) = 5.93667137856229·10¹⁸ (FT.3 ≈ 5.9367·10¹⁸; test 5.93667138·10¹⁸).
     - Δ₇(−7) = 1.0697911202866·10¹⁷ (GASKET ≈ 1.0698·10¹⁷).
     - Δ₇(−59/8) = 2.167·10¹⁸, above the first cell's bound of ≥ 1.51·10¹⁸.
   - Sample values: Δ₇(−6) = 4.0314·10¹³, Δ₇(−5) = 1.9796·10¹⁰, Δ₇(−4) = 1.3627·10⁷, Δ₇(−3.125) = 32823.44.
   - Δ₇′ computed directly: −4.791·10¹⁹ (−7.5), −3.130·10¹⁴ (−6), −9.656·10⁷ (−4), −512193.7 (−3.25), −94587.46 (−3). All negative.
   - Runtime 2 min 46 s wall (4 workers).
5. **Below the window** (OBSERVED, beyond FT; not claimed by the repo).
   - Δ₇ = +3.400·10²⁰ (−8), +1.102·10²⁴ (−9), +1.323·10²⁷ (−10), −5.184·10³¹ (−11), −1.296·10³⁶ (−12), −3.44·10⁵³ (−16), −3.06·10⁹⁰ (−24), −1.19·10¹³⁰ (−32).
   - At −10, −11 and −12, G₈ and G₇ were computed separately at 40 and at 60 digits and agree to all 15 printed digits. For example, at −11: G₈ = 7.97083607173005·10³³ and G₇ = 8.02267973928946·10³³. At 60 digits the quadrature error estimates are ≤ 2·10^{−27}.
   - Bisection: a sign change bracketed in (−10.19073486, −10.19067383).
   - So a sign change of Δ₇ in (−11, −10) is strongly indicated numerically. This does not contradict FT, whose claim stops at −15/2, and the repo explicitly leaves β₇ < −15/2 OPEN.

No contradiction found.

## Experimental Validation
Not applicable (pure mathematics).

## Mathematical Status
THEOREM (FT.1–FT.2). FT.3 is OBSERVED. Below −15/2: OPEN (the archive's mpmath run indicates a sign change near −10.1907, OBSERVED only).

## Patent Relevance
None.

## Related Discoveries
- DISC-0284 (FS) → DISC-0285. Label: mathematical. FS's kept limit "n ≥ 7 below −3" is settled for n = 7 on [−15/2, −3]. FT reuses FS's evaluator, FS.1 tails (C₇, C₈) and FS.2's window (−64, 1).
- DISC-0283 (FR) → DISC-0285. Label: mathematical. FR's Taylor/Lagrange cell enclosure and float evaluator (`float_delta`) are reused. FR proved a kept failure at n = 5 (β₅ ≈ −5.1037764); n = 7 has no such failure on [−15/2, −3].
- DISC-0279 (FN) → DISC-0285. Label: mathematical. FN's finiteness window / tail-bound line (now FS.1–FS.2 for every n) supplies the n = 7, 8 tails and the window (−64, 1).
- DISC-0277 (FL) → DISC-0285. Label: mathematical. FL's product/rational form; FL.2 (G₈ > G₇ on [−3, −1]) is used in FT.2.
- DISC-0271 (FF) → DISC-0285. Label: mathematical. FF (G₈ > G₇ on [−1, 1)) is used in FT.2.

## Open Questions
- Sign of Δ₇ on (−64, −15/2). The archive observes a sign change in (−11, −10); this is not certified.
- Steps n ≥ 8 below −3.
- Δ₄, Δ₅, Δ₆ below −15/2.
- Complex α.
- Closed form and asymptotics of β_n.

## Next Experiments
- Run the FT pipeline for Δ₇ on [−12, −15/2] to certify (or refute) the observed crossing in (−11, −10).
- Run it for G₉ − G₈ on [−15/2, −3].

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout 9adacd70c1093046f5c10ce83c3ba402663766b9
python3 scripts/gasket_fractional_below_minus3_n7.py 8   # ~39 min wall on a loaded box (repo), expect "FT certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k BelowMinus3N7
```

## Evidence Log
- 2026-11-29 ~11:05–11:30 PM EST:
  - pytest 1 passed; `fs1_check` OK for n = 1..8.
  - Doc vs code check (above).
  - Partial certificate re-run (two initial cells) as above; full certificate not re-run.
  - Independent mpmath 45-point grid, Δ₇′ samples, and below-window exploration at 40/60 digits as above.

## Change History
- 2026-11-29 ~11:30 PM EST: created.
- 2026-11-30 ~12:45 AM EST: status note. The open item "any β₇ < −15/2 OPEN (not claimed to exist)" is resolved by Theorem FU (informational-flux-identity fa9497530fb7; DISC-0286): Δ₇ < 0 on (−64, −64 + ε₇] (FU.1, ε₇ ≥ 0.01683), so with FT.1 Δ₇ has a sign change (odd zero count) in (−64 + ε₇, −15/2), and every zero of Δ₇ on (−64, 1) lies there. β₇ therefore EXISTS (THEOREM); n = 7 is a kept failure of monotonicity, further left. The observed bracket above, (−10.19073486, −10.19067383), lies inside the proved interval and is consistent with it; it remains OBSERVED (uniqueness and location not certified). The text above is kept as first written.
- 2026-12-06 ~6:15 AM EST: status note. "Any β₇ < −15/2" (OPEN here; existence made THEOREM by DISC-0286) is now located by Theorem FW (informational-flux-identity b8bd81ef2892; DISC-0288): β₇ ∈ (−41/4, −81/8) is the unique, simple zero of Δ₇ on (−64, 1) (THEOREM). The OBSERVED bracket (−10.19073486, −10.19067383) recorded above lies inside it. The text above is kept as first written.
