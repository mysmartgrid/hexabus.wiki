This page describes the setup of the ITWM playground. This page is currently just a scratchpad, so be careful! Keywords etc. might change as the compiler is being developed.

# Hardware setup


# Software setup

## Writing state machines
The compiler resides in the `development`. Check it out, then

    $ cd hostsoftware/hbc
    $ make release
    $ sudo dpkg -i build/<releasefile>

The compiler should build and you now have the binary `/usr/bin/hbcomp`. Do the same with the assembler:

    $ cd hostsoftware/hba
    $ make release
    $ sudo dpkg -i build/<releasefile>

and for the upload tool, you need to install the libhexabus tools:

    $ cd hostsoftware/libhexabus
    $ make release
    $ sudo dpkg -i build/<releasefile>


Let's build this simple state machine:

![The simple state machine we build.](images/playground-small.png)

A [larger version](images/playground.png) is also available. The
The compiler needs several input files - lets create a project directory for them:

    $ mkdir hexabus-playground
    $ cd hexabus-playground

In the first step, create a file `devices.hbh`: This file is a header that contains all the device definitions that are part of the playground:

    alias hexanode {
      # The IP of the machine on which hexanode is running.
      ip fe80::50:c4ff:fe04:20c;
      eids {25};
    }
    
    alias lamp1 {
      # this is a plug which controls a lamp.
      ip fe80::50:c4ff:fe04:83f6;
      eids {1};
    }

    alias localhost {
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
        # TODO: Check value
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
        # TODO: Check value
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

In the `build` directory, a file named `playground_lamp1.hba` was generated. The hexanode-based device just sends data and has no behavior, so no program was generated --- all devices that do not have write commands will not have a hba-file.

### Assembling the state machines

The compiler produced a .hba-file. This is a hexabus assembler input file which needs to be converted in order to be flashed onto a plug. You can assemble the file using

    $ hbasm -i playground_lamp1.hba -o playground_lamp1 -d /usr/share/hexabus/std_datatypes.hb

The datatype definition file will be generated by the compiler in the future. The assembler constructs a binary file which represents the internal datastructures of the state machine interpreter on a hexabus device. You can transfer it onto a device using

    $ hexaupload -i fe80::50:c4ff:fe04:83f6 -p build/playground_lamp1.hbs

The state machine is now ready to be used.

## The Playground Project on Github

The source files and a make file for the project above are maintained as a separate project on github:

https://github.com/mysmartgrid/hexabus-playground

A simple 

    git clone git@github.com:mysmartgrid/hexabus-playground.git
    cd hexabus-playground
    make upload

should compile, assemble and upload the state machine onto a given plug. Please note that the infrastructure does not generate dependency information, which is why the make file is rather crude.

This project can be used as a template for your own experiments. 