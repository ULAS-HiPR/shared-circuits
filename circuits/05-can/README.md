# 05 · CAN

The CAN transceiver, its protection and its connector. Used on Fajita, the e-regs and Salsa.

## Starting points

Proposed on 1 December. The connector is decided (Ogma2's [D-30Dec.3](https://github.com/ULAS-HiPR/ogma2/blob/main/decisions.md)), the rest isn't yet.

- TCAN3413DRBR. It survives ±58 V on the bus, so it survives a CAN wire chafed onto the 2S actuator pack.
- An ESD part, and 120 Ω at each end of a link.
- The two e-regs share one line from Fajita (Ogma2's [D-31Dec.3](https://github.com/ULAS-HiPR/ogma2/blob/main/decisions.md)): Fajita, then the nitrous tank's e-reg, then the fuel tank's. So that line's ends are Fajita and the last e-reg, and the one in the middle has no 120 Ω.
- Harwin Gecko-SL connector, the through-hole G125-MV10605M2P, like Burrito's (D-9Dec.6): pin 1 CAN H, 2 CAN L, 3 reference, 4–6 unused.
- Copy Burrito's [footprint](https://github.com/ULAS-HiPR/ogma2/blob/main/hardware/burrito/libraries/Ogma2.pretty/G125-MV10605M2P.kicad_mod) for it, so both ends of a cable are numbered the same. KiCad's own through-hole Gecko has pin 2 opposite pin 1, and CAN L would land on a spare pin.
- A footprint for a series part in the reference line.
- 500 kbit/s Classical CAN on every link.
- Burrito's TXU0304 and TPS2553 only if the transceiver's supply is switched.

Added on 30 December, from Seán: two test pads, one on CAN H and one on CAN L, on the tracks themselves, between the transceiver and the connector. They're on this sheet so that every CAN port brings its own pair. The footprint is `TP_Pad_1.0mm`, in [09-test-points](../09-test-points), which every board copies too. Type H and L in their Values and it prints them.

Reference: Burrito's [05-can](https://github.com/ULAS-HiPR/ogma2/blob/main/hardware/burrito/05-can.kicad_sch) sheet.

## Connections

| Label | In / out | What |
|---|---|---|
| | | |

## Per board

- `PER BOARD:` the 120 Ω. Fit it at the two ends of a link, and leave it out on the e-reg in the middle. Both e-regs are the same board, so the sheet keeps its place.
- `PER BOARD:` an e-reg carries two connectors on the same three lines. The cable comes in on one and goes on from the other.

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
- On the e-regs' line: pull the cable at each connector in turn. Every e-reg past it makes itself safe, and the others carry on.
