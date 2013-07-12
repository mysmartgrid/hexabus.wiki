### An interface between hexabus and mySmartGrid

The hexapost consists of a program that posts hexabus measurements to the [mySmartGrid website](https://www.mysmartgrid.de).

The command listens to energy readings broadcast in the Hexabus network and posts them to a libklio store located at a mySmartGrid server. On the mySmartGrid server side, each libklio store is represented by a Flukso device, and each hexaplug endpoint is represented by a Flukso sensor.


#### Prerequisites

 * boost 1.48 (use package libboost1.48-all on ubuntu)
 * libcURL 
 * Json-c 0.1
 * libKlio


#### Usage

The command below creates a new remote store on the production server https://api.mysmartgrid.de:8443 and starts posting all energy readings listened from the network interface eth1 to the store.
   
    $ hexapost -Ieth1

For testing purposes, developers may also inform an alternative URL, as shown below. However, the command must be executed on a machine located at the Fraunhofer Institute ITWM.
  
    $ hexapost -Ieth1 -uhttps://dev3-api.mysmartgrid.de:8443
   

In either case, the user receives instructions about what to do next.

     $ Opened store: MSG store https://api.mysmartgrid.de:8443/device/d271f4de36cdf3d300db3e96755d8736

       Please, go to http://www.mysmartgrid.de/device/mylist and enter the activation code d271f4de36,
       in order to link this store to your account.

       For future postings to this store, please inform:
           -dd271f4de36cdf3d300db3e96755d8736
           -kd271f4de36cdf3d300db3e96755d8736


As informed in the last line above, in order to use an existing store, the user must inform its id and key as shown below.
  
     $ hexapost -Ieth1 -dd271f4de36cdf3d300db3e96755d8736 -k755d8736d271f40db3e96de36cdf3d30


Hexapost prints all readings and postings on the screen.
   
     Sensor                        Timestamp    Event
     -----------------------------------------------------------------------
     fd01:2::50:c4ff:fe04:840a-7   1373621523   reading: 0.007206670 kWh
     fd01:2::50:c4ff:fe04:840a-7   1373621532   reading: 0.007283330 kWh
     fd01:2::50:c4ff:fe04:840a-7   1373621563   reading: 0.007590000 kWh
     fd01:2::50:c4ff:fe04:840a-7   1373621577   reading: 0.007743330 kWh
     fd01:2::50:c4ff:fe04:840a-7   1373621597   reading: 0.007896670 kWh
     fd01:2::50:c4ff:fe04:840a-7   1373621621   reading: 0.008126670 kWh
                                                posting: [1373621607: 8]
