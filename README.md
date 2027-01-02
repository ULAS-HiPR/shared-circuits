# Shared circuits

Fajita, the e-regs and Salsa need a lot of the same circuits. Each one in this repo is drawn once as a KiCad 10 schematic snippet (a sub-sheet). Seán reviews it, then every board copies it into its own schematic. Each owner still draws the rest of their board and lays it out.

Who has which circuit, and the parts proposed for it, are on the Notion page: [Shared circuits](https://app.notion.com/p/432cc5f72fe2819b8ab5d18231ae90b5).

## The circuits

| Folder | Circuit |
|---|---|
| [01-mcu](circuits/01-mcu) | The STM32 and what it needs to run |
| [02-power-in](circuits/02-power-in) | Power in from the 2S actuator pack |
| [03-3v3](circuits/03-3v3) | 2S to 3.3 V for the logic |
| [04-loop-supply](circuits/04-loop-supply) | 15 V for the pressure transducers, and the ADC reference |
| [05-can](circuits/05-can) | CAN transceiver, protection and connector |
| [06-pt](circuits/06-pt) | Reading a pressure transducer |
| [07-tc](circuits/07-tc) | Reading a thermocouple |
| [08-servo-angle](circuits/08-servo-angle) | Reading a servo's angle sensor |
| [09-test-points](circuits/09-test-points) | Test points, so every board is probed the same way |
| [10-valve-switch](circuits/10-valve-switch) | Whether an on/off valve is fully open or closed |
| [11-servo-out](circuits/11-servo-out) | Power, protection and signal for one servo |

04 used to be the servo rail, deleted on 14 December (D-14Dec.5). The number now belongs to the loop supply.

## Power since 14 December

From Ogma2's decisions D-14Dec.5 to D-14Dec.13, unless marked.

- Every pack is 2S: avionics, actuator and the CATS Vega's (D-14Dec.5). No 6S anywhere.
- Provisional sizes, from the 14 Dec 2S pass, not the decision text: Molicel P45B cells, AV 2S1P, actuator 2S2P, CATS Vega 2S1P.
- The servos run straight off the 2S pack, 6.0–8.4 V at the servo, with no converter at the load (D-14Dec.5).
- PROP (to Fajita) and ACT (to Salsa, through Salsa's key) each leave the 2S actuator pack through their own fuse at the pack, in the harness. They don't pass through Churro, and nothing on Churro switches them (D-14Dec.10).
- Changed on 30 December for Fajita and the e-regs (Fajita D-30Dec.1): their valve servos share one switched servo wire, and their electronics have separate small feeds. See [the valve power disconnect](https://github.com/ULAS-HiPR/fajita/blob/main/interfaces/valve-power-disconnect.md).
- Fajita and Salsa each judge their own servo supply on the board and report one state, "servo supply OK", in their CAN health message. No voltage or current value goes on CAN (D-14Dec.12).
- Fins and valves use the DFRobot SER0064, rated 5–8.4 V, straight off the 2S pack. PROP is fused at 20 A and ACT at 25 A at the pack, provisional (D-14Dec.13). ACT's connector on Salsa carries 40 A (D-28Dec.1).
- Salsa's two RCS solenoids need a coil that runs at 6–8.4 V, or a boost on Salsa (D-14Dec.5).

## What goes in a folder

```
06-pt/
  README.md       what it does, its connections, what changes per board, parts and why
  pt.kicad_sch    the snippet
  lib/
    pt.kicad_sym  symbols you imported (SnapMagic etc.)
    pt.pretty/    footprints
    3d/           STEP models
```

- Draw it in KiCad 10.
- Start from the datasheet's reference circuit, and link that datasheet in the README.
- One snippet is one channel. Fajita places the PT snippet three times, an e-reg twice.
- Everything that connects to the rest of the board is a hierarchical label. List them in the README.
- Anything that changes from board to board (a resistor that sets a range, a current limit) gets a note on the sheet starting `PER BOARD:`, and a line in the README. Everything else stays fixed.
- Use symbols from KiCad's own libraries or from this folder's `lib/`. Name the folder's libraries `hipr-<name>`, e.g. `hipr-pt`, so footprints resolve the same way on every board.

## Submitting one

1. Make a branch named after the folder, e.g. `06-pt`.
2. Draw the snippet, fill in its README and push.
3. Open a pull request. Seán reviews it there, we fix it together, and it merges.

main only holds reviewed snippets.

## Using one on your board

Copy the folder into your board's repo and note the commit you copied it from in your board's README. To pick up a fix, copy it again.

In your schematic, draw a hierarchical sheet and point its file at the copied `.kicad_sch`, once per channel. Add the folder's `lib/` to your project's symbol and footprint library tables under the same `hipr-<name>` nickname.

Copy rather than link: KiCad 10 writes each project's reference designators into the sheet file itself (see the `instances` blocks in Burrito's `05-can.kicad_sch`). So a sheet shared between projects changes every time a board is annotated.

Don't fix a snippet inside your board. Fix it here by pull request, then copy it again.
