# Revision History

* Commit 7e01e98dd57f52c02c3f067ac86b61ab23e1232a
    * v1.0 Initial Bare Bones Bug Free Working Release


# How to use the Compiled Program
Compile the latest working commit. This should be in the v1.x branch. Compile and upload to your feather M4 board.

# How to Interface the YbBoy with the real world

## Things to Note before Compiling
You're going to need to switch the pinouts depending on how you wired up your particular feather board. In particular, you're going to need to specify the wires belonging to the **LCD and Keyboard** as well as the **analog inputs and outputs** that connect to the hardware that actually does the temperature controlling, these can be found in `lcd.h` and `input.cpp`, the temperature control pins are set via a small section in `void setup()` as shown in the following figure.

![](https://github.com/collegefishies/yb-boy/blob/v1.x/imgs/code/analogPins.png)

Note that they use instances `eom` and `ram` of the classes `TemperatureController` and `GeneralController` respectively. See [temperatureController.h](./temperatureController.h) for more info.

We've implemented an external switch to switch from the YbBoy to an external temperature controller, this external switch also drives a boolean signal connected to `SWITCHPIN`. If you don't have or don't want this functionality remove all instances of `SWITCHPIN` from the code. When the boolean signal is activated in some sense, the YbBoy ceases integrating and RAM locking and only logs data.

## Once you've compiled
Congratulations you now have a working temperature controller..

# How to modify the Program for your Own Needs

