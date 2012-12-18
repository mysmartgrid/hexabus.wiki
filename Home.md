### HexaBus - the Kraken of Home Automation!

***
**If you just got your Hexabus hardware, please see the [[Hexabus QuickStart Guide]] on how to set it up.**
***

_Interested in buying hardware? [Register to be notified](http://signup.hexabus.net) as soon as we have devices available for sale._

Our open-source wireless home automation system is now (almost) available. The facts:

  * Each device has a unique IPv6 address.
  * Devices communicate using 6LoWPAN on 868 MHz.
  * There is a direct mapping of devices to (globally unique) IPv6 adresses.
  * Each device runs Contiki, a nice little operating system with support for networking and processes. TCP, UDP, and ICMP are directly available.
  * We use AES128 (implemented in hardware) to encrypt the network traffic.
  * A system for comfortably creating and editing home automation programs is available.
  * Both hardware and software are open source.
  * Provides excellent interfaces for hacking (both hardware and software).

<!-- TODO : See the [[Hexabus QuickStart Guide]] on how to set up your own Hexabus. If you want to use Hexabus with an OpenWRT router, the [[Getting Started]] page has a tutorial that helps you to get a working setup. : TODO -->

If you want to dive deeper into the inner workings of the Hexabus, [this PDF](https://github.com/mysmartgrid/hexabus/wiki/resources/project_hexabus.pdf) is a good starting point.

### News

05.12.2012 - Test setup with Hexabus Compiler and shiny new network routing has been installed.

06.12.2011 - The hardware has been delivered.

08.09.2011 - Production of the hardware has begun.

17.08.2011 - There will be another fieldtest on Sat, Aug 20th. at the TU Kaiserslautern, building 48. The same rules as for the [[Fieldtest]] at the Camp are valid.

08.08.2011 - At the [[Chaos Communication Camp 2011|http://events.ccc.de/camp/2011/]], there will be a fieldtest with beta devices. Read more on the [[Fieldtest]] page.

### Contact the developers

We have two mailing lists:

  * [HexaBus Anounce](http://listserv.mysmartgrid.de/mailman/listinfo/hexabus-anounce): Very low traffic
  * [HexaBus Development](http://listserv.mysmartgrid.de/mailman/listinfo/hexabus-dev): The main communication channel for developers.

Some of us also hang out in IRC - join #hexabus on hackint.

### Documentation

_Low Level_ -- documents you need for development and hardware hacking

* [[Bootloader Documentation]]
* [[Changing the device MAC address]]
* [[Debugging]]
* [[HexaBus Plug]]
* [[Hexabusplugjtagprogramming]]
* [[Hexabusplugserialinterface]]
* [[How to flash socket over the air using the bootloader]]
* [[Hexabususbstick]]
* [[Make Your Own Hexabus Device]]
* [[Supply Modification the Low Voltage board]]

_PC Software_ -- programming and communicating with a Hexabus network from your PC

* [[Compiling and installing Hexaswitch]]
* [[ITWM Playground]]
* [[Using libhexabus]]

_Networking_ -- Interfacing the Hexabus with other devices

* [[3rdpartysoftware]]
* [[Controlling a plug from your computer]]
* [[iomega iconnect]]
* [[RaspberryPi]]
* [[Routing Hexabus Packets]]
* [[Using TCPDump]]
* [[Wireshark]]
* [[Wiresharksniffing]]

_Applications_ -- useful(?) things built using Hexabus hardware

* [[Energy Meter Persistent Storage]]
* [[Hexabus autooff]]
* [[Hexabus temperature sensor]]
* [[Optocouplers on the hexabusplug]]
* [[Proposed Hexabus Devices]]
* [[Reading switch like devices using hexapush]]
* [[Using a S 0 Meter]]
* [[Using analogread]]
* [[Using the BMP085 Pressure Sensor]]
* [[Using the HYT321 humidity sensor]]
* [[Using the IR Receiver]]
* [[Using the Presence Detector]]
* [[Switching things using hexonoff]]

_Protocol_ -- protcol definition and design

* [[Currently used EIDs]]
* [[New Hexabus Packet Format]]
* [[New Hexabus Protocol]]
* [[The Date and Time Service]]
* [[State Machines]]

_Tracking_ -- keeping track of things

* [[Hexabus hardware distributed to testers]]
* [[MAC Addresses]]

_Loose Ends_ -- orphaned documents that need to be updated and merged into something more useful

* [[Getting Started]]
* [[Example state machines]]
* [[Hexabus quickstart guide]]

_Archive_ -- old news...

* [[Hexabus Concepts]]
* [[Fieldtest]]
* [[Routing tests]]

### Helpful pages
<!-- TODO merge links into "Hacking" section -->
Do not fear, brave hacker, thou shalt find help here:

  * Description of the first and second prototype (over at the mySmartGrid wiki):
    * http://developer.mysmartgrid.de/doku.php?id=project_octobus
    * http://developer.mysmartgrid.de/doku.php?id=hexabusdemosetup
  * Home of the [[Contiki Operating System | http://www.sics.se/contiki/]]
  * Helpful hints about hacking Contiki applications: http://senstools.gforge.inria.fr/doku.php?id=contiki:examples
  * [[Beej's Guide to Network Programming | http://beej.us/guide/bgnet/]]
