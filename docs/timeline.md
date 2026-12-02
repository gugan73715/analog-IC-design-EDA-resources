# Analog IC Design Study Timeline

Book: Razavi, *Design of Analog CMOS Integrated Circuits* (2nd Edition)
Simulator/PDK: SKY130 (xschem, ngspice, Magic/KLayout)

## Pace and Rules

- Realistic pace: 6 to 8 hours per week (reading + end-of-chapter problems + SKY130 sims).
- Core spine target: 31 weeks (~7 months, including built-in buffer/review weeks).
- Buffer / review week every 6 weeks (Wk 7, 13, 19, 25, 31, 37): use it to catch up on any delayed sims/problems, or review weak spots if you are on track. If you still slip past a buffer week, shift the schedule instead of skipping problems or sims.
- Don't move past Ch 2 until the small-signal model (2.4.3) is crystal clear. Like as clear as ohms law.
- Don't get stuck in Ch 8's advanced sections (8.6 to 8.9) on the first pass.
- Start layout (Ch 19) early in parallel instead of saving it for the end.

---

## Progress Tracker

- **Start Date:** `2026-12-02` (Wk 1 ends Sunday `2026-12-06`, all weeks run Mon to Sun after that)
- **Status tags:** `Not Started` | `On Track` | `Behind` | `Done`
- **Delay column:** `0` if on time, `+Xd` / `+Xw` if delayed, `-Xd` if ahead. If a section slips, leave the original Target Finish as-is (so you see real drift) or note the shifted target in Notes.

| Section | Planned | Target Finish | Actual Finish | Delay | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Setup + Ch 1 (skim) + Ch 18 | Wk 1 | 2026-12-06 | | | On Track | |
| Ch 2: Basic MOS Physics | Wk 2 to 4 | 2026-12-27 | | | Not Started | |
| Ch 3 (Part 1): CS + Source Follower | Wk 5 to 6 | 2027-01-10 | | | Not Started | |
| **Buffer / Review 1** | Wk 7 | 2027-01-17 | | | Not Started | Catch up + small-signal drill |
| Ch 3 (Part 2): CG + Cascode | Wk 8 to 9 | 2027-01-31 | | | Not Started | |
| Ch 4: Diff Amps | Wk 10 to 12 | 2027-02-21 | | | Not Started | |
| **Buffer / Review 2** | Wk 13 | 2027-02-28 | | | Not Started | Catch up + Ch 3/4 review |
| Ch 5: Current Mirrors + Biasing | Wk 14 to 16 | 2027-03-21 | | | Not Started | |
| Ch 19: First Layout (Mirror/Diff Pair) | Wk 14 to 16 | 2027-03-21 | | | Not Started | Parallel |
| Ch 6: Frequency Response | Wk 17 to 18 | 2027-04-04 | | | Not Started | |
| **Buffer / Review 3** | Wk 19 | 2027-04-11 | | | Not Started | Catch up + finish first layout |
| Ch 8: Feedback (8.1 to 8.5) | Wk 20 to 21 | 2027-04-25 | | | Not Started | |
| Ch 9: Op Amps | Wk 22 to 24 | 2027-05-16 | | | Not Started | |
| **Buffer / Review 4** | Wk 25 | 2027-05-23 | | | Not Started | Catch up + op-amp sim review |
| Ch 10: Stability + Compensation | Wk 26 to 27 | 2027-06-06 | | | Not Started | |
| Ch 11: Design Studies + Op-Amp Layout | Wk 28 to 30 | 2027-06-27 | | | Not Started | |
| **Buffer / Review 5 (Spine Wrap-Up)** | Wk 31 | 2027-07-04 | | | Not Started | PEX/corners polish + review |
| Ch 7: Noise | Wk 32 to 33 | 2027-07-18 | | | Not Started | Second tier |
| Ch 12: Bandgap + Layout | Wk 34 to 36 | 2027-08-08 | | | Not Started | Second tier |
| **Buffer / Review 6 (Tier 2 Wrap-Up)** | Wk 37 | 2027-08-15 | | | Not Started | Review + pick next track |
| Situational (Ch 13/14/15/16/17) | Wk 38+ | 2027-08-16+ | | | Not Started | Pick by interest |

