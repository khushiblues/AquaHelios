# AquaHelios
Solar-powered atmospheric water generator using a two-stage cascaded Peltier architecture to condense drinkable water from ambient humidity, with battery backup and integrated filtration for off-grid use. Patent registered.
# AquaHelios: Solar-Powered Atmospheric Water Generator

> A two-stage cascaded Peltier system that pulls drinkable water out of the air, powered entirely by the sun.

**Status:** Final-year B.Tech project | Patent registered

## Overview

Many remote and off-grid places have no reliable access to clean drinking water, but the air around them always holds moisture. **AquaHelios** is an atmospheric water generator (AWG) that condenses that moisture into potable water without needing grid electricity or bulky compressors.

Think of a cold glass of water on a hot day: droplets form on the outside because the glass cools the air next to it below its dew point. AquaHelios does the same thing on purpose, using thermoelectric (Peltier) modules to make a surface cold enough to collect water continuously.

## What makes it different

Most Peltier-based AWGs use a single cooling stage, which struggles to reach low enough temperatures to condense water efficiently. AquaHelios uses a **two-stage cascaded architecture**:

- The **hot side of the second Peltier module sits on the cold side of the first**, so the second stage starts from an already-cooled surface.
- This allows a **lower condensation temperature** than a single stage can reach, improving water collection from ambient humidity.

## Key features

- **Two-stage cascaded Peltier cooling** for lower condensation temperatures
- **Solar PV powered** with **battery backup**, so it works off-grid and keeps running when sunlight drops
- **Integrated filtration** to deliver drinking-grade output
- **No compressor or refrigerant**, making it simple and quiet

## How it works

```
Ambient air  ->  Stage 1 Peltier (pre-cool)  ->  Stage 2 Peltier (deep cool)
                                                        |
                                              Condensation on cold surface
                                                        |
                                              Collection -> Filtration -> Drinking water

Solar PV panel -> Charge control -> Battery -> Powers fans + Peltier modules
```

## Potential applications

- Defense and field operations
- Rural and off-grid communities
- Disaster relief
- Agriculture

## Tech and components

| Area | Details |
|------|---------|
| Cooling | Two-stage cascaded thermoelectric (Peltier) modules |
| Power | Solar PV panel + battery backup |
| Water treatment | Integrated filtration for potable output |
| Domain | Embedded / power electronics / thermal design |

<!-- Add your own specifics here: Peltier model numbers, panel wattage, battery type, microcontroller, sensors -->

## Results

<!-- Add measured numbers only if you have them: liters per day, humidity and temperature conditions, power draw -->

## Gallery

<!-- Add photos of the prototype, circuit diagram and block diagram -->

## Team

Co-invented by a 6-member team at YCCE Nagpur.

- Khushi Girnare
- *(add teammates and your faculty guide)*

## Future scope

- Smart control and sensing (humidity-aware operation, data logging)
- Higher water yield through improved heat dissipation
- Scaling up for commercialization via licensing, a startup or technology transfer

## License

*(Add a license, e.g. MIT, if you plan to publish code or design files.)*
