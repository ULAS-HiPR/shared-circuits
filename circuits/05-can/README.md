# 05 · CAN

The CAN transceiver, its protection and its connector. Used on Fajita, the e-regs and Salsa.

## Starting points

Proposed on 1 December. The connector is decided (Ogma2's [D-30Dec.3](https://github.com/ULAS-HiPR/ogma2/blob/main/decisions.md)), the rest isn't yet.

- TCAN3413DRBR. It survives ±58 V on the bus, so it survives a CAN wire chafed onto the 2S actuator pack.
- An ESD part, and 120 Ω at each end of a link.
- Harwin Gecko-SL connector, the through-hole G125-MV10605M2P, like Burrito's (D-9Dec.6): pin 1 CAN H, 2 CAN L, 3 reference, 4–6 unused.
- Copy Burrito's [footprint](https://github.com/ULAS-HiPR/ogma2/blob/main/hardware/burrito/libraries/Ogma2.pretty/G125-MV10605M2P.kicad_mod) for it, so both ends of a cable are numbered the same. KiCad's own through-hole Gecko has pin 2 opposite pin 1, and CAN L would land on a spare pin.
- A footprint for a series part in the reference line.
- 500 kbit/s Classical CAN on every link.
- Burrito's TXU0304 and TPS2553 only if the transceiver's supply is switched.

Reference: Burrito's [05-can](https://github.com/ULAS-HiPR/ogma2/blob/main/hardware/burrito/05-can.kicad_sch) sheet.

## Connections

| Label | In / out | What |
|---|---|---|
| | | |

## Per board

-

## Parts

| Ref | Part | Maker | Datasheet | Why |
|---|---|---|---|---|
| | | | | |

## How we'll know it works

On the real harness, for each link:

- Frames arrive at the set rate.
- A node that's pulled out reads as safe.
- The bus recovers from bus-off.
- CAN H shorted to the 2S actuator pack for 10 s survives.
