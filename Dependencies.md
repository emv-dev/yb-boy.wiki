# Important Note for MacOS users

In version MacOS 10.15, 32 bit program support was removed. Below Arduino 1.8.10 will not compile as they are using 32 bit compilation tools.

While >=1.8.11 (up to 1.8.13) seems to compile, it is unable to download libraries using the Arduino Library Manager.

A work around is to download 1.8.9 for downloading libraries and using the modern version for compiling. For your sanity rename the apps to include the version numbers before you install.


# Outline for Installation
* Install Arduino 1.8.9 or newer. (If it fails run, or install anything, use the same version numbers given here.)
* Check out the guide on [Feather M4 Express](https://learn.adafruit.com/adafruit-feather-m4-express-atsamd51) to install the board using the board manager.
* Install the libraries listed in **Software** below using the Arduino library manager.
* Update the pinouts in `input.cpp` and `lcd.h` for your particular build.

## Hardware
The yb-boy is constructed using the following products from adafruit for a total of $55.14

* [Hammond 1590B Enclosure](https://www.digikey.com/product-detail/en/hammond-manufacturing/1590B/HM151-ND/131015) - $8.34
* [1.8" ST7735 TFT Screen with SD Card](https://www.adafruit.com/product/358) - $19.95
* [Feather M4 Express](https://www.adafruit.com/product/3857) - $22.95
* [Membrane 3x4 Matrix Keypad](https://www.adafruit.com/product/419) - $3.95
* [500mAh Li-Ion Battery](https://www.adafruit.com/product/1578) - $7.95
    * **Note!** You can get a 2000mAh that'll fit in the box just fine for $13 dollars from adafruit.

The matrix keypad needs to be cut down with care taken for the wires, and holes milled out for the screen. 

## Software

Since the box is constructed so heavily from adafruit components it relies on the tutorials listed with the products but for reproducibility, the explicit libraries used will be included here.

* Compiled using Arduino 1.8.9
    * Libraries were installed using the Library Manager in the IDE, but external links are given here for reference.

* [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library) version 1.4.8
* [Adafruit ST7735 and ST7789 Library](https://github.com/adafruit/Adafruit-ST7735-Library) version 1.2.8
* [Keypad by Mark Stanley, Alexander Brevig](https://playground.arduino.cc/Code/Keypad/#CurrentVersion) version 3.1.1
* [RTClib by Adafruit](https://github.com/adafruit/RTClib) version 1.2.0
* [Adafruit SPIFlash](https://github.com/adafruit/Adafruit_SPIFlash) version 2.0.1
    * For storing values upon reset in the Express line of boards that adafruit sells.
* [ArduinoJSON](https://arduinojson.org/?utm_source=meta&utm_medium=library.properties) version 6.10.1
### Built-in Libraries

* SPI version 1.0
* Wire version 1.3.0