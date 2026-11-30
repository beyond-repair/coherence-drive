# Discovery: Theorem FS, FN's tail bound for every n (finiteness window (−2^{n−1}, 1) for all n) and the n = 6 step below −3: Δ₆ = G₇ − G₆ < 0 on [−15/2, −59/8], Δ₆′ > 0 on [−59/8, −29/4], Δ₆ > 0 on [−29/4, −3]; unique simple zero β₆ (kept failure of monotonicity at n = 6)

## Discovery ID
DISC-0284

## Status
THEOREM (mathematical sense only) for FS.1–FS.4.
- FS.1 is a short hand proof valid for every n ≥ 1, cross-checked with exact rationals for n = 1..8. I checked every step of the proof and also ran my own exact and numerical checks (below).
- FS.2 follows from FS.1 by the standard dominated-convergence / Morera argument (FE.3's argument, now for every n).
- FS.3 is a certified Arb cell enclosure: Taylor expansion with Lagrange remainder, FS.1 tails.
- FS.4 follows from FS.3. It is a KEPT FAILURE of monotonicity in n at n = 6 (certified: G₇ < G₆ on [−15/2, β₆)).
- FS.5 (β₆ ≈ −7.32468) is OBSERVED only.

The method is KNOWN: elementary comparison bounds, dominated convergence, interval arithmetic with Taylor/Lagrange cells. Novelty is UNRESOLVED. These are functions on a graph, not a flux and not thrust.

**Status change:**
- DISC-0283 (FR): the kept limit "n ≥ 6 steps below −3" is settled for n = 6 on [−15/2, −3]. Still OPEN: steps n ≥ 7 below −3, (−32, −15/2) for Δ₆, (−16, −15/2) for Δ₅, and complex α.
- DISC-0279 (FN): status extension, with history preserved. FN.2's tail bound |f_n| ≤ C_n t^{−k_n} was certified for n ≤ 6 and t ≥ T_n. FS.1 now proves it for **every** n and **every** t > 0, with the same constant C_n = 3^n·5^{n·2^{n−1}}, which equals FN's 2·|lead N_n / lead D_n|. FN.3's window (−2^{n−1}, 1) now holds for every n (FS.2).

## Date Discovered
2026-11-29. The commit is from 7:17 PM EST; it was filed at about 8:25 PM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit e5cb2bc21a3aa60c35e52f5b4a86db6b58d10996 (2026-11-30T00:17:02Z = 2026-11-29 7:17 PM EST). Parent: 0f42b654de0c (Theorem FR, DISC-0283).

## Original Evidence
- GASKET.md §Theorem FS (new section, +17 lines including a Reproduce line).
- scripts/gasket_fractional_below_minus3_n6.py (new, 214 lines; exits 1 on failure).
  - `fs1_check(n)` does FS.1's exact-rational coefficient checks on FL's N_n/D_n, with a negative control.
  - The evaluator I_j and the Taylor/Lagrange cell test are FR's, with FS.1 tails (C₆, C₇; k₆ = 33, k₇ = 65; T = 5^{60}).
- CLAIM_STATUS.md: one new row.
- tests/test_flux_identity.py: +26 lines (`GeneralTailN6Tests.test_theorem_fs_general_tail_and_n6_step`).
  - Exact FS.1 checks for n ≤ 6.
  - FS.1 bounds on float f₆, f₇.
  - Float Simpson signs of Δ₆ at 11 points and Δ₆′ at 4 points.
  - Two mpmath comparison values.

## Discovery
Setting (FL's product form): Z₀ = 5^{−n}t, Z_{k+1} = Z_k(Z_k + 5), P = ∏_{k<n} (5/3)(Z_k+3)/(Z_k+5), 1/R = 3P + (t/2)·3^{−n}·(1 + (3/5)^n P), f_n = 1/(2·(1/R)·(5 + Z_{n−1})), k_n = 2^{n−1} + 1, G_n(α) = ∫₀^∞ t^{−α} f_n dt.
- **FS.1 (every n ≥ 1).**
  - Range: 0 < f_n ≤ 1/30.
  - Upper bound: f_n(t) ≤ C_n t^{−k_n} for all t > 0, with C_n = 3^n·5^{n·2^{n−1}}.
  - Lower bound: f_n(t) ≥ c_n t^{−k_n} for t ≥ 5^n, with c_n = (3^n/8)(5^n/6)^{2^{n−1}}.
- **FS.2 (every n).** ∫₀^∞ t^{−Re α}|f_n| dt < ∞ iff −2^{n−1} < Re α < 1. On that strip G_n is holomorphic, and all α-derivatives can be taken under the integral. In particular G₇ is real-analytic on (−64, 1) and Δ₆ = G₇ − G₆ on (−32, 1).
- **FS.3 (Arb, 256 bit).** Each cell is enclosed as in FR.1: Δ ∈ I₀(c) + I₁(c)[−r, r] + ½I₂(cell)[0, r²], and Δ′ ∈ I₁(c) + I₂(cell)[−r, r]. A cell counts only if the whole enclosure is strictly on the required side of 0.
  - NEG: 2 cells of width 1/16 cover [−15/2, −59/8], with Δ₆ ≤ −4.67·10¹⁷ and ≤ −6.48·10¹⁶.
  - SLOPE: 4 cells of width 1/32 cover [−59/8, −29/4]. Δ₆′ ≥ 2.34·10¹⁸ in the first cell, down to ≥ 1.08·10¹⁷ in the last.
  - POS: 68 cells of width 1/16 cover [−29/4, −3], with Δ₆ ≥ 7.92·10¹⁶ down to ≥ 3.63·10⁴ (cell [−49/16, −3]).
  - Head: t ≤ 5^{−30}. Blocks [5^m, 5^{m+1}], m = −30..59, by `acb.integral`. Tail: t ≥ 5^{60}, by FS.1.
- **FS.4 (KEPT FAILURE of monotonicity at n = 6).**
  - Δ₆ has exactly one zero β₆ on [−15/2, −3]. It lies in (−59/8, −29/4) = (−7.375, −7.25) and is simple.
  - G₇ < G₆ on [−15/2, β₆), and G₇ > G₆ on (β₆, −3].
  - With FL.2 (G₇ > G₆ on [−3, −1]; n = 4..11) and FF (on [−1, 1); 2 ≤ n ≤ 10), β₆ is the only sign change of Δ₆ on [−15/2, 1).
- **FS.5 (OBSERVED).** β₆ ≈ −7.3246765 (repo float bisection). The crossings move left as n grows: β₄ ≈ −3.380, β₅ ≈ −5.104, β₆ ≈ −7.325.

## Why It Matters
FS.1 is the first statement in this chain that holds for every n rather than for a finite list. It removes the n ≤ 6 restriction that FN.2's computer certificates imposed, and that restriction was what stopped FR at n = 5. FS.1 also gives the exact convergence window of G_n for all n. FS.3–FS.4 repeat the FO→FR picture one level higher: monotonicity in n fails below −3 at n = 6, left of β₆ ≈ −7.325. This is about functions on a graph; it says nothing about flux or thrust.

## Derivation
I checked FS.1 line by line:
- **Factor range.** For Z ≥ 0, (Z+3)/(Z+5) ∈ [3/5, 1), so each factor of P is in [1, 5/3). Hence 1 ≤ P < (5/3)^n and Z_k ≥ 0.
- **Range of f_n.** 1/R ≥ 3P ≥ 3 and 5 + Z_{n−1} ≥ 5, so f_n ≤ 1/30. Equality holds at t = 0: Z = 0, P = 1, 1/R = 3.
- **Upper bound.**
  - (t/2)·3^{−n}·(1 + (3/5)^n P) ≥ t/(2·3^n), so 1/R ≥ t/(2·3^n).
  - Z_{k+1} = Z_k² + 5Z_k ≥ Z_k², so Z_{n−1} ≥ Z₀^{2^{n−1}} = (t/5^n)^{2^{n−1}}.
  - Hence f_n ≤ 3^n / (t·Z_{n−1}) ≤ 3^n·5^{n·2^{n−1}} t^{−1−2^{n−1}}, valid for every t > 0.
- **Lower bound** (t ≥ 5^n, so Z₀ ≥ 1 and every Z_k ≥ 1).
  - (3/5)^n P ≤ 1 gives 1/R ≤ 3(5/3)^n + t/3^n. Since 3(5/3)^n = 3·5^n/3^n ≤ 3t/3^n, this gives 1/R ≤ 4t/3^n.
  - 5 + Z_{n−1} ≤ 6Z_{n−1}.
  - With W_k = 6Z_k: W_{k+1} = 6Z_k(Z_k + 5) ≤ 36Z_k² = W_k², which uses Z_k + 5 ≤ 6Z_k, i.e. Z_k ≥ 1. So 6Z_{n−1} ≤ (6t/5^n)^{2^{n−1}}.
  - Hence f_n ≥ (3^n/(4t)) / (2·(6t/5^n)^{2^{n−1}}) = c_n t^{−k_n}.
- **FS.2.** Near 0, f_n is continuous and positive with f_n(0) = 1/30, so the integral converges iff Re α < 1. Near ∞, the two-sided bound c_n t^{−k_n} ≤ f_n ≤ C_n t^{−k_n} gives convergence iff Re α + k_n > 1. For holomorphy and derivatives, use the dominating function |ln t|^j t^{−a} min(1/30, C_n t^{−k_n}), locally uniform in α, as in FE.3.
- **FS.3 pieces.** I re-derived the head series, tail series and Lagrange enclosure, as in DISC-0283.
  - The tail now uses FS.1 with T = 5^{60}, valid for every t > 0, and |f₇ − f₆| ≤ f₇ + f₆.
  - p = a₀ + k_n is the worst case on t ≥ T > 1, and p − 1 ≥ 24.5 (k₆ = 33).
- **FS.4.** Existence follows from the IVT: Δ₆(−59/8) < 0 and Δ₆(−29/4) > 0. Uniqueness and simplicity follow from Δ₆′ > 0 on the bracket and the strict signs on NEG and POS.

## Assumptions
- FL's product form of f_n, and that it equals FL's exact rational form N_n/D_n. FS.1 is proved for the product form.
- FE.3's argument, here re-applied with FS.1's dominating function.
- FL.2 and FF for extending FS.4 to [−15/2, 1). Both are cited, not re-run here.
- Software: Arb's rigorous integrator (python-flint).

## New Results
- FS.1 holds for every n, with the explicit constants above.
- G_n is finite exactly on −2^{n−1} < Re α < 1 for every n.
- Δ₆ < 0 on [−15/2, −59/8], Δ₆ > 0 on [−29/4, −3], and Δ₆′ > 0 on [−59/8, −29/4]. β₆ is the unique simple zero of Δ₆ on [−15/2, −3].
- Observed in my run (not certified): β₆ ≈ −7.32467650188663 (mpmath Newton).
- Archive observation, not claimed by the repo:
  - For n = 1..8 the sharper bound f_n ≤ (C_n/2) t^{−k_n} holds for all t ≥ 0 (exact coefficient check).
  - C_n/2 is exactly lim t^{k_n} f_n.
  - So FS.1's constant is off from the sharp one by exactly a factor of 2 for n ≤ 8.

## Prior Art
FS.1 uses elementary comparison bounds for an iterated quadratic map (Z ↦ Z² + 5Z, doubly-exponential growth). FS.3 is standard interval-analysis sign certification with Taylor/mean-value forms. Novelty is UNRESOLVED; no literature search was done.

## Novelty Analysis
The methods are KNOWN, and the constants belong to this corpus. Novelty is UNRESOLVED.

## Falsification Attempts
1. **Repo script at e5cb2bc** (6 workers):
   - FS.1 exact checks: OK for n = 1..8, and the negative control rejects C = 10^{−6} for n = 3.
   - Printed lines: "neg: … cells 2, covered True, max upper bound −6.484390568510364e+16", "slope: … cells 4, covered True, min lower bound 1.07650289310052e+17", "pos: … cells 68, covered True, min lower bound 36339.56744921273", "beta_6 in (−59/8, −29/4) … unique and simple", "FS certified", EXIT 0.
   - Runtime 652.7 s internal (10 min 53 s wall, 21 min 24 s CPU) on a box at load ~20–28. The repo reports 477.2 s.
   - The printed bounds match the commit text and GASKET.
   - Note: a first launch wrapped in `/usr/bin/time` failed with exit 127 because that binary is not installed. That was my wrapper, not the script; the rerun used bash `time`.
2. **pytest** `-k theorem_fs`: 1 passed (0.51 s). This is float sanity plus exact FS.1 checks for n ≤ 6.
3. **Coverage.** I parsed the 74 printed cells as exact rationals, with no gaps or overlaps and every printed bound of the required sign:
   - NEG: 2 cells tile [−15/2, −59/8].
   - SLOPE: 4 cells of width 1/32 tile [−59/8, −29/4] (2 initial cells, each bisected once).
   - POS: 68 cells of width 1/16 tile [−29/4, −3].
4. **Attack on FS.1** (my own code; no repo code imported).
   - (a) I re-derived the proof line by line (Derivation above) and found no gap.
   - (b) Numerical test, mpmath at 60 digits, n = 1..8:
     - 6,601 log-spaced points t ∈ [10^{−30}, 10^{300}], plus 15 points at and around 5^n (5^n(1 ± δ), δ from 10^{−30} to 5).
     - Results: max f_n = 1/30 (at t → 0); no violation of 0 < f_n ≤ 1/30; min log(C_n t^{−k_n}/f_n) = ln 2 = 0.693147 for every n (approached as t → ∞); min log(f_n/(c_n t^{−k_n})) on t ≥ 5^n is 0.345, 1.69, 3.43, 6.41, 12.3, 24.1, 47.6, 94.6 for n = 1..8.
     - The lower bound fails below 5^n for small t, as expected; it is claimed only for t ≥ 5^n.
     - No counterexample.
   - (c) Exact rationals: I built my own N/D from the product form with python-flint `fmpq_poly`, independent of FL's `f_rational`. For n = 1..8 (deg D up to 384):
     - N, D have nonnegative coefficients, D(0) > 0, N(0)/D(0) = 1/30, and deg D − deg N = k_n.
     - C_n D − t^{k_n} N has all coefficients ≥ 0.
     - t^{k_n} N − c_n D shifted to t = 5^n + u has all coefficients ≥ 0.
     - (C_n/2) D − t^{k_n} N also has all coefficients ≥ 0 (the sharper bound in New Results).
   - (d) Comparison with FN's certified constants. 3^n·5^{n·2^{n−1}} = 15, 5625, 6.5918·10⁹, 1.88593·10²⁴, 2.01005·10⁵⁸, 1.16136·10¹³⁷ for n = 1..6. These equal FN's C_n (= 2·lead coefficient; my mpmath lim t^{k_n} f_n = C_n/2 exactly, e.g. 1.00502·10⁵⁸ and 5.80682·10¹³⁶). So FS.1 reproduces FN.2 with the same constant on a larger t-range (all t > 0 instead of t ≥ T_n).
5. **Stricter Arb variant** (my own patched copy, not committed): the integrand uses `z.log()` without `analytic=an` (pattern inherited from FO–FR), so Arb's holomorphy check on the log branch cut is not enforced. I replaced it with `z.log(analytic=an)` and re-ran all cells: EXIT 0, "FS certified" (542.8 s internal, 9 min 3 s wall), and all 74 printed cell bounds plus the coverage/extreme/β₆ lines were byte-identical to the original run. So the missing flag does not change the result here.
6. **Independent mpmath check** (40 digits; no repo code imported).
   - Method: f_n built straight from the recursive definition. Integration in u = ln t over [−150, 80] with breakpoints, plus an analytic leading-order tail beyond e^{80}. The tail is ≤ 10^{−390} in size, using the leading coefficients 5.806820016·10¹³⁶ (n = 6, k = 33) and 1.504460293·10³¹⁶ (n = 7, k = 65).
   - Grid: 123 points (step 0.05 on [−7.5, −3], plus step 1/256 on [−59/8, −29/4]).
     - Every value on [−7.5, −7.375] is < 0; the one closest to 0 is −1.779·10¹⁷ at −7.375.
     - Every value on [−7.25, −3] is > 0; the smallest is 37453.9459 at −3.
     - The only sign change is between −7.328125 and −7.3242188. Newton gives β₆ = −7.32467650188663 (repo FS.5: ≈ −7.3246765).
   - Δ₆′, computed directly at 17 points on [−59/8, −29/4]: all > 0. Minimum 4.613·10¹⁷ at −29/4, maximum 5.035·10¹⁸ at −59/8. Central differences agree to ≥ 10 digits at −7.375, −7.25 and −3.
   - Comparison with the certified bounds:
     - Δ₆(−15/2) = −1.781·10¹⁸ (first cell ≤ −4.67·10¹⁷; GASKET ≈ −1.781097·10¹⁸).
     - Δ₆(−59/8) = −1.779·10¹⁷ (≤ −6.48·10¹⁶).
     - Δ₆(−29/4) = 9.228·10¹⁶ (≥ 7.92·10¹⁶).
     - Δ₆′(−29/4) = 4.613·10¹⁷ (≥ 1.08·10¹⁷).
     - Δ₆(−3) = 37453.9459 (≥ 36339.6; GASKET 37453.9459).
     - All certified bounds are consistent with the point values.
   - Side observations, not claimed by FS:
     - Δ₆ is not monotone on the POS range: it peaks near −7.2 at ≈ 1.013·10¹⁷.
     - Δ₆′(−3) ≈ −244674 < 0.
   - Runtime 6 min 30 s wall (3 workers).

No contradiction found.

## Experimental Validation
Not applicable (pure mathematics).

## Mathematical Status
THEOREM (FS.1–FS.4). FS.4 is a certified KEPT FAILURE of monotonicity in n at n = 6. FS.5 is OBSERVED.

## Patent Relevance
None.

## Related Discoveries
- DISC-0283 (FR) → DISC-0284. Label: mathematical. FR's kept limit "n ≥ 6 below −3" is settled for n = 6 on [−15/2, −3]; FR's evaluator and Taylor/Lagrange cell test are reused.
- DISC-0279 (FN) → DISC-0284. Label: mathematical. FS.1 generalizes FN.2's tail bound to every n and every t > 0, with the same C_n. FS.2 generalizes FN.3's finiteness window (−2^{n−1}, 1) to every n.
- DISC-0278 (FM) → DISC-0284. Label: mathematical. FM.2's divergence for α ≤ −2^{n−1} is now also implied, for every n, by FS.1's lower bound.
- DISC-0277 (FL) → DISC-0284. Label: mathematical. FL's product/rational form of f_n; FL.2 (G₇ > G₆ on [−3, −1]) is used in FS.4's extension.
- DISC-0271 (FF) → DISC-0284. Label: mathematical. FF (G₇ > G₆ on [−1, 1)) is used in FS.4's extension.
- DISC-0270 (FE) → DISC-0284. Label: mathematical. FE.3's differentiation-under-the-integral argument, re-applied for every n in FS.2.

## Open Questions
- Sign of Δ₆ on (−32, −15/2) (float-observed negative, not claimed).
- Steps n ≥ 7 below −3 (now finite by FS.2, not certified).
- Complex α.
- Closed form and asymptotics of β_n.
- A hand proof of the sharp constant C_n/2.

## Next Experiments
- Run the FR/FS pipeline for G₈ − G₇.
- Certify Δ₆ < 0 on (−32, −15/2].
- Prove f_n ≤ (C_n/2) t^{−k_n} for all n.

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout e5cb2bc21a3aa60c35e52f5b4a86db6b58d10996
python3 scripts/gasket_fractional_below_minus3_n6.py 6   # ~8-11 min, expect "FS certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k theorem_fs
```

## Evidence Log
- 2026-11-29 ~8:20 PM EST:
  - Repo script EXIT 0 (652.7 s) and pytest 1 passed.
  - Cell coverage gapless.
  - FS.1 attack (proof re-derived; mpmath 60-digit scan, n = 1..8; independent exact-rational check, n = 1..8; constants equal FN's C_n).
  - strict `analytic=an` variant EXIT 0 with identical bounds.
  - Independent mpmath 123-point grid, Δ₆′ check, and Newton root as above.

## Change History
- 2026-11-29 ~8:25 PM EST: created.
- 2026-11-29 ~11:30 PM EST: status note. The open item "n ≥ 7 below −3" is settled for n = 7 on [−15/2, −3] by Theorem FT (informational-flux-identity 9adacd70c109; DISC-0285): Δ₇ = G₈ − G₇ > 0 on all of [−15/2, −3] (36 Arb cells), so with FL.2 and FF G₈ > G₇ on [−15/2, 1) and Δ₇ has no zero there. Unlike n = 4, 5, 6 there is no crossing in this window; any β₇ < −15/2 stays OPEN (the archive observes, not certifies, a sign change near −10.1907). Steps n ≥ 8 below −3 and Δ₆ on (−32, −15/2) stay OPEN. The text above is kept as first written.
- 2026-11-30 ~12:45 AM EST: status note. Theorem FU (informational-flux-identity fa9497530fb7; DISC-0286) uses FS.1/FS.2 to prove Δ_n < 0 on (−2^{n−1}, −2^{n−1} + ε_n], ε_n ≥ 1/(60+3n), for every n. The kept limit "(−2^{n−1}, −15/2)" is closed for n = 4, 5 (Δ₄ < 0 on (−8, −15/2], Δ₅ < 0 on (−16, −15/2], Arb cells), so β₄, β₅ are the only sign changes on their whole windows. For n = 6 only the strip (−32, −32 + ε₆] is new; Δ₆ on [−32 + ε₆, −15/2] stays OPEN (the archive observes Δ₆ < 0 at 26 points there, not certified). The text above is kept as first written.
