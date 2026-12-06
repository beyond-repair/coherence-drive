# Discovery: Theorem FX, the mesh residual of the Maxwell-form reading depends on the corner-gradient stencil scale (zero at m = 0, certified negative and m-dependent for 1 ≤ m ≤ n ≤ 4)

## Discovery ID
DISC-0289

## Status
THEOREM (mathematical sense only) for FX.1, FX.2 and FX.2'. KEPT FAILURE FX.3: the repository's own failure record. The claim it tests, that the sign or nonvanishing of the BA/FJ mesh residual does not depend on the reading, is REJECTED. FX.4 is OBSERVED (floats).
- FX.1 is a short hand proof. At m = 0 every corner reads the same level-0 triangle, so g_c = g_0 for each corner, and D = −(Σ q_c) g_0 = 0 by neutrality (Theorem H).
- FX.2 is an interval certificate (BA pipeline: exact Krylov annihilator, mpmath.iv at 120 digits, Krawczyk Dirichlet solve). It covers α = 0.45 and n ≤ 4.
- FX.2' is proved from nested harmonicity at α = 1 together with Theorem G and BA.4. It is checked exactly in rationals for n ≤ 3.
- Method KNOWN. The fact that a discrete divergence or residual depends on the choice of gradient stencil is standard in numerical analysis. Novelty of the constants κ_{n,m}(0.45) is UNRESOLVED (not searched).

## Date Discovered
2026-12-06 (repo commit 2026-12-06 9:31 AM EST; archived ~10:20 AM EST)

## Source Repositories
beyond-repair/informational-flux-identity (main)

## Original Evidence
- Commit 2b6dfd17c4 (2026-12-06T14:31:58Z): Theorem FX. Files touched: GASKET.md §"Theorem FX", the new CLAIM_STATUS.md row, README.md, the new scripts/mesh_stencil_scale.py, and tests.
- Commit 98c1a45f14eeb22042e84e8aa093751ac139705a (2026-12-06T14:32:58Z): CI fix only. MeshStencilScaleTests moved to tests/test_cli.py; no mathematical change. GitHub check "test" on 98c1a45: completed, success.
- Builds on README Assumption BA and Theorem BA (DISC-0129), Kept Failure BA.1 (DISC-0130), Theorem BC (DISC-0135) and Theorem FJ (DISC-0275).

## Discovery
Keep BA's field Ψ = u, its charge q = Au and its Maxwell piece. Replace BA item 3 (the one-sided corner-cell gradient on the finest cell) with g^{(m)}_c, the affine gradient on the level-m cell at corner c, for 0 ≤ m ≤ n; m = n is BA itself. Then D^{(m)}_n = κ_{n,m}(α) Q(d), and:
- FX.1: κ_{n,0} ≡ 0 for every n, α > 0 and d.
- FX.2: at α = 0.45 and 1 ≤ m ≤ n ≤ 4, every κ_{n,m} is negative, and at each level the values are pairwise distinct. Certified values: κ_{2,1} = −3.73426953388…, κ_{3,1} = −3.54860197588…, κ_{3,2} = −6.51924214433…, κ_{4,1} = −3.43010644194…, κ_{4,2} = −6.48152843453…, κ_{4,3} = −11.3499148437…. The diagonal κ_{n,n} reproduces BA.3.
- FX.2': κ_{n,m}(1) = (3/5)^{n−m} κ_m(1) = −9 (3/5)^{n−m} ((18/25)^m − (6/25)^m).
- FX.3 (kept failure), at n = 2 and d = (1, −1/2, −1/2):
  - m = 2 gives D = (2.48021869510…, 1.43195493127…);
  - m = 1 gives D = (1.40035107521…, 0.80849307023…);
  - m = 0 gives D = 0.
  So on this mesh the answer to "is the residual nonzero after the Maxwell piece is removed?" depends on a discretization choice that the freeze does not fix.

