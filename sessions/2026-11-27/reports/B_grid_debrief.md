# B_grid debrief: 10–100 kHz, 10 points

Run 15:10–15:25 (first `results.json` 15:11:26, last 15:25:01, 90 s per config: full run with frame bitmaps, not `--fast`). 60 V, 0.2 A supply limit, 7 current steps 0.5–3.5 A, `DutyTrimDiff` −0.0004 up to 60 kHz, none above. Breakdowns: `B_grid_breakdown.csv` (AMPL/2) and `B_grid_breakdown_phase.csv` (`--ipeak phase`).

## Verdict

- **Acquisition: 10/10 complete and clean.** Every folder has 7/7 scope frames, exact FREQ, 210/210 readings on both DMMs, and Vbus no lower than 59.83 V (no current-limit sag).
- **The data is not linear.** At 3.5 A, P_remaining rises from 1.26 W at 10 kHz to 4.12 W at 70 kHz, flattens at 80 kHz (4.17 W), then falls at 90 and 100 kHz (3.93 and 3.62 W). Steps 2 to 7 all flatten above 80 kHz.
- **A single 10–100 kHz fit is not usable as is.** It gives 28.1 mW/kHz · f + 1.67 W, R² 0.74, Eoff 7.0 µJ. The Eoff you get depends on the band you fit (table below), and no band matches September's 17.43 mW/kHz (Eoff 4.36 µJ).
- **This debrief logs candidates only.** Choosing the fit band and the points to exclude is a decision for #13.

## P_remaining at 3.5 A (step 7)

| f (kHz) | Ipeak AMPL/2 (A) | Irms (A) | P_in (W) | P_rem AMPL/2 (W) | P_rem phase (W) |
|---|---|---|---|---|---|
| 10 | 2.87 | 3.17 | 5.38 | 1.263 | 1.246 |
| 20 | 3.47 | 3.27 | 6.36 | 1.919 | 1.917 |
| 30 | 3.40 | 3.15 | 6.85 | 2.677 | 2.668 |
| 40 | 3.60 | 3.11 | 7.19 | 3.039 | 3.054 |
| 50 | 3.54 | 2.98 | 7.39 | 3.519 | 3.526 |
| 60 | 3.54 | 2.83 | 7.45 | 3.876 | 3.885 |
| 70 | 3.54 | 2.66 | 7.37 | 4.119 | 4.130 |
| 80 | 3.54 | 2.52 | 7.18 | **4.171** | 4.183 |
| 90 | **3.77** | 2.35 | 6.73 | **3.926** | 4.015 |
| 100 | **3.84** | 2.21 | 6.25 | **3.618** | 3.744 |

Above 60 kHz, P_in itself falls (7.45 to 6.25 W) while Irms falls from 2.83 to 2.21 A. Over the same range the phase climbs toward 168°, so the current waveform turns from a trapezoid into a triangle.

## Total losses minus conduction (W)

P_in − (MOSFET conduction + inductor DCR), AMPL/2 Ipeak. The capacitor ESR and dead-time diode terms stay in (they are what separates this from P_remaining). Plots against f and against Ipeak are in the section *Total losses minus conduction* below.

| f (kHz) | 0.5 A | 1.0 A | 1.5 A | 2.0 A | 2.5 A | 3.0 A | 3.5 A |
|---|---|---|---|---|---|---|---|
| 10 | 0.03 | 0.16 | 0.30 | 0.46 | 0.69 | 0.94 | 1.32 |
| 20 | 0.08 | 0.17 | 0.37 | 0.65 | 0.98 | 1.56 | 2.08 |
| 30 | 0.10 | 0.27 | 0.55 | 0.98 | 1.50 | 2.10 | 2.91 |
| 40 | 0.12 | 0.32 | 0.66 | 1.13 | 1.78 | 2.48 | 3.39 |
| 50 | 0.16 | 0.39 | 0.80 | 1.39 | 2.11 | 3.03 | 3.94 |
| 60 | 0.18 | 0.45 | 0.93 | 1.60 | 2.38 | 3.35 | 4.39 |
| 70 | 0.22 | 0.53 | 1.10 | 1.80 | 2.68 | 3.74 | 4.71 |
| 80 | 0.25 | 0.67 | 1.30 | 2.08 | 2.97 | 3.90 | 4.85 |
| 90 | 0.28 | 0.65 | 1.31 | 2.10 | 2.98 | 3.90 | 4.80 |
| 100 | 0.29 | 0.65 | 1.32 | 2.17 | 3.05 | 3.89 | 4.63 |

With the ESR and diode terms left in, the curve still flattens above 80 kHz at every step from 1.0 A up, and falls slightly at 3.5 A (4.85 → 4.63 W). So the bend does not come from the ESR or diode subtraction. The current columns are the nominal steps; at 10–20 kHz the measured Ipeak is lower (see anomaly 3).

## Leftover-resistance test (joint fit)

