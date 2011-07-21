### 0. Prerequisites
In order to get up and running, you need the following equipment:

  * An OpenWRT router. I highly recommend the Buffalo WZR-HP-G300NH, since its a rather powerful device, has one USB port and very good OpenWRT support.
  * A HexaBus USB Stick. This connects the router to the HexaBus devices.
  * One or more HexaBus plugs.

In addition you need a computer, coffee and some time. If you have any questions, feel free to ask on the mySmartGrid mailing list: [[http://listserv.mysmartgrid.de/mailman/listinfo/msg-dev]].

### 1. Setup of the router

First, you need to install OpenWRT on the router. If you use the Buffalo router, just follow the notes in the [[OpenWRT wiki|http://wiki.openwrt.org/toh/buffalo/wzr-hp-g300h]]. I also use a simple shellscript for easy tftping:

    sudo ifconfig eth0 192.168.11.10 netmask 255.255.255.0
    sudo arp -s 192.168.11.1 00:24:a5:b0:07:d3
    tftpfoo=`(cat <<-EOF
    binary\n
    rexmt 1\n
    timeout 60\n
    trace\n
    put openwrt-ar71xx-wzr-hp-g300nh-squashfs-tftp.bin\n
    EOF
    ) `
    echo $tftpfoo

After a reboot you should be able to log in and access the internet from the device -- otherwise, installing packages might be hard. I found the following hints useful:

  * The DNSmasq daemon can be convinced to use another gateway by adding something like this to `/etc/config/dhcp`:

        config dhcp lan
          .....
          option dhcp_option "6,192.168.1.2" #dns server
          option dhcp_option "3,192.168.1.2" #default route

  * Enable IPv6 forwarding by adding to `/etc/sysctl.conf`:

        net.ipv6.conf.all.forwarding=1

Next, you need to install several packages to get the IPv6 stack running, this is also documented in the OpenWRT wiki. Specifically, you need to install the IPv6 Router Advertisement daemon (radvd) and the ohci-usb interface drivers.

  * radvd advertises the available prefixes to all connected IPv6 devices. I use two network prefixes: „aaaa::/64“ for the 6LoWPAN devices and „bbbb::/64“ for the Ethernet/WLAN devices. The router routes between those networks and has the IPs „aaaa::1“ and „bbbb::1“ on both interfaces, respectively. I did not understand how to map this in the usual OpenWRT /etc/config/radvd file, so I am using /etc/radvd.conf instead.
  * The USB stick uses an ohci-interface and shows up as usb0. You can use the /etc/config/network file to configure the interface.

TODO: Provide an opkg install command here.

### 2. Configure USB Stick & Computer

### 3. Hook up the sockets