# The opposition method: what the literature says, and what it means for the IRFP240 Eoff campaign

Labels used throughout: **[LIT]** marks a claim taken from a cited source. **ESTIMATE** and **INFERENCE** mark calculations or reasoning by the research team that no source states (the notes use the same labels). Numbered citations [n] refer to the reference list at the end. Where only an abstract or snippet was seen, the reference list says so.

## Bottom line for this bench

1. **Bend above 80 kHz, most likely cause (INFERENCE, reached independently in two notes):** an Irms²-proportional term left over from the subtraction. Irms² falls by about 39 % from 60 to 100 kHz, so a residual ΔR·Irms² term bends P_remaining down. ESTIMATE: an Rds_on error of 0.05 Ω per FET moves Eoff by about 2 µJ. [LIT] supports the mechanism: the conduction-subtraction term is the largest error source [15, Sec. III], and continuous methods need temperature-dependent compensation [8, §3.2].
2. **Second cause (INFERENCE):** the real turn-off current falls below 3.5 A at 90–100 kHz. The flat interval of the current shrinks to about 0.33 µs at 100 kHz, comparable to the 300 ns dead time, and a 3.5 A peak cannot be reached at all above about 107 kHz. A scope check of the current at each edge settles this.
3. **Third cause (INFERENCE):** over-subtraction of a term that grows with f, such as a Litz/core model or an ESR model taken at 120 Hz. [LIT]: electrolytic ESR is flat at tens to hundreds of kHz and falls as the capacitor warms [27].
4. **Lost ZVS at turn-on is ruled out at 3.5 A.** ESTIMATE: ZVS needs only about 0.2–0.3 A, which is more than 10× margin. [LIT]: incomplete ZVS *adds* loss [15][23], so it cannot produce a fall. Body-diode hard recovery would cost about 200 µJ per event (ESTIMATE from the datasheet Qrr [26]), which would be obvious.
5. **September gap (4.36 µJ then, 7–12 µJ now), INFERENCE:** most consistent with a different thermal state of the FETs, which changes Rds_on and leaks into the slope through Irms²(f), and/or a different fit band or subtraction model. No literature source addresses run-to-run Eoff drift directly.
6. **Repeatability, INFERENCE:** ±0.25 W is 10–60× larger than typical DC readback error (ESTIMATE 0.004–0.02 W at 4 W), so it points to thermal drift of Rds_on, DCR and ESR. If the errors are random, ±0.25 W gives about ±0.7 µJ on Eoff (ESTIMATE). Errors correlated with sweep order bias the slope far more. [LIT]: no published repeatability figure for any opposition bench was found.
7. **Tension between notes, reconciled (INFERENCE):** "all four edges see |i| = Ipk at any phase" [ideal analysis, zvs note Q2] and "3.5 A is unreachable above about 107 kHz" [subtraction note Q2] are both true. From Ipk = V·φ/(4π·f·L), the reachable peak is capped at V/(4·f·L) when φ = 180°: 3.75 A at 100 kHz and 3.5 A at about 107 kHz (ESTIMATE). Below that cap, the ideal edges all see Ipk. Near the cap, dead time and resistive drops (ignored by the ideal analysis) take a growing share of a tiny margin, so the real edge current can drop below 3.5 A at 90–100 kHz.
8. **Comparison with DPT or datasheet values does not validate the bench.** The IRFP240 datasheet gives no Eoff [26]. At 60 V the Eoss correction is only about 0.6 µJ (ESTIMATE), so the large 6.8× DPT/opposition ratio seen in SiC [8, §6] does not transfer to this part.
9. **Published data at this operating point:** none was found. The closest is a calorimetric full bridge at 50 V, 300 ns dead time and 20 kHz with a CoolMOS DUT [15], whose Eoff is of the order of a few µJ. A datasheet overlap ESTIMATE gives 3.2–11.6 µJ, which brackets the measurement.

## Q1. Origin, key papers, principle and accuracy versus double-pulse testing

**Origin.** The method comes from the Montpellier (LEM) and Toulouse (LEEI, later LAPLACE) groups.
- The earliest journal item found is Turpin, Richardeau, Meynard and Forest, "Evaluation of High Power Converters by the Opposition Method", *EPE Journal* 2002 [1] (bibliographic record only).
- The standard citation is Forest et al., *IEEE TIE* 2006 [2]. Two identical converters share one source, one acting as generator and the other as receptor, "so the source supplies only the losses". The paper compares the method against electrical and calorimetric loss measurement on choppers, SMPS, PWM inverters and 2 MW IGCT choppers [2] (abstract only).
- One search summary quoted an accuracy of "a few 0.1 % to a few %" for whole converters. It is unverified [2].
- Later French work cites [2] for the principle [10][13]. The link to the machines' back-to-back (Hopkinson) test is an INFERENCE; no source states it.

