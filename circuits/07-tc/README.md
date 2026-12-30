# 07 · TC

Reads one thermocouple. One snippet is one channel.
Used on: Fajita, 2 channels for now (James, 22 Dec: "2 Type K/T RS thermocouples for now. If we don't need them you can just remove but I think we will"). Also the two e-regs, about 2 channels each, on the nitrous tank (James, 22 Dec; it could still change).

## Starting points

- K or T type thermocouple, ungrounded probes.
- Harness: thermocouple wire all the way, and thermocouple-grade connectors at any join along the way.
- Chip: MAX31856, which reads any common thermocouple type. The type is a register setting in firmware, so the same circuit works for K or T.
- Circuit: the datasheet's Figure 8 reference circuit, with the optional 10 nF capacitors to ground fitted.
- Datasheet: https://www.analog.com/media/en/technical-documentation/data-sheets/MAX31856.pdf
- Reading rate: about 10 readings a second. In continuous mode with the 50 Hz filter, each reading takes 98 ms typ, 110 ms max; the first one, or a one-shot reading, 169 ms typ, 185 ms max. Averaging adds 20 ms per extra sample (40 ms on the first). Fine for temperatures, but don't plan a fast control loop around it.
- The connector is not in this snippet. Each board puts it on its own main sheet and groups its sensor wires its own way. Use a contact count that can't mate with the 6-contact CAN connector.

## Connections

| Label | In / out | What |
|---|---|---|
| `TC_P` | in | Thermocouple + wire, from the board's connector |
| `TC_N` | in | Thermocouple − wire, from the board's connector |
| `+3V3` | in | 3.3 V logic supply (03-3v3) |
| `GND` | in | Ground. The chip's AGND and DGND both go here |
| `SPI_SCK` | in | SPI clock, shared by all TC channels |
| `SPI_MOSI` | in | Data to the chip (its SDI pin) |
| `SPI_MISO` | out | Data from the chip (its SDO pin) |
| `TC_CS` | in | Chip select. PER BOARD: one per channel |

FAULT and DRDY are not brought out. Firmware reads the fault and data-ready status over SPI instead.

## Per board

- `TC_CS`: each channel gets its own MCU pin.
- Thermocouple type: set in firmware. No hardware change.
- Connector: on the board's main sheet.
- Layout: place U1 right beside the connector pins its thermocouple enters on, away from anything that heats up. The chip measures the temperature where the thermocouple wires meet the copper, so it must be at the same temperature as those pins.

## Parts

| Ref | Part | Maker | Link | Why |
|---|---|---|---|---|
| U1 | MAX31856MUD+ (TSSOP-14) | Analog Devices | [Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX31856.pdf), [DigiKey](https://www.digikey.ie/en/products/detail/analog-devices-inc-maxim-integrated/MAX31856MUD/5050138) | Amplifies, digitises, corrects for the connector's temperature, linearises, detects a broken wire. Inputs rated to ±45 V and ±20 mA, so a short to the 8.4 V pack does no harm |
| R1, R2 | 100 Ω, 1 %, 0.1 W, 0603, RC0603FR-07100RL | Yageo | [Octopart](https://octopart.com/part/yageo-group/RC0603FR-07100RL) | One in each thermocouple wire, per Figure 8. With C1 they form a low-pass filter (about 8 kHz) that removes noise from servo PWM and radio. Worst-case fault power 40 mW, under the 0.1 W rating |
| C1 | 100 nF, 50 V, X7R, 0603, CL10B104KB8NNNC | Samsung | [DigiKey](https://www.digikey.co.uk/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNNC/3889086) | Across the two inputs, per Figure 8. The filter's capacitor |
| C2, C3 | 10 nF, 50 V, C0G, 0603, GRM1885C1H103JA01D | Murata | [Octopart](https://octopart.com/part/murata/GRM1885C1H103JA01D) | One from each input to ground, the datasheet's advice for noisy environments. C0G so the two stay matched. Also help against static sparks at the connector |
| C4, C5 | 100 nF, 50 V, X7R, 0603, CL10B104KB8NNNC | Samsung | as C1 | Supply decoupling: one on AVDD, one on DVDD, each right next to its pin |

## How we'll know it works

1. Write a setting to the chip over SPI and read it back. Proves the SPI wiring.
2. At room temperature, the thermocouple reading and the chip's own connector-temperature reading agree within a few °C.
3. Warm the probe with your hand: the reading goes up. (If it goes down, the wires are swapped.)
4. Probe in ice water reads about 0 °C; in boiling water, about 100 °C.
5. Unplug the thermocouple: the open-circuit fault bit sets.
6. Repeat test 4 with the chip set to type T and a type T probe, if we have one.
7. Set a bench supply to 8.4 V, current-limited below 20 mA. Touch it to `TC_P`, then to `TC_N`, a few seconds each. `TC_N` is the harder case: the chip's BIAS pin sits straight on it, with no resistor in between (rated ±45 V and ±20 mA). Each time the chip survives and its over-voltage fault bit sets. On `TC_P`, measure the current I and check R1's power, I² × 100 Ω, stays under 0.1 W (expected: under 40 mW).
8. With several channels on one SPI bus, each chip answers only to its own chip select.
