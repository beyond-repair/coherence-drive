# Discovery: Theorem FQ, the sign of G₅ − G₄ between the FO/FP witnesses: Δ₄ < 0 on [−15/2, −7/2], Δ₄ > 0 on [−13/4, −3], so β₄ is the only zero on [−15/2, −3]

## Discovery ID
DISC-0282

## Status
THEOREM (mathematical sense only) for FQ.1–FQ.2. FQ.1 is a certified Arb cell enclosure with FN.2 tails; FQ.2 follows from FQ.1 together with FP.2 and FO.2. The method is KNOWN: interval arithmetic and cell enclosures. Novelty is UNRESOLVED.

**Status change:**
- DISC-0281 (FP): the kept limit "sign of Δ₄ between witnesses outside the bracket" becomes THEOREM on [−15/2, −7/2] (Δ₄ < 0) and [−13/4, −3] (Δ₄ > 0). The interval (−8, −15/2) stays OPEN.

## Date Discovered
2026-11-29. The commit is from 5:19 PM EST; it was filed at about 6:10 PM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit aa84ff2bf8cb4ff764c6e3488b9cb51d9b136738 (2026-11-29T22:19:19Z = 2026-11-29 5:19 PM EST). Parent: 214bbd54fb46 (Theorem FP, DISC-0281).

## Original Evidence
- GASKET.md §Theorem FQ (new section, +9 lines including a Reproduce line).
- scripts/gasket_fractional_below_minus3_sign.py (new, 90 lines; exits 1 on failure). It reuses FO's evaluator (scripts/gasket_fractional_below_minus3_crossing.py), with α as an Arb ball on each cell.
- CLAIM_STATUS.md: one new row.
- tests/test_flux_identity.py: +11 lines (class BelowMinus3SignTests, float sanity check).

## Discovery
- **FQ.1.** Δ₄(α) = G₅(α) − G₄(α) = ∫₀^∞ t^{−α}(f₅ − f₄) dt has a certified sign on two intervals.
  - Positive cells: 16 cells of width 1/64 cover [−13/4, −3]. Every lower endpoint is > 0. The weakest bound is 5.87·10⁴ (58708.3, cell [−193/64, −3]); the largest is 8.71·10⁴ (cell [−51/16, −203/64]).
  - Negative cells: [−15/2, −7/2] starts as 8 cells of width 1/2, and adaptive bisection gives 20 cells. Every upper endpoint is < 0. They run from < −7.17·10¹⁹ (cell [−15/2, −7]) to < −1.15·10⁵ (−115129, cell [−113/32, −7/2]).
  - A cell counts only if its whole enclosure has one sign; midpoint signs are never used. Head (t ≤ 5^{−30}): sup|f₅ − f₄| · ε^{1−α}/(1−α). Blocks [5^m, 5^{m+1}] for m = −30..59. Tail (t ≥ 5^{60}): C_n·5^{60(1−p)}/(p−1), with p = a₀ + k_n.
- **FQ.2.** G₅ < G₄ on [−15/2, β₄) and G₅ > G₄ on (β₄, −3]. β₄ ∈ (−7/2, −13/4) is the unique zero of Δ₄ on [−15/2, −3], and it is simple (FP.2). With FL.2 (G₅ > G₄ on [−3, −1], cited in FO.3), β₄ is the only sign change of Δ₄ on [−15/2, −1].

## Why It Matters
FQ settles the sign of the n = 4 step everywhere on [−15/2, −3] except the bracket FP already settled. That pins down the start index k(α) of monotonicity in n at the step n = 4 between −15/2 and −3. This concerns functions on a graph; it says nothing about flux or thrust.

## Derivation
FQ.1 is a direct enclosure, so no new analysis is needed beyond checking the bounds. I re-derived both:
- Head: ∫₀^ε t^{−α} dt = ε^{1−α}/(1−α) for α < 1.
- Tail: ∫_T^∞ t^{−α}·C t^{−k} dt = C·T^{1−α−k}/(α+k−1). It converges when α > 1 − k: for n = 4 (k = 9) that means α > −8, and for n = 5 (k = 17) it means α > −16. On t ≥ T > 1 the worst case is α = a₀, the cell's left end. Every cell has a₀ ≥ −15/2, so p − 1 ≥ 1/2 > 0.

FQ.2 combines the sign-definite intervals with FP's strictly increasing Δ₄ on [−7/2, −13/4].

## Assumptions
- FL's exact rational form of f_n.
- FN.2 tail constants C_n, k_n, T_n, with 5^{60} ≥ T_n (asserted in the script).
- python-flint Arb integration encloses the integral for every α in the parameter ball (inclusion monotonicity; the same practice as in FO/FP).
- FL.2 for the [−3, −1] extension in FQ.2 (cited, not re-run here).

## New Results
Δ₄ < 0 on [−15/2, −7/2], Δ₄ > 0 on [−13/4, −3], and β₄ is the unique zero on [−15/2, −3]. Observed (my run, not certified): β₄ ≈ −3.37958060950639 (mpmath Newton, same as DISC-0281).

## Prior Art
Standard interval-analysis sign certification on parameter cells. Novelty is UNRESOLVED.

## Novelty Analysis
The method is KNOWN and the constants are internal to the corpus. Novelty is UNRESOLVED.

