# Discovery: Theorem FM, the divergence threshold α ≤ −2^{n−1} of H_n is exact for n = 1, …, 6; degenerate steps below −3 and a lower bound for the start index of monotonicity in n

## Discovery ID
DISC-0278

## Status
THEOREM (mathematical sense only) for FM.1–FM.2 (exact rational polynomial certificates). FM.3 is a THEOREM consequence that also uses EX.1's finiteness half, which the source repository labels ASSUMPTION; it is a degenerate KEPT FAILURE (G_{n+1} < G_n = +∞). FM.4 is OBSERVED (floats).

The method is KNOWN: limit-comparison / divergence test for ∫ t^{−α} f with f a rational function whose degree gap is k_n, certified by coefficient positivity after a shift t = T + u. Whether the closed-form degree gap k_n = 2^{n−1} + 1 is new is UNRESOLVED; no literature search was done.

**Status changes:**
- DISC-0277 (FL): the kept limit "α < −3 OPEN" is partly settled: H_n = +∞ for α ≤ −2^{n−1} (n ≤ 6), so the steps n → n+1 are degenerate on (−2^n, −2^{n−1}] (n ≤ 5) and FL.5's start index satisfies k(α) ≥ n₀(α) = min{n : α > −2^{n−1}}. Genuine (non-degenerate) monotonicity below −3 is still OPEN.
- DISC-0263 (EX): the divergence half of EX.1's convergence window −2^{n−1} < α < 1 is now proved exactly for n ≤ 6 (FL.1 had n = 1, 2). The pattern for n ≥ 7 is OBSERVED, not proved.

## Date Discovered
2026-11-29. The commit is from 1:14 PM EST; it was filed at about 2:10 PM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit b6b75e3c3fd4 (2026-11-29T18:14:57Z = 2026-11-29 1:14 PM EST). Parent: 1f073317d67f (Theorem FL, DISC-0277).

## Original Evidence
- GASKET.md §Theorem FM (new section, +15 lines).
- scripts/gasket_fractional_divergence_threshold.py (new, 76 lines; exits 1 on failure). Imports FL's exact `f_rational` and polynomial helpers.
- CLAIM_STATUS.md: one new row (THEOREM FM.1–FM.2; FM.3 KEPT FAILURE; FM.4 OBSERVED).
- tests/test_flux_identity.py: DivergenceThresholdTests (+15 lines).

