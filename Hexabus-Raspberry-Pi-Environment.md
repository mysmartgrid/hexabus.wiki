# TODOs

## Initial configuration

    $ sudo hxb-net-autoconf setup

should give something like

````
hxb0      Link encap:UNSPEC  HWaddr 92-C5-E6-0B-ED-E7-B2-B1-00-00-00-00-00-00-00-00  
          inet6 addr: fe80::90c5:e60b:ede7:b2b1/64 Scope:Link
          inet6 addr: fdac:814e:2456:7383::1/64 Scope:Global
          UP BROADCAST RUNNING MULTICAST  MTU:1281  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
````

in the ifconfig output.

hxbnm pair wpan0
