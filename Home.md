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

* [[Bootloader Documentation]] -- Hexabus Device Bootloader: It starts Contiki and can be used to upgrade the firmware.
* [[Changing the device MAC address]] -- Has to be done on development boards before using them!
* [[Debugging]] -- Notes about the memdbg Contiki app, and GDB+JTAG.
* [[HexaBus Plug]] -- Description and pictures of the Hexabus Plug.
* [[Hexabusplugjtagprogramming]] -- Flashing the firmware using a JTAG adapter.
* [[Hexabusplugserialinterface]] -- Connecting a serial interface for debugging purposes.
* [[Hexabusprogramming]] -- How to flash a socket over the air using the bootloader.
* [[Hexabususbstick]] -- Description and pictures of the Hexabus USB Stick.
* [[Make Your Own Hexabus Device]] -- How to add functionality to the firmware (custom endpoints etc.).
* [[Supply Modification the Low Voltage board]] -- Modifying the power supply to 3.3V so that more hardware components (DS18S20, ...) can be attached directly.

_PC Software_ -- programming and communicating with a Hexabus network from your PC

* [[Compiling and installing Hexaswitch]] -- The program used to directly control Hexabus devices and to see network broadcasts.
* [[ITWM Playground]] -- Short description of how to use the Hexabus compiler and Assembler.
* [[Using libhexabus]] -- What you need to make your own Hexabus compatible PC programs.

_Networking_ -- Interfacing the Hexabus with other devices

* [[3rdpartysoftware]] -- Collection of links to Hexabus software made by other people.
* [[iomega iconnect]] -- Notes on installing Hexabus software on an iomega iconnect.
* [[RaspberryPi]] -- Notes on installing Hexabus software on the Raspberry Pi.
* [[Routing Hexabus Packets]] -- Setup necessary for multicast routing (connecting Hexabus to other IP networks)
* [[Tcpdumpsniffing]] -- Watching what's going on in your Hexabus using tcpdump.
* [[Wiresharksniffing]] -- Watching what'g goint on in your Hexabus using Wireshark.

_Applications_ -- useful(?) things built using Hexabus hardware

* [[Energy-Meter----Persistent-Storage]] -- Store energy meter readings through a power outage.
* [[Hexabus autooff]] -- Hexabus device used to cut stand-by power consumption.
* [[Hexabus temperature sensor]] -- Measure temperature using Hexabus and a DS18S20 temperature sensor.
* [[Optocouplers on the hexabusplug]] -- Galvanically separating Hexabus boards and the devices they control.
* [[Proposed Hexabus Devices]] -- List of things that could be done with Hexabus.
* [[Reading switch like devices using hexapush]] -- Input for your Hexabus network.
* [[Using a S0 Meter]] -- Connecting a Hexabus board to an S0 energy meter.
* [[Using analogread]] -- Measure analog things (voltages) using Hexabus.
* [[Using the BMP085 Pressure Sensor]] -- Build a Hexabus barometer.
* [[Using the HYT321 humidity sensor]] -- Build a Hexabus hygrometer.
* [[Using the IR Receiver]] -- Control Hexbaus devices using a TV remote control.
* [[Using the Presence Detector]] -- Connect one or more PIR sensors to your Hexabus.
* [[Switching things using hexonoff]] -- Control more than one device from one Hexabus board.

_Protocol_ -- protcol definition and design

* [[Currently used EIDs]] -- Official list of EIDs and their purposes.
* [[New Hexabus Packet Format]] -- Description of the network packet format.
* [[New Hexabus Protocol]] -- Description of the network protocol.
* [[The Date and Time Service]] -- Control Hexabus devices based on what time it is.
* [[State Machines]] -- They run the home automation programs!

_Tracking_ -- keeping track of things

* [[Hexabus hardware distributed to testers]] -- List of Hexabus devices and who has them.
* [[MAC Addresses]] -- MAC addresses of Hexabus development boards.

_Archive_ -- old news...

* [[Hexabus Concepts]] -- Brain dump from the network protocol development.
* [[Fieldtest]] -- Field test done at Chaos Communication Camp 2011.
* [[Routing tests]] -- Documentation from the routing software development.

_Loose Ends_ -- orphaned documents that need to be updated and merged into something more useful

* [[Hexabushostsoftware]] -- Controlling a Plug from your Computer
* [[Getting Started]]
* [[Example state machines]]
* [[Hexabus quickstart guide]]
* [[Wireshark]]
* [[Hexabus virtual machine]]

### Helpful pages
<!-- TODO merge links into "Hacking" section -->
Do not fear, brave hacker, thou shalt find help here:

  * Description of the first and second prototype (over at the mySmartGrid wiki):
    * http://developer.mysmartgrid.de/doku.php?id=project_octobus
    * http://developer.mysmartgrid.de/doku.php?id=hexabusdemosetup
  * Home of the [[Contiki Operating System | http://www.sics.se/contiki/]]
  * Helpful hints about hacking Contiki applications: http://senstools.gforge.inria.fr/doku.php?id=contiki:examples
  * [[Beej's Guide to Network Programming | http://beej.us/guide/bgnet/]]
