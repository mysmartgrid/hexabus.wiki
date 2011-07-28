## Hexabus Fieldtest
## When and where
* Date: 10.08.-14.08.2011
* Place: Finowfurt, near Berlin

## Hardware
We have
* six Buffalo wifi routers WZR-HP-G300NH
* n HexaBus Plugs
* m Hexabususbsticks

**Please don't install the wifi drivers on the routers - we are not allowed to set up our own wlan networks on site.**

Each router is labeled `HBFT#`, where the # represents a number from 1 to 6.

### HBFT1
* MAC adress: 00:24:a5:da:f9:31

### HBFT2
* MAC adress: 002:4:a5:da:f8:09

### HBFT3
* MAC adress: 00:24:a5:da:fa:25

### HBFT4
* MAC adress: 00:24:a5:da:f9:8a

### HBFT5
* MAC adress: 00:24:a5:da:fa:07

### HBFT6
* MAC adress: 00:24:a5:da:fb:30

## Network
* Each router has its own private 192.168.1.0/24 subnet. As described on the [[Getting Started]] page, the local subnet is configured with an [bbbb::0/64] IPv6 subnet.
* The router's WAN interfaces are connected to a central switch, the subnets in use here are 10.23.42.0/24 and [babe::0/64].
* The central switch is connected to an access router (Linksys WRT54G, supplied by Heckpiet), which routes to and from the internet. Also firewalling is done here - outgoing traffic is okay, incoming will be blocked.