# 10 · Valve switch

Tells the board's MCU whether one on/off valve is fully open, fully closed, or neither. One snippet is one valve: two Hall switches, one at each end of travel, on one connector. Used on: Fajita, once per main propellant or vent valve (3 expected: 2 main, 1 fill/vent; James to confirm the count). Salsa and the e-regs: if they need it.

The e-reg valves turn to angles, so they use [08-servo-angle](../08-servo-angle) instead (James, 19 Dec: "the main prop valves and venting valves are just ON/OFF. The 2 e regs valves are the only ones turning at angles. But we still need a way to confirm that prop / vent valves were actually actuated").

Proposed by Serafina, 20 Dec. Not reviewed yet.



## How it works

At each end of the valve's travel, a magnet on the valve's shaft or arm sits in front of a Hall switch (TI DRV5033). With the magnet there, the switch's open-drain output pulls its line low. The board pulls each line up to 3.3 V and reads it on a GPIO input. The signals are active-low, hence `\_N`.

|`VALVE\_OPEN\_N`|`VALVE\_CLOSED\_N`|Meaning|
|-|-|-|
|0|1|Open|
|1|0|Closed|
|1|1|Moving. A fault if it lasts longer than the valve's travel time: broken wire, unpowered sensor, valve stuck|
|0|0|Fault: can't be at both ends. A short to GND, or a magnet in the wrong place|

Only two of the four states are valid, so most single faults show up. Firmware trusts a state only once it has held for 10–20 ms.



### The circuit, per sensor

1. **Output:** a pull-up `R\_pu` (10 kΩ) from the cable node `SW\_x` to `+3V3`. No minimum current is needed, unlike a mechanical contact. When the sensor sinks, I = 3.3 V / 10 kΩ = 0.33 mA, far below the DRV5033's 30 mA sink rating.
2. **Series resistor `R\_s` (10 kΩ)** from `SW\_x` to the MCU pin `VALVE\_x\_N`. The pull-up sits on the cable side, so with the sensor on, the pin reads about 0 V. (On the MCU side, the two resistors would form a divider and the pin would read 1.65 V, which is not a valid 0.)
3. **Clamp `D` (SBAT54S, dual Schottky)** at the pin: one diode from the pin to `+3V3`, one from `GND` to the pin. If the cable touches 2S (8.4 V), the pin is held at about 3.6 V, and the fault current goes into the 3.3 V rail, not into the MCU. The STM32's FT pins allow at most min(VDD + 4 V, 6 V) and no positive injected current (DS14258 Tables 17 and 18).

   * Through `R\_s`: (8.4 − 3.6) / 10 kΩ ≈ 0.48 mA
   * Through `R\_pu`: (8.4 − 3.3) / 10 kΩ ≈ 0.51 mA, 2.6 mW
   * Each line that touches 2S therefore pushes about 1 mA into the 3.3 V rail. The board's own load has to be larger than that, which it will be with an STM32 running.
4. **Filter capacitor `C` (100 nF)** at the pin, to `GND`. With `R\_s`, τ = 10 kΩ × 100 nF = 1 ms: it smooths noise and ESD, and it is still far faster than a valve moves.
5. **Sensor supply `R\_vs` (680 Ω, 1206)** from the board's 2S actuator feed `+V2S` to the cable's supply pin. The DRV5033-Q1 runs from 2.7 to 38 V and draws at most 3.6 mA, so it can run straight off 2S, and a 2S short onto its own supply wire does nothing.

   * Worst-case sensor voltage: 6.0 V − 680 Ω × 3.6 mA = 3.55 V, above the 2.7 V minimum.
   * Supply wire shorted to GND: 8.4 V / 680 Ω = 12.4 mA, 104 mW. A 1206 is rated 250 mW. The other sensor and the board aren't affected.
   * `R\_vs` with the sensor's 100 nF bypass also keeps VCC's rise below the DRV5033-Q1's 2 V/µs limit above 5 V when the harness is plugged in live: τ = 68 µs, so the initial slope is about 8.4 V / 68 µs ≈ 0.12 V/µs.



### At the valve (not on this board)

Each **sensor is a DRV5033AJQLPGMQ1 (TO-92)** with a **100 nF leaded ceramic soldered across VCC and GND right at its legs** (the datasheet asks for 10 nF minimum, or 100 nF on long wires), then sleeved. Its ESD rating is only 2.5 kV (human-body model), and nothing on this board protects that end, so wear a wrist strap when wiring sensors.

**Magnet:** the sensor turns on above a field strength B\_OP and off below B\_RP. These vary from part to part (DRV5033AJ, datasheet section 6.7): B\_OP is 3 to 12 mT and B\_RP is 1 to 5 mT. So to be sure every sensor works:

* at its end of travel, the magnet must put **more than 12 mT** on the sensor (aim for about 20 mT, to allow for temperature and mounting tolerance);
* once the valve has moved away, the field must drop **below 1 mT**.

