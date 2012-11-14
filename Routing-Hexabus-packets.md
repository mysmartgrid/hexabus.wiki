This document describes how to use your Hexabus network without the need to attach the Hexabus USB stick to every device that should be able to control your Hexabus network. 

By default, hexabus packets are sent from a link-local address to a link-local multicast group, and are thus not routable. The branch `bs-routing` contains the necessary modifications to the hexabus socket firmware for routable multicasting of hexabus packets. Currently, all packets are sent to the site-local multicast group `ff05::114`. The source address of these packets will be set to whatever address the socket has received during autoconfiguration, preferrably a routable address.


## Setup with OpenWRT

If your home router is running OpenWRT and has a USB port, follow the instructions here. It will be assumed that your has not yet been configured for use with the Hexabus. If it has been configured previously, some settings will not have to be done.

First, you will need to install some software that is not installed in the default OpenWRT configuration. Open your router's configuration interface, go to Administration/System/Software and update your package lists. A long list of packages you have not installed will appear; search for a package named "mrd6" and install it. If the following packages are not listed as installed, install them, too:
```
mrd6       # HA!
radvd
kmod-usb-net-cdc-ether
kmod-usb2
kmod-usb-acm
nano - if you can use vi, just skip this one
```

For the next steps, you will need shell access to the router. For simplicity, assume that the IP address of the router is `192.168.1.1`; if your router has a different address, substitute as needed. You will need a terminal now.

```
# Open a shell on the router
ssh root@192.168.1.1
root@192.168.1.1's password: # Enter password

#
# Place long greeter message here
#

# Choose a prefix for the hexabus networt and for the rest of your network
# This guide will use fd01::/64 for the hexabus network, and fd00::/64 for the rest
# If you want to use different prefixes, substitute as required.

# Open /etc/config/network in your editor (vi or nano, I'll use vi)
vi /etc/config/network
# in the 'lan' section, add an entry like this:
	option 'ip6addr' 'fd00::1/64'
# add this at the end of the file
                                        
config 'interface' 'hxb'                
        option 'ifname' 'usb0'
        option 'proto' 'static'
        option 'ip6addr' 'fd01::1/64'
# Save and close this configuration file
# Open /etc/config/radvd now
# In the 'prefix' section for 'lan', make sure a 'prefix' line like this exists
        option 'prefix' 'fd00::/64'
# Delete the 'ignore' lines for the 'interface' and 'prefix' sections
# Then add this                           
config 'interface'         
        option 'interface' 'hxb'
        option 'AdvSendAdvert' '1'
                                  
config 'prefix'
        option 'interface' 'hxb'
        option 'AdvOnLink' '1'  
        option 'AdvAutonomous' '1'
# Save and close this configuration file

# Open /etc/mrd6.conf and replace it's contents with this
interfaces disable eth0;
interfaces disable eth1;

pim {
        enable bsr-candidate;
        enable rp-candidate;
}

groups {
        ff05::/64 {
                pim {
                        enable rp_adv;
                }
        }
}

# Now, save this config into the flash memory of the router
uci commit

# Now, enable and start both mrd6 and radvd
/etc/init.d/radvd enable
/etc/init.d/mrd6 enable
/etc/init.d/radvd start
/etc/init.d/mrd6 start
```

When you are done, your files should look a bit like this:
```
# /etc/config/network

# ...
config 'interface' 'lan'
# ...
	option 'ip6addr' 'fd00::1/64'

# ...

config 'interface' 'hxb'
	option 'ifname' 'usb0'
	option 'proto' 'static'
	option 'ip6addr' 'fd01::1/64'


# /etc/config/radvd
config 'interface'
	option 'interface' 'lan'
	option 'AdvSendAdvert' '1'
	option 'AdvManagedFlag' '0'
	option 'AdvOtherConfigFlag' '0'

config 'prefix'
	option 'interface' 'lan'
	option 'AdvOnLink' '1'
	option 'AdvAutonomous' '1'
	option 'AdvRouterAddr' '0'
	option 'prefix' 'fd00::/64'

config 'interface'
	option 'interface' 'hxb'
	option 'AdvSendAdvert' '1'
	
config 'prefix'
	option 'interface' 'hxb'
	option 'AdvOnLink' '1'
	option 'AdvAutonomous' '1'


# /etc/mrd6.conf
interfaces disable eth0;
interfaces disable eth1;

pim {
        enable bsr-candidate;
        enable rp-candidate;
}

groups {
        ff05::/64 {
                pim {
                        enable rp_adv;
                }
        }
}
```

Wait a while for every plug to synchronize with the network. Typically, this should take no longer than half an hour, but it can be drastically sped up by resetting the plugs. Once the plugs have synchronized, you should be able to receive Hexabus packets on any computer in your network. Sending packets to the plugs via unicast addresses will continue to work.

You should be able to ping6 the plug directly from the router using different IPv6 addresses. For the link-local IP, try

    # ping6 -Iusb0 fe80::50:c4ff:fe04:810c

Of course, you need to adjust the IPv6 address to match your device's address. Now, in addition, the device should also respond to a site-local unicast address:

    # ping6 fd01::50:c4ff:fe04:810c

Please note that you don't need to specify the outgoing interface -- the router has now routes defined for them. If you install the `ip` command (`opkg install ip`) you can also check the routes:

