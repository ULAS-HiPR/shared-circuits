# 11 · Servo output

Power, protection and the pulse for one servo. **One sheet is one servo:** Fajita places it three times, or four if the nitrous tank gets separate fill and vent valves. Each e-reg places it three times if its vents are servos, and Salsa five times.

Drawn by Claude on 1 and 2 January 2027, for Serafina to check. Not reviewed yet, and nothing is built. Fajita's D-29Dec.2 left open which part protects a servo's wire: Seán chose the electronic fuse on 2 January.

## What to check

1. **The stuck servo.** The sheet rests on 4.4 A at 8.4 V, worked out from element14's page for the SER0064. If Tuesday's bench says 4.8 A or less, R1 stays as it is.
2. **The servo itself.** James wants at least 5 N·m on the valves, and the SER0064 gives 2.8 to 3.5 when it's stuck. A stronger one only changes R1, as long as it pulls 6.5 A or less when it's stuck.
3. **Which 2S it hangs on.** The input is called `+V2S_SERVO` on purpose: `+V2S` is the board's own supply, and a valve on that one would still move with the key out.
4. **The lines to your MCU.** `SERVO_EN` is optional. If you don't want `SERVO_OK`, leave out R4. If you don't want `SERVO_ISENSE`, leave out R5 and C5. R1 always stays.
5. **J1**, lying flat or standing up, and the wider one for an e-reg's valve (see [Per board](#per-board)).

## How it works

