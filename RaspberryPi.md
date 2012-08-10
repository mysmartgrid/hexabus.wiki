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
    $ cat <<__EOF__ > /etc/service/hexalog/run
    #!/bin/sh
    exec hexalog -s <STOREFILE> 2>&1 
    __EOF__
    $ chmod 1755 /etc/service/hexalog
    $ chmod +x /etc/service/hexalog/run

And for continuous logging:

    $ mkdir /etc/service/hexalog/log
    $ cat <<__EOF__ > /etc/service/hexalog/run
    #!/bin/sh
    exec multilog t /var/log/hexalog
    __EOF__
    $ chmod +x /etc/service/hexalog/log/run
    $ mdir -p /var/log/hexalog

Then, you can start the hexalog service using 

    $ svc -u /etc/service/hexalog

For each process, the daemontools fork a supervisor, which takes care of restarting the service in case of failures. The process list looks like this:

    $ ps faxu
    22536  0.0  0.2   1720   532 ?        Ss   15:51   0:00 /bin/sh /usr/bin/svscanboot
    22538  0.0  0.1   1672   372 ?        S    15:51   0:00  \_ svscan /etc/service
    22688  0.0  0.1   1512   324 ?        S    16:25   0:00      \_ supervise hexalog
    23410  0.2  0.8   4920  2240 ?        S    16:35   0:00      |   \_ hexalog -s /scratch/itwm.db
    22689  0.0  0.1   1512   324 ?        S    16:25   0:00      \_ supervise log
    23408  0.0  0.1   1524   312 ?        S    16:35   0:00          \_ multilog t /var/log/hexalog