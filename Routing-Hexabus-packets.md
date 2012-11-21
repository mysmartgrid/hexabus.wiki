The traditional HexaBus setup is usually very simplistic. Your network consists of your home router, which is in a network with your PC; both have an IPv6 address. Your PC is equipped with a HexaBus USB stick and is directly connected to the HexaBus network, as are a few other devices (in our example, two plugs). Your PC will give out IPv6 addresses to the plugs, and will be able to communicate with them. Your PC will also be able to receive broadcasts from the plugs.

So the traditional HexaBus setup looks a little bit like this: (TODO: imagify)

```
|----------|        |-------------|             |----------|
| Internet |========| Home router |=============| Computer |
|----------|        |-------------|  fd00::/64  |----------|
                                                    /
                    |-------------|                /
                    | HexaBus USB |===============/
                    |-------------| fd01:1::1/64
                      /     \
                     /       \
           |----------|     |-----------|
           | HexaPlug |     | HexaPlug+ |
           |----------|     |-----------|
           fd01:1::XXXX      fd01:1::YYYY
            fe80::XXXX       fe80::YYYY
```

On the upper left there is the interet, to which your router is connected.  Behind your router lies your home network with one (or more) computers, and behind your computer lies the HexaBus network. Note that your router has nothing to do with the HexaBus network, and that it does not even know that the HexaBus network exists at all.


### The Problem™ with this setup

HexaBus broadcasts are actually link-local multicasts. "Multicast" means that every device connected to the same domain can see these packets. Usual domains are a single HexaBus PAN, all device connected to one WiFi access point, or all devices connected to one switch you probably have at home. "Link-local" means that _only_ devices connected to that domain may receive these packets at all, it is explicitly forbidden to forward these packets to other domains.

Which means that you are pretty much stuck with the one computer that controls the HexaBus USB stick. No other computer on the network can, with any reasonable amount of work, talk to the hexadevices and actually receive everything they send. The same thing holds for every device on your WiFi, which is usually connected to your router - you just can't talk to HexaBus devices in a reasonable way.


### The solution

Link-local multicast obviously is not the right choice if every device on your network, wired or wireless, should talk to your HexaBus installation.  For this reason, link-local multicast has been deprecated in favour of site-local multicast, which is similar, but different. It is still multicast in that every device connected to a given domain may receive such packets, but site-local multicast packets may be forwarded to other domains. In our example: from the HexaBus network on the airwaves to your wired LAN or WiFi on different airwaves. Speaking in terms of the picture drawn above, the new HexaBus network looks more like this: (TODO: imagify as well)

```
|----------|        |-------------|             |----------|
| Internet |========| Home router |=============| Computer |
|----------|        |-------------|  fd00::/64  |----------|
                          ||         
                          ||
                          ||         
                    |-------------|
                    | HexaBus USB | fd01:1::1
                    |-------------|
                       /   \
                    fd00:1::/64
                     /       \
                    /         \
          |----------|       |-----------|
          | HexaPlug |       | HexaPlug+ |
          |----------|       |-----------|
          fd01:1::XXXX        fd01:1::YYYY
           fe80::XXXX         fe80::YYYY
```

As you can see, the HexaBus USB stick is now attached to your home router.  Obviously, the router must now know that the network exists and route packets between the domains it is responsible for. Usually, one of these domains will be your HexaBus network, and another will be your wired LAN and your WiFi.

With the setup pictured above and the new firmware, every device on your LAN or WiFi can talk to the HexaBus devices, and those devices can actually talk back to the LAN. Where previously it wasn't possible to run, say, a logger on any other device than the computer the HexaBus USB stick was attached to, you could now run such a logger on any device connected to your LAN.

Unfortunately, simply plugging the USB stick into your router will not be enough. This guide will explain how to set up a network as pictured above, how the network works, and how to test whether or not it works. Also, some possible sources of problems and solutions to these problems will be given.



## Setting up a HexaRouter on OpenWRT

