# Introduction
The simulator's control has been carried out from a state machine. For this reason, four different states have been declared: 
<p align="center">
  <img src="https://github.com/cfg97/TFG-Cristina-Fernandez/blob/main/Images/Small/Esquema_funcionamiento_mesa_modelado.png">
</p>

* Status 0 (Home): Check whether the current position's value of the movable bridge coincides with the last position stored in EEPROM memory.  
* Status 1 (Menu): The menu shows the parameters that can be varied when carrying out the simulation (initial position, final position and velocity). 
* Status 2 (Definition of variables): When selecting initial position and final position, the LCD display can vary by 1, 10 or 100 (in millimeters). For speeds between 1 mm/h and 10 mm/h, the value will vary by 1, while for speeds between 10 mm/h and 100 mm/h, it will vary bay 10. 
* Status 3 (Move movable bridge): Once the value of the variables has been set, there will be three options:
    1) If the data stored in the EEPROM memory is not reliable, the movable bridge will go to the zero position. 
    2) In case you want to start at an other position than the current one, the moving bridge will move to that position at maximum speed. 
    3) Carry out the experiment from the initial set distance to the final distance at the speed required by the user.   

# Saving variables in EEPROM memory 
First of all, the EEPROM library must be included in the code.
    <p>`include <EEPROM.h>`

Two variables will be necessary to know the position of the movable bridge:
1. ***x_eeprom***: variable of the position stored in the EEPROM
2. ***x***: variable storing the actual position of the movable bridge

Once the library is included and the variables are initialized, the actual value of the bridge will be compared with the value stored in the EEPROM. To do this, the value stored in the EEPROM is taken out:
    <p>`EEPROM.get(address, data) => EEPROM.get(DIR_EEP, x_eeprom);`

When the movable bridge is moved, the value of x_eeprom will have to be updated and stored back into memory. 
    <p>`EEPROM.put(address, data) => EEPROM.put(DIR_EEP, x_eeprom);`

# LCD display programming
First of all, the LiquidCrystal library must be included in the code.
    <p>`include <LiquidCrystal.h>`



# Arduino Code
The Arduino code can be found at the following link: 