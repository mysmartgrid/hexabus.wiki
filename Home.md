### HexaBus - the Kraken of Home Automation!

***
**If you just got your Hexabus hardware, please see the [[Hexabus QuickStart Guide]] on how to set it up.**
***

_Interested in buying hardware? [Register to be notified](http://signup.hexabus.net) as soon as we have devices available for sale._

Our standards-based, open-source home automation system is now (almost) available. The facts:

  * Each device has an unique IPv6 address.
  * Devices communicate using 6LoWPAN on 868 MHz.
  * There is a direct mapping of devices to (globally unique) IPv6 adresses.
  * Each device runs Contiki, a nice little operating system with support for networking and processes. TCP, UDP, and ICMP are directly available.
  * Each device also runs a webserver that provides a little configuration interface (just like your network router)
  * All devices feature a wireless bootloader, so flashing the devices over-the-air is possible (and safe, no way to brick your device!)
  * Hardware is based on an ATMega1284 - use avrgcc or WinAVR for development.
  * We use AES128 (implemented in hardware) to encrypt the network traffic.
  * Both hardware and software are open source.
  * Provides excellent interfaces for hacking (both hardware and software).

See the [[Hexabus QuickStart Guide]] on how to set up your own Hexabus. If you want to use Hexabus with an OpenWRT router, the [[Getting Started]] page has a tutorial that helps you to get a working setup.

If you want to dive deeper into the inner workings of the Hexabus, [this PDF](https://github.com/mysmartgrid/hexabus/wiki/resources/project_hexabus.pdf) is a good starting point.

### News
06.12.2011 - The hardware has been delivered.

08.09.2011 - Production of the hardware has begun.

17.08.2011 - There will be another fieldtest on Sat, Aug 20th. at the TU Kaiserslautern, building 48. The same rules as for the [[Fieldtest]] at the Camp are valid.

08.08.2011 - At the [[Chaos Communication Camp 2011|http://events.ccc.de/camp/2011/]], there will be a fieldtest with beta devices. Read more on the [[Fieldtest]] page.

### Contact the developers

We have two mailing lists:

  * [HexaBus Anounce](http://listserv.mysmartgrid.de/mailman/listinfo/hexabus-anounce): Very low traffic
  * [HexaBus Development](http://listserv.mysmartgrid.de/mailman/listinfo/hexabus-dev): The main communication channel for developers.

Some of us also hang out in IRC - join #hexabus on hackint.

### Development

All of the pages linked below refer to the current development branch:

Protocol

* [[Hexabus Concepts]]
* [[New Hexabus Protocol]]
* [[New Hexabus Packet Format]]

Programming

* [[Hexabusprogramming]]
* [[Hexabusplugjtagprogramming]]
* [[Hexabusplugserialinterface]]
* [Hexabus Hackers' Cheat Sheet](https://github.com/mysmartgrid/hexabus/wiki/resources/hhcs.pdf)

Applications

* [[Currently used EIDs]]
* [[Hexabus temperature sensor]]
* [[Reading switch like devices using hexapush]]
* [[Switching things using hexonoff]]
* [[Using a S0 meter]]
* [[Energy Meter -- Persistent Storage]]
* [[Using the Presence Detector]]
* [[Using Analogread]]
* [[Using libhexabus]]
* [[Using the IR Receiver]]
* [[The Date and Time Service]]

State machines

* [[State Machines]]
* [[Example state machines]]

Hexabus Mods

(descriptions of completed devices implemented using Hexabus hard- and/or software)

* [[Hexabus-AutoOff]]

Debugging

* [[Wireshark]]

See the [[Pages|https://github.com/mysmartgrid/hexabus/wiki/_pages]] page for additional information.

### Available Software

All components are open-source and available within this github repository. You can clone the repository using

    git clone https://github.com/mysmartgrid/hexabus.git

If you want to submit patches, please use the issue tracker.

There also a number of third-party software packages on the [[3rdPartySoftware]] page.

### Available Devices

At the moment an USB network interface and a switchable socket (optional with metering) are available. The USB interface connects the devices to your home network. The sockets can be used to control devices and meter the energy consumption. You can find more information on the following pages:

  * [[HexaBus Plug]] 
  * [[HexaBusUSBStick]]

### Helpful pages

Do not fear, brave hacker, thou shalt find help here:

  * Description of the first and second prototype (over at the mySmartGrid wiki):
    * http://developer.mysmartgrid.de/doku.php?id=project_octobus
    * http://developer.mysmartgrid.de/doku.php?id=hexabusdemosetup
  * Home of the [[Contiki Operating System | http://www.sics.se/contiki/]]
  * Helpful hints about hacking Contiki applications: http://senstools.gforge.inria.fr/doku.php?id=contiki:examples
  * [[Beej's Guide to Network Programming | http://beej.us/guide/bgnet/]]
