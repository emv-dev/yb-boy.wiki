# The Controllers
PI Control is implemented in code using `temperatureController` and `generalController` classes. The reason for implementing these classes is that PI loops in general have a lot of variables and helper functions that can be quite annoying to have taking up a lot of space in the main loop and so are semantically divided as shown below with their code used in `temperatureController.cpp`. The class names follow the basic components needed in an actual experimental setup.

Their definition is given in `temperatureController.h` and is shown below for v1.0. See the code for updated code. But the gist is here.

![](https://github.com/collegefishies/yb-boy/blob/v1.x/imgs/code/controller_classes.png)

## To use these classes!

Call `setVoltage` and `setResolution` as shown in [M4TempController.ino](./M4TempController.ino). 

* `setVoltage` defines the voltage that power supply voltage that the M4 is running against. This is an important number because it specifies the accuracy with which temperatures and voltages are read out from the Thermistor classes and quite possibly analogOutputs. I've forgotten. Just set it to be the voltage that your board uses! For the feather M4 that's 3.3 volts, which is accurate enough for us.
* `setResolution` let's the program know both what your board is capable of and to use that resolution in calculations of actual values taken from analogRead. This is important as otherwise you'll get back **undefined** behavior if you don't set this. It also let's you use the full power of the board as by default, if I recall correctly, arduino uses 10 bits only. The feather M4 has 12 bits!

### saveConfig/loadConfig

* `saveConfig`/`loadConfig` are useful functions for saving the variables used in the PI lock either to an SD card  or the onboard 2MB chip that the feather M4 has. This functionality is enabled by the `expressMem.h` file supplied by Adafruit. If this file is not available or is commented out from `temperatureController.h`, the program will save PI parameters to a JSON file on the external SD card. Upon starting the YbBoy, you'll get a notification if you have these config files and whether or not they loaded properly from either of the external memories. See the code for more details, and if you want to implement saving program variables for your own usage.