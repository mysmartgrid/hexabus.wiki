[Issue 144](https://github.com/mysmartgrid/hexabus/issues/144) describes the problem of multiple conflicting listening daemons on a single machine, namely a RasPi. This page describes a possible solution to this problem and is at this point merely a proposition.



## Basic solution

Multiple daemons on the same machine cannot bind to the same IPv6 address. Implementing some sort of IPC in libhexabus would introduce unnecessary complexity and additional points of failure into the library, each daemon on the machine should bind to their own, dedicated address. We can distinguish two classes of daemons:

 * Daemons that listen on the network, but do not need to send any packets from a specific source address. These can bind to an arbitrary available address on the network. Since these addresses can change at any time, we will call them `dynamic`. Services on this class are `hexaswitch listen`, `hexalog`.
 * Daemons that trigger state machine events in the network. Since the state machine discriminates by sender, these daemons must bind to a dedicated, fixed address. These addresses will be called `static`. Services in this class are `hexaswitch send`, `hexanode` and anything else that wants to interact with the distributed state machine.

Any daemon SHOULD, at startup, aquire an address that matches the daemons requirements. As far as possible, these addresses SHOULD be configured at boot time to avoid clashes with other machines on the network.

The setup MUST NOT make any assumptions about IPv6 networks, including existence and prefixes/routes used in the network. As such, the RasPi MUST be able to create an IPv6 network for Hexabus purposes, if no other network exists. When configuring addresses, it is therefor necessary to check for IPv6 networks and use those, if possible.

Care must be taken to not override an existing IPv6 deployment in the user network. Particularly, IPv6 prefixes already in use MUST NOT be used by the RasPi setup, and the RasPi MUST NOT use prefixes that are already announced as routes from the network.

Once a suitable prefix has been selected, the setup MUST use this prefix and the registered static addresses until the user changes the prefix. The RasPi MUST use two different, but related prefixes: one on the ethernet interface, and another on the Hexabus interfaces. For example, the prefixes used on ethernet and hexabus could be 64 bits long, differing only in the least significant bit.


### Detecting IPv6 networks

It is reasonable to assume that IPv6 deployments in end user's rely on IPv6 stateless address autoconfiguration. As such, `rdisc6` can be used to detect routers present in the network and to enumerate the prefixes and routes they announce. Prefixes and routes listed by `rdisc6` may not be used. Users SHOULD be able to specify additional prefixes that may not be used, e.g. because a prefix has been configured without stateless autoconfiguration. Such cases are expected to be rare in typical end user scenarios.

Of the prefixes not excluded by prior search or configuration, the setup MUST choose a prefix of length 64 or less for the hexabus network and, if no IPv6 network was detected, MUST choose a different prefix of length 64 or less for the ethernet interface. The setup SHOULD choose a random prefix of length 63 in the block `fd00::/8`, using the least significant bit of the two `/64` prefixes contained within to discern hexabus and ethernet networks. The setup MUST announce a route to the hexabus network with prefix length equal to the prefix length of the network. If and only if no IPv6 network exists, the setup MUST also announce the ethernet prefix for stateless autoconfiguration. The setup MUST NOT announce routes to prefixes other than the two prefixes chosen.


### Static and dynamic addresses

The implementation MUST provide means to aquire and release dynamic addresses. Further, the implementation MUST provide means to aquire static addresses by name, such static addresses MUST NOT silently change between two aquisitions of the address. Static addresses SHOULD be configured as soon as possible (e.g. at boot); static and dynamic addresses MUST be configured and reachable before they are returned to the requestor. If a dynamic address fails duplicate address detection during configuration, it MUST be dropped and another address MUST be chosen until an address that does not fail dynamic address detection is found; the same hold for static addresses at initial configuration time. If a static address fails dynamic address during reaquisitions, an error MUST be raised.
