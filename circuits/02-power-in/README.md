# 02 · Power in

Power in from the 2S actuator pack: PROP on Fajita, ACT on Salsa. Used on Fajita, the e-regs and Salsa.

## Starting points

Proposed in D-1Dec.2, not decided yet; changed for 2S on 14 December.

- The feed comes from the 2S actuator pack through its own fuse at the pack, in the harness, not through Churro. Nothing on Churro switches it (D-14Dec.10).
- The input runs 6.0–8.4 V (2S, D-14Dec.5). The servos take it straight from here, with no converter (D-14Dec.5).
- You pick the reverse protection, the TVS and the fuse. The old 60 V rating was set for the 6S feed's transients; the rating needed at 2S is open.
- The board's fuse and the fuse at the pack: which opens first is open.
- The board judges its own servo supply and reports one state, "servo supply OK", in its CAN health message. No voltage or current value goes on CAN (Seán, 14 Dec; not yet in Ogma2's decisions). How it judges is open.
- Connector: open. D-1Dec.2 proposed the Micro-Fit 430450200 as the mate of Churro's J701; the feed no longer comes from Churro (D-14Dec.10).
- Check by hand that it can't mate Burrito's J103 (Micro-Fit 43650-0215, single row).
- Open: 2 or 4 circuits (Seán).

## Connections

| Label | In / out | What |
|---|---|---|
| | | |

## Per board

- Salsa: its two RCS solenoids need a coil that runs at 6–8.4 V, or a boost on Salsa (D-14Dec.5).
- The e-regs: where their power comes from at 2S is not stated in Ogma2's decisions.

## Parts

| Ref | Part | Maker | Datasheet | Why |
|---|---|---|---|---|
| | | | | |

## How we'll know it works

-
