# Energy Calculations

All numbers below are **illustrative estimates**. Replace them with your own measured values.

## Energy stored in a capacitor

E = 1/2 x C x V^2

Example: C = 470 uF charged to V = 5 V

E = 0.5 x 470e-6 x 5^2 = 5.9 mJ

## Energy per step (estimate from measurements)

If the capacitor voltage rises from V1 to V2 after N steps:

E_step = (1/2 x C x (V2^2 - V1^2)) / N

Example: C = 470 uF, V1 = 0 V, V2 = 3 V after N = 50 steps

E_total = 0.5 x 470e-6 x 9 = 2.1 mJ
E_step = 2.1 mJ / 50 = 42 uJ per step

## Average power while walking

Walking rate is around 2 steps per second.

P_avg = E_step x steps per second

Example: 42 uJ x 2 = 84 uW

## LED requirement for comparison

A small LED at about 2 mA and 2 V uses roughly 4 mW. Harvested power is far below this, so LEDs will only flash briefly using stored energy.

## Order-of-magnitude summary

| Quantity | Typical range for this build |
|---|---|
| Open-circuit voltage per disc per step | 5 - 20 V |
| Energy per step (whole array) | tens of uJ to a few mJ |
| Average power while walking | tens of uW to a few mW |

## Your measured data

Fill in `test-data/measurements-template.csv`, then compute your own E_step using the formula above.