## Falsification Attempts
1. Repo script at aa84ff2: "certified cells: POS 16, NEG 20", "FQ certified", EXIT 0. My run took 55.9 s wall (4 workers); the repo reports 543.7 s on a loaded box. The printed bounds match the commit text: POS min 58708.3, NEG last −115129, first −7.16628·10¹⁹.
2. pytest `-k BelowMinus3SignTests`: 1 passed (0.44 s). This is a float sanity check only.
3. Coverage: I parsed the 36 printed cells as exact rationals. POS cells tile [−13/4, −3] and NEG cells tile [−15/2, −7/2] with no gaps or overlaps.
4. Tail applicability: I re-ran FN's `certify` for n = 4, 5.
   - Results: k = 9, 17; T = 32768, 262144 ≤ 5^{60}; tail shift-positivity True; D_n has no root on [0, ∞).
   - C₄ ≈ 1.886·10²⁴ and C₅ ≈ 2.010·10⁵⁸. These are ≥ the leading coefficients I measured independently (9.43·10²³ and 1.005·10⁵⁸).
   - The FN.2 tail is integrable on every cell because p − 1 ≥ 1/2. FN.3's finiteness window (−8, 1) for n = 4 contains [−15/2, −3].
5. Stricter Arb variant (my own patched copy, not committed to the repo):
   - Concern: the integrand uses `z.log()` without `analytic=an`, so Arb's holomorphy check on the branch cut is not enforced. This pattern is inherited from FO/FP.
   - I replaced it with `z.log(analytic=an)` and re-ran all cells: EXIT 0, "FQ certified" (83.1 s), and all 36 printed bounds were identical to the original run.
   - So the missing flag does not change the result here.
6. Independent mpmath check (40 digits; no repo code imported):
   - Method: f_n is built straight from the recursive definition (Z₀ = 5^{−n}t, Z_{k+1} = Z_k(Z_k + 5), P_n, 1/R, f_n). Integration is in u = ln t over [−120, 80], with an analytic leading-order tail beyond e^{80}.
   - Grid: 91 points, step 0.05, over [−7.5, −3]. Every value on [−7.5, −3.5] is < 0; the one closest to 0 is −706257.188 at −3.5. Every value on [−3.25, −3] is > 0; the smallest is 67073.892 at −3.0. The only sign change is between −3.40 and −3.35, and Newton gives β₄ = −3.37958060950639.
   - Comparison with repo numbers: Δ₄(−3.5) = −706257.188070, matching FO.2's [−706257.18807 ± 1.97·10⁻⁶]. Δ₄(−3.25) = 129466.435649, matching FO.2's [129466.435649 ± 6.06·10⁻⁷]. Δ₄(−7) = −7.2267·10¹⁹ and Δ₄(−3) = 67073.89, matching GASKET's ≈ −7.2·10¹⁹ and 6.7·10⁴.
   - Every certified cell bound is consistent with these values: 58708 < 67074 on the POS side; on the NEG side, −1.15·10⁵ > −7.06·10⁵ and −7.17·10¹⁹ > −7.23·10¹⁹.

No contradiction found.

## Experimental Validation
Not applicable (pure mathematics).

## Mathematical Status
THEOREM (FQ.1–FQ.2).

## Patent Relevance
None.

## Related Discoveries
- DISC-0281 (FP) → DISC-0282. Label: mathematical. FP's kept limit, the sign between witnesses, is closed on [−15/2, −7/2] ∪ [−13/4, −3]; FP.2 supplies uniqueness on the bracket.
- DISC-0280 (FO) → DISC-0282. Label: mathematical. FO's evaluator and witnesses.
- DISC-0279 (FN) → DISC-0282. Label: mathematical. FN.2 tails, FN.3 finiteness window.
- DISC-0277 (FL) → DISC-0282. Label: mathematical. FL.2 positivity on [−3, −1] used in FQ.2's extension to [−15/2, −1].

## Open Questions
- Sign of Δ₄ on (−8, −15/2). G₄ → ∞ at −8 and the tail bound blows up. The repo expects it to be negative but does not claim it.
- Steps n ≥ 5 below −3 (G₆ − G₅ on (−16, −3]); n ≥ 7; complex α.

## Next Experiments
- Certify Δ₄ < 0 on (−8, −15/2], for example with an explicit divergence-rate lower bound on G₄ near −8.
- Repeat the FO→FQ pipeline for G₆ − G₅ on (−16, −3].

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout aa84ff2bf8cb4ff764c6e3488b9cb51d9b136738
python3 scripts/gasket_fractional_below_minus3_sign.py 4   # ~1-9 min, expect "FQ certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k BelowMinus3SignTests
```

## Evidence Log
- 2026-11-29 ~6:05 PM EST: repo script EXIT 0 (55.9 s wall); pytest 1 passed; cell coverage gapless; FN.2 certify re-run; strict `analytic=an` variant EXIT 0 with identical bounds; independent mpmath 91-point grid, sign pattern, and Newton root as above.

## Change History
- 2026-11-29 ~6:10 PM EST: created.
- 2026-11-29 ~7:10 PM EST: status note. The open item "n ≥ 5 below −3" is settled for n = 5 by Theorem FR (informational-flux-identity 0f42b654de0c; DISC-0283): Δ₅ = G₆ − G₅ < 0 on [−15/2, −41/8], > 0 on [−81/16, −3], with a unique simple zero β₅ ∈ (−41/8, −81/16). Steps n ≥ 6 below −3 stay OPEN. The text above is kept as first written.
