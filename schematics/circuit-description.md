# Circuit Description

![Circuit diagram](circuit-diagram.svg)

## Signal chain

1. **Piezo disc array** - discs generate AC voltage pulses when stepped on.
2. **Bridge rectifier** - four Schottky diodes (1N5819) convert AC to pulsating DC.
3. **Storage capacitor (C1)** - accumulates charge over many steps.
4. **Load** - LED with a current-limiting resistor, or a low-power circuit.

## Wiring options for the discs

| Arrangement | Effect | When to use |
|---|---|---|
| Parallel | Current adds, voltage stays similar | Faster capacitor charging |
| Series | Voltage adds, current stays similar | Higher voltage threshold needed |
| Series-parallel groups | Balance of both | Larger arrays |

**Important:** rectify each group (or each disc) before joining outputs. Discs struck slightly out of phase can partially cancel each other if connected directly in parallel without rectification.

## Connections (as drawn)

| From | To |
|---|---|
| Piezo array terminal A | Bridge AC input 1 |
| Piezo array terminal B | Bridge AC input 2 |
| Bridge DC+ | C1 positive, resistor R |
| Bridge DC- | C1 negative, GND, LED cathode |
| Resistor R | LED anode |

## Component values

| Ref | Value | Note |
|---|---|---|
| D1-D4 | 1N5819 | Schottky, low voltage drop |
| C1 | 470 uF, 16 V | Observe polarity |
| R | 330 Ohm | LED current limiting (increase for brighter protection) |
| LED | 5 mm | Any colour |

## Upgrade path

Replace the diode bridge and capacitor stage with an energy-harvesting IC such as the **LTC3588-1**, which rectifies, stores and regulates (1.8 V to 3.6 V output) at very low power levels.

## Safety notes

- Open-circuit voltage from piezo discs can briefly reach 20 V or more per strike. Use capacitors rated at least 16 V.
- Insulate all joints; sweat inside a shoe can cause short circuits.
