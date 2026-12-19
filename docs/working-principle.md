# Working Principle

## Piezoelectric effect

Certain materials (quartz, PZT ceramics, PVDF polymer) generate an electric charge when mechanically stressed. A typical buzzer disc has a thin piezoceramic layer bonded to a brass plate. When the disc bends, the ceramic is strained and a voltage appears across the electrodes.

## From footstep to electricity

| Stage | What happens |
|---|---|
| Heel strike | Body weight compresses or bends the disc |
| Piezo response | Disc outputs a short AC voltage spike |
| Rectification | Diode bridge converts AC to DC |
| Storage | Capacitor accumulates charge across steps |
| Use | Stored energy lights an LED or powers a low-power load |

## Why output is small

- Piezo discs are high-impedance, low-current sources.
- Most of the shoe's flex is absorbed by foam and sole instead of bending the disc.
- A single step lasts only a fraction of a second, so energy per event is tiny.

## Where to place discs

- **Heel:** highest force at heel strike.
- **Forefoot / ball of foot:** push-off force.

## Ways to improve harvesting

- Concentrate force with small rubber bumps or raised points over each disc.
- Use more discs in a distributed array.
- Use an energy-harvesting IC to match the source impedance.
- Consider multilayer piezo stacks or PVDF film for better strain coupling.
