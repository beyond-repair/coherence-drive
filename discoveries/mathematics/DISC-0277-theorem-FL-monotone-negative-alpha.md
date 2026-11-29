# Discovery: Theorem FL, small-n monotonicity in n on real α ∈ [−3, −1] and the sharp start index of monotonicity on [−3, 1); kept failures at n = 2 (β₂ ∈ (−1.1503, −1.1501)) and n = 3 (β₃ ∈ (−2.0752, −2.0750))

## Discovery ID
DISC-0277

## Status
THEOREM (mathematical sense only) for FL.1–FL.5:
- FL.1 rests on exact rationals.
- FL.2–FL.4 rest on certified Arb cell integration, root isolation with a derivative lower bound, and certified witnesses.
- FL.5 is a consequence of FL.1–FL.4 together with FF.1, FG.4, FH.4 and FK.5(c).

FL.6 is OBSERVED. The method is KNOWN: interval integration, root isolation by the intermediate value theorem plus a monotone derivative, and divergence tests. Whether β₂, β₃ and the thresholds are new is UNRESOLVED; no literature search was done.

**KEPT FAILURES, each with a certified witness:**
- FL.1 is degenerate: H₁ = +∞ for α ≤ −1 and H₂ = +∞ for α ≤ −2.
- FL.3: G₄ < G₃ on [−3, β₃).
- FL.4: G₃ < G₂ on (−2, β₂).

FF.2 stands.

**Status changes:**
- DISC-0276 (FK): the kept limit "n ≤ 11 not covered for α < −1" goes from OPEN to THEOREM, with the kept failures above.
- DISC-0273 (FH): the kept limit "α < −1 open" is now fully settled on [−3, −1]. Monotonicity in n holds from the sharp index k(α) on all of [−3, 1).
- DISC-0272 (FG): FG.4's rule "G₂ > G₁ iff α > β_c" is extended below −1 by FL.1's degenerate case (G₁ = +∞).

## Date Discovered
2026-11-29. The commit is from 11:14 AM EST; it was indexed at about 12:15 PM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit 1f073317d67f (2026-11-29T16:14Z = 2026-11-29 11:14 AM EST). Parent: 845cccce4496 (Theorem FK, DISC-0276).

## Original Evidence
- GASKET.md §Theorem FL (new section). FK's kept-limits line is edited to add "closed by Theorem FL". There is also a Reproduce line.
- scripts/gasket_fractional_corner_h_alpha_monotone_negative.py (new, 314 lines; exits 1 on any failure). It imports FF's tasks and FC's evaluator unchanged and uses arb at 128 bits with adaptive bisection. It accepts the options --jobs=, --n= and --no-small.
- CLAIM_STATUS.md: one new row.
- tests/test_flux_identity.py: HAlphaMonotoneNegativeTests (+25 lines, exact rationals and floats).

## Discovery
G_n(α) = ρ^{−n}H_n = ∫₀^∞ t^{−α} f_n dt converges exactly for −2^{n−1} < α < 1 (EX.1). Δ_n = G_{n+1} − G_n.
- **FL.1 (exact).** f₁ = 15/(2(t² + 35t + 225)). t²f₁ ≥ 3 for t ≥ 29, and t³f₂ ≥ 1000 for t ≥ 150. So H₁ = +∞ for α ≤ −1 and H₂ = +∞ for α ≤ −2.
- **FL.2 (Arb).** G_{n+1} > G_n for n = 4, …, 11 on all of [−3, −1]. The certified bound is 3^nΔ_n ≥ μ_n, with μ_n = 147.189, 181.922, 194.608, 199.475, 201.464, 202.347, 202.775, 202.998; each minimum is on [−5/4, −1].
- **FL.3 (Arb, n = 3).**
  - Δ₃ < 0 on [−3, −43/20], and Δ₃′ ≥ 225.508 on [−43/20, −2].
  - Δ₃(−2.0752) < 0 < Δ₃(−2.0750), and Δ₃ > 0 on [−2, −1].
  - So there is exactly one zero β₃ ∈ (−2.0752, −2.0750), and it is simple.
  - Witness: G₄(−5/2) − G₃(−5/2) ∈ [−14712.34659, −14712.34593].
- **FL.4 (Arb, n = 2, on (−2, −1]).**
  - Δ₂ < 0 on (−2, −6/5], and Δ₂′ ≥ 8.73279 on [−6/5, −11/10].
  - Δ₂(−1.1503) < 0 < Δ₂(−1.1501), and Δ₂ > 0 on [−11/10, −1].
  - So there is exactly one zero β₂ ∈ (−1.1503, −1.1501), and it is simple.
  - Witness: G₃(−3/2) − G₂(−3/2) ∈ [−129.8916415, −129.8897236].
