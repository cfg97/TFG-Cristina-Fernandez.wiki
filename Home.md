# Design and fabrication of an automatic geological simulator based on free hardware, from CAD parts programmed in Python

A geological simulator is a mechatronic system, which means that it consists of a mechanical and an electronic part. 

* Mechanical part: Constitutes the structure of the modeling table.
* Electronic part: This part is made up of all those components that allow the control of the modeling table. 

<p align="center">
  <img src="https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/Images/Small/Simulador_small.PNG">
  <img src="https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/Images/Small/Simulador_tablas_small.PNG">
</p>

## Printing guidance
All 3D printed parts are printed with PLA using a layer height of 0.15 or 0.2 and a 60% infill. It will be necessary to print all with adhesion and without support. 

| 3D Printed Part | Layer Height | Infill  |
|:-----------------:|:--------------:|:---------:|
| [Y-Axis Holder](https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/stl/base_class.stl)  |   0.15 mm    |   60%   |
| [Nema Motor Holder](https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/stl/NemaMotorHolder_class.stl) |   0.2 mm   |   60%   |
| [Screw Nut Holder](https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/stl/board_class.stl)  |   0.2 mm    |   60%   |
| [Bearing Holder (top)](https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/stl/linbearhouse_top.stl)  |   0.15 mm    |  60%   |
| [Bearing Holder (bottom)](https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/stl/linbearhouse_bot.stl)  |   0.15 mm    |  60%   |
| [Limit Switch Holder](https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/stl/Soporte_FC.stl)  |   0.2 mm    |  60%   |
| [Bottom Coverplate](https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/stl/bottom_coverplate.stl) |   0.15 mm    |  60%   |
## Software
The simulator is controlled by Arduino software. Python and FreeCAD software were used to design the 3D printed parts. 
## Contents
### [Bill of Materials](https://github.com/cfg97/TFG-Cristina-Fernandez/wiki/Bill-of-Materials)
### [Assembly](https://github.com/cfg97/TFG-Cristina-Fernandez/wiki/Assembly)
### [Arduino Programming](https://github.com/cfg97/TFG-Cristina-Fernandez/wiki/Arduino-Programming)
    