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

### Known issues

At the moment it is not possible to bridge unicast packets. This is most likely because the USB-Stick does not listen for all incoming packets or, in other words, it is not in promiscuous mode. However, if set to promiscuous mode manually, the stick will stop sending packages over wireless, so this is not an option.

A solution would be to set the stick in some kind of "master" mode in which all packets are received and sent at the same time. However, this is a bit complicated as the code seems to excludes this behaviour by design.

Another possible solution is to use two USB Sticks for bridging. However setting this up will be painful, as the pan IDs have to be synchronized and the bridge behaviour in this scenario is quite complicated.

