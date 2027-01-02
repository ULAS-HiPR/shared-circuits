# 06 · Pressure transducer (PT)

Powers one pressure transducer and turns its signal into a voltage the MCU can read. **One per sensor:** Fajita places it three times, an e-reg twice. Each board also needs one [04-loop-supply](../04-loop-supply).

Sensor: ifm PT5502, 0–100 bar, 4–20 mA, two wires.

Proposed by Serafina, 26 Dec. Reviewed by Seán, 2 Jan. Replaces the 12 December draft. The options behind it are in [options.md](options.md).

## How it works

The sensor is a valve for current: 4 mA at 0 bar, 20 mA at 100 bar. The same two wires carry its power and its signal.

1. `+15V_LOOP` goes through the limiter U1 and out to the sensor on the **+ wire** (`PT_P`).
2. The current comes back on the **return wire** (`PT_N`) and through the shunt, R1 + R2 = 150 Ω.
3. The shunt turns it into a voltage: 4 mA gives 0.60 V, 20 mA gives 3.00 V.
4. R3 and C4 smooth it, and the MCU reads it on `PT_SIG`.

**Pressure in bar = `PT_SIG` / 0.024 V − 25**

## Each part and the fault it handles

| Part | Why |
|---|---|
| **U1** AL5809, 30 mA limiter | **Fault:** the + wire shorts to GND. Without U1 it would pull 15 V down for every sensor. Above the sensor's own 21.5 mA limit, so it doesn't affect a good sensor |
| **R1 + R2** 2 × 75 Ω, 0.1 % | The shunt. **Fault:** the return wire touches 8.4 V. That's 8.4² / 150 = 0.47 W, 0.235 W in each 0.52 W part. No single 150 Ω 0.1 % part that could take it was in stock |
| **R3** 4.7 k + **C4** 100 nF | 340 Hz filter |
| **D1** BAS70-04, with R3 | **Fault:** the return wire touches 8.4 V. R3 limits the current to about 1 mA, and D1 steers it into the 3.0 V reference (`VREF_3V0`), so the pin stays near 3.4 V. **An ADC pin's limit is 3.6 V, even on a "5 V tolerant" pin** (ST [AN4899](https://www.st.com/resource/en/application_note/an4899-stm32-microcontroller-gpio-hardware-settings-and-lowpower-consumption-stmicroelectronics.pdf), 5.2.2). D1 leaks a little, which looks like pressure: about 0.04 bar at 85 °C (typical, from its datasheet's Figure 2) |
| **R4** 100 k + **R5** 20 k, **C3** 100 nF | Measure the + wire (divided by 6) on `PT_SUPPLY`. **Fault:** a starved sensor, see below |
| **C1**, **C2** 100 nF 50 V | **Fault:** static from the cable. 8 kV from a person is about 0.8 µC, which moves 100 nF by only 8 V. Without C2 it could shift the shunt's value, and that would look like pressure |

### Why measure the + wire?

If the + wire touches 8.4 V, or the boost dies, the sensor gets less than the 8 V it needs. It may then send a **believable wrong reading** between 4 and 20 mA. The 15 V rail can't show this, because U1 separates it from the wire. The + wire can: it's 12.0 V or more when healthy, and 8.4 V or less in every bad case.

## Every wire fault

| Fault | What happens | How it shows |
|---|---|---|
| + wire to GND | U1 limits to 30 mA | 0 mA |
| + wire to return wire | 30 mA through the shunt (0.15 W) | Above 21 mA |
| Return wire to GND | Current skips the shunt | 0 mA |
| Either wire cut | No current | 0 mA |
| Return wire to 8.4 V | 56 mA through the shunt | Above 21 mA |
| + wire to 8.4 V | Sensor starved | `PT_SUPPLY` low |
| Boost dead | Sensor starved | `PT_SUPPLY` low |
| + wires of two sensors touch | Readings stay right, but a short now gets 60 mA | Not flagged |
| **Damp or damaged cable leaks from + to return** | Adds a little: 100 kΩ reads about 0.75 bar high | Only by the zero check below |
| **Two sensors' return wires touch** | Both read the average | **Not caught in use: accepted.** Give each sensor its own cable. T1 catches a wiring mistake |

## The connector

**Chosen by Seán, 2 January:** the Molex Nano-Fit, 3-way, single row. It isn't the 3-way Micro-Fit, because [11-servo-out](https://github.com/ULAS-HiPR/shared-circuits/pull/9) uses that one for the servos, and a servo's plug would fit a sensor's socket. The sensor's own plug is M12.

| Contact | Wire |
|---|---|
| 1 | `PT_P`, the + wire |
| 2 | Empty, so the two wires aren't next to each other |
| 3 | `PT_N`, the return wire |

