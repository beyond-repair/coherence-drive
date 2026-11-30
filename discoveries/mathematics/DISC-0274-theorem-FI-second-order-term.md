# Discovery: Theorem FI, the second-order term of the weighted refinement limit in closed form on Re α < 1: ½W − ρ^{−n}H_n = V·3^{−n} + V₂·5^{−n} + o(5^{−n}), V₂ = (2+3α)·W(α−1)/120

## Discovery ID
DISC-0274

## Status
THEOREM (mathematical sense only, conditional on a prose proof) for FI.1–FI.3: the repository writes a dominated-convergence proof in the script header and labels these items DERIVED, "not machine-checked and not interval-certified". FI.4: the three Arb enclosures of W(−2), W(−1), W(−½) and the exact rational coefficient algebra are certified; the V₂ values follow only if FI.3 holds. FI.5 is OBSERVED. The method is KNOWN: Koenigs linearization, Tannery's theorem, dominated convergence, integration by parts. Whether the closed form is new is UNRESOLVED; no literature search was done. **Status change, conditional on FI.3:**
- DISC-0273: the kept limits "nothing for α < −1 or non-real α" and "no closed form of the next-order term" go from OPEN to the explicit asymptotic V₂. Monotonicity holds eventually, for n ≥ n₁(α), for every real α < 1, but n₁ is not explicit.
- DISC-0267: FB.3's limit 3^n D_n → V extends from −1 ≤ Re α < 1 to all of Re α < 1.

No kept failure.

## Date Discovered
2026-11-29. The commit is from 5:55 AM EST and was indexed at about 6:30 AM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit a315fd735f49 (2026-11-29T10:55:20Z = 2026-11-29 5:55:20 AM EST). Parent: 193d366ba0b3 (Theorem FH, DISC-0273).

## Original Evidence
- GASKET.md §Theorem FI (+16 lines) and a Reproduce line.
- scripts/gasket_fractional_corner_h_alpha_second_order.py (new, 261 lines). The proof sketch for FI.1–FI.5 is in the module docstring. The script uses python-flint arb at 128 bits for the W enclosures and mpmath for the observations, and exits 1 on any failure.
- CLAIM_STATUS.md: one new row. The other changed lines only unescape quotes and change no wording.
- tests/test_flux_identity.py: HAlphaSecondOrderTests (+22 lines, floats only).

## Discovery
Notation of FB/FH: f = 1/(6P(5+ψ(t/5))), R = 1/(3P), D_n = W/2 − G_n, V(α) = ½∫t^{1−α} f R. FB.1 split: f_n/f = e^Δ/(1+E).
- FI.1: on t ≤ 3^n, 5^n Δ ≤ B(t). B(t) is an n-free dominator of size t·[κM(c*·log₅⁺t + 1)/10 + …] with M = max(1,t)^{log₅2}. FB.1's Λ_n carried a factor c*·n.
- FI.2: 5^n Δ(t) → Q(t) = −(t²/20) f′/f + t/30 pointwise. This follows from the Koenigs expansion φ(x) = x − x²/20 + O(x³) (EV.1) and Tannery's theorem.
- FI.3: (5/3)^n [3^n D_n − V] → ∫t^{−α}[(2/15) t f + (t²/20) f′] dt. Integrating by parts gives ((2+3α)/60)·∫t^{1−α} f = (2+3α) W(α−1)/120 for every complex α with Re α < 1.
- FI.4: Arb gives W(−1) ∈ [71.795668675284, 71.795668675337] and W(−2) ∈ [11291.8334854813, 11291.8334854916]. From these, V₂(0) = W(−1)/60 ≈ 1.19659447792 and V₂(−1) = −W(−2)/120 ≈ −94.0986123790, given FI.3. For real α < 1, W(α−1) > 0, so 3^n D_n − V has exact order (3/5)^n with the sign of 2+3α (for α ≠ −2/3).
- FI.5 (OBSERVED): mpmath quadrature at n ≤ 40 converges to V₂ geometrically at α = 0, −1, −3, ½, 0.3+2i and −1.5+i. At α = −2/3, V₂ = 0.

## Why It Matters
FI gives the second asymptotic term of the weighted refinement limit in closed form, written through W itself, one step down in α. It also removes FB/FH's restriction to α ≥ −1 for the leading-order limit, and it closes EW's (DISC-0262) open item "the next term of 3^n H_n(0)".

## Derivation
I checked the derivation and re-derived the formal steps here.
- Expand f − f_n = f(1 − e^Δ/(1+E)).
- The (3/5)^n part of 3^n E contributes t/6 after the factor (5/3)^n.
- The 3^n·Δ part contributes −5^n Δ·f → −Q f = (t²/20) f′ − (t/30) f.
- The 1/P_n − 1/P part is O(5^{−n}), and the E² part is O(3^{−n}), so both vanish after the factor (5/3)^n.
- So the limit integrand is t^{−α}[(1/6 − 1/30) t f + (t²/20) f′] = t^{−α}[(2/15) t f + (t²/20) f′].
- Integrating by parts, the boundary terms vanish for Re α < 2 because f decays super-polynomially. This gives 2/15 − (2−α)/20 = (2+3α)/60.

I read FI.1's dominator argument in the docstring but did not check it line by line. Dominated convergence on t ≤ 3^n, with the EY.3/EZ tail beyond 3^n, is the step the repository itself says is not machine-checked.

## Assumptions
As stated by the repository:
- FB.1's split, and FB.2's Λ_n ≤ 0.2374 on t ≤ 3^n for n ≥ 9;
- EV.1's Koenigs expansion;
- the EX.1/EY.3/EZ tails;
- FB's Arb W routine.

