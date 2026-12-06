# Discovery: Theorem FP, the zero β₄ ∈ (−7/2, −13/4) of G₅ − G₄ is unique and simple on that bracket

## Discovery ID
DISC-0281

## Status
THEOREM (mathematical sense only) for FP.1–FP.2. FP.1 is a certified Arb derivative lower bound with FN.2 tails; FP.2 follows from FP.1 together with FO.2. FP.3 is OBSERVED. The method is KNOWN: interval derivative bounds, monotonicity, and differentiation under the integral. Novelty is UNRESOLVED.

**Status change:**
- DISC-0280 (FO): the kept limit "uniqueness of β₄ OPEN" becomes THEOREM on the bracket [−7/2, −13/4]. There, G₅ < G₄ on [−7/2, β₄) and G₅ > G₄ on (β₄, −13/4]. The sign of Δ₄ on (−8, −7/2) and on (−13/4, −3], between the witnesses, is still OPEN.

## Date Discovered
2026-11-29. The commit is from 4:03 PM EST; it was filed at about 5:15 PM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit 214bbd54fb46 (2026-11-29T21:03:08Z = 2026-11-29 4:03 PM EST). Parent: 86580bb717f6 (Theorem FO, DISC-0280).

## Original Evidence
- GASKET.md §Theorem FP (new section, +8 lines).
- scripts/gasket_fractional_below_minus3_unique.py (new, 92 lines; exits 1 on failure). It reuses FO's evaluator, with α as an Arb ball on each cell.
- CLAIM_STATUS.md: one new row.
- tests/test_flux_identity.py: +13 lines (float sanity check).

## Discovery
- **FP.1.** Δ₄′(α) = ∫₀^∞ (−ln t) t^{−α}(f₅ − f₄) dt > 0 for every α ∈ [−7/2, −13/4]. The bracket was split into 16 cells of width 1/64; adaptive bisection produced 21 cells, each with a certified positive lower bound. The weakest is Δ₄′ ≥ 3525.35 on [−833/256, −13/4].
  - Head (t ≤ 5^{−30}): bounded by sup|f₅ − f₄| · ε^{1−α}(−ln ε/(1−α) + 1/(1−α)²).
  - Tail (t ≥ 5^{60}): bounded by C·T^{1−p}(ln T/(p−1) + 1/(p−1)²), with p = a₀ + k_n.
- **FP.2.** Δ₄ is strictly increasing on the bracket. With FO.2's signs at the endpoints, β₄ is the unique zero there, and it is simple.
- **FP.3 (observed).** Float central differences agree with FP.1.

## Why It Matters
It turns FO's bracket into an isolated simple crossing, the analogue of β₂ and β₃ from FL.3/FL.4. This concerns functions on a graph; it says nothing about flux or thrust.

## Derivation
Differentiation under the integral follows from FE.3 and FN.3: G_n is holomorphic on −2^{n−1} < Re α < 1. A positive derivative on an interval gives strict monotonicity, so with opposite endpoint signs there is exactly one zero, and Δ₄′(β₄) > 0 makes it simple. I re-derived both bounds:
- Head: ∫₀^ε (−ln t) t^{−α} dt = ε^{1−α}(−ln ε/(1−α) + 1/(1−α)²).
- Tail: ∫_T^∞ ln t · t^{−p} dt = T^{1−p}(ln T/(p−1) + 1/(p−1)²). The worst case is α = a₀, because t^{−α} ≤ t^{−a₀} for t ≥ T > 1.

Both match the script.

## Assumptions
- FL's exact rational form of f_n.
- FN.2 tail constants.
- FE.3/FN.3 for differentiation under the integral.
- python-flint Arb integration encloses the integral for every α in the parameter ball (inclusion monotonicity; the same practice as in FL).

## New Results
β₄ is unique and simple on [−7/2, −13/4]. Observed (my run, not certified): β₄ ≈ −3.37958060950639 (mpmath Newton).

## Prior Art
Standard interval-analysis root isolation. Novelty is UNRESOLVED.

## Novelty Analysis
The method is KNOWN and the constant is internal to the corpus. Novelty is UNRESOLVED.

## Falsification Attempts
1. Repo script at 214bbd54fb46: 21 cells, all positive; minimum lower bound 3525.3533; "FP certified", EXIT 0, 181.5 s (niced). pytest `-k minus3` (FO + FP tests): 2 passed.
2. Independent mpmath check (30 digits, separate code) of Δ₄′ on a 33-point grid over [−3.5, −3.25]:
   - Values decrease from 1.0917·10⁷ at −3.5 to 92178.97 at −3.25, and every grid value is positive.
   - They agree with FP.3's floats (1.09·10⁷, 9.2·10⁴).
   - The certified minimum of 3525 is a valid lower bound under the true minimum, ≈ 9.2·10⁴.
3. Central difference at −3.3: 624670.28, equal to the quadrature value of Δ₄′. This confirms that differentiating under the integral matches the derivative of Δ₄.
4. Newton's method gives β₄ = −3.37958060950639, inside the bracket and matching DISC-0280's bisection.

## Experimental Validation
Not applicable (pure mathematics).

## Mathematical Status
THEOREM (FP.1–FP.2); OBSERVED (FP.3).

## Patent Relevance
None.

## Related Discoveries
- DISC-0280 (FO) → DISC-0281. Label: mathematical. Kept limit (uniqueness) closed on the bracket.
- DISC-0279 (FN) → DISC-0281. Label: mathematical. FN.2 tails, FN.3 holomorphy.
- DISC-0270 (FE) → DISC-0281. Label: mathematical. FE.3 differentiation under the integral.
- DISC-0277 (FL) → DISC-0281. Label: mathematical. Analogue of the FL.3/FL.4 simplicity proofs.

## Open Questions
- Sign of Δ₄ on (−8, −7/2) and (−13/4, −3] (only point witnesses so far).
- Steps n ≥ 5 below −3; n ≥ 7; complex α.

## Next Experiments
Certify Δ₄ < 0 on (−8, −7/2] and Δ₄ > 0 on [−13/4, −3] by cell enclosures. This would fix the start index k(α) on (−8, −3).

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout 214bbd54fb46
python3 scripts/gasket_fractional_below_minus3_unique.py   # ~3 min, expect "FP certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k minus3
```

## Evidence Log
- 2026-11-29 ~5:10 PM EST: repo script EXIT 0 (181.5 s); pytest 2 passed; independent mpmath derivative grid, central difference, and Newton root as above.

## Change History
- 2026-11-29 ~5:15 PM EST: created.
- 2026-11-29 ~6:10 PM EST: status note. The open sign question on [-15/2,-7/2] and [-13/4,-3] is settled by Theorem FQ (informational-flux-identity aa84ff2bf8cb; DISC-0282): Delta_4 < 0 on [-15/2,-7/2] and Delta_4 > 0 on [-13/4,-3], so beta_4 is the only zero on [-15/2,-3]. The interval (-8,-15/2) stays OPEN. The text above is kept as first written.
