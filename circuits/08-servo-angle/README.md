# 08 · Servo angle

Reads the angle of one servo's output shaft. One snippet is one channel.
Used on: the two e-regs, one channel each (James, 19 Dec: the two e-reg valves are the only ones that turn to angles). Fajita's on/off valves use [10-valve-switch](../10-valve-switch) instead.

Proposed by Serafina, 22 Dec. Not reviewed yet.

## Two parts, one folder

|Part|Where it goes|File|Status|
|-|-|-|-|
|**Receiving end** (this snippet)|On the e-reg board, between the MCU and the sensor's connector|`servo-angle.kicad\_sch`|Drafted|
|**Sensor PCB**|A small separate board on the servo bracket, centred over the shaft|to come|Not drawn yet|

The sensor PCB is a whole small board, not a snippet. It's in this folder on purpose, so the angle sensor lives in one place.

## How it works

1. A diametrically magnetised magnet is glued to the servo's output shaft.
2. The **MT6701** Hall angle sensor on the sensor PCB sits centred over it and measures which way the field points.
3. The MCU reads the angle over **SSI**: it pulls chip select low and clocks out a 24-bit frame:

|In order sent|What|
|-|-|
|14 bits `D\[13:0]`|Angle (0–16383 = 0–360°)|
|4 bits `Mg\[3:0]`|Status. `Mg\[1:0]`: 0 field OK, 1 too strong, 2 too weak, 3 undefined. `Mg\[2]`: push button (unused). `Mg\[3]`: loss of track|
|6 bits `CRC\[5:0]`|CRC, polynomial x⁶ + x + 1, over the 18 bits before it|

Source: MT6701 datasheet (MagnTek), SSI section.

**Reading rate:** one read takes 24 clock cycles, 240 µs at the 100 kHz clock we chose (the sensor itself allows far faster), so firmware can read well over 1000 times a second. The servo moves about 0.3° per millisecond (below), so that is far more than enough.

## Why SSI, not analogue or PWM

All three are fast enough. The servo turns at most 52 RPM ≈ 312 °/s, so in 1 ms it moves only about 0.3°. Seán asked for a few degrees.

What decides it is **whether a bad reading shows up as bad**:

|Output|Corrupted reading|Loose magnet|Broken wire|
|-|-|-|-|
|Analogue|Looks like a real angle|Looks like a real angle|Can look like 0° or 360°|
|PWM|Looks like a real angle|Looks like a real angle|No edges, so detected|
|**SSI**|**CRC fails**|**`Mg\[1:0]` says so**|**Rejected by the checks in "For firmware"**|

SSI costs three signal wires instead of one. Over the expected 0.5–3 m of cable, logic-level SSI works with a slow clock and series resistors (below). PWM would only win if the cable got long enough to need differential drivers (tens of metres), or if pins ran out.

## The circuit: each part and the fault it handles

Start with the simplest version: five wires straight from the MCU to the sensor (3.3 V, GND, CLK, CSN, DO). Each part below is added for one fault.

