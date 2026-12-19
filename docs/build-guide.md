# Build Guide

## Tools needed

- Soldering iron and solder
- Multimeter
- Scissors / craft knife
- Double-sided tape or flexible adhesive

## Step 1 - Prepare the discs

1. Check each disc with a multimeter (AC voltage range) by pressing gently. You should see a brief voltage reading.
2. Solder thin, flexible wires to the brass plate and the ceramic electrode. Use minimal heat and do not overheat the ceramic.
3. Strain-relieve the joints with a dab of hot glue or heat-shrink.

## Step 2 - Build the rectifier and storage board

1. Solder four 1N5819 diodes as a bridge on perforated board (see `schematics/circuit-diagram.svg`).
2. Connect the capacitor across the DC output, observing polarity.
3. Add the LED with its 330 Ohm resistor, or leave the output terminals free for measurement.
4. Test the board on a bench first by connecting one disc and tapping it.

## Step 3 - Mount the discs in the footwear

1. Cut foam and plastic plates to the shape of the insole (heel and forefoot regions).
2. Lay the discs between two plates. Add a small rubber bump on top of each disc so force is concentrated on its centre.
3. Add a thin foam layer so discs are cushioned and do not crack.
4. Route wires along the edge of the insole toward the heel or side of the shoe.
5. Secure everything with tape and cover with the insole.

## Step 4 - Connect and test

1. Connect the discs to the rectifier board (parallel groups recommended first).
2. Measure voltage across the capacitor while walking or stepping in place.
3. Record readings in `test-data/measurements-template.csv`.
4. Try different mounting arrangements and compare results.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| No output | Broken wire joint or reversed diode | Check continuity and diode orientation |
| Very low voltage | Disc not flexing | Add rubber bump, use stiffer plates |
| Disc cracked | Over-flexing | Add foam cushioning, limit bend |
| Output drops over time | Sweat or wire fatigue | Re-insulate, use stranded wire |

## Safety

- Do not wear the shoe with exposed wiring or bare joints.
- Keep the stored voltage low and the circuit insulated.
