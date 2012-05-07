## Prerequisites

The hexatools depend on the sqlite3 and boost libraries. You have to install them. In the case of boost, you need at least boost version 1.46.1 because the boost filesystem library [(see boost documentation)](http://www.boost.org/doc/libs/1_46_1/libs/filesystem/v3/doc/index.htm). 

In addition, you need to have g++, make and cmake installed. Since Ubuntu 12.04, all relevant libraries are available in this distribution.

## Linux

        # Install prerequisites as described above, i.e.
        sudo apt-get install libboost-all-dev sqlite3-dev cmake
        git clone https://github.com/mysmartgrid/libklio.git
        cd libklio
        make
        make install

        cd ..
        git clone https://github.com/mysmartgrid/hexabus.git
        cd hexabus/hostsoftware
        make
        make install


## Mac OS X

	brew install pkg-config cmake boost sqlite3
	git clone https://github.com/mysmartgrid/libklio.git
	cd libklio
	make
	make install
	cd ..
	git clone https://github.com/mysmartgrid/hexabus.git
	cd hexabus/hostsoftware
	make
	make install