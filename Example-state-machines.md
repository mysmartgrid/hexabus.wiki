***
This page documents an old way to write state machines and should not be used. Instead, look at the [hexabus compiler](Hexabus-Compiler) page.
***


***
*Not all of these have been ported to the string representation that's being used in the web interface. Some are still C code. If you know what you're doing, you can paste that code into state_machine.c for now, or somewhere else where it gets executed once. But since there is some restructuring pending for the state machine code, memory layout may change and they might stop working in a future development firmware.*

*The examples which are in C are mostly for custom hardware anyway, so chances are if you build something where you'd need one of those, you have to customize it anyway.*

**If you make your own useful state machines, feel free to post them here.**
***

### Master-Slave-Switch
The "master" is a Hexabus Plug+ which broadcasts its power measurement.

To make the system react more quickly, I modified the Plug+'s firmware to broadcast its power meter reading every 8 seconds (instead of the default 30 or 60). If you want to do this, you have to change the `VALUE_BROADCAST_AUTO_INTERVAL` in hexabus_config.h

I set the "on" threshold to 10W and the "off" threshold to 40W so that the "slave" reacts more quickly. This becomes a problem if the Master draws *between* 10 and 40W. If that's the case, "on" and "off" threshold should be set to the same value, making the system somewhat slower, but more reliable. (Change the 40 and the 10 in the string to something like 25 both)

Here's the state machine for the "slave". Of course you can have as many "slave" Plugs as you like, just give them all the same state machine. My "master"-Plug+'s IP is fe80::50:c4ff:fe04:8218 here, change it to the IP of your own Plug+

    -fe800000000000000050c4fffe048218.2.3.3.40.fe800000000000000050c4fffe048218.2.3.2.10..-0.0.1.1.0.0.0.0.1.1.1.1.0.0..

You should also give the master a state machine which switches the power on when it's plugged in, or just set the default state of the relay to on, so that the master plug is always powered.

### Time Switch
A Simple time switch, that only responds to packets of a hexapush button between 5pm and 7am.
Parsed State Machine:

    -fe80000000000000ceb55a0b04de0000.25.2.0.1.00000000000000000000000000000000.0.4.129.17.00000000000000000000000000000000.0.4.129.7.00000000000000000000000000000000.0.4.1.17.00000000000000000000000000000000.0.4.1.7..-0.1.1.1.1.1.0.1.0.1.1.0.3.1.1.3.1.1.1.2.1.0.4.1.1.1.2.2.2.0.1.1.0.3.3.2.2.1.1.1.0.0.3.0.1.1.1.1.1..

### Staircase Lighting
A staircase lighting which turns on the light between 7pm and 7am, while the presence detector is triggered. Parsed State Machine:
     
    -00000000000000000000000000000000.0.4.129.19.00000000000000000000000000000000.0.4.1.19.00000000000000000000000000000000.0.4.1.7.00000000000000000000000000000000.0.4.129.7.00000000000000000000000000000000.26.2.0.1.00000000000000000000000000000000.26.2.0.0..-1.4.1.1.1.3.3.2.4.1.1.1.3.3.3.5.1.1.0.1.1.0.0.0.0.0.1.1.0.2.0.0.0.2.2.1.1.0.0.0.2.2.2.3.0.0.0.0.0..

### Hexapush switched Hexabusplug

The plug toggles when broadcasts with EID 25 and value 1 from the sourceIP are received.

    int numberOfTransitions = 2;
    eeprom_write_block(&numberOfTransitions, (void*)EE_STATEMACHINE_TRANSITIONS, 1);

    struct transition trans;
    trans.fromState = 0;
    trans.cond = 0; // condition index
    trans.eid = 1;
    trans.goodState = 1;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_BOOL;
    *(uint8_t*)&trans.value.data = HXB_FALSE;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 1;
    trans.cond = 0; // condition index
    trans.eid = 1;
    trans.goodState = 0;
    trans.badState = 1;
    trans.value.datatype = HXB_DTYPE_BOOL;
    *(uint8_t*)&trans.value.data = HXB_TRUE;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + (sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();

    // conditions
    struct condition cond;

    cond.sourceIP[0] = 0xfe;
    cond.sourceIP[1] = 0x80;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0xce;
    cond.sourceIP[9] = 0xb5;
    cond.sourceIP[10] = 0x5a;
    cond.sourceIP[11] = 0x0b;
    cond.sourceIP[12] = 0x04;
    cond.sourceIP[13] = 0xde;
    cond.sourceIP[14] = 0x00;
    cond.sourceIP[15] = 0x00;
    cond.sourceEID = 25;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 1;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS, sizeof(struct condition));
    PROCESS_PAUSE();

### Shutter control