1. The servos' 2S comes in on `+V2S_SERVO` and goes through **U1**, an electronic fuse, to the servo.
2. If the servo's + wire touches GND, U1 opens in about half a microsecond. Then it tries again every 0.1 s until the short is gone. The rest of the board keeps running.
3. A stuck servo doesn't open it. The SER0064 pulls 4.4 A on a full battery, or 5.3 A at −20 °C, and U1 always lets 5.7 A through.
4. A servo that turns round at full speed can pull twice as much for a moment: 8.9 A at most at 20 °C. U1 lets up to 9.8 A through for at least 43 ms.
5. The pulse goes straight from the MCU to the servo, through 1 kΩ. The SER0064 takes anything above 2 V as high (Core Electronics' page).

## Each part and the fault it handles

| Part | Why |
|---|---|
| **U1** TPS25974A, electronic fuse, 7 A | **Fault:** the + wire touches GND. The battery's 25 A fuse is far too big for a thin lead. On an e-reg, a shorted vent would also pull down the board's own supply |
| **R1** 910 Ω | The limit, 6.3 A (5.7 to 6.8). It also turns the servo's current into a voltage, 0.096 V per amp |
| **C2** 100 nF | How long a peak above the limit may last: 76 ms (43 to 128) |
| **C3** 3.3 nF | Soft start, about 1 V a millisecond. When the key goes in, five servos get their power at once |
| **R2** 470 kΩ, **R3** 220 kΩ | U1 closes above 3.76 V and opens below 3.45 V. That's low on purpose: a dip on the battery doesn't switch every servo off at the same moment. R2 is that big because TI wants at least 350 kΩ there |
| **R4** 100 kΩ | Makes `SERVO_OK` high when U1 is closed. Not a smaller one: with the key out U1 has no power, and can only hold the line low against a weak pull-up |
| **D1** SS54, **C4** 10 µF | **Fault:** U1 opens while the lead carries a big current. The lead then pulls U1's output below GND, and D1 catches it. TI asks for both |
| **C6** 22 µF | **Fault:** the + wire touches GND right at the plug. About 80 A flows for the half microsecond U1 takes to open. It comes out of C6, so the board's supply doesn't fall with it |
| **C1** 1 µF | U1's own capacitor, at its pins |
| **R5** 10 kΩ, **C5** 100 nF | Smooth the current reading over a millisecond, and keep the track and the ADC off U1's ILM pin, which can't take more than 50 pF |
| **R6** 1 kΩ, **D2** BAT54S | **Fault:** the signal wire touches 8.4 V. About 5 mA goes into the 3.3 V, and the MCU's pin stops at about 3.6 V |
| **R7** 10 kΩ | **Fault:** the MCU is in reset and its pin floats. The line stays low, so the servo gets no pulse |
| **TP1** pad | The servo's own supply, for a probe |

## Every wire fault

| Fault | What happens | How it shows |
|---|---|---|
| + wire to GND | U1 opens, and tries again every 0.1 s | `SERVO_OK` low |
| Signal wire to + | About 5 mA into the 3.3 V, and no pulse for the servo | It doesn't follow. What it pulls then isn't known yet (below) |
| Signal wire to GND | 3 mA out of the MCU's pin, and no pulse | The same |
| A wire cut, or the plug out | No power, or no pulse | It doesn't follow. Without power it pulls nothing |
| Servo stuck | It pulls 3.2 A at 6 V, 4.4 A at 8.4 V. element14's page says its own protection acts after 8 s | `SERVO_ISENSE` above 0.28 V for longer than a move takes |
| The key is out | No power. The servo stays where it is | `SERVO_OK` low |
| U1 itself dies | This servo stops, the others don't | `SERVO_OK` low, or no current |

What a servo does when its pulses stop isn't known yet: step 7 of B0 in [08-servo-angle](../08-servo-angle) will show it.

## Firmware

1. **No pulse while `SERVO_OK` is low.** U1 takes about 10 ms to bring the voltage up. A servo that moves before that can make U1 overheat and start again (TI's datasheet, 8.2.2.3).
2. **Amps = `SERVO_ISENSE` / 0.096**, within about 9 %. TI only promises it above 1 A, so it's for a servo that moves or is stuck.
3. A servo that's told to move and whose current doesn't change isn't plugged in, or its pulse doesn't arrive.
4. To use `SERVO_EN` on a board with R2, drive it from an open-drain pin: low cuts the power, letting go gives it back.

## Connections

| Label | In / out | What |
|---|---|---|
| `+V2S_SERVO` | in | The servos' 2S, 6.0 to 8.4 V, from [02-power-in](../02-power-in). On Fajita and the e-regs it isn't `+V2S` |
| `+3V3` | in | For R4 and D2 |
| `GND` | in | Ground |
| `SERVO_PWM` | in | Pulses from one of the MCU's timers: 3.3 V, 500 to 2500 µs, every 20 ms |
| `SERVO_OK` | out | High: U1 is closed. It watches U1's input, not the servo's wire. To a digital input |
| `SERVO_ISENSE` | out | This servo's current. 1.7 V at the very most. To an analogue input |
| `SERVO_EN` | in | Optional. Low cuts this servo's power |

**J1**, in the order most servos use:

| Pin | Net | Wire |
|---|---|---|
| 1 | GND | Black or brown |
| 2 | `SERVO_P`, the servo's + | Red |
| 3 | `SIG`, the pulse | White, yellow or orange |

The + is in the middle, so a plug crimped back to front swaps GND and signal. Nothing on the board breaks, and the servo just doesn't move.

## The servo's lead

- **Plug:** Molex 43645-0300 with 43030 crimps in the wire's size. Insulation up to 1.85 mm.
- **Wire:** 20 or 22 AWG for the SER0064, 18 AWG for a 6.5 A servo. Molex gives 8.5 A a contact on 18 AWG, 7 on 20, 6 on 22 and 5.5 on 24, for a two-way plug (PS-43650, section 4.3). It has no figure for three ways.
- **Length:** not a problem. At Fajita's worst input, 6.1 V, a stuck SER0064 still gets its 5.0 V through 5 m of 20 AWG or 2 m of 24 AWG (calculated).
- **Labels:** keep this plug for servos. The pressure sensors get a Nano-Fit (Seán, 2 January), so neither plug should go in the other's socket, and T6 tries it. On one board, every servo's plug also fits every servo's socket. Print the servo's name at J1 and on both ends of its lead. The swap that matters is on an e-reg: with the valve's lead in a vent's socket, the key wouldn't cut the valve any more. So there the valve gets a four-way J1 (see [Per board](#per-board)). The test with the key out checks it too: only the vents may move.

## Per board

- `PER BOARD:` **R1**, for the servo on this sheet.

  | Servo | Stuck at 8.4 V | R1 | Limit | `SERVO_ISENSE` | JLC |
  |---|---|---|---|---|---|
  | SER0064 | 4.4 A | 910 Ω | 5.7 to 6.8 A | 0.096 V per amp | C44933 |
  | Up to 6.5 A, such as the DS5180 | 6.5 A | 732 Ω | 7.1 to 8.5 A | 0.077 V per amp | C137939 |

  The second row is tight. On a full battery it has 10 % to spare at 20 °C and nothing below 0 °C. If U1 opens there, the servo pushes in bursts: 76 ms on, 110 ms off.
- `PER BOARD:` **`+V2S_SERVO`** takes the servos' own feed: the key's wire on Fajita and for an e-reg's valve, ACT on Salsa. **On Fajita and the e-regs, never join it to `+V2S`**, or the key cuts nothing. An e-reg's two vents are the one exception: their sheets hang on `+V2S`, the board's own (Fajita's D-30Dec.1). Salsa has only one 2S input, so there the two are the same wire.
- `PER BOARD:` **R2.** With it, the servo has power as soon as `+V2S_SERVO` has. Without it, `SERVO_EN` has to go high first, and R3 keeps it off at reset. That's for a board that wants one line to switch all its servos.
- `PER BOARD:` **J1** lies flat (43650-0300) or stands up (43650-0315, footprint `Molex_Micro-Fit_3.0_43650-0315_1x03_P3.00mm_Vertical`). Salsa's connectors lie flat (Ogma2's D-14Dec.1). On an e-reg, the valve's J1 is the four-way of the same family (43650-0400, pin 4 empty, with the plug 43645-0400), so its lead can't go in a vent's socket.
- `PER BOARD:` **two sorts of servo on one board.** KiCad gives every copy of a sheet the same parts. So where R1 or J1 differs, as for an e-reg's valve, save this sheet under a second name and use that one for it.
- The `SERVO_OK` lines of one board can be joined on one pin: it's low when any servo has no power.