| Part | Number |
|---|---|
| Board header, standing up | 1053091103. KiCad footprint: `Molex_Nano-Fit_105309-xx03`, in `Connector_Molex` |
| Board header, lying flat | 1053131103. KiCad footprint: `Molex_Nano-Fit_105313-xx03`, in `Connector_Molex` |
| Plug on the lead | 1053071203, with 1053002100 crimps (20 to 22 AWG) |
| Ready-made lead, for the bench | 145130-0301, 150 mm with a plug at each end. Cut it in two |

| Option | Why not |
|---|---|
| Micro-Fit, 3-way | The same plug as the servos' |
| Micro-Fit, 2-way | The same plug as Burrito's on/off loop |
| Nano-Fit, 2-way | The same plug as Burrito's battery lead |
| Gecko, 16-way (6, 10 and 12 are taken) | The strongest lock, but 16 contacts for 2 wires |
| M12 on the board | Screws down, but big, and about €29 each |

* **The downside:** it latches, it doesn't screw down. Seán: a latch is enough, because Burrito's battery lead has one too.
* **For the harness:** wiring beside the nitrous tank needs PTFE insulation (EuRoC LV-0500), so we crimp the flight leads ourselves. Use 22 AWG PTFE wire, 1.57 mm or less over the insulation. Molex only names PVC wire for its crimp tool (63827-5600), so **first crimp a few on PTFE wire and pull on them**.
* Every pressure sensor has the same plug, so leads can still be swapped. The labels and the unplug test (T6) cover that.

## Firmware: when does a reading count?

All of these:

1. `PT_SUPPLY` is above **1.92 V** (11.5 V on the wire);
2. `PT_SIG` is between **0.54 and 3.15 V** (3.6–21 mA);
3. the raw ADC count is **below 4080** of 4095. The ADC can't read above its own supply, so with a low 3.3 V supply a fault could sit just under 3.15 V;
4. **0.2 s** have passed since power-on, **and since check 1, 2 or 3 last failed**. A wire that breaks for a moment restarts the sensor, and what it sends while starting isn't specified;
5. `VREF_3V0` is good (see [04-loop-supply](../04-loop-supply)). If it isn't, no PT reading counts.

Correct both voltages with `VREF_3V0`. Read 1,000 times a second and log it. Act only on 3 good readings in a row, because `PT_SUPPLY` lags a fault by about 1 ms.

**Zero check:** read each sensor just before fill, at zero pressure, and subtract what it says. If it's more than **2 bar** from zero, don't subtract it: treat the channel as faulty.

**Chamber check, to catch swapped leads:** once the tank is full and before ignition, the chamber must still read about 0 bar. If it doesn't, don't light. That's the last check: the unplug test (T6) finds swapped leads while the tanks are still empty.

**Warning only:** `PT_SUPPLY` above 2.7 V (16 V) means the boost is running away. The reading is still right, but the boost needs replacing.

## Connections

| Label | In / out | What |
|---|---|---|
| `+15V_LOOP` | in | From 04-loop-supply |
| `VREF_3V0` | in | 3.0 V from 04-loop-supply, for D1 |
| `GND` | in | Ground |
| `PT_P` | out | + wire, to the sensor |
| `PT_N` | in | Return wire, from the sensor |
| `PT_SIG` | out | Pressure signal, to an ADC pin |
| `PT_SUPPLY` | out | + wire voltage / 6, to an ADC pin |

## Per board

* `PER BOARD:` `PT_SIG` and `PT_SUPPLY` on ADC pins, internal pull-ups and pull-downs off.
* `PER BOARD:` **label both ends of every sensor's lead**, the socket on the board and the sensor's body with the same name, for example CHAMBER or TANK. Swapped leads both read fine, and the tank's 32 bar is over the 17 bar that releases the clamps.
* `PER BOARD:` ADC pins: two per sensor, plus one for `VREF_3V0`. That's 7 on Fajita and 5 on an e-reg.
* `PER BOARD:` the connector goes on the board's main sheet (as in 07-tc), one per sensor. **Use the same one on every board: see [The connector](#the-connector).** No other harness connector on the board may be a 3-way single-row Nano-Fit.
* `PER BOARD:` run each sensor's two wires as their own twisted pair, away from servo power.

**Layout:** C1 and C2 at the connector, C3 and C4 at the MCU pins. R2's ground end straight to the ground plane. At least 10 × 10 mm of copper with vias on U1: it takes about 0.5 W while a cable is shorted. Its 0.68 W rating assumes that much copper, at 25 °C. In 60 °C air it would reach about 134 °C, over the recommended 125 °C but under the 175 °C maximum.

**U1's direction:** the stripe is **OUT**, pin 2 (datasheet p. 11). KiCad's own `D_PowerDI-123` footprint has pin 1 at the stripe, so it would fit U1 backwards. Use `lib/hipr-pt.pretty/PowerDI123_AL5809`.

## How accurate is it?

The sensor itself is ±0.8 bar at any pressure, plus temperature drift. At 17 bar this circuit adds up to about ±0.1 bar from the shunt, plus the reference's error (0.08 bar at 25 °C, see 04), plus the ADC's own (one step is 0.03 bar).

## Parts (one channel)