The literature review (`research/opposition-method-literature.md`) suggests the bend could be a resistance ΔR left in by the subtraction. Joint fit of P_in − conduction = E_step·f + ΔR·Irms² + P₀,step, one ΔR for all steps:

| Band (kHz) | ΔR (mΩ, 1σ) | Residual (mW rms) | E at 3.5 A (µJ per switch) |
|---|---|---|---|
| 30–100 | 114 ± 262 | 154 | 8.80 |
| 30–70 | 13 ± 60 | 29 | 11.74 |

ΔR is not significant in either band, and adding the 80–100 kHz points makes the residual five times worse. Fitted step by step, ΔR even changes sign (−409 to +416 mΩ). Within a step Irms² falls almost linearly with f, so a constant ΔR·Irms² only tilts the line. It cannot make the knee at 80 kHz, so **the data do not support this hypothesis**. The other candidate in the review is the current at the switching edge falling below 3.5 A at high phase: 3.5 A needs 168° at 100 kHz, and the maximum is V/(4fL) = 3.75 A. That one is still open: check the current at each switching edge on the 80–100 kHz screenshots. Plot: section *Leftover resistance* below.

## Fit of P_remaining(f) at 3.5 A, by band

| Band (kHz) | Slope (mW/kHz) | Intercept (W) | R² | Eoff (µJ) |
|---|---|---|---|---|
| 10–100 (all) | 28.06 | 1.669 | 0.744 | 7.02 |
| 10–70 | 47.58 | 1.013 | 0.971 | 11.90 |
| 30–70 | 37.22 | 1.585 | 0.989 | 9.31 |
| 50–70 | 30.02 | 2.037 | 0.988 | 7.51 |
| September (50–70) | 17.43 | 3.220 | 0.999 | 4.36 |

The `--ipeak phase` fits differ by less than 0.5 mW/kHz in every band except 10–100, where the slope is 29.29.

## Against the anchors and September (3.5 A)

| f (kHz) | September (W) | A_anchors, no trim (W) | B_grid, trim (W) | Grid − anchors (W) |
|---|---|---|---|---|
| 50 | 4.089 | 3.601 | 3.519 | −0.082 |
| 60 | 4.272 | 4.134 | 3.876 | −0.258 |
| 70 | 4.437 | 3.990 | 4.119 | +0.129 |

Both runs come out 0.1 to 0.6 W below September. Run-to-run repeatability is about ±0.25 W: the earlier 50 kHz runs gave 3.83 W and 3.60 W, and the grid gives 3.52 W. The duty trim accounts for at most 6 mW, so it does not explain the spread.

## Anomalies and candidates for #13

1. **Bend above 80 kHz (steps 2–7).** At step 7, P_remaining peaks at 80 kHz and falls at 90 and 100 kHz. At steps 3 and 4 it is flat from 80 to 100 kHz (1.14 / 1.14 / 1.13 W and 1.84 / 1.84 / 1.88 W). There is no isolated spike at a single frequency: this is a broad bend, not a narrow resonance. Possible causes, none of them checked yet: capacitor resonance, a model term that is wrong near 180° phase (the conduction terms follow Irms down), or a real change in switching behaviour. Exclusion candidates: **80–100 kHz**.
2. **AMPL/2 too high at 90 and 100 kHz, step 7** (3.77 and 3.84 A, against 3.49 A from the phase). The 100 kHz frame-7 screenshot shows a clean triangle with ringing at the corners, so AMPL picks up the overshoot. The phase value is the better one there. Using it raises P_remaining by 0.09 and 0.13 W, which does not remove the bend.
3. **10 kHz breaks the triangle model.** L/R (95 µs) is about one period. The screenshots show the current reaching its peak quickly and then decaying exponentially, not a triangle. AMPL does not rise steadily with the step (frame 2 reads 2.80, frame 3 reads 1.87), and from step 3 up the measured Irms is larger than AMPL/2, which a zero-mean waveform cannot do. At 20 kHz, step 2 AMPL reads 1.67, against the 2.0 expected. Exclusion candidates: **10 kHz**, and 20 kHz at the low steps.
4. **Points the command center flags** (more than 3σ off their step's line): 20 kHz step 2, 80 kHz step 2, 90 kHz step 5, and 100 kHz steps 2, 3 and 5. These flags are the line failing to follow the bend; none is a standalone outlier. The A_anchors flags come from the offset between the anchor run and the grid run.
5. **Duty trim stops at 60 kHz.** The grid switches the trim off between 60 and 70 kHz. Its effect is at most 6 mW, which is negligible.

## Open questions for #13

- Which band to fit, and which points to exclude (80–100 kHz and 10 kHz are the candidates). If the band is 30–70 kHz, Eoff is about 9.3 µJ, more than twice September's.
- What causes the bend above 80 kHz? Next checks: compare the screenshots of steps 6–7 at 80, 90 and 100 kHz, and check the conduction and ESR terms at phases near 180°.
- Repeatability of ±0.25 W at 3.5 A: repeated runs are needed before the gap with September can be read as real.
- Whether the triangle model is valid at 10–20 kHz.