**From converter testing to device characterisation.** Around 2013 the Toulouse group (Meynard, Cougo, Brandelero; CIRTEM/LAAS/LAPLACE) adapted the method into the "Modified Opposition Method" (MOM) for separating Eon and Eoff.
- GaN: [3] (IECON 2013) and [5] (WiPDA 2013, paralleled eGaN on a 28 V aircraft bus).
- The 2023 PCIM paper names [4] (EPE 2013) as the origin of the MOM [8, §3.2].
- Sathler and Cougo (WiPDA 2017) improved the method by modelling "losses on the inductor, board paths and connection resistances" in detail [7] (snippet only).
- A French SGE 2014 paper states that the method "a dû être adaptée pour permettre la mesure séparée des pertes à l'amorçage et au blocage" (had to be adapted to measure turn-on and turn-off losses separately) [6] (snippet only).

**Later variants.**
- IRT Saint-Exupéry applied the MOM to a 1200 V SiC MOSFET at 600 V and 200 kHz [8][9].
- SATIE combined opposition with water calorimetry on a SiC module [10][11][12].
- A Toulouse III bench targets SiC dual modules [39].
- LAAS/OwnTech published an automated open-hardware bench for 200 V Si MOSFETs at a 48–60 V bus with 0.5–1.5 A Eoff extraction [13, Fig. 8]. This is the lineage the present bench belongs to.
- Outside France, the same circulating-current idea appears under other names [35][36][41]. ETH published an accuracy comparison against DPT in 2025 [14] (abstract only).

**Two operating modes (full text read [8, §3.2]).**
- **Turn-off (trapezoidal / phase-shift) mode:** both legs run at D = 0.5. The phase shift sets the current amplitude, so "four devices switching at approximately the same current level with negligible turn-on losses". Eoff comes from the DC input power minus "losses on passives, pcb paths and the conduction losses of the devices themselves".
- **Turn-on (DC) mode:** zero phase shift and adjustable duty cycles give a near-DC current with hard turn-on. "Turn-on energies are therefore segregated from turn-off ones measured in the trapezoidal test".
- The 2025 LAAS paper [13] and the bench design document [40, §1.2.2] describe the same pair of modes.
- The bench's rule Eoff = slope/4 is consistent with four turn-off events per period (INFERENCE). **No paper read fits P against f.** They compensate losses at a fixed operating point, so the frequency-sweep regression is this bench's own variant (gap noted in the origins note).

**Accuracy versus DPT.** The only quantitative MOM-vs-DPT comparison read in full is [8], on a C3M0040120J1 at 600 V.
- At 9 A, datasheet (DPT) Eoff is 28.9 µJ against 4.2 µJ for the MOM (Fig. 9), a ratio of 6.8 (§6). The 24.7 µJ gap ≈ Eoss (26.2 µJ).
- The two curves meet at about 30 A, where the dead-time energy E_dt counted by the MOM offsets Eoss.
- At 0 A, MOM Eon matches the expected Eoss + Eqoss after parasitic correction (80.1 vs 79.6 µJ). DPT departs from its own expected value by 13.3 % (§5, Fig. 10).
- Measured DPT turn-off results were "not conclusive" because of ground loops (Fig. 11).
- No ± % uncertainty budget for the MOM itself was found. The ETH worst-case "error chain" [14] is paywalled.

## Q2. Subtraction terms, P(f) fits and reported non-linearities

**What the papers subtract.**
- The MOM papers subtract device conduction, passive and PCB-path losses, and acknowledge that the method "is susceptible to measurement errors due to the difficulty to take into account all the phenomena that produce energy losses in the test bench" [8, §3.2].
- SATIE notes that the source supplies semiconductor losses plus inductor copper and iron losses. Accuracy depends on how reliably the passive and connection losses are estimated [10, §1, §2.4].
- The SGE 2014 paper says bus-capacitor losses cannot be measured separately [6] (snippet).
- No opposition-method paper found applies Dowell/Litz F_R, iGSE core loss or ESR(f, T) explicitly. The inductor is calibrated, neglected, or designed out (subtraction note, Q1 gaps).

**Best documented conduction subtraction.** Beczkowski et al. [15] computes E_cond = ∫u_DS(i_D, Tj)·i_D dt over the *measured* inductor current, not a triangle model (eq. 3). They report that "the biggest source of error for the presented data was the estimation of u_DS" (Sec. III), even with Tj ≤ 30 °C. INFERENCE: integrating over the measured waveform removes the 10 kHz failure, where L/R ≈ one period gives an exponential current, without modelling it. Christen and Biela state that MOSFET conduction losses follow accurately from the datasheet Rds_on(T) provided Tj is known [16, Sec. I].

**Dead-time diode conduction.**
- The MOM counts E_dt, the body-diode conduction loss during the dead time, as switching energy "once it is proportional to the switching frequency" [8, §3.2].
- Beczkowski et al. find that below −I_ZVS/2 the only loss is i_D·u_DS during the dead time, and that the Eoff kink moved when the dead time was lengthened by 50 % [15, Sec. III, Figs. 7–9].
- ESTIMATE for this bench: E_dt ≈ 0.9 V × 3.5 A × 290 ns ≈ 0.9 µJ per event. A 20 % V_F error moves Eoff by only about 0.2 µJ, but miscounting the number of diode events per period costs about 1 µJ each. Because the bench subtracts dead-time conduction explicitly, any modelling error in it goes straight into the slope.

