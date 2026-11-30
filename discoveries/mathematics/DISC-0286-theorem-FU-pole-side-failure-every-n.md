# Discovery: Theorem FU, monotonicity in n fails for EVERY n next to the pole −2^{n−1} of G_n; Δ₄ and Δ₅ closed on their whole windows; β₇ exists

## Discovery ID
DISC-0286

## Status
THEOREM (mathematical sense only) for FU.1–FU.3.
- FU.1 is a hand proof valid for every n ≥ 1. The repo cross-checks its coefficient inequalities in exact rationals for n = 1..7, with a negative control. I checked the proof step by step and found no gap (Falsification Attempts, item 1).
- FU.2 follows from FU.1 plus cited results: FF/FH (Δ_n > 0 on [−1, 1), n ≥ 2), FL.2 (n = 4..11) and FK.5(c) (n ≥ 12) (Δ_n > 0 on [−3, −1]), and FT for the n = 7 statement. Those are cited, not re-run.
- FU.3 is a certified Arb cell enclosure (256 bit) for n = 4, 5. The repo ran it. I re-ran all of n = 4 and 14 of the 35 initial n = 5 cells (item 3).
- Every float value below is OBSERVED.

The method is KNOWN: explicit tail bounds near a pole, plus interval arithmetic with monotone and Taylor/Lagrange cells. Novelty is UNRESOLVED. These are functions on a graph, not a flux and not thrust (the repo says the same).

**Status change:**
- DISC-0285 (FT): "any β₇ < −15/2 OPEN (not claimed to exist)" becomes THEOREM: Δ₇ has a sign change (a zero of odd order) in (−64 + ε₇, −15/2), and every zero of Δ₇ on (−64, 1) lies there. So n = 7 is also a kept failure of monotonicity, just further left. Uniqueness and location stay OPEN. The archive's earlier OBSERVED bracket, (−10.19073486, −10.19067383) in DISC-0285, lies inside the proved interval, so the two agree.
- DISC-0284 (FS): the kept limit "(−2^{n−1}, −15/2)" is closed for n = 4, 5 (Δ₄ < 0 on (−8, −15/2], Δ₅ < 0 on (−16, −15/2]). For n = 6 only the strip (−32, −32 + ε₆] is new (Δ₆ < 0 there). Δ₆ on [−32 + ε₆, −15/2] stays OPEN.
- DISC-0282 (FQ) and DISC-0283 (FR): their OPEN intervals (−8, −15/2) and (−16, −15/2) are now closed. β₄ and β₅ are the ONLY sign changes of Δ₄ and Δ₅ on their whole windows (−8, 1) and (−16, 1). No dated notes were added to those two files in this slice; this ledger entry records the change.
- DISC-0285's kept limit "n ≥ 8 below −3": FU.2 now proves that Δ_n has a sign change in (−2^{n−1} + ε_n, −3) for every n ≥ 4, but not where it is.

**What is notable, stated precisely.**
- For every n ≥ 1, G_{n+1} < G_n just to the right of the pole −2^{n−1} of G_n. The reason: G_n blows up at its pole like ~1/ε, while G_{n+1}, whose window reaches −2^n, stays bounded there.
- FU.1 makes this explicit with a uniform width ε_n ≥ 1/(60 + 3n).
- So no starting index n₀ gives G_{n+1} ≥ G_n for all n ≥ n₀ on all of α < 1. This is the qualitative content.
- The certified part (FU.3) only closes n = 4, 5.

## Date Discovered
2026-11-29. The commit is from 11:40 PM EST; it was filed at about 12:45 AM EST on 2026-11-30.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit fa9497530fb7c2231ea9fc537ac07f9a06aecd9a (2026-11-30T04:40:47Z = 2026-11-29 11:40 PM EST). Parent: 9adacd70c109 (Theorem FT, DISC-0285).

