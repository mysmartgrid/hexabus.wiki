*This page is a brain dump from the early protocol development phase!*

## Endpoint
* ID
* Value

Each endpoint offers a certain predefined functionality, either a value which can be queried and/or written. The endpoint 00 is a special endpoint: when queried, it responds with a 32bit array. The bits in this array correspond to endpoint supported by the device. If more than 31 features are required, the endpoint 32 can be used to query the next 32 endpoints and so on.

Caveat: It is desired to group endpoints that are related close to each other so that a group of 32 endpoints can be queried easily. The groups starting with ids 00 and 32 are reserved.

## Operations

Endpoints can/must support the following operations:

* Query: The endpoint is requested to provide information (temperature reading)
* Info: The endpoint provides information. This can be a reply to a query or a spontaneous action.
* Write: The endpoint is requested to set its value to the provided value.
* Error: Something went wrong.

All these messages can be sent to a unicast or multicast address. Queries to the multicast address should be answered by all devices (random backoff). A device can transmit its readings periodically and should use "multicast info" for this. Direct Queries/Writes are sent to unicast addresses of the devices.

## Header Fields

Confirm/No Confirm: If set, the operation must be acknowledged. For a write operation, the acknowledgement should be an Info, for Queries, the Flag is ignored because they require an answer anyway.

Error Messages are not confirmed.
