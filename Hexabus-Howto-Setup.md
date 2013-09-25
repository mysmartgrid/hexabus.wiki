This page describe how to setup our demo installation

**(!!Work in Progress !!)**
## Hardware requirements

* buffalo WZR-HP-G300NH
* raspberryPi 
* hexastick
* midiPad (Akai lpd8)
* 2 Hexaplugs
* flukso

## network setup

```
 |------------------|    |---------| 10.42.23.xx/24  |---------|
 | external Network |====| buffalo |=================| laptop? |
 |------------------|    |---------|  fd00:8::/64    |---------|
                           /   \
                          /     \
                         /       \ 
             |-------------|    |--------|
             | raspberryPi |    | flukso |
             |-------------|    |--------|
                   || 
             |-------------|
             | HexaBus USB |
             |-------------|
                /     \ fd00:9::/64
               /       \
     |----------|     |-----------|
     | HexaPlug |     | HexaPlug+ |
     |----------|     |-----------|
```

## Installation

### buffalo
To install the buffalo we can just proceed like describe in [1].

[1][buffalo](https://github.com/mysmartgrid/hexabus/wiki/Routing-Hexabus-packets#setting-up-a-hexarouter-on-openwrt)

### hexaBus USB (stick)
 New hexastick have to be flashed with the current firmware. After the stick has been flashed, you have to create a new Pan-id for the stick. Otherwise all the Hexasticks will have the same pan-id and the hexaplugs will live in multiple hexabus-networks.

### raspberry

   Copy the current raspberryPi image from our server [2] on an 8GB SD-card.
When booting the RasPI will try to get an ipv4 address via dhcp. For the configuration login on the raspi as login hexabus (Pw: hexabus)
   Before booting the raspi, connect the hexastick and the midipad to the raspi.

[2] server....



### HexaPlug

## configuration

### buffalo
### raspberryPi
### midipad