## Original Evidence
- GASKET.md §Theorem FU (new section, +14 lines, including a Reproduce line).
- scripts/gasket_fractional_pole_side_failure.py (new, 268 lines; exits 1 on failure). It contains:
  - `exact_checks(n)`: FU.1 (L), (U1), (U2), (U3) as coefficientwise polynomial inequalities on FL's exact N/D, for n = 1..NCHECK = 7.
  - A negative control: λ₄ = 3⁴5³², above the true asymptote 3⁴5³²/2, must be rejected.
  - `constant_checks()`: rational upper bounds for ln 5, ln 2, ln 25; Q ≤ 33/20; 1/r_n decreasing with 1/r₁ < 57; ε_n ≥ 1/(60 + 3n) for n ≤ 40.
  - FU.3 cells: MONO (monotone-in-exponent split; G_{n+1} upper bound, G_n lower bound on [1, 5⁶⁰], FS.1 tail) and FS's Taylor/Lagrange cells. Taylor cells are used only where α + K ≥ nK/60 + 1. Adaptive bisection goes to MAXD = 7, and gap-free coverage is checked in exact rationals.
- CLAIM_STATUS.md: one new row.
- tests/test_flux_identity.py: +32 lines (`PoleSideFailureTests.test_theorem_fu_pole_side_failure_every_n`). It checks:
  - exact checks for n ≤ 4, the constants, and ε_n ≥ 1/(60 + 3n) for n ≤ 40;
  - float spot checks of (L)/(U) for n = 4, 5, 6;
  - float Simpson signs of Δ₄ and Δ₅ near the pole.

