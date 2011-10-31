This document can help you build your own Hexabus compatible device using one of the Hexabus prototype boards.

_Keep in mind that the Hexabus software and the Hexabus protocol are work in progress. Things may change, even to the point where different versions become completely incompatible with each other. If you're working on a Hexabus device, please try to stay updated on what happens in the development branch of the repository. And of course, if you find problems or bugs or if you need a new feature, let us know!_

**This document refers to the _development_ branch of the repository.**

## Getting Started

You need:

* A Hexabus prototype board or a Hexabus Socket
* A Hexabus USB-Stick (for over-the-air flashing) or a JTAGICE or somehow compatible device (for flashing via JTAG)
* A copy of the source tree from the development branch
* All the related software (avr-gcc, cmake, avrdude, ...)

_Note to Arch Linux users: The avr-gcc version 4.5 that comes with Arch Linux does not compile Contiki. You need avr-gcc version 4.3. Ubuntu and Debian have this version, and the quickest way to get it working might be to install a Debian based virtual machine, share the folder and run make there._

Make yourself at least somehow familiar with how Contiki works, and how the Hexabus specific things work. Get to know the hardware, and which features you need for your specific application.

TODO: Put some pointers to more information here, and maybe some specific things people need to know.

Compile the firmware: Go to firmware/Hexabus-Socket and run make there.
Flash it onto the board (as described in [[Hexabusprogramming]] or [[Hexabusplugjtagprogramming]]).

You might want to change your Hexabus device's IP address at this point. All the prototype boards default to fe80::50:c4ff:fe04:000a, which becomes a problem if you have multiple ones and forget to change the address. The IP address is generated from the MAC address so it is adjusted by [[changing the device MAC address]].

Compile hexaswitch, and try out the network functions the Hexabus Socket software offers (get the device descriptor, switch the relay, get the power meter reading, wait for a value broadcast, ...). You might want to hook up an FTDI to your board (see [[Hexabusplugserialinterface]]) to get an idea of what's going on. This also helps a lot during development, PRINTF is your friend.

## Adding Functionality

The functionality you want to add is most probably best implemented as one or multiple Contiki threads.
Whether you use a process or just add some functions is up to you.

The connection to the Hexabus world is made through `endpoint_access`. Here's what you have to do to add a new endpoint:

* Add a `case` for your endpoint ID in `endpoint_get_datatype` returning the datatype of your endpoint.
* Add a `case` for your endpoint ID in `endpoint_write`. This is executed when someone sends a WRITE packet for your endpoint, or when the state machine executes a switching rule changing your endpoint's value. Feel free to use events, function calls, or whatever you like. If your operation is too complicated, put it in a function somewhere else and call it from `endpoint_write`, so that the list of endpoint IDs doesn't get too cluttered. You can also use an error code if the write fails. The state machine (which is yet to be implemented) will recognize this. Also, make sure to check the `datatype` before actually executing the WRITE.
* Add a case for your endpoint ID in `endpoint_read`. The code that's already there should pretty much explain how it's done.

If your endpoint is some kind of sensor then its reading might be of interest to other Hexabus devices on the network, you can broadcast its value if you want to.
This is done via the `value_broadcast` process. At the moment, the code there is not too friendly towards new endpoints, but I will change this in future releases. For now, you can just change the `send_packet` function (adjust the datatype (make sure to use the correct struct!), the EID and how the value is read), or copy it and make it broadcast your endpoint's value.