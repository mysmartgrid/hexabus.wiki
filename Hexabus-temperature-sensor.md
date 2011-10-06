## Abstract
It's rather simple to fit a temperature sensor to a hexabus plug. Based on the work started by Mathias, I threw together a working prototype.

## Materials needed
* hexabus plug
* DALLAS DS18S20 one-wire temperature sensor

## How to
* Find the header ST1 on the Hexabus-LV board, we'll be using the pins 7, 9, 10.
  * pin 7 is PD6, this is where the DQ pin (2) of the DS18S20 goes
  * pin 9 is GND, connect this to pin 3  of the DS18S20
  * pin 10 is VCC, connect this to pin 1 of the DS18S20
* Check out the branch "dk-temp" and flash the firmware. Have a look at [[Hexabusprogramming]], to see how to do that.

## How it works
When booting, the plug scans the bus for temperature sensors. If a sensor is found, a process is started to read out the measurement every 10 seconds. At this point, the measurement is printed only on the [serial interface](Hexabusplugserialinterface). In future, the measurements will be available on the network interface as well. If no sensor is found, it behaves like a normal plug.  

![closed hexabus plug with temperature sensor](images/hexabus-socket-temperaturesensor.jpg)![open hexabus plug with temperature sensor](images/hexabus-socket-temperaturesensor-inside.jpg)