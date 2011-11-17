Since writing the eeprom using `avrdude -p atmega1284p -P usb -c jtagmkII -U eeprom:w:Bootloader.eep` doesn't seem to work anymore, you can change the MAC address using the following commands:


`avrdude -p atmega1284p -P usb -c jtagmkII -t -F ` to enter terminal mode

`dump eeprom 1 8` to view the current MAC address

`write eeprom 1 <Byte1> ... <Byte8>` to set a new MAC address

or

`write eeprom 7 <Byte7> <Byte8>` if you only want to change the last two bytes


_**Note:**_ The byte values have to be in decimal format!

If it does not work, you may have to set the OCDEN fuse:

`avrdude -c jtag2 -P usb -p atmega1284p -U hfuse:w:0x10:m -F`

**Sometimes it does not work when there is no software on the device (??)**