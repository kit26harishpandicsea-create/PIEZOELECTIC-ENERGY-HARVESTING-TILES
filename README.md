# Piezoelectric Footwear Energy Harvester

Generating small amounts of electrical energy from footsteps using piezoelectric discs placed inside footwear.

> \*\*Status:\*\* Prototype / academic project
> \*\*Author:\*\* `Harish pandi M` · `kalaingar karunanithi institute of tecnology`

\---

## Overview

Every footstep applies force to the ground. This project captures part of that mechanical energy using **piezoelectric discs** (the brass-disc buzzer type) mounted under the heel and forefoot of a shoe. The discs convert the mechanical stress of each step into a short pulse of AC voltage. A rectifier converts it to DC and a capacitor stores the harvested charge, which can then power low-power loads such as LEDs.

**Realistic expectation:** a handful of discs produce microjoules to low millijoules per step. This is enough to light LEDs or charge a small capacitor, but **not** enough to charge a phone. See [`docs/calculations.md`](docs/calculations.md).

## How it works

```
Footstep → Piezo discs (AC pulses) → Bridge rectifier (DC) → Storage capacitor → Load (LED / sensor)
```

1. **Piezoelectric effect:** pressure on the disc deforms the crystal layer and generates a voltage across its terminals.
2. **Rectification:** a Schottky diode bridge converts the alternating pulses to DC.
3. **Storage:** a capacitor accumulates charge over many steps.
4. **Load:** the stored energy powers LEDs or a low-power circuit.

More detail: [`docs/working-principle.md`](docs/working-principle.md)

## Components

See [`bom.csv`](bom.csv) for the full list with quantities and approximate costs.

|Component|Purpose|
|-|-|
|Piezo discs (27–35 mm)|Energy transducer|
|Schottky diodes (1N5819) / bridge rectifier|AC to DC conversion|
|Capacitor (100 µF – 1000 µF, 16 V)|Energy storage|
|LEDs + resistor|Load / visual indicator|
|Foam + plastic plates|Force concentration and protection|
|Insulated flexible wire|Interconnects|

## Circuit

* Diagram: [`schematics/circuit-diagram.svg`](schematics/circuit-diagram.svg)
* Explanation and wiring options: [`schematics/circuit-description.md`](schematics/circuit-description.md)

## Build instructions

Step-by-step assembly and shoe mounting: [`docs/build-guide.md`](docs/build-guide.md)

## Testing and results

Record your measurements in [`test-data/measurements-template.csv`](test-data/measurements-template.csv) and summarise them here.

|Test|Result|
|-|-|
|Open-circuit voltage per step|*fill in*|
|Voltage across 1 MΩ load|*fill in*|
|Steps to charge capacitor to \_\_\_ V|*fill in*|
|LEDs lit per step|*fill in*|

## Photos / demo

Add images to the [`images/`](images/) folder and link them here:

```markdown
!\[Prototype](images/prototype.jpg)
```

## Limitations

* Very low power output (microjoules to millijoules per step).
* Brass discs can crack if over-flexed; mounting must cushion them.
* Output varies with user weight, walking speed and shoe construction.
* Wiring inside a shoe must withstand bending and sweat.

## Future improvements

* Use multilayer piezo stacks or PVDF film for higher output.
* Add an energy-harvesting IC (e.g. LTC3588-1) for efficient regulation.
* Add a microcontroller for step counting or data logging.
* Improve mechanical design to concentrate force on the discs.

## Repository structure

```
piezo-footwear-energy-harvester/
├── README.md
├── LICENSE
├── .gitignore
├── bom.csv
├── schematics/
│   ├── circuit-diagram.svg
│   └── circuit-description.md
├── docs/
│   ├── working-principle.md
│   ├── build-guide.md
│   └── calculations.md
├── images/
└── test-data/
    └── measurements-template.csv
```

## License

Released under the [MIT License](LICENSE).

## Acknowledgements

*Add your guide, college, or any references here.*