|Part|Fault|What it does|
|-|-|-|
|**U1 TPS2553** current-limited switch|Cable's 3.3 V wire shorted to GND would pull down the board's `+3V3` and reset the MCU|Limits `SNS\_3V3` to 75 mA typ (50–100 mA): ILIM is tied to IN, so no set resistor. `\~FAULT` goes low after 7.5 ms typ (3–11 ms) of overcurrent, so the board knows. Burrito uses the same part to feed rails that leave the board.|
|**R6 100 kΩ** on EN|A hung sensor, or a short that firmware wants to cut|Holds EN high, so the sensor is on by default. Firmware can drive `ANG\_PWR\_EN` low to switch the sensor off: to power-cycle it, or to stop U1 sitting in current limit (up to 0.33 W) on a shorted cable.|
|**C1 1 µF, C2 100 nF**|—|U1's input and output capacitors. The datasheet asks for extra input ceramic when ILIM is tied to IN.|
|**R1–R3 1 kΩ**|(a) On the clock and chip-select lines, ringing on a long cable could add an edge. (b) A signal wire touching the 8.4 V servo supply|(a) R1 and R2 sit at the driving end: with \~300 pF of cable, τ = 1 kΩ × 300 pF = 0.3 µs, so edges are slowed and damped, well inside a 5 µs half-bit at 100 kHz. R3 is at the receiving end of DO, so it protects but doesn't damp; DO is read half a bit after it changes, so ringing has settled. (b) With U2 holding the pin at \~4.2 V: (8.4 − 4.2) V / 1 kΩ ≈ 4.2 mA, 18 mW. Worst case, the MCU driving SCK or CS low when 8.4 V lands: 8.4 mA, 70 mW, inside the 0805's 125 mW and the pin's 20 mA. 0805 for its 150 V rating.|
|**R4, R5 10 kΩ** pull-ups, cable side of CSN and DO|MCU in reset (its pins float), or cable unplugged|R4 keeps CSN high, so the sensor stays deselected. R5 makes an unplugged data line read all 1s: `Mg\[1:0]` = 3 (undefined), so it's rejected. External, because the MCU's internal pull-ups must be off on these pins (see "Per board"). Same pattern as 10-valve-switch.|
|**U2 USBLC6-4SC6** ESD array, MCU side of R1–R3|ESD or 8.4 V on a signal wire|Steers each line into `+3V3` or GND through diodes, and an internal Zener clamps the `+3V3` side. Rated to IEC 61000-4-2 level 4 (includes 8 kV contact), which a general diode isn't. One part covers all three lines (IO4 unused). In the 8.4 V fault it holds the pin at about 3.3 + 0.86 ≈ 4.2 V.|
|**D4 TPD1E04U04** ESD diode on `SNS\_3V3`|ESD down the cable's 3.3 V wire would hit U1's OUT pin, which has no resistor or clamp in front of it|Breaks down at 6.2 V typ (4.5–7.5 V) and dumps the pulse to GND. Chosen for its low clamping voltage: 5.3 V at 1 A, 8.9 V at 16 A. U1's own IEC 8 kV rating was tested on TI's evaluation board with "external capacitance" of unstated size, so we don't rely on it. Working voltage 3.6 V, so it never conducts at 3.3 V.|

Handled without a part:

* **Loose or moved magnet:** `Mg\[1:0]` = 1 or 2.
* **All-0 frames.** A data wire shorted to GND, no clock reaching the sensor, or a shorted sensor supply (the unpowered sensor drags DO low) can all give a frame of 0s. If the CRC starts from 0, that frame passes the CRC check and looks like 0° with status OK. Fix: program the MT6701's zero so 0° is outside the valve's travel, so a real reading is never 0, and reject any all-0 frame. While `ANG\_PWR\_FLT` is low, reject every read too.
* **More than one channel on a board:** give each its own SPI peripheral, so one bad cable can't take another sensor down. This also avoids relying on DO going high-impedance when deselected, which the datasheet doesn't confirm. (Each e-reg has one channel, so this only matters if the snippet is reused.)

## Connections

|Label|In / out|What|
|-|-|-|
|`+3V3`|in|Logic supply: feeds U1, U2's VBUS and the pull-ups|
|`GND`|in|Ground|
|`ANG\_SCK`|in|SSI clock from the MCU|
|`ANG\_CS`|in|Chip select from the MCU|
|`ANG\_MISO`|out|Angle data to the MCU|
|`ANG\_PWR\_EN`|in|Sensor supply on/off from the MCU. High or floating = on|
|`ANG\_PWR\_FLT`|out|U1's fault flag, open drain, low = sensor supply in overcurrent|
|`SNS\_3V3`|out|Current-limited supply down the cable to the sensor|
|`SNS\_CLK`|out|Clock down the cable|
|`SNS\_CSN`|out|Chip select down the cable|
|`SNS\_DO`|in|Data back up the cable|

**Naming:** each signal has two names because a part sits between them. MCU side = `ANG\_` plus the MCU's SPI names; cable side = `SNS\_` plus the MT6701's pin names.

## Per board

