# 04 · Loop supply

Makes 15 V from the 2S pack for every pressure transducer (PT) on the board, and a 3.0 V reference for the ADC. **One per board.** Goes with [06-pt](../06-pt), which is one per sensor. Used on Fajita and the e-regs.

Proposed by Serafina, 26 Dec. Reviewed by Seán, 2 Jan. The options behind it are in [options.md](../06-pt/options.md).

Number 04 was free: it was the servo rail, deleted on 14 December (D-14Dec.5).

## Why it exists

The PT5502 needs 8 V across itself. Add the shunt (3.2 V) and the current limiter (up to 2.5 V) and the total is 13.7 V. The pack gives only 6.0–8.4 V, so it has to be stepped up.

## How it works

**Boost converter.** U1 is a fast switch. When it closes, current builds up in L1. When it opens, L1 keeps that current moving and pushes it through D1 into C2, at a higher voltage. U1 watches the output through R1 and R2 and adjusts until its FB pin sees 1.229 V:

Vout = 1.229 V × (1 + 113 k / 10 k) = **15.1 V** (14.5 to 15.7 V with every tolerance at its worst)

**ADC reference.** The ADC measures against the 3.3 V supply, so an error in that supply shifts every reading. U2 holds an accurate 3.0 V. The MCU reads it and scales every PT reading by it.

## Each part and why it's there

| Part | Why |
|---|---|
| **U1** TPS61170 | The boost chip. Takes up to 18 V in (damaged above 20 V), which leaves room for what's left of the plug-in spike once [02-power-in](../02-power-in) has limited it. The LM27313 stops at 14 V. CTRL is tied to VIN: always on |
| **L1** 10 µH, **D1** MBR140SF | The coil and diode of the boost |
| **C1**, **C2** 4.7 µF 50 V | Input and output capacitors. 50 V because a ceramic loses capacitance as its voltage nears its rating |
| **R1** 113 k, **R2** 10 k | Set 15.1 V |
| **R3** 10 k, **C3** 680 pF | Stop the boost over-correcting and oscillating. TI's values. Phase margin by hand calculation: 52° to 71°, depending on the input voltage and how much capacitance C2 loses at 15 V (45° or more is the usual rule of thumb). T3 checks it |
| **F1** 0.5 A slow fuse | **Fault:** the boost fails short. Without F1 the electronics fuse at the pack would open, and the whole board would lose power |
| **D2** SMAJ16A | **Fault:** R1 or its joint breaks, U1 sees 0 V and pushes the output up without limit. D2 clamps the rail (sensors survive 32 V), then F1 should blow. Its rating is known, but U1 limits the current to about 1 A, twice F1's rating, where F1 takes 1 to 120 s. D2 may fail first; TVS diodes usually fail short, which then blows F1 quickly. Not tested |
| **U2** LM4040 3.0 V, **R4** 1 k, **C4** 100 nF | The ADC reference, its feed resistor (about 0.3 mA; U2 needs 67 µA) and its capacitor |

**A dead boost doesn't give 0 V.** The pack still reaches `+15V_LOOP` through L1 and D1, at 5.6–8.0 V. A starved sensor could then send a believable wrong reading. [06-pt](../06-pt) checks for it on every channel.

**How good is the reference?** At 25 °C it's ±0.2 %, which is 0.08 bar at 17 bar. Over −40 to 85 °C TI only guarantees ±26 mV (0.9 %), which is 0.36 bar.

## Connections

| Label | In / out | What |
|---|---|---|
| `+V2S` | in | The board's electronics input, 6.0–8.4 V. Not the servo wire |
| `+3V3` | in | Logic supply, for the reference |
| `GND` | in | Ground |
| `+15V_LOOP` | out | 15 V, to every 06-pt on the board |
| `VREF_3V0` | out | 3.0 V, to one ADC pin and to every 06-pt on the board |

## Per board

