# 08 · Servo angle

Reads the angle of one servo's output shaft. One snippet is one channel.
Used on: the two e-regs, one channel each (James, 19 Dec: the two e-reg valves are the only ones that turn to angles). Fajita's on/off valves use [10-valve-switch](../10-valve-switch) instead.

Proposed by Serafina, 22 Dec. Seán reviewed it on 28 Dec, and this version has his changes.

**Changed since the first version:**

* The sensor is Infineon's **TLE5012B E5000**, not the MT6701. See "Why this chip".
* The sensor has **its own 3.3 V regulator**, fed from the 2S. It replaces the TPS2553 switch and its fault flag (`ANG_PWR_FLT`). See U1 below.
* The known-position check runs on the ground, before arming, not at every start-up.

## Two parts

|Part|Where it goes|Status|
|-|-|-|
|**Receiving end** (this snippet, `servo-angle.kicad_sch`)|On the e-reg board, between the MCU and the sensor's connector|This folder|
|**Sensor PCB**|A small separate board, centred over the valve's shaft|Its own PR, to follow. It will go in this folder, in `sensor-pcb/`|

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
|**Serial (SSC)**|**Almost always caught** (CRC and status bits)|**CRC fails**|

An 8-bit CRC lets about 1 in 256 random garbles through, so firmware makes two more checks (see "For firmware"). A wire stuck at 0 or 1 is always caught.

It costs three signal wires instead of one. Over the expected 0.5-3 m of cable it works with a slow clock and series resistors (below).

## The circuit: each part and the fault it handles

Start with the simplest version: five wires straight from the MCU to the sensor (3.3 V, GND, clock, chip select, data). Each part below is added for a fault, or because another part needs it.

**The rule we designed to:** a cable fault may kill the cheap part at the far end, but never the board. The one case this sheet can't cover is 8.4 V on the GND wire (see "Accepted risks").

|Part|Fault|What it does|
|-|-|-|
|**U1 LT1761-3.3** regulator, fed from the 2S (`+V2S`)|(a) 8.4 V from the servo cable touches the sensor's 3.3 V wire. If `+3V3` fed that wire, it would rise towards 8.4 V, and the MCU is only good to 3.6 V. (b) The 3.3 V wire shorts to GND|The sensor gets its own supply, so there's no supply path from the cable to `+3V3`. (a) U1's output pin is rated to 20 V, so it survives. (b) U1 limits the current to about 0.2 A and cuts back by itself if it gets too hot. `+3V3` isn't affected.|
|**R6 100 kΩ** on U1's SHDN pin (low = off)|A hung sensor: it has power but has stopped working properly|Holds SHDN high, so the sensor is on by default. Firmware can drive `ANG_PWR_EN` low to switch the sensor off and on again. R6 goes to `+3V3`, not the 2S, so 8.4 V can't reach the MCU pin. SHDN must never be left unconnected.|
|**C1, C2 2.2 µF**|U1 can oscillate if its output capacitor is too small|C1 is U1's input capacitor. C2 is its output capacitor and must stay above 1 µF. Ceramic capacitors lose some of their value with voltage, temperature and tolerance, so we use 2.2 µF. C2 also soaks up static: an 8 kV spark (1.2 µC) raises it by only about 0.5 V.|
|**R1–R3 1 kΩ**|(a) On the clock and chip-select lines, ringing on a long cable could add an edge. (b) A signal wire touching the 8.4 V servo supply|(a) R1 and R2 sit at the driving end: with \~300 pF of cable, τ = 1 kΩ × 300 pF = 0.3 µs, so edges are slowed and damped, well inside a 5 µs half-bit at 100 kHz. R3 does the same when the MCU sends the command. When the sensor answers, R3 is at the receiving end, so it protects but doesn't damp; data is read half a bit after it changes, so ringing has settled. R3 also limits the current to 3.3 mA if both ends ever drive the data wire at once. (b) With U2 holding the pin at \~4.2 V: (8.4 − 4.2) V / 1 kΩ ≈ 4.2 mA, 18 mW. Worst case, the MCU driving a pin low when 8.4 V lands: 8.4 mA, 70 mW, inside the 0805's 125 mW and the pin's 20 mA. 0805 for its 150 V rating.|
|**R4, R5 10 kΩ** pull-ups, cable side of CSN and DATA|MCU in reset (its pins float), or cable unplugged|R4 keeps CSN high, so the sensor stays deselected. R5 makes an unplugged data line read all 1s, which fails the CRC, so it's rejected. External, because the MCU's internal pull-ups must be off on these pins (see "Per board"). **Fed from `SNS_3V3`, so they switch off with the sensor.** From `+3V3` they would push current into the switched-off sensor through its signal pins (*back-powering*): its pins may not go more than 0.5 V above its supply, and a half-powered sensor may not reset cleanly.|
|**U2 USBLC6-4SC6** ESD array, MCU side of R1–R3|ESD or 8.4 V on a signal wire|Steers each line into `+3V3` or GND through diodes, and an internal Zener clamps the `+3V3` side during a spark (not in the 8.4 V fault). Rated to IEC 61000-4-2 level 4 (includes 8 kV contact), which a general diode isn't. One part covers all three lines (IO4 unused). In the 8.4 V fault it holds the pin at about 3.3 + 0.86 ≈ 4.2 V.|
|**D4 TSD12** TVS diode on `SNS_3V3`, right at the connector|Static down the cable's 3.3 V wire|Stays closed up to 12 V, so 8.4 V doesn't open it. Above about 12.7 V (typical) it opens and sends the spike to GND, holding it to about 17 V at 16 A for a spark-length pulse, below U1's 20 V. C2 takes most of the charge; D4 is the backup for the very fast edge. It's drawn cathode to `SNS_3V3` on purpose: it works in reverse breakdown.|
|**C3 100 nF**, right at U2's VBUS pin|A spark steered into `+3V3` needs a short way to GND|Gives it one. ST's datasheet shows the same value there.|

