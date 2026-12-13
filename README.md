# Kaleidoscope Projector

![Kaleidoscope projector and design](Overview.jpg)

## Overview

The Kaleidoscope Projector is a small DIY light installation. It projects a colorful, slowly rotating kaleidoscope image onto a wall or ceiling.

I would love to see others build this projector or adapt the design to their own ideas. 

## Background

I had the idea to build a projector that would cast kaleidoscope patterns onto a wall. I could not find any existing projects to build on, apart from a kit featured in a Japanese magazine that was not available to me. So I started designing my own.

The projector consists of a kaleidoscope with a powerful LED shining through it from one end. At the other end, a lens projects the kaleidoscope image onto a wall, or onto the ceiling via a mirror. A small belt drive slowly rotates the kaleidoscope, creating the characteristic changing patterns.

![Kaleidoscope projection in motion](Kaleidoscope%20Projection.gif)

The build combines 3D-printed parts with a lens, a transparent cell filled with colorful glass pieces, a motor, and an LED module.

## Size and projection

The projector measures approximately **30 × 8 × 15 cm** (length × width × height). At a projection distance of around **1–2 m**, the image is approximately **1.5 m in diameter**. The exact size and sharpness depend on the setup and projection distance.


## Build guide

### Parts and materials

#### 3D-printed parts
| Part | Qty | Print file | Print notes |
| --- | ---: | --- | --- |
| Triangle | 3 | Triangle.stl | ![Triangle](./3DPrintFiles/Triangle.png) |
| Roller Bracket | 2 | Bracket.stl | ![Bracket](./3DPrintFiles/Bracket.png) |
| Container | 2 | Container_Plexiholder1.stl, Container_Plexiholder2.stl | ![Container](./3DPrintFiles/Container.png) |
| Adapter Lens | 1 | AdapterLens.stl | ![AdapterLens](./3DPrintFiles/AdapterLens.png) |
| Adapter Motor | 1 | AdapterMotor.stl | ![AdapterMotor](./3DPrintFiles/AdapterMotor.png) |
| Adapter Container | 1 | AdapterContainer.stl | ![AdapterContainer](./3DPrintFiles/AdapterContainer.png) |

#### Other components
| Component | Qty | Specification | Source |
| --- | ---: | --- | --- |
| Lens | 1 | D50 f150 | e.g. https://de.aliexpress.com/item/1005004507246766.html |
| Bearing | 4 | any small size that fits to the 3D-printed bracket | e.g. https://www.roboter-bausatz.de/p/10-x-kugellager-625.zz-5-16-5-mm |
| Belt | 1 | "GT2" so it fits to the Pulleys and 3D-printed motor adapter | e.g. https://www.roboter-bausatz.de/p/208mm-geschlossener-gt2-zahnriemen-104-zaehne |
| LED module | 1 | very bright LED, ideally with a diameter around 50mm  | e.g. https://www.ledkia.com/de/kaufen-herkommliche-led-lampen-gu10/86799-led-modul-10w-no-flicker-fur-downlight-ring-mr16-gu10.html |
| Motor + pulleys| 1 | GT2 belt, slow motor with ca. 24 rpm at 6V | https://www.roboter-bausatz.de/p/gt2-riemenscheibe-20-zaehne-5mm-bohrung-fuer-6mm-riemen https://www.amazon.de/dp/B07DWLMPZ7 |
| Self-adhesive mirror foil | 1 |  | Your local craft store or https://de.aliexpress.com/item/1005003028380198.html |
| Mounting base |  | For example the Makerbeam Set | https://www.berrybase.de/makerbeam-premium-starter-kit-schwarz-eloxiert-10x10mm-profile-winkel-eckwuerfel-schrauben-box |
| Petri dish with a lid or other transparent container | 1 | 60mm diameter |  |
| Colorful glass shapes |  | as non-reflective and translucent as possible | Your local craft store |
| Various screws, nuts and tape |  |  |  |
| Power Supply | 1 | Select based on the motor and desired speed |  |

 Optional: 
- Plexiglas and magnets fitting to the 3D-printed parts "Container", if you would like to build your own container for the glass shapes. Otherwise the petri dish with a lid or other transparent container is needed
- Mirror if the projection should be on the ceiling


### Assembly
![KaleidoscopeProjector](KaleidoscopeProjector.png) 
#### Kaleidoscope
- Apply mirror foil to the “Triangle” parts
- <img src="images/Triangle.jpg" alt="Triangle" width="300">
- Tape the triangle together
- Slide the “Adapter Motor” over the triangle
- Secure the lens in the “adapter lens”, e.g. with double-sided tape
- Place container with glass shapes into the “Adapter Container”
- <img src="images/Container.jpg" alt="Container" width="300">
- Slide the triangle into the “Motor Adapter” and “Lens Adapter”. If there's too much wobble, you can compensate for it by wrapping some tape around the triangle

- Screw the roller onto the roller bracket
- Attach the bracket and motor to the base plate, Makerbeams, or other base
- <img src="images/RollerBracket.jpg" alt="Triangle" width="300">
- The kaleidoscope, along with the adapters, can now be placed on the ball bearings. It rests loosely there and is then rotated by the motor.
- Place the belt over the adapter and the motor
- <img src="images/Motor.jpg" alt="Motor" width="300">

#### Lighting
- Mount the LED module so that it shines into the “adapter container” but does not touch it, allowing it to rotate freely. This also leaves some space for heat to dissipate from the LED.

#### Motor Drive
- Depending on the motor you select, you can adjust the drive voltage to change the rotational speed

#### Projection optics
Currently, the projector is designed to produce a focused image at a distance of approximately 1 meter. If this distance is to be increased, the kaleidoscope must be made shorter or a different lens must be selected.
I will add the calculations for this here later.


Shield: [![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg



