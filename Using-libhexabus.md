**This document currently refers to the _bl-libhexabus_ branch of the repo. Things are under construction there, so I advise you to wait until a working version of libhexabus is at least in the _development_ branch.**

# Using the libhexabus

_libhexabus_ provides an abstraction layer that can help you if you want to develop your own software that communicates with _Hexabus_ devices. It can build packets to be sent over a UDP link and it can get the data out of received packets.

## The Packet Making Machine

The class Packet handles the construction of Hexabus packets. First you may want an object of this class with a pointer to it. We recommend using the shared pointer we provide, and getting a pointer to the object via `hexabus::Packet::Ptr packetm(new hexabus::Packet());` - now packetm points to a Packet object you can use to make packets.

### Building Packets

For sending out a query packet, you just call the `query()` method with the appropriate endpoint ID. This returns a `hxb_packet_query`. This packet can then be sent via UDP to the receiving node.

Example:
`hxb_packet_query query_packet = packetm->query(1);`

If you want to construct a write packet, you have to know which datatype to use. For now, Packet can construct uint8 and uint32 Packets. Use the methods `write8()` and `write32()`, which return a `hxb_packet_int8` or `hxb_packet_int32` respectively. The methods need the following parameters:

* Endpoint ID (uint8)
* datatype (uint8 -- use the definitions from `hexabus_packet.h` (`HXB_DTYPE_...`) if possible)
* value (uint8 or uint32)
* broadcast (bool - set to false for a write packet)

Send the packet out via UDP...

Example:
`packet8 = packetm->write8(eid, dtype, val8, false);`

Info packets: TBA... (probably it works, but it wasn't intentionally implemented yet)

### Decoding Received Packets

If you have received a packet, you can decode it using the PacketHandling class. When creating an object of this class, you hand it a `char*` to where your received data is. It then reads the data, checks if it looks like a Hexabus packet, checks the CRC and reads out the data. The contents of the packet can then be read via a set of getter methods:

* `getOkay()` - bool: Returns whether the packet starts with the Hexabus "magic number" HX0B.
* `getCRCOkay()` - bool: Returns whether the calculated CRC of the packet equals the CRC field.
* `getPacketType()` - uint8, values defined in `hexabus_packet.h` as `HXB_PTYPE_...`: Returns the packet type.
* `getErrorCode()` - uint8, values defined in `hexabus_packet.h` as `HXB_ERR_...`: Returns the error code for an error packet, 0 otherwise.
* `getDatatype()` - uint8, values defined in `hexabus_packet.h` as `HXB_DTYPE_...`: Returns the datatype for info and write packets, 0 otherwise.
* `getEID()` - uint8: Returns the endpoint ID. For packets which are not related to an endpoint (Errors), it returns 0. Since this is also a valid endpoint ID, you have to use getPacketType() first.
* `getValue()` - `struct hxb_value` as defined in `hexabus_packet.h`: Returns the value field of the hexabus packet, wrapped in a hxb_value struct. The appropriate field of the struct is set to the value, and the datatype field gives you an idea which one this is.
