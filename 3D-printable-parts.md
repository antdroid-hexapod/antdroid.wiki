#3D printable parts

[Assembly guide](https://github.com/pando85/antdroid/wiki/Assembly-guide) > [Hardware components](https://github.com/pando85/antdroid/wiki/Assembly-guide#1-hardware-components) > [3D printable parts](https://github.com/pando85/antdroid/wiki/3D-printable-parts)

The parts have been ***designed in CATIA  V5r21*** with a ***full parametric design***, witch allows you to easily ***resize and adapt*** the model to your own servos or hardware requirements.

Unfortunately, CATIA is not a free opensource program, so if you want to modify it, you will need a license. We would like to port it to a free software solution but, at the moment, it is not posible.


## 3D printable parts
All the parts have been exported to ***stl format***, so you can easily print them.

### Recommendations for printing

| Part             | Layer Height | Infill | Support  | Number of Pieces | Plastic (g) | Material   |
|------------------|--------------|--------|----------|------------------|-------------|------------|
| [Coxa](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Coxa.stl)             |      0.2     |   40%  |    Yes   |         6        |     189     |     PLA    |
| [Femur](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Femur.stl)            |     0.25     |   40%  |    No    |         6        |      30     | PLA or ABS |
| [Femur simetria](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Femur%20simetria.stl)   |     0.25     |   40%  |    No    |         6        |      30     | PLA or ABS |
| [Separador](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Separador.stl)        |      0.2     |   40%  |    No    |         6        |      9      |     PLA    |
| [Tibia](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Tibia.stl)            |      0.2     |   40%  |    Yes   |         6        |     342     |     PLA    |
| [Tapa servo](https://github.com/pando85/antdroid-hardware/blob/master/stl/996R/Tapa%20servo.stl)       |      0.1     |   50%  |    Yes   |        18        |     128     | PLA or ABS |
| [Base inferior](https://github.com/pando85/antdroid-hardware/blob/master/stl/cuerpo/Base%20inferior.stl)    |      0.2     |   25%  |    No    |         1        |     156     |     PLA    |
| [Base superior](https://github.com/pando85/antdroid-hardware/blob/master/stl/cuerpo/Base%20superior.stl)    |      0.2     |   25%  |    No    |         1        |     158     |     PLA    |
| [Base superior RPI2](https://github.com/pando85/antdroid-hardware/blob/master/stl/cuerpo/Base%20superior%20RPI2.stl)    |      0.2     |   25%  |    No    |         1        |     158     |     PLA    |
| [Separador cuerpo](https://github.com/pando85/antdroid-hardware/blob/master/stl/cuerpo/Separador%20cuerpo.stl) |      0.2     |   40%  |    No    |         2        |      19     |     ABS    |
| [Soporte camara](https://github.com/pando85/antdroid-hardware/blob/master/stl/cuerpo/Soporte%20camara.stl)   |      0.2     |   40%  |    No    |         1        |      20     |     ABS    |
| [Pie](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Pie.stl)              |  0.1            | 50%       |    Yes   |         6        |             |  PLA or ABS         |


***WARN***: To date, Raspberry Pi(RPi) B+ and RPi 2 have been released. We have designed two different cases for the top frame, one called ***base superior*** and a second one called ***base superior RPi2***. You have to print ***ONLY one*** of the two models depending on the model of RPi you have bought. We suggest you to buy the new model but we support the older one too if ou want to use it.

-----------------------
See also

|[2. Nuts and bolts](https://github.com/pando85/antdroid/wiki/Nuts-and-bolts)|[3. Vitamins](https://github.com/pando85/antdroid/wiki/Vitamins)|
|--------------|-----------|