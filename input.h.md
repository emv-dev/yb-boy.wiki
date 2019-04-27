A small header file for wrapping pin declarations and functions. To get it working, one needs to change the following code to represent their own connections.

```
byte rowPins[ROWS] = {5, 6, 9, 10}; //connect to the row pinouts of the kpd
byte colPins[COLS] = {11,12,13}; //connect to the column pinouts of the kpd
```

## Some useful functions

Just so you know, the following functions also have no argument variants.

* `void eraseChar(int n)`
    * Starting from current position erases n characters assuming one uses characters of `CHARW CHARH` size as defined in lcd.h. Probably only works with `textSize(1)` default font of the LCD.
* `int numInput(String prompt);`
    * Input bar that takes in numbers from the keypad, erasing using `*` and submitting using `#`.
* `void wait(String prompt);`
    * Hangs up the program until a key is pressed. You can supply your own custom prompt or just use the default.