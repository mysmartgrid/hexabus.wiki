## Binary distribution

For your convenience, you may use our binaries rather than building hexabus software on your system yourselfs. Tis will be faster and easier for most users.


We are providing binary packages for on our packages server http://packages.mysmartgrid.de

You may choose between packages out of 
* the master-branch (Release, stable, currently empty) 
* the development-branch (Relase candidates, should be stable)
* some personal development branches (work in progress, unstable!)

To install these packages via apt-get you have to add one of the following sets of 2 lines to the file /etc/apt/sources.list

* ubuntu 12 LTS (amd64/i686) - Release

```
deb http://packages.mysmartgrid.de/ubuntu/precise precise mysmartgrid
deb-src http://packages.mysmartgrid.de/ubuntu/precise precise mysmartgrid
```

* ubuntu 12 LTS (amd64/i686) - development

```
deb http://packages.mysmartgrid.de/ubuntu/precise-devel precise-devel mysmartgrid
deb-src http://packages.mysmartgrid.de/ubuntu/precise-devel precise-devel mysmartgrid
```
* debian RaspberryPi - Release

```
deb http://packages.mysmartgrid.de/raspbian  raspbian mysmartgrid
deb-src http://packages.mysmartgrid.de/raspbian  raspbian mysmartgrid
```
* debian RaspberryPi - development
```
deb http://packages.mysmartgrid.de/raspbian-devel  raspbian-devel mysmartgrid
deb-src http://packages.mysmartgrid.de/raspbian-devel  raspbian-devel mysmartgrid
```
* debian RaspberryPi - ew-dev
```
deb http://packages.mysmartgrid.de/raspbian-ewdev  raspbian-ewdev mysmartgrid
deb-src http://packages.mysmartgrid.de/raspbian-ewdev  raspbian-ewdev mysmartgrid
```
After having modified the file /etc/apt/sources.list

 `curl http://packages.mysmartgrid.de/package%40mysmartgrid.de.gpg.key | sudo apt-key add -`

 `apt-get update`

 `apt-get install libklio libhexabus hexanode hbc hba hexinfo`