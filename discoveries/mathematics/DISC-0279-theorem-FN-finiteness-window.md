# Discovery: Theorem FN, the finiteness half of EX.1's convergence window is a theorem for n = 1, …, 6: G_n < ∞ exactly on (−2^{n−1}, 1)

## Discovery ID
DISC-0279

## Status
THEOREM (mathematical sense only) for FN.1–FN.3. FN.1 and FN.2 use exact rationals (Sturm sequences, shift-positivity certificates). FN.3 combines them with FM.2 (DISC-0278). The method is KNOWN: Sturm root counting, comparison bounds, and absolute integrability of t^{−α}·(bounded rational function with degree gap k). Novelty of the thresholds is UNRESOLVED; no literature search was done.

**Status changes:**
- DISC-0278 (FM): the kept limit "EX.1 finiteness half still an ASSUMPTION" goes from ASSUMPTION to THEOREM for n ≤ 6. FM.3's degenerate kept failure (G_{n+1} < G_n = +∞ on (−2^n, −2^{n−1}], n ≤ 5) is now unconditional.
- DISC-0263 (EX): for n ≤ 6, the convergence window −2^{n−1} < α < 1 is now proved on both sides for real α (divergence by FM, finiteness by FN). n ≥ 7 is still ASSUMPTION/OBSERVED.

## Date Discovered
2026-11-29. The commit is from 2:44 PM EST; it was filed at about 3:15 PM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit a7971e89521b (2026-11-29T19:44:02Z = 2026-11-29 2:44 PM EST). Parent: b6b75e3c3fd4 (Theorem FM, DISC-0278).

## Original Evidence
- GASKET.md §Theorem FN (new section, +14 lines) and a Reproduce line.
- scripts/gasket_fractional_finiteness_window.py (new, 97 lines; exits 1 on failure). It imports FL's `f_rational` and FM's `certify` (for T_n).
- CLAIM_STATUS.md: one new row.
- tests/test_flux_identity.py: FinitenessWindowTests (+16 lines; n ≤ 4 in CI, plus a Sturm negative control).

## Discovery
G_n(α) = ∫₀^∞ t^{−α} f_n dt, f_n = N_n/D_n, k_n = 2^{n−1} + 1.
- **FN.1.** For n ≤ 6, D_n(0) > 0, gcd(D_n, D_n′) = 1, and Sturm's theorem gives no real root of D_n in [0, ∞). So f_n is continuous and bounded on [0, ∞).
- **FN.2.** With C_n = 2|lead N_n / lead D_n| (15, 5625, 6.5918·10⁹, 1.88593·10²⁴, 2.01005·10⁵⁸, 1.16136·10¹³⁷), C_nD_n ∓ t^{k_n}N_n shifted to t = T_n + u have nonnegative coefficients, so |f_n| ≤ C_n t^{−k_n} for t ≥ T_n.
- **FN.3.** ∫₀^∞ t^{−Re α}|f_n| dt < ∞ for −2^{n−1} < Re α < 1. With FM.2, for real α, G_n is finite exactly on (−2^{n−1}, 1), n ≤ 6.

## Why It Matters
It removes the last stated assumption from the FL/FM monotonicity-threshold chain for n ≤ 6, so FM.3's degenerate failures are proved outright. This is about functions on a graph; it says nothing about flux or thrust.

## Derivation
Near 0: f_n is bounded (FN.1), and t^{−Re α} is integrable on (0, 1] iff Re α < 1. Near ∞: |t^{−α} f_n| ≤ C_n t^{−Re α − k_n}, which is integrable iff Re α + k_n > 1, i.e. Re α > −2^{n−1}. On the compact middle range [1, T_n] the integrand is continuous. Divergence for real α ≤ −2^{n−1} is FM.2.

## Assumptions
- FL's exact rational form of f_n (`f_rational`).
- T_n taken from FM.

## New Results
For n ≤ 6 and real α: the exact finiteness window (−2^{n−1}, 1). Absolute convergence on the strip −2^{n−1} < Re α < 1.

## Prior Art
Sturm's theorem and comparison tests are textbook. Novelty of these specific windows is UNRESOLVED.

## Novelty Analysis
Method KNOWN; it completes an internal assumption. Novelty is UNRESOLVED.

## Falsification Attempts
1. Repo script at a7971e89521b: "FN certified", EXIT 0 (33.8 s wall, 15.8 s CPU on this box). Negative control found 2 roots, as expected. pytest (FN and FM tests): 2 passed.
2. Independent sympy check, not using the repo's Sturm code: `count_roots(0, ∞)` of D_n = 0 for n ≤ 6; gcd(D_n, D_n′) has degree 0; D_n(0) = 150, 750, 3750, 18750, 93750, 468750 (> 0). The tail polynomials C_nD_n ∓ t^{k}N_n have 0 real roots on [T_n, ∞) (n ≤ 5) and are positive at T_n (n ≤ 6); C_n matched the repo's values.
3. Note: N_n and D_n share a common factor of degree 2^{n−1} (see DISC-0278). It has no root in [0, ∞) because D_n has none, so it does not affect FN.
4. The docstring's "iff" for complex α refers to absolute integrability. That depends only on Re α, and FM.1's lower bound gives the divergent side. GASKET.md does not claim divergence of the (non-absolute) integral for complex α. No contradiction was found.

## Experimental Validation
Not applicable (pure mathematics).

## Mathematical Status
THEOREM (FN.1–FN.3).

## Patent Relevance
None.

## Related Discoveries
- DISC-0278 (FM) → DISC-0279. Label: mathematical. FM's kept assumption (EX.1 finiteness half) proved for n ≤ 6; FM.3 now unconditional.
- DISC-0263 (EX) → DISC-0279. Label: mathematical. Both halves of EX.1's window proved for n ≤ 6.

## Open Questions
- n ≥ 7: degree gap 2^{n−1} + 1 and positivity of D_n on [0, ∞).
- Non-degenerate monotonicity below −3; complex α.

## Next Experiments
Extend FM/FN to n = 7, 8 (degrees 127/192 and above). A structural proof of the degree gap from the recursion f_n = R_n/(2(5 + ψ_{n−1}(t/5))).

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout a7971e89521b
python3 scripts/gasket_fractional_finiteness_window.py   # expect "FN certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k finiteness_window
```

## Evidence Log
- 2026-11-29 ~3:10 PM EST: repo script EXIT 0; pytest passed; independent sympy root-count check held.

## Change History
- 2026-11-29 ~3:15 PM EST: created.
- 2026-11-29 ~4:20 PM EST: status note. The open item 'monotonicity below -3' is answered negatively at n = 4 by Theorem FO (informational-flux-identity 86580bb717f6; DISC-0280): G_5 < G_4 at alpha = -7/2 (certified), crossing beta_4 in (-7/2,-13/4). The text above is kept as first written.
- 2026-11-29 ~8:25 PM EST: status extension. FN.2's tail bound |f_n| ≤ C_n t^{−(2^{n−1}+1)} (certified here for n ≤ 6 and t ≥ T_n) is now proved by hand for every n and every t > 0 by Theorem FS.1 (informational-flux-identity e5cb2bc21a3a; DISC-0284), with the same constant C_n = 3^n·5^{n·2^{n−1}} (= 2·|lead N_n/lead D_n|); FS.2 extends FN.3's window (−2^{n−1}, 1) to every n. The FN statements above stay as first written and remain valid; nothing is withdrawn.
