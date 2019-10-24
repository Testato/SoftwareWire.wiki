# Overview of Arduino I2C libraries

The number of software I2C libraries are still increasing.
This pages gives an overview of many libraries for I2C for Arduino boards.

* The "Arduino Wire compatible functions" means that the functions are named the same as the functions of the Arduino Wire library, and it is a drop-in replacement for the Arduino Wire library.  
* If compatible with the library in use, the [I2C Anything by Nick Gammon](http://www.gammon.com.au/i2c) can be used to read and write variables and data that are longer than a byte in a easy way.
* Software implementations
  * Generally master-mode only. There are a few I2C software slave implementations, but they do not follow the I2C requirements and are only for one type of processor.  
  * Beside master and slave, there is also a [I2C sniffer](https://community.atmel.com/projects/i2c-twi-sniffer) (not Arduino code), using the USI of an ATtiny.
  * As far as I know, none of the software implementations support multi-master I2C buses.

| Library | Hardware / Software | Arduino Wire compatible functions | Multiple I2C buses | Slave mode | Notes |
| --- | --- | --- | --- | --- | ---- |
| [Arduino Wire](https://www.arduino.cc/en/Reference/Wire) | hardware | yes | If the hardware supports it | no | There are a number of different official Wire libraries for the different boards. |
| [SoftwareWire](https://github.com/Testato/SoftwareWire) | software | yes | yes | no | Runs at 100kHz clock speed on a Arduino Uno. |
| Steve Marple [SoftWire](https://github.com/stevemarple/SoftWire) | software | yes | yes | no | Supports clock pulse stretching. |
| [XantoI2C](https://github.com/xantorohara/XantoI2C) | software | no | yes | no | Made from scratch, using straighforward Arduino functions. |
| [SWire](https://github.com/RaemondBW/SWire) | software | yes | yes | no | Based upon XantoI2C. |
| todbot [SoftI2CMaster](https://github.com/todbot/SoftI2CMaster) | software | yes | yes | no | |
| felis-fogg [SoftI2CMaster](https://github.com/felias-fogg/SoftI2CMaster) | software | yes (with the supplied SoftWire.h) | yes ? |  no | using assembly for timing. |
| felias-fogg [SlowSoftWire](https://github.com/felias-fogg/SlowSoftWire) | software | yes | yes |  no | Using compatible standard Arduino functions. Using the Stream class, just like the Arduino Wire library. |
| Seeed-Studio [Arduino Software I2C](https://github.com/Seeed-Studio/Arduino_Software_I2C/) | software | yes | yes |  no | |
| DSSCircuits [I2C-Master-Library](https://github.com/DSSCircuits/I2C-Master-Library) | hardware | no | ? | no | |
| Greiman [SoftI2cMaster](https://github.com/greiman/DigitalIO/tree/master/src) | software | no | ? | no | |
| [brzo_i2c](https://github.com/pasko-zh/brzo_i2c) | software ? | no | ? | no | For the ESP8266, written in assembly language. |
| [HardWire](https://github.com/thexeno/HardWire-Arduino-Library) | hardware | yes | ? | no | Like the Arduino Wire library, but with extras. |
| [TinyWireM](https://github.com/adafruit/TinyWireM) | hardware | yes | no | no | For ATtiny microcontrollers. Master mode. |
| [TinyWireS](https://github.com/rambo/TinyWire/tree/master/TinyWireS) | hardware | yes | yes ([note on request handler](https://github.com/rambo/TinyWire/issues/36#issuecomment-336650396)) | yes | For ATtiny microcontrollers. Slave mode. |
| [USIWire](https://github.com/puuu/USIWire) | hardware | yes | no | no | For ATtiny microcontrollers. |
| [TinyI2C](https://github.com/technoblogy/tiny-i2c) | hardware | no | no | no | For ATtiny microcontrollers. |
| [SoftIIC](https://github.com/cirthix/SoftIIC) | software | no | yes | yes | Software I2C for master and slave mode. The software slave mode works with some restrictions. |
| [ESP8266 Wire](https://github.com/esp8266/Arduino/tree/master/libraries/Wire) | software | yes | no | no | The official Wire compatible library of [esp8266.com](http://www.esp8266.com/) is a software implementation. |
| [BitBang_I2C](https://github.com/bitbank2/BitBang_I2C) | software | no | no | no | Larry Bank has also a Multi-BitBang version. |
| [brzo_i2c](https://github.com/pasko-zh/brzo_i2c) | software | no | no | no | Written in assembly for the ESP8266. Up to 1 MHz clock speed. |
  
There is a I2C library by rinkydinkelectronics.com which is the only library that uses `shiftOut()` for the 8 databits, and after that it reads or writes the acknowledge bit. This is also the only library that sets the SDA signal as a output HIGH and LOW instead of relying on the pullup resistor. When the Slave should respond, the SDA signal is set as input, just before the rising clock of SCL to avoid a shortcut.