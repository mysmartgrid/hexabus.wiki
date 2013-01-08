**This document refers to the _development_ branch of the repo. There is currently a re-write of the libhexabus underway which will give it a much nicer interface (asynchronous network actions, filtering, ...). This documentation will be updated as soon as the new version is ready. In the mean time, you can check out the new version in the _bs-libhexabusfixes_ branch.**

_libhexabus_ provides an abstraction layer that can help you if you want to develop your own software that communicates with _Hexabus_ devices. It can build packets to be sent over a UDP link and it can get the data out of received packets.

If you are uncertain about how to use _libhexabus_, just look into the code for _hexaswitch_, this should explain most of the basics you need to get started.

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

## Network Access

Libhexabus provides a class named `NetworkAccess` which can be used to send and receive UDP packets.

### Sending a Packet

The constructor of NetworkAccess opens a socket, therefore if you have a NetworkAccess object, you're ready. Just call the `sendPacket()` method. It takes the following parameters:

* string addr - the v6 address you want to send something to. If you want to broadcast, just use `"ff02::1"` here.
* uint16_t port - the port number. The hexabus standard port number is 61616 (defined in hexabus_packet.h).
* const char* data - The actual data you want to send out. Usually a pointer to a hexabus packet.
* unsigned int length - The number of bytes you want to send. Usually sizeof(the_packet).

Example:

    hxb_packet_query packet = packetm->query(eid);
    network.sendPacket(argv[1], HXB_PORT, (char*)&packet, sizeof(packet));

### Receiving Packets

There are two modes of receiving packets: One is to listen on the port where a packet was sent out, because if a packet triggers a reply, the reply will be sent to the originating port. The other mode is to listen on the Hexabus standard port 61616. Query, Write and Broadcast Info packets will be sent to this port.

NetworkAccess has a method named `receivePacket(bool related)`. The `related` parameter tells it whether to wait on the port which was last used for sending, or just listen on 61616.

The method will block until a packet is received. Then it will return. After it returns, you can use `string getSourceIP()` to get the IP address from which a packet was received, and `char* getData()` to get a pointer to the actual data (128 bytes). The data itself will be overwritten the next time you call `receivePacket()`, so copy it if you need it later. (This behaviour may change in the future) - Of course you can just immediately hand the data to the constructor of PacketHandling, and keep and object of that class.