**Litz, core and capacitor (literature mechanisms; their size here is INFERENCE).**
- Litz losses: strand-level proximity loss dominates [28], and F_R − 1 scales as δ⁻⁴, i.e. ∝ f² [29] (formula from a snippet; constants not checked).
- Core loss: iGSE misses relaxation losses in zero-dV/dt intervals, which is exactly the trapezoid plateau; the i²GSE adds them [30].
- Electrolytic capacitors: ESR falls from its 120 Hz value and becomes "almost flat" at higher f. ESR also drops as the capacitor warms, and the ripple multipliers give R_fn = R_f0/F_fn² [27, Sec. 2-2, 5-3, Fig. 16].
- ESTIMATE: Litz F_R − 1 is at most a few percent at 100 kHz, and capacitor loss is about 0.05–0.3 W. That is the same order as the ±0.25 W repeatability.

**P(f) fits and non-linearities.** No open source reports an opposition-method P(f) with a peak and a fall-off. The readable sources either hold f fixed [15] or, in Anderson et al. as reported by [15, Sec. I], use f to control Tj. Beczkowski et al. deliberately avoid the second approach so that f and Tj are not confounded. Four individually documented mechanisms can bend P(f):
- the current waveform changing with f;
- incomplete ZVS [15];
- the turn-off loss depending strongly on current near the 2·I_oss boundary [16];
- AC winding and core losses rising with f [29][30].

**INFERENCE (fit leakage).** Any term ∝ Irms² leaks into the slope because Irms² changes with f: about 8.0 A² at 60 kHz and 4.9 A² at 100 kHz in the bench data. Two diagnostics follow:
- fit only where the waveform model and ZVS hold (e.g. 20–80 kHz);
- also fit P_remaining against (f, Irms²) jointly, so that a residual resistance gets its own coefficient instead of hiding in the slope.

## Q3. Opposition or calorimetric results versus DPT and datasheet: ratios, direction, causes

**Direction.** With ZVS turn-on, continuous methods give a *lower* Eoff than DPT or the datasheet. The gap is largest at low current [8][15][20].
- Mechanism: the DPT V·I integral at turn-off includes the Coss charging energy (≈ Eoss). Under ZVS that energy is recovered, so DPT produces "an overestimation per device proportional to the switching frequency" [8, §3.1].
- Beczkowski et al.: DPT results "often misattribute a portion of the measured turn-off energy as turn-off loss, where in practice, that energy is stored in the Coss". For hard switching the sum Eon + Eoff is still correct [15, Sec. I].
- UnitedSiC: soft-switching Eoff should exclude the Coss and snubber energy from the hard-switching value [20, Sec. 5].
- A secondary source credits Jadli et al. [19] with a 35 % overestimate of turn-off loss and a 41 % underestimate of turn-on loss. Unverified.

**Typical ratios.**

| Source | Device / condition | Result |
|---|---|---|
| [8] Fig. 9, §6 | SiC 1200 V, 600 V, 9 A | DPT/MOM Eoff = 6.8× (28.9 vs 4.2 µJ) |
| [8] Fig. 6 (simulation) | same, 7 A | 29 vs 1.6 µJ; gap 27.4 µJ ≈ Eoss 26.2 µJ |
| [8] Fig. 9 | same, ~30 A | curves converge (E_dt offsets Eoss) |
| [8] §7, Fig. 13 | 5 kW DAB | datasheet-based loss +72 % at 100 kHz, +151 % at 300 kHz |
| [17] Sec. IV-A | 10 kV SiC, soft switching | calorimetric worst case 5.8–15.5 %, "10 to 20 times higher accuracy" than DPT |
| [18] abstract | 900 V SiC, calorimetric | about ±20 %, worst case ±22.8 % |

**Why DPT errs (probe deskew and integration).** Rothmund et al. [17] quantify the DPT error sources:
- A probe skew of 2 % of the rise/fall time gives a 30–40 % switching-loss error (Fig. 2c).
- A voltage offset of 1 % of V_DC can give more than 30 % error (Fig. 3).
- The choice of integration end-point alone changed the soft-switching loss by 48.6 % versus 94.7 % (Fig. 4).
- Combined, these exceed 200 %, and the authors call DPT "unsuitable for the measurement of soft-switching losses".

Zhang et al. [21] list bandwidth, V/I skew and ground loops (as cited in [8, §3.1]). A series current-sense resistor raises DPT Eoff by 2.2 % at 60 A and lowers Eon by 7.7 % at 0 A [8, §4].

**What raises the continuous-method value** [8][15][16]:
- E_dt;
- higher Tj;
- partial ZVS at low current;
- Coss hysteresis loss under ZVS, which is documented mainly in superjunction, SiC and GaN devices [31] (snippets only).

**Applied to the IRFP240 (ESTIMATE).** With Coss ≈ 400 pF·√(25 V/v), Eoss(60 V) ≈ 0.6 µJ and Qoss ≈ 31 nC. The Eoss "phantom" a DPT would add is therefore only about 0.6–1 µJ. Any bench-vs-DPT difference here would be dominated by E_dt, temperature and channel loss, not by Eoss. The datasheet gives only resistive-load switching times (td(off) 45 ns, tf 36 ns at 100 V, 18 A, Rg = 9.1 Ω) and no switching energies [26], so no datasheet Eoff exists to compare against.

