# Discovery: Theorem FV, Δ₆ = G₇ − G₆ closed on its whole window; β₆ is the ONLY zero of Δ₆ on (−32, 1)

## Discovery ID
DISC-0287

## Status
THEOREM (mathematical sense only) for FV.1–FV.2.
- FV.1 is a certified Arb cell enclosure (256 bit) produced by FU.3's unchanged code at n = 6 (`FU_NS=6`). The repo ran it once, locally (28238.8 s wall). The certificate is local only; CI does not re-run it. I re-ran 5 of the 163 cells, including the tightest one, and all 5 reproduced (Falsification Attempts, item 2).
- FV.2 is a short logical chain from FV.1 plus cited results: FU.1, FS.3/FS.4, FL.2 and FF. I checked the chain against GASKET.md (item 1). The cited results were not re-run here.
- Every float value below is OBSERVED.

The method is KNOWN: interval arithmetic with monotone and Taylor/Lagrange cells, plus exact gap-free rational coverage. Novelty is UNRESOLVED. These are functions on a graph, not a flux and not thrust (the repo says the same).

**Status change:**
- DISC-0286 (FU): the open item "closure of Δ₆ on [−32 + ε₆, −15/2]" becomes THEOREM. Δ₆ < 0 there, so β₆ ∈ (−59/8, −29/4) is the unique zero of Δ₆ on (−32, 1). A dated note was added to DISC-0286; its text is otherwise unchanged.
- DISC-0284 (FS): the kept limit "(−32, −15/2) for Δ₆" is now fully closed. FU closed the pole strip and FV closes the rest. No dated note was added to DISC-0284; this entry and the ledger row record the change.
- DISC-0286's doc slip "the FU_NS default '4,5,6' includes the then-unclaimed n = 6" is RESOLVED. FV now claims n = 6, using exactly that code path.

**What is notable, stated precisely.** For n = 4, 5 and 6, the failure of monotonicity in n is now exactly one sign change of Δ_n on its whole window (−2^{n−1}, 1), at β₄, β₅ and β₆. For n ≥ 7 the zero count below −15/2 is still OPEN.

## Date Discovered
2026-11-30. The commit is from 6:54 AM EST; it was filed at about 7:10 AM EST.

## Source Repositories
beyond-repair/informational-flux-identity, branch main, commit ae140b7154613f2f163d89f58f2d6292eb5b41c4 (2026-11-30T11:54:14Z = 6:54 AM EST). Parent: fa9497530fb7 (Theorem FU, DISC-0286).

## Original Evidence
- The commit changes docs only, in 2 files (+11 lines):
  - GASKET.md: new §Theorem FV (+10 lines, including a Reproduce line: "FU_NS=6 python3 scripts/gasket_fractional_pole_side_failure.py # Theorem FV, 7.8 h wall on a loaded box (6 workers)").
  - CLAIM_STATUS.md: +1 row.
- No code or test changed. FV uses scripts/gasket_fractional_pole_side_failure.py exactly as committed at fa94975 (FU), with FU_NS=6.
- The per-cell output (163 cell lines, "covered True", "FU certified", EXIT 0) is NOT committed to the repo. A run log for it, run6.log, sits on the shared research box at /workspace/flux-fv-notes/run6.log, timestamped 2026-11-30 6:54 AM EST. I used that log for the tiling check (item 1), so the cell list's provenance is that box file, not the repo.

## Discovery
Setting (as in DISC-0284–0286): f_n is FL's product form; G_n(α) = ∫₀^∞ t^{−α} f_n dt is finite exactly on (−2^{n−1}, 1) (FS.2); Δ_n = G_{n+1} − G_n. For n = 6, K = 32 and ε₆ = 1/57.3499… ≈ 0.0174368 (the rational from FU's `eps(6)`).

