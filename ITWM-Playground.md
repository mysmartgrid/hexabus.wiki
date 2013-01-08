This page describes how to set up and use the Hexabus Compiler.

# Preliminaries

We assume here that you have your Hexabus already up and running, can ping all your devices, and that your computer can send packets to them and receive broadcasts from them. If this is not the case, please have a look at [[Setting up your Hexabus]]. If you have problems with your setup, please contact us on our mailing list or through any other communication channel listed on the [[Home]] page.

You should also have the libhexabus toolset already installed, because the hexaupload tool contained in it is needed to upload programs to your Hexabus devices. Installation instructions for libhexabus can be found [here](Libhexabus).

## Installing the Hexabus Compiler and Assembler

Afterwards you can install the Hexabus Assembler and Hexabus compiler:

Both programs reside in the development branch. Let's check it out, and install the Hexabus Assembler (also called *hba* or *hbasm*) first.

    $ git checkout development
    $ cd hostsoftware/hba
    $ make release
    $ sudo dpkg -i build/<releasefile>

The assembler should build and you will have the binary `/usr/bin/hbasm` on your computer. You can check this with `hbasm --version`.

The installation of the Hexbabus Compiler (also called *hbc* or *hbcomp*) works similarly:

    $ cd hostsoftware/hbc
    $ make release
    $ sudo dpkg -i build/<releasefile>

This installs the binary `/usr/bin/hbcomp`, and if everything worked correctly it should report its version number when called with `hbcomp --version`.

# The first state machine

We will now build and install a simple demonstration state machine.

## The Playground Project on Github

The source files and a make file for the project below are maintained as a separate project on github:

https://github.com/mysmartgrid/hexabus-playground

A simple

    git clone git@github.com:mysmartgrid/hexabus-playground.git
    cd hexabus-playground
    make upload

should compile, assemble and upload the state machine onto a given plug. Please note that the infrastructure does not generate dependency information, which is why the make file is rather crude.

This project can be used as a template for your own experiments.

## Step-by-Step introduction

Let's build this simple state machine:

![The simple state machine we build.](images/playground-small.png)

A [larger version](images/playground.png) of the picture is also available. The
The compiler needs several input files - let's create a project directory for them:

    $ mkdir hexabus-playground
    $ cd hexabus-playground

In the first step, create a file `devices.hbh`: This file is a header that contains all the device definitions that are part of the project:

    device hexanode {
      # The IP of the machine on which hexanode is running.
      ip fe80::50:c4ff:fe04:20c;
      eids {25};
    }

    device lamp1 {
      # this is a plug which controls a lamp.
      ip fe80::50:c4ff:fe04:83f6;
      eids {1};
    }

    device localhost {  # This is a hack which should not be needed in future versions of hbcomp!
      ip ::1;
      eids {4};
    }

Think of the `devices.hbh` file as a descriptor which devices are available in your HexaBus network. The hexanode is a program running on my PC, while lamp1 is a Socket device with a lamp plugged into it. In this file, you also link IP addresses and available IDs to the devices. Later on, it will be possible to automatically detect the devices etc. in your network -- stay tuned.

The file `endpoints.hbh` defines the "verbs" that are being used on the devices. It describes the actions that the state machine can refer:

    endpoint power {
      eid 1;
      datatype BOOL;
      access {write};
    }

    endpoint button {
      eid 4;
      datatype BOOL;
      access {broadcast};
    }

    endpoint button_pressed {
      eid 25;
      datatype UINT8;
      access {broadcast};
    }

For example, the `power` endpoint describes a HexaPlug's ability to switch something on or off. The state machine finally links devices and endpoints together by providing a graph that describes the dependencies:

    include devices.hbh;
    include endpoints.hbh;

    machine light_switch {
      states {
        init, on, off
      };

      in(init) {
        if (true) {
          write lamp1.power:=0;
          goto off;
        }
      }

      in(on) {
        if (ep hexanode.button_pressed == 1) {
          write lamp1.power:=0;    
          goto off;
        }
        if (ep localhost.button == 1) {
          write lamp1.power := 0;
          goto off;
        }
      }

      in(off) {
        if (ep hexanode.button_pressed == 1) {
          write lamp1.power:=1;    
          goto on;
        }
        if (ep localhost.button == 1) {
          write lamp1.power:=1;    
          goto on;
        }
      }
    }

First, this file includes the `devices.hbh` and `endpoints.hbh` header files. It then defines a state machine `light_switch`, which has three states: `init` (the state directly after boot), `on` and `off`. If either a hexanode button or the button of the HexaPlug itself is pressed, the attached light should be toggled. 

### Compiling the state machines

The compiler provides you with the following functions:

1. You can check the syntax of a `.hbc`-file with `$ hbcomp playground.hbc`. If everything goes well, you will see no error messages. Since you did not request any output, no output files will be generated.

2. In order to debug the state machine, a graphical representation is very helpful. You can use `$ hbcomp playground.hbc -g playground.dot` to generate a DOT file. The program `xdot` can display these files directly. The graph contains the corresponding line numbers in square brackets (`[]`)

Now we will compile the program. Generate a build directory (`mkdir build`) and compile the state machine:

    $ hbcomp playground.hbc -o build/playground_

In the `build` directory, a file named `playground_lamp1.hba` was generated. The hexanode-based device just sends data and has no behavior, so no program was generated---all devices that do not have write commands will not have a hba-file.

### Assembling the state machines

The compiler produced a .hba-file. This is a hexabus assembler input file which needs to be converted in order to be flashed onto a plug. You can assemble the file using

    $ hbasm -i playground_lamp1.hba -o playground_lamp1 -d /usr/share/hexabus/std_datatypes.hb

The datatype definition file will be generated by the compiler in the future. The assembler constructs a binary file which represents the internal datastructures of the state machine interpreter on a hexabus device. You can transfer it onto a device using

    $ hexaupload -i fe80::50:c4ff:fe04:83f6 -p build/playground_lamp1.hbs

The state machine is now ready to be used.