* `PER BOARD:` `ANG\_SCK`, `ANG\_CS` and `ANG\_MISO` on **FT (5 V-tolerant)** pins, with their **internal pull-ups and pull-downs off**. In the 8.4 V fault U2 holds them at about 4.2 V, and DS14258 (Table 17, note 6) allows an FT pin above 4 V only with its internal pulls disabled. Avoid the debug pins (PA13, PA14, PA15, PB3, PB4), which have pulls enabled out of reset (inferred from STM32 convention; check the reference manual).
* `PER BOARD:` the connector to the sensor cable goes on the board's main sheet (as in 07-tc). It must be keyed, shrouded and locking, and its **contact count must differ from every other harness connector on that board**, so no plug fits the wrong socket (Ogma2 D-19Nov.5). The cable has 5 wires; Harwin's Gecko G125 range starts at 6 contacts, and CAN uses 6 and 10-valve-switch 10, so pick another count and leave the spare pins unconnected. Place D4 and C2 close to the connector.
* `03-3v3`: allow up to **0.1 A extra per channel** while a sensor cable is shorted. In the 8.4 V fault, up to about 4.2 mA per signal line (12.6 mA per channel) flows *into* `+3V3` through U2: the board's own `+3V3` load must be larger than that, or the rail rises (the same condition as 10-valve-switch).

## Parts (one channel)

|Ref|Part|Maker|Value|Stock|
|-|-|-|-|-|
|U1|TPS2553DBVR|TI|Current-limited switch, SOT-23-6|DigiKey, 5165 (22 Dec)|
|U2|USBLC6-4SC6|ST|4-line ESD array, SOT-23-6|DigiKey, 136 k; RS Ireland, 920 (22 Dec)|
|D4|TPD1E04U04DPYR|TI|ESD diode, 3.6 V working, X1SON-2 (0402 size)|DigiKey, 27 k (22 Dec)|
|C1|GCM188R71C105KA64D|Murata|1 µF 16 V X7R 0603|DigiKey, 934 k (22 Dec)|
|C2|GCM188R71H104KA57J|Murata|100 nF 50 V X7R 0603 (as 10-valve-switch)|Mouser.ie, 235 k (20 Dec)|
|R1–R3|RC0805FR-071KL|Yageo|1 kΩ 1 % 0805, 150 V|DigiKey.ie, 309 k (22 Dec)|
|R4, R5|RC0805FR-0710KL|Yageo|10 kΩ 1 % 0805|DigiKey, 1.96 M (22 Dec)|
|R6|RC0805FR-07100KL|Yageo|100 kΩ 1 % 0805|DigiKey, 376 k (22 Dec)|