## Why It Matters
DISC-0129 recorded BA's answer to the GASKET Stage 2 OPEN item as "yes, nonzero" for one reading only, and listed "other gradient rules" as a next step. FX classifies a one-parameter family of such rules. Inside that family, whether D is zero is a property of the stencil, not of the frozen data. This narrows what BA, FJ and BB can be cited for. Stage 2 is still blocked: there is no Ψ_info and no frozen discrete gradient.

## Derivation
- FX.1: the affine interpolant through three points is unique. At m = 0 the level-0 cell of every corner is the triangle c0c1c2, so all three corners share one gradient g_0. Then D = −Σ_c q_c g_c = −(Σ_c q_c) g_0. Neutrality (1ᵀA = 0, with q supported on C) makes this 0. BA.1's cut argument applies to any linear rule that kills constants, so the Maxwell piece integrates to 0 for every m.
- FX.2': at α = 1 the harmonic extension is nested, so u restricted to V_m is the level-m extension. The rule g^{(m)} reads only V_m. By Theorem G, q_c at level n is (3/5)^{n−m} times its level-m value. With BA.4's closed form this gives the formula.
- Archive check of the closed form, by hand: m = 1 gives −9·12/25 = −108/25. Then n = 2 gives (3/5)(−108/25) = −324/125, and n = 3, m = 3 gives −9·5616/15625 = −50544/15625. All of these match the script's exact output.
- FX.2 is a certificate, not a derivation.

## Assumptions
- Assumption BA, with item 3 replaced as above. The same Ψ, q and Maxwell piece are used for every m.
- Theorem H (neutrality), BA.1, BA.2 (Schur), BA.4 and Theorem G, as stated in the repository.
- The freeze's text does not single out any m. This is the repo's reading; see Falsification Attempts item 4.

## New Results
- Inside this family, the zero/nonzero dichotomy is decided by m.
- For n ≤ 4, every certified rule with m ≥ 1 gives the same sign (negative); only the magnitude changes with m.
- At fixed m, κ_{n,m}(0.45) moves only slightly with n (FX.4, floats; no limit claimed).

## Prior Art
- Discretization dependence of discrete divergences, residuals and forces is classical, for example consistency versus conservation of gradient stencils in finite-volume and Green–Gauss methods.
- Fractional graph Laplacians on the gasket, Schur complements and interval Krawczyk solves are classical.
- No literature search was run on the constants.

## Novelty Analysis
- The mechanism (stencil choice changes a discrete residual) is KNOWN.
- What appears specific is the explicit family κ_{n,m} on the 0.45 mesh and the exact α = 1 scaling. Novelty of these is UNRESOLVED.
- Nothing here is an invention. No patent relevance.

## Falsification Attempts
1. Re-ran the repo script at the tip 98c1a45 in a fresh clone: exit 0, 27.2 s wall, "all Theorem FX checks passed". The m = 0 enclosures have width ≤ 1.3e−65 around 0. The FX.3 witness digits match the commit message, GASKET and CLAIM_STATUS. The exact α = 1 rationals match FX.2' and BA.4.
2. pytest -k Stencil: 2 passed. The GitHub CI check "test" on 98c1a45 succeeded.
3. Hand-checked the α = 1 closed form; see Derivation.
4. Attack on the headline. The commit title says the stencil scale "fixes the sign" of the residual.
   - Across m ≥ 1, the sign never changes in the certified range (all κ_{n,m}(0.45) < 0 for 1 ≤ m ≤ n ≤ 4). Only zero versus nonzero changes, and the zero comes only from m = 0.
   - The m = 0 rule reads a fixed coarse triangle at every n. Its error does not shrink under refinement, so it is not a consistent gradient discretization as n → ∞.
   - Under a consistency requirement (for example m → ∞ with n, or n − m bounded), the certified data are compatible with a negative residual for every admissible rule.
   - So "ill-posed" (FX.3) holds relative to the freeze's text as written, not relative to standard consistency.
   - The repo's NOT THIS paragraph concedes that m = 0 ignores u inside the device, and the mathematics is unaffected. I record this as a scope caveat, not a refutation.
