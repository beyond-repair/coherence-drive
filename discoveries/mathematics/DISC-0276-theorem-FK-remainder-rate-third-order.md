# Discovery: Theorem FK, an explicit certified remainder for FI's second-order term, |(5/3)^n(3^n D_n − V) − V₂| ≤ C₃(5/9)^n for n ≥ 12 on −3 ≤ Re α < 1, and the third-order term V₃ = −¼∫t^{2−α} f 𝓡² dt

## Discovery ID
DISC-0276

## Status
THEOREM (mathematical sense only) for FK.1–FK.5. FK.1 and FK.2 are written analytic lemmas whose finite inequalities the script checks exactly (rational polynomials) or with Arb; they are not formalised in a proof assistant. FK.3–FK.5 are Arb-certified constants on 16 cells of width ¼ in [−3, 1). FK.6 is OBSERVED. The method is KNOWN: Koenigs linearization with a ratio lemma, Taylor bounds, dominated integration with explicit dominators, and cellwise interval arithmetic. Whether the constants and V₃ are new is UNRESOLVED; no literature search was done. The constants are not sharp; the repository says C₃ ≈ W(a₀−2)/72, against |V₃|. **Status changes:**
- DISC-0274 (Theorem FI) was a THEOREM conditional on the prose proof FI.1–FI.3. On −3 ≤ Re α < 1 it is now an unconditional THEOREM with an explicit rate (5/9)^n from n ≥ 12, so FI.3 is now machine-checked in the sense above. For Re α < −3 it stays conditional on FI's prose proof. FI's kept limits "no explicit n₀ / no remainder rate" and "α = −2/3 not analysed to next order" go from OPEN to THEOREM on [−3, 1).
- DISC-0273 (Theorem FH): the kept limit "α < −1 open" goes from OPEN to THEOREM for n ≥ 12 on real α ∈ [−3, −1]. FK.5(c) gives 3^n(G_{n+1} − G_n) ≥ 201.406. Combined with FH, G_{n+1} > G_n for every n ≥ 12 on [−3, 1). The case n ≤ 11 for α < −1 was left OPEN by FK and is closed by FL (DISC-0277).

No new kept failure; FF.2 stands.

## Date Discovered
2026-11-29. The commit is from 10:21 AM EST; it was indexed at about 12:15 PM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit 845cccce4496 (2026-11-29T15:21:01Z = 2026-11-29 10:21 AM EST). Parent: 6ed602d4a370 (Theorem FJ, DISC-0275).

## Original Evidence
- GASKET.md §Theorem FK (+19 lines) and a Reproduce line.
- scripts/gasket_fractional_corner_h_alpha_remainder_rate.py (new, 597 lines; exits 1 on any failure). It uses python-flint arb for W, the tail, C₃, C₄ and V₃, exact Fractions for EV.1 and FK.1(S), and mpmath for sanity checks and observations.
- CLAIM_STATUS.md: one new row.
- tests/test_flux_identity.py: HAlphaRemainderRateTests (+45 lines, pure Python).

## Discovery
Notation of FB/FI: f = 1/(6P(5+ψ(t/5))), 𝓡 = 1/(3P), D_n = W/2 − G_n, V = ½∫t^{1−α} f 𝓡, V₂ = (2+3α)W(α−1)/120, M = max(1,t)^{log₅2}.
- **FK.1, the Koenigs ratio lemma.** Write H_m = 5^m(log ψ − log ψ_m) and K = u²ψ′/(20ψ). For 5^{−m}u ≤ 1/100, 0 ≤ K − H_m ≤ K·δ_m, where δ_m = w/10 + wκ(m+M)/80. The key input is 1 − w/10 ≤ r₀(w) ≤ 1 on (0, 1/100], which reduces to exact rational polynomial checks from EV.1.
- **FK.2, the pointwise rate of FI.2.** For t ≤ 5^n/100, 5^n Δ ≤ B₁, and |5^n Δ − Q| = O(n² 5^{−n} t² M²), with every constant explicit.
- **FK.3 (Arb), the explicit remainder.** For n ≥ 12 and a₀ ≤ Re α ≤ a₁ on 16 cells of width ¼ in [−3, 1): |(5/3)^n(3^n D_n − V) − V₂| ≤ C₃(5/9)^n.
  - C₃ ≤ 163.972 on [0, ¼], 62671.9 on [−1, −¾] and 5.7583·10¹⁰ on [−3, −11/4].
  - The tail is ≤ 2.7·10⁻²⁵. The certificate uses 22 certified values of W.
  - The n = 12 value bounds every n ≥ 12 by a monotone-structure argument; the script also checks n ≤ 40 numerically.
