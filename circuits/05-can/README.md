# 05 · CAN

The CAN transceiver, its protection and its connector. Used on Fajita, the e-regs and Salsa.

## Starting points

Proposed on 1 December, not decided yet.

- TCAN3413DRBR. It survives ±58 V on the bus, so it survives a CAN wire chafed onto the 2S actuator pack.
- An ESD part, and 120 Ω at each end of a link.
- Harwin Gecko-SL connector: pin 1 CAN H, 2 CAN L, 3 reference, 4–6 unused.
- A footprint for a series part in the reference line.
- 500 kbit/s Classical CAN on every link.
- Burrito's TXU0304 and TPS2553 only if the transceiver's supply is switched.
- Open: that proposal names the surface-mount G125-MS10605M2P. Burrito moved to the through-hole G125-MV10605M2P on 9 Dec (D-9Dec.6); the cable is the same. Which one the snippet uses is Seán's call.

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