5. Docs defect, with no effect on the mathematics. In CLAIM_STATUS.md at 98c1a45, the FX row (line 173) is appended after the closing prose line "Parent index remains coherence-drive…" (line 172). It therefore sits outside the claims table and will not render as a table row.
6. Not done:
   - an independent reimplementation of the BA pipeline for κ_{n,m}(0.45). The certified values were reproduced only with the repo's own code;
   - certification for n ≥ 5 with 1 ≤ m < n.

## Experimental Validation
No physical experiment applies. These are functions on a graph, not a flux, and not thrust.

## Mathematical Status
- THEOREM: FX.1 (all n); FX.2 (n ≤ 4, α = 0.45); FX.2' (all n, exact check n ≤ 3).
- REJECTED (kept failure FX.3): the claim that the BA/FJ residual is reading-intrinsic.
- OPEN:
  - the sign of κ_{n,m}(0.45) for n ≥ 5 with 1 ≤ m < n;
  - limits in n at fixed m;
  - other stencil families (least squares on rings, non-boundary cells).
- OBSERVED: FX.4.

## Patent Relevance
None.

## Related Discoveries
- DISC-0129 (Theorem BA) → DISC-0289. Label: mathematical. BA is the m = n member of the family. DISC-0129's next step "other gradient rules" is answered for the nested corner-cell family only.
- DISC-0130 (BA.1 REJECTED) → DISC-0289. Label: conceptual. FX adds a second reason the BA residual is not a Stage 2 result: it is stencil-dependent.
- DISC-0135 (Theorem BC) → DISC-0289. Label: mathematical. BC showed that Green–Gauss reduces to the one-sided rule at the corners (κ^GG = κ_n). FX shows that coarser one-sided cells do not.
- DISC-0275 (Theorem FJ) → DISC-0289. Label: mathematical. FJ's "κ_n < 0 for every n" is a statement about m = n. FX adds κ_{n,0} = 0 and κ_{n,m} < 0 for 1 ≤ m ≤ n ≤ 4.
- DISC-0131/DISC-0132 (BB limit) → DISC-0289. Label: mathematical. FX.4's slow drift in n at fixed m is a counterpart to BB's 2^n growth at m = n. No limit is claimed.

## Open Questions
- Is κ_{n,m}(0.45) < 0 for all 1 ≤ m ≤ n?
- Does κ_{n,m} converge as n → ∞ at fixed m?
- Does any consistent stencil family give D = 0 or a positive D?

## Next Experiments
- Certify n = 5 for 1 ≤ m < 5 (the floats exist: −3.35098, −6.45626, −11.82409, −20.58635).
- Classify least-squares ring stencils.
- Move the CLAIM_STATUS FX row inside the table.

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout 98c1a45f14eeb22042e84e8aa093751ac139705a
python3 scripts/mesh_stencil_scale.py      # ~27-40 s, expect "all Theorem FX checks passed", exit 0
python3 -m pytest -q tests/test_cli.py -k Stencil
```

## Evidence Log
- 2026-12-06 ~10:05–10:20 AM EST:
  - read the diff of 2b6dfd17c4 and 98c1a45;
  - fresh clone at 98c1a45; script run (exit 0, 27.2 s); pytest (2 passed);
  - CI check success;
  - hand-checked the α = 1 rationals;
  - found the CLAIM_STATUS row-placement defect.
  - Scratch: /workspace/corpus-discovery-fx/ (fx_run.out).

## Change History
- 2026-12-06 ~10:20 AM EST: created.
- 2026-12-06 ~11:20 AM EST: status note. Kept limit 'sign for n >= 5' settled at n = 5 by Theorem FY (informational-flux-identity ae56582328e6; DISC-0290): kappa_(5,m)(0.45) < 0 for m = 1..5. FY.2 rejects an n-independent per-level ratio at alpha = 0.45. FX status unchanged; the text above is kept as first written.
