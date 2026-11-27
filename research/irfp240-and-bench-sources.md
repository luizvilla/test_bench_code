# IRFP240 and bench instruments: primary-source facts for the Eoff (opposition-method) campaign

Researched 2026-11-27. Primary sources only (manufacturer datasheets/manuals, the papers themselves). Page numbers are PDF pages unless marked "printed p.". Values read off datasheet graphs are marked **(graph read)** and are good to roughly ±10 %. Anything I calculated is marked **ESTIMATE** and comes with its formula.

## Bottom line for the bench

1. **The IRFP240 datasheets give no Eon/Eoff.** They give only resistive-load switching times at 100 V / 18 A / Rg = 9.1 Ω: tf = 36 ns, td(off) = 45 ns (Vishay p.2). The bench drives the part harder at turn-off: about 3.2 Ω external plus 0.45 Ω driver, down to −5 V (see Q2).
2. **Hard-switching upper bound (ESTIMATE):** Eoff ≈ ½·V·I·(t_rv + t_fi) = ½·60 V·3.5 A·(32…72 ns) ≈ **3.4–7.6 µJ**. The top of that range uses the datasheet's slow 9.1 Ω timings with no capacitive snubbing. **Today's 7–12 µJ (9.3 µJ for 30–70 kHz) is at or above even this pessimistic bound.** September's 4.36 µJ falls inside it.
3. **Physics of this operating point (ESTIMATE):** at 60 V the IRFP240 Coss is large, about 540 pF charge-equivalent per device. At 3.5 A, recharging the two Coss of a leg takes about 2·Qoss/I ≈ 18 ns, comparable to or longer than the channel current fall. The turn-off is therefore largely capacitively snubbed, and the truly dissipated channel energy is likely ≲ 1 µJ. Eoss(60 V) ≈ 0.6 µJ per device, which the ZVS turn-on recovers. The opposition method (MOM) literature agrees: it books Eoss into Eon, not Eoff, while DPT books it into Eoff (Zappulla et al., PCIM 2023, p.3, p.7).
4. **So an Eoff of 9 µJ per switch is not plausible as transistor turn-off loss alone.** The f-proportional remainder very likely contains other losses that the model does not subtract:
   - Litz AC (proximity) loss, which goes as f² per harmonic (Sullivan 1999, eq. 2).
   - Core loss, if the inductor has a core.
   - R_DS(on) self-heating. R_DS(on) rises about +60 % from 25 °C to 100 °C (Vishay Fig. 4), and the two series MOSFETs are most of the 0.42 Ω loop.
   - Dead-time diode term errors and Coss-related losses.
   - Probe/DMM errors, which mostly shift the intercept, not the slope.
5. **The September 4.36 µJ is the more plausible order of magnitude, but still probably an overestimate of true Eoff.** The spread between fit bands, and the flattening or fall above 80 kHz, both say P_remaining(f) is not one straight line. That is a model problem, not instrument noise: the DMM contributes only about ±4 mW on 7 W.
6. **Possible problem in the setup, check it:** the design document says the gate supplies are −5 V / +20 V. If +20 V is referred to the source, V_GS sits at the IRFP240 absolute maximum of ±20 V (Vishay p.1).

---

## Q1. IRFP240 datasheets

**Sources found**
- Vishay Siliconix IRFP240, Doc. 91210, S22-0046 Rev. C, 24-Jan-2021: https://www.vishay.com/docs/91210/irfp240.pdf. The product page https://www.vishay.com/ja/product/91210/ links to it.
- Intersil IRFP240 data sheet, File Number 2087.4, July 1999. This is the manufacturer PDF, found only on a third-party mirror: https://cdn.shopify.com/s/files/1/2132/9029/files/datasheet_1_240.pdf
- **No International Rectifier-branded IRFP240 PDF was found on infineon.com**; it appears only on aggregator sites such as alldatasheet. The Vishay document is the current manufacturer datasheet for the "IRFP240" part number.

