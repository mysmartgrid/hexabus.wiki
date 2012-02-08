# How to flash socket over the air using the bootloader
1. Compile the `BootloaderFlasher` by going to the folder `/hexabus/firmware/bootloader/BootloaderFlasher` and typing `make`. 
1. Go to `/hexabus/firmware/Hexabus-Socket` and type `make`.
1. go to `hexabus/firmware/bootloader/BootloaderFlasher` 
1. Set the plug to be flashed in the bootloader mode (fast blinking red LED).
1. Invoke `./BootloaderFlasher -p /dev/ttyACM0 -f ../../Hexabus-Socket/Hexabus-Socket.hex`.

Note: The fist step can be omitted, after the BootloaderFlasher has been compiled once.