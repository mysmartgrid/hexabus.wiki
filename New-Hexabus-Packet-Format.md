# New Hexabus Packet Format

_This Document may be out of sync with the code, since I'm experimenting with some changes in the format. For the changes that will happen to the protocol in the next days, see [[Hexabus Concepts]]._

    Byte                 | 0-3    | 4           | 5     | 6++ (variable length) | n-1, n-2
    Field Name / Content | "HX0B" | Packet Type | Flags | Payload               | CRC

Hexabus Packets are wrapped in UDP Packets. The UDP Data of a Hexabus Packet starts with the Bytes `0x48 0x58 0x30 0x42` (`HX0B`) to identify it as a Hexabus Packet. Then follow one Byte of Packet Type, one Byte of Flags, a variable number of Bytes for the actual Data, and two Bytes for the checksum.

The String "HX0B" is defined in `shared/hexabus_packet.h` as `HXB_HEADER`.

## Hexabus Devices
A Hexabus Device has several functions, which consist of a pair (VID; Value). The Value ID (VID) identifies the function on the device. The value itself can be read and written via Hexabus. Devices can also broadcast values on their own, so that other devices react to them.

On a Hexabus-Socket, the following Values are defined:

    VID | Data Type | Description               | R/W
    0   | UINT32    | Device Descriptor         | Read only
    1   | BOOL      | Main switch               | Read and Write
    2   | UINT8     | Power consumption in Watt | Read only

At the moment, a Hexabus-Socket broadcasts its VID 1 every 60 to 90 seconds.

## Hexabus Packet types
### `0x00`: Error
This Packet indicates something went wrong.

    Byte       | 0-3    | 4           | 5       | 6            | n-1, n-2
    Field Name | Header | Packet Type | Flags   | Error Code   | CRC
    Content    | "HX0B" | 0x00        |         |              |

In `hexabus_packet.h`, there is a struct named `hxb_packet_error` that can be used for this, as well as the definition of `HXB_PTYPE_ERROR` contains the `0x00` for the packet type.

There are also several error codes. At the moment, these are:

* `0x01` (`HXB_ERR_UNKNOWNVID`) - A Value Request or Set Value-Packet was received, but the VID matches none of the VIDs of the device
* `0x02` (`HXB_ERR_SETREADONLY`) - A Set Value-Packet was received, but the VID corresponds to a read-only value
* `0x03` (`HXB_ERR_CRCFAILED`) - The CRC check of a packet failed.
* `0x04` (`HXB_ERR_DATATYPE`) - A Set Value packet was received, but the data type does not match the VID.

### `0x01`: Broadcast
The Hexabus protocol relies on devices periodically broadcasting sensor values. The BROADCAST packet type is the means for this. It is sent to the link-local multicast adress.

    Byte       | 0-3    | 4           | 5     | 6   | 7         | 8++ (size depending on data type of the value) | n-1, n-2
    Field Name | Header | Packet Type | Flags | VID | Data Type | Value                                          | CRC
    Content    | "HX0B" | 0x01        |       |     |           |                                                |

The struct `hxb_packet_int` in connection with `HXB_PTYPE_BROADCAST` can be used to construct Value Broadcast packets. More datatypes, for instance `hxb_packet_float` will be implemented as needed.

For the values of the "data type" field, see below.

If the value is boolean, the defines `HXB_TRUE` and `HXB_FALSE` can be used to map boolean values to integers. For now, they are defined as `1` and `0`. There is a struct named `hxb_packet_bool`, but this may be dropped in the future since for now, it's identical to `hxb_packet_int`.

### `0x02`: Set Value
Directly set a value on the device.

    Byte     | 0-3    | 4                  | 5     | 6   | 7         | 7++ (size depending on data type of the value) | n-1, n-2
    Content  | "HX0B" | Packet Type = 0x02 | Flags | VID | Data Type | Value                                          | CRC

