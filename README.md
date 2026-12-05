# Foam Payload Controller for an Autonomous Firefighting Drone

A 4-layer, 100 × 83 mm controller board for the foam spray system on a firefighting drone, designed around Seneca's Argo-1. The board sits between the flight computer and the spray hardware. It holds spray pressure by commanding the main-pump ESC, meters foam concentrate with a stepper-driven peristaltic pump, and cuts the main pump in hardware if pressure runs away, even if the firmware is frozen.

**Status:** schematic and layout complete; KiCad DRC passes with 0 errors and 0 unconnected pads. **Not fabricated or tested.** Seneca publishes no spec sheet, so every system-level number here is an assumption, labeled as such, with what changes if it's wrong.

![Figure 1: 3D render of the board, top side](docs/img/render_top.png)
*Figure 1. The finished board. Power input, bucks and stepper driver are on the right; the MCU is in the center; the analog front end and sensor connectors are on the left.*

---

## Why I built this

I built this to get Seneca's attention and to land a summer internship by showing directly what I can do. Seneca's spray system is the part of the Argo-1 that is truly their own design, so I designed the electronics I'd expect it to need, from public information, and documented every decision so it can be checked.

## How I used Claude

I used Claude (Anthropic's AI assistant) throughout, as a research assistant, tutor and design reviewer:

- **Research:** it found and summarized the public sources on Seneca and the datasheets, and pointed me to standard references (TI layout guides, ST application notes, IPC-2221B).
- **Teaching:** it explained concepts as I went (COT buck control, ratiometric sensing, mixed-signal grounding).
- **Review:** it reviewed every netlist and board file I exported, and wrote scripts to check connectivity, clearances and noisy-net proximity. A separate Claude session did an independent schematic review against the datasheets. Several design changes came out of those reviews, listed in the decision log below.
- **Documentation:** it helped draft this README and the derivations, which I checked.

I drew every schematic sheet, and did all part placement and routing in KiCad. I made the final call on each decision, and I can explain each one.

## Repository contents

| Path | Contents |
|---|---|
| `hardware/` | KiCad 10 project. Open `Seneca Board.kicad_pro`. It holds the root schematic plus 8 hierarchical sheets, the PCB, and the custom design rules (`.kicad_dru`). |
| `hardware/libs/` | Vendor symbols and footprints (Ultra Librarian), referenced through the project's `sym-lib-table` and `fp-lib-table`. Some footprints were edited, for example the thermal vias on the buck exposed pads. |
| `schematics/` | `Schematics.pdf` (all sheets) and `ERC.rpt` |
| `pcb/` | `DRC.rpt` |
| `docs/img/` | Renders, layer plots and diagrams used below |

---

## 1. What the board does

![Figure 2: System block diagram](docs/img/block_diagram.png)
*Figure 2. System block diagram. The flight computer sends high-level commands (spray on, target pressure, mix ratio) over CAN1. This board runs the pressure loop and commands the main-pump ESC over a private CAN2 bus, plus a hardwired enable line. It drives the concentrate pump's stepper and reads the pressure, water-flow and concentrate-level sensors. The red dashed path is the hardware safety chain.*

**Jobs:**
1. **Hold spray pressure** at about 100 PSI by adjusting the main pump's speed.
2. **Hold the foam mix ratio** (0.1–1%) by metering concentrate against measured water flow.
3. **Detect faults and fail safe.** The over-pressure shutoff is done in hardware.
4. **Self-test at power-up** and report status to the flight computer.

**What it doesn't do:** drive the kilowatt-class main pump motor directly. A dedicated ESC handles that, and this board commands it.

## 2. Requirements and assumptions

| Assumption | Value | Basis | If this is wrong |
|---|---|---|---|
| Battery | 30–60 V operating, 100 V survive | 12S empty = 36 V, sagging to about 30 V under load; 14S full = 58.8 V. The survive rating is set by the TVS clamp. | High-voltage cells (14S × 4.35 V = 60.9 V) stay inside the 100 V parts. A regulated bus would remove the input stage. |
| Spray pressure | 100 PSI nominal, 120 PSI max | HeliOps says "at" 100 PSI; DroneXL says "over" 100 PSI | The 250 psi sensor covers up to about 150 PSI. Only the scaling constant and the trip divider change. |
| Pressure sensor output | 0.5–4.5 V ratiometric, 5 V supply | A live zero lets a broken wire be told apart from zero pressure | A 4–20 mA sensor works the same way with a shunt resistor |
| Main pump control | DroneCAN on a private bus, plus a hardwired enable | ESC telemetry (RPM, current) catches a jam or dry run without measuring kilowatts | If the ESC only takes PWM, gate the PWM. If it has no enable input, cut its power or close a valve. |
| Mixing pump | Peristaltic, stepper, 24 V | No valves to clog; flow is proportional to speed; it can run dry | If no peristaltic pump covers the flow range, use a gear pump with a flow sensor |
| Flight link | CAN1, DroneCAN, 1 Mbit/s classic CAN | 1 Mbit/s is PX4's default DroneCAN bitrate | CAN FD or Cyphal is a firmware change; the transceivers already support FD |

**Mixing-pump sizing:**
- Main flow: Q = V ÷ t, for 12–20 gal sprayed in 30–60 s, gives 12–40 gal/min.
- Concentrate flow: q = Q × r × 3,785 mL/gal. At 0.1% and 12 gpm that is 45 mL/min; at 1% and 40 gpm it is 1,500 mL/min.
- One pump has to cover a 33× range.

## 3. Hardware

### 3.1 Input protection

**Order:** connector → fuse → reverse-polarity MOSFET → TVS → bulk capacitor → bucks.
- The fuse comes first, so a downstream short (including a failed TVS) opens the fuse instead of burning a trace.
- The TVS comes after the MOSFET. A unidirectional TVS conducts when reversed, so placed earlier it would short a backwards battery.

| Part | Choice | Derivation |
|---|---|---|
| Fuse | Littelfuse 0452005, 5 A slow-blow, **125 V DC** | Originally sized for a 60 W pump estimate: 67 W ÷ 30 V = 2.3 A. The selected pump draws 15–24 W, about 1 A at 30 V, so there is ample margin. It is rated 125 V DC because many SMD fuses are only 32 or 63 V, and those can't break a 60 V DC arc. |
| Reverse polarity | Vishay SQJ211ELP P-MOSFET, −100 V, ~30 mΩ | Loss is I² × R = 2.3² × 0.03 = 0.16 W at the sizing current, against about 1.4 W for a series diode. Gate: 47 kΩ to GND and a 12 V Zener clamp for V_GS. Zener current is (60 − 12) / 47k = 1.0 mA. |
| TVS | Littelfuse SMCJ60A | 60 V standoff, above 58.8 V full charge. Clamps at 96.8 V at 15.5 A, inside the 100 V rating downstream. SMC over SMB gives 2.5× the surge current at the same clamp voltage. |

*Considered, not chosen:* the LTC4368 protection controller. It is more than needed (the bucks already have UVLO and current limits), and its 60 V operating limit is below 60.9 V high-voltage cells.

### 3.2 Power tree

![Figure 3: Power tree](docs/img/power_tree.png)
*Figure 3. Power tree. From the protected battery, the LM5013 makes 24 V for the stepper driver only. In parallel, the LM5169 makes 5 V, which feeds the digital 3.3 V LDO, the CAN transceivers and two current-limited sensor switches. A ferrite bead then a second LDO make the analog 3.3 V rail (ADC reference, op-amp, comparator).*

**Parallel, not chained.** A shorted pump rail can't take down the MCU that has to report it, and stepper noise on 24 V stays off the sensor and logic rails. The efficiency cost is a fraction of a watt.

**Buck design.** Equations from the LM5169-Q1 (SNVSBZ3A) and LM5013-Q1 (SNVSBP5) datasheets. Both are constant on-time (COT), V_FB = 1.2 V, EN threshold 1.5 V rising.

| | 5 V: LM5169-Q1 (FPWM) | 24 V: LM5013-Q1 + V8P12 Schottky |
|---|---|---|
| Load | ~0.3 A (2 CAN, sensors, 3.3 V LDOs); part rated 0.65 A | ~1 A stepper; designed for 1.5 A |
| V_OUT = 1.2 × (1 + R_T/R_B) | 1.2 × (1 + 31.6k/10k) = 4.99 V | 1.2 × (1 + 475k/24.9k) = 24.09 V |
| f_SW = 2500 × V_OUT / R (kHz) | R_T = 31.6 kΩ → 396 kHz | R_ON = 200 kΩ → 300 kHz |
| On-time check (50 ns min) | 211 ns at 60 V, a 4× margin | 1.33 µs at 60 V; at 30 V, D = 0.8 (97% max) |
| UVLO on / off | 1 MΩ / 66.5 kΩ: 24.1 V / 22.5 V | 1 MΩ / 56.2 kΩ: 28.2 V / 26.3 V |
| Inductor | 100 µH Coilcraft MSS1048-104. ΔI = 0.11 A. I_sat 0.99 A, above the 0.94 A max current limit | 33 µH Coilcraft XAL1080-333. ΔI = 1.21 A at 48 V, 1.45 A at 60 V. I_sat 5.7 A (20% drop), above the 3.7–5 A current limit |
| Ripple injection (Type 3) | C_A ≥ 10 / (f × R_FB‖) → 4.7 nF; R_A = 121 kΩ gives 18–20 mV at FB | C_A = 3.3 nF; R_A = 365 kΩ gives 13 mV at 30 V, 40 mV at 60 V |

- **The frequencies are deliberately different** (300 vs 396 kHz). The two converters then beat at 96 kHz, far above the 1.6 kHz ADC filter, rather than at a few kHz.
- **FPWM version of the LM5169:** fixed frequency at every load. Pulse-skipping would move switching noise down toward the ADC's band.
- **Ripple injection is needed** because COT control triggers on FB ripple, and ceramic output caps leave almost none. R_A and C_A across the inductor build a small triangle wave, and C_B couples it into FB.
- **L2 changed from 68 to 33 µH** (see the decision log). The saturation current has to exceed the LM5013's current limit, not just the 1.5 A load, and a 68 µH part with that rating is about 22 mm square. 33 µH stays above TI's 22 µH minimum.
- **3.3 V LDOs (TPS7A20):** 7 µVrms noise and 95 dB PSRR at 1 kHz give the ADC a clean reference. Dissipation is (5 − 3.3) × 0.12 A ≈ 0.2 W.

### 3.3 Pressure sensing: TE M3200

**Part:** TE M3200, 0–250 psig, 0.5–4.5 V ratiometric, 500 psi proof, M12 connector, SAE O-ring port, 17-4PH stainless. The series jumps from 100 to 250 psi, and 100 would saturate at the setpoint, so 250 it is. The 2× proof pressure covers water hammer.

```
V_out = V_S × (0.1 + 0.8 × P / 250)        →   P = (V_out / V_S − 0.1) × 312.5 PSI
At 5 V: P = (V_out − 0.5) × 62.5 PSI/V      100 PSI → 2.10 V
```

**Why ratiometric.** The output scales with the sensor supply. Assume a fixed 5 V and the supply drifts 2% to 5.1 V: 100 PSI reads (5.1 × 0.42 / 5 − 0.1) × 312.5 = **102.6 PSI**. Measuring the supply and using the ratio removes that error. The ADC reference error divides out as well.

![Figure 4: Pressure front-end schematic](docs/img/frontend.png)
*Figure 4. Two identical channels, one for the sensor signal and one for its supply. Each has a 200k/300k 0.1% divider, 820 pF C0G, one half of a TLV9062-Q1, and 100 Ω + 1 nF at the ADC pin.*

```
Divider:      300k / 500k = 0.6.   4.5 V → 2.70 V;  sensor shorted to 5 V → 3.00 V  (< 3.3 V ADC)
              500 kΩ load meets the sensor's > 100 kΩ requirement; the bottom resistor is the broken-wire pull-down
Filter:       f_c = 1 / (2π × (200k‖300k) × 820 pF) = 1 / (2π × 120k × 820p) = 1.6 kHz
              400 kHz buck ripple is attenuated ~250× (48 dB)
ADC:          3.3 V / 4096 = 0.81 mV/step;  slope 0.6 × 5 × 0.8 / 250 = 9.6 mV/PSI  →  0.08 PSI/step
Accuracy:     sensor total error band ±1.5% FS = ±3.75 PSI (dominates; the ±0.5% FS zero offset is measured at self-test and subtracted)
Noise:        TPS7A20 7 µVrms ≈ 1% of one ADC step; parts are not the limit, layout is
```

- **Matched paths:** both channels have the same divider, the same C0G filter and the same op-amp package, and are sampled at the same instant (ADC1 and ADC2 in dual simultaneous mode). A supply dip reaches both pins identically and cancels in the ratio. A mismatched filter would turn a 1% dip into about 1.3 PSI of fake pressure.
- **The buffer is external**, not the STM32's internal op-amp, because it also feeds the independent hardware trip.
- **Sensor supply:** 10 Ω + 10 µF filtering keeps CAN transmit current pulses off it (the 5 mA load drops 50 mV). The ratiometric channel measures the supply after the filter, which is exactly what the sensor sees.

### 3.4 Hardware over-pressure trip

The trip has to work with the firmware frozen, so it uses separate chips. A firmware bug can reconfigure the STM32's internal comparators, but it can't touch an external one.

| Layer | Acts at | Mechanism |
|---|---|---|
| Control loop | Always | PID holds 100 PSI |
| Software trip | ~125 PSI | Firmware stops the pump and logs it |
| **Hardware trip** | **134 PSI** | Comparator → latch → AND gate cuts ESC_EN, with no code involved |
| Relief valve | Plumbing limit | Mechanical (Seneca's side) |

![Figure 5: Safety-chain schematic](docs/img/safety_chain.png)
*Figure 5. PRESS_BUF and the ratiometric threshold feed the TLV1821L-Q1 (open drain, 10 kΩ pull-up, 1 µF to GND, 2 MΩ hysteresis). Its output nOVERPRESS goes through the 74LVC1G17 Schmitt buffer to become nOVERPRESS_BUF, which drives the 74LVC1G74 set input and AND input C. The MCU drives LATCH_RESET and EN_REQUEST. The AND output goes through 100 Ω to the ESC_EN connector, with a 100 kΩ pull-down and an ESD diode.*

#### Threshold and hysteresis

The threshold is divided down from the buffered sensor supply, so it moves exactly as the sensor output does. This replaced an earlier precision-reference design.

```
V5BUF = 0.6 × V_S                      (V_S ≈ 4.95 V after the 10 Ω filter → 2.97 V)
V_th0 = V5BUF × 113k / (107k + 113k) = 1.526 V,   R_th = 107k ‖ 113k = 55.0 kΩ

2 MΩ positive feedback to the open-drain output (pulled to 3.3 V through 10 kΩ):
  Output high (normal):   V+ = (1.526 × 2.01M + 3.3 × 55.0k) / (2.01M + 55.0k) = 1.573 V
  Output low (tripped):   V+ = 1.526 × 2.0M / (2.0M + 55.0k)                     = 1.485 V

Pressure at the comparator:  PRESS_BUF = 0.6 × V_S × (0.1 + 0.0032 × P)
  Trip:     1.573 / 2.97 = 0.5296  →  P = (0.5296 − 0.1) × 312.5 = 134.2 PSI
  Release:  1.485 / 2.97 = 0.5000  →  P = 125.0 PSI
```

- **Stability:** over a 4.85–5.05 V sensor supply, the trip holds within ±0.2 PSI. A fixed 1.60 V reference would drift from 134 to 141 PSI.
- **Total uncertainty:** with the sensor's ±3.75 PSI error, the real trip lands between about 130 and 138 PSI. Comparator offset (4 mV max) adds under 0.5 PSI.

#### Power-up state and the Schmitt buffer

**The board powers up tripped.** The open-drain output shares its node with a 10 kΩ pull-up and 1 µF to ground, so that node starts at 0 V. The buffered signal rises after about:

```
t = −τ × ln(1 − V_T+ / 3.3 V) = −10 ms × ln(1 − 2.0 / 3.3) ≈ 9 ms
```

**74LVC inputs need edges faster than 10 ns/V, and neither edge here comes close:**

```
Power-up edge:  3.3 V / 10 ms           → ~3 ms/V
Trip edge:      comparator sinks ≥ 15 mA into 1 µF over ~2.4 V
                t = C × ΔV / I = 1 µF × 2.4 V / 14.7 mA ≈ 160 µs worst case (80 µs typical)
```

The SN74LVC1G17 Schmitt buffer squares both edges. Total trip delay is about 0.2 ms worst case: 0.42 µs of comparator propagation plus the discharge time. The 2 MΩ hysteresis resistor stays on the raw comparator node.

The sensor's own response is about 2 ms, so a water-hammer spike reaches the comparator late. That's why the mechanical relief valve still matters.

#### Latch (Nexperia 74LVC1G74-Q100)

The clock and D inputs are tied to GND; only the asynchronous inputs are used.
- **S̄D (set) = nOVERPRESS_BUF.** Over-pressure, or power-up, sets the latch, so LATCH_OK (Q̄) goes low.
- **R̄D (reset) = LATCH_RESET** from the MCU, with a **pull-up**. Only a deliberate low pulse clears the latch. A resetting STM32 leaves its pins floating, and the pull-up keeps a trip from being cleared by accident.

Once tripped, the pump stays off even after pressure falls, until firmware has examined the fault and cleared it. This also prevents chattering around the threshold.

#### The 3-input AND gate (SN74LVC1G11B-Q1)

```
ESC_EN = EN_REQUEST · LATCH_OK · nOVERPRESS_BUF
```

| Input | Source | Fail-safe default | Purpose |
|---|---|---|---|
| A: EN_REQUEST | MCU GPIO | 10 kΩ pull-down → off | Software's permission to run |
| B: LATCH_OK | Latch Q̄ | Powers up low → off | Remembers a past trip until firmware clears it |
| C: nOVERPRESS_BUF | Comparator, live | Low for ~9 ms at power-up → off | Over-pressure right now, independent of the latch |

**Why three inputs.** This came from the flip-flop's function table. If S̄D and R̄D are both held low, a 74-type flip-flop drives **both Q and Q̄ high**. With LATCH_RESET stuck low (a firmware bug or a shorted pin), LATCH_OK reads "OK" during an active over-pressure, and a two-input gate (A · B) would let the pump run. Input C goes around the latch, so the enable still drops.

In that failure, the system degrades to a non-latching trip with hysteresis: off at 134 PSI, back on at 125 PSI. That is degraded but safe.

Input C also covers two other cases:
- **A failed latch:** a dead or unpowered latch can't mask a live over-pressure.
- **Reset during an active fault:** C holds the enable low during the reset pulse. When the pulse ends, S̄D is still asserted, so the latch re-trips. Firmware can't clear an active fault.

| EN_REQUEST | LATCH_OK | nOVERPRESS_BUF | ESC_EN | State |
|---|---|---|---|---|
| 1 | 1 | 1 | **1** | Running |
| 0 | x | x | 0 | Software stop, MCU in reset, or MCU dead (pull-down) |
| 1 | 0 | x | 0 | Tripped earlier and not cleared, including at power-up |
| 1 | 1 | 0 | 0 | Over-pressure right now, including the stuck-reset case |

**Fail-safe at every level:** pull-downs on EN_REQUEST and on ESC_EN at the connector, and the gate's output is off when it is unpowered. If 3.3 V dies, the whole chain lands on OFF. The MCU reads LATCH_OK so it can report and log the trip.

![Figure 6: Safety-chain timing](docs/img/trip_timing.png)
*Figure 6. Timing through four events:*
1. *Power-up: tripped for about 9 ms, and the latch is set.*
2. *Firmware waits at least 50 ms (5τ), self-tests, then pulses LATCH_RESET.*
3. *EN_REQUEST goes high, then ESC_EN goes high.*
4. *Pressure crosses 134 PSI: ESC_EN drops within about 0.2 ms and stays low after pressure falls below 125 PSI.*

**What it doesn't cover:**
- **A broken sensor wire** reads 0 V, which looks like low pressure. Software catches it with the live-zero check: below 0.15 V at the ADC means a fault.
- **A sensor shorted to 5 V** reads as maximum pressure, so it trips. That's the safe direction.

### 3.5 Sensor power protection

Each off-board sensor (pressure and water flow) has its own TI TPS2553-Q1 current-limited switch, with R_ILIM = 226 kΩ:

```
I_OS = 23950 / R_ILIM^0.977 = 120 mA nominal   (101–142 mA from the min/max equations)
```

A chafed harness shorting 5 V to ground can then draw at most about 0.14 A. The 5 V buck has spare capacity for that (0.65 A rating, about 0.3 A load), so the board stays up.
- **Why not a fuse:** the switch reacts in about 2 µs. A fuse or polyfuse takes milliseconds to seconds, long enough for the shared 5 V rail to collapse and reset the board.
- **Separate switches** mean a flow-meter fault can't take out pressure sensing.
- **EN is tied on**, because the pressure sensor feeds the independent trip, so firmware must not be able to switch it off.
- **FAULT is left unconnected**, because the ADC already sees the supply collapse.

### 3.6 Mixing pump and stepper driver

**Pump:** Boxer 25K peristaltic with an 8.0 mm tube: 4.2 mL/rev, 500 rpm max, NEMA 23 stepper at 2.8 A/phase, 15–24 W. A stepper is used because the board commands every step, so speed is known without a sensor, and steppers stay smooth at low speed.

```
Speed range:  45 mL/min ÷ 4.2 = 10.7 rpm   to   1,500 ÷ 4.2 = 357 rpm (71% of max)
At 10.7 rpm with 1/16 microstepping: 10.7/60 × 200 × 16 ≈ 570 microsteps/s (smooth)
```

**Driver:** TI DRV8452, DDW package, on the 24 V rail (rated to 55 V).
- **Current:** microstepping drives a sine wave, so 2.8 A RMS needs 2.8 × √2 = 3.96 A peak. The DDW package gives 5 A full-scale; the smaller package's 4 A would leave no margin.
- **Current setting:** I_FS = 3.3 V × TRQ_DAC / 0.66 V/A, so TRQ_DAC ≈ 79% (0xCA), set over SPI. No sense resistors.
- **Heat:** about 100 mΩ (high + low side) × 2.8² A² × 2 coils ≈ 1.6 W, carried by 18 thermal vias under the exposed pad.
- **Safe defaults:** EN_OUT = 0 and VREF_INT_EN = 0 at reset, so the outputs are off at 0 A until firmware configures the driver. nSLEEP has a pull-down and nSCS a pull-up.
- **Replaces three blocks:** the discrete MOSFET and flyback diode, the shunt and amplifier, and separate stall detection.
- **Tradeoff:** it isn't AEC-Q100 qualified. No automotive integrated driver at this current was found. It is rated −40 to 125 °C.

### 3.7 Aux inputs

- **Water flow (GF Signet 2536 paddlewheel)** is the same method fire-truck proportioners use, because a ratio can't be held without measuring the flow it's a ratio of.
  - In a 1-inch pipe, 12–40 gpm is 1.4–4.5 m/s. At 49 Hz per m/s, that is about 70–220 Hz.
  - Input: 10 kΩ pull-up, 1 kΩ + 10 nF. The 110 µs time constant is well inside the 2.3 ms half-period at 220 Hz.
- **Concentrate level switch** (dry contact): input 1 kΩ + 100 nF (1.1 ms) plus software persistence of about 2 s, because the tank sloshes.
- **Connectors:** every off-board connector has a different pin count or type where it matters, so harnesses only fit one place. The level switch uses a 3-pin JST-GH, not a 2-pin Micro-Fit, because a 2-pin Micro-Fit would accept the battery plug and put 60 V on a logic input. All connectors latch, for vibration.

### 3.8 Voltage monitoring

| Rail | Divider | At nominal | ADC full scale | Notes |
|---|---|---|---|---|
| Battery | 330k / 10k (÷34) | 60 V → 1.76 V | 112 V | 100 V surge → 2.94 V, still below 3.3 V |
| 24 V | 909k / 100k (÷10.09) | 24 V → 2.38 V | 33.3 V | 100 nF at the pin: the divider exceeds the ADC's 33 kΩ source-impedance limit |

Both buck PGOOD outputs also go to the MCU for self-test.

### 3.9 CAN, MCU and clock

- **Two buses.** DroneCAN ESC commands are broadcast lists that the flight computer already sends for the propellers. CAN1 is the flight bus, to the flight computer. CAN2 is a private bus to the pump ESC. Keeping pump commands off the flight bus avoids conflicting command lists, keeps spray faults off the bus that keeps the drone flying, and lets Seneca change pumps without touching flight software.
- **TCAN1044AV-Q1 transceivers:**
  - V_IO is set to 3.3 V, so there is no level shifter.
  - They withstand ±58 V bus faults and support CAN FD to 8 Mbit/s.
  - STB is held in silent standby while the MCU is in reset.
  - ESD2CAN24-Q1 protection diodes sit at each connector.
- **CAN1 is a daisy chain.** Two JST-GH connectors are wired pin to pin, and the bus 5 V passes through without powering this board, so the board never back-feeds the bus. 120 Ω termination is fitted by solder jumper, because the board's position on Seneca's bus is unknown. CAN2's 120 Ω is fixed, since this board is one end of that bus.
- **STM32G474RET3:**
  - 170 MHz Cortex-M4F.
  - 3 FDCAN controllers (2 needed).
  - 5 ADCs, which allow the simultaneous ratiometric sampling.
  - Independent watchdog.
  - LQFP-64, matching the Nucleo-64 for early firmware.
  - −40 to 125 °C.
- **Clock:**
  - A 24 MHz crystal feeds FDCAN directly, so CAN timing depends only on the ±20 ppm crystal, not on PLL settings firmware could change.
  - At 1 Mbit/s, one bit is 24 ticks (1 sync + 20 + 3), which puts the sample point at 87.5%.
  - The system clock is 24 MHz ÷ 6 × 85 ÷ 2 = 170 MHz.

## 4. Fault handling

Hardware is used only where software would be too slow, or where the fault is the software itself.

| Fault | Detection | Response | HW / SW |
|---|---|---|---|
| Over-pressure (clogged outlet) | Comparator at 134 PSI | ESC_EN cut immediately, then latched | **HW** |
| Code freezes | Independent watchdog | MCU resets; all outputs default off | **HW** |
| Voltage spike | Not detected | TVS clamps it | **HW** (passive) |
| Pressure sensor wire breaks or shorts | Below 0.15 V or above 2.85 V at the ADC | Drop EN_REQUEST, stop mixing, report, no auto-restart | SW |
| Tank runs dry | ESC current drops, RPM jumps, pressure falls | Stop the main pump, report "tank empty" | SW |
| Main pump jammed | ESC current high, RPM near zero | Stop and report | SW |
| Flight computer silent | No command for 500 ms | Stop spraying | SW |
| ESC silent | No telemetry for the timeout | Drop the enable line, report | SW |
| Battery sag | Battery ADC; brown-out reset as backup | Reduce or stop pumping (the drone needs the battery to fly home) | SW |
| Mixing pump jam or driver fault | DRV8452 stall detection, nFAULT | Stop mixing, keep spraying water, warn | SW |
| Concentrate empty | Level switch (2 s persistence) | Keep spraying water, warn | SW |

**Logging:**
- Status is published over DroneCAN, so it lands in the flight computer's logs.
- A rolling 2 s RAM buffer is frozen to internal flash on a fault, and technicians read it out over CAN.

## 5. Layout

![Figure 7: Copper layers](docs/img/layers.png)
*Figure 7. All four copper layers. In2's power islands are outlined: 3.3 V base, 5 V, the isolated 3.3 V analog island, and ground under the DRV8452.*

- **Stackup:** F.Cu signals and parts / In1 solid GND / In2 power islands / B.Cu signals + GND pour. Every top-layer signal has an unbroken return directly beneath it.
- **One ground plane, partitioned, not split** (per Hartley and Ott). The board is zoned power/stepper → digital → analog, so the noisy return currents never flow under the analog section. VSSA joins the same plane at the STM32.
- **Mixed-signal:**
  - The analog section has its own 3.3 V island (VDDA, VREF+, op-amp, comparator).
  - Fast digital lines (STEP, SPI) get 33 Ω series resistors and are routed away from the analog zone.
  - The pressure signal is routed away from switch-node copper.
- **High-voltage clearance:** an HV net class holds battery-voltage nets (BAT+, VBAT_PROT, both switch nodes, both bootstrap nets, the FET drain and gate) 0.6 mm from other copper. That is IPC-2221B for 31–150 V on uncoated outer layers, and KiCad's DRC enforces it.
- **Thermal and current:**
  - Thermal vias: 18 under the DRV8452, 6 under each buck.
  - Motor phases and the CAN 5 V pass-through are 1.5 mm traces.
  - Exposed pads have solid connections; small passives use thermal reliefs to prevent tombstoning.

![Figure 8: Buck layout close-up](docs/img/buck_layout.png)
*Figure 8. The 24 V buck, annotated. It follows TI's reference layout: a tight input-cap hot loop, minimal switch-node copper, and the ripple-injection node kept short (3.4 mm) and about 1 mm from switching copper.*

## 6. Verification

**Done:**
- An independent schematic review checked every net, pinout, rating and calculation against the datasheets.
- KiCad DRC passes with 0 errors and 0 unconnected pads. The remaining warnings are cosmetic silkscreen and one intentionally edited footprint.
- Scripted checks on the final board:
  - connectivity;
  - clearances, including 0.6 mm on HV nets;
  - noisy-to-sensitive net spacing;
  - plane crossings;
  - via and thermal-via counts.

**Not done:**
- SPICE simulation of the safety chain: trip and release points, power-up tripped, stays latched, trips with LATCH_RESET held low, and trip point over the supply range.
- Fabrication and bench testing.

## 7. Decision log (changes after review)

| Change | Why |
|---|---|
| Fixed REF35 reference → ratiometric threshold | A fixed reference turns sensor-supply tolerance into trip error (134–141 PSI). Ratiometric holds ±0.2 PSI with one fewer IC. |
| 2-input → 3-input AND gate | The 74-type flip-flop drives Q and Q̄ high when set and reset are both low, so a stuck reset would mask a trip |
| Added 74LVC1G17 Schmitt buffer | The RC and open-drain edges are far slower than 74LVC's 10 ns/V input limit |
| Added 100 nF at the 24 V sense pin | The 909k/100k divider exceeds the ADC's 33 kΩ source-impedance limit |
| LM5164-Q1 → LM5169-Q1 (5 V) | A newer part, with a 120 V rating for real margin above the 96.8 V TVS clamp |
| L2 68 µH → 33 µH | I_sat must exceed the 3.7–5 A current limit; a 68 µH part with that rating is about 22 mm square |
| Water flow meter added | A mix ratio can't be held without measuring the flow it's a ratio of |
| Pressure and 5 V ADC pins moved to PA3/PA4 | The original pins were both ADC2-only, which ruled out simultaneous ADC1/ADC2 sampling |
| Green and amber LEDs swapped | PB4 has a pull-up during reset and would faintly light "ready" |
| D1 (TO-277A) pads renumbered | The library tab pad was unconnected; the cathode is the tab |
| HV net class (0.6 mm) | Zone fills defaulted to 0.5 mm next to battery-voltage copper |

## 8. Open questions for Seneca

1. Does the pump ESC have an enable or safe-torque-off input? If not, the trip has to cut ESC power or close a valve.
2. What does the payload harness provide: raw battery, or regulated 24 V and 5 V? With a regulated 24 V, the 24 V buck goes away.
3. What spikes appear on the payload bus (ESC braking, hot-plug)? The SMCJ60A clamps to 96.8 V against the LM5013's 100 V rating, a 3% margin that only the real bus impedance can confirm.
4. Is concentrate injected before or after the main pump, and how is the pump flushed after a mission?
5. DroneCAN or Cyphal, and on how many buses? How much current flows through the CAN 5 V pass-through?
6. How is water flow measured today, and what mixing pump do you use?

## 9. Rev 2

- Route the CAN pairs as tightly coupled differential pairs. Connector placement limited this here.
- Move the buffered pressure signal off the bottom layer, so it no longer crosses In2 island edges.
- Reduce the fuse to about 2–3 A, now that the pump is known to draw about 1 A.
- Run the safety-chain simulation, then build and bench-test: trip point with a pressure source, power-up state, the stuck-reset case.

## 10. Sources

- **S1.** HeliOps Magazine, "Firefighting drones move to the next generation" (July 2026): the electric-motor pump at 100 PSI, a separate mixing pump for an adjustable ratio, and the under-5-minute turnaround target. https://www.heliopsmag.com/airattack/articles/firefighting-drones-move-to-the-next-generation/
- **S2.** DroneXL, "Cal Fire tests Seneca autonomous drones" (July 2026): conflicting payload figures (20 gal vs 12 gal). https://dronexl.co/2026/07/22/cal-fire-tests-seneca-autonomous-drones/
- **S3.** DroneXL, Seneca's $60M raise (Oct 2025): over 100 lb of suppressant at over 100 PSI, aerated Class A foam. https://dronexl.co/2025/10/25/firefighting-drone-startup-seneca
- **S4.** Seneca job posting, Electrical Technician, Final Assembly & Test: payload electronics, Molex Micro-Fit, power-on and test procedures. https://pitchmeai.com/jobs/seneca/electrical-technician-atsmtcnw0lmzz27i4dae7
- **S5.** Seneca job posting, Senior Software Engineer (Controls): PX4/ArduPilot experience. https://seedtable.com/jobs/48977
- **Datasheets:** TI LM5013-Q1 (SNVSBP5), LM5169-Q1 (SNVSBZ3A), TPS2553-Q1, TPS7A20, DRV8452 (SLOSE84B), TLV1821-Q1 (SNOSDC9); ST AN5093 and AN2867; TE M3200.
- **Layout references:** TI SNVA054; Rick Hartley, "How to Achieve Proper Grounding"; IPC-2221B.