This part of the guide will assume that you have an OpenWRT device with a USB port at your disposal. For simplicity of explanation, it will be assumed that the device has been flashed with a fresh image of OpenWRT Backfire 10.03.1 and has not been touched since. The device used to create this guide is a Buffalo WZR-HP-G300NH, the procedure should be similar for other devices with the same OpenWRT firmware version.

First, you will have to install a number of packages on your router. You can do this from the web interface or from some ssh session on the router. Since console access to the router will be required anyway, this guide will use the console exclusively. Make sure your package lists on the router are up to date by running `opkg update` on the router. These are the packages you will have to install, if they are not installed yet:

  * mrd6
  * radvd
  * kmod-usb-net-cdc-ether
  * kmod-usb2
  * kmod-usb-acm

To install them, just run

    opkg install mrd6 radvd kmod-usb-net-cdc-ether kmod-usb2 kmod-usb-acm

`opkg` will also install dependencies as required by each of the packages and not overwrite packages that are already installed, so you'll be fine with just this command.

Now that all required packages are installed, you will need to configure some services on the router.

### Configuring basic IPv6 on OpenWRT

Remember the second network diagram from above: the network between your router and your PC (and other devices) has the IPV6 prefix `fd00::/64`, while the HexaBus network has the prefix `fd00:1::/64`. `radvd`, the route advertising daemon, is the program that assigns these prefixes to their respective networks, and enables devices on the network to aquire an IPv6 address that is not `fe80::something/64`, and thus actually useful without jumping hoops.

Devices on the network acquire addresses by a process call _stateless address autoconfiguration_. Because the router (the device running radvd) has an integral role in this process, it cannot assign itself an address from the prefix it manages. Thus, we have to assign an address to the router by hand before we can do anything else. Assigning an address is simple: open the file `/etc/config/network`, find the section named `lan`, and add this line:

    option 'ip6addr' 'fd00::abcd/64'

This assigns the address `fd00::abcd` to the device, and it will happily talk to you lateron. As implied by the name of the section you have just changed, this does nothing for the HexaBus network. In fact, the network is not even known to the router yet, so you will have to add it. Go to the end of the file and add this:

    config 'interface' 'hxb'                
            option 'ifname' 'usb0'
            option 'proto' 'static'
            option 'ip6addr' 'fd01:1::abcd/64'

Save the file, close it, and run `uci commit` and `/etc/init.d/network reload`. This adds a new network interface to the configuration system, named `hxb`, for the physical network device `usb0`. `usb0` is the name your HexaBus USB stick will have once you have plugged it into your router. The rest of the section sets the USB stick to have a static network configuration, and assigns to it the IPv6 address `fd00::1::abcd` from the network `fd00:1::/64` as listed in the network diagram above. This concludes the local configuration for interfaces on the router, but interplay between the router and every other device on the network remains to be set up. This is what `radvd` is actually in charge of.

To configure `radvd`, open the file `/etc/config/radvd`. Locate the `prefix` section for the interface `lan` and make sure a line like this exists:

    list 'prefix' 'fd00::/64'

This will tell `radvd` to assign the prefix `fd00::/64` to the network interface `lan`, which contains the ethernet and WiFi domains. Devices attached to these domains will from now on automatically have IPv6 addresses in the `fd00::64` network.

Also, if you can find such a line in the `interface` or `prefix` sections, remove them or change the `1` to a `0` each time:

    option ignore 1

Now your usual networks are configured, but the HexaBus network isn't. You will have to add an `interface` section to tell radvd that the HexaBus network exists at all and that it should take care of it, and a `prefix` section to assign a network prefix to the HexaBus network, similar to how you assigned a prefix to your local networks. The sections required are these:

    config 'interface'
            option 'interface' 'hxb'
            option 'AdvSendAdvert' '1'     # advertise the router's knowledge to the HexaBus network
                                      
    config 'prefix'
            option 'interface' 'hxb'
            list 'prefix' 'fd01:1::/64'
            option 'AdvOnLink' '1'         # the prefix listed here is used on the network
            option 'AdvAutonomous' '1'     # enable address autoconfiguration

