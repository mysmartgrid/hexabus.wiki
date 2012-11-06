This page describes the setup of the ITWM playground. This page is currently just a scratchpad, so be careful! Keywords etc. might change as the compiler is being developed.

# Hardware setup


# Software setup

## Writing state machines
The compiler resides in the `bl-hbcomp`. Check it out, then

    $ cd hostsoftware/hbc
    $ make

The compiler should build and you now have the binary `build/src/hbcomp`. Let's build this simple state machine:

TODO: Bild

The compiler needs several input files - lets create a project directory for them:

    $ mkdir hexabus-playground
    $ cd hexabus-playground

In the first step, create a file `devices.hbh`: This file is a header that contains all the device definitions that are part of the playground:

TODO: Integrate devices.hbh

The file `endpoints.hbh` defines the "verbs" that are being used on the devices. It describes the actions that the state machine can refer:

TODO: Integrate endpoints.hbh


TODO: Integrate playground.hbc


### Compiling the state machines

The compiler provides you with the following functions:
1. You can check the syntax of a `.hbc`-file with `$ hbcomp playground.hbc`. If everything goes well, you will see no error messages. Since you did not request any output, no output files will be generated.

2. In order to debug the state machine, a graphical representation is very helpful. You can use `$ hbcomp playground.hbc -g playground.dot` to generate a DOT file. The program `xdot` can display these files directly. The graph contains the corresponding line numbers in square brackets (`[]`)

Now we will compile the program. Generate a build directory (`mkdir build`) and compile the state machine:

    $ hbcomp playground.hbc -o build/playground_

In the `build` directory, a file named `playground_lamp1.hba` was generated. The hexanode-based device just sends data and has no behavior, so no program was generated --- all devices that do not have write commands will not have a hba-file.

