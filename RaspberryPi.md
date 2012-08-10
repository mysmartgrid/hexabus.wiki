The Raspberry Pi is a nice platform for running the host part of HexaBus on an energy-efficient system. Assuming that you have a working installation of [[Raspbian|http://www.raspberrypi.org/downloads]], perform these steps to compile the host software (Hint: The speed of your SD Card matters. Get at least a class 6 card.):

    $ sudo apt-get install libboost1.48-all-dev git build-essential libsqlite3-dev cmake

## Install libklio

libklio is necessary for logging values. At the moment, you cannot compile the HexaBus host software without libklio.

    $ git clone https://github.com/mysmartgrid/libklio.git
    $ cd libklio
    $ make release # This will build a deb package, suitable for installing with dpkg
    $ dpkg -i build/libklio-<VERSION>.deb


## Install hexaswitch

The hexaswitch installation is similar to the libklio one:

    $ git clone https://github.com/mysmartgrid/hexabus
    $ cd hexabus/hostsoftware/hexaswitch
    $ make release
    $ dpkg -i build/hexaswitch-<VERSION>.deb

## Use the Raspberry Pi as a data logger

It is straighforward to use the RPi as a data logger. The hexaswitch package provides the hexalog tool, which can be used as an event logger.

### TODO: Basic usage

### Using the Daemontools to run hexalog automatically

You can follow the instructions of [Robin](http://blog.rtwilson.com/how-to-set-up-a-simple-service-to-run-in-the-background-on-a-linux-machine-using-daemontools/) to get the daemontools up and running. In short:

    $ apt-get install daemontools daemontools-run

Then, edit /etc/service to add the services you want unter daemontool's supervision. I added a directory hexalog:

    $ mkdir /etc/service/hexalog
    $ cat <<__EOF__ > ~/etc/run-my-daemon/run
    #!/bin/sh
    exec hexalog -s <STOREFILE> 2>&1 
    __EOF__
    $ chmod 1755 /etc/service/hexalog
    $ chmod +x /etc/service/hexalog/run

And for continuous logging:

    $ mkdir /etc/service/hexalog/log