Reacts to EIDs 24 and 25 from both remote and local switches, writes EID 23.

    int numberOfTransitions = 10;
    eeprom_write_block(&numberOfTransitions, (void*)EE_STATEMACHINE_TRANSITIONS, 1);

    struct transition trans;
    trans.fromState = 0;
    trans.cond = 0; // condition index
    trans.eid = 23;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 1;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 0;
    trans.cond = 1; // condition index
    trans.eid = 23;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 255;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + (sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 0;
    trans.cond = 2; // condition index
    trans.eid = 23;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 1;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + 2*(sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 0;
    trans.cond = 3; // condition index
    trans.eid = 23;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 255;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + 3*(sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 0;
    trans.cond = 4; // condition index
    trans.eid = 23;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 0;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + 4*(sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();
    
    trans.fromState = 0;
    trans.cond = 5; // condition index
    trans.eid = 23;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 1;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + 5*(sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 0;
    trans.cond = 6; // condition index
    trans.eid = 23;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 255;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + 6*(sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 0;
    trans.cond = 7; // condition index
    trans.eid = 23;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 1;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + 7*(sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 0;
    trans.cond = 8; // condition index
    trans.eid = 23;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 255;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + 8*(sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 0;
    trans.cond = 9; // condition index
    trans.eid = 23;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 0;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + 9*(sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();
    // conditions
    struct condition cond;

    cond.sourceIP[0] = 0xfe;
    cond.sourceIP[1] = 0x80;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x50;
    cond.sourceIP[10] = 0xc4;
    cond.sourceIP[11] = 0xff;
    cond.sourceIP[12] = 0xfe;
    cond.sourceIP[13] = 0x04;
    cond.sourceIP[14] = 0x90;
    cond.sourceIP[15] = 0x02;
    cond.sourceEID = 25;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 2;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS, sizeof(struct condition));
    PROCESS_PAUSE();

    cond.sourceIP[0] = 0xfe;
    cond.sourceIP[1] = 0x80;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x50;
    cond.sourceIP[10] = 0xc4;
    cond.sourceIP[11] = 0xff;
    cond.sourceIP[12] = 0xfe;
    cond.sourceIP[13] = 0x04;
    cond.sourceIP[14] = 0x90;
    cond.sourceIP[15] = 0x02;
    cond.sourceEID = 25;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 1;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + (sizeof(struct condition)), sizeof(struct condition));
    PROCESS_PAUSE();

    cond.sourceIP[0] = 0xfe;
    cond.sourceIP[1] = 0x80;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x50;
    cond.sourceIP[10] = 0xc4;
    cond.sourceIP[11] = 0xff;
    cond.sourceIP[12] = 0xfe;
    cond.sourceIP[13] = 0x04;
    cond.sourceIP[14] = 0x90;
    cond.sourceIP[15] = 0x02;
    cond.sourceEID = 24;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 2;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + 2*(sizeof(struct condition)), sizeof(struct condition));
    PROCESS_PAUSE();

    cond.sourceIP[0] = 0xfe;
    cond.sourceIP[1] = 0x80;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x50;
    cond.sourceIP[10] = 0xc4;
    cond.sourceIP[11] = 0xff;
    cond.sourceIP[12] = 0xfe;
    cond.sourceIP[13] = 0x04;
    cond.sourceIP[14] = 0x90;
    cond.sourceIP[15] = 0x02;
    cond.sourceEID = 24;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 1;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + 3*(sizeof(struct condition)), sizeof(struct condition));
    PROCESS_PAUSE();

    cond.sourceIP[0] = 0xfe;
    cond.sourceIP[1] = 0x80;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x50;
    cond.sourceIP[10] = 0xc4;
    cond.sourceIP[11] = 0xff;
    cond.sourceIP[12] = 0xfe;
    cond.sourceIP[13] = 0x04;
    cond.sourceIP[14] = 0x90;
    cond.sourceIP[15] = 0x02;
    cond.sourceEID = 24;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 0;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + 4*(sizeof(struct condition)), sizeof(struct condition));

    PROCESS_PAUSE();
    cond.sourceIP[0] = 0x00;
    cond.sourceIP[1] = 0x00;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x00;
    cond.sourceIP[10] = 0x00;
    cond.sourceIP[11] = 0x00;
    cond.sourceIP[12] = 0x00;
    cond.sourceIP[13] = 0x00;
    cond.sourceIP[14] = 0x00;
    cond.sourceIP[15] = 0x01;
    cond.sourceEID = 25;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 2;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + 5*(sizeof(struct condition)), sizeof(struct condition));
    PROCESS_PAUSE();

    cond.sourceIP[0] = 0x00;
    cond.sourceIP[1] = 0x00;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x00;
    cond.sourceIP[10] = 0x00;
    cond.sourceIP[11] = 0x00;
    cond.sourceIP[12] = 0x00;
    cond.sourceIP[13] = 0x00;
    cond.sourceIP[14] = 0x00;
    cond.sourceIP[15] = 0x01;
    cond.sourceEID = 25;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 1;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + 6*(sizeof(struct condition)), sizeof(struct condition));
    PROCESS_PAUSE();

    cond.sourceIP[0] = 0x00;
    cond.sourceIP[1] = 0x00;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x00;
    cond.sourceIP[10] = 0x00;
    cond.sourceIP[11] = 0x00;
    cond.sourceIP[12] = 0x00;
    cond.sourceIP[13] = 0x00;
    cond.sourceIP[14] = 0x00;
    cond.sourceIP[15] = 0x01;
    cond.sourceEID = 24;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 2;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + 7*(sizeof(struct condition)), sizeof(struct condition));
    PROCESS_PAUSE();

    cond.sourceIP[0] = 0x00;
    cond.sourceIP[1] = 0x00;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x00;
    cond.sourceIP[10] = 0x00;
    cond.sourceIP[11] = 0x00;
    cond.sourceIP[12] = 0x00;
    cond.sourceIP[13] = 0x00;
    cond.sourceIP[14] = 0x00;
    cond.sourceIP[15] = 0x01;
    cond.sourceEID = 24;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 1;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + 8*(sizeof(struct condition)), sizeof(struct condition));
    PROCESS_PAUSE();

    cond.sourceIP[0] = 0x00;
    cond.sourceIP[1] = 0x00;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x00;
    cond.sourceIP[10] = 0x00;
    cond.sourceIP[11] = 0x00;
    cond.sourceIP[12] = 0x00;
    cond.sourceIP[13] = 0x00;
    cond.sourceIP[14] = 0x00;
    cond.sourceIP[15] = 0x01;
    cond.sourceEID = 24;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 0;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + 9*(sizeof(struct condition)), sizeof(struct condition));
    PROCESS_PAUSE();