## Q4. When turn-on stops being ZVS, and whether that or a changed turn-off explains the bend above 80 kHz

**ZVS condition [LIT].** The charge-based criterion is the reliable one: ∫₀^T_dead i dt must be at least Q_eq, the combined Coss charge of both devices in the leg. A criterion based only on the sign of the current is "not sufficient", and energy criteria usually ignore the Coss nonlinearity [23, Sec. I, III, eqs. 3–5, 10]. Experimental example in [23] (200 V, 60 kHz, 45 µH):
- φ = 3–7°: full ZVS.
- φ = 8–9°: about 45 V remains at turn-on ("quasi-ZVS").
- φ = 10°: non-ZVS with strong ringing.

Beczkowski et al. compute I_ZVS = (2/t_d)·∫Coss dv, which gives 1.5 A for a 650 V CoolMOS at 50 V and 300 ns [15, eq. 1]. The extra loss when ZVS is incomplete follows from a Qoss/Eoss energy balance [24, eq. 28] (model credited to [22], which was not read).

**For this bench (ESTIMATE).** I_min ≈ 2·Qoss/t_d ≈ 0.2 A (charge criterion) and about 0.25 A (energy criterion), and the node swings in about 18 ns at 3.5 A. ZVS therefore holds with more than 10× margin at every frequency of the campaign. Losing ZVS would also *raise* P [15][23], so it cannot produce the fall. Body-diode recovery (Qrr 3.4 µC typ [26]) would cost about 200 µJ per event (ESTIMATE), which would be obvious.

**Edge currents versus phase (reconciling the two notes; INFERENCE).**
- Ideal analysis with both legs on one bus (d = 1, D = 0.5): Ipk = V·φ/(4π·f·L), and every edge switches at |i| = Ipk with the ZVS-favourable polarity, at any φ. This agrees with the DAB result that the switching-current condition loses its voltage-mismatch term when k = 1 [23, eq. 6].
- Check: φ = 168° at 100 kHz, and the ideal Irms is 2.77 A at 60 kHz and 2.15 A at 100 kHz, against 2.83 A and 2.21 A measured, so the model matches to about 2 %.
- Taking the same formula to φ = 180° gives a ceiling Ipk,max = V/(4·f·L): 3.75 A at 100 kHz and 3.5 A at about 107 kHz. This is the "unreachable above about 107 kHz" statement. The two notes therefore agree: the ideal edges are at Ipk as long as Ipk can be reached.
- What the ideal analysis leaves out is how small the margin becomes. The zero-voltage interval (π − φ)/(2π·f) shrinks from 3.7 µs at 60 kHz to 1.6 µs at 80 kHz, 0.9 µs at 90 kHz and 0.33 µs at 100 kHz, which is comparable to the 300 ns dead time.
- In that regime, dead-time voltage errors, diode intervals and the Rds_on/DCR drops can change the real edge current. A deliberate DC offset or duty trim makes the two edges of a device unequal (Ipk ± Idc). Whether the bench's dead-time/phase compensation pushes the current up or down needs scope captures at 80–100 kHz.

**Could a changed turn-off trajectory explain the bend? [LIT]** Turn-off loss is the channel current (I0 − 2·I_oss) multiplied by the transition times, and is "nearly lossless" when I0 < 2·I_oss [16, eqs. 11–17]. A lower real turn-off current therefore lowers Eoff per event. At a fixed real current of 3.5 A, the trajectory should not change with f (INFERENCE, zvs note Q3). A trajectory change explains the fall only if the real edge current falls, which brings it back to hypothesis 2 in the bottom line. Ranking of the mechanisms (INFERENCE, consistent across notes):
1. residual ΔR·Irms² term from the subtraction;
2. real turn-off current falling near φ → 180°;
3. over-subtraction of terms that grow with f;
4. loss of ZVS (ruled out, wrong sign).

## Q5. Thermal effects, repeatability and recommended protocols

**What the literature says [LIT].**
- Continuous methods heat the device under test. The MOM "requires a longer time … the DUTs and the test bench are subject to temperature variation … including the own on-state resistance", so losses must be compensated as a function of temperature, with Tj estimated from case temperature plus Rth,jc [8, §3.2, §5]. At 29 A, part of the MOM-vs-DPT Eon gap is attributed to junction heating [8, §5].
- Beczkowski et al. [15, Sec. II-B, III, IV] give the most complete protocol:
  1. pulsed static characterisation "to minimise self heating";
  2. a body-diode TSEP calibrated by injecting known power;
  3. a calibration map from {T_DBC, T_a, Φ_HX} to {P_DUT, Tj};
  4. operation in a climate chamber with T_a = T_HX = 25 °C, keeping Tj ≤ 30 °C.

  They keep f fixed and leave temperature control to the heat exchanger, so that f and Tj are not confounded.
- Rossetto et al. hold the devices on a temperature-controlled plate so that conduction loss can be estimated without knowing Tj [37] (snippet).
- The LAAS bench paper shows self-heating in electro-thermal simulation, advises fast measurements, and lists automatic L/R/Rds_on pre-calibration as future work [13].
- The bench's own document says the components must not heat during tests, because heating "fausserait l'intégralité des résultats" (would falsify all the results) [40].
- No published run-to-run repeatability figure (± W or ± µJ) was found for any opposition bench.