U1's BYP pin is an optional noise filter. The datasheet says to leave it unconnected if it isn't used.

**What each cable fault does** (worked out from the datasheets; T2 tests the main ones):

|Wire|Shorted to GND|Touches 8.4 V|Broken or unplugged|
|-|-|-|-|
|`SNS_3V3`|U1 limits the current. Reads all 0s, rejected. Board fine|U1 and the board survive. **The sensor is probably lost**|Sensor has no proper supply. Reads rejected|
|`SNS_CLK`|No clock at the sensor. Reads rejected|Pin held at about 4.2 V. Board fine, sensor may be lost|Reads rejected|
|`SNS_CSN`|Chip select never goes high, so the sensor can't tell where a new read starts. Reads should be rejected (tested in B0)|As `SNS_CLK`|R4 holds the board's end high. Sensor not selected, reads all 1s, rejected|
|`SNS_DATA`|Reads all 0s, rejected|As `SNS_CLK`. Reads all 1s, rejected|Reads all 1s, rejected|
|`GND`|-|**Not protected here.** Shorts the 2S through this wire, its contact and the board's GND copper. See "Accepted risks"|Sensor has no return path. Reads rejected|

Two cable wires touching each other: the 1 kΩ resistors limit the current to about 3.3 mA, so nothing on the board is damaged. The readings are garbled and rejected as above.

Handled without a part:

* **Data wire stuck at 0 or 1** (shorted to GND or 3.3 V, unplugged, or an unpowered sensor): the frame reads all 0s or all 1s. Both fail the CRC (calculated for the angle and status reads), and all 0s also reads as "fault" in the status bits.
* **Lost magnet:** the sensor checks the field strength and clears its system-error bit. *This isn't guaranteed:* the datasheet's no-magnet signal (up to 4096) overlaps its smallest valid one (3922). So firmware also reads the field strength (`D_MAG`) and compares it with the value stored for that unit, and the magnet must be held mechanically, not only glued.
* **More than one channel on a board:** give each its own SPI peripheral, so one bad cable can't take another sensor down. (Each e-reg has one channel, so this only matters if the snippet is reused.)

## Connections

