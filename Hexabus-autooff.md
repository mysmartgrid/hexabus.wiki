The Hexabus-AutoOff is a device to automatically turn off the power on devices that would normally go into stand-by mode and consume power even when not used.

Commit f713c6f910eaa5e933d5752af0961c22734d52d9 contains the firmware (including the state machine) needed for a single Hexabus Plug+.

It is used like this: Push the button on the back of the Plug+, and the power turns on. Use the appliance connected to the Plug+ (PC, TV, whatever). When you switch your TV of PC off, the power consumption drops. If the power measurement on the Plug+ stays below 5 Watts for 4 or 5 Minutes, the power is switched off again.

The firmware in the commit works on the Plug+. If you want one or more "Slave"-Plugs (without the "+") for this system, use the same state machine, just replace the localhost-IP with the IP of the "Master"-Plug+. You can also switch off the value broadcasting from both the pushbutton and the power meter... or change the state machine, so that it turns on the power when the button any of the Plugs is pushed...

The state machine has three states (hereafter named 0, 1, and 2). It starts out in state 0. If the button is pushed, it goes into state 1 and turns on the power. If the power meter reading falls below 5 Watts, it goes into state 2. If the power meter reading is above 5W again, it goes back to state 1. But if it stays in state 2 for 4 minutes, the power is switched off and the state machine returns to state 0.