This packet can also be constructed using the `hxb_packet_int`-struct, and the define `HXB_PTYPE_SETVALUE` contains `0x02` which can be used for the packet type-field.

If a Setvalue-packet is recieved for a VID which can not be set on this device (e.g. power consumption on a Hexabus-Socket), the device will reply with an error packet with `HXB_ERR_SETREADONLY` in the error code field.

If a Setvalue-packet is recieved for a VID which is not used on a device, the device will reply with an error packet with `HXB_ERR_UNKNOWNVID` in the error code field.

Whe receiving a Setvalue-packet that specifies a data type which does not match the VID (for examply, trying to set a boolean value with a `UINT8` packet), the device replies with `HXB_ERR_DATATYPE`.

### `0x03`: Reqvalue (request value)
Requests a sensor value or state (on/off) of a device.

    Byte     | 0-3    | 4                  | 5     | 6   | 7,8
    Content  | "HX0B" | Packet Type = 0x03 | Flags | VID | CRC

This packet can be constructed using the `hxb_packet_req` struct. The packet type value is defined as `HXB_PTYPE_REQVALUE`.

The device will reply with a Packet of the type `HXB_PTYPE_REPLY` with the appropriate value if the VID is present, or with an error packet with `HXB_ERR_UNKNOWNVID` if it is not.

### `0x04`: Reply
This packet contains the reply to a Reqvalue-packet. It is constructed in essentially the same way as a Broadcast-Packet, the only differences are that it contains `0x04` (`HXB_PTYPE_REPLY`) in the packet type field, and it is sent to the host from which the request came.

## Flags
For now, the flags `0x01` (`HXB_FLAG_IMPORTANT`) and `0x02` (`HXB_FLAG_RETRANSMIT`) are planned. The idea is that packets that are somehow important can be flagged as such, they need to be acknowledged by the receiver (via a packet of type ACK), and if no acknowledgement is received within a certain span of time, the packet is retransmitted.

None of this is implemented yet.

## Data Types
For easier parsing of the packets, a data type field was included. It is one byte wide, and at the moment, the following data types are defined:

* `0x01` (`HXB_DTYPE_BOOL`) - Boolen. The value filed is 1 byte wide, but can only contain HXB_VAlUE_TRUE and HXB_VALUE_FALSE.
* `0x02` (`HXB_DTYPE_UINT8`) - 8 Bit unsigned integer (one byte).

In the future, more datatypes will be implemented as needed, e.g. 32 bit float, or a fixed length string.

## Calculating the Checksum
The checksum is calculated via the CRC16-Kermit method. There are several names and definitions floating around on the internet, some call it CRC16-CCITT, some CRC-CCITT-True, and sometimes the definitions of CRC16-CCITT contradict each other, so don't get confused.

The one used for Hexabus is: Generator Polynom 0x1021, Initial value 0x0000, Reflect Input true, Reflect Output true, XorOut 0x0000.

It can be found on http://regregex.bbcmicro.net/crc-catalogue.htm#crc.cat.kermit

Contiki brings a function named `crc16_data` that calculates this checksum. Be careful, the function has to be called with three parameters: A pointer to the struct you wish to checksum, the number of bytes you wish to checksum, and an initial value. If the third parameter is not present, the checksum is accumulated over several calls of `crc16_data`. So if you just want to calculate the checksum of one packet, **set the third parameter to 0**.

The typical call looks like this (if packet is a `struct hxb_packet_something):

   `packet.crc = crc16_data((char*)&packet, sizeof(packet)-2, 0);

or this (if packet is a pointer -- don't forget the `*` in the `sizeof()`-call):

  ` crc16_data((char*)packet, sizeof(*packet)-2, 0)`

If you use boost, you can calculate the checksum like this:

    uint16_t crc16(const char* input, unsigned int length)
    {
      boost::crc_optimal<16, 0x1021, 0x0000, 0, true, true> crc;
      crc.process_bytes(input, length);
      return crc.checksum();
    }