## Discovery
With G_n(α) = ρ^{−n}H_n = ∫₀^∞ t^{−α} f_n dt and f_n = N_n/D_n > 0 rational:
- **FM.1 (exact).** For n = 1..6, deg D_n − deg N_n = k_n = 2^{n−1} + 1 (2, 3, 5, 9, 17, 33), leading coefficients positive, and with c_n = ½·lead(N_n)/lead(D_n) and T_n = 64, 256, 2048, 32768, 262144, 2097152, the shifted polynomial t^{k_n}N_n − c_nD_n at t = T_n + u has all coefficients ≥ 0 and D_n(T_n + u) all coefficients > 0. Hence f_n(t) ≥ c_n t^{−k_n} for t ≥ T_n (c₁ = 3.75, c₂ = 1406.25, c₃ ≈ 1.648·10⁹).
- **FM.2.** H_n(α) = +∞ for every real α ≤ −2^{n−1}, n ≤ 6 (t^{−α}f_n ≥ c_n/t on t ≥ T_n).
- **FM.3 (degenerate kept failure).** For n ≤ 5, on (−2^n, −2^{n−1}]: G_{n+1} < G_n = +∞ (G_{n+1} finite by EX.1's assumed finiteness half). So the start index of monotonicity satisfies k(α) ≥ n₀(α) = min{n : α > −2^{n−1}} (n₀ = 3 on (−4, −2], 4 on (−8, −4]). Lower bound only.
- **FM.4 (observed).** t^{k_n}f_n(10⁶) = 7.4997 vs 7.5 (n = 1), 2812.01 vs 2812.5 (n = 2), 3.2910·10⁹ vs 3.2959·10⁹ (n = 3).

## Why It Matters
It closes the divergence side of the convergence window that FL and the earlier EX/FB–FL chain used, for n ≤ 6, and turns FL's open "α < −3" into a precise degenerate structure plus a sharp-from-below start index. It is a statement about functions on a graph (Sierpinski-gasket refinement integrals); it says nothing about flux or thrust.

## Derivation
If f(t) ≥ c t^{−k} for t ≥ T with c > 0, then for α ≤ −(k − 1), t^{−α} f(t) ≥ c t^{−α−k} ≥ c/t on t ≥ max(T, 1), and ∫^∞ dt/t = ∞. With k = k_n = 2^{n−1} + 1, k − 1 = 2^{n−1}. The inequality f ≥ c t^{−k} on [T, ∞) follows from t^k N − cD ≥ 0 and D > 0 there, both certified by nonnegative coefficients in u after t = T + u.

## Assumptions
- FL's exact rational form of f_n (`f_rational`), inherited from earlier theorems.
- EX.1 finiteness half (the repository labels it ASSUMPTION in FL/FM, although DISC-0263 filed EX.1 as THEOREM): used only in FM.3.
- Real α only.

## New Results
- Exact divergence thresholds −1, −2, −4, −8, −16, −32 for n = 1..6.
- Degenerate failure intervals (−2^n, −2^{n−1}] for the step n → n+1, n ≤ 5.
- k(α) ≥ n₀(α).

## Prior Art
Divergence/comparison test for improper integrals and coefficient-positivity certificates after a shift are textbook. No search was done for the specific functions f_n; novelty of the thresholds is UNRESOLVED.

## Novelty Analysis
Method KNOWN. The specific degree-gap identity k_n = 2^{n−1} + 1 for this family is internal to the corpus; novelty UNRESOLVED.

## Falsification Attempts
1. Ran the repo script at b6b75e3c3fd4: "FM certified", EXIT 0, 3.2 s on this box (repo reports 19 s). CI test `test_theorem_fm_divergence_threshold` passed.
2. Independent sympy check (not using the repo's `_pshift`): converted `f_rational(n)` to sympy polynomials, cancelled the gcd, recomputed k_n and c_n, and counted real roots of t^{k}N − cD and of D on [T_n, ∞) by Sturm sequences (n ≤ 5): 0 roots each, both positive at T_n; k_n = 2^{n−1}+1 and c_n matched for all n ≤ 6. For n = 1 the reduced form is 15/(2(t² + 35t + 225)), matching FL.1.
3. Observation (not a failure): the repo's `f_rational(n)` carries an uncancelled common factor of degree 2^{n−1} (gcd degree 1, 2, 4, 8, 16, 32). It does not affect the degree gap or the conclusion, since D > 0 on [T_n, ∞).
4. Internal inconsistency found (minor, docstring only): the script docstring says the start index "needs k(α) ≥ 4 on [−4, −3] and k ≥ 5 on (−8, −4]". FM's own derivation gives only n₀ = 3 on (−4, −2] and n₀ = 4 on (−8, −4] (as GASKET.md §FM.3 states). The docstring's values are one higher than what FM proves and are not supported by FM; GASKET.md and CLAIM_STATUS.md use the correct n₀.

## Experimental Validation
Not applicable (pure mathematics). Reproduced computationally as above.

## Mathematical Status
THEOREM (FM.1–FM.2); THEOREM consequence under the stated assumption (FM.3, degenerate kept failure); OBSERVED (FM.4).

## Patent Relevance
None.

## Related Discoveries
- DISC-0277 (FL) → DISC-0278. Label: mathematical. FL's kept limit α < −3 partly settled; FL.1 reproduced for n = 1, 2.
- DISC-0263 (EX) → DISC-0278. Label: mathematical. Divergence half of EX.1's window proved for n ≤ 6.

## Open Questions
- Prove k_n = 2^{n−1} + 1 for every n (n ≥ 7 observed only).
- Non-degenerate monotonicity G_{n+1} > G_n for n ≥ n₀(α) below −3; possible further sign crossings like β₂, β₃.
- Complex α.

## Next Experiments
Extend the certificate to n = 7, 8; Arb cell checks of Δ_n for n₀(α) ≤ n ≤ 11 on [−6, −3].

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout b6b75e3c3fd4
python3 scripts/gasket_fractional_divergence_threshold.py   # expect "FM certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k divergence_threshold
```

## Evidence Log
- 2026-11-29 ~2:05 PM EST: repo script EXIT 0 (3.2 s); pytest 1 passed; independent sympy Sturm-count check held for n ≤ 5, degree gap and c_n for n ≤ 6.

## Change History
- 2026-11-29 ~2:10 PM EST: created.
- 2026-11-29 ~3:15 PM EST: status note. The kept assumption 'EX.1 finiteness half' is proved for n <= 6 by Theorem FN (informational-flux-identity a7971e89521b; DISC-0279): D_n has no root in [0,oo) and |f_n| <= C_n t^-k_n for t >= T_n, so FM.3 is unconditional for n <= 5. The text above is kept as first written.
- 2026-11-29 ~4:20 PM EST: status note. Theorem FO (informational-flux-identity 86580bb717f6; DISC-0280): the lower bound k(alpha) >= n_0(alpha) is not sharp below -3; G_5 < G_4 at alpha = -15/2, -7, -4, -7/2. The text above is kept as first written.
