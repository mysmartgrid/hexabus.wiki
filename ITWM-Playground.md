This page describes the setup of the ITWM playground. This page is currently just a scratchpad, so be careful! Keywords etc. might change as the compiler is being developed.

# Hardware setup


# Software setup

## Compiling state machines
The compiler resides in the `bl-hbcomp`. Check it out, then

    $ cd hostsoftware/hbc
    $ make

The compiler should build and you now have the binary `build/src/hbcomp`. Let's build this simple state machine:

TODO: Bild

The compiler needs several input files - lets create a project directory for them:

    $ mkdir hexabus-playground
    $ cd hexabus-playground

In the first step, create a file `devices.hbh`: This file is a header that contains all the device definitions that are part of the playground:


