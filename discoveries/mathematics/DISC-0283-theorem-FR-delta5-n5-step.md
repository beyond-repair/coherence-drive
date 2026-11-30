# Discovery: Theorem FR, the n = 5 step below −3: Δ₅ = G₆ − G₅ < 0 on [−15/2, −41/8], > 0 on [−81/16, −3], Δ₅′ > 0 on [−41/8, −81/16]; unique simple zero β₅ (kept failure of monotonicity at n = 5)

## Discovery ID
DISC-0283

## Status
THEOREM (mathematical sense only) for FR.1–FR.2. FR.1 is a certified Arb cell enclosure (Taylor expansion with Lagrange remainder on each cell, FN.2 tails, FE.3 differentiation under the integral). FR.2 follows from FR.1; it is a KEPT FAILURE of monotonicity in n at n = 5 (certified: G₆ < G₅ on [−15/2, β₅)). FR.3 (β₅ ≈ −5.10378) is OBSERVED only. The method is KNOWN: interval arithmetic, Taylor/Lagrange cell enclosures. Novelty is UNRESOLVED.

**Status change:**
- DISC-0282 (FQ): the kept limit "n ≥ 5 steps below −3" is settled for n = 5 on [−15/2, −3]. The steps n ≥ 6 below −3, the interval (−16, −15/2) for n = 5, and complex α stay OPEN.

## Date Discovered
2026-11-29. The commit is from 6:09 PM EST; it was filed at about 7:10 PM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit 0f42b654de0c44d1c75812309571ef0b4c612ffb (2026-11-29T23:09:43Z = 2026-11-29 6:09 PM EST). Parent: aa84ff2bf8cb (Theorem FQ, DISC-0282).

## Original Evidence
- GASKET.md §Theorem FR (new section, +15 lines including a Reproduce line).
- scripts/gasket_fractional_below_minus3_n5.py (new, 204 lines; exits 1 on failure). It reuses FO's exact-rational f_n and constants (scripts/gasket_fractional_below_minus3_crossing.py) and FN's `certify` tail constants; the evaluator I_j (j = 0, 1, 2) and the Taylor/Lagrange cell test are new in this script.
- CLAIM_STATUS.md: one new row.
- tests/test_flux_identity.py: +24 lines (`test_theorem_fr_n5_step_below_minus3`, float sanity check).

## Discovery
- **FR.1.** With I_j(α) = Δ₅^{(j)}(α) = ∫₀^∞ (−ln t)^j t^{−α}(f₆ − f₅) dt, on each cell [a₀, a₁] (centre c, half-width r):
  Δ₅(α) ∈ I₀(c) + I₁(c)·[−r, r] + ½·I₂([a₀, a₁])·[0, r²] and Δ₅′(α) ∈ I₁(c) + I₂([a₀, a₁])·[−r, r], with I₂ evaluated with α as an Arb ball covering the cell. A cell counts only if the whole enclosure is on the required side of 0; otherwise it is bisected (depth ≤ 6), and the run fails if any cell stays uncertified.
  - NEG: 39 cells cover [−15/2, −41/8] (37 of width 1/16, the last initial cell bisected into 2 of width 1/32). Every upper endpoint is < 0, from ≤ −7.24·10¹⁹ (cell [−15/2, −119/16]) to ≤ −3.63·10⁹ (−3634813649, cell [−165/32, −41/8]).
  - POS: 33 cells of width 1/16 cover [−81/16, −3]. Every lower endpoint is > 0; the weakest is ≥ 7.85·10⁴ (78454.46, cell [−49/16, −3]).
  - SLOPE: 4 cells of width 1/64 cover [−41/8, −81/16]. Every lower bound of Δ₅′ is > 0, from ≥ 1.83·10¹¹ to ≥ 8.11·10¹⁰ (81090083139, cell [−325/64, −81/16]).
  - Head (t ≤ ε = 5^{−30}): sup_{[0,ε]}|f₆ − f₅| · ε^q Σ_{i≤j} j!/(j−i)! L^{j−i} q^{−i−1}, L = −ln ε, q = 1 − α. Blocks [5^m, 5^{m+1}], m = −30..59, by `acb.integral`. Tail (t ≥ 5^{60}): Σ_n C_n T^{1−p} Σ_{i≤j} j!/(j−i)! (ln T)^{j−i}(p−1)^{−i−1}, p = a₀ + k_n.
- **FR.2 (KEPT FAILURE of monotonicity at n = 5).** G₆ < G₅ on [−15/2, β₅) and G₆ > G₅ on (β₅, −3], where β₅ ∈ (−41/8, −81/16) = (−5.125, −5.0625) is the unique zero of Δ₅ on [−15/2, −3], and it is simple (Δ₅′ ≥ 8.11·10¹⁰ there). With FL.2 (G₆ > G₅ on [−3, −1]; FL.2 covers n = 4..11) and FF (G₆ > G₅ on [−1, 1); FF covers 2 ≤ n ≤ 10), β₅ is the only sign change of Δ₅ on [−15/2, 1).
- **FR.3 (OBSERVED).** β₅ ≈ −5.1037764 (repo float bisection). β₅ < β₄ ∈ (−7/2, −13/4).

## Why It Matters
FR extends the FO→FP→FQ picture for the n = 4 step to the n = 5 step: monotonicity in n fails again below −3, now left of β₅ ≈ −5.104, and the failure region moves left as n grows. This pins down the start index k(α) of monotonicity in n at the step n = 5 on [−15/2, −3]. This concerns functions on a graph; it says nothing about flux or thrust.

## Derivation
New technique relative to FQ: instead of evaluating Δ₅ with α as a ball (which overestimates badly for wide cells), FR uses a second-order Taylor expansion at the cell centre with a Lagrange remainder. I re-derived each piece:
- Lagrange: for real C² Δ on [a₀, a₁], Δ(c + h) = Δ(c) + Δ′(c)h + ½Δ″(ξ)h² with |h| ≤ r, ξ in the cell, so Δ(c + h) ∈ I₀(c) + I₁(c)[−r, r] + ½ I₂(cell)[0, r²]; similarly Δ′(c + h) = Δ′(c) + Δ″(ξ)h. The script implements exactly this (`V0 + V1*arb(0,r) + V2*arb(r²/2, r²/2)/2` and `V1 + V2*arb(0,r)`).
- Smoothness and derivatives under the integral: FE.3 (Δ₅ = D₅ − D₆ holomorphic on −16 < Re α < 1, all derivatives inside the integral). The cells lie in [−15/2, −3] ⊂ (−16, 1).
- Head: ∫₀^ε (−ln t)^j t^{q−1} dt = ε^q Σ_{i≤j} j!/(j−i)! L^{j−i}/q^{i+1} (L = −ln ε, q > 0). Checked.
- Tail: ∫_T^∞ (ln t)^j t^{−p} dt = T^{1−p} Σ_{i≤j} j!/(j−i)! (ln T)^{j−i}/(p−1)^{i+1} (p > 1). Checked. On t ≥ T > 1, t^{−α} is largest at α = a₀, so p = a₀ + k_n is the worst case; with a₀ ≥ −15/2, p − 1 ≥ 8.5 (k₅ = 17).
- I₂ over a cell: Arb integration with α as a ball encloses the integral for every α in the ball (inclusion monotonicity; same practice as FO–FQ).

## Assumptions
- FL's exact rational form of f_n.
- FN.1–FN.3: tail constants C_n, k_n, T_n with 5^{60} ≥ T_n (asserted in the script); G₅, G₆ finite on (−16, 1).
- FE.3 (holomorphy and differentiation under the integral) for the Taylor/Lagrange step.
- FL.2 and FF for the extension of FR.2 to [−15/2, 1) (cited, not re-run here).

## New Results
Δ₅ < 0 on [−15/2, −41/8], Δ₅ > 0 on [−81/16, −3], Δ₅′ > 0 on [−41/8, −81/16]; β₅ is the unique simple zero of Δ₅ on [−15/2, −3]. Observed (my run, not certified): β₅ ≈ −5.10377636461833 (mpmath Newton).

## Prior Art
Standard interval-analysis sign certification with Taylor models / mean-value forms on parameter cells. Novelty is UNRESOLVED.

## Novelty Analysis
The method is KNOWN and the constants are internal to the corpus. Novelty is UNRESOLVED.

## Falsification Attempts
1. Repo script at 0f42b65 (6 workers): "neg: … cells 39, covered True, max upper bound −3634813649.34", "pos: … cells 33, covered True, min lower bound 78454.46", "slope: … cells 4, covered True, min lower bound 81090083138.96", "beta_5 in (−41/8, −81/16) … unique and simple", "FR certified", EXIT 0. Runtime 271.2 s (4 min 31 s wall, 10 min 44 s CPU) on a box at load ~10; the repo reports 186.1 s. The printed bounds match the commit text and GASKET.
2. pytest `-k theorem_fr`: 1 passed (0.71 s). This is a float sanity check only.
3. Coverage: I parsed the 76 printed cells as exact rationals. NEG tiles [−15/2, −41/8], POS tiles [−81/16, −3], SLOPE tiles [−41/8, −81/16], with no gaps or overlaps; every printed bound has the required sign. Minor wording note: GASKET says "38 of width 1/16, the last one bisected"; the actual tiling is 37 cells of width 1/16 plus 2 of width 1/32 (38 initial cells, the last bisected). Not a mathematical issue.
4. Tail applicability: I re-ran FN's `certify` for n = 5, 6: k = 17, 33; T = 262144, 2097152 ≤ 5^{60}; D_n has no root on [0, ∞); C₅ ≈ 2.010·10⁵⁸, C₆ ≈ 1.161·10¹³⁷. Independently (mpmath, my own f_n), |f_n(t)|·t^{k_n}/C_n ≤ 0.5 at 10 sample points from T_n to 10⁴⁰·T_n for both n, i.e. C_n is twice the leading coefficient (1.005·10⁵⁸ and 5.807·10¹³⁶). The tail is integrable on every cell (p − 1 ≥ 8.5).
5. Stricter Arb variant (my own patched copy, not committed to the repo): the integrand uses `z.log()` without `analytic=an` (pattern inherited from FO–FQ), so Arb's holomorphy check on the log branch cut is not enforced. I replaced it with `z.log(analytic=an)` and re-ran all cells: EXIT 0, "FR certified" (283.8 s), and all 76 printed cell bounds plus the three coverage/extreme lines were byte-identical to the original run. So the missing flag does not change the result here.
6. Independent mpmath check (40 digits; no repo code imported):
   - Method: f_n is built straight from the recursive definition (Z₀ = 5^{−n}t, Z_{k+1} = Z_k(Z_k + 5), P_n, 1/R, f_n). Integration in u = ln t over [−150, 80] with breakpoints, plus an analytic leading-order tail beyond e^{80} (≤ 10^{−238} in size).
   - Grid: 122 points (step 0.05 on [−7.5, −3], plus step 1/128 on [−5.25, −5]). Every value on [−7.5, −5.125] is < 0; the one closest to 0 is −4.398·10⁹ at −5.125. Every value on [−5.0625, −3] is > 0; the smallest is 80701.91 at −3. The only sign change is between −5.109375 and −5.1015625; Newton gives β₅ = −5.10377636461833 (repo FR.3: ≈ −5.1037764).
   - Δ₅′ computed directly (∫(−ln t)t^{−α}(f₆ − f₅)) at 17 points on [−41/8, −81/16]: all > 0, minimum 8.697·10¹⁰ at −81/16, maximum 2.413·10¹¹ at −41/8; central finite differences agree to ≥ 10 digits at −5.125, −5.0625, −3.
   - Comparison with repo numbers: Δ₅(−41/8) = −4.398·10⁹ (GASKET ≈ −4.40·10⁹; certified ≤ −3.63·10⁹), Δ₅(−81/16) = 5.272·10⁹ (≈ 5.27·10⁹; ≥ 4.36·10⁹), Δ₅′(−81/16) = 8.697·10¹⁰ (≈ 8.70·10¹⁰; ≥ 8.11·10¹⁰), Δ₅(−3) = 80701.9 (≈ 8.07·10⁴; ≥ 7.85·10⁴), Δ₅(−15/2) = −1.354·10²⁰ (first cell ≤ −7.24·10¹⁹). All certified bounds are consistent with the point values.
   - Side observation: Δ₅′(−3) ≈ −508649 < 0, so Δ₅ is not monotone on the POS range; FR does not claim that.

No contradiction found.

## Experimental Validation
Not applicable (pure mathematics).

## Mathematical Status
THEOREM (FR.1–FR.2); FR.2 is a certified KEPT FAILURE of monotonicity in n at n = 5. FR.3 OBSERVED.

## Patent Relevance
None.

## Related Discoveries
- DISC-0282 (FQ) → DISC-0283. Label: mathematical. FQ's kept limit "n ≥ 5 below −3" settled for n = 5 on [−15/2, −3].
- DISC-0280 (FO) → DISC-0283. Label: mathematical. FO's exact-rational evaluator and constants reused.
- DISC-0279 (FN) → DISC-0283. Label: mathematical. FN.2 tails (n = 5, 6), FN.3 finiteness window (−16, 1).
- DISC-0277 (FL) → DISC-0283. Label: mathematical. FL.2 (G₆ > G₅ on [−3, −1]) used in FR.2's extension.
- DISC-0271 (FF) → DISC-0283. Label: mathematical. FF (G₆ > G₅ on [−1, 1)) used in FR.2's extension.
- DISC-0270 (FE) → DISC-0283. Label: mathematical. FE.3 differentiation under the integral, needed for the Taylor/Lagrange step.

## Open Questions
- Sign of Δ₅ on (−16, −15/2) (float-observed negative, not claimed).
- Steps n ≥ 6 below −3 (G₇ is not covered by FN, which stops at n ≤ 6); complex α; closed form of β₅.

## Next Experiments
- Extend FN.1–FN.3 to n = 7 and run the FR pipeline for G₇ − G₆.
- Certify Δ₅ < 0 on (−16, −15/2].

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout 0f42b654de0c44d1c75812309571ef0b4c612ffb
python3 scripts/gasket_fractional_below_minus3_n5.py 6   # ~3-5 min, expect "FR certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k theorem_fr
```

## Evidence Log
- 2026-11-29 ~7:05 PM EST: repo script EXIT 0 (271.2 s); pytest 1 passed; cell coverage gapless; FN.2 certify re-run and C_n sampled independently; strict `analytic=an` variant EXIT 0 with identical bounds; independent mpmath 122-point grid, Δ₅′ check, and Newton root as above.

## Change History
- 2026-11-29 ~7:10 PM EST: created.
- 2026-11-29 ~8:25 PM EST: status note. The open item "n ≥ 6 below −3" is settled for n = 6 by Theorem FS (informational-flux-identity e5cb2bc21a3a; DISC-0284): Δ₆ = G₇ − G₆ < 0 on [−15/2, −59/8], Δ₆′ > 0 on [−59/8, −29/4], Δ₆ > 0 on [−29/4, −3], with a unique simple zero β₆ ∈ (−59/8, −29/4). FS.1 also removes the 'FN covers only n ≤ 6' obstruction. Steps n ≥ 7 below −3 stay OPEN. The text above is kept as first written.
