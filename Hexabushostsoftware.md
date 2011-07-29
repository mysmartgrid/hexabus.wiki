# Controlling a plug from your computer

All devices run a full TCP/UDP stack. While the webserver provides a button for switching the plug, this method is not fast and requires you to interact using the http protocol. A much faster and compact way is to use single UDP packets. We provide a small utility called ``6switch`` which demonstrates how to do this.

Assuming that you have a local clone of the hexabus repository, this is how you can compile the commandline tools:

    $ cd hostsoftware/6switch
    $ make
    gcc -c -Wall -I. -std=c99 -pedantic -fPIC -O3 -D_POSIX_C_SOURCE=200112L -MD 6switchd.c -o 6switchd.o
    gcc -lc 6switchd.o -o 6switchd
    gcc -c -Wall -I. -std=c99 -pedantic -fPIC -O3 -D_POSIX_C_SOURCE=200112L -MD 6switch.c -o 6switch.o
    gcc -lc 6switch.o -o 6switch

The code is rather simple and relies only on a POSIX-compliant environment. It has been successfully compiled on Linux and MacOS.

This gives you two programs:
* The ``6switch`` commandline utility allows you to send commands to a plug. It creates one UDP packet per call and transmits it. There is no error handling: if the packet is lost, no further action is taken.
* The ``6switchd`` utility listens for responses that the plug might send in reponse to a command.

*Please note that these utilities are just indented for demonstrating the capabilities of HexaBus. The definition of a communication behavior is under development.*

## Example usage

If you start ``6switch`` without any parameters, you get a small usage info:

    $ ./6switch 
    6switch client startup
    USAGE: 6switch hostname {on|off|status|value|set_default|reset|update_server|ack}

As you can see, the ``6switch`` command expects the DNS name (or IP) of the plug before the command to be executed. If your plug is named ``socket.local``, you can switch it on like this:

    $ ./6switch socket.local on
    6switch client startup
    sending ON command
    sent msg size 10
    6switch: send 10 bytes to socket.local.61616

