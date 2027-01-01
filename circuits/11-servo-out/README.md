# 11 · Servo output

Power, protection and the signal for one servo. Used on Fajita, the e-regs and Salsa.

**The brief isn't written yet.**

## Starting points

- One sheet is one servo. Fajita places it three times, or four if the nitrous tank gets separate fill and vent valves. An e-reg places it three times if its vents are servos, and Salsa five times.
- The servo is the DFRobot SER0064, for the valves and the fins (Ogma2's [D-14Dec.13](https://github.com/ULAS-HiPR/ogma2/blob/main/decisions.md)). It runs straight off the 2S actuator pack, 6.0 to 8.4 V, and needs at least 5.0 V. Stuck, it pulls 3.9 A at 7.4 V (element14's page).
- Each servo's feed has its own protection on the board, smaller than the battery's fuse, so a short in the servo's thin lead can't burn it. A slow fuse of about 5 A, or an eFuse (Fajita's D-29Dec.2, in its [pull request 1](https://github.com/ULAS-HiPR/fajita/pull/1)).
- The valves may get a stronger servo. That would change the protection and the connector.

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

-
