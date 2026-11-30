# Discovery: Theorem FO, kept failure: monotonicity in n fails below −3 at n = 4 (G₅ < G₄ at α = −7/2; crossing β₄ ∈ (−7/2, −13/4))

## Discovery ID
DISC-0280

## Status
THEOREM (mathematical sense only) for a certified KEPT FAILURE (counterexample). FO.1 gives certified Arb enclosures with FN.2 tail bounds; FO.2 adds the sign witnesses and an IVT bracket. Uniqueness of β₄ is OPEN. In DISC-0278/0279, "non-degenerate monotonicity G_{n+1} > G_n for n ≥ n₀(α) below −3" was OPEN; for the step n = 4 it is now REJECTED on part of (−8, −3). The method is KNOWN (interval integration plus the intermediate value theorem). Novelty is UNRESOLVED.

**Status changes:**
- DISC-0279 (FN) / DISC-0278 (FM): the open item "monotonicity below −3" goes from OPEN to KEPT FAILURE at n = 4. G₅ < G₄ at α = −15/2, −7, −4, −7/2. So the start index exceeds n₀(α) = 4 at those points on (−8, −4] and at −7/2.
- DISC-0277 (FL): FL.5's sharp index k = 4 on [−3, β₃] does not extend below −3. For α at the witnesses below β₄, k(α) ≥ 5.

## Date Discovered
2026-11-29. The commit is from 3:12 PM EST; it was filed at about 4:20 PM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit 86580bb717f6 (2026-11-29T20:12:34Z = 2026-11-29 3:12 PM EST). Parent: a7971e89521b (Theorem FN, DISC-0279).

## Original Evidence
- GASKET.md §Theorem FO (new section, +10 lines) and a Reproduce line.
- scripts/gasket_fractional_below_minus3_crossing.py (new, 129 lines; arb at 256 bits; exits 1 on failure).
- CLAIM_STATUS.md: one new row.
- tests/test_flux_identity.py: BelowMinus3CrossingTests (float Simpson sanity check).

## Discovery
Δ₄(α) = G₅(α) − G₄(α), finite on (−8, 1) by FN.3.
- **FO.1.** Δ₄ is enclosed at rational α. The method uses a ball bound on [0, 5^{−30}], Arb integration on blocks [5^m, 5^{m+1}], and a tail bound for t ≥ 5^M of C_n·5^{M(1−α−k_n)}/(α+k_n−1) per function (from FN.2).
- **FO.2.** Δ₄ is negative at −15/2 (≈ −1.4607·10²²), −7 (≈ −7.2267·10¹⁹), −4 (≈ −1.3985·10⁸) and −7/2 (≈ −706257.18807). It is positive at −13/4 (≈ 129466.435649) and −3 (≈ 67073.8918688). The IVT then gives a zero β₄ ∈ (−7/2, −13/4).

## Why It Matters
It is the first certified non-degenerate failure of monotonicity in n below −3. It shows the start-index structure keeps growing as α decreases, just as β₂ and β₃ did on [−3, −1]. This concerns functions on a graph; it says nothing about flux or thrust.

## Derivation
Δ₄ is continuous on (−8, 1) because the integrals converge locally uniformly (FN.3, dominated convergence). The certified sign change gives a zero by the IVT. Head bound: for α < 0, |∫₀^ε t^{−α}(f₅−f₄)| ≤ sup|f₅−f₄|·ε^{1−α}/(1−α). The tail bound needs α + k_n − 1 > 0, which holds at every witness (k₄ = 9, k₅ = 17).

## Assumptions
- FL's exact rational form of f_n.
- FN.2 tail constants C_n and T_n.
- python-flint's Arb integration is correct.

## New Results
β₄ ∈ (−7/2, −13/4). Observed (my run, not certified): β₄ ≈ −3.3795806.

## Prior Art
Interval quadrature and IVT root bracketing are standard. Novelty of β₄ is UNRESOLVED.

## Novelty Analysis
Method KNOWN; the constant is internal to the corpus. Novelty UNRESOLVED.

## Falsification Attempts
1. Repo script at 86580bb717f6: all 6 witnesses OK, "FO certified", EXIT 0, 292.8 s on this box (niced). pytest `-k below_minus3` result is in the Evidence Log.
2. Independent mpmath check (40 digits, log-substituted quadrature with explicit breakpoints, separate code): Δ₄(−7.5) = −1.46066814811942·10²², Δ₄(−7) = −7.22674358833109·10¹⁹, Δ₄(−4) = −139849658.01795, Δ₄(−3.5) = −706257.188070012, Δ₄(−3.25) = 129466.435648646, Δ₄(−3) = 67073.8918687832. All agree with the Arb centres to the printed digits.
3. Uniqueness attack (observed only): an mpmath scan of Δ₄ on [−7.9, −3.0] in steps of 0.1 found exactly one sign change, between −3.4 and −3.3. Bisection gives β₄ ≈ −3.3795806. This is not a proof of uniqueness.
4. Consistency: Δ₄(−3) > 0 agrees with FL.2 (G₅ > G₄ on [−3, −1]).

## Experimental Validation
Not applicable (pure mathematics).

## Mathematical Status
THEOREM (certified counterexample / kept failure). Uniqueness of β₄ is OPEN.

## Patent Relevance
None.

## Related Discoveries
- DISC-0279 (FN) → DISC-0280. Label: mathematical. FN.2 tails and FN.3 continuity used; FN's open item is answered negatively at n = 4.
- DISC-0278 (FM) → DISC-0280. Label: mathematical. The lower bound n₀(α) is not sharp below −3.
- DISC-0277 (FL) → DISC-0280. Label: mathematical. Analogue of FL.3/FL.4 (β₃, β₂) one level down.

## Open Questions
- Uniqueness and simplicity of β₄ (a derivative bound as in FL.3).
- Steps n = 5, 6 below −3; n ≥ 7, where finiteness is unproved; complex α.
- Is there a pattern β₂ ≈ −1.150, β₃ ≈ −2.075, β₄ ≈ −3.380?

## Next Experiments
Certify uniqueness of β₄ with a derivative lower bound on (−7/2, −13/4) and a sign certificate on (−8, −7/2]. Scan Δ₅ and Δ₆ on (−16, −3).

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout 86580bb717f6
python3 scripts/gasket_fractional_below_minus3_crossing.py   # ~4-5 min, expect "FO certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k below_minus3
```

## Evidence Log
- 2026-11-29 ~4:15 PM EST: repo script EXIT 0 (292.8 s); pytest: 1 passed, 42 deselected in 0.30s; independent mpmath values and scan as above.

## Change History
- 2026-11-29 ~4:20 PM EST: created.
- 2026-11-29 ~5:15 PM EST: status note. The kept limit 'uniqueness of beta_4' is settled on [-7/2,-13/4] by Theorem FP (informational-flux-identity 214bbd54fb46; DISC-0281): Delta_4' > 0 there, so beta_4 is the unique simple zero on the bracket. The sign between other witnesses stays OPEN. The text above is kept as first written.
