# 02 · Power in

Power in from the 2S actuator pack: PROP on Fajita, ACT on Salsa. Used on Fajita, the e-regs and Salsa.

## Starting points

Proposed on 1 December, not decided yet; changed for 2S on 14 December.

- The feed comes from the 2S actuator pack through its own fuse at the pack, in the harness, not through Churro. Nothing on Churro switches it (D-14Dec.10). That fuse is 20 A on PROP and 25 A on ACT, time-delay (D-14Dec.13, D-28Dec.1).
- Current on Salsa, with all four fin servos stalled: 27 A while one of the lab's 80 W solenoids opens, 38 A while both do (calculated, D-28Dec.1). Nothing stops both from opening yet.
- The input runs 6.0–8.4 V (2S, D-14Dec.5). The servos take it straight from here, with no converter (D-14Dec.5).
- You pick the reverse protection, the TVS and the fuse. The old 60 V rating was set for the 6S feed's transients; the rating needed at 2S is open.
- The board's fuse and the fuse at the pack: which opens first is open.
- The board judges its own servo supply and reports one state, "servo supply OK", in its CAN health message. No voltage or current value goes on CAN (D-14Dec.12). How it judges is open.
- Connector: you pick it, sized for 40 A on Salsa (D-28Dec.1). Proposed: a four-way Molex Mega-Fit, two contacts a pole, on tinned 12 AWG wire. Molex gives 20 A a contact at four circuits on 2 oz copper (PS-76823-100), so 40 A a pole. The right-angle header is 76825-0004.
- Too small for Salsa: a four-way Mini-Fit Jr (24 A, less than ACT's fuse) and the two-way Micro-Fit 430450200 proposed on 1 December, the mate of Churro's J701, which is gone (D-14Dec.10).
- Check by hand that it can't mate Burrito's J103 (Micro-Fit 43650-0215, single row) or its pyro arm connector J6101 (Mini-Fit Jr 39281023).
- PROP's and ACT's plugs shouldn't fit each other's board: Salsa's arm key is only in ACT's lead (proposed).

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
