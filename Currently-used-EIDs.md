    | EID   | Data Type | Description                       | Read/Write |
    |====================================================================|
    | 0     | UINT32    | Hexabus device descriptor         | R          |
    | 1     | BOOL      | HexabusPlug relay                 | RW         |
    | 2     | UINT32    | HexabusPlug+ power meter          | R          |
    | 3     | FLOAT     | Temperature sensor                | R          |
    | 4     | BOOL      | internal Button (on board / plug) | R*         |
    | 5     | FLOAT     | Humidity sensor                   | R          |
    | 6     | FLOAT     | Barometric pressure sensor        | R          |
    | 23    | UINT8     | Window shutter                    | RW         |
    | 24    | UINT8     | Hexapush pressed buttons          | R          |
    | 25    | UINT8     | Hexapush clicked buttons          | R          |
    | 26    | BOOL      | Presence detector                 | RW         |
    | 27    | UINT8     | Hexonoff set                      | RW         |
    | 28    | UINT8     | Hexonoff toggle                   | RW         |
    | 29    | FLOAT     | Lightsensor                       | R          |
    | 30    | UINT32    | IR Receiver                       | R          |
    | 31    | UINT8     | Servo controller                  | RW         |
    | 40-47 | UINT8     | Hexapush sequence numbers         | R          |
    |====================================================================|

*) In current software version: Always returns FALSE when read, but can be set to broadcast TRUE when button is clicked (idea: the value is TRUE for a short amount of time while it is being broadcast, after the broadcast it's reset to false, because it was only a button click).