Stock read on 26 Dec unless dated. DK = DigiKey.ie, M = Mouser.ie.

| Ref | Part | Maker | Value | Stock |
|---|---|---|---|---|
| U1 | AL5809-30QP1-7 | Diodes Inc. | 30 mA ±5 % limiter, PowerDI123 | DK 1,725 |
| D1 | BAS70-04LT1G | onsemi | Dual Schottky diode, SOT-23 | DK lists it, with the same part from Vishay, ST and Diotec as substitutes (1 Jan, counts varied by page: check before ordering) |
| R1, R2 | TNPW120675R0BEEA | Vishay | 75 Ω 0.1 % 25 ppm 1206, 0.52 W | DK 8,056 |
| R3 | RC0805FR-074K7L | Yageo | 4.7 kΩ 1 % 0805 | DK 680,780 |
| R4 | RC0805FR-07100KL | Yageo | 100 kΩ 1 % 0805 | DK 376 k (22 Dec) |
| R5 | RC0805FR-0720KL | Yageo | 20 kΩ 1 % 0805 | DK 137,595 |
| C1–C4 | GCM188R71H104KA57J | Murata | 100 nF 50 V X7R 0603 | DK 5.4 M |

Every placed symbol carries `MPN` and `Manufacturer`. Symbols: KiCad's `Device` library, plus `lib/hipr-pt.kicad_sym` for U1 and D1. Footprints: KiCad standard, except U1.

Datasheets: PT5502 ([2023, French](https://docs.rs-online.com/aa2f/A700000015275299.pdf), [2016, English](https://static.mercateo.com/f9/ad2a47bdb38d422d92162af0181f7569/pdf/ifmpt5502_en.pdf)), [AL5809](https://www.farnell.com/datasheets/2040081.pdf), [BAS70-04](https://www.onsemi.com/pdf/datasheet/bas70-04lt1-d.pdf), [STM32H563 (DS14258)](https://www.st.com/resource/en/datasheet/stm32h563mi.pdf).

## ERC

Opened on its own, this sheet gives ERC messages that go away once a board places it: hierarchical labels with no parent sheet, labels on one pin only, and the `hipr-pt` library not being in the project's tables.

## How we'll know it works

0.1 bar is 2.4 mV on the shunt. B2, T3 and T4 are in [04-loop-supply](../04-loop-supply).

| # | Test | When | Pass |
|---|---|---|---|
| B1 | **Real sensor, before ordering.** One PT5502 on a 15 V bench supply, 150 Ω in the return wire, multimeter, no pressure. Then lower the supply slowly to 5 V | Once | 0.58–0.62 V at 15 V. Write down the switch-on current, and what it reads below 11 V |
| T1 | **Function.** Power off: measure `PT_N` to GND. Power on, one channel at a time: unplugged, then 560 Ω (0.5 W) in place of the sensor, then + to GND through a multimeter on its mA range for a few seconds | Every board | 150 Ω within the meter's accuracy. Unplugged: 0 mA, flagged. 560 Ω: + wire at least 12.0 V, ADC within 20 mV of a multimeter, other channels stay at 0 mA. Shorted: 28–32 mA (U1 fitted backwards probably wouldn't limit) |
| T2 | **Faults.** 1 minute each: + to GND, + to return, return to GND, 8.4 V on +, 8.4 V on return | **MUST, first board** | With 8.4 V on return, `PT_SIG` stays below 3.6 V and above 3.15 V. Each is flagged, other channels move less than 2.4 mV (see the note in 04 if not), T1 passes afterwards |
| T5 | **Real pressure.** Against a gauge at 0 bar and one working pressure, with propulsion | Every sensor | Within ±1.3 bar, plus the gauge's own error |
| T6 | **Swapped leads.** Unplug one sensor at the sensor end | **MUST**, in the workshop and on the pad before filling, after any lead is connected | The matching name, and only that one, shows a broken wire |
| T8 | **Plug fit.** By hand, try the sensor's plug in every other socket on the board, and every other plug in the sensor's socket. Include the two battery plugs from the same family: Burrito's 2-way and Churro's 4-way | First board | None goes in |

T2: U1 pushes about 30 mA back into the 8.4 V supply, and a bench supply can't absorb that. Put 220 Ω (1 W) across it and set its limit to 150 mA.

Not covered by U1's datasheet: 100 nF on its output (T3 checks it), and its output being pushed above its input by static. If an ESD gun is available: 8 kV on each sensor wire, then T1.

## Decided here, for review

* Measure each sensor's + wire, not the 15 V rail: it catches one more fault, for one ADC pin per sensor.
* A return wire touching 8.4 V: the shunt is sized to survive it.
* No op-amp and no separate ADC: C4 supplies the ADC's gulp of charge, and the sensor's own error is 24 times one ADC step.

## Still open

| Question | Who |
|---|---|
| Do we have the crimp tool, Molex 63827-5600? He's looking in the workshop | Seán |
| How fast does the chamber fill? Only changes how often firmware decides, not this circuit | James |