- **FL.5.** On [−3, 1), G_n is strictly increasing in n ≥ k(α), and the start index is sharp:
  - k = 1 on (β_c, 1);
  - k = 2 on (β₂, β_c];
  - k = 3 on (β₃, β₂];
  - k = 4 on [−3, β₃].
- **FL.6 (OBSERVED, floats).** β₂ ≈ −1.150197 and β₃ ≈ −2.075087.

## Why It Matters
FL completes the monotonicity-in-n programme (FC, FF, FG, FH, FK) on real α ∈ [−3, 1). It gives the exact index from which G_n increases. Each failure below that index is either a certified finite counterexample with a located simple crossing, or a degenerate divergence.

## Derivation
I re-derived these steps by hand and with sympy:
- **f₁.** For n = 1: Z₀ = t/5, P₁ = (5/3)(Z₀+3)/(Z₀+5), 1/𝓡 = 3P₁ + (t/6)(1 + (3/5)P₁), and f₁ = 1/(2(5+Z₀)/𝓡). Simplifying gives f₁ = 15/(2(t² + 35t + 225)) exactly.
- **t²f₁ ≥ 3.** This is equivalent to 9t² − 210t − 1350 ≥ 0. The larger root is 28.5815 < 29, so the condition holds for t ≥ 29. Then t^{−α}f₁ ≥ 3/t for α ≤ −1, so H₁ = +∞.
- **t³f₂ ≥ 1000.** The numerator minus 1000·t^{−3}·denominator has its largest real root at 133.03 < 150. Its coefficients shifted to t = 150 + u are all ≥ 0, and t³f₂ → 5625/2. For α ≤ −2, t^{−α}f₂ ≥ 1000/t, so H₂ = +∞.
- **FL.5 bookkeeping, case by case:**
  - On (β₂, −1], G₁ = +∞ (FL.1), so G₂ < G₁. On (−1, β_c], G₂ ≤ G₁ (FG.4). The steps n = 2 and n = 3 are positive on (β₂, −1] (FL.4, FL.3), n = 4..11 by FL.2, and n ≥ 12 by FK.5(c). On [−1, 1), FF.1 and FH cover n ≥ 2.
  - On (β₃, β₂], G₃ ≤ G₂, with G₂ = +∞ on [−3, −2].
  - On [−3, β₃], G₄ ≤ G₃, and G₃ is finite for α > −4.
  - The case split is consistent with the inputs.

## Assumptions
As stated by the repository:
- FF's and FG's list: FB.1, EX.1, EU.1/EU.3, BD.4, EV.1/EV.2, FC.1's ball evaluator, and FC.2's tail;
- FE.3 for differentiating under the integral;
- FF.1, FG.4, FH.4 and FK.5(c), for FL.5 only.

The rigour of Arb's integrator and of acb.real_min in python-flint 0.9.0 is assumed (textbook tools).

## New Results
- Monotonicity steps n = 4..11 on [−3, −1].
- The certified crossings β₂ and β₃.
- Divergence thresholds for H₁ and H₂.
- The sharp start index k(α) ∈ {1, 2, 3, 4} of monotonicity in n on [−3, 1).

## Prior Art
Interval-arithmetic certification and root isolation are standard. I did no literature search on this construction.

## Novelty Analysis
The method is KNOWN. The thresholds β₂, β₃ and k(α) are specific to this construction, and their novelty is UNRESOLVED.

