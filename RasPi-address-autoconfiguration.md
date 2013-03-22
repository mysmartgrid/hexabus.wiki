[https://github.com/mysmartgrid/hexabus/issues/144](Issue 144) describes the problem of multiple conflicting listening daemons on a single machine, namely a RasPi. This page describes a possible solution to this problem and is at this point merely a proposition.

== Basic solution ==

Multiple daemons on the same machine cannot bind to the same IPv6 address. Implementing some sort of IPC in libhexabus would introduce unnecessary complexity and additional points of failure into the library, each daemon on the machine should bind to their own, dedicated address. We can distinguish two classes of daemons:

 * Daemons that listen on the network, but do not need to send any packets from a specific source address. These can bind to an arbitrary available address on the network. Since these addresses can change at any time, we will call them `dynamic`. Services on this class are `hexaswitch listen`, `hexalog`.
 * Daemons that trigger state machine events in the network. Since the state machine discriminates by sender, these daemons must bind to a dedicated, fixed address. These addresses will be called `static`. Services in this class are `hexaswitch send`, `hexanode` and anything else that wants to interact with the distributed state machine.

Any daemon SHOULD, at startup, aquire an address that matches the daemons requirements. As far as possible, these addresses SHOULD be configured at boot time to avoid clashes with other machines on the network.

The setup MUST NOT make any assumptions about IPv6 networks, including existence and prefixes/routes used in the network. As such, the RasPi MUST be able to create an IPv6 network for Hexabus purposes, if no other network exists. When configuring addresses, it is therefor necessary to check for IPv6 networks and use those, if possible. To do this, and to aquire exact prefix information if a network is already present, `rdisc6` can be used.

Care must be taken to not override an existing IPv6 deployment in the user network. Particularly, IPv6 prefixes already in use MUST NOT be used by the RasPi setup, and the RasPi MUST NOT use prefixes that are already announced as routes from the network.

Once a suitable prefix has been selected, the setup MUST use this prefix and the registered static addresses until the user changes the prefix. The RasPi MUST use two different, but related prefixes: one on the ethernet interface, and another on the Hexabus interfaces. For example, the prefixes used on ethernet and hexabus could be 64 bits long, differing only in the least significant bit.