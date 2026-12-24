# 08 · Servo angle

Reads the angle of one servo's output shaft. One snippet is one channel.
Used on: the two e-regs, one channel each (James, 19 Dec: the two e-reg valves are the only ones that turn to angles). Fajita's on/off valves use [10-valve-switch](../10-valve-switch) instead.

Proposed by Serafina, 22 Dec. Not reviewed yet.

**Changed 24 Dec:** the sensor is now Infineon's **TLE5012B E5000** instead of the MT6701. No parts changed on this snippet. Two labels were renamed, R4 and R5 are now fed from `SNS\_3V3` instead of `+3V3`, and the notes and this README were updated. See "Why this chip".

## Two parts, one folder

|Part|Where it goes|File|Status|
|-|-|-|-|
|**Receiving end** (this snippet)|On the e-reg board, between the MCU and the sensor's connector|`servo-angle.kicad\_sch`|Drafted|
|**Sensor PCB**|A small separate board, centred over the valve's shaft|[`sensor-pcb/`](sensor-pcb)|Schematic drafted, not laid out yet|

The sensor PCB is a whole small board, not a snippet. It's in this folder on purpose, so the angle sensor lives in one place.

## How it works

1. A diametrically magnetised magnet (its north and south poles are on opposite sides, not on its two faces) turns with the valve.
2. The **TLE5012B E5000** angle sensor on the sensor PCB sits centred over it and measures which way the field points. It is a GMR (giant magnetoresistance) sensor: its resistance changes with the direction of the field. Nothing touches, so nothing wears.
3. The MCU reads the angle over **SSC** (Infineon's name for SPI with one shared, two-way data wire). It pulls chip select low, sends a 16-bit command, then the sensor answers on the same wire:

|In order|Who sends|What|
|-|-|-|
|16 bits: command|MCU|`0x8021` = read the angle register|
|16 bits: data|Sensor|The lower 15 bits are the angle: 0-32767 = 0-360°|
|4 bits: status|Sensor|No reset, no system error, no interface error, angle valid. **1 = OK, 0 = fault**|
|4 bits: sensor number|Sensor|Which sensor answered|
|8 bits: CRC|Sensor|Checksum: polynomial x⁸ + x⁴ + x³ + x² + 1, start value 0xFF, result inverted|

Source: TLE5012B datasheet and user manual (Infineon), SSC sections.

**Reading rate:** one read takes 48 clock cycles, about 0.5 ms at the 100 kHz clock we chose (the sensor allows up to 8 MHz). The servo turns at most 52 RPM ≈ 312 °/s, so it moves about 0.15° in that time.

## Why this chip

* The MT6701 is out of stock at DigiKey, and we found no listing at Mouser.
* Accuracy: 1.9° worst case over temperature and lifetime. A few degrees is enough (Seán, 16 Dec). Mounting error comes on top, so centring matters.
* A data wire stuck at 0 or at 1 always fails the checks, so the sensor's zero doesn't need programming.
* It uses the same five wires and runs from 3.0-5.5 V.
* **It must be the E5000.** Other versions (E1000) have *autocalibration* on: the chip corrects itself, but only if the magnet regularly makes full turns. Our valve doesn't. The E5000 has it off.
* Stock: DigiKey.ie, about 17 000 (24 Dec).
* Backup: TLI5012B E1000, with firmware switching autocalibration off after every power-up. It isn't a straight swap: it drives pins 1 and 8, which the sensor PCB grounds for the E5000.

## Why a serial link, not analogue or PWM

All three are fast enough. What decides it is **whether a bad reading shows up as bad**:

|Output|Corrupted reading|Broken wire|
|-|-|-|
|Analogue|Looks like a real angle|Can look like 0° or 360°|
|PWM|Looks like a real angle|No edges, so detected|
|**Serial (SSC)**|**CRC fails**|**CRC fails**|

It costs three signal wires instead of one. Over the expected 0.5-3 m of cable it works with a slow clock and series resistors (below).

## The circuit: each part and the fault it handles

Start with the simplest version: five wires straight from the MCU to the sensor (3.3 V, GND, clock, chip select, data). Each part below is added for one fault.

|Part|Fault|What it does|
|-|-|-|
|**U1 TPS2553** current-limited switch|Cable's 3.3 V wire shorted to GND would pull down the board's `+3V3` and reset the MCU|Limits `SNS\_3V3` to 75 mA typ (50–100 mA): ILIM is tied to IN, so no set resistor. `\~FAULT` goes low after 7.5 ms typ (3–11 ms) of overcurrent, so the board knows. Burrito uses the same part to feed rails that leave the board.|
|**R6 100 kΩ** on EN|A hung sensor, or a short that firmware wants to cut|Holds EN high, so the sensor is on by default. Firmware can drive `ANG\_PWR\_EN` low to switch the sensor off: to power-cycle it, or to stop U1 sitting in current limit (up to 0.33 W) on a shorted cable.|
|**C1 1 µF, C2 100 nF**|—|U1's input and output capacitors. The datasheet asks for extra input ceramic when ILIM is tied to IN.|
|**R1–R3 1 kΩ**|(a) On the clock and chip-select lines, ringing on a long cable could add an edge. (b) A signal wire touching the 8.4 V servo supply|(a) R1 and R2 sit at the driving end: with \~300 pF of cable, τ = 1 kΩ × 300 pF = 0.3 µs, so edges are slowed and damped, well inside a 5 µs half-bit at 100 kHz. R3 does the same when the MCU sends the command. When the sensor answers, R3 is at the receiving end, so it protects but doesn't damp; data is read half a bit after it changes, so ringing has settled. R3 also limits the current to 3.3 mA if both ends ever drive the data wire at once. (b) With U2 holding the pin at \~4.2 V: (8.4 − 4.2) V / 1 kΩ ≈ 4.2 mA, 18 mW. Worst case, the MCU driving SCK or CS low when 8.4 V lands: 8.4 mA, 70 mW, inside the 0805's 125 mW and the pin's 20 mA. 0805 for its 150 V rating.|
|**R4, R5 10 kΩ** pull-ups, cable side of CSN and DATA|MCU in reset (its pins float), or cable unplugged|R4 keeps CSN high, so the sensor stays deselected. R5 makes an unplugged data line read all 1s, which fails the CRC, so it's rejected. External, because the MCU's internal pull-ups must be off on these pins (see "Per board"). **Fed from `SNS\_3V3`, so they switch off with the sensor.** From `+3V3` they would push current into the switched-off sensor through its signal pins (*back-powering*): its pins may not go more than 0.5 V above its supply, and a half-powered sensor may not reset cleanly.|
|**U2 USBLC6-4SC6** ESD array, MCU side of R1–R3|ESD or 8.4 V on a signal wire|Steers each line into `+3V3` or GND through diodes, and an internal Zener clamps the `+3V3` side. Rated to IEC 61000-4-2 level 4 (includes 8 kV contact), which a general diode isn't. One part covers all three lines (IO4 unused). In the 8.4 V fault it holds the pin at about 3.3 + 0.86 ≈ 4.2 V.|
|**D4 TPD1E04U04** ESD diode on `SNS\_3V3`|ESD down the cable's 3.3 V wire would hit U1's OUT pin, which has no resistor or clamp in front of it|Breaks down at 6.2 V typ (4.5–7.5 V) and dumps the pulse to GND. Chosen for its low clamping voltage: 5.3 V at 1 A, 8.9 V at 16 A. U1's own IEC 8 kV rating was tested on TI's evaluation board with "external capacitance" of unstated size, so we don't rely on it. Working voltage 3.6 V, so it never conducts at 3.3 V.|

Handled without a part:

* **Data wire stuck at 0 or 1** (shorted to GND or 3.3 V, unplugged, or an unpowered sensor): the frame reads all 0s or all 1s. Both fail the CRC (calculated for the angle and status reads), and all 0s also reads as "fault" in the status bits.
* **Lost magnet:** the sensor checks the field strength and clears its system-error bit. *This isn't guaranteed:* the datasheet's no-magnet signal (up to 4096) overlaps its smallest valid one (3922). So firmware also reads the field strength (`D\_MAG`) and compares it with the value stored for that unit, and the magnet must be held mechanically, not only glued.
* **More than one channel on a board:** give each its own SPI peripheral, so one bad cable can't take another sensor down. (Each e-reg has one channel, so this only matters if the snippet is reused.)

## Connections

|Label|In / out|What|
|-|-|-|
|`+3V3`|in|Logic supply: feeds U1, R6 and U2's VBUS|
|`GND`|in|Ground|
|`ANG\_SCK`|in|Clock from the MCU|
|`ANG\_CS`|in|Chip select from the MCU, low = selected|
|`ANG\_DATA`|both ways|Command from the MCU, angle data back|
|`ANG\_PWR\_EN`|in|Sensor supply on/off from the MCU. High or floating = on|
|`ANG\_PWR\_FLT`|out|U1's fault flag, open drain, low = sensor supply in overcurrent|
|`SNS\_3V3`|out|Current-limited supply down the cable to the sensor. Also feeds R4 and R5|
|`SNS\_CLK`|out|Clock down the cable|
|`SNS\_CSN`|out|Chip select down the cable|
|`SNS\_DATA`|both ways|Data on the cable|

**Naming:** each signal has two names because a part sits between them. MCU side = `ANG\_`, cable side = `SNS\_`. On the TLE5012B, `SNS\_CLK` goes to its SCK pin, `SNS\_CSN` to CSQ and `SNS\_DATA` to DATA.

## Per board

* `PER BOARD:` `ANG\_SCK`, `ANG\_CS` and `ANG\_DATA` on **FT (5 V-tolerant)** pins, with their **internal pull-ups and pull-downs off**. In the 8.4 V fault U2 holds them at about 4.2 V, and DS14258 (Table 17, note 6) allows an FT pin above 4 V only with its internal pulls disabled. Avoid the debug pins (PA13, PA14, PA15, PB3, PB4), which have pulls enabled out of reset (inferred from STM32 convention; check the reference manual).
* `PER BOARD:` `ANG\_DATA` goes to the SPI peripheral's **MOSI** pin. An STM32 master in half-duplex (one two-way data wire) uses MOSI, not MISO. Check it in the reference manual or CubeMX when assigning pins.
* `PER BOARD:` the connector to the sensor cable goes on the board's main sheet (as in 07-tc). It must be keyed, shrouded and locking, and its **contact count must differ from every other harness connector on that board**, so no plug fits the wrong socket (Ogma2 D-19Nov.5). The cable has 5 wires; Harwin's Gecko G125 range starts at 6 contacts, and CAN uses 6 and 10-valve-switch 10, so use the same 12-contact Gecko-SL and pinout as the [sensor PCB](sensor-pcb). Place D4 and C2 close to the connector.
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

Datasheets: [TLE5012B (Infineon, Rev 2.1)](https://docs.rs-online.com/1fce/A700000014359312.pdf) and its [user manual (Rev 1.2)](https://www.farnell.com/datasheets/2700287.pdf), [TPS2553 (SLVS841)](https://www.ti.com/lit/ds/symlink/tps2553.pdf), [TPD1E04U04 (SLVSDG4B)](https://www.ti.com/lit/ds/symlink/tpd1e04u04.pdf), [USBLC6-4 (ST)](https://www.st.com/resource/en/datasheet/usblc6-4.pdf), [STM32H563 (DS14258)](https://www.st.com/resource/en/datasheet/stm32h563mi.pdf).

## The magnet

**The problem:** the sensor only sees which way the field points. If the magnet slips round on the shaft, the reading looks perfect but is wrong, and no electronics on the sensor PCB can notice. So we hold it mechanically, and check it in firmware.

**Holding it (proposed, for review; propulsion decides).** The magnet is glued into a small aluminium or brass cup, and the cup is locked to the shaft with a pin or a flat, so glue is never the only thing holding it. Aluminium and brass don't disturb the field; steel does. Use non-magnetic screws near the sensor.

**Three firmware checks (proposed, for review):**

|Check|How|What it catches|
|-|-|-|
|1. Field strength|Compare `D\_MAG` with the value stored for that unit when it was built|Magnet fallen off, perhaps moved|
|2. Known position|At start-up, close the valve fully. The angle must match the stored closed angle|Magnet slipped round on the shaft|
|3. Follow the command|When the servo is told to move, the angle must follow|Slipping coupler, jammed valve, lost magnet|

What the e-reg does when a check fails is for the e-reg's owner to decide.

**Which magnet, and how far away (calculated, to be measured in B0):** a 6 mm x 2.5 mm N35SH disc, magnetised across its diameter (Radial Magnets 9049, rated to 150 °C). The sensor wants 30-50 mT. That needs about 3 to 4 mm from the magnet's face to the sensing element inside the chip, so **aim for a gap of about 3 mm from the magnet to the top of the chip, within 0.5 mm**. At 1 mm the field would be about twice the limit.

## For firmware

* **Bus:** SPI mode 1 (clock idles low, data read on the falling edge), half-duplex, most significant bit first, ≤ 100 kHz.
* **Timing:** chip select low at least 105 ns before the first clock and after the last, and high at least 600 ns between reads. Wait at least 130 ns between sending the command and clocking in the answer.
* **Pins:** no internal pull-ups or pull-downs on `ANG\_SCK`, `ANG\_CS`, `ANG\_DATA`. Internal pull-up on `ANG\_PWR\_FLT`. `ANG\_PWR\_EN` high (or left floating) = sensor on.
* **After power-up:** wait at least 10 ms (the sensor needs up to 7 ms), then read the status register (`0x8001`) once. The status bits stay at "fault" until it's read.
* **Every read, reject it unless:** the CRC passes, all four status bits are 1, and `ANG\_PWR\_FLT` is high. After a fault, read the status register to clear it, then try again.
* **CRC:** covers the command and the data. The manual contradicts itself on whether it also covers the status byte; confirm on the bench (test B0, below).
* **Zero:** nothing is programmed into the sensor. With the valve at a known position, store the angle read, and subtract it from then on.
* **Magnet:** run the three checks in "The magnet", above.
* **Recovery:** if reads keep failing, restart the sensor:

  1. Set `ANG\_SCK`, `ANG\_CS` and `ANG\_DATA` low. Left high, they would back-power the sensor.
  2. Set `ANG\_PWR\_EN` low and wait at least 100 ms.
  3. Set `ANG\_PWR\_EN` high, then `ANG\_CS` high, and carry on as after a power-up.

## How we'll know it works

### B0: try the sensor on the bench first

**What it is:** a quick trial of the sensor chip on its own, before we order the sensor PCB.

**Why:** some things aren't in the datasheets, such as how much the servo's motor disturbs the reading and whether a lost magnet is noticed. It's cheaper to find out with one chip on an adapter board than with a finished PCB.

**What you need:** one TLE5012B E5000 on an SO-8 adapter board, the real magnet, the servo, 3 m of cable and an STM32H5 board.

**What to do:**

1. Read the angle, status and `D\_MAG` at 100 kHz. Confirm the SPI mode and what the CRC covers.
2. Compare 0-90° with a protractor or indexed jig, with the servo idle and then stalled (its motor has magnets too). Pass: within 3°.
3. Measure how the reading and `D\_MAG` change with the gap, from 2 to 4 mm. Then shift the magnet sideways, and remove it. Record what gets flagged, and set the `D\_MAG` limit from that.
4. Short the data wire to GND and to 3.3 V, then unplug it. Pass: every read rejected.
5. Repeat one fixed angle cold and hot.

### Tests on the finished board

|#|Test|When|Pass|
|-|-|-|-|
|T1|**Function.** Turn the magnet through 360°. Then: unplug the sensor; short `SNS\_DATA` to GND; short `SNS\_DATA` to 3.3 V; toggle `ANG\_PWR\_EN` off and on. Check the SPI mode and CS timing with a logic analyser.|Every board|Angle follows smoothly, CRC passes, all status bits 1. Each fault: every read rejected. With `ANG\_PWR\_EN` low, `SNS\_3V3` falls below 1 V (the sensor resets somewhere between 2.0 and 2.9 V). After it goes high again, readings come back.|
|T2|**Faults.** At the connector: short `SNS\_3V3` to GND; with the sensor unplugged, put 8.4 V (bench supply, 50 mA limit) on each signal pin, 1 min each.|First board|`ANG\_PWR\_FLT` goes low within 3–11 ms and every read is rejected, including before the flag goes low. `+3V3` stays in regulation. MCU pins stay ≤ 4.5 V. T1 passes afterwards.|
|T3|**Cable noise.** 3 m cable, servo running under load next to the sensor, 10 000 reads.|First board|Zero CRC failures (or record the rate).|
|T4|**Vibration.** Flight bracket, magnet and harness, on a shaker or a static fire, logging the angle.|Once, on the flight assembly|No rejected reads; magnet and bracket still in place.|
|T5|**ESD**, if an ESD gun is available: 8 kV contact on each connector pin, then T1.|Once|T1 passes.|

## Decided here, for review

* **TLE5012B E5000** read over its serial link (SSC), for the reasons above.
* TPS2553 + TPD1E04U04 on the sensor supply, with EN under firmware control (on by default).
* 1 kΩ on each signal line, 10 kΩ pull-ups on CSN and DATA fed from `SNS\_3V3`, and one USBLC6-4SC6 ESD array on the MCU side.
* Two parts in one folder: this snippet plus the sensor PCB.

## Accepted risks and choices

* **8.4 V on the cable's 3.3 V wire** is beyond the TPS2553's 7 V absolute maximum, so U1 may fail. It does switch off when OUT rises about 135 mV above IN, which protects `+3V3`, if it survives. Mitigation: **route the sensor cable separately from servo power.** No simple part both passes 3.3 V with almost no drop and survives 8.4 V pushed back into its output. D4 would also conduct and likely fail shorted; to U1 that then looks like an ordinary short to GND, which it limits. The sensor's own pins are not protected against 8.4 V either, so a signal wire touching 8.4 V may destroy the sensor. With the sensor plugged in, that fault can probably also reach `SNS\_3V3` through the sensor's internal protection diodes (inferred), so U1 is at the same risk as above. The MCU pins stay protected by R1–R3 and U2.
* **ESD array, not plain clamp diodes:** 10-valve-switch uses plain SBAT54S clamps, but its input is slow and has a 100 nF capacitor that soaks up an ESD spark's charge. The serial lines can't have that capacitor, and the 0805 resistor can arc across at 8 kV, so this snippet uses an ESD-rated array instead. Cost: one more BOM line for the board, and a fault clamp about 0.5 V higher (FT pins cover it).
* **D4 is a data-line ESD part** (0.5 pF, 2.5 A surge) used on a supply rail. It's chosen for its low clamp; a rail TVS with a bigger surge rating would clamp higher. Its ESD clamp at 16 A (8.9 V) briefly exceeds U1's 7 V absolute maximum, so keep D4 and C2 close to the connector.

## Still open

|Question|Who|
|-|-|
|Sensor PCB: layout|Serafina|
|Connector to the sensor cable on the e-reg board: use the same 12-contact Gecko-SL and pinout as the sensor PCB|e-reg owner|
|Does the sensor chip work with our magnet, servo and cable? Try it on the bench before ordering the sensor PCB (test [B0](#b0-try-the-sensor-on-the-bench-first))|Serafina, with Seán, after Christmas|
|Magnet, bracket and gap at each e-reg valve|Serafina, with propulsion|



