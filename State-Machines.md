Switching rules on the Hexabus Devices will rely on state machines for execution. This page should act as a collection of thoughts on the design / implementation of these.

#### Simple relay switch based on incoming values
The following example implements a simple switch, that changes the state of the relay, when a broadcast with source EID 1 and value (UINT8) 10 is received.

_Note: An IP with all bits set to 0 indicates, that we don't care for the IP of the broadcaster_

    /* Definition of an actual state machine. Simple relay-Trigger */
	condTable = malloc(sizeof(struct condition));
	transTable = malloc(transLength*sizeof(struct transition));
	struct hxb_value wData;
	wData.datatype = HXB_DTYPE_BOOL;
	wData.int8 = HXB_FALSE;

	uint8_t a = 0;
	for(a = 0;a < 16;a++) {
		condTable[0].sourceIP[a] = 0;
	}
	condTable[0].sourceEID = 1;
	condTable[0].op = eq;
	condTable[0].value.datatype = HXB_DTYPE_UINT8;
	condTable[0].value.int8 = 10;

	transTable[0].fromState = 0;
	transTable[0].cond = 0;
	transTable[0].eid = 1;
	memcpy(&(transTable[0].data), &wData, sizeof(struct hxb_value));
	transTable[0].goodState = 1;
	transTable[0].badState = 0;
	transTable[1].fromState = 1;
	transTable[1].cond = 0;
	transTable[1].eid = 1;
	wData.int8 = HXB_TRUE;
	memcpy(&(transTable[1].data), &wData, sizeof(struct hxb_value));
	transTable[1].goodState = 0;
	transTable[1].badState = 1;
	/*----------------------------------------*/



TODOs and general collection of ideas:

 
* time based transitions: todo: comparator for datetime
* transitions based on variables instead of simple constants
* protocol for transmission of state machine descriptions. Ideas: New Hexabus packet, HTTP (JSON), Own protocol, ...
![whiteboard notes of discussion about state machines](images/statemachine-whiteboardshot.jpg)