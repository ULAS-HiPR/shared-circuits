# 08 · Servo angle

Reads one servo's angle sensor. One snippet is one channel. Used on: [which boards, and how many channels each].

## Starting points

Proposed on 16 December, not decided yet.

- The servo is the DFRobot SER0064 (D-14Dec.13). No listing we found shows a position output, so the angle is measured outside the servo. Not checked against its datasheet.
- A few degrees of accuracy is enough (Seán, 16 Dec).
- Proposed: a diametrically magnetised magnet on the output shaft, with a Hall angle sensor IC on a small board centred over it (on-axis). Inferred: the risk is the bracket moving or creeping and the magnet coming loose, not the sensing.
- On-axis mounting tolerance, from TI's note SBAA539 (read off plots, approximate): 0.1 mm magnet offset gives about ±0.1°; 0.5 mm sensor offset about ±0.9°. The note does not cover vibration or shock.
- Candidate ICs that run on 3.3 V: MT6701 (3.3–5 V; analog or PWM at 12 bit, SSI or I²C at 14 bit), AS5048A (3.3 V or 5 V; SPI and PWM), AS5600 (has a 3.3 V supply mode). Not compared yet.
- Inferred: a one-wire analog or PWM output, or SSI, travels better down a cable to the board than I²C.
- Not locked: the SEN0221 module, which wants 5 V.
- The servos run straight off the 2S pack (D-14Dec.5).
- Open: which boards read angles, and how many channels each.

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