**Static**
| Parameter | Value | Conditions | Source |
|---|---|---|---|
| R_DS(on) | max 0.18 Ω (no typ. given) | V_GS = 10 V, I_D = 12 A, Tj = 25 °C, pulsed | Vishay p.2 table |
| R_DS(on) | typ 0.14 Ω, max 0.18 Ω | V_GS = 10 V, I_D = 10 A | Intersil p.2 table |
| R_DS(on) vs I_D | ≈0.12 Ω flat from 0 to ~40 A, nearly identical for V_GS = 10 V and 20 V **(graph read)** | 2 µs pulses | Intersil p.4 Fig. 8 |
| R_DS(on) vs Tj (normalized) | ≈0.98 @20 °C, ≈1.25 @60 °C, ≈1.6 @100 °C, ≈2.0–2.1 @140–150 °C **(graph read)** | I_D = 18 A, V_GS = 10 V | Vishay p.3 Fig. 4; Intersil p.4 Fig. 9 (I_D = 10 A) gives the same shape |
| V_GS max | ±20 V | abs. max | Vishay p.1 |
| V_GS(th) | 2.0–4.0 V | I_D = 250 µA | Vishay p.2 |
| R_thJC / R_thCS / R_thJA | 0.83 max / 0.24 typ / 40 max °C/W | — | Vishay p.2 |

**ESTIMATE (slope of the R_DS(on) curve):** about +0.6…0.8 %/K near 25–60 °C.

**Dynamic (Vishay p.2; Intersil p.2 in brackets)**
- **Capacitances at V_DS = 25 V, f = 1 MHz:** Ciss 1300 pF [1275], Coss 400 pF [500], Crss 130 pF [160].
- **Capacitance vs V_DS (graph read):**
  - Vishay p.3 Fig. 5 only goes to about 50 V. At 50 V: Coss ≈ 240 pF, Crss ≈ 50 pF, Ciss ≈ 1250 pF.
  - Intersil p.5 Fig. 11 goes to 100 V; at 50 V Coss ≈ 200 pF.
  - **ESTIMATE:** Coss(60 V) ≈ 200–220 pF.
- **Gate charge:**
  - Vishay: Qg ≤ 70 nC, Qgs ≤ 13 nC, Qgd ≤ 39 nC at I_D = 18 A, V_DS = 160 V, V_GS = 10 V.
  - Intersil: typ Qg 43, Qgs 10, Qgd 32 nC at 0.8·BVDSS.
  - Miller plateau ≈ 6 V at 18 A (Vishay Fig. 6).
- **Switching times:** td(on) 14 ns, tr 51 ns, td(off) 45 ns, tf 36 ns (typ). Test conditions: V_DD = 100 V, I_D = 18 A, R_g = 9.1 Ω, R_D = 5.4 Ω (**resistive load**), 10 V gate pulse (Vishay p.2, Fig. 10a/b p.4).
  - Intersil gives the same typical values plus max values (21/77/68/54 ns) and states "MOSFET Switching Times are Essentially Independent of Operating Temperature" (p.2).
- **Package inductances:** L_D 5.0 nH, L_S 13 nH (Vishay p.2).

**Body diode**
- V_SD ≤ 2.0 V at I_S = 20 A (Vishay) or 18 A (Intersil), Tj = 25 °C.
- **Graph read at 3.5 A:** V_SD ≈ 0.8 V at 25 °C and ≈ 0.6 V at 150 °C (Vishay p.4 Fig. 7; Intersil p.5 Fig. 13).
- trr typ 300 / max 610 ns; Qrr typ 3.4 / max 7.1 µC (I_F = 18 A, dI/dt = 100 A/µs) (Vishay p.2). Intersil: trr 250 ns, Qrr 2.6 µC typ.

