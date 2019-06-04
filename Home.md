Welcome to the yb-boy wiki!

# Introduction
The Yb-Boy is a small piece of portable electronics constructed using a matrix keypad, 1.8" ST7735 LCD, and a feather M4 express board. It's intended to be a multipurpose piece of lab electronics allowing one to interface with an experiment in cheap and creative ways. If you want to see how it's constructed check the repo for a pdf on how to construct it/what it looks like.

I've designed a menu.h interface for implementing multiple programs so one can use the Yb-Boy for multiple purposes as one needs fit. Perhaps for plotting and datalogging, or mapping data and fitting parameters.

I've programmed the following applications so far. See [Dependencies](./dependencies) for software installation instructions.

## Applications
* [M4TempController.ino](./M4TempController.ino)
    * Also see source code for documentation

# Contents
[Dependencies](./dependencies)



## Low Level Libraries
* [input.h](./input.h)
* [lcd.h](./lcd.h)
* [bitArray.h](./bitArray.h)

## Software UI Libraries
* [menu.h](./menu.h)
* [graph.h](./graph.h)

## Application Libraries

* [temperatureController.h](./temperatureController.h)