The DRV5033 is omnipolar: either magnet pole works, so the magnet can't be fitted the wrong way round. **Pick the magnet and the gap** with TI's free Magnetic Sense Simulator\*\*, then confirm with T1 on the real valve. Avoid steel parts right next to the sensor; they bend the field (datasheet section 10.1).

\*\*It's a free online tool from TI. You enter a magnet's shape, size and grade (for example a 5 mm × 3 mm N52 disc). It calculates the field at the sensor as you change the distance, so you can try magnets without buying any.

The process:

1)Find the gap the valve's geometry allows.

2)In the simulator, find a magnet that gives about 20 mT at that gap, and under 1 mT at the moved-away position.

3)Buy it, mount it, and confirm with T1.



## Harness

So that the pins/wires go where they should:

J1 is keyed and only plugs in one way, and the board's silkscreen marks pin 1, so that the pins go where they should. Make each valve's lead from a pin table (the J1 table below) with fixed wire colours: **red = sensor VCC, black = GND, and one colour per output (for example white = OPEN, yellow = CLOSED). Label both ends with the valve's name.** Before plugging in, buzz each wire end to end with a multimeter against the table. T3 then catches anything that slipped through.



## Connections

### Hierarchical labels

|Label|In / out|What|
|-|-|-|
|`+3V3`|In|Logic supply, for the pull-ups and clamps|
|`+V2S`|In|The board's 2S actuator feed (6.0–8.4 V), for the sensors|
|`GND`|In|Ground|
|`VALVE\_OPEN\_N`|Out|To a GPIO input. 0 = valve at the open end|
|`VALVE\_CLOSED\_N`|Out|To a GPIO input. 0 = valve at the closed end|

### 

### J1 pinout (Gecko-SL 2×3, numbered as Harwin C125XX: 1–3 one row, 4–6 the other)

|Pin|Net|Wire to|
|-|-|-|
|1|`SW\_OPEN`|Open sensor, OUT|
|2|`SW\_CLOSED`|Closed sensor, OUT|
|3|`GND`|Closed sensor, GND|
|4|`VS\_OPEN` (through `R\_vs1` from `+V2S`)|Open sensor, VCC|
|5|`VS\_CLOSED` (through `R\_vs2` from `+V2S`)|Closed sensor, VCC|
|6|`GND`|Open sensor, GND|

Each sensor has its own three wires, so there's no splice (a joint where one wire branches into two) in the harness. The supply pins are kept off 1–3 on purpose: J1 is the same connector as the CAN ports (1 CAN H, 2 CAN L, 3 reference; Ogma2 D-9Dec.6). If a CAN lead is plugged in here by mistake, CAN H and L only meet the 10 kΩ pull-ups and nothing carries 2S. If this valve lead is plugged into a CAN port, its supply wires land on pins the CAN port doesn't use. Inferred: Burrito's J501 lists nothing on pins 4–6; check before relying on this.



## Per board

* `PER BOARD:` `+V2S` connects to the board's 2S actuator feed: PROP on Fajita (D-14Dec.10), ACT on Salsa.
* `PER BOARD:` J1's footprint. Both options have the same six pins and the same pinout; only the direction the cable leaves the board changes.

  * Fajita (default): G125-MV10605M2P, vertical (cable leaves straight up). Its footprint is in `lib/`, a copy of the one Burrito uses for its CAN ports (Ogma2 D-9Dec.6).
  * Salsa: G125-MH10605M4P, horizontal (cable leaves sideways), because Salsa's connectors must be horizontal (Ogma2 D-14Dec.1). That footprint isn't in `lib/` yet; it gets drawn from Harwin's drawing when Salsa places this snippet.
* `GPIO`: any 5 V-tolerant (FT) GPIO pin with an interrupt line. No internal pull-up (the external one is on the sheet).
* 

## Parts

Stock checked on Mouser.ie on 20 Dec 2026.

|Ref|Part|Maker|Value|Why|Stock|
|-|-|-|-|-|-|
|R\_pu1, R\_pu2|RC0805FR-0710KL|Yageo|10 kΩ 1 % 0805, 125 mW, 150 V|Pull-up|3.4 M|
|R\_s1, R\_s2|RC0805FR-0710KL|Yageo|10 kΩ 1 % 0805|Fault current limit, R of the filter|(same line)|
|R\_vs1, R\_vs2|RC1206FR-07680RL|Yageo|680 Ω 1 % 1206, 250 mW|Sensor supply limit|138 k|
|C1, C2|GCM188R71H104KA57J|Murata|100 nF X7R 50 V 0603|Filter, ESD charge|235 k|
|D1, D2|SBAT54SLT1G|onsemi|Dual Schottky, series, 30 V, SOT-23|Clamp. Same part as 06-pt's clamp, so one BOM line|78 k|
|J1|G125-MV10605M2P (+ 2 × G125-4500000B nuts)|Harwin|Gecko-SL 2×3 vertical, through-hole, screw-lok|Team flight connector, same as Burrito's CAN|1.7 k|



**At the valve, per sensor (harness parts, not on this board):**