It inherits the conditional chain of the earlier gasket theorems (BG.3, BI.4). The rigour of python-flint 0.9.0's integrator is assumed (a textbook tool).

## New Results
- The two-term asymptotic ½W − ρ^{−n}H_n = V 3^{−n} + V₂ 5^{−n} + o(5^{−n}) on Re α < 1.
- The leading-order limit 3^n D_n → V on all of Re α < 1.
- G_{n+1} > G_n eventually, for every real α < 1, including α < −1.
- The sign of the correction flips at α = −2/3.

## Prior Art
Two-term asymptotics through Koenigs linearization, followed by dominated convergence and integration by parts, are standard. I did no literature search on this construction.

## Novelty Analysis
The method is KNOWN. The closed form is specific to this construction, and its novelty is UNRESOLVED.

## Falsification Attempts
- I reran the repository script on the box at a315fd735f49 in default mode. It gave EXIT 0, 6.6 s, and "all FI checks passed". The W enclosures match the commit, and FI.5 at α = 0, n = 30 gives a residual of −3.961e−7, matching GASKET.md.
- The repository CI test HAlphaSecondOrderTests passed: 1 test, 0.89 s.
- I also wrote a check that does not use repository code: /workspace/corpus-discovery/fi_check.py. It uses mpmath at 30 digits and its own ψ, built from a third-order Koenigs seed whose conjugacy residual is 0 to working precision. It integrates with mp.quad over 27 log-intervals on [1e−30, 5^12], a different quadrature from the repository's Simpson rule.
  - α = 0: V = 2.671822812 (matches EV/FB c), V₂ = 1.196594478. (5/3)^n(3^n D_n − V) is 1.191776229 at n = 14 and 1.196550821 at n = 22.
  - α = −2, outside FB/FH's range: V = 89799.95, V₂ = −141815.3468. The value is −142346.92 at n = 14 and −141820.17 at n = 22, converging.
  - α = 0.5 + 1i, complex: V₂ = −0.1627891373 + 0.0182269738i. At n = 22 the value is −0.1627885668 + 0.0182246909i.
  - **The check held** at all three points. I found no counterexample.
- Consistency: the commit message, GASKET.md, CLAIM_STATUS.md and the test agree. All three label FI.1–FI.3 DERIVED and limit THEOREM to the enclosures.

## Experimental Validation
Not applicable (pure mathematics). These are functions on a graph, not a flux, not thrust. The repository's Stage 2 remains blocked.

## Mathematical Status
- THEOREM, conditional on a prose proof: FI.1–FI.3.
- THEOREM: the FI.4 enclosures.
- OBSERVED: FI.5.
- OPEN: an explicit n₀(α), the rate of the o(5^{−n}) remainder, the next order at α = −2/3, a finite-n two-sided bound that closes FH's U − L gap, and a machine-checked FI.3.

## Patent Relevance
None.

## Related Discoveries
- DISC-0273 (Theorem FH): its kept limits on α < −1, non-real α and the next-order term are settled asymptotically (n₁ not explicit). Label: mathematical.
- DISC-0267 (Theorem FB): FB.1's split and FB.2's Λ_n bound are reused, and FB.3's range extends to Re α < 1. Label: mathematical.
- DISC-0261 (Theorem EV): the EV.1 Koenigs coefficient −1/20 drives Q. Label: mathematical.
- DISC-0262 (Theorem EW): W is holomorphic on Re α < 1, which gives W(α−1); EW's open item "next term of 3^n H_n(0)" is closed. Label: mathematical.

## Open Questions
- An explicit n₀(α) and the remainder rate (observed to be geometric).
- The third-order term, and the case α = −2/3.
- An interval-certified version of FI.3.

## Next Experiments
- Certify FI.3's dominator with Arb on cells.
- Extract the next coefficient, which is expected at order (3/5)^{2n} or 9^{−n}·…, from the observed residuals.

## Reproduction Instructions
- Repository: python3 scripts/gasket_fractional_corner_h_alpha_second_order.py at informational-flux-identity a315fd735f49 takes about 7 s by default. FI_FULL=1 takes about 18 min under load.
- Independent check: python3 fi_check.py (mpmath, about 10 min).

## Evidence Log
- 2026-11-29 ~6:30 AM EST: I read the commit and the docstring proof and re-derived the formal limit and the IBP coefficient. The CI test passed. The repository script reran with EXIT 0 (6.6 s). The independent mpmath check held at α = 0, −2 and 0.5+1i.

## Change History
- 2026-11-29 ~6:30 AM EST: created.
- 2026-11-29 ~12:15 PM EST: status note. Theorem FK (informational-flux-identity 845cccce4496; DISC-0276) proves FI.3's limit with an explicit Arb-certified remainder, |(5/3)^n(3^n D_n - V) - V2| <= C3 (5/9)^n for every n >= 12 on -3 <= Re alpha < 1 (FK.1/FK.2 written lemmas with exact/Arb checks, not formalised in a proof assistant). So the 'conditional on a prose proof' status of FI.1-FI.3 becomes THEOREM on -3 <= Re alpha < 1; for Re alpha < -3 it stays conditional on FI's prose proof. The open items 'explicit n0', 'remainder rate', 'third-order term' and 'alpha = -2/3' are settled on [-3,1) (FK.4 V3 = -(1/4) int t^(2-alpha) f R^2; FK.5). Independent mpmath check of V3(0), V3(-2/3) held. The text above is kept as first written.
