If you have a device without an "official" MAC address, you might want to change the preprogrammed MAC address. It is stored in the EEPROM and can be changed like this:

## The single-byte write eeprom solution (recommended)

If you see the message

`warning: OCDEN fuse not programmed, single-byte EEPROM updates not possible`

you have to set the OCDEN fuse in order to enable the EEPROM single-byte updates:

`avrdude -c jtag2 -P usb -p atmega1284p -U hfuse:w:0x10:m -F`

Then, you can use the terminal mode of avrdude to update the values:

`avrdude -p atmega1284p -P usb -c jtagmkII -t -F ` to enter terminal mode

`dump eeprom 1 8` to view the current MAC address

`write eeprom 1 <Byte1> ... <Byte8>` to set a new MAC address

or

`write eeprom 7 <Byte7> <Byte8>` if you only want to change the last two bytes


_**Note:**_ The byte values have to be in decimal format! If you want to write the address using hexadecimal values, you need to prepend `0x`. Example:

`write eeprom 1 0x02 0xb5 0x5a 0xff 0xfe 0x0b 0x03 0x01`

for writing the MAC address `02:b5:5a:ff:fe:0b:03:01`

## The EEP image write way

Writing the eeprom using `avrdude -p atmega1284p -P usb -c jtagmkII -U eeprom:w:Bootloader.eep` doesn't seem to work anymore.