- **FV.1 (THEOREM; Arb, 256 bit).** Δ₆ < 0 on all of [−32 + ε₆, −15/2].
  - 163 cells: 41 MONO and 122 Taylor, at bisection depth ≤ 3.
  - Upper bounds run from ≤ −9.44·10¹³⁷ (next to the pole) to ≤ −5.2635·10¹⁷ (last cell [−243/32, −15/2]).
- **FV.2 (THEOREM).** Δ₆ < 0 on (−32, β₆) and Δ₆ > 0 on (β₆, 1). Here β₆ ∈ (−59/8, −29/4) is FS.4's simple zero, so it is the only zero of Δ₆ on (−32, 1).

## Why It Matters
- Δ₆ is the first case where FU.3's pipeline had been left open; it is now closed.
- The "exactly one crossing" picture now holds on full windows for n = 4, 5, 6. This is the base for asking whether β_n is unique for every n ≥ 7.

## Derivation
FV.2 coverage of (−32, 1), checked against GASKET.md at ae140b7:
- (−32, −32 + ε₆]: FU.1, Δ₆ < 0. The hand proof is valid for every n; it was checked in DISC-0286.
- [−32 + ε₆, −15/2]: FV.1, Δ₆ < 0. The left endpoint equals FU.1's right endpoint exactly: `partition(6)[0][0] == -32 + eps(6)` is True in exact rationals.
- [−15/2, −59/8]: FS.3, Δ₆ < 0 (2 cells, ≤ −6.48·10¹⁶).
- [−59/8, −29/4]: FS.3, Δ₆′ > 0 (4 cells, ≥ 1.08·10¹⁷). With the signs at the two ends, this gives exactly one simple zero β₆ (FS.4).
- [−29/4, −3]: FS.3, Δ₆ > 0 (68 cells, ≥ 3.63·10⁴).
- [−3, −1]: FL.2, which covers n ∈ {4, …, 11}, so it includes n = 6 (3⁶Δ₆ ≥ 194.608).
- [−1, 1): FF, which covers 2 ≤ n ≤ 10, so it includes n = 6.

All endpoints are shared exactly and every sign is strict, so there is no gap in the chain and there are no other zeros.

## Assumptions
- Everything FU assumes: FL's product form, FS.1 tails, FS.2 window and derivatives under the integral.
- FU.1 (DISC-0286), FS.3/FS.4 (DISC-0284), FL.2 (DISC-0277), FF (DISC-0271). All are cited, not re-run here (except FU.1, whose proof was checked in DISC-0286).
- Software: Arb's rigorous integrator (python-flint, as on this box).

## New Results
- THEOREM (repo): FV.1–FV.2 as above.
- OBSERVED (this archive, independent mpmath at 40 digits; see item 3):
  - Δ₆(−7.5) ≈ −1.7811·10¹⁸;
  - Δ₆(−59/8) ≈ −1.7792·10¹⁷;
  - Δ₆(−29/4) ≈ +9.2280·10¹⁶.

## Prior Art
Interval-arithmetic cell certification of the sign of a parameter integral is standard. Novelty is UNRESOLVED; no literature search was done.

## Novelty Analysis
The method is KNOWN, and the constants belong to this corpus. Novelty is UNRESOLVED.

## Falsification Attempts
1. **Diff read and tiling check.**
   - I read the diff of ae140b7 (docs only) and the unchanged FU script at that commit.
   - `partition(6)` gives 99 initial cells, from exactly −32 + eps(6) to exactly −15/2.
   - I parsed the 163 cell lines in run6.log (endpoints printed to 8 decimals). Each one matched, within 6·10⁻⁹, a unique exact dyadic sub-cell at its stated depth of one of the 99 initial cells.
   - The repo's own `covered()` on the reconstructed exact cells returned True: gap-free coverage of [−32 + ε₆, −15/2].
   - Tallies:
     - 41 MONO, all at depth 0;
     - 122 Taylor: 114 at depth 1 (57 initial cells split once) and 8 at depth 3 (the last initial cell, [−8.25, −7.5]);
     - 41 + 57 + 1 = 99 initial cells, which is consistent.
   - Every Taylor cell satisfies the script's `taylor_ok` guard (α + 32 ≥ 6·32/60 + 1, i.e. x0 ≥ −27.8).
   - Every upper bound is < 0. The maximum, −5.264·10¹⁷, is on [−243/32, −15/2].
   - The counts, bounds, ε₆ = 0.0174368, the 28238.8 s wall time and "6 workers" agree across the commit message, GASKET, CLAIM_STATUS and the log.