|Label|In / out|What|
|-|-|-|
|`+V2S`|in|The board's 2S feed, 6.0-8.4 V. Feeds U1, so the sensor. Same name as in 10-valve-switch|
|`+3V3`|in|Logic supply: feeds R6 and U2's VBUS (with C3) only|
|`GND`|in|Ground|
|`ANG_SCK`|in|Clock from the MCU|
|`ANG_CS`|in|Chip select from the MCU, low = selected|
|`ANG_DATA`|both ways|Command from the MCU, angle data back|
|`ANG_PWR_EN`|in|Sensor supply on/off from the MCU. High or floating = on|
|`SNS_3V3`|out|The sensor's own 3.3 V supply, from U1, down the cable. Also feeds R4 and R5|
|`SNS_CLK`|out|Clock down the cable|
|`SNS_CSN`|out|Chip select down the cable|
|`SNS_DATA`|both ways|Data on the cable|

**Naming:** each signal has two names because a part sits between them. MCU side = `ANG_`, cable side = `SNS_`. On the TLE5012B, `SNS_CLK` goes to its SCK pin, `SNS_CSN` to CSQ and `SNS_DATA` to DATA.

## Per board

* `PER BOARD:` `ANG_SCK`, `ANG_CS` and `ANG_DATA` on **FT (5 V-tolerant)** pins, with their **internal pull-ups and pull-downs off**. In the 8.4 V fault U2 holds them at about 4.2 V, and DS14258 (Table 17, note 6) allows an FT pin above 4 V only with its internal pulls disabled. Avoid the debug pins (PA13, PA14, PA15, PB3, PB4), which have pulls enabled out of reset (inferred from STM32 convention; check the reference manual).
* `PER BOARD:` `ANG_DATA` goes to the SPI peripheral's **MOSI** pin. An STM32 master in half-duplex (one two-way data wire) uses MOSI, not MISO. Check it in the reference manual or CubeMX when assigning pins.
* `PER BOARD:` the connector to the sensor cable goes on the board's main sheet (as in 07-tc). It must be keyed, shrouded and locking, and its **contact count must differ from every other harness connector on that board**, so no plug fits the wrong socket (Ogma2 D-19Nov.5). The cable has 5 wires; Harwin's Gecko G125 range starts at 6 contacts, and CAN uses 6 and 10-valve-switch 10, so use the 12-contact Gecko-SL, with the pinout below. Place D4, C2, R1-R3 and U2 close to the connector, with short, wide tracks to GND. Keep C2 close to U1 as well, and C3 right at U2.
* `PER BOARD:` `+V2S` must stay below 20 V at U1, spikes included. Plugging in a 2S pack can briefly overshoot to about twice 8.4 V, so 17 V; check it with 02-power-in. Allow about 0.2 A extra while a sensor cable is shorted.
* `PER BOARD:` `+3V3` no longer powers the sensor. But in the 8.4 V fault, up to about 4.2 mA per signal line (12.6 mA per channel) still flows *into* `+3V3` through U2: the board's own `+3V3` load must be larger than that, **even with the MCU held in reset**, or the rail rises (the same condition as 10-valve-switch). U2's internal Zener is for static and won't hold the rail down. If the load is too small, the board can add a resistor from `+3V3` to GND (220 Ω takes 15 mA).

**Connector pinout** (Harwin Gecko-SL, 2 × 6), the same on both boards, so the cable is wired straight through:

|Pin|Net|
|-|-|
|2|`SNS_3V3`|
|3|`GND`|
|4|`SNS_DATA`|
|9|`SNS_CLK`|
|10|`SNS_CSN`|
|1, 5, 6, 7, 8, 11, 12|Not connected|

## Parts (one channel)

