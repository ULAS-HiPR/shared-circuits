# 03 · 3.3 V

2S down to 3.3 V for the logic. Used on Fajita, the e-regs and Salsa.

## Starting points

From the 1 Dec review, not decided yet; changed for 2S on 14 December (D-14Dec.5), and sized for 1 A on 30 December.

- Input 6.0–8.4 V, from the 2S actuator pack.
- An e-reg's input may fall to about 5 V, if its two vents move to this feed and both stick on a nearly empty pack (asked in Fajita's pull request 1, not agreed yet; calculated, wire lengths assumed). So the 3.3 V has to hold down to 5 V in.
- Output 3.3 V at 1 A. That leaves room for a faster chip on Salsa, which isn't decided yet: an STM32H743 can take 0.55 A when it's hot, an STM32H563 0.14 A. The rest of Salsa takes about 0.1 A (a guess).
- So it has to be a switcher: a linear regulator would turn about 3 W into heat on Salsa.
- One to look at: [AP63203](https://www.diodes.com/part/view/AP63203), 3.8–32 V in, 2 A, fixed 3.3 V. We haven't tried it yet.
- The 1 December idea had an LDO after the switcher. The AP63203 goes straight to 3.3 V, so there's no room for one. Whether we need it is open: the MCU's ADC measures against this 3.3 V, so look at the ripple on the first board.
- Don't use the two we picked on 1 December for the 6S feed. LMR36506 stops at 0.6 A. LM5164 needs at least 6 V in, and the pack goes down to 6.0 V before the wires take their share.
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
