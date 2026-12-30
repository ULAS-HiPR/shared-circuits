# 05 · CAN

The CAN transceiver, its protection and its connector. Used on Fajita, the e-regs and Salsa.

## Starting points

Proposed in D-1Dec.4, not decided yet.

- TCAN3413DRBR. It survives ±58 V on the bus, so it survives a CAN wire chafed onto the 2S actuator pack.
- An ESD part, and 120 Ω at each end of a link.
- Harwin Gecko-SL connector: pin 1 CAN H, 2 CAN L, 3 reference, 4–6 unused.
- A footprint for a series part in the reference line.
- 500 kbit/s Classical CAN on every link.
- Burrito's TXU0304 and TPS2553 only if the transceiver's supply is switched.
- Open: D-1Dec.4 names the surface-mount G125-MS10605M2P. Burrito moved to the through-hole G125-MV10605M2P on 9 Dec (D-9Dec.6); the cable is the same. Which one the snippet uses is Seán's call.

Added on 30 December, from Seán: two test pads, one on CAN H and one on CAN L, on the tracks themselves, between the transceiver and the connector. They're on this sheet so that every CAN port brings its own pair. The footprint is `TP_Pad_1.0mm`, in [09-test-points](../09-test-points), which every board copies too. Type H and L in their Values and it prints them.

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