```
$ ip -6 r
fd00::/64 dev br-lan  proto kernel  metric 256  mtu 1500 advmss 1440 hoplimit 0
fd01::/64 dev usb0  proto kernel  metric 256  mtu 1284 advmss 1224 hoplimit 0
fe80::/64 dev br-lan  proto kernel  metric 256  mtu 1500 advmss 1440 hoplimit 0
fe80::/64 dev eth0  proto kernel  metric 256  mtu 1500 advmss 1440 hoplimit 0
fe80::/64 dev usb0  proto kernel  metric 256  mtu 1284 advmss 1224 hoplimit 0
```

## Accessing your HexaBus devices from a Linux machine

If you want to use a Linux box to control your plugs, you need to accept the router advertisements that are sent by your OpenWRT devices. You need to make sure that you have forwarding disabled on the interface which is connected to the OpenWRT router:

    # sysctl -a | grep forwarding
    ....
    net.ipv6.conf.eth1.forwarding = 0


TODO: This is only relevant when you use more than one router - move somewhere else
This is usually disabled by most Linux distributions. You will have to run these two commands as root:
```
sysctl net.ipv6.conf.all.accept_ra_rt_info_max_plen=64
echo net.ipv6.conf.all.accept_ra_rt_info_max_plen=64 >> /etc/sysctl.conf
```

Now, the anouncements for the `fd01::/64`-route should be set automatically. If you list the routing table, you should find something like this:

    # ip -6 r 
    default via fe80::224:a5ff:feda:fa25 dev eth1  proto kernel  metric 1024  expires 1795sec

Now, the following ping should work:

    # ping6 fd01::50:c4ff:fe04:810c



## Setup on a Debian Machine

While the title says "regular PC", this part of the guide is applicable to any platform that supports the Hexabus USB stick and is capable of running a recent Debian GNU/Linux. Also, this guide will assume that the computer you want to use as a hexarouting device has one network interface, named eth0, and one Hexabus USB stick, named usb0.

First of all, choose an IPv6 prefix for the Hexanetwork you want to connect to. This guide will use the prefix `fd10::/64`, change this if you want to use a different prefix. Since the hexarouter you are building will be integrated into a network, it will need an IPv6 address as well. We will assume that your network already has IPv6 addresses for every device, and that the prefix used by the network is `fd00::/64`. Again, if you want to have or you are already using something different, exchange this for the prefix you want.

Now open a terminal on the PC you want to set up.

In order to function as a hexarouting device, your device will need a static IPv6 address. We will configure the device to have the address `fd00::42`, but any address that you have not yet given to another device would work. The Hexabus USB stick will also need an address not yet used in the hexabus network. We will use `fd10::1`, since this address is most likely unused and easy to remember. To add these addresses, open `/etc/network/interfaces` as root and add the following:
```
iface eth0 inet6 static
	address fd00::42
	netmask 64

auto usb0
allow-hotplug usb0
iface usb0 inet6 static
	address fd10::1
	netmask 64
```
If you are running Raspbian, you will have to explicitly enable IPv6 support. Do this by deleting `/etc/modprobe.d/ipv6.conf`, since this file disables IPv6 by default on a Raspbian installation. After this file is gone, run `modprobe ipv6` to enable IPv6 on the running system. If you are running a standard Debian, you are probably fine.

Install radvd and create a file named `/etc/radvd.conf` with the following contents:
```
interface usb0
{
        AdvSendAdvert on;
        IgnoreIfMissing on;
        prefix fd10::/64
        {
                AdvOnLink on;
                AdvAutonomous on;
        };
};

interface eth0
{
        AdvSendAdvert on;
        AdvDefaultLifetime 0;
        route fd10::/64
        {
        };
};
```
Again, if you do not want to use `fd00::/64` or `fd10::/64` for your networks, change as appropriate.

Install mrd6 and create a file named `/etc/mrd6.conf` with the following contents:
```
pim {
        enable bsr-candidate;
        enable rp-candidate;
}

groups {
        ff05::/64 {
                pim {
                        enable rp_adv;
                }
        }
}
```

Enable IPv6 routing with the following command:
```
echo net.ipv6.conf.all.forwarding=1 >> /etc/sysctl.conf
# this is assuming that you are running a Debian-like system
# if you are not, make sure the ipv6 module is loaded at boot
echo ipv6 >> /etc/modules
```

Now reboot your device to apply the changes. After ten minutes about half an hour (an hour at most) your devices should have reconfigured themselves to use addresses from `fd10::/64`. Note that this might happen signifantly faster, up to nearly instanteneous if you power-cycle your devices. Once all devices have configured themselves, you should be able to access your hexadevices from any device attached to your LAN.


## Using multiple Hexanetworks

For each network you want to configure, follow the `Setup on a PC` guide. Use distinct prefixes for every Hexanetwork (say, `fd10::/64` for one and `fd11::/64` for the other), make sure that they use distinct LAN addresses (say, `fd00::1` and `fd00::2`) and connect each device to the same LAN.

On every Hexarouting device, make sure the `ip` program exists. If it does not, install the `iproute2` package. Also, open the `/etc/network/interfaces` file and find the `iface eth0 inet6 static` section. For all other Hexarouting device, find the prefix of the attached Hexanetwork (say, `fd11::/64`), the LAN address of the device (say, `fd00::2`), and add a line like this to the `interfaces` file:
```
        post-up ip route add fd11::/64 via fd00::2
```
Of course you will have to replace `fd11::/64` and `fd00::2` with the appropriate prefix and LAN address of the other devices. In the end you should have added, for every Hexanetwork that is not attached to your device directly, one line of this form, and no prefix or LAN address should have been used twice.

When done, save the configuration files and restart the services or the entire device. After about an hour (or significantly less, as noted above) all devices should have configured themselves to use your network. Hexadevices associated to different USB sticks can now talk to each other, and you can talk to all devices from any point within your LAN.
