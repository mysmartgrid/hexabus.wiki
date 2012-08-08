The Raspberry Pi is a nice platform for running the host part of HexaBus on an energy-efficient system. Assuming that you have a working installation of [[Raspbian|http://www.raspberrypi.org/downloads]], perform these steps to compile the host software (Hint: The speed of your SD Card matters. Get at least a class 6 card.):

    $ sudo apt-get install libboost1.48-all-dev git build-essential libsqlite3-dev cmake

## Install libklio

libklio is necessary for logging values. At the moment, you cannot compile the HexaBus host software without libklio.

    $ git clone https://github.com/mysmartgrid/libklio.git
    $ make release # This will build a deb package, suitable for installing with dpkg
    $ dpkg -i build/libklio-<VERSION>.deb



