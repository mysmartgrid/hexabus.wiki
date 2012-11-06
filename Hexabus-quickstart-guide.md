Now that you have your shiny new Hexabus devices, you need to take some steps in order to set them up.

This guide mainly deals with setting up your Hexabus so that it's directly connected to your Linux PC. If you want to use an OpenWRT router, please refer to the page [[Getting Started]] (which may be slightly out of date, so make sure to read this page here as well). Please note: There is no native Windows support for HexaBus devices at the moment. However, under [[HexaBus virtual machine]] a workaround using a virtual linux machine can be found.

## Set up your USB stick

Put your USB stick into your PC. It may take a few seconds until the lights start flashing. When the green light is on constantly, the stick is ready.

The stick will provide your PC with a network interface named usb0. Just type `ifconfig usb0 up` to activate it. Since the USB stick knows its own address, it should just work from now on. If you use an automatic network configuration tool (like NetworkManager which comes with Ubuntu), tell it not to try to get an IPv4 address on the interface, and set the IPv6 address configuration to manual.

Choose an address prefix which you want to use (`caca` is used in the instructions below) and enter the address which is printed on the USB stick into the address field of your NetworkManager, replacing the default prefix `fe80` with your own. Under prefix, you should enter 64.

![screenshot from networkmanager](images/networkmanager.png)

If you set up your network through the command line interface, you should also add the global IP (the one with your prefix) to the interface. Don't forget to replace the address with the one which is printed on the USB stick.

    ifconfig usb0 add caca::50:c4ff:fe04:13/64



Now pair your Hexabus Plugs with your USB stick. To do this, press the button on the stick with a Hexabus PairingDevice until the red light starts flashing. Now press the button on the Plug until the red light starts flashing. After a few seconds, both the light on the plug and the one on the stick should flash green a few times. Your Hexabus devices are now paired and ready to communicate with each other.

![hexabus pairing device](images/pairing_device.jpg)

All Plugs paired to the same stick can also communicate amongst each other.

From your PC, you can ping the Plugs by entering the command `ping6 -Iusb0 fe80::...` (enter the address printed on the bottom of the plug). The `fe80::...`-addresses are link-local addresses. As long as you don't use radvd, you can only use those. The problem with them is that you always have to specify an interface when using a link-local address (that's what the `-Iusb0` is for).

## Set up radvd

In order to use global IPv6 addresses, you have to install the router advertisement daemon radvd. It should be in your distro's packet manager. Set up the configuration file `/etc/radvd.conf` with the following content:

    interface usb0
    {
      AdvSendAdvert on;
      AdvLinkMTU 1280;
      AdvCurHopLimit 128;
      AdvReachableTime 360000;
      MinRtrAdvInterval 100;
      MaxRtrAdvInterval 150;
      AdvDefaultLifetime 200;
      prefix caca::/64
      {
        AdvOnLink on;
        AdvAutonomous on;
        AdvPreferredLifetime 4294967295;
        AdvValidLifetime 4294967295;
      };
    };

See the line `prefix caca::/64`? Replace the `caca` with the prefix you chose earlier. Now start `radvd` (just enter `sudo radvd` or use some startup script, probably your radvd package came with one).

Now you should be able to ping your plugs with the global IP addresses. Just enter `ping6 caca::...` (your own Plug's IP address, of course). Replace the `caca::` with your prefix. Notice that you don't need the `-Iusb0` any more.

## hexaswitch and hexalog

You can now use `hexaswitch` to communicate with your plugs.

If you have [[compiled and installed hexaswitch|Compiling and installing hexaswitch]] correctly, just enter `hexaswitch` to see what it can do. Here are some examples (assuming caca::50:c4ff:fe04:800e is the address of my socket):

* To activate a socket's power, enter `hexaswitch on caca::50:c4ff:fe04:800e`. You can switch it off with the command `hexaswitch off caca::50:c4ff:fe04:800e`.
* To find out how much power is drawn from a socket, enter `hexaswitch power caca::50:c4ff:fe04:800e`.

There is much more you can do. The features of Hexabus devices are reflected in endpoints. You can find out more about them by clicking through this wiki, particularly the pages [[New Hexabus Protocol]] and [[New Hexabus Packet Format]]. More details can be found in [this PDF](https://github.com/mysmartgrid/hexabus/wiki/resources/project_hexabus.pdf).

hexalog is a tool which logs Hexabus events to an SQLite database. For instance, you can use it to record the power consumption of a particular appliance connected to a Hexabus Plug+, or to log when a button was pressed.

To set up hexalog you need to install libklio first. TODO: document where to get it. 
After you installed libklio you can set up a SQLite database for storing the logged readings. To do this, type `klio-store create data.db` where `data.db` is the name your database will have.
Now you have a database where hexalog can write to. Start hexalog by running `./hexalog data.db`

To retrieve your data from the database, you can use `klio-sensor`. `klio-sensor list data.db` will list all sensors available in the database. Note the sensor ID which comprises of <IPv6 address>-<interface><sensor ID>. For example: `fe80::50:c4ff:fe04:8009%usb0-3`.
Via the command `klio-sensor dump test.db fe80::50:c4ff:fe04:8009%usb0-3` you get the readings along with the according time stamps. Write this output to a file to plot it using gnuplot, matlab, octave, excel or something else according to your personal preference. TODO: elaborate octave.

TODO TODO TODO~~~ (How to setup hexalog and how to plot nice graphs with it. dome and ravinrabbid know more about this)

## The Webinterface

If you want to program your Plug to do things on its own, you can use the webinterface. Just enter the IP address of your Plug into your web browser. Make sure to use the global one, link-local addresses don't work in most web browsers. And enclose it in square brackets (`[` and `]`) so that the browser knows it's an IP address and doesn't want to google it for you. (It should look something like `http://[caca::50:c4ff:fe08:800e]` now.

From there, you can program your Plug to automatically do things with a state machine. Please refer to [[State Machines]] and [[Example State Machines]] on how to do this.