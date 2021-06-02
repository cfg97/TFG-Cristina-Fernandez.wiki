# Introduction
The simulator's control has been carried out from a state machine. For this reason, four different states have been declared: 
<p align="center">
  <img src="https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/Images/Small/Esquema_funcionamiento_mesa_modelado.png">
</p>

* Status 0 (Home): Check whether the current position's value of the movable bridge coincides with the last position stored in EEPROM memory.  
* Status 1 (Menu): The menu shows the parameters that can be varied when carrying out the simulation (initial position, final position and velocity). 
* Status 2 (Definition of variables): When selecting initial position and final position, the LCD display can vary by 1, 10 or 100 (in millimeters). For speeds between 1 mm/h and 10 mm/h, the value will vary by 1, while for speeds between 10 mm/h and 100 mm/h, it will vary bay 10. 
* Status 3 (Move movable bridge):


