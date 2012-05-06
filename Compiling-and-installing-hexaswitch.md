## Linux
TBD

## Mac OS X

	brew install pkg-config cmake boost sqlite3
	git clone https://github.com/mysmartgrid/libklio.git
	cd libklio
	cmake .
	make
	make install
	cd ..
	git clone https://github.com/mysmartgrid/hexabus.git
	cd hexabus/hostsoftware
	cmake .
	make
	make install