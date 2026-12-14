# 03 · 3.3 V

2S down to 3.3 V for the logic. Used on Fajita, the e-regs and Salsa.

## Starting points

From the 1 Dec review, not decided yet; changed for 2S on 14 December (D-14Dec.5).

- Input 6.0–8.4 V, from the 2S actuator pack.
- The 1 Dec candidates were picked for the 6S feed: a switcher rated 60 V or more, then an LDO, from Churro's list: LMR36506 (3–65 V in, 0.6 A) or LM5164 (6–100 V in, 1 A). Inferred, not checked: the LM5164's 6 V minimum sits at the bottom of the 2S range.
- Burrito's TPSM63603 was ruled out because the 6S feed reached 45.4 V. That reason is gone at 2S; whether it is now a candidate is open.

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

- Sweep the input from 6.0 to 8.4 V at full logic load.
- Apply a transient on the input [level to set for 2S].
- Stall every servo with the input at 6.0 V: the MCU doesn't reset.