2. **Partial certificate re-run** (repo's own `mono`/`taylor` at ae140b7, called directly on the exact sub-cells; box load about 16–20 on 8 cores). Each cell was certified < 0:

   | Cell | Method | My upper bound | Log | Wall |
   |---|---|---|---|---|
   | [−243/32, −15/2], tightest | Taylor | −5.2635468530466784·10¹⁷ | −5.2635·10¹⁷ (identical) | 41 s |
   | First pole cell [−32 + ε₆, −32 + 2ε₆] | MONO | −9.4378524·10¹³⁷ | −9.438·10¹³⁷ | 55 s |
   | [−91/4, −45/2], last MONO cell | MONO | −1.0730·10⁸⁴ | −1.073·10⁸⁴ | 34 s |
   | [−123/16, −243/32] | Taylor | −3.0013·10¹⁸ | −3.001·10¹⁸ | 56 s |
   | [−35/2, −139/8], mid-window | Taylor | −2.3262·10⁶⁰ | −2.326·10⁶⁰ | 116 s |

   The other 158 cells were not re-run. The bisection decisions were not re-run either: I evaluated the logged sub-cells directly and did not reproduce the failure of their parent cells.
3. **Independent sign sampling** (my own mpmath code at 40 digits, no repo code in the evaluation).
   - My f_n was cross-checked against the repo's exact rational f_n for n = 6, 7 at t = 1/3, 7 and 12345 (agreement to about 15 digits).
   - Integration is in u = ln t over [−300, 100] with unit breakpoints, plus an analytic leading-order tail.
   - All 40 equispaced points on [−32 + ε₆, −15/2] give Δ₆ < 0. Values run from −2.5817·10¹³⁸ at −32 + ε₆ to −1.7811·10¹⁸ at −7.5. There is no sign change, and |Δ₆| decreases monotonically toward −7.5.
   - Each mpmath value lies below the certified upper bound of its cell:
     - −1.7811·10¹⁸ ≤ −5.26·10¹⁷;
     - Δ₆(−7.59375) = −6.0497·10¹⁸ ≤ −3.00·10¹⁸;
     - Δ₆(−22.566) = −2.15·10⁸⁵ ≤ −1.07·10⁸⁴.
   - The sign change in (−59/8, −29/4) is confirmed: Δ₆(−7.375) = −1.7792·10¹⁷ < 0 < Δ₆(−7.25) = +9.2280·10¹⁶. This is consistent with FS.5's β₆ ≈ −7.32468.
4. **pytest**:
   - `-k "theorem_fu_pole or theorem_fs or theorem_ft"`: 3 passed (1.6 s).
   - The full `tests/` suite did NOT finish within my 400 s timeout on the loaded box; no failures were printed before the timeout. Not counted as a pass.
5. **Doc vs code.**
   - DISC-0286 slip (FU_NS default includes the then-unclaimed n = 6): resolved. The n = 6 run is now recorded and claimed.
   - DISC-0286 wording oddity (FU's GASKET says "single process" while the script defaults to Pool(6)): FV's own text says "6 worker processes", which matches the code. FU's original "single process" sentence is unchanged in GASKET; it is still a minor wording oddity, not a math issue.
   - The script docstring heading "FU.3 (THEOREM, … n in FU_NS, default 4, 5, 6)" is now accurate.

No contradiction found.

## Experimental Validation
Not applicable (pure mathematics).

## Mathematical Status
- THEOREM: FV.1–FV.2. β₆ is the unique zero of Δ₆ on (−32, 1).
- OPEN:
  - the number of zeros of Δ_n, n ≥ 7, below −15/2 (FU.2 gives an odd count);
  - the location and asymptotics of β_n;
  - complex α.
- OBSERVED: the mpmath values above.

## Patent Relevance
None.

## Related Discoveries
- DISC-0286 (FU) → DISC-0287. Label: mathematical. FU.3's code at n = 6 closes FU's kept limit "Δ₆ closure"; FU.1 supplies the pole strip.
- DISC-0284 (FS) → DISC-0287. Label: mathematical. FS.3/FS.4 supply [−15/2, −3] and the simple zero β₆; FS's kept limit (−32, −15/2) is now closed.
- DISC-0277 (FL) → DISC-0287. Label: mathematical. FL.2 gives Δ₆ > 0 on [−3, −1].
- DISC-0271 (FF) → DISC-0287. Label: mathematical. FF gives Δ₆ > 0 on [−1, 1).

## Open Questions
- Is β_n unique on (−2^{n−1}, 1) for n ≥ 7? The archive observes one sign change for Δ₇ (near −10.19) and for Δ₈.
- Where does β_n go as n → ∞?
- Complex α.

## Next Experiments
- Run FU.3 at n = 7 (FU_NS=7). There are about 2× as many initial cells, and the n = 6 run already took 7.8 h, so this needs a quieter box.
- Certify β₇ near −10.19 with FS/FT Taylor cells, including a derivative cell.
- Commit the per-cell log (or a hash of it) to the repo, so the 163-cell list has repo provenance.

## Reproduction Instructions
```
git clone https://github.com/beyond-repair/informational-flux-identity && cd informational-flux-identity
git checkout ae140b7154613f2f163d89f58f2d6292eb5b41c4
FU_NS=6 python3 scripts/gasket_fractional_pole_side_failure.py   # ~7.8 h wall on a loaded box (repo), expect 163 cells, "covered True", "FU certified", exit 0
python3 -m pytest -q tests/test_flux_identity.py -k "theorem_fu_pole"
```
Single-cell spot check (as in item 2): `python3 -c "import sys; sys.path.insert(0,'scripts'); import gasket_fractional_pole_side_failure as fu; from fractions import Fraction as F; print(fu.taylor(6, F(-243,32), F(-15,2)).upper())"` (about 41 s here).

## Evidence Log
- 2026-11-30 ~6:56–7:10 AM EST:
  - Read the diff and the script; tiling check against run6.log.
  - 5-cell re-run with the repo code.
  - 43-point mpmath sampling.
  - pytest subset (the full suite timed out).
  - Scratch: /workspace/corpus-discovery-fv/ (tiling.py, cellrun.py, indep.py, c_*.out, indep.out).
  - Total compute about 10 min wall, spread over 3–4 processes.

## Change History
- 2026-11-30 ~7:10 AM EST: created.
- 2026-12-06 ~6:15 AM EST: status note. The open item "number of zeros of Δ_n, n ≥ 7, below −15/2" (Mathematical Status, Open Questions) is settled for n = 7 by Theorem FW (informational-flux-identity b8bd81ef2892; DISC-0288): 361 Arb cells give Δ₇ < 0 on [−64 + ε₇, −41/4], Δ₇′ > 0 on [−41/4, −81/8], Δ₇ > 0 on [−81/8, −15/2], so with FU.1, FT.1, FL.2 and FF, β₇ ∈ (−41/4, −81/8) is the only zero of Δ₇ on (−64, 1), simple (THEOREM). The Next Experiment "certify β₇ near −10.19 with FS/FT Taylor cells, including a derivative cell" was done by FW (with a new script rather than FU_NS=7). n ≥ 8 stays OPEN. The text above is kept as first written.
