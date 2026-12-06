# Discovery: Theorem FJ, the mesh residual constant κ_n(α) is negative at every level n ≥ 1 and every α ∈ (0, 1), κ_n ≤ −0.972·(2/5)^n / R_n

## Discovery ID
DISC-0275

## Status
THEOREM (mathematical sense only, repository proof, every step elementary) for FJ.1–FJ.4; FJ.5 OBSERVED. Method KNOWN: the Rayleigh/Stieltjes spectral inequality, plus pole location for a positive-residue resolvent under the gasket decimation recursion (a spectral-decimation-type argument). Whether the explicit constant 0.243 is new is UNRESOLVED; it is not sharp. **Status change: DISC-0129 (Theorem BA) open item "certified levels ≥ 5": the SIGN of κ_n is now THEOREM at every level n ≥ 1, for every α ∈ (0, 1) (BA had α = 0.45, n ≤ 4). The VALUES κ_n for n ≥ 5 remain uncertified.** Kept failure BA.1 (DISC-0130, REJECTED) stands: the sign is a discrete Newton's-third-law defect of the one-sided corner stencil under reading BA, not an informational residual and not thrust.

## Date Discovered
2026-11-29 (commit 7:03 AM EST; indexed ~9:05 AM EST).

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit 6ed602d4a370b5f773306a2c59fad32b35dde451 (2026-11-29T12:03:28Z = 7:03:28 AM EST). Parent: a315fd735f49 (Theorem FI, DISC-0274).

## Original Evidence
- GASKET.md §Theorem FJ (+14 lines) and Reproduce line.
- scripts/mesh_maxwell_sign.py (new, 156 lines; numpy, sympy optional; exit 1 on any failure; proof in module docstring).
- CLAIM_STATUS.md (+1 row); tests/test_flux_identity.py (+32 lines).

## Discovery
Notation of BA/BB: v = e_a − e_b, R_n = vᵀ(L^α)⁺v, σ_n = ½ vᵀL^{1−α}v, κ_n = 2^n (4/R_n²)(3Y_n − σ_n) (BB.1), 0 < Y_n ≤ 5^{−n}R_n/2 (BB.2).
- FJ.1: 3Y_n ≤ (3/2)5^{−n}R_n (BB.2).
- FJ.2: σ_n ≥ θ_n R_n/2, θ_n = smallest eigenvalue of L_n carrying weight of v (v ⊥ 1).
- FJ.3: θ_n ≥ 5^{1−n}(5−√13)/2 > 3.486·5^{−n}. r_n(s) = ½vᵀ(L_n+s)^{−1}v has positive residues; under r_{n+1}(s) = (2+s)(5+s) r_n(p)/((6+s) − 2p r_n(p)), p = s(s+5), for −g(θ_n) < s < 0 one has −θ_n < p < 0, p r_n(p) ≤ 0, denominator ≥ 6+s > 0, so θ_{n+1} ≥ g(θ_n) ≥ θ_n/5, g(t) = (5−√(25−4t))/2, θ_0 = 3.
- FJ.4: σ_n − 3Y_n > 0.243·5^{−n}R_n, so κ_n(α) ≤ −0.972(2/5)^n/R_n < 0 for all n ≥ 1, α ∈ (0,1). Hence BA's integrated divergence D = κ_n Q(d) after removing the Maxwell piece is nonzero at every level whenever Q(d) ≠ 0 (reading BA only).

## Why It Matters
It removes the level-4 ceiling of DISC-0129's certificate for the sign question and covers all α ∈ (0,1); it uses no spectral-decimation citation, only the recursion already symbolically checked in BB.

## Derivation
Re-derived here. FJ.2: σ_n = ½Σλ^{1−α}c_k² ≥ θ_n·½Σλ^{−α}c_k² = θ_nR_n/2 (sum over λ_k ≥ θ_n with c_k ≠ 0). FJ.3: for |s| < g(θ_n) ≤ 2.5, |p(s)| = |s|(5−|s|) < θ_n (monotone on [0, 2.5]); λ_k + p > 0 so r_n(p) > 0 and p r_n(p) < 0; numerator finite, denominator ≥ 6+s > 0; r_{n+1} is rational and equals the RHS, so it has no pole on (−g(θ_n), 0); s ≥ 0 has no poles (c_k = 0 on λ = 0). g(5−g) = t gives g ≥ t/5 and monotone iteration gives θ_n ≥ 5^{1−n}g(3). FJ.4: 1.7430 − 1.5 = 0.2430; κ_n ≤ 2^n(4/R_n²)(−0.243·5^{−n}R_n). Consistent.

