# 09 · Test points

Test points, so every board is probed the same way. One sheet per board. Used on Fajita, the e-regs and Salsa.

Three sizes, the same as Burrito (D-22Nov.9, D-22Nov.24):

| Size | What for | Where |
|---|---|---|
| Black loop, Keystone 5011 | GND. The scope's ground clip goes here | Two per board, like Burrito (D-3Dec.6): one near each end, at the edge if there's room |
| Yellow loop, Keystone 5194TR | Rails, and anything else a probe stays hooked on | Right beside the part that makes the rail |
| Round pad, 1.0 mm | Anything you only touch | On the track itself, with no side branch |

The loops and the pad are Burrito's. Where they go is proposed here, and so is R1.

This sheet has the loops. The pad is only a footprint here, `TP_Pad_1.0mm`, for any sheet that wants one. The CAN pads are in [05-can](../05-can), so every CAN port brings its own pair.

## Connections

| Label | In / out | What |
|---|---|---|
| `GND` | in | Ground, both black loops |
| `+V2S` | in | The 2S input, after its protection (02-power-in). On Fajita and the e-regs that's the electronics one |
| `+3V3` | in | 3.3 V logic supply (03-3v3) |

## Per board

- Every other rail gets a yellow loop: each regulator or switch output, and each servo supply that comes in on its own lead. The igniter's supply is the exception, see below. On your board's own sheet, copy TP4 for a regulator or a switch that limits its own current. Copy TP3 with R1 for a rail straight from the battery, even behind a fuse, and for a boost's output like `+15V_LOOP`: a boost can't stop a short, so a slipped probe there blows 04's fuse. Type the rail's name in its Value. As the circuits stand on 30 December:
  - Fajita: the servo input (02-power-in) and `+15V_LOOP` (04-loop-supply, in pull request 5). `VREF_3V0` only needs a pad.
  - The e-regs: the same, plus `SNS_3V3` (08-servo-angle, in pull request 3), where a pad is enough. If their vents come off the valve key, the servo input stays, for the regulating valve, and each vent's own protected supply is one more rail.
  - Salsa: the solenoids' supply, if it ends up with a boost.
- Worth having if a pin is free: an MCU pin on a yellow loop, to time the firmware with a scope. Burrito has one, `TP_STROBE`.
- No test point on the igniter's lines, from `IGN_ARMED` to the e-match, on the two commands that fire it (`IGN_FIRE`, `IGN_LS`), or on a solenoid's drive line. A slipped probe could set it off. `IGN_CONT` shows the e-match instead.

## On the board

- The footprints print the Value (GND, 2S, 3V3) in 1 mm text: names, not TP numbers (Seán, 30 December). The reference only shows on the assembly drawing, so there's nothing to hide by hand.
- Nothing goes over a test point or its name: no part, no lead, no label.
- R1 sits at the rail, and the thin track runs from it to the loop. That way the track is protected too.
- The black loops stand about 8 mm high, the yellow ones 2.5 mm. Check them against whatever sits above the board.
- The yellow loop's 3D model is inside its footprint, so there's no path to set.

## Parts

| Ref | Part | Maker | Datasheet | Why |
|---|---|---|---|---|
| TP1, TP2 | 5011, black, through-hole (JLC C238127) | Keystone | [Page](https://www.keyelco.com/product-pdf.cfm?p=1319) | A ground clip pulls hardest, so these two go through the board |
| TP3, TP4 | 5194TR, yellow, surface mount (JLC C22388408) | Keystone | [Catalogue page](https://www.mouser.com/pdfDocs/KeystoneSMTTestPoints.pdf) | Keystone says it takes most standard probes, clips and hooks; we haven't tried one. It leaves the other layers free, but it peels off more easily than a through-hole loop, so don't hang a heavy lead on it. JLC had 486 on 21 November, so check at the order |
| R1 | 4.7 kΩ, 0402 (JLC C25900) | UNI-ROYAL | | A probe that slips off TP3 draws 2 mA. Without R1 it shorts the battery. A ×10 probe or a multimeter doesn't notice it (0.05 %). To see a regulator's switching ripple, touch the probe to its output capacitor instead |

## Checklist at review

- Two GND loops, one near each end, where a clip can reach them.
- Every rail has a test point. Every battery rail's, and every boost's, has its resistor.
- Every CAN port has its two pads.
- Every name is printed, and nothing covers it.