---
The core spine (do these in order, these are non-negotiable)

These chapters build on each other and form the actual foundation. Do them thoroughly, with the problems and with SKY130 simulations:

Ch 2: Basic MOS Device Physics. The whole book rests on this. Master the I/V characteristics, transconductance, and especially the small-signal model (2.4.3). Don't move on until the small-signal model is second nature. This is your new "Ohm's law."
Ch 3: Single-Stage Amplifiers. The heart of analog. Common-source, source follower, common-gate, cascode. Every complex circuit is built from these. Spend real time here.
Ch 4: Differential Amplifiers. The diff pair is in every op-amp. Core.
Ch 5: Current Mirrors and Biasing. The other universal building block. Core.
Ch 6: Frequency Response. Poles/zeros, Miller effect. You need this for everything dynamic and for stability. Core.
Ch 8: Feedback. Essential, but see the honest note below on how to handle it.
Ch 9: Op Amps. This is where it all comes together into a real design. Core target.
Ch 10: Stability and Frequency Compensation. Inseparable from op-amp design. Core.

That spine (2, 3, 4, 5, 6, 8, 9, 10) is the real "analog IC fundamentals" and should be your primary focus. If you did only these well, you'd have the core competency.

Handle feedback (Ch 8) strategically

Ch 8 is essential but it's long and has many advanced sub-methods (Bode's analysis, Middlebrook, Blackman, return-ratio subtleties, 8.6-8.9). On a timeline: do 8.1-8.5 thoroughly (the concepts, topologies, loading, two-port models), and treat 8.6-8.9 as reference/skim on first pass. Those advanced loop-gain methods are important eventually but you don't need to master all of them before moving to op-amps. Come back to them later. Don't let Ch 8's appendices stall your momentum.

Insert this early, out of order: Ch 11 (Design Studies)

Ch 11: Nanometer Design Studies has the gm/Id-style design procedures and worked op-amp examples (telescopic, two-stage). Once you've done Ch 9-10, jump to the relevant parts of Ch 11 to see how design is actually done (sizing via gm/Id, real examples). This is high-ROI because it connects theory to the actual design workflow, and it pairs perfectly with simulating on SKY130. Don't save it for last; use it right after op-amps/stability as the "now do it for real" chapter.