## What the board has to give it

- Less than 20 V on its input, spikes included: there U1's EN pin reaches its limit. 02-power-in only promises that for `+V2S`. On `+V2S_SERVO` nothing limits the spike yet, and every sheet adds 23 µF of ceramics to it. Whoever draws that input puts a capacitor or a TVS on it.
- On an e-reg, the two vents' sheets side by side. Together their C6s keep the board's 2S at about 5 V through a short at a vent's plug, from a battery at 6.5 V: 5.2 V with 60 nH in the loop, 4.5 with 30 (calculated; the loop is a guess, and so is half of each C6 left at 8.4 V). 5 V is the lowest [03-3v3](../03-3v3) is meant to take, so T1 has to show it on a nearly empty battery.

## On the board

- U1, C1, C6, C4 and D1 together, right beside J1. C1 and C6 at U1's IN and GND, C4 and D1 at its OUT and GND.
- R1 and R5 a few millimetres from pin 9, and no other track beside that net.
- `+V2S_SERVO` and `SERVO_P` as pours, 3 mm wide or more. At the very worst U1 makes 0.4 W with a stuck SER0064 and 0.8 W at 6.5 A, so give it copper and vias.

## Parts

| Ref | Part | Maker | JLC | In stock, 17 Dec |
|---|---|---|---|---|
| U1 | TPS25974ARPWR, $4.77 | TI | C3662834 | 1,965 |
| J1 | 43650-0300, or 43650-0315 | Molex | C503478, C293546 | 8,431, 2,993 |
| J1, an e-reg's valve | 43650-0400, or 43650-0415 | Molex | C277684, C293547 | 729, 240 |
| D1 | SS54, SMA | MDD | C22452 | plenty |
| D2 | BAT54SLT1G, SOT-23 | onsemi | C19726 | 125,000 |
| R1 | 910 Ω 1 %, 0402 | UNI-ROYAL | C44933 | 55,000 |
| R2 | 470 kΩ, 0402 | UNI-ROYAL | C25790 | 187,000 |
| R3 | 220 kΩ, 0402 | UNI-ROYAL | C25767 | 109,000 |
| R4 | 100 kΩ, 0402 | UNI-ROYAL | C25741 | plenty |
| R5, R7 | 10 kΩ, 0402 | UNI-ROYAL | C25744 | plenty |
| R6 | 1 kΩ, 0603, because it may have to take 64 mW | UNI-ROYAL | C21190 | plenty |
| C1 | 1 µF 50 V X5R, 0603 | Samsung | C15849 | plenty |
| C2, C5 | 100 nF 50 V X7R, 0402 | Samsung | C307331 | plenty |
| C3 | 3.3 nF 50 V X7R, 0402 | Samsung | C26404 | 176,000 |
| C4 | 10 µF 25 V X5R, 0805 | Samsung | C15850 | plenty |
| C6 | 22 µF 25 V X5R, 1206 | Samsung | C12891 | 553,000 |

About $5.60 a servo, nearly all of it U1. The library is `hipr-servo-out`, in `lib/`. U1's footprint is Burrito's own for the LM73100, which has the same TI package (RPW0010A). The rest are KiCad's.