**Applied to this bench (INFERENCE/ESTIMATE).**
- Offset errors in the DC power cancel in the slope. A gain error of x % scales Eoff by x %.
- Generic instrument readback error, about 0.004–0.02 W at 4 W, is far below ±0.25 W, which therefore points to thermal drift (Rds_on; copper DCR +0.39 %/K; ESR).
- For 10 points spread over 10–100 kHz, random scatter of ±0.25 W gives about ±0.7 µJ on Eoff. Sweeping f in increasing order while the bench warms biases the slope much more.
- A rise of a few tens of kelvin in Tj (ΔR ≈ 0.05 Ω per FET) shifts Eoff by about 2 µJ through the Irms²(f) leakage. That is enough to cover much of the 4.36 → 7–12 µJ gap.

**Recommended protocol (a synthesis of [8][13][15][27][37]; not a single published recipe).**
- (a) Use a temperature-controlled plate, or at least log the heatsink temperature, and read P only after dT/dt < 0.1 K/min.
- (b) Use Rds_on itself as the TSEP: read V_DS(on) on the conduction plateau, or measure Rds_on(T) with pulses. Subtract Rds_on at the actual temperature at each point.
- (c) Randomise or interleave the frequency order and repeat each point at least 3 times.
- (d) Optionally run in burst mode, so Tj ≈ T_plate. No opposition paper documents this.
- (e) Measure inductor ESR at 10, 50 and 100 kHz and capacitor ESR, both hot and cold, rather than computing them.
- (f) Integrate the conduction loss over the measured i_L(t), as in [15].
- (g) Report Eoff with its fit band and the joint (f, Irms²) fit.

## Q6. Published data at comparable operating points

**No measured Eoff was found for the IRFP240, IRF640, IRF540 or IRFP250 at tens of volts and a few amperes,** and no open dataset (Zenodo, IEEE DataPort) of low-voltage maps for 200 V planar Si MOSFETs was found (zvs note Q5). The closest published data:
- **Beczkowski et al. [15]:** calorimetric full bridge, 50 V DC link, 300 ns dead time, 20 kHz, switching currents of −2 to +2 A, 650 V CoolMOS IPW65R125C7. Turn-off energies are of the order of a few µJ, with a small positive slope against current (Figs. 7–9; exact values not readable as text). The device differs: superjunction, with a much larger Coss at low voltage.
- **The LAAS bench paper [13]:** extracts Eoff automatically on 200 V Si MOSFETs at 30/40/50 V and 0.5–1.5 A (Fig. 8). The values were not transcribed in the notes.
- **High-voltage DPT surveys:** report 50–500 µJ at 400 V, which is not comparable [EPFL record, snippet only; see "Not found"].

**Analytical brackets (ESTIMATE, not measured data):**
- Hard-switching overlap ½·V·I·(t_f + t_v), with t_f + t_v = 30–110 ns: **3.2–11.6 µJ**, about 5.7 µJ at t_f = 36 ns and t_v ≈ 18 ns.
- A gate-limited variant with Miller-plateau discharge through Rg ≈ 10 Ω: 5–8 µJ, strongly dependent on Rg.
- Capacitively snubbed limit I²·t_f²/(24·C): about 0.6 µJ.
- Eoss: about 0.6 µJ.

The measured 4–12 µJ sits in the hard-overlap band. That match does not prove the turn-off is hard, because the datasheet times are for 18 A into a resistive load [26]. The Christen–Biela boundary I0,zvs [16, eq. 14], computed from the real gate-driver parameters, would decide whether 3.5 A is in the lossy or the near-lossless regime. Common-source inductance in TO-247 packages also changes switching energy [Nottingham CORE record, snippet only].

## References

Access key: **FT** = full text read; **ABS** = abstract or bibliographic record only (usually paywalled); **SNIP** = seen only through a search snippet or a secondary citation.

