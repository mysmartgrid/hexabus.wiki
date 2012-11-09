This document describes how to use your Hexabus network without the need to attach the Hexabus USB stick to every device that should be able to control your Hexabus network. 

By default, hexabus packets are sent from a link-local address to a link-local multicast group, and are thus not routable. The branch `bs-routing` contains the necessary modifications to the hexabus socket firmware for routable multicasting of hexabus packets. Currently, all packets are sent to the site-local multicast group `ff05::114`. The source address of these packets will be set to whatever address the socket has received during autoconfiguration, preferrably a routable address.


## OpenWRT

If your home router is running OpenWRT and has a USB port, follow the instructions here. It will be assumed that your has not yet been configured for use with the Hexabus. If it has been configured previously, some settings will not have to be done.

First, you will need to install some software that is not installed in the default OpenWRT configuration. Open your router's configuration interface, go to Administration/System/Software and update your package lists. A long list of packages you have not installed will appear; search for a package named "mrd6" and install it. If the following packages are not listed as installed, install them, too:
```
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
        disable bsr-candidate;
        disable rp-candidate;
}

groups {
        ff05::/64 {
                pim {
                        disable rp_adv;
                }
        }
}
```

Wait a while for every plug to synchronize with the network. Typically, this should take no longer than half an hour, but it can be drastically sped up by resetting the plugs. Once the plugs have synchronized, you should be able to receive Hexabus packets on any computer in your network. Sending packets to the plugs via unicast addresses will continue to work.



## Multiple Hexabus networks

`TODO`
