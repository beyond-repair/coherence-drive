# Discovery: Theorem FY, the stencil-family mesh residual at n = 5, and no constant per-level ratio at α = 0.45

## Discovery ID
DISC-0290

## Status
THEOREM (mathematical sense only) for FY.1. KEPT FAILURE FY.2: the repository's own failure record; the scaling claim it tests (κ_{n+1,m} = c_m κ_{n,m} with c_m independent of n, the α = 1 shape of FX.2') is REJECTED at α = 0.45. FY.3 is OBSERVED.
- FY.1 is an interval certificate (FX's BA pipeline: exact Krylov annihilator, mpmath.iv at 120 digits). It covers α = 0.45, d = (1, −1/2, −1/2), n = 5, m = 1..5.
- Method KNOWN (interval arithmetic). Novelty of the constants UNRESOLVED (not searched).

## Date Discovered
2026-12-06 (repo commit 2026-12-06 11:02 AM EST; archived ~11:20 AM EST)

## Source Repositories
beyond-repair/informational-flux-identity (main)

## Original Evidence
- Commit ae56582328e69c3e04a0b9978b8245d31abbe336 (2026-12-06T16:02:32Z): Theorem FY. Files: GASKET.md §"Theorem FY" (after §Theorem FX, ~line 7293) and Reproduce block; CLAIM_STATUS.md (+1 row, line 174); README.md; new scripts/mesh_stencil_scale_n5.py (imports mesh_stencil_scale.certify_level); tests/test_cli.py (+16, CI certifies ratios for n ≤ 3 only).
- Extends Theorem FX (DISC-0289), which itself extends Theorem BA (DISC-0129) and Theorem FJ (DISC-0275).

## Discovery
Same setup as FX: Assumption BA with item 3 replaced by the level-m corner-cell gradient g^{(m)}, D^{(m)}_n = κ_{n,m}(α) Q(d).
- FY.1: κ_{5,m}(0.45) < 0 for m = 1..5, pairwise distinct. Enclosures: κ_{5,1} ∈ [−3.3509837690265, −3.3509705881862], κ_{5,2} ∈ [−6.4562727363925, −6.4562475148885], κ_{5,3} ∈ [−11.824109222405, −11.824060889893], κ_{5,4} ∈ [−20.586396829548, −20.586305488807], κ_{5,5} ∈ [−33.561391353243, −33.561221701189]. With FX.2: κ_{n,m}(0.45) < 0 for 1 ≤ m ≤ n ≤ 5.
- FY.2 (kept failure): the ratios κ_{n+1,1}/κ_{n,1} for n = 1..4 are 0.923697764148, 0.950280086557, 0.966607826196, [0.976929038473, 0.976932881164]: pairwise disjoint, none near 3/5. Same for m = 2 (0.985686, 0.994215, [0.996099544, 0.996103435]) and m = 3 (1.056962, [1.041775295, 1.041779554]).
- FY.3 (observed): m = 1, 2 ratios rise towards 1 from below; m = 3, 4 ratios exceed 1 (m = 4: [1.111191, 1.111197]); m = 3 ratios fall with n. No limit claimed.

## Why It Matters
It closes one of FX's kept limits (the sign for n = 5) and shows that the α = 1 nesting (FX.2') does not carry over to α = 0.45, so the n ≥ 6 sign cannot be had by a constant-ratio extrapolation. Inside the nested corner-cell family the sign result is now n ≤ 5. Stage 2 is still blocked (no Ψ_info, no frozen discrete gradient). Functions on a graph, not a flux or thrust.

## Derivation
FY.1 is a certificate, not a derivation. FY.2 follows from FY.1 and FX.2 by interval division; the repository's explanation (q_c = (L_n^α u)_c is non-local at α < 1, so level-n data are not rescaled level-m data) is an explanation, not a proof of any rate.

## Assumptions
- Assumption BA with the level-m stencil, exactly as in FX (DISC-0289).
- The correctness of the repository's BA pipeline (certify_level) and of mpmath.iv.

## New Results
- κ_{n,m}(0.45) < 0 for all 1 ≤ m ≤ n ≤ 5 (certified).
- No n-independent per-level ratio at α = 0.45 for m = 1, 2, 3 (certified).

## Prior Art
- Stencil dependence of discrete residuals is classical (see DISC-0289). Interval/Krawczyk certification is classical. No literature search on the constants.

## Novelty Analysis
- Mechanism KNOWN; FY is an extension of the repository's own FX certificate. Constants UNRESOLVED.

## Falsification Attempts
1. Re-run: scripts/mesh_stencil_scale_n5.py re-run by this archive on a fresh clone at ae56582 (result in Evidence Log).
2. Ratio arithmetic re-done by hand from the printed enclosures: κ_{5,1}/κ_{4,1} ≈ 3.35097/3.43011 ≈ 0.97693, inside the printed interval; the m = 1 and m = 2 sequences increase, the m = 3 sequence decreases, as FY.3 states.
3. Precision attack: at n = 5 the m = 0 enclosure has width 3.4·10⁻⁶ (n ≤ 4: ≤ 1.1·10⁻³⁸), so n = 5 values carry only about 5–6 certified digits. The repository states this. Negativity margins (|κ| ≥ 3.35) and gaps between distinct κ_{5,m} are far larger than the widths, so FY.1 is not threatened. The m = 4 ratio has only one data point, so nothing about its trend is claimed.
4. Presentation: the new CLAIM_STATUS.md FY row (line 174) again sits after the table's closing prose, like the FX row (line 173), so neither renders as a table row. Left for the user.

## Experimental Validation
Certificate only; no physical experiment applies.

## Mathematical Status
Theorem (certified, n = 5) + kept failure (scaling claim rejected) + observation.

## Patent Relevance
None.

## Related Discoveries
- DISC-0289 (FX): FY extends FX.2 to n = 5 and tests FX.2' at α = 0.45. Label: mathematical.
- DISC-0129 (BA), DISC-0275 (FJ): κ_{5,5} is the n = 5 BA/FJ constant. Label: mathematical.

## Open Questions
- Sign of κ_{n,m}(0.45) for n ≥ 6 (level 6 has N = 1095 vertices; n = 5 took ~551 s at N = 366).
- Limit in n at fixed m; other stencil families; α ≠ 0.45, 1.

## Next Experiments
- A cheaper certification route for n = 6 (e.g., decimation/Schur recursion instead of dense Krylov).

## Reproduction Instructions
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity && git checkout ae56582328e69c3e04a0b9978b8245d31abbe336 && python3 scripts/mesh_stencil_scale_n5.py  (exit 0 expected; ~10 min)

## Evidence Log
- 2026-12-06: scripts/mesh_stencil_scale_n5.py re-run by this archive on a fresh clone at ae56582: exit 0, elapsed 551.7 s (wall 9m12s); every printed enclosure and ratio matches the commit message and GASKET.md digit for digit.
- GitHub checks on ae56582: test:completed/success (CI covers float sanity and n ≤ 3 ratios only, not the n = 5 certificate).
- No independent reimplementation; values come from the repository's own pipeline.

## Change History
- 2026-12-06 ~11:20 AM EST: created.
