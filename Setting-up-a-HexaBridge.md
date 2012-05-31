## Using Bridge-Utils (Recommended)

Combining two (or more) broadcast domains can be established fairly simple by using [bridge-utils](http://www.linuxfoundation.org/collaborate/workgroups/networking/bridge).
_Note: Bridging with a wireless network is not always possible, as drivers restrict the cards. However, if you are using an openwrt router, this should be no problem._

First, you need to create a bridge:

    brctl addbr "bridgename"

Then bring up the interfaces you want to use in your bridge via:

    ifconfig <interface> up

And delete all current IP (v4/v6) addresses:

    ifconfig <interface> del <IPv6 address>/<prefix length>

Now add the interfaces to the bridge:

    brctl addif <bridgename> <interface>

and your bridge should work just fine.

## Using HexaBridge
After compiling, hexabridge can be started with

    ./hexabridge <IPv6 of interface1>%<interface> ... 

For example, for bridging between usb0 and wlan0:

    ./hexabridge fe80::1319:8a2e:0370:7344%wlan0 fe80::1673:1856:de59:d%usb0.

