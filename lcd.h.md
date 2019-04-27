## To-Do

* Change LCD Global variables/methods to be font independent.
```
#define CHARW   6
#define CHARH   8
#define SCR_WIDTH_IN_CHARS  25
#define SCR_HEIGHT_IN_CHARS 16
#define BACKGROUND ST7735_BLACK
```

* Set background as a option in the header file.

## Hardware Pre-requisites

One needs to change the following variables according to their own pinout.
```
#define TFT_CS 0
#define TFT_DC 4
#define TFT_RST -1
```

## Useful Functions

* `void cls()` fills the screen with `BACKGROUND` color and sets the cursor to the origin.