## Assumptions
As stated by the repo: Assumption BA's reading; BB.1's formula; BB.2's bound on Y_n (THEOREM, DISC-0132; Stieltjes representation, so real α ∈ (0,1)); AQ/BB recursion (symbolic check in BB).

## New Results
Uniform negativity of κ_n on all levels and all α ∈ (0,1) with explicit rate bound −0.972(2/5)^n/R_n.

## Prior Art
Rayleigh-quotient inequality and resolvent pole tracking via the gasket decimation map p(s) = s(s+5) are standard (spectral decimation, Fukushima–Shima). No literature search on κ_n.

## Novelty Analysis
Method KNOWN; constant specific to this construction, novelty UNRESOLVED. The bound θ_n ≥ 3.486·5^{−n} is far from the observed 5^nθ_n → ≈18.

## Falsification Attempts
- Repo script rerun on the box at 6ed602d4a370: ALL OK, EXIT 0, 54.1 s; κ_1..κ_4(0.45) match BA's certified digits; n = 6 κ(0.45) = −62.8346, κ(0.9) = −3.45499 below bound.
- Repo CI test: 1 passed (0.16 s).
- Independent of repo code: /workspace/corpus-discovery/fj_check.py (own gasket construction and numpy eigh, corners (0,0),(N,0)): 5^nθ_n = 8.4861, 14.2578, 16.8173, 17.6691, 17.9436, 18.0327 (n = 1..6; matches FJ.5, θ_1 = 1.69722 as the repo states); θ_n ≥ 3.4861·5^{−n} at every n; σ_n/(θ_nR_n/2) ≥ 1.0612 (n = 1, α ∈ {0.05,0.45,0.9,0.99}). **Held**; no counterexample.
- Consistency: commit message, GASKET.md, CLAIM_STATUS.md and test agree; kept failure BA.1 explicitly retained.

## Experimental Validation
Not applicable (pure mathematics). Functions on a graph, not a flux, not thrust; Stage 2 remains blocked.

## Mathematical Status
THEOREM (FJ.1–FJ.4); OBSERVED (FJ.5); OPEN: sharp constant (≈18), certified κ_n values n ≥ 5, sign of Q(d) beyond BA, α outside (0,1).

## Patent Relevance
None.

## Related Discoveries
- DISC-0129 (Theorem BA): open item "certified levels ≥ 5" → sign THEOREM for all n, all α ∈ (0,1). Label: mathematical.
- DISC-0132 (Theorem BB): BB.1 and BB.2 used directly; consistent with K < 0 (α < log3/log5) and with 2^{−n}κ_n → 0 for α ≥ log3/log5. Label: mathematical.
- DISC-0130 (Kept Failure BA.1, REJECTED): stands. Label: conceptual.

## Open Questions
Sharp asymptotic of 5^nθ_n (observed ≈18.03); whether σ_n/(3Y_n) admits a uniform lower bound better than 1.16.

## Next Experiments
Iterate g exactly from θ_0 = 3 using the true decimation branch to sharpen 3.486 toward 18.

## Reproduction Instructions
python3 scripts/mesh_maxwell_sign.py at informational-flux-identity 6ed602d4a370 (~1 min). Independent: python3 fj_check.py.

## Evidence Log
- 2026-11-29 ~9:05 AM EST: commit read; proof re-derived; repo script EXIT 0; CI test passed; independent eigen check held n ≤ 6.

## Change History
- 2026-11-29 ~9:05 AM EST: created.
- 2026-12-06 ~10:20 AM EST: scope note. FJ's kappa_n < 0 is the m = n (finest corner cell) case; Theorem FX (DISC-0289) shows the level-0 corner-cell rule gives kappa_(n,0) = 0, while 1 <= m <= n <= 4 stay negative. FJ's THEOREM status is unchanged. The text above is kept as first written.
