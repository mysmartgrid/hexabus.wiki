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

### raspberry

### hexaBus USB (stick)
### HexaPlug

