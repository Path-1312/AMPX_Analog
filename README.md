# Automatic Volume Leveller (All-Analog AGC) — AmpX

**EE322 Analog and Mixed-Signal Circuits | IIT Gandhinagar**  
**GitHub profile:** [Path Bhimani](https://github.com/Path-1312)

An **all-analog automatic gain control (AGC)** circuit designed to keep audio output amplitude approximately constant as input amplitude changes. The project covers analog feedback control, precision rectification, envelope detection, a light-controlled variable-resistance stage, noise gating, circuit simulation, **Altium schematic/PCB design**, and **Gerber fabrication outputs**.

> **Design revision note:** The supplied reports describe **two different stages of the project**. The earlier proposal and simulation report model a **J201 JFET gain element**, 32 Ω headphone driver, bypass, and indicators. The later *AMPX Circuit Explaination* document describes the **lab configuration with an H11F1M photo-FET**, a direct oscilloscope output at `B3_OUT`, and no headphone output/bypass stage. Their performance figures are **not interchangeable**. The plots and performance values below are from simulations or documented expectations, not an independently supplied set of measured laboratory readings.

## At a glance

| Item | Later documented photo-FET configuration |
|---|---|
| Architecture | Analog closed-loop AGC, no microcontroller or DSP |
| Signal chain | B1 preamplifier → B2 H11F1M photo-FET attenuator → B3 make-up amplifier |
| Control chain | B4 precision full-wave rectifier → B5 envelope detector → B6 error amplifier/LED driver → B2 |
| Additional function | B7 input noise gate holds gain during silence |
| Supply | Dual DC supply, **+9 V / −9 V**, with a common ground |
| Nominal test signal | 20 mV peak, 1 kHz sine wave |
| Input range considered | 10 mV to 1 V peak (40 dB); tight regulation is over a smaller interval |
| Intended regulated output | Approximately **0.48 V peak** (about **0.97 Vpp**) at `B3_OUT` |
| B1 / B3 nominal voltage gains | **5× / 19×** |
| Attack / release | Approximately **10 ms / 0.5 s** |
| Control element | H11F1M LED-coupled photo-FET, used as a variable resistance |
| Primary tools/files | LTspice results in the reports; Altium `SchDoc`/`PcbDoc`; exported Gerbers |

## How the circuit works

```mermaid
flowchart LR
    IN[Audio input J1] --> B1[B1: preamplifier 5×]
    B1 --> B2[B2: H11F1M photo-FET attenuator]
    B2 --> B3[B3: make-up amplifier 19×]
    B3 --> OUT[Regulated output B3_OUT]
    B3 --> B4[B4: precision rectifier]
    B4 --> B5[B5: envelope detector]
    B5 --> B6[B6: error amplifier and LED driver]
    B6 -->|LED current controls photo-FET resistance| B2
    B1 --> B7[B7: noise gate]
    B7 -->|Freeze gain in silence| B5
```

1. **B1: Preamplifier.** A non-inverting LM741 boosts the incoming signal by about 5. Input AC coupling and a 47 kΩ resistance provide DC blocking and input biasing.
2. **B2: Photo-FET attenuator.** An H11F1M optical FET acts as the lower leg of an adjustable voltage divider. Increasing its LED current lowers its resistance and increases attenuation. The series branch is approximately 47 kΩ in the documented trim setting.
3. **B3: Make-up amplifier.** Another LM741 boosts the attenuated small-signal level by about 19 to the required output. In the later documented build, `B3_OUT` is measured on an oscilloscope; **the proposed headphone power stage was not included**.
4. **B4: Precision full-wave rectifier.** Detects the magnitude of the output without losing small amplitudes to ordinary diode forward-drop error; the rectifier has approximately 5× gain.
5. **B5: Envelope detector.** Converts rectified waveform peaks into a smoothly changing DC level, charging quickly when the input becomes louder and releasing more gradually when it becomes quieter.
6. **B6: Error amplifier and LED driver.** Compares the measured envelope with an adjustable Zener-derived target, then controls LED current into the photo-FET to correct output level.
7. **B7: Noise gate.** Monitors the preamplifier signal and prevents the AGC from raising gain further during silence.

**Control principle:** Louder sound → higher detected envelope → increased LED current → lower photo-FET resistance → more attenuation. This is a negative-feedback loop.

## Simulated performance — later photo-FET design

The following values are reported in **AMPX Circuit Explaination.pdf** (especially pages 1–2). They are **simulation and hand-calculation-based**, and the document's lab test sheet has blank measured-value entries.

![Simulated output level vs input amplitude](docs/figures/final_photofet_levelling_curve.png)

| Input (mV peak) | Output (Vpp) | dB relative to 1 Vpp | LED current (mA) |
|---:|---:|---:|---:|
| 10 | 0.955 | −0.40 | 0.04 |
| 20 | 0.965 | −0.31 | 0.17 |
| 50 | 0.987 | −0.12 | 0.56 |
| 100 | 1.014 | +0.12 | 1.18 |
| 200 | 1.060 | +0.51 | 2.34 |
| 500 | 1.179 | +1.43 | 5.39 |
| 1000 | 1.894 | +5.55 | 6.74 |

Documented observations / calculated expectations for this configuration:

- **+20 dB input-level step:** approximately **+0.82 dB output-level change**.
- **Tight levelling range:** about **±0.9 dB over 10–500 mV peak** (rather than over the full 10 mV–1 V interval).
- **Attack and release:** about **10 ms** and **0.5 s**.
- **Frequency response:** reported as flat within **0.43 dB up to 10 kHz**, with the −3 dB point above 20 kHz.
- **Distortion:** reported **2.12% THD** at 50 mV peak / 1 kHz. **This does not satisfy the earlier proposal's below-2% THD target.**
- **Silence behaviour:** gain held by the noise gate, with the return level within approximately **0.03 dB** according to the later document.
- **High input limitation:** at approximately 1 V peak, the attenuation approaches its limit and the output rises noticeably; inputs around or above 1.5 V peak can clip the preamplifier.

Full numeric series: [`docs/data/final_photofet_simulated_levelling.csv`](docs/data/final_photofet_simulated_levelling.csv).

### Earlier JFET simulation — for comparison, not the same final circuit

The **EE322_AGC_Simulation_Report.pdf** documents an earlier J201/32 Ω headphone-output design in LTspice. It reports:

| Test / metric | Earlier JFET simulation result |
|---|---|
| Output change for a +20 dB input step | −0.15 dB |
| Output at 20 mV and 200 mV peak test inputs | 0.963 Vpp and 0.947 Vpp |
| Regulation from 20 mV to 500 mV peak | Around 1.1 dB total output variation |
| 50 Hz–10 kHz frequency response | Within 0.43 dB (relative to 1 kHz) |
| THD at 50 mV peak / 1 kHz | 1.19% |
| Attack / release | About 10 ms / 0.5 s |

Those results relate to the **earlier circuit configuration**. See [`docs/data/earlier_jfet_simulated_levelling.csv`](docs/data/earlier_jfet_simulated_levelling.csv) and the original report for the other simulation conditions and limitations. The original LTspice `.asc` or `.raw` files were **not included** in the uploaded materials.

## Altium schematic and PCB fabrication files

| File/folder | Contents | Usage |
|---|---|---|
| [`hardware/altium/Schemactics_project.SchDoc`](hardware/altium/Schemactics_project.SchDoc) | Native Altium schematic document | Open using Altium Designer |
| [`hardware/altium/PCB_proj.PcbDoc`](hardware/altium/PCB_proj.PcbDoc) | Native Altium PCB document | Inspect/modify board layout in Altium |
| [`hardware/gerbers/`](hardware/gerbers/) | Gerber copper, solder-mask, silkscreen, outline, drill and generated fabrication/report files | Inspect using a Gerber viewer before ordering any PCB |
| [`hardware/gerbers/Design Rule Check - PCB_proj.drc`](hardware/gerbers/Design%20Rule%20Check%20-%20PCB_proj.drc) | Altium PCB DRC text report | Design-rule result from the supplied PCB export |

The supplied **DRC report dated 24 October 2026** records **0 violations and 0 waived violations** for the rules checked. This is **not** a substitute for verifying the fabrication layer stack, board outline, drill mapping, component footprints, circuit operation, or manufacturer-specific rules.

**Opening the project:** The uploaded ZIP includes `.SchDoc` and `.PcbDoc` files, but **not an Altium `.PrjPcb` project descriptor**. If necessary, create a new PCB project in Altium and add these existing schematic and PCB documents. Keep the drill and Gerber export set together and verify it in a CAM viewer before fabrication. Do not assume every extra `.GM*` layer is required by every board manufacturer.

## Repository structure

```text
AMPX_Analog/
├── README.md
├── .gitattributes
├── .gitignore
├── hardware/
│   ├── altium/
│   │   ├── Schemactics_project.SchDoc
│   │   └── PCB_proj.PcbDoc
│   └── gerbers/
│       ├── PCB_proj.GTL, PCB_proj.GBL, ...
│       ├── PCB_proj.TXT, PCB_proj.DRR, ...
│       └── Design Rule Check - PCB_proj.drc
└── docs/
    ├── reports/
    │   ├── AMPX Circuit Explaination.pdf
    │   ├── EE322_AGC_Simulation_Report.pdf
    │   └── EE_322_Project_Proposal_final.pdf
    ├── data/
    │   ├── final_photofet_simulated_levelling.csv
    │   └── earlier_jfet_simulated_levelling.csv
    └── figures/
        └── final_photofet_levelling_curve.png
```

## Documents

- **[Circuit explanation and expected lab values (19 pages)](docs/reports/AMPX%20Circuit%20Explaination.pdf)** — later photo-FET design; block-by-block explanations, component sizing, operating regions, expected test points and a blank lab-measurement sheet.
- **[LTspice simulation and component report (6 pages)](docs/reports/EE322_AGC_Simulation_Report.pdf)** — earlier J201 design; four system-level simulations, simulation tables and components.
- **[EE322 project proposal (2 pages)](docs/reports/EE_322_Project_Proposal_final.pdf)** — problem statement, original JFET system architecture, design targets and proposed build plan.

## Replication / validation suggestions

To reproduce or extend the project, open the provided Altium source files, cross-check component identity and wiring against the **later** photo-FET circuit document, verify the supply rails and polarity, and run suitable simulations before constructing or powering hardware. Test the gain and envelope stage block by block before closing the feedback loop. Record *measured* results separately from the predicted/simulated data already in this repository.

**Safety:** The documented supply uses **±9 V DC**. Do not connect a speaker/headphone load directly to the later `B3_OUT` test node as though it were the earlier proposed power-output stage. Confirm actual pinouts and power conditions with device datasheets and laboratory supervision.

## Repository

- **Owner's GitHub:** [Path-1312](https://github.com/Path-1312)
- **Project repository:** [Path-1312/AMPX_Analog](https://github.com/Path-1312/AMPX_Analog)

*This repository includes the provided design/source files and documents. The original PDFs are preserved without editing.*
