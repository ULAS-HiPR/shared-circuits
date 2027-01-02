# 02 · Power in

Power in from the 2S actuator pack: PROP on Fajita, ACT on Salsa. Used on Fajita, the e-regs and Salsa.

**PROP and ACT** are Ogma2's names for what the actuator battery feeds. ACT (actuators) is one wire, to Salsa. PROP
(propulsion) is four (Ogma2 D-1Jan.2): the valve servos' wire, through a 25 A slow fuse and the key, and one small fused
wire each for Fajita and the two e-regs.

**Nothing is drawn yet.** This page is the starting point for whoever draws the circuit: what it has to do, and what we know so far.

**Who needs this page:** whoever draws this circuit, and whoever makes the battery leads (requirement 2).

## Requirements

What the other circuits need from this one. The design has to meet these.

| # | Requirement | How firm | Why |
|---|---|---|---|
| 1 | **`+V2S` stays below 18 V, always**, with a part on the board that makes sure of it ([below](#the-plug-in-spike)). That includes the spike when the battery is plugged in, and when a servo on `+V2S` stops suddenly | The limit is physics, the part is proposed | The PT boost chip (TPS61170, 04-loop-supply) works up to 18 V and is damaged above 20 V. The angle sensor's regulator (LT1761, 08-servo-angle) also stops at 20 V. Plugging in a full 8.4 V pack can reach about 20 V |
| 1b | **`+V2S_SERVO` stays below 20 V, always**, spikes included. The same 100 µF capacitor does it: this input needs its own | The limit is physics, the part is proposed | Each servo has an electronic fuse on this input ([11-servo-out](https://github.com/ULAS-HiPR/shared-circuits/pull/9)), and above 20 V its enable pin is past its limit |
| 2 | **Neither input is ever reversed**, even with the battery connected the wrong way round. `+V2S` has reverse protection on the board. The servo input has a keyed plug that only fits one way, and its lead is checked with a meter before it's first plugged in | Proposed | A reversed battery damages the servos and most parts on the board. A part in the servo wire would have to carry over 20 A, so the plug does that job there |
| 3 | **Fajita and the e-regs have two 2S inputs**, never joined on the board: electronics power, which stays on, is `+V2S`. Servo power, which a key on the access panel can cut, is **`+V2S_SERVO`** | Decided, except the name | Fajita D-30Dec.1. With the key out, Fajita's valves and the e-regs' valves can't move, but we can still read the pressures. The e-regs' vents still can: each e-reg's `+V2S` feeds its own two |

**Why the servo input needs its own name:** KiCad joins two nets that share a name without any warning. Two inputs both called `+V2S` would be connected, and the key would no longer cut the servos' power.

### The plug-in spike

The battery's wires act like a small coil (inductance), so once current is flowing in them it doesn't stop at once. When the battery is plugged in, current rushes into the board's empty ceramic capacitors. When they reach 8.4 V it's still flowing, so the voltage shoots past. Ceramic capacitors also lose capacitance as their voltage rises (DC bias effect), so the same current pushes the voltage up faster and it goes higher still: [Linear's AN88](https://www.analog.com/media/en/technical-documentation/application-notes/an88f.pdf) measured 57 V from a 24 V supply, 2.4 times as much. For a full pack that's about 20 V.

| Part | Why |
|---|---|
| **A 100 µF aluminium electrolytic capacitor, 25 V or more, across `+V2S` and GND**, after the reverse protection. A second one across `+V2S_SERVO` and GND | It soaks up the extra current, and its own resistance (about 0.6 Ω) turns the ringing into heat. Calculated peak with it: about 8 to 12 V, against 13 to 25 V without (wires of 1 to 2.5 m and a 5 to 22 µF ceramic, assumed). Seán's calculation gives up to about 15 V in a warm room. Churro does the same |
| **Pads for a TVS on each input, left empty unless [test 1](#how-well-know-it-works) fails** | A TVS is a diode that conducts when the voltage gets too high. It has to stand off at least 8.4 V and clamp below 18 V: an SMBJ10A does 10 V and 17 V |

**In the cold** the capacitor's resistance rises, typically up to 3 times at -40 °C, so it damps less. On 12 AWG wire the peak is then about 16 V by our calculation, but **up to 19 V by Seán's, which is over `+V2S`'s limit**. It depends on how much capacitance the ceramics lose, so [test 5](#how-well-know-it-works) has to settle it.

## Starting points

Proposed on 1 December, not decided yet; changed for 2S on 14 December.

- Each feed comes from the 2S actuator pack through its own fuse at the pack, in the harness, not through Churro. Nothing on Churro switches it (D-14Dec.10). The valve servos' wire has a 25 A slow fuse, and Fajita and the e-regs each have a small one (D-1Jan.2). ACT's is 25 A, time-delay (D-28Dec.1).
- Current on Salsa, with all four fin servos stalled: 27 A while one of the lab's 80 W solenoids opens, 38 A while both do (calculated, D-28Dec.1). Nothing stops both from opening yet.
- The input runs 6.0–8.4 V (2S, D-14Dec.5). The servos take 2S directly, with no converter (D-14Dec.5); on Fajita and the e-regs the valve servos run from `+V2S_SERVO`, and the e-regs' vents from `+V2S` (requirement 3).
- You pick the reverse protection and the fuse. The old 60 V rating was set for the 6S feed's transients; the rating needed at 2S is open.
- The board's fuse and the fuse at the pack: which opens first is open.
- The board judges its own servo supply and reports one state, "servo supply OK", in its CAN health message. No voltage or current value goes on CAN (D-14Dec.12). How it judges is open.
- Connector: you pick it, sized for 40 A on Salsa (D-28Dec.1). Proposed: a four-way Molex Mega-Fit, two contacts a pole, on tinned 12 AWG wire. Molex gives 20 A a contact at four circuits on 2 oz copper (PS-76823-100), so 40 A a pole. The right-angle header is 76825-0004.
- Too small for Salsa: a four-way Mini-Fit Jr (24 A, less than ACT's fuse) and the two-way Micro-Fit 430450200 proposed on 1 December, the mate of Churro's J701, which is gone (D-14Dec.10).
- Check by hand that it can't mate Burrito's J103 (Micro-Fit 43650-0215, single row) or its pyro arm connector J6101 (Mini-Fit Jr 39281023).
- PROP's and ACT's plugs shouldn't fit each other's board: Salsa's arm key is only in ACT's lead (proposed).

## Connections

| Label | In / out | What |
|---|---|---|
| | | |

## Per board

- Salsa: its two RCS solenoids need a coil that runs at 6–8.4 V, or a boost on Salsa (D-14Dec.5).
- Fajita and the e-regs: two inputs, see requirement 3. The servo wire is shared by all their valve servos and fused at the pack (25 A slow). The fuse gets bigger if the valves get a stronger servo. Details: Fajita's [valve power disconnect](https://github.com/ULAS-HiPR/fajita/blob/main/interfaces/valve-power-disconnect.md) page.
- **An e-reg's `+V2S` also feeds its two vents.** With both stuck they take about 9 A, or 10.5 A in the cold (calculated by Seán). So on an e-reg, size the `+V2S` fuse, reverse protection and plug for that, not only for the electronics.

## Parts

| Ref | Part | Maker | Datasheet | Why |
|---|---|---|---|---|
| | | | | |

## How we'll know it works

Tests 1 to 3 protect the chips on the board. **Don't connect a servo, a sensor or another board until they pass.**

| # | Test | Priority | Pass |
|---|---|---|---|
| 1 | Plug a full pack in ten times through the real length of wire, with a scope on `+V2S`. Then the same on `+V2S_SERVO` | **MUST, first board** | The peak stays below 18 V on `+V2S`, and below 20 V on `+V2S_SERVO`. If it doesn't, fit the TVS and test again |
| 2 | Connect a current-limited bench supply backwards to the `+V2S` input | **MUST, first board** | Nothing reaches `+V2S` |
| 3 | Try to push the servo plug in the wrong way round | **MUST, first board** | It doesn't go in |
| 4 | Stop a loaded servo suddenly, with a scope on `+V2S`. On an e-reg, use a vent, because the vents run from `+V2S` | **MUST, first board** | The peak stays below 18 V |
| 5 | Test 1 again, on both inputs, with the board cold from a freezer | **MUST, first board** | The same as test 1 |

Whoever draws the servo input also checks what spikes the servos can stand.