- **FK.4 (Arb), the third-order term.** |(5/3)^n(3^n D_n − V) − V₂ − (5/9)^n V₃| ≤ C₄·n·3^{−n}, with V₃ = −¼∫t^{2−α} f 𝓡². Equivalently, ½W − ρ^{−n}H_n = V3^{−n} + V₂5^{−n} + V₃9^{−n} + O(n15^{−n}). Certified values: V₃(0) ∈ [−18.031595798799, −18.031595798789], V₃(−2/3) ∈ [−606.89763557512, −606.89763557480] and V₃(−1) ∈ [−4069.4139871490, −4069.4139871470].
- **FK.5, consequences.**
  - (a) sign(3^n D_n − V) = sign(2+3α) from an explicit n on each cell (n = 12 to 16). Near α = −2/3 the sign holds outside a band η_n, with η_20 ≤ 0.00524.
  - (b) At α = −2/3, where V₂ = 0, 3^n D_n < V for every n ≥ 13.
  - (c) G_{n+1} > G_n for every n ≥ 12 and every real α ∈ [−3, −1]. The margins are ≥ 201.406·3^{−n} on [−5/4, −1] and grow to 6.3158·10⁶·3^{−n} on [−3, −11/4].
- **FK.6 (OBSERVED, mpmath).** The third-order coefficient minus V₃ is −0.0771, −0.0013 and −7.9·10⁻⁶ at α = 0 for n = 12, 20, 30. Pointwise, |X_n − X|/bound ≤ 0.968.

## Why It Matters
FK turns FI's conditional asymptotic into a certified, rate-explicit statement on −3 ≤ Re α < 1 and adds the next coefficient V₃. That gives explicit n₀ values for the sign of 3^n D_n − V. It also settles α = −2/3, where V₂ vanishes and V₃ < 0 decides the sign. FK.5(c) removes FH's restriction α ≥ −1 for every n ≥ 12.

## Derivation
I re-derived these steps by hand:
- **FK.5(c) identity.** 3^n(G_{n+1} − G_n) = 3^n D_n − ⅓·3^{n+1} D_{n+1} = ⅔V + e_n − ⅓e_{n+1}, where e_n = 3^n D_n − V. By FK.3, e_n = (3/5)^n V₂ + r_n with |r_n| ≤ C₃3^{−n}. Then e_n − ⅓e_{n+1} = (3/5)^n V₂(1 − ⅕) + (remainder ≤ (1 + 1/9)C₃3^{−n}). This gives the repository's bound ⅔V_lo − ⅘(3/5)^{12}|V₂|_up − (10/9)3^{−12}C₃.
  - On [−5/4, −1], with V ≥ 304.84268, |V₂| ≤ 675.25850 and C₃ ≤ 309165: 203.2285 − 1.1759 − 0.6464 = 201.406. This matches the script.
- **FK.5(a) sign rule.** e_n·(5/3)^n = V₂ + O(C₃(5/9)^n), and W(α−1) > 0 for real α < 1 (EX), so sign(e_n) = sign(2+3α) once |2+3α|W(a₁−1)/120 > C₃(5/9)^n. W is decreasing on (−∞, α*] by EX.2, so W(a₁−1) is the cell minimum.
  - On [−1, −¾]: 0.25·W(−7/4)/120 = 0.25·2906.33/120 = 6.055. Solving (5/9)^n < 6.055/62671.9 gives n > 15.73, so n = 16. This matches.
- **FK.5(b).** n* = 13. C₄[−¾, −½]·13·(3/5)^{13} = 463.5 < 606.9 = |V₃(−2/3)|, whereas n = 12 gives 713.1 > 606.9.
- **Constant comparison.** By FI's IBP, W(b) = 2∫t^{−b} f. With 𝓡 ≤ ⅓, |V₃| ≤ (1/36)∫t^{2−α} f = W(α−2)/72, which explains why the printed C₃ sits within 10% of W(a₀−2)/72.

I read FK.1 and FK.2 in the GASKET text and the script header but did not re-prove them line by line. They are the analytic core; the script's mpmath sanity ratios (0.501, 0.098, 0.112, all < 1) are consistent with them.

## Assumptions
As stated by the repository:
- FB.1's exact split and its Π ≤ κ max(1,u)^γ bound;
- FA.1's c* = 4 − √15;
- EV.1 (0 ≤ a_k ≤ 20^{1−k}, a₃ = 1/1200);
- BJ.6/FA.2's ψ(s) ≤ s e^{s/10};
- EX.2 (W decreasing on (−∞, α*]);
- EU.1/EU.3 (𝓡 ≤ ⅓);
- FB's Arb routines.

It inherits the conditional chain of the earlier gasket theorems. The rigour of python-flint 0.9.0's integrator is assumed (a textbook tool).

## New Results
- An explicit (5/9)^n remainder for FI's second-order term on −3 ≤ Re α < 1, for n ≥ 12.
- The third-order coefficient V₃ = −¼∫t^{2−α} f 𝓡², with certified values at 0, −2/3 and −1.
- Explicit n₀ values for the sign of 3^n D_n − V, and α = −2/3 settled for every n ≥ 13.
- G_{n+1} > G_n for every n ≥ 12 on [−3, −1].

## Prior Art
Two- and three-term asymptotics through Koenigs linearization, explicit dominators and interval arithmetic are standard. I did no literature search on this construction.