### Presence detector

Client, Server and a motion detector attached to hexapush on the same device.
Parsed State Machine:

    -00000000000000000000000000000001.24.2.0.1.00000000000000000000000000000001.24.2.0.0.00000000000000000000000000000001.26.2.0.2..-0.0.26.2.2.0.0.0.1.26.2.0.0.0.0.2.26.2.1.0.0..

Or alternatively the code:

    int numberOfTransitions = 3;
    eeprom_write_block(&numberOfTransitions, (void*)EE_STATEMACHINE_TRANSITIONS, 1);

    struct transition trans;
    trans.fromState = 0;
    trans.cond = 0; // condition index
    trans.eid = 26;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 2;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 0;
    trans.cond = 1; // condition index
    trans.eid = 26;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 0;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + (sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();

    trans.fromState = 0;
    trans.cond = 2; // condition index
    trans.eid = 26;
    trans.goodState = 0;
    trans.badState = 0;
    trans.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&trans.value.data = 1;
    eeprom_write_block(&trans, (void*)(1 + EE_STATEMACHINE_TRANSITIONS + 2*(sizeof(struct transition))), sizeof(struct transition));
    PROCESS_PAUSE();

    // conditions
    struct condition cond;

    cond.sourceIP[0] = 0x00;
    cond.sourceIP[1] = 0x00;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x00;
    cond.sourceIP[10] = 0x00;
    cond.sourceIP[11] = 0x00;
    cond.sourceIP[12] = 0x00;
    cond.sourceIP[13] = 0x00;
    cond.sourceIP[14] = 0x00;
    cond.sourceIP[15] = 0x01;
    cond.sourceEID = 24;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 1;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS, sizeof(struct condition));
    PROCESS_PAUSE();

    cond.sourceIP[0] = 0x00;
    cond.sourceIP[1] = 0x00;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x00;
    cond.sourceIP[10] = 0x00;
    cond.sourceIP[11] = 0x00;
    cond.sourceIP[12] = 0x00;
    cond.sourceIP[13] = 0x00;
    cond.sourceIP[14] = 0x00;
    cond.sourceIP[15] = 0x01;
    cond.sourceEID = 24;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 0;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + (sizeof(struct condition)), sizeof(struct condition));
    PROCESS_PAUSE();

    cond.sourceIP[0] = 0x00;
    cond.sourceIP[1] = 0x00;
    cond.sourceIP[2] = 0x00;
    cond.sourceIP[3] = 0x00;
    cond.sourceIP[4] = 0x00;
    cond.sourceIP[5] = 0x00;
    cond.sourceIP[6] = 0x00;
    cond.sourceIP[7] = 0x00;
    cond.sourceIP[8] = 0x00;
    cond.sourceIP[9] = 0x00;
    cond.sourceIP[10] = 0x00;
    cond.sourceIP[11] = 0x00;
    cond.sourceIP[12] = 0x00;
    cond.sourceIP[13] = 0x00;
    cond.sourceIP[14] = 0x00;
    cond.sourceIP[15] = 0x01;
    cond.sourceEID = 26;
    cond.op = STM_EQ;
    cond.value.datatype = HXB_DTYPE_UINT8;
    *(uint8_t*)&cond.value.data = 2;
    eeprom_write_block(&cond, (void*)EE_STATEMACHINE_CONDITIONS + 2*(sizeof(struct condition)), sizeof(struct condition));
    PROCESS_PAUSE();