## Discovery
Setting (FL's product form, as in DISC-0284/0285): Z₀ = 5^{−n}t, Z_{k+1} = Z_k(Z_k + 5), P = ∏_{k<n} (5/3)(Z_k+3)/(Z_k+5), 1/R = 3P + (t/2)·3^{−n}·(1 + (3/5)^n P), f_n = 1/(2·(1/R)·(5 + Z_{n−1})), G_n(α) = ∫₀^∞ t^{−α} f_n dt. By FS.2, G_n is finite exactly on (−K, 1), with K = 2^{n−1}. Δ_n = G_{n+1} − G_n.

- **FU.1 (THEOREM, every n ≥ 1; hand proof).** Let T_n = 5^{n+1}2^n.
  - (L) For t ≥ T_n: f_n(t) ≥ λ_n t^{−(K+1)}, with λ_n = (100/429)·3^n 5^{nK}.
  - (U) For all t > 0: f_{n+1}(t) ≤ (3^{n+1}/t)·min(1/5, w^{−K}, (5/w)^{2K}), with w = t/5^n. Hence for 0 ≤ a ≤ K: G_{n+1}(−a) ≤ U_n = 1/30 + 3^{n+1}5^{nK}(ln 25 + 6/(5K)).
  - (D) At α = −K + ε: G_n(α) ≥ λ_n T_n^{−ε}/ε. So Δ_n(α) < 0 for 0 < ε ≤ ε_n = r_n/(1 + r_n L_n), where r_n = λ_n/U_n and L_n ≥ ln T_n.
  - Rational bounds give ε_n ≥ 1/(60 + 3n) for every n. Examples: ε₄ = 0.0184522, ε₅ = 0.0180082, ε₆ = 0.0174368, ε₇ = 0.0168318.
- **FU.2 (THEOREM; KEPT FAILURE of monotonicity in n for every n).**
  - For n ≥ 4: Δ_n < 0 on (−K, −K + ε_n] and Δ_n > 0 on [−3, 1). So Δ_n has a sign change in (−K + ε_n, −3), and every zero of Δ_n on (−K, 1) lies in that interval.
  - For n = 2, 3: the same with −1 in place of −3.
  - For n = 7, with FT: a sign change in (−64 + ε₇, −15/2).
- **FU.3 (THEOREM; Arb, 256 bit; n = 4, 5).** Δ_n < 0 on all of [−K + ε_n, −15/2].
  - n = 4: 5 MONO cells, largest upper bound ≤ −1.146·10²².
  - n = 5: 60 cells (16 MONO, 44 Taylor), largest upper bound ≤ −1.11·10²⁰.
  - With FU.1 and FQ/FR: β₄ and β₅ are the only sign changes of Δ₄ and Δ₅ on (−8, 1) and (−16, 1).

## Why It Matters
- The n-monotonicity program (FF, FH, FL, FK, FO–FT) had located crossings β_n one n at a time. FU shows that a failure next to the pole is structural: it happens for every n.
- The kept-failure list therefore cannot end. The interesting questions are now how many crossings there are and where β_n sits as n grows.
- FU also confirms that the pole strip is the only place where the n = 4, 5 picture could have been incomplete, and it closes that strip for those two n.

## Derivation
FU.1 steps, as checked:
- (L1) t ≥ 5^n s with s = 5·2^n gives Z₀ ≥ s and Z_k ≥ s^{2^k}. Then:
  - P ≤ (5/3)^n, since (Z+3)/(Z+5) < 1;
  - (3/5)^n P ≤ 1;
  - 3(5/3)^n ≤ (3/s)·t·3^{−n}, which is equivalent to t ≥ 5^n s.
  - So 1/R ≤ t·3^{−n}(1 + 3/s) ≤ (13/10)·t·3^{−n}, using s ≥ 10.
- (L2) 5 + Z_{n−1} = Z₀^K·Q, with Q = ∏_{k≤n−2}(1 + 5/Z_k)^{2^{n−2−k}}·(1 + 5/Z_{n−1}).
  - The k = 0 term of log Q is 2^{n−2}·5/s = 1/4 exactly. The k ≥ 1 terms sum to 1/(8s) + 1/(16s³) + … ≤ 1/(4s). The last factor contributes ≤ 5/s^K ≤ 5/s² for n ≥ 2.
  - So log Q ≤ 0.275 for n ≥ 2 and Q ≤ e^{0.275} ≈ 1.317 ≤ 33/20. For n = 1, Q = 1 + 5/Z₀ ≤ 3/2.
  - Then f_n ≥ 3^n 5^{nK}/(2·1.3·1.65·t^{K+1}), and 2·1.3·1.65 = 4.29 gives 100/429.
- (U) P ≥ 1 because (5/3)(Z+3)/(Z+5) ≥ 1 for Z ≥ 0. So 1/R ≥ 3 + t/(2·3^{n+1}), f_{n+1} ≤ 1/30, and f_{n+1} ≤ 3^{n+1}/(t(5 + Z′_n)).
  - Z′_n ≥ (Z′₀)^{2K} = (w/5)^{2K}.
  - Z′₁ ≥ 5Z′₀ = w, so Z′_n ≥ w^K.
  - Integrating t^K f_{n+1} over [1, 5^n], [5^n, 5^{n+2}] and [5^{n+2}, ∞) gives 5^{nK}·(1/(5K) + ln 25 + 1/K), which equals 5^{nK}(ln 25 + 6/(5K)). Adding ∫₀¹ ≤ 1/30 gives U_n.
- (D) We need εT^ε < r. Since εL < 1 and e^x < 1/(1 − x), ε ≤ r/(1 + rL) gives εe^{εL} < ε/(1 − εL) ≤ r. Replacing 1/r_n by the larger rational bound inv_r(n) only shrinks ε_n, so the bound stays valid.
  - inv_r(1) = 4.29·(3·(3.22 + 1.2) + 1/90) = 56.93 < 57, and inv_r decreases in n.
  - L_n ≤ 1.6095(n + 1) + 0.6932n.
  - So 1/ε_n ≤ 60.91 + 2.3027(n − 1) ≤ 60 + 3n.
- Nothing in the "every n" claim uses a computation that was done only for n ≤ 7. The exact checks are cross-checks.

FU.2: (−K, −K + ε_n] (FU.1) together with [−3, −1] (FL.2, FK.5(c)) and [−1, 1) (FF, FH) cover all n ≥ 4 with no gap in n: FL.2 covers n = 4..11 and FK.5(c) covers n ≥ 12.

FU.3 tiling:
- The initial cells are [−K + ε, −K + 2ε], [−K + 2ε, −K + 4ε], …, up to −K + 1/2. Then come cells of width 1/4, and a last cell that ends exactly at −15/2.
- n = 4 has 5 initial cells; the last is [−7.7048, −7.5], and there are no width-1/4 cells.
- n = 5 has 35 initial cells; the last is [−8.25, −7.5], of width 3/4.
- The endpoints are exact rationals and consecutive cells share them, so there is no gap.

## Assumptions
- FL's product form of f_n, and its equality with FL's exact rational form N_n/D_n.
- FS.1 and FS.2 (DISC-0284).
- FF/FH (DISC-0271, DISC-0273), FL.2 (DISC-0277), FK.5(c) (DISC-0276), FT (DISC-0285), FQ (DISC-0282) and FR (DISC-0283). All are cited, not re-run here.
- Software: Arb's rigorous integrator (python-flint, as on this box).

## New Results
- THEOREM (repo): FU.1–FU.3 as above.
- OBSERVED (this archive, independent mpmath, 40 digits): Δ₆ < 0 at 26 points on [−32 + ε₆, −15/2], including Δ₆(−7.5) ≈ −1.7811·10¹⁸. This is consistent with β₆ being the only sign change, but it is not certified.
- OBSERVED: Δ₇ has exactly one sign change on a 30-point grid (step 2) over [−64 + ε₇, −15/2], in (−11.98, −9.98). This agrees with the earlier bracket near −10.1907.
- OBSERVED: Δ₈ has exactly one sign change on a 17-point grid (step 8) over [−128 + ε₈, −15/2], in (−15.98, −7.98).
  - Δ₈(−15.98) ≈ −2.09·10⁵², Δ₈(−7.98) ≈ +1.81·10²⁰, Δ₈(−7.5) ≈ +3.21·10¹⁸.
  - So β₈ is observed below −15/2, continuing the leftward drift (β₄ ≈ −3.38, β₅ ≈ −5.10, β₆ ≈ −7.32, β₇ ≈ −10.19).
  - Coarse grid; not certified.

## Prior Art
Pole-dominance arguments of this kind are standard: a Mellin-type integral blows up like 1/ε at the edge of its strip of convergence, while its competitor stays bounded there. The cell certification is standard interval analysis. Novelty is UNRESOLVED; no literature search was done.

## Novelty Analysis
The method is KNOWN, and the constants belong to this corpus. Novelty is UNRESOLVED.

## Falsification Attempts
1. **FU.1 hand proof, attacked line by line** (see Derivation).
   - Every inequality points the right way.
   - The constant is exact: 100/429 = 1/(2·(13/10)·(33/20)).
   - The ε_n bound holds for every n, using only that inv_r decreases and L_n is linear in n.
   - The signs in (D) are right: G_{n+1} is bounded above, G_n bounded below, and ε < K holds because ε_n < 1 ≤ K.
   - No gap found.
2. **FU.1 bounds, numerically** (own mpmath code, 50 digits, no repo code), n = 1..8:
   - (L): min over the grid t ∈ [T_n, 10^{300}T_n] of f_n t^{K+1}/λ_n is 1.198 (n = 1), 1.551, 1.611, 1.640, 1.655, 1.663, 1.667, 1.669 (n = 8). All are ≥ 1. The asymptote is 429/200 = 2.145, as predicted.
   - (U): max over w ∈ [10^{−6}, 10^{300}] of f_{n+1}/bound is 0.5 for every n. The bound is about 2× loose at large t, which is expected because 1/R ~ t·3^{−(n+1)}, not t/(2·3^{n+1}).
   - Chained bound: G_{n+1}(−K)/U_n = 0.137, 0.0761, 0.0228, 2.48·10⁻³, 3.90·10⁻⁵, 1.33·10⁻⁸ for n = 1..6.
   - G_n(−K + ε_n) ≥ λ_n T_n^{−ε_n}/ε_n held for n = 1..6, with a ratio of about 2.15–2.18.
   - My ε_n with true logs: 0.016449 (n = 1), 0.018458 (4), 0.016836 (7), 0.007400 (40). Each is ≥ the repo's rational ε_n and ≥ 1/(60 + 3n).
   - Repo `exact_checks(n)` reproduced all-True for n = 1..7 (4.3 s), and `constant_checks()` returned True.
   - Extra negative control of my own: an (L) coefficient of 0.51·3^n5^{nK} is rejected for n = 2, 3, as it should be, since the true asymptote is 0.5.
   - A U2 control (coefficient divided by 3) was NOT rejected. This is not a defect: the numerical sup of f_{n+1}t^{K+1}/(3^{n+1}5^{nK}) is only 0.171 (n = 1) down to 6.7·10⁻²⁸ (n = 8), so (U2) is very loose. Only (U1) and (U3) are tight, with sup ratio 0.5.
3. **FU.3 certificate: partial re-run** (repo's own `job()`, imported at fa94975).
   - n = 4: all 5 initial cells re-run, each certified at depth 0 (MONO). Upper bounds:
     - −1.6914·10²⁵ for [−7.98155, −7.96310];
     - −6.0855·10²⁴;
     - −1.4591·10²⁴;
     - −1.6498·10²³;
     - −1.14603·10²² for [−7.70476, −7.5].
     - The last reproduces the repo's "≤ −1.146·10²²". So the full n = 4 certificate is reproduced, about 6 s per cell.
   - n = 5: initial cells 0–12 (the 13 MONO-only cells, from −16 + ε₅ to −13.5) were all certified at depth 0, with bounds from −1.7066·10⁵⁹ to −1.7162·10⁴⁵.
   - n = 5: the last cell [−8.25, −7.5] (Taylor) was certified as 8 Taylor sub-cells at depth 3. The last of them, [−7.59375, −7.5], has bound −1.1115·10²⁰, which reproduces the repo's "≤ −1.11·10²⁰". Wall time 513 s.
   - The other 21 n = 5 initial cells (on [−13.5, −8.25]) were not re-run. That 13 + 8 + 39 = 60 cells with 16 MONO is consistent with the tally, but I did not verify it.
   - Every certified upper bound is above my mpmath values: Δ₄(−7.5) = −1.4607·10²², Δ₅(−7.5) = −1.3542·10²⁰, Δ₅(−15.5) = −5.094·10⁵⁵ against the cell bound −5.056·10⁵⁵.
4. **Independent sign sampling** (40 digits).
   - Integration is in u = ln t over [−300, 100] with unit breakpoints. Beyond e^{100} an analytic leading-order tail is used for both G_n and G_{n+1}.
   - Near the pole, n = 4..8, at ε ∈ {10⁻⁶, 10⁻³, ε_n/2, ε_n, 2ε_n, 0.1, 0.25, 0.5, 1, 2}: all 50 values are < 0. Examples:
     - Δ₄(−8 + 10⁻⁶) = −9.43·10²⁹, Δ₄(−8 + ε₄) = −4.24·10²⁵;
     - Δ₇(−64 + ε₇) = −6.72·10³¹⁷;
     - Δ₈(−128 + ε₈) = −8.23·10⁷²⁰.
   - FU.3 windows: Δ₄ at 11 points on [−8 + ε₄, −7.5] and Δ₅ at 35 points on [−16 + ε₅, −7.5] are all < 0, with no sign change. Maxima: −1.4607·10²² and −1.3542·10²⁰, both at −7.5.
5. **Doc vs code.**
   - Slip: the script docstring says FU.3 runs for "n in FU_NS, default 4, 5, 6", and FU_NS defaults to "4,5,6". GASKET, CLAIM_STATUS and the commit claim only n = 4, 5 and keep Δ₆ closure OPEN. The Reproduce line sets FU_NS=4,5. Running the script plainly would also attempt n = 6 (99 initial cells), and that outcome is not recorded. No claimed result depends on it.
   - Wording oddity: GASKET says "23.4 min CPU, single process", but the script's Pool defaults to 6 workers unless a worker count is passed, and the Reproduce line passes none.
   - The cell counts (5; 60 = 16 MONO + 44 Taylor), the bounds (−1.146·10²², −1.11·10²⁰), ε₄ = 0.0184522, ε₇ = 0.0168318, and ln 25 < 161/50 agree across the commit message, GASKET, CLAIM_STATUS and the code.
6. **pytest** `-k PoleSide`: 1 passed (0.46 s).
7. **Consistency with earlier results.** FU.2 is consistent with:
   - FG (DISC-0272; β_c ≈ −0.5678 for n = 1);
   - FL (β₂ ∈ (−1.1503, −1.1501) ⊂ (−2 + ε₂, −1); β₃ ∈ (−2.0752, −2.0750) ⊂ (−4 + ε₃, −1));
   - FQ/FR/FS (β₄, β₅, β₆ ∈ [−15/2, −3]);
   - FT plus the archive's OBSERVED β₇ ≈ −10.1907 ∈ (−64 + ε₇, −15/2).

No contradiction found.

## Experimental Validation
Not applicable (pure mathematics).

## Mathematical Status
- THEOREM: FU.1–FU.3.
- OPEN: Δ₆ on [−32 + ε₆, −15/2]; the number of zeros of Δ_n, n ≥ 7, below −15/2 (FU.2 gives an odd count); the location and asymptotics of β_n; complex α.
- OBSERVED (this archive): one sign change each for Δ₇ (near −10.19) and Δ₈ (in (−15.98, −7.98)); Δ₆ < 0 on its sampled pole-side window.

## Patent Relevance
None.

## Related Discoveries
- DISC-0285 (FT) → DISC-0286. Label: mathematical. FT's "β₇ < −15/2 OPEN" is resolved: a sign change exists in (−64 + ε₇, −15/2), consistent with the archive's observed bracket (−10.19073486, −10.19067383).
- DISC-0284 (FS) → DISC-0286. Label: mathematical. FS.1 tails and FS.2 window are used in FU.1–FU.3, and FS's Taylor cells in FU.3. FS's kept limit (−2^{n−1}, −15/2) is closed for n = 4, 5; for n = 6 only the pole strip is closed.
- DISC-0283 (FR) → DISC-0286. Label: mathematical. FR's float evaluator is used in the CI test, and FR's [−15/2, −3] picture closes Δ₅ on (−16, 1).
- DISC-0279 (FN) → DISC-0286. Label: mathematical. The finiteness-window / tail-bound line (FN → FS.1) gives the pole at −2^{n−1}.
- DISC-0271 (FF) → DISC-0286. Label: mathematical. FF (with FH) gives Δ_n > 0 on [−1, 1), the right end of the FU.2 sign-change argument.

## Open Questions
- Is β_n unique on (−2^{n−1}, 1) for n ≥ 6?
- Where does β_n go as n → ∞? The observed values are −3.38, −5.10, −7.32, −10.19, and somewhere in (−16, −8) for n = 8.
- Closure of Δ₆ on [−32 + ε₆, −15/2].
- Complex α.

## Next Experiments
- Run the FU.3 pipeline for n = 6 (FU_NS=6) to close Δ₆.
- Certify the observed β₇ near −10.19 with the FS/FT Taylor cells on [−12, −15/2].

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout fa9497530fb7c2231ea9fc537ac07f9a06aecd9a
FU_NS=4,5 python3 scripts/gasket_fractional_pole_side_failure.py   # ~45 min wall on a loaded box (repo), expect "FU certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k PoleSide
```

## Evidence Log
- 2026-11-30 ~12:00–12:45 AM EST:
  - Read the diff; hand proof of FU.1 checked.
  - Repo exact/constant checks re-run; pytest 1 passed.
  - Independent mpmath bounds test (n = 1..8), near-pole and window sign sampling (n = 4..8), and an OBSERVED scan for n = 6, 7, 8.
  - Partial certificate re-run: n = 4 complete; n = 5 initial cells 0–12 and 34.
  - Scratch: /workspace/corpus-discovery-fu/.

## Change History
- 2026-11-30 ~12:45 AM EST: created.
- 2026-11-30 ~7:10 AM EST: status note. The open item "Closure of Δ₆ on [−32 + ε₆, −15/2]" (Open Questions, Mathematical Status, Next Experiments) is closed by Theorem FV (informational-flux-identity ae140b715461; DISC-0287): FU.3's unchanged code at n = 6 (FU_NS=6) certifies Δ₆ < 0 on [−32 + ε₆, −15/2] with 163 Arb cells (largest upper bound −5.2635·10¹⁷), so with FU.1, FS.3/FS.4, FL.2 and FF, β₆ ∈ (−59/8, −29/4) is the only zero of Δ₆ on (−32, 1) (THEOREM). The doc slip in Falsification Attempts item 5 (FU_NS default '4,5,6' while n = 6 was unclaimed) is thereby RESOLVED; the 'single process' wording in FU's own GASKET section is unchanged (FV's text says 6 workers, matching the code). The OBSERVED 26-point Δ₆ scan above is consistent with FV. The text above is kept as first written.