1. C. Turpin, F. Richardeau, T. Meynard, F. Forest, "Evaluation of High Power Converters by the Opposition Method," *EPE Journal* 12(1):1–5, 2002. DOI 10.1080/09398368.2002.11463497. https://esploro.umontpellier.fr/esploro/outputs/journalArticle/Evaluation-of-High-Power-Converters-by/9942832609311 — ABS (record only).
2. F. Forest, J.-J. Huselstein, S. Faucher, M. Elghazouani, P. Ladoux, T. A. Meynard, F. Richardeau, C. Turpin, "Use of opposition method in the test of high-power electronic converters," *IEEE Trans. Ind. Electron.* 53(2):530–541, 2006. DOI 10.1109/TIE.2006.870711. https://search.isc.ac/inventory/49/890986.htm ; HAL hal-00327524 — ABS, paywalled. The "0.1 %–few %" accuracy figure comes from a ResearchGate snippet and is unverified.
3. J. Brandelero, B. Cougo, T. Meynard, N. Videau, "A non-intrusive method for measuring switching losses of GaN power transistors," IECON 2013, pp. 246–251. DOI 10.1109/IECON.2013.6699143. https://search.isc.ac/inventory/49/665762.htm — ABS.
4. B. Cougo, H. Schneider, T. Meynard, "Accurate switching energy estimation of wide bandgap devices used in converters for aircraft applications," EPE 2013. DOI 10.1109/EPE.2013.6634338. https://search.isc.ac/inventory/49/1582304.htm — ABS.
5. B. Cougo, H. Schneider, J. Brandelero, T. Meynard, "Accurate switching energy estimation of parallel eGaN FETs for modern aircraft applications," IEEE WiPDA 2013, pp. 108–111. DOI 10.1109/WiPDA.2013.6695574. https://search.isc.ac/inventory/49/662679.htm — ABS.
6. (Authors unverified), "Evaluation des pertes par commutation pour la conception des convertisseurs et applications des composants grand gap," SGE 2014, HAL hal-01065310. https://hal.science/hal-01065310 — SNIP (HAL blocked).
7. H. Sathler, B. Cougo, "Improvement of the modified opposition method used for accurate switching energy estimation of WBG transistors," IEEE WiPDA 2017, pp. 308–315. DOI 10.1109/WiPDA.2017.8170565. https://www.semanticscholar.org/paper/1d0ef919245e29bc1994b0b827f8ad9605d7a8f1 — SNIP, paywalled.
8. G. S. Zappulla (Sathler), B. Cougo, M. V. T. Andrade, L. M. F. Morais, "Accurate Switching Energy Measurement of Wide Band-Gap Semiconductors at Low Current," PCIM Europe 2023. DOI 10.5281/zenodo.10125285. https://zenodo.org/records/10125285 — FT (open access).
9. (IRT Saint-Exupéry), "Analyse et Mesure des Pertes en Commutation à Faible Courant des Semiconducteurs à Grand Gap," SGE 2023. DOI 10.5281/zenodo.10125182. https://zenodo.org/records/10125182 — ABS.
10. T. A. Nguyen, M. Petit, D. Labrousse, G. Chaplier, S. Lefebvre, "Instrumentation pour estimer les pertes de semi-conducteur par la méthode d'opposition," SGE 2023, Lille. https://actes.sge-conf.fr/2023/pdfs/Poster1/447529InstrumentationPourEstimerLesPertesDeSemiconducteurParLaMethodeDopposition.pdf — FT.
11. T. A. Nguyen, M. Petit, D. Labrousse, G. Chaplier, S. Lefebvre, "Accuracy Improvement to Estimate Power Semiconductor Losses Using Opposition Method," PCIM Europe 2023, VDE. https://www.tib.eu/en/search/id/vde:566091293 — ABS, paywalled.
12. R. Mattar et al., "Losses Measurements on a SiC Power Module," PCIM Europe 2019 — SNIP (cited in [10] only).
13. N. Rouger et al., automated open-hardware opposition-method bench (LAAS-CNRS/OwnTech), arXiv:2510.09725, 2025. https://arxiv.org/html/2510.09725v1 — FT (one note read the full text; the other only the abstract).
14. A. Hu, R. Zhang, M. Guerne-Kieferndorf, J. Biela, "Non-Intrusive Switching Loss Measurement vs. Double Pulse Test: Accuracy Analysis," PCIM Europe 2025, VDE. https://www.tib.eu/en/search/id/vde:566541390 — ABS, paywalled.
15. S. Bęczkowski, M. R. Zäch, F. Ahmad, T. S. Aunsborg, S. Munk-Nielsen, "Calorimetric measurement methodology for comprehensive soft and hard switching loss characterisation," IEEE ECCE 2023, pp. 5789–5793. DOI 10.1109/ECCE53617.2023.10362588. https://vbn.aau.dk/ws/files/627191293/2023175418.pdf — FT (accepted manuscript).
16. D. Christen, J. Biela, "Analytical Switching Loss Modeling based on Datasheet Parameters for MOSFETs in a Half-Bridge," *IEEE Trans. Power Electron.* 34(4):3700–3710, 2019. DOI 10.1109/TPEL.2018.2851068. https://www.research-collection.ethz.ch/server/api/core/bitstreams/40324212-a427-4a09-860d-ad1c8a4daf7b/content — FT (accepted version).
17. D. Rothmund, D. Bortis, J. W. Kolar, "Accurate Transient Calorimetric Measurement of Soft-Switching Losses of 10 kV SiC MOSFETs," IEEE PEDG 2016. https://www.ams-publications.ee.ethz.ch/uploads/tx_ethpublications/11_Accurate_Transient_Caloimetric_Measurement_PEDG_2016_Rothmund_01.pdf — FT.
18. "Accurate Calorimetric Switching Loss Measurement for 900 V 10 mΩ SiC MOSFETs," *IEEE Trans. Power Electron.* 32(12):8963ff., 2017. https://ui.adsabs.harvard.edu/abs/2017ITPE...32.8963A/abstract — ABS, paywalled. **Authorship conflict between notes:** cited as J. A. Anderson, C. Gammeter, L. Schrittwieser, J. W. Kolar (via [15]), but as Anurag, Acharya, Bhattacharya et al. (via ADS).
19. U. Jadli et al., "Measurement of Power Dissipation Due to Parasitic Capacitances of Power MOSFETs," *IEEE Access* 8:187043–187051, 2020. DOI 10.1109/ACCESS.2020.3030269 — SNIP (numbers via https://www.arpowernow.com/blog/understanding-coss-loss-in-hard-switched-mosfets).
20. UnitedSiC (Qorvo), AN0018, snubbers for SiC FETs. https://www.rell.co.jp/resource/Snubber-AppNotes_V8.pdf — FT.
21. Z. Zhang, B. Guo, F. Wang, E. Jones, L. Tolbert, B. Blalock, "Methodology for wide band-gap device dynamic characterization," *IEEE Trans. Power Electron.* 32(12):9307–9318, 2017. DOI 10.1109/TPEL.2017.2655491 — SNIP (seen only as cited in [8]).
22. J. W. Kasper, R. M. Burkart, G. Deboy, J. W. Kolar, "ZVS of power MOSFETs revisited," *IEEE Trans. Power Electron.* 31(12):8063–8067, 2016. DOI 10.1109/TPEL.2016.2574998 — not read (cited in [8][24]).
23. B. Liu, P. Davari, F. Blaabjerg, "Nonlinear Coss–VDS Profile based ZVS Range Calculation for Dual Active Bridge Converters," *IEEE Trans. Power Electron.* 36(1):45–50, 2021. DOI 10.1109/TPEL.2020.3003248. https://vbn.aau.dk/ws/files/337145966/Nonlinear_Coss_VDS_Profile_based_ZVS_Range_Calculation_for_Dual_Active_Bridge_Converters.pdf — FT (accepted manuscript).
24. S. Dey, A. Mallik, "Physics Informed Neural Network – Estimated Circuit Parameter Adaptive Modulation of DAB," arXiv:2502.17452, 2025 (preprint). https://arxiv.org/pdf/2502.17452 — FT.
25. M. N. Kheraluwala, R. W. Gascoigne, D. M. Divan, E. D. Baumann, "Performance characterization of a high-power dual active bridge DC-to-DC converter," *IEEE Trans. Ind. Appl.* 28(6):1294–1301, 1992. https://ieeexplore.ieee.org/document/175280 — ABS, paywalled.
26. Vishay, IRFP240 datasheet, Doc. 91210, Rev. C, 2021. https://www.vishay.com/docs/91210/irfp240.pdf — FT (the Coss–V curve in Fig. 5 and the Rds_on(T) curve in Fig. 4 were not extracted as numbers).
27. Nippon Chemi-Con, "Technical Note: Judicious Use of Aluminum Electrolytic Capacitors." https://www.chemi-con.co.jp/products/relatedfiles/capacitor/catalog/al-technote-e.pdf — FT.
28. C. R. Sullivan, "Optimal choice for number of strands in a litz-wire transformer winding," *IEEE Trans. Power Electron.* 14(2), 1999. https://cms.fi.uba.ar/uploads/Sullivan_Optimal_choice_for_number_of_strands_in_a_litz_wire_transformer_winding_PELS_1999_26877be9ec.pdf — open PDF.
29. C. R. Sullivan, R. Y. Zhang, "Simplified design method for litz wire," APEC 2014. https://www.ryz.web.illinois.edu/pdf/simplitz_apec2014.pdf — F_R formula taken from a SNIP; constants not checked.
30. J. Mühlethaler et al., "Improved Core Loss Calculation for Magnetic Components Employed in Power Electronic Systems," 2012 (i²GSE). https://cms.fi.uba.ar/uploads/Improved_Core_Loss_Calculation_for_Magnetic_Components_Employed_in_Power_Electronic_Systems_cb4c8cbea4.pdf — open PDF (cited for the relaxation-loss point).
31. Coss hysteresis sources: review in *Energies* 18(13):3312, 2025, https://www.mdpi.com/1996-1073/18/13/3312/html ; Rogina et al., *Energies* 2020, https://doaj.org/article/4744dfab9859404b871571a80b2cd74a ; APEC 2016, DOI 10.1109/APEC.2016.7467880 ; Jafari et al. (EPFL), https://infoscience.epfl.ch/record/277225 ; Perera et al., *IEEE JESTPE*, https://infoscience.epfl.ch/record/277469 ; Tong et al. (Stanford), https://superlab.stanford.edu/publication/2020-10-28-SS-Coss-SiC-Resonant_Tong/index.html — all SNIP/ABS.
32. Texas Instruments, SLUP423, PSFB design seminar. https://ti.com/lit/pdf/slup423 — SNIP.
33. Texas Instruments, TIDUES0, DAB reference design. https://www.ti.com/document-viewer/lit/html/TIDUES0F/GUID-F2B7DA18-D274-498D-ACFD-41B4FF8573DA — SNIP.
34. ST AN2626 (https://st.com/resource/en/application_note/an2626-mosfet-body-diode-recovery-mechanism-in-a-phaseshifted-zvs-full-bridge-dcdc-converter-stmicroelectronics.pdf); Vishay AN847 (https://www.vishay.com/docs/90936/an847.pdf); Microchip APT9804 (https://www.microchip.com/content/dam/mchp/documents/PSDS/ApplicationNotes/ApplicationNotes/APT9804.pdf) — SNIP.
35. "A simple technique to measure the semiconductor switching and conduction losses of inverters at specified chip temperatures" (authors and venue unverified). https://www.researchgate.net/publication/283497682 — SNIP.
36. "A Simple Method to Validate Power Loss in Medium Voltage SiC MOSFETs and Schottky Diodes Operating in a Three-Phase Inverter," *Energies* 13(18):4773, 2020. DOI 10.3390/en13184773 — SNIP.
37. Rossetto et al., 2024, thermal-equilibrium conduction-loss method. https://research.unipd.it/handle/11577/3528981 — SNIP.
38. Tiwari et al., calorimetric vs electrical loss measurement on a 1.2 kV SiC module (about 10 % discrepancy). https://research.chalmers.se/publication/524505/file/524505_Fulltext.pdf — SNIP, unverified.
39. "Opposition Method based test bench for characterization of SiC Dual MOSFET Modules," HAL hal-02905679 (authors and venue unverified). https://hal-univ-tlse3.archives-ouvertes.fr/hal-02905679 — SNIP. Related: M. Chouli, DUMAS report, 2022, https://dumas.ccsd.cnrs.fr/dumas-03609344v1/document — SNIP.
40. Bench design document (doc_tech.txt, ch. 1, §1.2.2–1.2.3), internal, not public.
41. Other sources seen only as snippets: VDE, "In-Circuit Switching Loss Measurement of a Three-Level T-Type Inverter with Heterogeneous Switches," https://www.vde-verlag.de/proceedings-en/566541388.html ; EPFL DPT survey, https://infoscience.epfl.ch/record/293087 ; Nottingham CORE record on common-source inductance, https://core.ac.uk/download/43245444.pdf ; Fraunhofer IZM web page, https://izm.fraunhofer.de/en/abteilungen/system_integrationinterconnectiontechnologies/arbeitsgebiete/measuring-switching-losses-in-wide-bandgap-semiconductors.html ; Wolfspeed forum on voltage scaling, https://forum.wolfspeed.com/discussion/1189/c3m0075120k.


## Not found / uncertain

**Full texts not obtained.** The founding papers [1][2] could not be read (paywall or HAL bot wall). No accuracy numbers, figures or treatment of inductor and capacitor losses from them are available, and it is unknown whether they fit P(f). The same applies to the 2013 MOM papers [3][4][5], the 2017 improvement [7], the SATIE PCIM paper [11] and, most importantly, the ETH 2025 error-chain paper [14]. That last one is the best candidate for an MOM uncertainty budget and should be obtained.

**Missing data and methods.**
- No pre-2002 conference paper or founding Ph.D. thesis was located.
- No opposition-method paper was found that fits P against f and uses slope/4 = Eoff. The bench's regression appears to be its own method.
- No published P(f) curve from an opposition or calorimetric bench showing a peak and a fall-off.
- No published repeatability figure (± W or ± µJ) for any opposition bench, and no published burst-mode opposition protocol.
- No MOM-vs-DPT comparison for Si planar MOSFETs or at ≤ 100 V. All numerical ratios come from SiC at 600 V or above.
- No measured Eoff, soft turn-off loss or Coss-hysteresis data for the IRFP240 or similar 200 V planar Si parts.
- No IRFP240 Qrr at about 3.5 A and low di/dt.
- The IRFP240 Coss(V) (Fig. 5) and Rds_on(T) (Fig. 4) curves were not extracted. Every Qoss, Eoss, I_ZVS and t_v number above is an ESTIMATE from a 400 pF @ 25 V anchor with an assumed V^-0.5 law. The claim that a planar 200 V part reaches about 2× Rds_on at 150 °C is general knowledge, not verified for this part.
- The ESR(f, T) of the bench's 470 µF capacitor and the Litz construction of the 40 µH inductor are unknown, so their loss contributions (0.05–0.3 W; F_R − 1 of a few percent) are ESTIMATES.

**Conflicts between notes.**
- Authorship of the 900 V SiC calorimetric TPEL 2017 paper [18] (Anderson/Kolar vs Anurag/Bhattacharya).
- Affiliation of Nguyen et al. [10][11]: the full-text note gives SATIE (ENS Paris-Saclay/CNAM); another note says Bordeaux/IMS. The full-text reading is preferred.
- Edge current versus phase: the ideal "|i| = Ipk at all edges" result and the "3.5 A unreachable above about 107 kHz" result are reconciled in Q4 as the same formula with a φ ≤ 180° ceiling. Whether the real edge current at 90–100 kHz is below 3.5 A, and in which direction the dead-time compensation pushes it, is an untested INFERENCE that needs scope captures.

**Unverified numbers.** The "0.1 %–few %" accuracy of [2], the Jadli 35 %/41 % figures [19], the Chalmers 10 % discrepancy [38], the Coss-hysteresis ranking between technologies [31], and the constants of the Litz F_R formula [29] all come from snippets or secondary sources.

**Hypotheses, not findings.** All bench-specific attributions are INFERENCE and need targeted checks:
- the Rds_on leakage of about 2 µJ per 0.05 Ω;
- E_dt of about 0.9 µJ per event;
- slope uncertainty of about ±0.7 µJ;
- the gate-limited Eoff of 5–8 µJ;
- the ranking of the causes of the bend and of the September gap.

The checks: a joint (f, Irms²) fit, logged heatsink temperatures, randomised frequency order, and edge-current captures.