Symbols: KiCad's `Device` library for R and C. TPS2553DBVR (copied from Ogma2's checked symbol), TPD1E04U04 (pin 1 IO, pin 2 GND, TI SLVSDG4B) and USBLC6-4SC6 (1 IO1, 2 GND, 3 IO2, 4 IO3, 5 VBUS, 6 IO4, from ST's functional diagram) in `lib/hipr-servo-angle.kicad\_sym`. Every placed symbol carries `MPN` and `Manufacturer`. Footprints: KiCad standard (`SOT-23-6`, `R\_0805`, `C\_0603`), except D4: `lib/hipr-servo-angle.pretty/TI\_DPY0002A\_X1SON-2`, drawn from TI's example board layout for the DPY0002A package (TPD1E04U04 datasheet): two 0.3 × 0.5 mm pads at 0.7 mm pitch, R0.05 corners, non-solder-mask-defined with 0.07 mm mask clearance, stencil openings the same as the pads on a 0.1 mm stencil. The silk line marks pin 1 (IO). TI marks the pitch as a reference value, so check it against the drawing before ordering.

Datasheets: MT6701 (MagnTek), [TPS2553 (SLVS841)](https://www.ti.com/lit/ds/symlink/tps2553.pdf), [TPD1E04U04 (SLVSDG4B)](https://www.ti.com/lit/ds/symlink/tpd1e04u04.pdf), [USBLC6-4 (ST)](https://www.st.com/resource/en/datasheet/usblc6-4.pdf), [STM32H563 (DS14258)](https://www.st.com/resource/en/datasheet/stm32h563mi.pdf).

## For firmware

* **SSI timing:** clock ≤ 100 kHz, idling high. At least 100 ns from CS falling to the first clock edge, and at least half a clock period (5 µs at 100 kHz) from the last clock edge to CS rising (MT6701 §6.7.1). The datasheet contradicts itself on which edge to sample; confirm the SPI mode on the bench with a logic analyser (T1).
* **Pins:** no internal pull-ups or pull-downs on `ANG\_SCK`, `ANG\_CS`, `ANG\_MISO`. Internal pull-up on `ANG\_PWR\_FLT`. `ANG\_PWR\_EN` high (or left floating) = sensor on.
* **Every read, reject it unless:** the CRC passes, `Mg\[1:0]` = 0, `Mg\[3]` = 0 (no loss of track), the frame isn't all 0s, and `ANG\_PWR\_FLT` is high.
* **Setup:** program the sensor's zero so 0° lies outside the valve's travel.
* **Recovery:** if reads keep failing, switch the sensor off with `ANG\_PWR\_EN`, wait, and switch it back on.
* The CRC's initial value isn't in the datasheet. Find it on the bench (T1).

## How we'll know it works

|#|Test|When|Pass|
|-|-|-|-|
|T1|**Function.** Turn the magnet through 360°. Then: unplug the sensor; short `SNS\_DO` to GND; short `SNS\_DO` to 3.3 V; toggle `ANG\_PWR\_EN` off and on. Check the SPI mode and CS timing with a logic analyser.|Every board|Angle follows smoothly, CRC passes, `Mg\[1:0]` = 0. Each fault: every read rejected. After `ANG\_PWR\_EN` toggles, readings come back.|
|T2|**Faults.** At the connector: short `SNS\_3V3` to GND; put 8.4 V (bench supply, 50 mA limit) on each signal pin, 1 min each.|First board|`ANG\_PWR\_FLT` goes low within 3–11 ms and every read is rejected, including before the flag goes low. `+3V3` stays in regulation. MCU pins stay ≤ 4.5 V. T1 passes afterwards.|
|T3|**Cable noise.** 3 m cable, servo running under load next to the sensor, 10 000 reads.|First board|Zero CRC failures (or record the rate).|
|T4|**Vibration.** Flight bracket, magnet and harness, on a shaker or a static fire, logging the angle.|Once, on the flight assembly|No rejected reads; magnet and bracket still in place.|
|T5|**ESD**, if an ESD gun is available: 8 kV contact on each connector pin, then T1.|Once|T1 passes.|

## Decided here, for review

* **SSI** output, for the reasons above.
* TPS2553 + TPD1E04U04 on the sensor supply, with EN under firmware control (on by default).
* 1 kΩ on each signal line, 10 kΩ pull-ups on CSN and DO, and one USBLC6-4SC6 ESD array on the MCU side.
* Two parts in one folder: this snippet plus the sensor PCB.

## Accepted risks and choices

* **8.4 V on the cable's 3.3 V wire** is beyond the TPS2553's 7 V absolute maximum, so U1 may fail. It does switch off when OUT rises about 135 mV above IN, which protects `+3V3`, if it survives. Mitigation: **route the sensor cable separately from servo power.** No simple part both passes 3.3 V with almost no drop and survives 8.4 V pushed back into its output. D4 would also conduct and likely fail shorted; to U1 that then looks like an ordinary short to GND, which it limits. The sensor's own pins are not protected against 8.4 V either: the board survives, the sensor may not.
* **ESD array, not plain clamp diodes:** 10-valve-switch uses plain SBAT54S clamps, but its input is slow and has a 100 nF capacitor that soaks up an ESD spark's charge. SSI lines can't have that capacitor, and the 0805 resistor can arc across at 8 kV, so this snippet uses an ESD-rated array instead. Cost: one more BOM line for the board, and a fault clamp about 0.5 V higher (FT pins cover it).
* **D4 is a data-line ESD part** (0.5 pF, 2.5 A surge) used on a supply rail. It's chosen for its low clamp; a rail TVS with a bigger surge rating would clamp higher. Its ESD clamp at 16 A (8.9 V) briefly exceeds U1's 7 V absolute maximum, so keep D4 and C2 close to the connector.

## Still open

|Question|Who|
|-|-|
|Sensor PCB: schematic and layout, including whether DO gets a series resistor|Serafina|
|Magnet, bracket and gap at each e-reg servo|Serafina, with propulsion|



