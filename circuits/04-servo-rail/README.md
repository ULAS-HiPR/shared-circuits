# 04 · Servo rail

6S down to about 7 V for the servos. Used on Fajita, the e-regs and Salsa.

## Starting points

Proposed in D-1Dec.3, not decided yet.

- Set point 6.8–7.0 V, overvoltage protection below 7.4 V, and a hardware enable.
- Sized for every servo on the board stalled at once.
- The DFRobot SER0060 is rated 4.8–7.4 V and draws 2.8 A under load at 7 V.
- Open: which servo each board uses, and whether Fajita's valve servos are 7 V or 24 V (Serafina, with Jay and James).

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

- Stall every servo on the rail with the input at 15 V: the rail stays at 6.0 V or above and the logic stays up.
- Scope the rail when a stall is released: it never goes above 7.4 V.
