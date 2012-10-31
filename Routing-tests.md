## Prerequisites

Information on this page right now only applies to the branch `bs-routing`.

All routing tests are performed on a Linux machine with networt namespaces. Namespaces are used to simulate physically different machine with a single computer.
For all tests, you should have at least two Hexabus USB sticks, named usb0 and usb1 here. They must have different PAN IDs. If they don not have different PAN IDs, change that.
Configuration files for radvd and mrd are supplied in `hostsoftware/multicast-tests`.

The plugs used in these tests will occasionally need state machines, this will be described in each test as necessary. Many tests are only concerned with packet sending and reception, whether a packet has been sent can be verified with your favorite packet sniffer, whether a packet has been received is easily verified by compiling the plug firmware with udp handler debug and just watching the serial console of the plug in question.

## Opening network namespaces

You will often be asked to enter a new network namespace with a specific set of devices. Since interacting with the hexaplugs is not easily automatable, it has been decided to not automate much at all for the moment. Thus, just follow these instructions every time you are asked to open a network namespace.

```
# first, open a new terminal and create a new network namespace
# you will need root privileges for this, add sudo as required
unshare -n $SHELL
# get the PID of the namespace, you will need this later
echo $$

# now change to your original shell
# for each device $dev that should be in the network namespace, do this
# <PID> is the pid of the network namespace you create
ip link set dev $dev netns $PID
```

## Bridging Hexabus networks on a computer

Create a network namespace with usb0 and usb1 in it. Make sure to use plugs that send packets on button press.

```
# create a bridge and add both devices
brctl addbr br0
brctl addif br0 usb0
brctl addif br0 usb1
ip link set br0 up
ip link set usb0 up
ip link set usb1 up

# add IPv6 addresses to the bridge and start radvd
ip address add fd00::1/64 dev br0
radvd -d 5 -C bridge-direct.radvd &
# reboot your plugs here
# when done, stop radvd and delete the bridge
ip link set dev br0 down
brctl delbr br0
```

Push the button of each plug and see whether the sent packet appears on the other plug.

## Routing Hexabus networks on a computer

Create a network namespace with usb0 and usb1 in it. Make sure to use plugs that send packets on button press.
```
# interface config
ip link set dev usb0 up
ip address add fd00::1/64 dev usb0
ip link set dev usb1 up
ip address add fd01::1/64 dev usb1

# stats radvd and mrd
radvd -d 5 -C route-direct.radvd &
mrd6 -f route-direct.mrd &

# reboot plugs here
# when done, stop deamons and clean up interfaces
ip address delete fd00::1/64 dev usb0
ip address delete fd01::1/64 dev usb1
```