|Ref|Part|Maker|Value|Stock|
|-|-|-|-|-|
|U1|LT1761ES5-3.3#TRMPBF|Analog Devices|3.3 V, 100 mA regulator, TSOT-23-5|DigiKey.ie, 19.9 k, €3.94 (28 Dec)|
|U2|USBLC6-4SC6|ST|4-line ESD array, SOT-23-6|DigiKey, 136 k; RS Ireland, 920 (22 Dec)|
|D4|TSD12DYFR|TI|TVS diode, 12 V working, SOD-323. Use the `D_SOD-323_HandSoldering` footprint: the legs end right at the edge of the normal SOD-323 pads|Mouser.ie, 9.2 k, €0.52 (28 Dec)|
|C1, C2|GCM21BR71E225KA73L|Murata|2.2 µF 25 V X7R 0805|DigiKey.ie, 77.6 k, €0.40 (28 Dec)|
|C3|GCM188R71H104KA57J|Murata|100 nF 50 V X7R 0603 (as 10-valve-switch)|Mouser.ie, 235 k (20 Dec)|
|R1–R3|RC0805FR-071KL|Yageo|1 kΩ 1 % 0805, 150 V|DigiKey.ie, 309 k (22 Dec)|
|R4, R5|RC0805FR-0710KL|Yageo|10 kΩ 1 % 0805|DigiKey, 1.96 M (22 Dec)|
|R6|RC0805FR-07100KL|Yageo|100 kΩ 1 % 0805|DigiKey, 376 k (22 Dec)|

Symbols: KiCad's `Device` library for R and C. In `lib/hipr-servo-angle.kicad_sym`: LT1761ES5-3.3 (1 IN, 2 GND, 3 SHDN, 4 BYP, 5 OUT), TSD12 (1 IO, 2 GND) and USBLC6-4SC6 (1 IO1, 2 GND, 3 IO2, 4 IO3, 5 VBUS, 6 IO4), with pins from the datasheets. Every placed symbol carries `MPN` and `Manufacturer`. Footprints are all KiCad standard: `TSOT-23-5`, `SOT-23-6`, `D_SOD-323`, `R_0805`, `C_0805`, `C_0603`.

