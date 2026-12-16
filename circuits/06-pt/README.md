# 06 · PT

Reads one pressure transducer. One snippet is one channel: Fajita places it three times, an e-reg twice.

> **16 December, proposed, not decided:** the 6S feed is gone (D-14Dec.5). The PT5502 needs 8–32 V, so it can't run from the 2S pack (6.0–8.4 V). The proposal is a 0.5–4.5 V ratiometric PT on a 5 V sensor rail, bucked down from the 2S pack, which never drops below 6.0 V. It waits on James's ranges, count, fitting and output. Serafina's 4–20 mA draft below is kept as it was until she decides.

## Starting points

- Get the transducer part from propulsion before choosing the front end.
- Whatever sets the range is marked `PER BOARD:`.

## Connections

| Label | In / out | What |
|---|---|---|
| | | |

## Per board

-

# 06-PT parts: draft (12-12 Dec 2026)

One channel. Sensor: ifm PT5502, 0-100 bar, 2-wire 4-20 mA, 8-32 V supply.
Sensor supply: from the 6S feed (Serafina's call, proposed).

## Parts

|Ref|Part|Maker|Datasheet|Why|How sure / checked|
|-|-|-|-|-|-|
|J\_pt|2-pin keyed, shrouded, locking connector (family TBD)|TBD|TBD|Sensor cable to board. Team rule: anything that flies uses locking connectors|Family not chosen: ask Seán|
|U\_lim|AL5809-30QP1-7 (two-terminal 30 mA current regulator, PowerDI123)|Diodes Inc.|Diodes Inc. AL5809Q datasheet (DS36625, latest rev)|Replaces R\_lim + F\_ptc. Holds the loop at 28.5-31.5 mA (30 mA ±5 %) in any fault: above the sensor's 21.5 mA, below R\_shunt's 40.8 mA limit. Rated 60 V; up to 1.5 W (F1 fault needs \~0.79 W). Also limits surge current into D\_tvs|Proposed. Exists and fits on paper 4/5; works here 3/5. Not checked: voltage drop at 21.5 mA when not limiting (I-V graph), thermal derating vs copper area, JLC stock|
|D\_tvs|SMBJ26A|Littelfuse (this maker specifically)|Littelfuse SMBJ series|Keeps 6S spikes (up to 45.4 V) off the sensor. Standoff 26 V > 25.2 V; breakdown 28.9-31.9 V < 32 V|Diodes Inc's SMBJ26A has max breakdown 33.2 V, so the maker matters. Very tight window|
|R\_shunt|150 Ω, 0.1 %, ≤ 25 ppm/°C, 1206 (0.25 W)|TBD (JLC stock)|TBD|Turns 4-20 mA into 0.60-3.00 V; 3.23 V at the 21.5 mA fault level stays under 3.3 V. 1206 so it survives U\_lim's 31.5 mA max: I\_max = sqrt(0.25 / 150) = 40.8 mA (0603 would be 25.8 mA). PER BOARD: if the range changes|Value 4/5. 0.25 W is a typical 1206 rating: check the chosen part|
|R\_sf|4.7 kΩ (starting value)|TBD|TBD|Limits fault current into D\_clip, and is the R of the RC filter|Starting value 3/5. On paper breaks the ADC's 321 Ω input limit (DS14258 Table 95); works only because C\_filter sits at the pin and sampling is slow. Ask Seán|
|D\_clip|BAT54S (dual Schottky, series), used as a diode clipper|Vishay (or another single maker)|Vishay BAT54 series|Holds the ADC pin between about -0.3 V and 3.6-3.8 V. 30 V, 200 mA; 320 mV at 1 mA; 2 µA leakage at 25 V|Ratings checked on the Vishay datasheet text, 4/5|
|C\_filter|100 nF, X7R, ≥ 10 V, right at the ADC pin|TBD|TBD|The C of the RC filter (f\_c ≈ 340 Hz with R\_sf); also supplies the ADC's charge gulp|Starting value 3/5|

## STM32 limits used (DS14258 Rev 6)

* Table 18: positive injected current on FT/TT pins is 0 mA (not allowed); negative is -5 mA.
* Table 17: pin voltage max is min(VDD + 4.0 V, 6.0 V) on FT pins, 4.0 V on TT pins; min is VSS - 0.3 V.
* Table 95: R\_AIN max 321 Ω at 12-bit (TJ 130 °C); internal sample capacitor 3 pF typical.

## Fault cases checked

|Fault|Current path|Protected by|
|-|-|-|
|F1: + wire to GND|6S → U\_lim → GND|U\_lim limits to ≤ 31.5 mA and takes \~0.79 W|
|F2: + wire to return wire|6S → U\_lim → R\_shunt → GND|U\_lim keeps R\_shunt under its 40.8 mA limit|
|F3: return wire touches 6S (another harness)|6S → R\_shunt → GND, bypassing U\_lim|Nothing yet: accept or protect is an open question|
|F4: return wire to GND|Sensor current skips R\_shunt|No harm; ADC reads < 4 mA, firmware flags a fault|

## Open questions

|Question|Who settles it|
|-|-|
|Does 340 Hz cover how fast the pressure can change, and what sample rate is needed?|James (propulsion)|
|Which connector family does the team use for sensor cables?|Seán|
|U\_lim (AL5809-30) as the current limiter, instead of R\_lim + PTC (a PTC can't fit between 21.5 mA and the shunt's limit)|Seán|
|Must the PT work down to 15 V (cell cut-off) or 18 V (planning range)? Sets the loop budget: 326 Ω or 465 Ω|Seán|
|Is 4.7 kΩ + 100 nF acceptable against the 321 Ω R\_AIN limit, or is an op-amp buffer needed?|Seán|
|Accept or protect against another harness chafing onto the return wire|Serafina, at review|
|Which ADC pin (FT or TT type) each PT goes to|Serafina, on Fajita's main sheet|


## How we'll know it works

-
