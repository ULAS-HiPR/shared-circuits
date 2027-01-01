# 01 · MCU

The STM32 and what it needs to run. Used on Fajita, the e-regs and Salsa.

## Starting points

Changed on 30 December 2026: the 100-pin chip on all three boards. Fajita has decided it (its [D-30Dec.2](https://github.com/ULAS-HiPR/fajita/blob/main/decisions.md)). Kione and Seán Noone still have to record it for the e-regs and Salsa.

- **STM32H563VIT6, 100 pins.** The same chip as Burrito's flight MCU, so there's one firmware base and one toolchain.
- Not the 64-pin STM32H563RIT6: it has 49 pins to use, and Fajita needs about 55 and Salsa about 50. The 100-pin has 80.
- The STM32H563VGT6 is the same chip with 1 MB of flash instead of 2, pin for pin. Burrito's first boards carry it, because JLC had next to none of the VIT6 (Ogma2 D-9Dec.4). Draw the VIT6; either one fits.
- From Burrito: 16 MHz and 32.768 kHz crystals, NRST, BOOT0 pulled low with a pad, SWD on a TC2030-NL with Burrito's pin map, and USB-C (GCT USB4105-GF-A) with a USBLC6-2.
- **The watchdog is the one inside the STM32,** with no extra part (Ogma2's [D-30Dec.4](https://github.com/ULAS-HiPR/ogma2/blob/main/decisions.md)). Bring NRST out as a label, so a board can add one outside, like Burrito's TPS3430.
- **VBAT goes straight to 3.3 V,** with 100 nF beside the pin (Ogma2's [D-30Dec.5](https://github.com/ULAS-HiPR/ogma2/blob/main/decisions.md)). That's what ST says to do without a battery ([AN5711](https://www.st.com/resource/en/application_note/an5711-getting-started-with-stm32h5-mcu-hardware-development.pdf), 2.1.4). Burrito holds its VBAT up with 100 µF, because it has to remember where it was in the flight if the supply dips. These boards start again in Safe.
- **USB comes from a different sheet.** Burrito's flight MCU has no USB, so its PA11 and PA12 only go to test pads. Here PA11 is USB D− and PA12 is USB D+. Copy the USB-C part from 04c-usb-service, on Burrito's comms side.
- **USB carries data only and powers nothing,** like Burrito's (Ogma2's [D-1Dec.9](https://github.com/ULAS-HiPR/ogma2/blob/main/decisions.md)). VBUS goes to the USBLC6-2 and to one MCU pin through 15 kΩ and 20 kΩ, Burrito's R1208 and R1209, so the chip can tell when a laptop is there. It feeds nothing else, so on the bench the board still needs a 2S pack or a supply.
- The H563 has two CAN ports, whatever its size. An e-reg and Salsa need one each. Fajita uses both: Burrito has one, and the two e-regs share the other (Ogma2's [D-31Dec.3](https://github.com/ULAS-HiPR/ogma2/blob/main/decisions.md)). Its cable to the ground gets a CAN controller chip, in Fajita's [ground-link](https://github.com/ULAS-HiPR/fajita/tree/main/hardware/fajita/subcircuits/ground-link).

Reference: Burrito's [02-flight-mcu](https://github.com/ULAS-HiPR/ogma2/blob/main/hardware/burrito/02-flight-mcu.kicad_sch), [02a-flight-support](https://github.com/ULAS-HiPR/ogma2/blob/main/hardware/burrito/02a-flight-support.kicad_sch) and [04c-usb-service](https://github.com/ULAS-HiPR/ogma2/blob/main/hardware/burrito/04c-usb-service.kicad_sch) sheets.

## Connections

| Label | In / out | What |
|---|---|---|
| | | |

## Per board

- Bring every pin this circuit doesn't use out as a label. Each board uses different ones.
- An e-reg uses about 41 of the 80: debug, crystals and USB 9, CAN 3, pressure 5, thermocouples 5, angle sensor 4, valve switches 4, servos 3, the servos' protection 3, LEDs 3, supply readings 2. That counts its two vents as servos, which James still has to confirm; without them it's about 35.
- All three counts are rough (30 December). Checked against ST's pin data: every function on each list gets its own pin at the same time.

## Parts

| Ref | Part | Maker | Datasheet | Why |
|---|---|---|---|---|
| | | | | |

## How we'll know it works

-
