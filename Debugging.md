## Socket debugging

### Memory consumption

The memory_debugger process periodically prints the free bytes of the SRAM of the ATMega on the UART:

    UDP sender process started
    -- MEMDBG: INIT
    MEMDBG: 2558 bytes free
    MEMDBG: process started
    IPv6 Address: fe80::50:c4ff:fe04:83f6
    .Socket online with fixed 16880 byte web content
    State machine: Received event
    state machine: Current state: 0
    Checking condition 0
    state machine: Now in state: 0
    State machine: Received event
    state machine: Current state: 0
    State machine: Received event
    state machine: Current state: 0
    MEMDBG: 2693 bytes free

The MEMDBG line will be printed every 10 seconds (configurable in hexabus_config.h). The code just calculates this [(see also)](http://www.rn-wissen.de/index.php/Speicherverbrauch_bestimmen_mit_avr-gcc):

    stack pointer - heap end = free memory.

Please note that if you do memory-expensive stuff in your code, it may still run out of memory. You can run the calculation manually like this:

    #include "mem-debug.h"
    void print_mem_usage(void) {
      PRINTF("MEMDBG: %d bytes free\r\n", 
        get_current_free_bytes());
    }

