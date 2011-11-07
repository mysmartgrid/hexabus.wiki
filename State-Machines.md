Switching rules on the Hexabus Devices will rely on state machines for execution. This page should act as a collection of thoughts on the design / implementation of these.

TODOs and general collection of ideas:

 
* time based transitions
* transitions based on variables instead of simple constants
* function handling: "fix" coded functions vs. "self" coded functions. Example scenario: A packet, indicating that an endpoint should be given a certain value is received. How is the writing process implemented?
* protocol for transmission of state machine descriptions. Ideas: New Hexabus packet, HTTP (JSON), Own protocol, ...
* local events and messages (example: temperature sensor). Possible solution: event for incoming data, not only network data
* more sender information in conditions. otherwise multiple dependencies are indistinguishable
![whiteboard notes of discussion about state machines](images/statemachine-whiteboardshot.jpg)