Now save this file, close it, and run `uci commit` once more. To start radvd now and every time the router is rebooted, run these:

    /etc/init.d/radvd enable
    /etc/init.d/radvd start

Now wait a little bit, a minute or so. If everything worked out, you should be able to `ping6 fd00::abcd`, `ping6 fd00:1::abcd` and the HexaDevices paired to the USB sticks - just replace the `fe80` used previously to address them with `fd01:1`. If you can't ping any device, skip ahead to (TODO: troubleshooting) and return here when everything works.

### Configuring multicast routing on OpenWRT

Once a basic IP setup has been put in place, all HexaDevices and all other devices on the network can talk to each other via unicast messages. This is of little utility, though, since HexaDevices mostly act on packets sent by other devices to the whole network. In the basic setup, HexaDevices can receive these broadcast packets from other devices only if they are in the same domain.

First, some background on how all of this actually works. Imagine that you have just unpacked a new HexaDevice, powered it up and paired it to a HexaBus network. Shortly after, the device will send a packet to the network inidicating that it is listening on `ff05::114`, the multicast address all informational HexaBus packets are sent to. It does this via a special protocol called MLD. In fact, every HexaDevice, and every other device on your network interested in HexaBus packets, does this. These MLD packets are sent to a link-local destination address, as the HexaBus packets originally were. This means that a router attached to two networks, each having devices listening on the address `ff05::114`, knows which network has listeners for this address.

Now imagine that both networks are large. _Large_ large. A lot of traffic to the address `ff05::114` will appear on each network. Further, there are not only two networks, but twenty. Obviously one would not want to forward traffic from one network to all other networks if the other networks are not interested in that traffic at all, or only in a small fraction of it. This is why MLD exists: the router knows which networks has interest in a given multicast address, and since every packet to a given multicast address will be seen by the router, it can selectively forward traffic to networks that are interested.

As with basic IP, we will need a dedicated program to take care of this. The program in this case is called `mrd6`, the multicast routing daemon for IPv6. To configure mrd6, open the file `/etc/mrd6.conf` on your OpenWRT device and replace it's contents with this:

```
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

This file will tell mrd6 to not do anything on the interface `eth0` and `eth1`, because one of these is the WAN port connected to the internet, and the other one is an internal interface we need not concern ourselves with. The interfaces to your wired and wireless networks, as well as the USB interface to the HexaBus, are automatically enabled. It then tells mrd6 to do some magic (the "pim" sections), and to handle multicast groups matching the `ff05:/114` netmask. Since our HexaBus multicast address matches, mrd6 will feel responsible for it and ensure that traffic is forwarded from one network to all other interested networks.

To enable mrd6, run `uci commit`, `/etc/init.d/mrd6 enable` and `/etc/init.d/mrd6 start`.

Wait a little while for the network to settle, a minute or two should suffice. If you now run `hexaswitch log` on your computer, you should periodically receive packets from both HexaBus networks.


## Accessing your HexaBus devices from a Linux machine

If you want to use a Linux box to control your plugs, your machine has to accept the router advertisements sent by your OpenWRT devices. If you have IPv6 forwarding enabled on your machine, it will want to be a router, not listen to one, so you will have to make sure forwarding is disabled - otherwise router advertisements will be silently rejected by your machine. To check whether forwarding is disabled, run

    # sysctl -a | grep forwarding
    ....
    net.ipv6.conf.eth0.forwarding = 0

If forwarding is enabled (`... = 1`), you will have to disable it. To do this, run `sysctl net.ipv6.conf.all.forwarding = 0`. This disables forwarding on all interfaces. From now on, your machine should accept router advertisements on the network automatically, setting routes and acquiring addresses as required. This may take a while, up to a few minutes.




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