Datasheets: [TPS2597xx](https://www.ti.com/lit/gpn/tps2597) (SLVSGG5D), [Molex PS-43650](https://docs.rs-online.com/23f9/A700000008643133.pdf), [element14's page for the SER0064](https://au.element14.com/dfrobot/ser0064/digital-servo-motor-8-4v-1-2a/dp/4457321).

## The sums

| What | Sum | TI's table |
|---|---|---|
| Limit | 5747 / 910 Ω = 6.3 A. 5.7 to 6.8 with TI's spread and a 1 % resistor | 6.5 |
| Opens at once | 1.7 to 2.4 times the limit: 9.8 to 16.3 A | 6.5 |
| A peak may last | 100 nF × 1.52 V / 2 µA = 76 ms. 43 to 128 with the spreads | 6.5 |
| Soft start | 3300 / 3300 pF = 1 V/ms, so 8.4 ms for 8.4 V | eq. 4 |
| On and off | 1.2 V and 1.1 V × 690 / 220 = 3.76 V and 3.45 V | 6.5 |
| Current reading | 910 Ω × 105.5 µA per amp = 0.096 V per amp (0.089 to 0.104) | 6.5 |
| A cold servo | Copper: 19 % more current at −20 °C than at 20 °C, so 5.3 A | |

## How we'll know it works

**On Tuesday's bench, 5 January, before any board:**

| | Test | Pass |
|---|---|---|
| A | The servo's arm against a solid stop, for 2 s at most, at 8.4 V: read the current | 4.8 A or less |
| B | 3.3 V pulses through a 1 kΩ | It follows |
| C | Look at the servo's own lead: wire size, thickness over the insulation, order of the three wires | Write it down |

**On the first board:**

| | Test | Pass |
|---|---|---|
| T1 | Short J1's + to GND ten times, with the board running: five on a full battery, five at 6.5 V. On an e-reg, at a vent | The board never restarts. `SERVO_OK` goes low, and the servo works again by itself when the short is gone |
| T2 | At 8.4 V: 2 s against a solid stop, then end to end and back as fast as it goes, 50 times, with a scope on TP1 and on `+V2S_SERVO`. Then again with the servo straight out of a freezer | `SERVO_OK` never drops, and TP1 is never more than 0.3 V above `+V2S_SERVO`, which is TI's limit |
| T3 | 8.4 V on J1's signal pin from a supply limited to 50 mA, for a minute, with the MCU in reset and then running | The MCU's pin stays below 3.9 V, and everything works afterwards |
| T4 | `+V2S_SERVO` off, 3.3 V on | `SERVO_OK` below 0.99 V, which an STM32 reads as low. TI says 0.66 V, and 1.0 at most |
| T5 | `+V2S_SERVO` on, the MCU held in reset | The servo doesn't move |
| T6 | No power, by hand: Burrito's J103 plug (the two-way one of the same family) and a pressure sensor's plug against J1, and a servo's plug against a sensor's socket | None goes in |
| T7 | No power, on an e-reg: the valve's plug against a vent's J1, by hand | It doesn't go in |

**On every board:** move each servo by name, and only that one moves. Then the test with the key out.

## Why not something else

- **A 5 A slow fuse**, the other idea in D-29Dec.2. It doesn't come back, and it takes milliseconds to open. Until then a shorted vent holds its e-reg's supply near 0 V, and the board restarts.
- **A fuse that resets itself (PTC).** It comes back, but it's slower still.
- **TPS259814A, 10 A**, in U1's own package, from −40 °C. If the valves' servo pulls more than 6.5 A when it's stuck, look at this one first, with a bigger plug. It takes 16 V at most, and its pin 4 is a fault output. JLC's list of 17 December doesn't have it.
- **TPS25982, 15 A.** Room for any servo. But since May 2026 TI only promises it down to −15 °C, where it used to say −40, and the e-regs sit beside nitrous.
- **TPS25974L**, $0.99 on the same footprint. It stays open until the MCU clears it with `SERVO_EN`.

## Still open

| Question | Who |
|---|---|
| Which servo turns the valves, and what it pulls when it's stuck | James and Serafina, 5 January |
| What the servo does when its pulses stop, and when its power comes back | B0, step 7 |
| A very cold servo that turns round at full speed on a full battery could pull 10.5 A (calculated), and U1 may open from 9.8. It would switch off for about 30 µs, then come back and hold the current at its limit | T2, out of the freezer |
| Whether a braking servo pushes U1's output more than 0.3 V above its input, which is TI's limit. TI doesn't say how much current U1 lets back into the battery. T2 shows it | First board |
| Which end of J1 is pin 1: Molex's drawing against KiCad's footprint. If it's the wrong end, GND and signal swap and nothing on the board breaks | Seán, before the first order |
| The name `+V2S_SERVO`. 02-power-in's pull request 8 uses it too | Serafina and Seán |

## Checked on 2 January 2027

- KiCad's electrical check: 0 errors, on a test board with three copies of the sheet, one of them with `SERVO_EN` open (KiCad 9.0.8, from a converted copy). Not opened in KiCad 10 yet.
- KiCad's own netlist, for the three copies: 30 nets, U1's ten pins against TI's table, and every value.
- The sums, from TI's tables. What a short does to the board's 2S is a small simulation of ours, not TI's model. Nothing is built.
