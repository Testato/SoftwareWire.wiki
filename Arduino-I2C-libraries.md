# Overview of Arduino I2C libraries

The number of software I2C libraries are still increasing.
This pages gives an overview of many libraries for I2C for Arduino boards.

The "Wire compatible" means that the functions are named the same as the functions of the Arduino Wire library, and it is a drop-in replacement for the Arduino Wire library.

The software implementations are for master mode only. There are a few I2C software slave implementations, but they do not follow the I2C requirements and are only for one type of processor.

| Library | hardware/software | Wire compatible | Multiple I2C busses | notes |
| --- | --- | --- | --- | --- |
| [Arduino Wire](http://www.arduino.cc/en/Reference/Wire) | hardware | yes | If the hardware supports it | There are a number of different official Wire libraries for the different boards. |
| [SoftwareWire](http://github.com/Testato/SoftwareWire) | software | yes | yes | Runs at 100kHz clock speed on a Arduino Uno. |
| Steve Marple [SoftWire](http://github.com/stevemarple/SoftWire) | software | yes | yes | supports clock pulse stretching. |
| [XantoI2C](http://github.com/xantorohara/XantoI2C) | software | no | yes | Made from scratch, using straighforward Arduino functions. |
| [SWire](http://github.com/RaemondBW/SWire) | software | yes | yes | based upon XantoI2C. |
| todbot [SoftI2CMaster](http://github.com/todbot/SoftI2CMaster) | software | yes | yes | |
| felis-fogg [SoftI2CMaster](http://github.com/felias-fogg/SoftI2CMaster) | software | yes (with the supplied SoftWire.h) | yes ? | using assembly for timing. |
| felias-fogg [SlowSoftWire](http://github.com/felias-fogg/SlowSoftWire) | software | yes | yes | using very compatible standard Arduino functions. Using the Stream class, just like the Arduino Wire library. |
| Seeed-Studio [Arduino Software I2C](http://github.com/Seeed-Studio/Arduino_Software_I2C/) | software | yes | yes | |
