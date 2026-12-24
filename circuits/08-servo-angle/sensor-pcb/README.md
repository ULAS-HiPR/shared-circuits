# 08 · Servo angle: sensor PCB

A small board at each e-reg valve. It reads a magnet on the valve's shaft and sends the angle down a cable to the e-reg board, where the [08-servo-angle snippet](../README.md) receives it. Two needed, one per e-reg valve.

Proposed by Serafina, 24 Dec. Not reviewed yet. **Don't order before the** [**bench test B0**](../README.md#b0-try-the-sensor-on-the-bench-first)**.**

Why this chip, how the magnet is held and what firmware checks are all in the [main README](../README.md).

## The circuit: each part and why it's there

|Part|Why|
|-|-|
|**U1 TLE5012B E5000**|The angle sensor. Must be the E5000: other versions need full turns to calibrate themselves|
|**C1 100 nF**, beside U1|Feeds the chip's quick gulps of current (Infineon's reference circuit)|
|**C2 1 µF**, beside J1|Static on the 3.3 V wire. An 8 kV spark carries about 0.8 µC, which raises C1 + C2 by about 0.7 V. C1 alone would rise about 8 V, past the chip's 6.5 V limit|
|**R1-R3 1 kΩ**, between J1 and U1|A signal wire touching the 8.4 V servo supply: lets in about 4.5 mA per wire, and even all three together (13.5 mA) stay below the \~14 mA the chip uses. They also weaken static|
|**Pins 1 and 8 to GND, pin 5 open**|Infineon's circuit for the E5000 (datasheet Figure 8). Pin 5 is a PWM output we don't use|

No ESD chip at this end, on purpose: the board is rarely touched and cheap to replace, and the e-reg end has one.

**Not certain:** Infineon gives no figure for how much current the signal pins can take, so R1-R3 make it likely, not guaranteed, that the chip survives 8.4 V.

## J1 pinout (Gecko-SL 2x6)

|Pin|Net|
|-|-|
|2|`SNS\\\_3V3`|
|3|`GND`|
|4|`SNS\\\_DATA`|
|9|`SNS\\\_CLK`|
|10|`SNS\\\_CSN`|
|1, 5, 6, 7, 8, 11, 12|Not connected|

Looking into the plug on the board, with the pins at the bottom: contact 1 is top right, 1-6 run right to left, and 7 is directly under 1 (Harwin C12515, A1.1). Use the same pinout on the e-reg board, so the cable is wired straight through, pin 2 to pin 2.

**Why 12 contacts:** we need 5. The range goes 6, 10, 12, and 6 is CAN and 10 is the valve switches, so no plug fits the wrong socket (Ogma2 D-19Nov.5). *Not yet checked by hand:* whether a smaller Gecko plug can be pushed part-way in.

## Parts (one board)

|Ref|Part|Maker|Value|Stock|
|-|-|-|-|-|
|U1|TLE5012BE5000XUMA1|Infineon|Angle sensor, SO-8|DigiKey.ie, 17 k (24 Dec)|
|C1|GCM188R71H104KA57J|Murata|100 nF 50 V X7R 0603|Mouser.ie, 235 k (20 Dec)|
|C2|GCM188R71C105KA64D|Murata|1 µF 16 V X7R 0603|DigiKey, 934 k (22 Dec)|
|R1-R3|RC0805FR-071KL|Yageo|1 kΩ 1 % 0805|DigiKey.ie, 309 k (22 Dec)|
|J1|G125-MH11205M4P|Harwin|Gecko-SL 2x6 horizontal, through-hole|DigiKey.ie, 1.9 k (24 Dec)|
|-|2 x G125-4520000B|Harwin|M2 bolts that hold J1 to the board|Not checked yet|

Not on the board: the magnet (Radial Magnets 9049, 6 x 2.5 mm, N35SH, magnetised across its diameter; DigiKey, 74 k) and the cable. For the cable, either housing G125-2241296F1 with contacts G125-0010005 (needs the Z125-900 crimp tool), or a ready-made G125-FC11205F1-0450L lead, extended.

J1 is through-hole, so it's soldered separately from the reflow parts, like the valve switch's J1.

## Layout: what matters

* **U1 on the front, J1 on the back.** U1 faces the magnet with a gap of about 3 mm. J1 is 5.3 mm tall and wouldn't fit there.
* **U1's centre sits on the shaft's axis.** Mark it with a cross on the silkscreen.
* C1 beside U1's pins 6 and 7. C2 beside J1's pins 2 and 3. R1-R3 between J1 and U1.
* J1's mating face lines up with the board edge.
* Non-magnetic screws only (brass or nylon). No steel near U1.
* H1 and H2 (M2.5) are provisional until propulsion says what the board bolts to.

## How we'll know it works

|#|Test|When|Pass|
|-|-|-|-|
|S1|**Before power.** Measure resistance from J1 pin 2 to pin 3, and check pin 1 of J1 against the cable|Every board|No short; the cable is wired straight through|
|S2|**Function.** Connect it to the e-reg end and run T1 from the main README. Measure the supply current|Every board|T1 passes; 10-20 mA|
|S3|**8.4 V fault.** With the board powered, put 8.4 V (bench supply, 50 mA limit) on each signal wire, 1 min each|One spare board|`SNS\\\_3V3` stays below 3.6 V; T1 passes afterwards|

Vibration (T4) and static (T5) are tested with the whole assembly: see the main README.

## Files

`servo-angle-sensor.kicad\\\_pro` opens the project. The chip's symbol and J1's footprint are in `lib/`. J1's holes are from Harwin drawing DRG-02921 and its numbering from C12515: before ordering, hold a real part against a 1:1 print.