* `PER BOARD:` connect `+V2S` to the electronics input, which comes from before the valve power key ([Fajita D-30Dec.1](https://github.com/ULAS-HiPR/fajita/blob/main/interfaces/valve-power-disconnect.md)). We still need the pressures when the key is out, because that's when people are near the tanks.
* `PER BOARD:` `+V2S` **must stay below 18 V**, also when the pack is plugged in or a servo stops suddenly. It must also never be reversed. Both are requirements on [02-power-in](../02-power-in).
* `PER BOARD:` `VREF_3V0` goes to one ADC pin, and to the `VREF_3V0` label of every 06-pt. In a fault each sensor can push about 1 mA into it. U2 can take 15 mA.
* **Up to 3 sensors** with F1 at 0.5 A. See below for more.

**Layout**

* Keep the loop U1 SW → D1 → C2 → U1 GND as small as possible: it carries the fast current. C1 right at VIN.
* R1, R2, R3 and C3 next to U1, away from SW and L1.
* U1's pad (EP) to the ground plane, with board vias under it.
* A generous copper area on D1: its worst-case leakage goes from 0.15 mA at 25 °C to 18 mA at 85 °C (at 20 V), and leakage heats it further.

## How many sensors?

Worst case is 6.0 V in, 80 % efficiency assumed. Each sensor takes 21.5 mA at most, or 31.5 mA with its + wire shorted to GND. From the pack that is 0.068 A or 0.099 A each.

| Limit | All + wires shorted | No faults |
|---|---|---|
| F1 at 75 % of 0.5 A | **3** | 5 |
| U1's switch, 0.96 A at worst | 7 | 10 |

F1 is the limit, not the boost. More than 3 sensors needs a bigger F1, and T3 repeated at the new load.

## Firmware

Volts on any ADC pin = 3.0 V × (that pin's count) / (`VREF_3V0`'s count). If `VREF_3V0` reads more than 5 % away from 3.0 V before correction, either U2 or the 3.3 V supply is wrong: flag it, and **no PT reading counts**.

## Parts

Stock read on 26 Dec unless dated. DK = DigiKey.ie, M = Mouser.ie.

| Ref | Part | Maker | Value | Stock |
|---|---|---|---|---|
| U1 | TPS61170DRVR | TI | Boost, WSON-6 2×2 mm | **JLC 31,501. DK 0. M has only the small-reel versions, TPS61170DRVT (31) and DRVTG4 (68), same chip** |
| U2 | LM4040BIM3X-3.0/NOPB | TI | 3.0 V ±0.2 %, SOT-23 | DK 3,773 |
| L1 | SRN5040-100M | Bourns | 10 µH, saturates at 2.3 A | DK 6,235 |
| D1 | MBR140SFT1G | onsemi | Schottky 40 V 1 A, SOD-123FL | M 78,741 |
| D2 | SMAJ16A | Littelfuse | TVS, 16 V working, 26 V clamp | M 6,282 |
| F1 | 0468.500NRHF | Littelfuse | 0.5 A slow, 63 V, 1206 | DK 11,302 |
| C1, C2 | GRM31CR71H475KA12L | Murata | 4.7 µF 50 V X7R 1206 | DK 241,787 |
| C3 | C0603C681J5GACTU | KEMET | 680 pF 50 V C0G 0603 | DK 209,913 |
| C4 | GCM188R71H104KA57J | Murata | 100 nF 50 V X7R 0603 | DK 5.4 M |
| R1 | RC0805FR-07113KL | Yageo | 113 kΩ 1 % 0805 | DK 3,905 |
| R2, R3 | RC0805FR-0710KL | Yageo | 10 kΩ 1 % 0805 | M 3.4 M (20 Dec) |
| R4 | RC0805FR-071KL | Yageo | 1 kΩ 1 % 0805 | DK 309 k (22 Dec) |

Every placed symbol carries `MPN` and `Manufacturer`. Symbols: KiCad's `Device` library, plus `lib/hipr-loop-supply.kicad_sym` for U1, U2, L1 and D2. Footprints: KiCad standard, except L1 and D1, drawn in `lib/hipr-loop-supply.pretty` from the makers' recommended pads.

Datasheets: [TPS61170](https://www.ti.com/lit/ds/symlink/tps61170.pdf), [LM4040-N](https://www.ti.com/lit/ds/symlink/lm4040-n.pdf), [SRN5040](https://www.bourns.com/docs/Product-Datasheets/SRN5040.pdf), [MBR140SF](https://www.onsemi.com/pdf/datasheet/mbr140sft1-d.pdf).

## ERC

Opened on its own, this sheet gives ERC messages that go away once a board places it: hierarchical labels with no parent sheet, labels on one pin only, U1's GND "not driven", and the `hipr-loop-supply` library not being in the project's tables.

## How we'll know it works

T1 and T2 are in [06-pt](../06-pt), because they need both sheets.

| # | Test | When | Pass |
|---|---|---|---|
| B2 | **Servo noise, before ordering.** `options.md` section 7: a ready-made boost module set to 15 V, resistors as sensors, a servo stalled on the same supply for 2 s | Once | Reading stays within ±2.4 mV (0.1 bar) |
| T3 | **Boost.** At 6.0 V and 8.4 V in, scope on `+15V_LOOP`, connect and disconnect 560 Ω (0.5 W) from a PT + wire to its return. Repeat with the other two + wires shorted to GND (full load), then with the scope on `PT_P` | First board | `+15V_LOOP` stays 14.5–15.7 V. Both settle within a couple of wobbles |
| T7 | **Runaway boost.** On a spare board, with 560 Ω (0.5 W) resistors as sensors: take R1 off and switch on, with a scope on `+15V_LOOP`. Stay clear of D2, which may get very hot | Once, **MUST if there's a spare board** | `+15V_LOOP` stays below 32 V, the sensors' limit, and F1 blows without anything burning |
| T4 | **Servo noise.** B2 again, on the real board | First board | Within ±2.4 mV |

**If B2 or T4 fails,** repeat it with a real PT5502 before changing the design. Resistors are the harsher test: they turn supply movement into signal (11 mV on the + wire is enough to fail), while a real sensor holds its current steady. A pass counts.

## Decided here, for review

* One boost for all the board's sensors: if it dies, they all go invalid together.
* TPS61170 instead of the LM27313 that `options.md` suggested, for its higher input limit.
* No linear regulator after the boost. B2 and T4 check that.
