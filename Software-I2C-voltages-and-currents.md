# Software I2C voltages and currents

The hardware I2C controller inside the microcontroller or processor has specific hardware to meet the I2C requirements. For example a reduced slew rate, a filter, a maximum pull-down current of about 3mA, and so on.
This will reduce voltage spikes and current spikes on the I2C bus.

With a software I2C library, the pull-down current could be up to 40mA for an Arduino Uno. That will create a current peak, resulting into electrical noise in the wires of the I2C bus.  

The software I2C libraries are more compatible with a I2C bus with lower voltages.  
For example the Arduino Uno requires 3.5V for a valid high level with the hardware I2C controller. However a normal digital input requires only 3.0V for a valid high level. The Arduino Leonardo and Micro require even less voltage.  
That means when a pcb is finished and it turnes out that a I2C level shifter was needed after all, then replacing the Arduino hardware Wire library with a software I2C library might make it work.

## Conclusion
The result of using a software I2C library instead of the hardware I2C controller can not be predicted, it depends on many things and differs from situation to situation.
