# 01 · MCU

The STM32 and what it needs to run. Used on Fajita, the e-regs and Salsa.

## Starting points

Proposed in D-1Dec.5, not decided yet.

- STM32H563RIT6, the same chip as Burrito, so there's one firmware base and one toolchain.
- From Burrito: 16 MHz and 32.768 kHz crystals, NRST, BOOT0 pulled low with a pad, SWD on a TC2030-NL with Burrito's pin map, and USB-C (GCT USB4105-GF-A) with a USBLC6-2.
- Open: the H563 has two FDCANs. Check that's enough for Fajita.

Reference: Burrito's [02-flight-mcu](https://github.com/ULAS-HiPR/ogma2/blob/main/hardware/burrito/02-flight-mcu.kicad_sch) and [02a-flight-support](https://github.com/ULAS-HiPR/ogma2/blob/main/hardware/burrito/02a-flight-support.kicad_sch) sheets.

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