## Novelty Analysis
The method is KNOWN. The constants and V₃ are specific to this construction, and their novelty is UNRESOLVED.

## Falsification Attempts
- **Repository script.** I reran it on the box at 845cccce4496 in default mode (FK_FULL unset): EXIT 0, script-reported elapsed 32.2 s, "all FK checks passed".
  - All 16 C₃/C₄ values match GASKET.md: 5.75830e10 on [−3, −11/4], 62671.9 on [−1, −¾], 163.972 on [0, ¼] and so on.
  - The FK.5(a) first n per cell, the η values, V₃(0), V₃(−2/3) and V₃(−1), and the FK.5(c) margin 201.406 on [−5/4, −1] all match.
  - Timing: GASKET says 33 s and the commit message says 39 s. This is a minor wording difference, not a contradiction.
- **CI tests.** HAlphaRemainderRateTests and HAlphaMonotoneNegativeTests passed under pytest: 2 passed in 0.86 s.
- **Independent check** (/workspace/corpus-discovery-fkfl/checks/fkfl_check.py, no repository code). It uses mpmath at 25 digits and its own ψ (third-order Koenigs seed a₂ = 1/20 and a₃ = 1/1200, re-derived by hand from ψ(5x) = ψ(x)(ψ(x)+5)), its own infinite product P, and mp.quad in log t.
  - W(−1) = 71.7956686753, inside FI.4's enclosure.
  - V₃(0) = −18.03159579879, inside the FK.4 interval.
  - V₃(−2/3) = −606.89763557496, inside the FK.4 interval.
- Cross-check against DISC-0274's earlier independent α = −2 values: (5/3)^n(3^n D_n − V) − V₂ ≈ −531.6 at n = 14. The FK.3 bound there is C₃[−2, −7/4](5/9)^{14} ≈ 4.63·10⁷·2.66·10⁻⁴ ≈ 1.2·10⁴. The bound holds and is not sharp, as the repository says.
- **The checks held.** I found no counterexample and no contradiction with the repository text.

## Experimental Validation
Not applicable (pure mathematics). These are functions on a graph, not a flux, not thrust. The repository's Stage 2 remains blocked.

## Mathematical Status
- THEOREM: FK.1–FK.5. The analytic lemmas are written proofs with exact or Arb checks, not formalised in a proof assistant; the constants are Arb-certified.
- OBSERVED: FK.6.
- OPEN:
  - Re α < −3;
  - sharp constants;
  - the term after V₃ (order n15^{−n});
  - n ≤ 11 for α < −1, which FL (DISC-0277) then closes.

## Patent Relevance
None.

## Related Discoveries
- DISC-0274 (Theorem FI): FI.1–FI.3 are now proved with rate on −3 ≤ Re α < 1, the explicit n₀ is given, and α = −2/3 is analysed to the next order. Label: mathematical.
- DISC-0273 (Theorem FH): the kept limit α < −1 is closed for n ≥ 12 on [−3, −1] (FK.5(c)). Label: mathematical.
- DISC-0267 (Theorem FB): the FB.1 split, the Π bound and the Arb W routine are reused. Label: mathematical.
- DISC-0261 (Theorem EV): EV.1 coefficients are used in FK.1(S). Label: mathematical.
- DISC-0263 (Theorem EX): EX.2 monotonicity of W gives the cell minima. Label: mathematical.
- DISC-0277 (Theorem FL): closes FK's kept limit n ≤ 11 for α < −1. Label: mathematical.

## Open Questions
- Re α < −3, which needs a tail other than t^{−a} ≤ t³.
- Sharper C₃: keep 𝓡² instead of using 𝓡 ≤ ⅓.
- The next term after V₃.

## Next Experiments
- Extract the n15^{−n} coefficient from high-precision residuals.
- Extend the cells below −3.

## Reproduction Instructions
- Repository: python3 scripts/gasket_fractional_corner_h_alpha_remainder_rate.py at informational-flux-identity 845cccce4496 takes about 32 s by default; FK_FULL=1 adds the n = 30, 40 observations.
- Independent check: python3 fkfl_check.py fk (mpmath, a few minutes).

## Evidence Log
- 2026-11-29 ~12:15 PM EST: I read the commit (GASKET.md, CLAIM_STATUS.md, script, test) and re-derived the FK.5(a)–(c) arithmetic and the V₃ ≤ W(α−2)/72 comparison. The repository script reran with EXIT 0 (32.2 s); the CI test passed; the independent mpmath check held.

## Change History
- 2026-11-29 ~12:15 PM EST: created.
- 2026-11-29 ~12:15 PM EST: status note. The kept limit 'n <= 11 for alpha < -1 OPEN' is settled by Theorem FL (informational-flux-identity 1f073317d67f; DISC-0277): G_(n+1) > G_n for n = 4..11 on [-3,-1]; n = 3 and n = 2 are certified kept failures (crossings beta_3 in (-2.0752,-2.0750), beta_2 in (-1.1503,-1.1501)); n = 1 degenerate (H_1 = +oo for alpha <= -1). The text above is kept as first written.