Datasheets: [TLE5012B (Infineon, Rev 2.1)](https://docs.rs-online.com/1fce/A700000014359312.pdf) and its [user manual (Rev 1.2)](https://www.farnell.com/datasheets/2700287.pdf), [LT1761 (Analog Devices)](https://www.analog.com/media/en/technical-documentation/data-sheets/1761sff.pdf), [TSD12 (TI)](https://www.ti.com/lit/ds/symlink/tsd12.pdf), [USBLC6-4 (ST)](https://www.st.com/resource/en/datasheet/usblc6-4.pdf), [STM32H563 (DS14258)](https://www.st.com/resource/en/datasheet/stm32h563mi.pdf).

## The magnet

**The problem:** the sensor only sees which way the field points. If the magnet slips round on the shaft, the reading looks perfect but is wrong, and no electronics on the sensor PCB can notice. So we hold it mechanically, and check it in firmware.

**Holding it (proposed, for review; propulsion decides).** The magnet is glued into a small aluminium or brass cup, and the cup is locked to the shaft with a pin or a flat, so glue is never the only thing holding it. Aluminium and brass don't disturb the field; steel does. Use non-magnetic screws near the sensor.

**Three firmware checks (proposed, for review):**

|Check|How|What it catches|
|-|-|-|
|1. Field strength|Compare `D_MAG` with the value stored for that unit when it was built|Magnet fallen off, perhaps moved|
|2. Known position|**On the ground, before arming, and only when commanded:** close the valve fully. The angle must match the stored closed angle|Magnet slipped round on the shaft|
|3. Follow the command|When the servo is told to move, the angle must follow|Slipping coupler, jammed valve, lost magnet|

**Never run check 2 automatically at start-up.** If the e-reg resets mid-burn, closing the valve would cut the pressure to the tank. After a reset in flight, read the angle and carry on.

What the e-reg does when a check fails is for the e-reg's owner to decide.

**Which magnet, and how far away (calculated, to be measured in B0):** a 6 mm x 2.5 mm N35SH disc, magnetised across its diameter (Radial Magnets 9049, rated to 150 °C). The sensor wants 30-50 mT. That needs about 3 to 4 mm from the magnet's face to the sensing element inside the chip, so **aim for a gap of about 3 mm from the magnet to the top of the chip, within 0.5 mm**. At 1 mm the field would be about twice the limit.

## For firmware

* **Bus:** SPI mode 1 (clock idles low, data read on the falling edge), half-duplex, most significant bit first, ≤ 100 kHz.
* **Timing:** chip select low at least 105 ns before the first clock and after the last, and high at least 600 ns between reads. Wait at least 130 ns between sending the command and clocking in the answer.
* **Pins:** no internal pull-ups or pull-downs on `ANG_SCK`, `ANG_CS`, `ANG_DATA`. `ANG_PWR_EN` high (or left floating) = sensor on.
* **On the bench with only `+3V3`** (from a debugger, no 2S): the sensor has no supply, so keep the three signal pins low.
* **After power-up:** wait at least 10 ms (the sensor needs up to 7 ms), then read the status register (`0x8001`) once. The status bits stay at "fault" until it's read.
* **Every read, reject it unless** all of these are true:

  1. The CRC passes.
  2. All four status bits are 1.
  3. The sensor number is the expected one.
  4. The angle hasn't jumped (proposed limit: 2° between reads 1 ms apart). The servo can only move about 0.3° in that time. Skip this check on the first read after a restart.

  After a fault, read the status register to clear it, then try again.
* **CRC:** covers the command and the data. The manual contradicts itself on whether it also covers the status byte; confirm on the bench (test B0, below).
* **Zero:** nothing is programmed into the sensor. With the valve at a known position, store the angle read, and subtract it from then on.
* **Magnet:** run the three checks in "The magnet", above.
* **When to call the sensor dead (proposed):** 5 bad reads in a row, reading 1,000 times a second. That's 5 ms, in which the valve can turn at most 312 °/s × 0.005 s ≈ 1.6°. One bad read may only be noise. Test T3 checks the number 5. Also log the total number of bad reads: a loose wire can give many without ever giving 5 in a row.
* **Restarting the sensor:**

  1. Set `ANG_SCK`, `ANG_CS` and `ANG_DATA` low. Left high, they would back-power the sensor. Low, they also let R4 and R5 drain its supply.
  2. Set `ANG_PWR_EN` low and wait 40 ms. The supply has to drain below 1 V for a sure reset: about 22 ms at the slowest (5.5 kΩ × 3.3 µF × ln 3.3; the 3.3 µF is C2 plus 1.1 µF on the sensor PCB), nearly doubled for margin.
  3. Set `ANG_PWR_EN` high, **wait 1 ms** for the supply to come up, then set `ANG_CS` high. Carry on as after a power-up (10 ms in total).

  Keep all three signal pins low for as long as the sensor is off.

  **So a restart leaves the e-reg with no angle for about 50 ms**, plus the 5 ms to notice. At full speed the valve could turn about 17° in that time, so the e-reg needs a plan for it, such as holding still.
* **If a restart doesn't help (proposed):** switch the sensor off (signal pins low), wait 1 s, and try again. The cable may be shorted, and the wait lets U1 cool.

## How we'll know it works

### B0: try the sensor on the bench first

**What it is:** a quick trial of the sensor chip on its own, before we order the sensor PCB, and five checks on the servo itself.

**If some parts haven't arrived:** steps 1 to 5 need the sensor and the servo. Steps 6 to 10 need only the servo, its supply, a multimeter and the STM32 board.

**Why:** some things aren't in the datasheets, such as how much the servo's motor disturbs the reading and whether a lost magnet is noticed. It's cheaper to find out with one chip on an adapter board than with a finished PCB.

**What you need:**

|For|Items|
|-|-|
|Sensor end|One TLE5012B E5000 on an SO-8 adapter board, 100 nF across its supply pins, 3 × 1 kΩ in series with clock, chip select and data|
|Board end|An STM32H5 board, 3 × 1 kΩ in series, 2 × 10 kΩ pull-ups on chip select and data, and a small test program that prints the readings on a laptop|
|Between them|3 m of cable|
|Moving parts|The real magnet, the servo with its own bench supply (8.4 V, and **able to give 10 A**; its GND joined to the STM32 board's), a stand to hold the sensor, spacers for gaps of 2, 3 and 4 mm, a solid stop for the stall test, and a protractor or indexed jig (a plate with holes at known angles)|
|Measuring|A logic analyser, a multimeter with a 10 A range (steps 6 and 8), a second one for the servo's voltage (step 8), calipers and a wire gauge (step 10), and for step 5 a freezer, a gentle heat source and a thermocouple|

**What to do:**

1. Read the angle, status and `D_MAG` (the sensor's own measure of field strength) at 100 kHz. Confirm the SPI mode. Save some replies and work out the CRC with and without the status bits, to see which matches.
2. Compare 0-90° with a protractor or indexed jig, with the servo idle and then stalled (its motor has magnets too). To stall it, block its arm with a solid stop for a second or two, never by hand. Pass: within 3°.
3. Measure how the reading and `D_MAG` change with the gap, from 2 to 4 mm. Then shift the magnet sideways, and remove it. Record what gets flagged, and set the `D_MAG` limit from that.
4. Short the data wire to GND and to 3.3 V, on the cable side of the 1 kΩ resistors, then unplug it. Do the same with chip select shorted to GND. Pass: every read rejected.
5. Repeat one fixed angle cold (from a freezer, about -18 °C) and warm (about 50-60 °C), and write down the temperatures. These are starting values: use the valve's real range once propulsion knows it. Pass: within 3°.

**Five checks on the servo itself.** Fajita and the e-regs need the answers, and the servo is already on the bench. Take the servo off any valve and keep hands clear. Steps 6, 7 and 10 have no pass or fail: write down what happens.

6. **How much current does it draw sitting still?** Put the multimeter (10 A range) in series with the servo's + wire. Set the supply to 7.4 V, send the servo to 45°, wait 10 s and note the current. Do it again at 8.4 V, then at 7.4 V while pushing the arm lightly with a stick. *Why:* nine servos may sit powered for up to 6 hours on the launch rail, from a battery they share.
7. **What does it do with no signal?** Send it to 45°. For each of these, watch the angle for 10 s, push the arm lightly with a stick (does it hold or go loose?) and note the current: (a) signal wire unplugged, (b) held at GND, (c) held at 3.3 V. Then switch servo power off and on with no signal: does it jump? *Why:* this is what a valve does if its board restarts.

Steps 8 to 10 are tests A to C of the servo output circuit, [11-servo-out](https://github.com/ULAS-HiPR/shared-circuits/pull/9).

8. **How much current does it draw when it's stuck?** Set the supply to 8.4 V and its current limit to 10 A. Put the multimeter (10 A range) in series with the servo's + wire, and the second one across the servo's + and GND. Drive the arm against the solid stop **for 2 s at most**, and read the current and the voltage at the servo. Let it cool for a minute, then do it twice more. **Pass: 4.8 A or less.** If the supply reaches its limit or the servo gets much less than 8.4 V, the reading is too low and doesn't count. *Why:* each servo has an electronic fuse, set to let a stuck servo through. Above 4.8 A, R1 on circuit 11 has to change: tell Seán.
9. **Does it still follow with 1 kΩ in its signal wire?** Put a 1 kΩ resistor in series with the signal wire, send 3.3 V pulses, and move it to a few angles. **Pass: it follows as before.** *Why:* circuit 11 has that resistor, to protect the MCU if 8.4 V touches the signal wire.
10. **What is its lead like?** Write down the wire size (AWG), the thickness over the insulation in mm, and the order and colours of the three wires. *Why:* the plug's crimps only take insulation up to 1.85 mm, and the wires have to go in the right order.

### Tests on the finished board

|#|Test|When|Pass|
|-|-|-|-|
|T1|**Function.** Turn the magnet through 360°. Then: unplug the sensor; short `SNS_DATA` to GND; short `SNS_DATA` to 3.3 V; toggle `ANG_PWR_EN` off and on. Check the SPI mode and CS timing with a logic analyser.|Every board|Angle follows smoothly, CRC passes, all status bits 1. Each fault: every read rejected. With `ANG_PWR_EN` and the three signal pins low, `SNS_3V3` falls below 1 V **within 40 ms** (the sensor resets somewhere between 2.0 and 2.9 V). After it goes high again, readings come back.|
|T2|**Faults.** At the connector: short `SNS_3V3` to GND for 1 min, keeping `ANG_PWR_EN` high (firmware restarts off) so U1 gets as hot as it can. Then **unplug the sensor** and put 8.4 V (bench supply, 50 mA limit, its GND joined to the board's) on `SNS_3V3`, then on each signal pin, 1 min each. Repeat with it on all three signal pins at once and the MCU held in reset. Before plugging the sensor back in, switch off and check `SNS_3V3` is below 3.6 V: C2 can stay charged to 8.4 V.|First board|`+3V3` stays below 3.6 V throughout, reset included. During the short, every read is rejected. MCU pins stay ≤ 4.5 V. U1 makes 3.3 V again after each fault, and T1 passes afterwards.|
|T3|**Cable noise.** 3 m cable, servo running under load next to the sensor, 10 000 reads.|First board|Zero CRC failures. If there are any, record the rate and the **longest run of bad reads**: it must be well under 5.|
|T4|**Vibration.** Flight bracket, magnet and harness, on a shaker or a static fire, logging the angle.|Once, on the flight assembly|No rejected reads; magnet and bracket still in place.|
|T5|**ESD**, if an ESD gun is available: 8 kV contact on each connector pin with the sensor unplugged, then T1 with a sensor known to be good.|Once|T1 passes.|

## Decided here, for review

* **TLE5012B E5000** read over its serial link (SSC), for the reasons above.
* The sensor has its own LT1761 regulator off the 2S, with a TSD12 at the connector. Firmware can switch it (on by default). There's no fault flag: a shorted cable shows up as rejected reads.
* 1 kΩ on each signal line, 10 kΩ pull-ups on CSN and DATA fed from `SNS_3V3`, and one USBLC6-4SC6 ESD array on the MCU side.
* This snippet and the sensor PCB go in one folder, in separate PRs.

## Accepted risks and choices

* **8.4 V on the cable's 3.3 V wire** probably kills the sensor, whose limit is 6.5 V. The e-reg board survives. Only a trickle reaches `+3V3`, through R4 and R5 (about 0.4 mA each). If the dying sensor shorts inside, up to 4.2 mA per signal line, as in "Per board". Still route the sensor cable separately from servo power.
* **8.4 V on the cable's GND wire** is a dead short across the 2S, and no part on this sheet can stop it. The pack's fuse (20 A, provisional) may be slower than a thin wire, so the cable, the connector contact or the board's GND copper could burn first. Any cable with a GND wire next to servo power has this risk. Mitigation: **route the cable away from servo power**, and give the connector's GND pin wide copper. A smaller fuse in each servo feed would also help (e-reg owner).
* **8.4 V on a signal wire** may kill the sensor. The MCU pins are protected by R1-R3 and U2.
* **A lasting short on the 3.3 V wire** makes U1 hot (up to about 1.7 W), and it protects itself by cutting back. That's meant for faults, not for running all day.
* **ESD array, not plain clamp diodes:** 10-valve-switch uses plain SBAT54S clamps, but its input is slow and has a 100 nF capacitor that soaks up an ESD spark's charge. The serial lines can't have that capacitor, and the 0805 resistor can arc across at 8 kV, so this snippet uses an ESD-rated array instead. Cost: one more BOM line for the board, and a fault clamp about 0.5 V higher (FT pins cover it).
* **D4 can't be tested by calculation alone:** the first nanosecond of a spark depends on the layout. Keep D4 and C2 close to the connector, and run T5 if we can borrow an ESD gun.

## Still open

|Question|Who|
|-|-|
|Sensor PCB: its own PR, then layout|Serafina|
|Can firmware read 1,000 times a second, and is it OK for the valve to hold still for the 50 ms of a restart?|Diana|
|Connector to the sensor cable on the e-reg board: 12-contact Gecko-SL, pinout above (Seán, 28 Dec: fine)|e-reg owner, when drawing the board|
|Does the sensor chip work with our magnet, servo and cable? Test [B0](#b0-try-the-sensor-on-the-bench-first), before anything is ordered (Seán, 28 Dec)|Serafina, with Seán|
|Magnet, bracket and gap at each e-reg valve|Serafina, with propulsion|



