By default, hexabus packets are sent from a link-local address to a link-local multicast group, and are thus not routable. The branch `bs-routing` contains the necessary modifications to the hexabus socket firmware for routable multicasting of hexabus packets. Currently, all packets are sent to the site-local multicast group `ff05::1`. The source address of these packets will be set to whatever address the socket has received during autoconfiguration, preferrably a routable address.

## Testing multicast

To test routable hexabus multicast, you will need three things:
* an OpenWRT router with the hexabus USB stick, mrd6 and radvd
* a suitable radvd configuration file
* the mrd configuration file found here (or similar)

### radvd configuration

The sockets will require some sort of routable address for routable multicast to work, lacking that. Setting a suitable radvd configuration takes care of this easily. The OpenWRT router I use for testing uses this:

```
interface usb0
{
        AdvSendAdvert on;
	AdvCurHopLimit 128;
        prefix fc01::/64
        {
	        AdvOnLink on;
                AdvAutonomous on;
                AdvPreferredLifetime 4294967295; 
                AdvValidLifetime 4294967295; 
        };
};

interface br-lan
{
        AdvSendAdvert on;
        prefix fc02::/64
        {
                AdvOnLink on;
	        AdvAutonomous on;
	};
};
```

With this, every socket will use an address in `fc01::/64` as source for all value broadcast packets. Aside from `usb0`, every interface you want to receive multicast traffic on should be configured in radvd. Usually, the configuration file for radvd is located in `/etc/radvd.conf`.

### mrd configuration

Once every socket has some routable address, the router will be able to transport multicast packets between interfaces. This configuration file for mrd6 takes care of the actual routing table setup.

```
pim {
	disable bsr-candidate;
	disable rp-candidate;
}

groups {
	ff05::/64 {
		pim {
			enable rp_adv;
		}
	}
}
```

Usually, the configuration file for mrd6 is located in `/etc/mrd6.conf`. If you don't use it otherwise (you'll know if you do), just replace it.

### Limitations

Currently, host software for hexabus does not support the new style multicast at all. Also, different PANs cannot be linked together via the routing mechanism. This might an inherent limitation and not fixable.