## Falsification Attempts
- **Repository script.** I reran the certificate on the box at 1f073317d67f: FULL certificate (all n = 4..11 plus the small-n FL.3/FL.4 parts, not a reduced run), `--jobs=8`, box load ~7-12: **EXIT 0, 671.9 s script elapsed (672 s wall), 'all FL checks passed'** (24 ok lines, adaptive depth 4). Every printed constant matches GASKET.md: mu_4..mu_11 = 147.189, 181.922, 194.608, 199.475, 201.464, 202.347, 202.775, 202.998; FL.3 bounds -1650.73, 225.508, 55.8059; FL.4 bounds -8.11795, 8.73279, 3.97693; both witness enclosures identical. Repository reported 644.4 s; the difference is box load. Wording note (not a contradiction): the script labels the FL.4 'hi' range [-2, -6/5] while GASKET states (-2, -6/5]; at alpha = -2, G_2 = +oo (FL.1), so G_3 - G_2 < 0 holds trivially there and the upper-bound certificate stays valid.
- **CI tests.** HAlphaMonotoneNegativeTests (with HAlphaRemainderRateTests) passed under pytest: 2 passed in 0.86 s.
- **Independent check** (/workspace/corpus-discovery-fkfl/checks/fkfl_check.py, no repository code). It uses sympy for FL.1 and mpmath at 30 digits with its own f_n from the EU/FC definitions, integrated with mp.quad in log t up to 5^90.
  - FL.1: the f₁ identity holds, the root is 28.5815, the shifted coefficients are ≥ 0, and t³f₂ → 5625/2.
  - Witness G₃(−3/2) − G₂(−3/2) = −129.8903014, inside [−129.8916415, −129.8897236].
  - Witness G₄(−5/2) − G₃(−5/2) = −14712.3461679, inside [−14712.34659, −14712.34593].
  - Δ₂(−1.1503) = −0.0035709259 and Δ₂(−1.1501) = +0.0033523225, both inside the repository's Arb intervals.
  - Δ₃(−2.0752) = −0.2237280026 and Δ₃(−2.0750) = +0.1715065668, both inside the repository's Arb intervals.
  - Root finding gives β₂ = −1.1501969049 and β₃ = −2.0750868512, matching FL.6's −1.150197 and −2.075087.
  - 3⁴Δ₄(−1) = 152.185 ≥ μ₄ = 147.189, and 3¹¹Δ₁₁(−1) = 202.99834 ≥ μ₁₁ = 202.998. This is consistent with the minimum lying at the α = −1 end.
- **The checks held.** I found no counterexample and no contradiction with the repository text.

## Experimental Validation
Not applicable (pure mathematics). These are functions on a graph, not a flux, not thrust. The repository's Stage 2 remains blocked.

## Mathematical Status
- THEOREM: FL.1–FL.5.
- KEPT FAILURES: FL.1 (degenerate), FL.3 and FL.4, each with a witness.
- OBSERVED: FL.6.
- OPEN: α < −3, non-real α, and closed forms of β₂ and β₃.

## Patent Relevance
None.

## Related Discoveries
- DISC-0276 (Theorem FK): kept limit n ≤ 11 for α < −1 closed; FK.5(c) is used in FL.5. Label: mathematical.
- DISC-0273 (Theorem FH): FH.4 is used, and the α < −1 limit is settled on [−3, −1]. Label: mathematical.
- DISC-0272 (Theorem FG): FG.4 and β_c are used in FL.5; the n = 1 step below −1 is degenerate. Label: mathematical.
- DISC-0271 (Theorem FF): FF.1's method and tasks are reused; kept failure FF.2 stands and is extended. Label: mathematical.
- DISC-0268 (Theorem FC): the FC.1 evaluator and the FC.2 tail are reused. Label: mathematical.
- DISC-0270 (Theorem FE): FE.3 justifies differentiating under the integral. Label: mathematical.

## Open Questions
- α < −3, where more small-n failures are expected (n = 3 loses finiteness at α = −4).
- Complex α.
- Closed forms of β₂ and β₃.

## Next Experiments
- Extend the cells to [−5, −3].
- Locate β_n for n ≥ 4 below −3, if such crossings exist.

## Reproduction Instructions
- Repository: python3 scripts/gasket_fractional_corner_h_alpha_monotone_negative.py --jobs=8 at informational-flux-identity 1f073317d67f. The repository reports 644 s; 672 s on the box under load ~7-12.
- Independent check: python3 fkfl_check.py fl (mpmath, about 5 min).

## Evidence Log
- 2026-11-29 ~12:15 PM EST: I read the commit (GASKET.md, CLAIM_STATUS.md, script, test) and re-derived FL.1 by hand and with sympy, plus the FL.5 case split. Repo full certificate EXIT 0 (672 s wall, 8 workers); CI test passed; independent sympy/mpmath check held (witnesses and bracket values inside the Arb intervals; beta_2, beta_3 match FL.6).

## Change History
- 2026-11-29 ~12:15 PM EST: created.
- 2026-11-29 ~2:10 PM EST: status note. The kept limit 'alpha < -3 OPEN' is partly settled by Theorem FM (informational-flux-identity b6b75e3c3fd4; DISC-0278): H_n = +oo for alpha <= -2^(n-1) (n <= 6), so the step n -> n+1 is degenerate on (-2^n,-2^(n-1)] and k(alpha) >= min{n: alpha > -2^(n-1)}. Non-degenerate monotonicity below -3 stays OPEN. The text above is kept as first written.
- 2026-11-29 ~4:20 PM EST: status note. Theorem FO (informational-flux-identity 86580bb717f6; DISC-0280): FL.5's index k = 4 does not extend below -3; a crossing beta_4 in (-7/2,-13/4) of G_5 - G_4 is certified (uniqueness OPEN). The text above is kept as first written.