**Eon/Eoff:** neither datasheet gives switching energies (checked every table and figure in Vishay pp.1–4 and Intersil pp.1–6).

**ESTIMATES at 60 V / 3.5 A (my calculations, not datasheet values)**
- **Coss integration:** from Vishay Fig. 5, digitized at 0–50 V and extrapolated linearly to 215 pF at 60 V (uncertainty about ±30 %):
  - Qoss(0→60 V) = ∫Coss dV ≈ **32 nC**, so Co(tr) ≈ 540 pF.
  - **Eoss(60 V)** = ∫Coss·V dV ≈ **0.6 µJ per device**, so Co(er) ≈ 340 pF.
  - Eqoss = V·Qoss − Eoss ≈ 1.3 µJ. This term is relevant only for hard turn-on.
  - Qgd(0→60 V) = ∫Crss dV ≈ 12.5 nC.
  - These are small-signal 1 MHz curves; large-signal Coss may differ.
- **ZVS transition time:** t ≈ 2·Qoss/I_L = 2·32 nC / 3.5 A ≈ **18 ns**, much less than the 300 ns dead time, so full ZVS is expected at 3.5 A.
- **Hard-switching (no snubbing) bound:** Eoff ≈ ½·V_DS·I_D·(t_rv + t_fi).
  - With t_fi = tf(datasheet) = 36 ns and t_rv ≈ t_fi: ½·60·3.5·72 ns ≈ **7.6 µJ**.
  - With both times halved for the bench's ~3.7 Ω turn-off path: ≈ **3.4 µJ**.
  - The datasheet times are resistive-load values at 18 A and 9.1 Ω, so this scaling is crude. To first order, the gate-discharge-limited times scale with R_g,total/(V_plateau − V_off).
- **Capacitively snubbed turn-off (classic linear-current-fall model):** E ≈ I²·t_fi²/(24·C).
  - C = 2·Co(tr) ≈ 1.1 nF (two devices in the leg).
  - t_fi = 10–36 ns gives **0.05–0.6 µJ**.
  - In this regime most of the ½·V·I·t "loss" is Coss charging, recovered at the next ZVS turn-on.
- **Dependence on R_g/driver:** in the hard-switching bound, Eoff scales roughly linearly with R_g,total. In the snubbed regime it scales with t_fi². So the true loss is very sensitive to the driver, and the estimate spans more than an order of magnitude.
- **Dead-time diode energy per transition:** E_dt ≈ V_SD·I·(t_dead − td(off) − t_transition) ≈ 0.8·3.5·(300 − 45 − 18) ns ≈ **0.66 µJ**.
  - A ±25 % uncertainty on V_SD (25 °C vs hot) shifts the fitted Eoff by about ±0.2 µJ.

