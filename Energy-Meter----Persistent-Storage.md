The firmware in the bl-energymeter branch has two additional endpoints enabled:

EID 7 gives the kWh in float. It is not resettable.
EID 8 also gives the kWh in float, but can be reset by writing an arbitrary float value to the endpoint.

In order to persistently store the energy metering values in the EEPROM (in case of a power outage or should the Plug+ be unplugged), you need to make some hardware modifications.

 * Cut the trace going from IC2(the microcontroller)'s pin 43 to R5 (on the dev-boards, R5 is missing, so the trace goes to T1 - cut it anyway). ** This disables the ability to toggle the relay ** but the analog input is needed for the comparator monitoring the supply voltage.
 * Put an additional 470µF capacitor in parallel to C10.
 * Put a voltage divider with 1kOhm / 8.2kOhm in parallel to the Capacitor (the smaller resistor to ground, the larger one to the supply voltage). Connect the center of the voltage divider to pin 43 of IC2.

TODO TODO TODO Schmatic / Photo!

The capacitor keeps the board running for a short time even when the power is out. The voltage divider breaks the voltage from the rectifier (somewhere between 10 and 15V in normal operation) down to something the microcontroller can handle. Pin 43 is used for the analog comparator, where the voltage from the voltage divider is compared to the internal bandgap voltage (~1.1V). The values of the resistors are chosen so that the divided voltage drops below the reference voltage when the supply voltage goes below approximately 10V. This triggers the analog comparator interrupt, which has the eeprom write code in its interrupt routine.

Between the firing of the interrupt and the supply voltage of IC2 (what comes out of IC3) dropping we have about 150-160ms to go, even with a LED on. So we have enough time to write some values to the EEPROM. In a test without LEDs on 50 to 60 bytes could be written to the EEPROM before the microcontroller shut down.

After modifying the hardware, you can activate the METERING_ENERGY_PERSISTENT setting in your hexabus_config.h

Then the metering value should be written to the EEPROM every time the power is turned off.