# The Controllers
PI Control is implemented in code using `temperatureController` and `generalController` classes. The reason for implementing these classes is that PI loops in general have a lot of variables and helper functions that can be quite annoying to have taking up a lot of space in the main loop and so are semantically divided as shown below with their code used in `temperatureController.cpp`. The class names follow the basic components needed in an actual experimental setup.

Their definition is given in `temperatureController.h` and is shown below for v1.0. See the code for updated code. But the gist is here.

![](https://github.com/collegefishies/yb-boy/blob/v1.x/imgs/code/controller_classes.png)

## To use these classes!

Call `setVoltage` and `setResolution` as shown in [./M4]