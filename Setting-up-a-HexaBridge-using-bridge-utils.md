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

