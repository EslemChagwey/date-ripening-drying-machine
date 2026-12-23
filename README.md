# Date Ripening and Drying Machine

Mechanical design of a two-stage machine for processing dates: a ripening chamber using steam and ethylene, followed by a conveyor dryer with forced air.

Final-year project (PFE), ISET Mahdia, carried out with an industrial partner.

> **Status:** design study. The machine was modelled and analysed in SolidWorks; no prototype is shown here.

![Ripening chamber](docs/images/ripening-chamber.png)

## Objective

Natural ripening is slow and hard to control. The goal is to shorten it to a 4 to 10 hour cycle and then dry the fruit in a separate, continuous step.

## How it works

```mermaid
flowchart LR
    W[Water + gas burner] --> B[Boiler: steam]
    E[Ethylene generator] --> C[Ripening chamber]
    B --> C
    F[Fan] --> C
    C --> D[Conveyor dryer]
    A[Cool air fans] --> D
    D --> P[Packaging]
```

## Stage 1: ripening chamber

| Specification | Value |
|---|---|
| Internal dimensions | 2.90 x 2.36 x 2.26 m (15.5 m³) |
| Load | 20 trays on a trolley |
| Theoretical maximum load | about 257 kg of dates |
| Food-contact material | AISI 316 stainless steel |
| Air circulation | 20 m³/min at 1500 Pa |
| Fan motor | 1.2 kW DC |

## Stage 2: conveyor dryer

![Conveyor dryer](docs/images/conveyor-dryer.png)

| Specification | Value |
|---|---|
| Drying air temperature | 20 to 25 °C |
| Belt speed | 0.5 m/s |
| Belt width | 956 mm |
| Pulley diameters | 96 mm / 168 mm |
| Selected motor | 48 V DC, 161 W rated output |

![Drying fan](docs/images/drying-fan.png)

## Structural analysis

Static finite element studies in SolidWorks.

| Tray | Trolley |
|---|---|
| ![Tray stress](docs/images/fea-tray.png) | ![Trolley stress](docs/images/fea-trolley.png) |

| Check | Result |
|---|---|
| Tray, maximum von Mises stress | 24.8 MPa (yield strength 245 MPa) |
| Tray, minimum safety factor | 9.9 |
| Trolley, maximum von Mises stress | 11.4 MPa |
| Trolley leg buckling (40 x 40 x 4 mm tube) | 4.6 kN allowable for 1.7 kN applied |

## Design method

1. Functional analysis: need statement, octopus diagram, SADT, FAST
2. Comparison of solutions using weighted criteria
3. Sizing: structure, fans, belt drive, bearings, welds
4. 3D modelling and finite element analysis in SolidWorks

## Limitations

- Design study only: performance has not been measured on a real machine.
- Boiler sizing is preliminary and needs a full heat and moisture balance.
- The speed reduction between the motor and the drive pulley still has to be defined.
- Ethylene is flammable. A real machine needs gas detection, ventilation, a separated burner and a formal safety assessment.

## Contact

Chagwey Eslem, electromechanical engineering student at ESPRIT, Tunisia

[github.com/EslemChagwey](https://github.com/EslemChagwey)