|Part|Maker|What|Stock|
|-|-|-|-|
|DRV5033AJQLPGMQ1|TI|Omnipolar Hall switch, open drain, 2.7–38 V, TO-92, automotive|2.6 k|
|C320C104K5R5TA|KEMET|100 nF X7R 50 V leaded, 2.54 mm|147 k|
|Magnet|TBD with propulsion|More than 12 mT at the sensor at its end of travel, under 1 mT once moved away (see Magnet above)|—|

Datasheets: [DRV5033-Q1 (SLIS164E)](https://www.ti.com/lit/gpn/DRV5033-Q1), [STM32H563 (DS14258)](https://www.st.com/resource/en/datasheet/stm32h563mi.pdf), onsemi BAT54SLT1/D (SBAT54S), Harwin C125XX and DRG-02638 (J1).



## How we'll know it works

Four tests, each aimed at a way this circuit could stop a launch or hide a valve problem. "First board" tests prove the design once; "every" tests prove each build.

|#|Test|When|Pass|
|-|-|-|-|
|T1|**Function.** Bring the magnet to each sensor, then away; then unplug J1.|Every board|Each line ≤ 0.99 V with the magnet and ≥ 2.31 V without (DS14258 Table 58); firmware reports open / closed / moving / fault (1-1 after the travel time with J1 out)|
|T2|**Faults.** At J1, short each signal and each supply pin to GND, then put 8.4 V on each from a bench supply limited to 50 mA, 1 min each.|First board|Pin ≤ 3.9 V throughout; `+3V3` stays in regulation; T1 passes afterwards; `R\_vs` not hot to the touch|
|T3|**Wiring.** Move each valve by its servo through its full travel.|Every valve, at integration|The right valve's lines change, in the right order (open line for open, closed for closed)|
|T4|**Vibration.** Valve, bracket, magnet and sensors mounted as for flight, with the harness, shaken or run on a static fire while logging both lines.|Once, on the flight assembly|No state change longer than the firmware's filter; sensors and magnet still in place afterwards|

Analysis instead of a hot test: the SBAT54S's leakage from `+3V3` into the pin flows through `R\_s` when the line is low, so the pin sits at V\_OL + I\_R × 10 kΩ. For a valid 0 at 85 °C, I\_R at 3.3 V must stay below about 50 µA (0.5 V of margin). Read off the datasheet's reverse-current graph: I\_R at 3.3 V, 85 °C ≈ 2 µA, so the drop is 2 µA × 10 kΩ = 20 mV. Passes with wide margin; no hot test needed.



### Why Hall switches and not microswitches

* Sounding-rocket components are qualified with random vibration over 20–2000 Hz (NSROC component qualification: 12.7 grms, 10 s per axis) and sine up to 10 g at 800–2000 Hz (NASA NTRS 20110014615). No figures exist yet for our 3 kN vehicle; these are a reference, inferred to be the right order.
* The gold-contact microswitch we looked at, Omron D2F-01, is rated for vibration only at 10–55 Hz, 1.5 mm double amplitude, and for shock up to 300 m/s² (about 30 g) before malfunctioning. A switch rated across 20–2000 Hz wasn't found in stock.
* A Hall switch has no contacts, so it can't bounce or chatter. What's left is the mechanical risk (the magnet or bracket coming loose), which applies to a microswitch too.
* Cost on the board: one supply wire per sensor and a resistor.



### ESD: why there's no TVS

A person touching the connector can put a kV-level spike on a signal line. The pin is protected by `R\\\_s`, `C` and `D`: an 8 kV human-body pulse carries Q = 100 pF × 8 kV = 0.8 µC, and dumping that into 100 nF raises it by ΔV = 0.8 µC / 100 nF = 8 V, which `D` clamps. The resistors are 0805 (150 V working voltage) rather than 0603. A TVS at the connector would have to stand off at least 8.4 V (a 2S short) and would add a part and a failure point for a slow input that's already filtered. Burrito made the same call for its off-board pyro lines: no TVS, with a capacitor at the pin (Ogma2 D-1Dec.11). Where it's uncertain: the sum above treats ESD as charge flowing gently into `C`. A real discharge rises in about 1 ns, and for that instant nearly the full spike sits across `R\\\_pu` and `R\\\_s` before `C` charges. Yageo doesn't publish an ESD rating for these resistors. If one did fail, T1 would catch it before flight, and the cost would be one valve's confirmation, not the vehicle. Proposed, 4/5 on the decision (because a failure is caught and cheap), 3/5 on the physics. The only way to settle the physics is an ESD-gun test on the first board, if UL has a gun.



## Decided here, for review

* Hall switches (DRV5033-Q1), not microswitches, because of vibration.
* Two sensors per valve, one connector per valve.
* No TVS: `R\_s` + `C` + `D` protect the pin.
* The sensors run off 2S through 680 Ω.



## Still open

|Question|Who|
|-|-|
|Magnet and bracket on each valve|Propulsion, with Serafina|



