### Hardware

First modify your Hexabus board to use 3.3V, but completely remove R22 and R24 (see [here](Supply modification the Low Voltage board)). Now solder the HYT321's SDA pin to pin 20 (R24) on the ATmega and the SCL pin to pin 19 (R22). Connect the HYT321 to VCC and Ground and solder 4,7k pull-up resistors between SDA and VCC and SCL and VCC.

### Software

In _hexabus_config.h_ set _I2C_ENABLE_ and _HUMIDITY_ENABLE_ to 1.

If you also want to use the HYT321's temperature sensor, set _TEMPERATURE_ENABLE_ to 1 and _TEMPERATURE_SENSOR_ to 1.

Humidity can now be read via EID 5 and temperature via EID 3.