Second tier (important, but after the spine)
Ch 7: Noise. Genuinely important for analog (and for your BioNode-style low-signal work), but you can do the spine first and come to it when you need it. Medium priority, do it after Ch 9-10 unless noise is central to a project you're doing.
Ch 12: Bandgap References. The canonical "matching and ratios" circuit and a great design exercise. Good target after op-amps.
Ch 19: Layout and Packaging. Read this when you start doing layout on SKY130 (which should be early-ish, in parallel). Analog layout (matching, multifinger, symmetry) is make-or-break, so pair Ch 19 with your first real layout, not at the very end.
Lower priority / situational (don't let these block you)
Ch 13 Switched-Capacitor, Ch 14 Nonlinearity/Mismatch, Ch 15 Oscillators, Ch 16 PLLs: these are important subfields but they're applications built on the spine. Do them selectively based on what you want to build or where you're heading. For an RF lean, Ch 15 (oscillators, LC/VCO) and Ch 16 (PLLs) matter, but only after the spine. Don't grind through all of them linearly; pick by interest/relevance.
Ch 17 Short-Channel Effects & Device Models, Ch 18 CMOS Processing: read Ch 18 (processing) once, lightly, for the fab mental model (it answers your earlier wafer/fabrication questions), it's good context but not something to study hard. Ch 17 (short-channel, BSIM) is reference material; understand it conceptually, don't memorize it. These are "know it exists, read once" not "master."
Ch 1: skim, it's motivation.
The honest recommended path, condensed

Primary (in order, thorough + simulate): 2 → 3 → 4 → 5 → 6 → 8 (just 8.1-8.5) → 9 → 10 → relevant parts of 11.
Pair alongside: Ch 19 when you start layout; Ch 18 read once early for fab context.
Then, by priority/interest: 7 (noise), 12 (bandgap), then 13/14/15/16/17 selectively based on where you're going (RF → 15, 16).
## Phase 0: Setup and Context (Week 1)

- [ ] **Week 1: SKY130 setup + Ch 1 (skim) + Ch 18 (light read)**
  - Get SKY130 PDK, xschem, and ngspice running with a basic testbench.
  - **Ch 1:** Skim for motivation.
  - **Ch 18 (CMOS Processing):** Read once, lightly, for the fab mental model. Don't grind it.

---

## Phase 1: The Core Spine (Weeks 2 to 31)

Do these in order. Thorough reading, problems, and SKY130 simulations for every chapter (6 to 8 hrs/week, with a buffer/review week every 6 weeks).

- [ ] **Weeks 2 to 4: Ch 2, Basic MOS Device Physics**
  - Focus: I/V characteristics, transconductance (gm), output resistance (ro), body effect, and especially the small-signal model (2.4.3). This is your new "Ohm's law."
  - SKY130 sim: NMOS and PMOS Id-Vds and Id-Vgs sweeps, extract Vth, gm, ro, and plot gm/Id.

- [ ] **Weeks 5 to 6: Ch 3 (Part 1), Common-Source and Source Follower**
  - Focus: Common-source stages (resistive, diode-connected, current-source loads, source degeneration) and source follower.
  - SKY130 sim: DC bias point, small-signal gain, output swing, and Rout for CS and SF topologies.

- [ ] **Week 7: Buffer / Review 1**
  - Catch up on any leftover Ch 2 or Ch 3 (Part 1) problems/sims. If on track, re-drill small-signal analysis until it is automatic.

- [ ] **Weeks 8 to 9: Ch 3 (Part 2), Common-Gate and Cascode**
  - Focus: Common-gate, telescopic/folded cascode basics, active loads. Every bigger analog block builds on Ch 3.
  - SKY130 sim: CG and cascode gain, Rout boost, and headroom/swing tradeoffs.

- [ ] **Weeks 10 to 12: Ch 4, Differential Amplifiers**
  - Focus: Diff pair, small-signal differential/common-mode response, active-load diff pair.
  - SKY130 sim: Diff pair DC transfer curve, differential gain, and CMRR.

- [ ] **Week 13: Buffer / Review 2**
  - Catch up on Ch 3/4 problems or sims. If on track, review single-stage + diff pair hand calculations vs SKY130 results.

- [ ] **Weeks 14 to 16: Ch 5, Current Mirrors and Biasing**
  - Focus: Basic, cascode, and active current mirrors.
  - SKY130 sim: Mirror matching, minimum headroom/compliance voltage, and output resistance.
  - *Parallel layout start:* Read **Ch 19 (Layout and Packaging)** sections on matching, multifinger devices, and symmetry, and do your first SKY130 layout (current mirror or diff pair) with DRC/LVS.

- [ ] **Weeks 17 to 18: Ch 6, Frequency Response**
  - Focus: Poles, zeros, Miller effect, and high-frequency behavior of single-stage and diff amps.
  - SKY130 sim: AC sweeps (Bode plots), -3 dB bandwidth, and verify Miller capacitance scaling.

- [ ] **Week 19: Buffer / Review 3**
  - Catch up on Ch 6 or finish DRC/LVS on your first mirror/diff pair layout.

- [ ] **Weeks 20 to 21: Ch 8, Feedback (8.1 to 8.5 only)**
  - Focus: Do **8.1 to 8.5** thoroughly (concepts, topologies, loading, two-port models).
  - Skip for now: Treat **8.6 to 8.9** (Bode, Middlebrook, Blackman, return-ratio subtleties) as reference/skim on the first pass so you keep momentum. Come back later.
  - SKY130 sim: Simple closed-loop amp checking closed-loop gain, loading, and input/output impedance.

- [ ] **Weeks 22 to 24: Ch 9, Op Amps**
  - Focus: Telescopic, folded cascode, and two-stage op-amps, slew rate, CMRR, PSRR. Where everything comes together.
  - SKY130 sim: Open-loop DC, AC, and transient characterization of a two-stage or telescopic op-amp.

- [ ] **Week 25: Buffer / Review 4**
  - Catch up on Ch 8/9 and make sure your open-loop op-amp testbench is clean before compensation.

- [ ] **Weeks 26 to 27: Ch 10, Stability and Frequency Compensation**
  - Focus: Phase margin, Miller compensation, nulling resistor, multipole stability. Inseparable from Ch 9.
  - SKY130 sim: Loop-gain AC stability sim, tune phase margin (>= 60 deg), verify unity-gain step response.

- [ ] **Weeks 28 to 30: Ch 11, Nanometer Design Studies (inserted early)**
  - Focus: Relevant parts of Ch 11 right after Ch 9 and 10: gm/Id sizing procedures and worked telescopic / two-stage op-amp examples. Connect theory to real design.
  - SKY130 project: Size a real two-stage or telescopic op-amp to spec using gm/Id, verify across corners, and lay it out using **Ch 19** principles (DRC, LVS, post-layout sim).

- [ ] **Week 31: Buffer / Review 5 (Core Spine Wrap-Up)**
  - Finish op-amp PEX/corner checks, clean up notes/repo, and review any shaky spine topics before moving to Second Tier.

---

## Parallel Track: Layout (Ch 19)

Don't leave layout for the end. Pair **Ch 19 (Layout and Packaging)** with real SKY130 builds:

- **Weeks 14 to 16:** First layout (current mirror + diff pair) focusing on multifinger transistors, symmetry, and matching.
- **Weeks 28 to 30:** Full op-amp layout + parasitic extraction (PEX) to see how layout affects gain and phase margin.
- **Weeks 34 to 36:** Bandgap layout focused on ratio matching.

---

## Phase 2: Second Tier (Weeks 32 to 37)

Important topics to hit right after the core spine.

- [ ] **Weeks 32 to 33: Ch 7, Noise**
  - Focus: Thermal and flicker noise, input-referred noise in single-stage amps and diff pairs. Directly relevant for BioNode-style low-signal work.
  - SKY130 sim: `.noise` analysis on a low-noise front-end stage, compare hand calc vs sim.

- [ ] **Weeks 34 to 36: Ch 12, Bandgap References**
  - Focus: The classic matching-and-ratios circuit (PTAT/CTAT, startup, curvature). Great design exercise after op-amps.
  - SKY130 sim: Temperature sweep (-40 C to 125 C), supply sensitivity, startup transient, and matching layout.

- [ ] **Week 37: Buffer / Review 6 (Second Tier Wrap-Up)**
  - Catch up on Ch 7/12 sims/layout and decide which situational track to take next.

---

## Phase 3: Situational / Pick by Interest (Week 38+)

Don't grind these linearly. Pick what matches what you want to build next (plan 3 to 4 weeks per chapter at 6 to 8 hrs/week, keeping a buffer/review week every 6 weeks):

- **RF lean:**
  - [ ] **Ch 15: Oscillators** (ring, LC/VCO)
  - [ ] **Ch 16: PLLs**
- **Mixed-signal / precision lean:**
  - [ ] **Ch 13: Switched-Capacitor Circuits**
  - [ ] **Ch 14: Nonlinearity and Mismatch**
- **Reference only (read conceptually, don't memorize):**
  - [ ] **Ch 17: Short-Channel Effects and Device Models** (BSIM concepts)
  - [ ] **Ch 8.6 to 8.9** (advanced loop-gain methods, revisit when needed)

---

## Quick Path Summary

1. **Setup:** Ch 1 (skim) + Ch 18 (light read) + SKY130 tools (Week 1)
2. **Core spine:** 2 -> 3 -> 4 -> 5 -> 6 -> 8 (8.1 to 8.5) -> 9 -> 10 -> Ch 11 design studies, with buffer/review weeks on Wk 7, 13, 19, 25, 31 (Weeks 2 to 31)
3. **Parallel:** Ch 19 paired with SKY130 layout starting in Weeks 14 to 16
4. **Second tier:** Ch 7 (noise) -> Ch 12 (bandgap) + Buffer 6 (Weeks 32 to 37)
5. **Situational:** Ch 15, 16 (RF) or Ch 13, 14, 17 as needed (Week 38+)
