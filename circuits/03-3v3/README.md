# 03 · 3.3 V

6S down to 3.3 V for the logic. Used on Fajita, the e-regs and Salsa.

## Starting points

From the 1 Dec review, not decided yet.

- A switcher rated 60 V or more, then an LDO.
- Candidates already on Churro's list: LMR36506 (3–65 V in, 0.6 A) or LM5164 (6–100 V in, 1 A).
- Not Burrito's TPSM63603: it's rated to 36 V, and the 6S feed sees transients up to 45.4 V.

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

- Sweep the input from 15 to 26 V at full logic load.
- Apply a 45 V pulse.
- Stall every servo with the input at 15 V: the MCU doesn't reset.