**What the literature says about Coss, ZVS and Eoff**
- Zappulla, Cougo, Andrade, Morais, "Accurate Switching Energy Measurement of Wide Band-Gap Semiconductors at Low Current", PCIM Europe 2023, DOI 10.30420/566091292 (https://www.vde-verlag.de/proceedings-en/566091292.html):
  - **On DPT:** "the energy Eoss to charge Coss is seen as a parcel of loss dissipated during turn-off, and not at turn-on", which overestimates losses in ZVS topologies "proportional to the switching frequency" (p.3).
  - **On MOM:** it "measures the losses already considering the correct assignment of the term Eoss on Eon energies instead of Eoff" (p.4).
  - Also on MOM: it includes the dead-time body-diode energy E_dt, which is proportional to f (p.4).
  - Below a current limit i_L(limZVS), which is inversely proportional to dead time, partial ZVS occurs. The energy then still "is measured as a turn-off energy" although it is dissipated at the complementary device's turn-on (p.4).
  - MOM devices and bench "are subject to temperature variation", which changes R_DS(on), so losses "have to be compensated as a function of their temperatures" (p.4).
  - At low current, DPT turn-off energies were several times the MOM ones: 6.8× at 9 A (p.7).
- Rothmund, Bortis, Kolar, "Accurate Transient Calorimetric Measurement of Soft-Switching Losses of 10kV SiC MOSFETs", PEDG 2016 (https://www.research-collection.ethz.ch/handle/20.500.11850/120764):
  - Electrical soft-switching loss measurement is "very sensitive to … probe skew and limited measurement accuracy".
  - Soft-switching losses are "not negligible".
  - Calorimetric methods must subtract conduction losses computed from an R_DS(on) that depends on current and chip temperature (p.1).
  - Device and voltage class are very different from the IRFP240, so treat this as methodology only.
- Kasper, Burkart, Deboy, Kolar, "ZVS of power MOSFETs revisited", IEEE TPEL 31(12), 2016, DOI 10.1109/TPEL.2016.2574998: cited by Zappulla [8] for Coss-related ZVS losses. **Not read** (no open copy found).

## Q2. Gate drive: 1ED3122MC12H on EVAL-1ED3122Mx12H

**Sources**
- Infineon AN2019-22 "EVAL-1ED3122Mx12H Evaluation board description", v1.10, 2024-09-05: https://www.infineon.cn/assets/row/public/documents/24/42/infineon-eval-1ed3122mx12h-applicationnotes-en.pdf
- Infineon datasheet "EiceDRIVER 1ED31xxMC12H Compact", v1.20, 2025-08-08: https://www.infineon.com/assets/row/public/documents/24/49/infineon-1ed31xxmc12h-1ed-x3-compact-datasheet-en.pdf

**Board gate network** (AN2019-22 Fig. 2 schematic p.7; BOM Table 4 pp.11–12)
- Driver OUT (pin 7) → **R5 = 10 Ω** (1 %, 1206) → gate, in both directions.
- In parallel with R5: **R3 = 4.7 Ω in series with diode D1 (ES2AA-13-F)**. The anode is on the gate side, so this branch conducts gate → OUT, i.e. **only at turn-off**. The low side is the same: R13 = 10 Ω, R9 = 4.7 Ω, D2.
- Driver CLAMP pin 6 goes directly to the gate ("AS SHORT AS POSSIBLE"). C5/C12 (gate–source) are not fitted.
- The BOM lists U2, U3, U4 = 1ED3122MC12H.

**Driver** (datasheet Table 8 p.14, Table 10 p.15; all at V_CC2 = 15 V)
- Peak output current: I_OUT,H typ **10.0 A** (min 4.0), I_OUT,L typ **9.0 A** (min 4.0).
- Output on-resistance: R_DSON,H typ 0.55 Ω (0.30–0.85); R_DSON,L typ 0.45 Ω (0.30–0.65).
- Miller clamp: 3.0 A typ, R_DSON,CLP 0.55 Ω. It engages when CLAMP − V_EE2 < V_CLAMP = 2.0 V typ (1.6–2.4 V).
- Propagation delay: t_PDON / t_PDOFF 80 / 90 / 100 ns (min/typ/max), C_LOAD = 100 pF. Distortion ±5 ns; part-to-part ≤ 7 ns (Table 10, p.15).
- Rise/fall time: ≤ 15 ns at 100 pF, ≤ 30 ns at 1 nF (p.15–16).
- V_CC2 operating range on the board: 12–30 V overall (V_CC2 to V_EE2); positive rail to GND2 abs. max 25 V (AN2019-22 Tables 1–2, pp.3–4).

**Gate resistance the IRFP240 sees (ESTIMATE from the above)**
- **Turn-on:** R_DSON,H + R5 ≈ 0.55 + 10 ≈ **10.6 Ω** plus the MOSFET's internal gate resistance. Turn-on is ZVS here, so it hardly matters for loss.
- **Turn-off:** R_DSON,L + (R5 ∥ (R3 + D1)) ≈ 0.45 + 3.2 ≈ **3.7 Ω** plus internal R_g, while D1 is forward-biased (above about one diode drop). Below that, the 10 Ω path takes over. Once the gate is within 2 V of V_EE2, the clamp (0.55 Ω) holds it.
- **Internal gate resistance:** not specified in the Vishay or Intersil datasheet.
- **Drive voltage swing:** with −5 V off, the turn-off drive is (V_plateau + 5 V) rather than V_plateau as in the datasheet's 0/10 V test with 9.1 Ω. Expect turn-off to be markedly faster than the datasheet's td(off)/tf.

**Board notes relevant to the loss balance**
- **Current-sense shunt R19 = 3 mΩ** (Bourns CRE2512) sits between the low-side source and HV_GND, in the power path (p.7 Fig. 2; p.12 BOM). It is about 0.7 % of a 0.42 Ω loop.
- **C4 = 0.25 µF / 900 V CeraLink** across V-HV to HV_GND on the board (p.7; p.11 BOM).
- "This board is best suited for so-called double-pulse testing. However, it requires additional considerations on thermal and power load for continuous operation" (p.2).
- Table 1 lists f_sw max **100 kHz** for continuous operation, with "careful consideration of power dissipation required" (p.3). The campaign's top frequency is at that limit.
- **Bench design document:** it says the gate supplies (Murata MGJ2D052005SC) provide "−5 Vdc/+20 Vdc" (doc_tech p.15, §4.3). If +20 V is V_CC2 − GND2 (the MOSFET source), then V_GS(on) ≈ 20 V = the IRFP240 abs. max (Vishay p.1). **Verify.**

## Q3. MICSIG CP2100B current probe

**Sources**
- Micsig "CP2100 Series AC/DC Current Probe User Manual" (official site): https://www.micsig.com/uploads/MicsigCurrentProbeUserManual_1653630595.pdf (p.1 spec table, p.2 figures F1–F4).
- Brochure, version 241206: https://www.micsig.com/uploads/Low-Frequency-AC&DC-Current-Probe-CP2100-Series-Brochure-Micsig-EN.pdf

**Specs (official manual p.1)**
- Bandwidth DC–2.5 MHz; rise time ≤ 140 ns.
  - An older v1.1 manual on a reseller mirror says DC–2 MHz: https://evision-webshop.de/media/07/b1/f0/1668170308/CP2100_Current_Probe_User_Manual.pdf, p.6.
  - Another copy says ≤ 175 ns: https://spegroup.ru/stati/micsig_cp2100-user-manual_en.pdf, p.4.
- Ranges and sensitivity: 10 A (0.1 V/A) and 100 A (0.01 V/A).
- Measuring range: 50 mA–10 A pk on the 10 A range.
- **DC accuracy (typical only, no guaranteed spec): 3 % ± 50 mA on the 10 A range**; 4 % ± 50 mA on the 100 A range from 0.5 to 40 A pk.
- Signal delay < 150 ns (10 A range); the brochure says 100 ns.
- **Zero drift:** no numerical spec. The manual has only auto/manual zero and the warning that "the external magnetic field may have a slight influence on the DC zero position, do not move it in a large range after zero adjustment" (p.1–2 instructions).
- **F3 (CP2100B frequency response):** flat (0 dB) to about 1 MHz, −3 dB near 3 MHz (graph read, p.2).
- **F1 (derating):** 100 A max up to about 150 kHz (graph read, p.2).
- **F4 (DC linearity):** specification line −4 % up to about 40 A on the 0.01 V/A range (p.2).

**Consequences (ESTIMATES)**
- **Response at 10–100 kHz:** the triangle's harmonics that matter for RMS (n ≤ 9 at 100 kHz, i.e. < 1 MHz) are inside the flat band, so there is no frequency-dependent gain error across the campaign. Switching ringing (typically tens of MHz) is attenuated by the probe. Its RMS contribution is negligible next to 2 A RMS.
- **Probe delay (< 150 ns):** irrelevant to Irms/AMPL. It matters only if v·i is integrated (deskew).
- **Gain error:** ±3 % gain changes I_rms² by ±6 %. For a 3.5 A pk triangle, I_rms = I_pk/√3 ≈ 2.02 A. Conduction loss R·I_rms² ≈ 0.42·4.08 ≈ 1.7 W, so the error is **±0.10 W**.
  - At constant I_pk across frequencies, this shifts the P_remaining intercept, not its slope.
  - It biases Eoff only if the probe-derived current set-point or the subtraction changes with frequency.
- **Offset (±50 mA):** about ±1.4 % of a 3.5 A peak reading. In RMS it adds in quadrature (≈ +0.6 mA on 2 A, negligible), unless the scope takes RMS of a signal with an offset that drifts between runs.
- **"AMPL" on a ringing triangle:** on Siglent scopes AMPL is normally Top − Base (histogram levels), which is ill-defined for a triangle. **I could not retrieve the SDS2000X Plus manual to confirm the definition** (official URL returned 404). Treat AMPL as a peak-to-peak-like quantity of uncertain definition, and prefer Max/Min or a computed I_pk = V·t/L cross-check.

## Q4. Siglent SDM3065X accuracy and P_in uncertainty

**Source**
- SDM3065X Datasheet E03A: https://siglentna.com/download/38118 (DC table PDF p.5 / printed p.2; noise adder PDF p.6 / printed p.3; shunts PDF p.12–13).
- Specs assume a 90-minute warm-up and 100 NPLC. Below 100 NPLC, add the "RMS Noise Adder".

**1-year accuracy, T_CAL ± 5 °C, ±(% reading + % range)**
- **DCV, 200 V range: 0.0050 + 0.0005.** At 60 V: ±(3.0 mV + 1.0 mV) = **±4 mV (±0.007 %)**.
- **DCI, 200 mA range: 0.050 + 0.002, burden < 0.7 V, 1 Ω shunt.** At ~117 mA (7 W / 60 V): ±(58 µA + 4 µA) = **±62 µA (±0.053 %)**.
  - The 2 A range (0.100 + 0.012, 10 mΩ shunt) would give ±(117 + 240) µA = ±0.3 %.
- **Noise adder** on the 200 mA DCI range (% of range): 0.0002 at 1 NPLC, 0.0008 at 0.05 NPLC, i.e. 0.4–1.6 µA. Negligible.
- **Temperature coefficient** outside T_CAL ± 5 °C: DCI 0.0020 + 0.0001 %/°C.
- **Burden:** about 0.12 V across the 1 Ω shunt at 117 mA. If bus voltage is sensed upstream of the ammeter, the meters see a 0.12 V (0.2 %) difference. Wire the voltmeter on the board side.

**ESTIMATE:** u(P_in)/P_in ≈ √(0.053² + 0.007²) % ≈ 0.054 %, i.e. **±4 mW on 7 W**.
- At 50 kHz, 4·Eoff·f with Eoff = 9.3 µJ ≈ 1.9 W, so ±4 mW is about 0.2 %.
- Gain errors are common to all frequency points and scale the slope by < 0.06 %. **The DMMs are not a significant contributor to the Eoff uncertainty.**
- One caveat: I_avg·V_avg equals the true average power only if the ripple at the meter is small. A 470 µF bus capacitor downstream of the meters ensures that.

## Q5. The two cited public sources

**"Application of the Double Source Switching Test to GaN HEMTs"**
- Bade, Alam, Morel, Planson, EPE'23 ECCE Europe, 4 Sept 2023.
- HAL hal-04225311 (https://hal.science/hal-04225311; file https://hal.science/hal-04225311/file/DSTxDPT_final.pdf); IEEE Xplore 10264519 (https://ieeexplore.ieee.org/document/10264519/).
- **The full text could not be retrieved** (HAL serves a bot-protection page to automated clients). The abstract, via the HAL API record, says:
  - The DST uses an auxiliary switch to short-circuit the DUT while on standby, to control the duration of drain–source static stress.
  - Its purpose is reliability/current-collapse studies of GaN HEMTs.
  - It reduced current collapse in p-GaN devices.
- **It is a reliability/robustness test circuit, not a switching-loss method.** The bench document uses its double-pulse schematic figure only (doc_tech §1.2.1, Fig. 1.2). Nothing on Eoff definition, deskew or parasitics could be confirmed from the abstract.

**Infineon "Double Pulse Testing"**
- Best match: Levett, Zheng, Frank (Infineon), "Double Pulse Testing: The How, What and Why", Bodo's Power Systems, April 2020, printed pp.30–35 (5-page PDF), hosted by Infineon: https://community.infineon.com/gfawx74859/attachments/gfawx74859/cnmosfet/18/1/Infineon-Double_pulse_testing-Bodos_power_systems-Article-v01_00-EN.pdf
- Its Fig. 1 (T1/T2/T3 current waveform) matches doc_tech Fig. 1.3.
- **Datasheet vs real design:** "although the data sheet is a good starting point for switch loss estimation, typically a design will differ from the operating conditions used to derive the data sheet values … differences, for example in the gate driver and bus inductance, will produce different switching loss energies" (PDF p.4 / printed p.34).
- **Probes:** keep the voltage-probe loop small, add common-mode impedance with a ferrite, use high-CMRR differential probes for non-ground-referenced nodes (PDF p.2 / printed p.32, Figs. 4–5).
- **Current sensing:** insert the current sensor without adding much loop inductance. Pearson, Rogowski (15–30 MHz, "any delay skew can be compensated for with an oscilloscope") or shunts (PDF pp.2–3 / printed pp.32–33).
- **Inductor choice:** limit di/dt so switching times are 10–200 µs, avoid > ~5 % bus dip, and avoid chip heating of "more than a few °C" (PDF p.1 / printed p.30).
- **No explicit Eoff integration-limit definition** is given in the article.
- **No standalone Infineon application note titled "Double Pulse Testing" was found.**

**Adrien Colomb presentation** ("Instrumentation et…", doc_tech Fig. 1.4): **not found publicly**; probably internal.

## Q6. Effects the model does not subtract

**(a) Litz-wire AC resistance (and core loss)**
- Source: Sullivan, "Optimal Choice for Number of Strands in a Litz-Wire Transformer Winding", IEEE TPEL 14(2), March 1999, pp.283–291 (copy: https://cms.fi.uba.ar/uploads/Sullivan_Optimal_choice_for_number_of_strands_in_a_litz_wire_transformer_winding_PELS_1999_26877be9ec.pdf).
- Winding loss is P = F_r·R_dc·I_rms² (eq. 1, p.284).
- For strands much smaller than a skin depth: F_r ≈ 1 + (π·ω)²·n²·N²·d_c⁶·k / (768·ρ_c²·b_c²) (eq. 2, p.284). So the excess loss grows **∝ ω²** at each harmonic.
- For an inductor, "the field in the winding area depends on the gapping configuration, and this analysis is not directly applicable" (p.284).
- **ESTIMATE for this bench:** the current is pure AC (a triangle, I_n ∝ 1/n²). Harmonic n contributes ∝ (n·f)²·I_n², so the extra winding loss ∝ f²·Σ1/n², i.e. **∝ f²**.
  - It is not subtracted when only R_dc (inside the 0.42 Ω) is used. It adds positive curvature, which inflates the slope more in high-f fit bands.
  - If the 40 µH inductor has a magnetic core, core loss at fixed I_pk rises as f^α with α > 1 (Steinmetz; not sourced here), with the same effect.
  - Neither effect explains a *fall* of P_remaining above 80 kHz.
- No manufacturer data for the bench's specific Litz inductor (strand count, diameter, core) is in the design document, so F_r cannot be computed.

**(b) R_DS(on) temperature dependence**
- Vishay Fig. 4 (p.3) and Intersil Fig. 9 (p.4): normalized R_DS(on) ≈ 1.0 at 25 °C, 1.25 at 60 °C, 1.6 at 100 °C (graph read).
- Intersil Fig. 8 (p.4): R_DS(on) ≈ 0.12 Ω at the bench's currents, about the same for V_GS = 10 V or 20 V.
- **ESTIMATE:**
  - At any instant the load current flows through one MOSFET per leg, so 2·R_DS(on) ≈ 0.24–0.36 Ω of the 0.42 Ω loop is temperature dependent.
  - Per-device dissipation ≈ R_DS(on)·I_rms²/2 + E_sw·f ≈ 0.25 W + (up to ~0.9 W at 100 kHz).
  - With R_thJA = 40 K/W (no heatsink, Vishay p.2), ΔTj could reach about 45 K, i.e. R_DS(on) +35 %. With a heatsink (R_thJC 0.83 + R_thCS 0.24 + sink), ΔTj is a few K.
  - If Tj rises with f, the conduction loss rises with f and **appears as a spurious slope**. Example: a +10 K rise between 10 and 100 kHz gives ΔP ≈ 0.08 × ~1 W ≈ 0.08 W, about **+0.2 µJ** on Eoff.
  - Run-to-run ambient/thermal differences shift the intercept.
- Zappulla et al. (PCIM 2023, p.4) explicitly require temperature compensation of R_DS(on) in the opposition method.
- Body-diode V_SD also falls with temperature, from ~0.8 V to ~0.6 V at 3.5 A (Vishay Fig. 7).

**Inconsistency in the bench design document:**
- Hardware list (doc_tech p.15): "inductance de charge … 40 µH".
- JSON config example (doc_tech §5.5, "TotalR": 0.59, "InductorL": 50): 0.59 Ω and 50 µH.
- The campaign model uses 0.42 Ω / 40 µH. If the scripts' I_rms or I_pk prediction uses L, a 25 % L error changes the predicted current. If the conduction subtraction uses 0.59 Ω, it subtracts 40 % more than 0.42 Ω.

## Not found / uncertain

- **Original International Rectifier IRFP240 datasheet:** not found on infineon.com (aggregators only). The Intersil 1999 PDF was read from a third-party mirror.
- **IRFP240 internal gate resistance, Eon/Eoff, and Coss above 50 V (Vishay):** not published. The Coss(60 V) and Eoss values above are extrapolated estimates.
- **"Application of the Double Source Switching Test to GaN HEMTs":** full text not retrievable (bot protection). Only the abstract was read.
- **Kasper et al. "ZVS of power MOSFETs revisited":** not read.
- **Adrien Colomb presentation:** not found; probably not public.
- **CP2100B:** no zero-drift, temperature or noise spec exists in Micsig's documents. Rise time is 140 ns or 175 ns depending on manual version, bandwidth 2 or 2.5 MHz depending on version. Accuracy is "typical" only.
- **SDS2104X Plus "AMPL" definition:** not verified (manual URL 404).
- **Bus capacitor:** the 470 µF part number and voltage are unspecified in the design document ("470 uF / xxV", doc_tech §4.2), so the assumed 125 mΩ ESR and its frequency dependence cannot be checked against a datasheet.
- **Gate supply:** whether "+20 V" in the design document is referred to the MOSFET source (V_GS = +20 V, at abs. max) is not stated.
- **All Eoff/Eoss/timing numbers marked ESTIMATE** are first-order calculations from small-signal datasheet curves. Real values depend strongly on R_g,int, layout inductance (L_S = 13 nH internal alone) and large-signal Coss.
