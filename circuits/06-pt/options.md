# 06 · PT: how to power it and how to read it

**28 December: the circuit is in [PR #5](https://github.com/ULAS-HiPR/shared-circuits/pull/5).** It follows options A and 1 below, with three changes: the TPS61170 instead of the LM27313, each sensor's + wire measured instead of the 15 V rail, and a shunt made of two 75 Ω parts so it survives 8.4 V on the return wire.

For Serafina. Researched by Claude (Opus) for Seán, 23 December 2026. Seán hasn't checked it yet.
The circuit is yours. This is material for your decision, and section 7 is only my recommendation.

The sensor is now fixed: propulsion will use the PT5502s it already has. The 5 V sensor in the 16 December note at the top of the [README](README.md) is off. Most of your 4–20 mA draft below that note still stands, and section 8 goes through it part by part.

**How to read this.** The order is the order of the work: what the job needs, then the options, then who has done it, then the choice. Each number carries a tag, because some numbers are real limits and some are only what people usually do.

| Tag | Meaning |
|---|---|
| **Physics** | Follows from how the thing works. You can't argue with it |
| **Rule** | EuRoC requires it |
| **Data sheet** | The maker states it |
| **Said** | Propulsion gave the number. It can change |
| **Habit** | What people usually do. Fine to break if you know why it's there |
| **Estimate** | Mine, worked out or judged. Check it before you lean on it |

## 1. How a 4–20 mA sensor works

The sensor is a valve for current. You give it a voltage, and it lets through 4 mA at 0 bar and 20 mA at 100 bar. It has two wires, and the same two wires carry its power and its signal.

```
 supply + ──[ current limiter ]──► sensor + 
                                   sensor     needs at least 8 V across it
              ┌──────────────────  sensor − 
              │
              ├──[ 4.7 kΩ ]──┬──► MCU pin (ADC)
              │              │
          [ 150 Ω ]       [ 100 nF ]
           "shunt"           │
              │              │
 ground ──────┴──────────────┴──
```

An MCU reads voltage, so the current goes through a known resistor, the **shunt**. Ohm's law does the rest: 4 mA × 150 Ω = 0.60 V, and 20 mA × 150 Ω = 3.00 V.

Two useful things follow.

- **A cut wire is obvious.** 0 bar is 4 mA, so 0 mA can only be a fault. That is why the scale doesn't start at zero.
- **Pressure to voltage:** V = 24 mV × (P + 25), with P in bar. The "+ 25" is the 4 mA. It comes back in section 2.

### What the maker says about the PT5502

From ifm's data sheet, [April 2023 (French)](https://docs.rs-online.com/aa2f/A700000015275299.pdf) and [April 2016 (English)](https://static.mercateo.com/f9/ad2a47bdb38d422d92162af0181f7569/pdf/ifmpt5502_en.pdf).

| What | Value | What it means for us |
|---|---|---|
| Supply | 8 to 32 V | Our pack gives 6.0 to 8.4 V, so it has to be stepped up |
| Most resistance allowed in the loop | (supply − 8 V) / 21.5 mA | The sensor keeps 8 V for itself. The shunt gets what's left |
| Step response | 2 ms | How fast the output follows a sudden change |
| Ready after power-on | under 0.1 s | Ignore it for the first 0.2 s |
| Accuracy | ±0.8 % of the full range | ±0.8 bar, at any pressure |
| Repeatability | ±0.05 % of the full range | ±0.05 bar |
| Drift with temperature | ±0.1 % per 10 °C from 0 to 80 °C, ±0.2 % per 10 °C below 0 °C; once for zero, once for span | About ±0.6 bar on the zero from +20 to −20 °C |
| Fitting and plug | G 1/4 male thread, M12 connector | Answers the "fitting" part of Q4 |
| Start-up current | **not given** | Measure it in January |

## 2. What the three jobs need

| Job | Rate it needs | Resolution it needs | Tag |
|---|---|---|---|
| **Release** the hold-down at about 17 bar | about 250 readings a second | 0.1 bar | Rate and resolution: Estimate. 17 bar: Said. Checking thrust before release: Rule (LV-1020) |
| **Abort** | about 100 a second for slow faults. No rate helps with a 5 ms one | 0.5 bar | Physics for the 5 ms. Estimate for the rest |
| **Data** afterwards | 1,000 a second | 0.1 bar | Physics of the sensor, plus a Habit (about 5 readings per fastest wiggle) |

One setting covers all three: **read every channel 1,000 times a second and log it. Decide on every fourth reading.**

### Release

The engine is still held down, so releasing a little late is cheap: it costs a few milliseconds of propellant. Releasing on a false reading is what hurts. So the number that matters is how sure we are, and that comes from asking for several good readings in a row.

At 250 a second, three in a row take 12 ms. Add the sensor's 2 ms and the release is at most about 15 ms late. At 1,000 a second it would be about 5 ms late, and nothing on the rocket would notice.

What I don't know is how fast this chamber fills. If it takes 50 ms or more to reach 20 bar, 250 a second is plenty. That's a question for James.

### Abort

James said that an overpressure can happen in about 5 ms and that a safe mode can't catch it. The numbers agree with him:

| Step | Time | From |
|---|---|---|
| Sensor follows the pressure | 2 ms | Data sheet |
| Wait for the servo's next command pulse | up to 20 ms | [SER0064 data](https://core-electronics.com.au/high-torque-waterproof-metal-gear-digital-servo-35kg-180-ip54.html.md) |
| Servo turns a ball valve 90° | 290 ms, with no load, at 7.4 V | 0.192 s per 60°, [element14](https://sg.element14.com/dfrobot/ser0064/digital-servo-motor-8-4v-1-2a/dp/4457321) |

The valve is about 60 times too slow. Reading faster saves one or two milliseconds out of 300. A 5 ms event needs something mechanical, such as a burst disc or a relief valve, and that is propulsion's to choose.

The abort still has a job: a tank creeping up, an igniter that never lit, a chamber that never reached pressure. Those take tenths of a second, and 100 readings a second is enough.

### Data afterwards

James asked for "as fast as the PT can do". A sensor that takes 2 ms to follow a step can't show anything faster than about 175 Hz (0.35 / 2 ms, a standard rule of thumb). 1,000 readings a second already draws that smoothly. 10,000 would store the same curve ten times over.

So this sensor will never show combustion instability at hundreds or thousands of hertz. NASA uses a different kind of sensor for that (section 6).

### A 20 bar chamber on a 100 bar sensor

**Resolution: fine.** The MCU's ADC has 4,096 steps over 3.3 V, so one step is 0.034 bar. The chamber's 20 bar gets about 600 steps.

**Error: this is where it costs us.** The sensor's ±0.8 bar is fixed, however low the pressure is.

| True pressure | ±0.8 bar is |
|---|---|
| 17 bar, release | ±4.7 % |
| 20 bar, chamber | ±4 % |
| 32 bar, nitrous tank | ±2.5 % |

When the screen says 17 bar, the chamber is somewhere between 16.2 and 17.8, before temperature. A 0–25 bar sensor with the same ±0.8 % would give ±0.2 bar. We are using the ones we have, so James should know this when he sets the release number.

Reading each sensor just before fill, when the pressure is known to be zero, and subtracting what it says removes the zero part of the error for free. That's firmware.

**More ADC bits won't help.** The sensor's error is about 24 times bigger than one step of the ADC we already have.

**The voltage reference matters more than the bits.** The ADC compares the pin with its own 3.3 V. If that is 1 % wrong, every reading is 1 % wrong, and because of the "+ 25" the error is 1 % of (17 + 25) = 0.42 bar. Burrito's 3.0 V reference chip, the LM4040 (±0.2 %), brings that to 0.08 bar: read it on a spare ADC pin and correct every channel by it.

## 3. How much voltage and power

**Guess first: how many watts do three of these need, at full scale?** Seán does this before he looks at a result. A wrong guess shows you which part to read again.

**Voltage.** Add up what each part of the loop needs at the sensor's 21.5 mA limit:

| Part | Needs |
|---|---|
| Sensor | 8.0 V (Data sheet) |
| 150 Ω shunt | 3.2 V (Physics) |
| Your current limiter, the AL5809 | up to 2.5 V ([Data sheet](https://www.farnell.com/datasheets/2040081.pdf): 2.5 V is where it regulates properly) |
| **Total** | **13.7 V** |

So 12 V is too little and 15 V leaves about 1 V spare. 24 V is a Habit from factories, where the cable can be hundreds of metres long. Nothing here needs it.

**Power.**

<details>
<summary>The answer, once you have your guess</summary>

3 sensors × 20 mA × 15 V = 0.90 W in the loops. A small boost converter wastes about a fifth, so **about 1.1 W from the pack**: 0.19 A at 6.0 V. One stalled servo takes 3.9 A, twenty times more.

Waiting on the rail at 0 bar takes about 0.3 W, or 2 Wh over the six hours. The actuator pack holds about 65 Wh at its provisional size.

</details>

## 4. Five ways to power them

Stock is JLC's own, from the [jlcparts](https://github.com/yaqwsx/jlcparts) copy published on 22 December. I built the part links from the part numbers and haven't opened each one. Areas are Estimates: the parts' outlines plus 30 % for tracks, for all three channels, with a limiter per channel.

A **boost converter** is a coil, a fast switch and a diode. The switch lets current build up in the coil, then opens, and the coil pushes that current out at a higher voltage. One thing about it matters for every option below: when it stops, there is still a path from the pack through the coil and the diode. The output doesn't fall to zero. **It falls to the pack's voltage less about 0.4 V, so 5.6 to 8.0 V.** That's just under what the sensor needs, and nobody promises what the sensor says there. It could look like a real pressure.

So whichever way you choose, the MCU has to measure the 15 V rail too, through two resistors. If the rail is low, no reading counts.

### A. One boost for all three

One small converter makes 15 V, and three limiters share it out. Each limiter stops a shorted sensor from pulling the rail down for the others.

- **Parts:** [LM27313XMFX](https://jlcpcb.com/partdetail/C341750) (18,784; $0.62; 2.7–14 V in, up to 28 V out, [data sheet](https://ti.com/lit/gpn/LM27313)); 10 µH coil [SWPA4030S100MT](https://jlcpcb.com/partdetail/C38117) (88,693); diode [MBR0540T1G](https://jlcpcb.com/partdetail/C21353) (107,007); capacitors [10 µF 25 V](https://jlcpcb.com/partdetail/C14860), already on Burrito.
- **Area:** about 200 mm², a strip 2.5 mm deep across an 80 mm board.
- **Cut wire:** that channel reads 0 V. The others carry on.
- **Short:** to GND, that channel reads 0 mA, like a cut wire. To the return wire, it reads full scale. The others carry on.
- **Dead boost:** all three go wrong together. Only the rail measurement shows it.
- **What kills it:** one failure takes all three sensors.

### B. One boost each

The same circuit three times. A fault in one supply leaves the other two alone.

- **Parts:** as A, times three.
- **Area:** about 480 mm².
- **Cut wire, short:** as A.
- **Dead boost:** one channel goes wrong. You need three rail measurements to know which.
- **What kills it:** what it buys. The three still share the pack, the fuse and the MCU. If the chamber's supply dies the release is blocked, exactly as in A. The one real gain is that you'd still see the nitrous tank. It also puts three switchers on the board at slightly different speeds (TI allows 1.15 to 1.9 MHz), and the difference between two of them can land in the band we measure.

### C. One boost, then a linear regulator

The boost makes about 16.5 V, and a linear regulator trims it to a clean 15 V. The regulator also limits the current if the rail is shorted.

- **Parts:** A, plus [TPS7A4901DGNR](https://jlcpcb.com/partdetail/C16430) (12,771; $1.45).
- **Area:** about 255 mm².
- **Faults:** as A.
- **What kills it:** it cleans something that is already clean enough. The sensor sets the current, so a small ripple on its supply hardly changes the reading. What gets through is at 1.6 MHz, and the 4.7 kΩ and 100 nF filter cuts that by nearly 5,000. "Analogue needs a linear regulator" is a Habit here. The bench test in section 7 checks it.

### D. An isolated converter module

A sealed block passes the power through a transformer, so its output has no direct connection to the pack. When it dies the output really does go to zero, which is the cleanest failure of the five.

- **Parts:** [B0515S-1WR3](https://jlcpcb.com/partdetail/C3031180) (967; $1.29; 15 V, 67 mA) and a 5 V regulator ahead of it.
- **Area:** about 335 mm², and 10 mm tall.
- **Cut wire, short:** as A.
- **Dead module:** 0 V. Every channel reads 0 V, so nobody can mistake it for pressure.
- **What kills it:** I found no module in stock that accepts 6.0–8.4 V. They want 5 V or 12 V. So it's two converters in a row, the parts go through the board instead of reflowing, and 67 mA against the 64.5 mA we need leaves nothing spare.

### E. A charge pump

Two capacitors are charged side by side from the pack, then stacked to give nearly double. There is no coil.

- **Parts:** [LT1054IDWR](https://jlcpcb.com/partdetail/C2071368) (891; $3.78), two diodes, three large capacitors.
- **Area:** about 300 mm².
- **Cut wire, short:** as A.
- **Dead pump:** the output falls to just under the pack, the same trap as a boost.
- **What kills it:** Physics. Double 6.0 V is 12 V before losses, and I estimate about 10.2 V after them. We need 13.7 V.

### Two that don't count

- **Straight from the pack.** The sensor needs 8 V. Our pack is below that for most of its charge.
- **A bigger battery just for the sensors.** It works, and it's what Waterloo does. It brings back a second kind of pack, which D-14Dec.5 removed.

## 5. Four ways to read them

Areas are for one channel.

### 1. Shunt straight into the MCU

The shunt makes the voltage, a resistor and a capacitor smooth it, and the MCU's own ADC reads it. Two small diodes stop the pin from going too high.

- **Parts:** 150 Ω 0.1 % [RT1206BRD07150RL](https://jlcpcb.com/partdetail/C870430) (53,538); diode pair [BAV199](https://jlcpcb.com/partdetail/C68971) (58,355); 100 nF [C14663](https://jlcpcb.com/partdetail/C14663), already on Burrito.
- **Area:** about 40 mm².
- **Cut wire:** 0 V. **Short:** 0 V to GND, full scale to the return wire. **Dead boost:** unknown, so check the rail.
- **What kills it:** a bad 3.3 V reference, or a noisy ground. The LM4040 deals with the first and layout with the second.

### 2. The same, with an op-amp in between

An op-amp copies the voltage and drives the ADC firmly. The filter can then be anything, because the ADC no longer loads it.

- **Parts:** as 1, plus [TLV9061IDBVR](https://jlcpcb.com/partdetail/C398358) (327,870; $0.09).
- **Area:** about 65 mm².
- **Faults:** as 1. A dead op-amp adds one more way to get a believable wrong number.
- **What kills it:** the 100 nF already does this job. The ADC takes a 3 pF sip each reading, and 100 nF is 33,000 times bigger. I get under 0.03 bar of error even at 16,000 readings a second.

### 3. A separate ADC chip

A 16 or 24-bit chip reads the shunt and sends numbers over SPI or I²C. It has its own accurate reference.

- **Parts:** [ADS131M04IPWR](https://jlcpcb.com/partdetail/C2862562) (2,369; $5.00; four channels at the same instant) or [ADS1115IDGSR](https://jlcpcb.com/partdetail/C37593) (23,467; $1.23; already on Churro).
- **Area:** about 70 mm² a channel, sharing one chip.
- **Faults:** as 1. If the chip hangs, all channels freeze at their last value, so the firmware has to check that they still change.
- **What kills it:** the ADS1115 does 860 readings a second in total, so 287 per channel. The ADS131 is fast enough, but it resolves far below a sensor error of ±0.8 bar. You'd pay for precision that isn't in the signal.

### 4. A tiny shunt and a current-sense amplifier

A 7.5 Ω shunt drops only 0.16 V, and an amplifier multiplies that by 20. The loop then needs about 3 V less.

- **Parts:** [INA180A1IDBVR](https://jlcpcb.com/partdetail/C122228) (29,374; $0.29) and a 7.5 Ω 0.1 % resistor.
- **Area:** about 45 mm².
- **Faults:** as 1. The amplifier can't put out more than 3.3 V, so it protects the pin by itself.
- **What kills it:** the amplifier's own gain error, which I remember as up to 1 % and haven't checked. That is 0.42 bar at 17 bar, much worse than a 0.1 % resistor. And we can make 15 V as easily as 12 V, so we don't need the volts it saves.

## 6. Who has done this

| Who | Sensor supply | How they read it | Do they say why? |
|---|---|---|---|
| **Waterloo Rocketry**, Canada: [Injector Sensor Hub](https://github.com/waterloo-rocketry/canhw/tree/HEAD/injector_sensor_hub) and its [firmware spec](https://csclub.uwaterloo.ca/~j9xu/rocketcan/avionics/injector-sensor-hub/firmware.html) | Straight from a 10.5–12.7 V battery, no boost | 150 Ω ±0.1 % into the STM32's own ADC. No filter, no clamp. Sent every 50 ms, with a fault bit below 4 mA or above 20 mA | Partly: a note on the sheet gives the scaling, 4–20 mA to 0.6–3 V |
| **TU Wien Space Team**, Austria: [µHoubolt ECU](https://github.com/SpaceTeam/uHoubolt_PCB_ECU) | 12 V or 5 V, chosen by a jumper | 160 Ω for 4–20 mA, then 10 kΩ and 100 nF into the STM32's own ADC. The same input can carry an INA180 amplifier instead, for bridge-type sensors | Yes, and it's a warning: they regret the INA180, because its low input resistance pulled the readings down |
| **Skyward**, Italy: [bi-liquid engine test](https://dewesoft.com/blog/italy-first-bi-liquid-rocket-engine-testing) | 24 V from the lab logger | 499 Ω, 0.01 %, into a 10 V input. At least 100 readings a second. A 0–40 bar sensor on the chamber, 0–100 bar on the tank | Yes: 499 Ω fills the 10 V range and costs far less than 500 Ω at that accuracy |
| **UCI Rocket Project**, USA: [ECU docs](https://uci-rocket-project.github.io/rocket2-ecu-hardware/) | 24 V vehicle; 0–5 V sensors, so not a current loop | Divider, 3.9 V clamp, op-amp, 1.6 kHz filter | Yes: the op-amp is for the ADC's input, the filter for valve and engine noise |
| **NASA Stennis**: [test facility handbook](https://ntrs.nasa.gov/api/citations/20070006480/downloads/20070006480.pdf) | Not in what I read | Ordinary channels at 250 a second. A separate fast system goes up to 100,000. Shutdown limits take an unfiltered signal into their own controllers | Not in what I read |
| **NASA Marshall**: [Test Stand 115](https://ntrs.nasa.gov/api/citations/20205005655/downloads/Propulsion%20Component%20Test%20Capabilities%20at%20MSFC%E2%80%99s%20Test%20Stand%20115.pdf) | Not in what I read | 200 a second for slow channels, 250,000 for fast ones | Not in what I read |
| **Industry**: [NAMUR NE 43](https://infosys.beckhoff.com/content/1033/el3182/4004665227.html), as Beckhoff applies it | – | 3.8 to 20.5 mA is a measurement. 3.6 mA or less, or 21 mA or more, is a fault | Yes: so that every maker signals a fault the same way |

What I take from it:

- **About 150 Ω straight into an STM32 is well-trodden.** Waterloo uses 150 Ω, Vienna 160 Ω, and you got to 150 Ω yourself.
- **Nobody I found boosts from a 2S pack.** The others start from 10.5 V or more. So the boost is the part of this with the least precedent, and it's what the bench test should aim at.
- **NASA's ordinary pressure channels run at 100 to 250 a second.** A [methane engine test](https://ntrs.nasa.gov/api/citations/20170006927/downloads/20170006927.pdf?attachment=true) used 100 a second during firing and 25,000 for its special fast sensors.
- **The timing of a check can matter more than its rate.** In an older [NASA engine programme](https://ntrs.nasa.gov/api/citations/19940021728/downloads/19940021728.pdf?attachment=true), tests were cut short because the "igniter pressure too low" limit switched on before the pressure had time to build.
- **Vienna's regret is about bridge sensors.** Those can't push enough current into an INA180's input. I think a 7.5 Ω shunt could, so their warning isn't what rules out reading option 4.

I read the student teams' own schematics and pages (Skyward's through Dewesoft's article). For NASA I read extracts from a search, not the full documents.

## 7. What I'd choose

**A and 1: one 15 V boost for all three, each channel with its own limiter and a 150 Ω shunt, read by the MCU 1,000 times a second.**

| Decision | Reason | How sure, 1–5 |
|---|---|---|
| One boost, not three | Three buy one real thing, a tank reading after the chamber's supply dies, for more than twice the board | 4 |
| 15 V | 13.7 V needed, plus a volt | 4 |
| Measure the 15 V rail | It's the only way to catch a dead boost | 5 |
| No linear regulator | The sensor and the filter already reject the ripple | 3, until the bench test |
| The MCU's own ADC | The sensor's error is 24 times one step | 4 |
| Correct with an LM4040 | Takes 0.42 bar down to 0.08, with a part Burrito already has | 4 |
| 1,000 a second for the log | It's all the sensor can show | 4 |
| 250 a second for the release | Depends on how fast the chamber fills, which I don't know | 3 |
| LM27313 as the boost | In stock, cool at this load, five visible legs to probe | 3: its input limit is 14 V, see below |

A reading counts only if all of these hold:

1. the rail is above 14 V;
2. it has been there for 0.2 s;
3. the current is between 3.6 and 21 mA.

**A fuse of its own.** If the boost fails short, the next thing in line is the 20 A fuse at the pack. When that opens, the valves lose power too. A 0.5 A slow fuse in front of the boost, such as [0468.500NRHF](https://jlcpcb.com/partdetail/C206993) (18,013), keeps a sensor supply fault away from the valves.

**It needs its own sheet.** One `06-pt` snippet is one channel, and the boost is shared. So the boost can't live inside it. Folder number 04 is free, and something like `04-loop-supply` would be placed once per board. The e-regs would copy both.

**What would change my mind:**

- The chamber fills in under about 20 ms: decide on every reading.
- Servo spikes on the pack can pass 14 V after `02-power-in`'s protection: use the [TPS61170](https://jlcpcb.com/partdetail/C15163) (49,655; takes 18 V), which has no visible legs.
- The bench test shows more than ±0.1 bar of noise: try option C.
- Propulsion wants the tank reading to survive any single failure: give the tank its own boost. That's cheaper than B.

### The smallest bench test, without the sensor

It has one question to answer: does a stalling servo on the same pack reach the reading?

**You need:** a 2S pack or a bench supply, a ready-made boost module set to 15 V (the common MT3608 ones work the same way as the LM27313), any STM32 board, a servo that pulls 2 to 4 A stalled, two 560 Ω resistors rated 0.5 W, one 2.2 kΩ, three 150 Ω, one 4.7 kΩ and one 100 nF.

Resistors stand in for the sensors. 560 Ω gives about 21 mA, full scale. 2.2 kΩ gives 6.4 mA, about 15 bar. They're a harsher test than the real thing: a sensor holds its current steady when the supply moves, and a resistor doesn't.

Write down your guess before each step.

| Step | Pass |
|---|---|
| 1. Two channels at full scale, the third at 15 bar, supply at 6.0 V. Measure the rail | Stays above 13.7 V |
| 2. Read the third channel 1,000 times a second for 10 s | Within ±2.4 mV, which is ±0.1 bar |
| 3. The same, while you stall the servo on the same supply for 2 s | Still within ±2.4 mV |
| 4. Pull the third channel's wire | 0 V |
| 5. Turn the module's voltage screw right down, so it stops boosting | The rail sits just under the supply, and your check says "not valid" |

If step 3 passes, the choice of A and 1 stands. If it fails, option C is next, and you have the setup to try it on.

**What this can't tell us:** what a real PT5502 does between 5.6 and 8 V, what it draws at switch-on, and whether its zero is right. One sensor, a 15 V supply and a multimeter answer all three. That's the first job once the building opens on Monday 4 January.

## 8. Your draft, part by part

| Your part | Keep? | Why |
|---|---|---|
| `U_lim`, AL5809-30QP1-7 | Yes | Works with a 15 V rail. JLC has [1,005](https://jlcpcb.com/partdetail/C2678648). Back-up: [NSI45030AT1G](https://jlcpcb.com/partdetail/C150066) (13,855), a different footprint |
| `R_shunt`, 150 Ω 0.1 % 1206 | Yes | 0.60 to 3.00 V. If the return wire touches 8.4 V it takes 0.47 W, over its 0.25 W. Vishay's [TNPW1206](https://jlcpcb.com/partdetail/C2075942) (2,304) takes 0.4 W and narrows the gap. Accept or protect is still your call |
| `R_sf`, 4.7 kΩ, and `C_filter`, 100 nF | Yes | Your 340 Hz filter is quick enough: with the sensor's 2 ms, the total becomes 2.25 ms. The ADC's 321 Ω limit is for a source with no capacitor at the pin |
| `D_clip`, BAT54S | Swap for BAV199 | See below |
| `D_tvs`, SMBJ26A | Swap for [SMAJ16A](https://jlcpcb.com/partdetail/C74561) (17,880) | The 26 V part was for the 6S spikes, and 6S is gone. One on the 15 V rail is enough |
| `J_pt` | Open | The sensor's own plug is M12. The board's connector is still to choose |

**The BAT54S.** JLC has [over a million](https://jlcpcb.com/partdetail/C7420333), so the 33 weeks was one seller's time to get more from the factory. Look at stock first and lead time second. I'd still change it, for another reason. It can leak 2 µA at its full 25–30 V. Through your 4.7 kΩ that would be 9 mV, or 0.4 bar. At our 3 V it leaks less, but more as it warms, and I haven't got a number for that. The BAV199 leaks 5 nA, which is nothing. It clamps a little higher, near 4 V, so put the PTs on FT-type pins (6 V limit in your table) and not TT ones.

**Your questions the 2S change closed:** the "15 V or 18 V" one, because the pack no longer feeds the loop directly.

## 9. Still open

| Question | Who |
|---|---|
| How long does the chamber take to reach 20 bar? | James |
| Is 17 bar the lowest safe release, or does it already have margin? The sensor adds ±0.8 bar | James |
| What protects against the 5 ms overpressure, if software can't? | James |
| What range does the igniter need? | James |
| How many PT5502s are there: 4, or over 100? | Count them on 4 January |
| A `04-loop-supply` sheet, placed once per board? | Serafina and Seán |
| What's the highest voltage that can reach the boost after `02-power-in`? It has to stay under 14 V | Whoever takes `02-power-in` |

## Where the rules are

- LV-1020, hold-down: page 63 of the [SRD, Issue 1.1](https://euroc.pt/wp-content/uploads/2026/05/PTS_EDU_EuRoC_ST_001928_SRD_v1.1.pdf), as noted on Fajita's Notion page on 24 November. I haven't re-read it.
- LV-0190, remote venting after an abort: page 21. LV-0230, a hot-fire test that records chamber pressure or thrust: page 23. Both read in [Issue 1.0](https://euroc.pt/wp-content/uploads/2025/03/PTS_EDU_EuRoC_ST_001928_SRD_v01-1.pdf).
- I found no EuRoC rule that sets a reading rate for pressure sensors, in the first 56 of Issue 1.0's 93 pages.
