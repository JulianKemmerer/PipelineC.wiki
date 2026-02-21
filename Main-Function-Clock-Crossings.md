# Intro

Each PipelineC function is a single clock domain.

If moving data between functions of the same clock domain (not a clock crossing) then [shared global wires](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables) should be used. Such globally wired connections can be used for [composing structure outside of normal hierarchical function calls/nesting of modules](https://github.com/JulianKemmerer/PipelineC/wiki/Modules,-Hierarchy,-Composability).

![clockcrossdiagram](https://imgur.com/EEhE88N.png)

# Async FIFOs: The Most Common CDC

Helper macros from [global_fifo.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/global_fifo.h) are the preferred way of creating the most common form of clock crossing: async FIFOs. Built on top of that, the most simple syntax comes from using [`stream` type](https://github.com/JulianKemmerer/PipelineC/wiki/Streams-and-Handshakes) macros from the [stream/stream.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/stream/stream.h) header to create a FIFO that exposes a globally visible valid-ready interface:

```c
#include "global_fifo.h"
// #define GLOBAL_STREAM_FIFO(data_t, name, DEPTH)

// Ex. 
DECL_STREAM_TYPE(uint8_t)
GLOBAL_STREAM_FIFO(uint8_t, my_fifo, 16)
// Defines the following global interface:

stream(uint8_t) my_fifo_in; // Input to FIFO
uint1_t my_fifo_in_ready; // Output from FIFO
stream(uint8_t) my_fifo_out; // Output from FIFO
uint1_t my_fifo_out_ready; // Input to FIFO
```

# Turning Off Clock Crossing Functionality/Checks

The `ASYNC_WIRE` [pragma](https://github.com/JulianKemmerer/PipelineC/wiki/Pragmas) can be used to turn off clock domain crossing checks/inferred buffers, forcing a direct wire between the two domains.

***

# All Clock Domain Crossing Variants

The below clock crossing methods use special `<name>_READ_#` `<name>_WRITE_#` functions that include the number of elements to read or write and are prepended with the name of the FIFO's global variable. These are the lowest level of clock crossing functionality built into PipelineC. The `GLOBAL_FIFO` and `GLOBAL_FIFO_WIDTH_DEPTH` macros from  [global_fifo.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/global_fifo.h) are the preferred way of accessing the required `READ` and `WRITE` functions:

```c
#include "global_fifo.h"
// GLOBAL_FIFO is one element wide typical version
// #define GLOBAL_FIFO(data_t, name, DEPTH) GLOBAL_FIFO_WIDTH_DEPTH(data_t, name, 1, DEPTH)

// Ex. 
GLOBAL_FIFO_WIDTH_DEPTH(uint8_t, my_fifo, 2, 16)
// Defines the following functions

typedef struct my_fifo_write_t
{
  uint1_t ready;
}my_fifo_write_t;
my_fifo_write_t my_fifo_WRITE_2(uint8_t write_data[2], uint1_t write_enable);

typedef struct my_fifo_read_t
{
  uint8_t data[2];
  uint1_t valid;
}my_fifo_read_t;
my_fifo_read_t my_fifo_READ_2(uint1_t read_enable);
```

# Flow Controlled Clock Crossings / I.e. ASYNC FIFOs

Data can be moved between arbitrary clock domains at arbitrary rates with async FIFO buffers.

Ex. any clock domain to any other
```C
uint32_t async_fifo[FIFO_DEPTH]; // Specify type and depth of fifo, depth rounded as needed to accommodate read and write sizes
uint32_t[2] data, uint1_t read_valid = async_fifo_READ_2(uint1_t read_enable); // Any? read size is allowed, ex. 2
uint1_t write_ready = async_fifo_WRITE_4(uint32_t data[4], uint1_t write_enable); // Any? write size is allowed, ex. 4
```

_At the moment only equal read and write sizes are supported!_

These crossings are not `volatile` since they are valid during each cycle / do not insert zeros into data stream (read and write clock domains are independent).

# Unidirectional crossings / no flow control / minimal buffering - Experimental/Old

When moving data between two different clock domains, the ratio between the two domains must be taken into account.

Ex. Consider two functions:
1. slow() - running at 100 MHz
2. fast() running R times the rate of slow(), ex. R=3 fast running at 300 MHz

![sim](https://i.imgur.com/KeIamVB.png)

In the above image 2 values are streamed in the fast domain, operated on in parallel (ex. squared, single cycle) in the slow domain, and streamed in order back to the fast domain. (see example code at the bottom of this page).

These clock crossings are unidirectional and are described by a global variable, a READ function, and a WRITE function. This example shows sending data both directions from fast to slow and vice versa.

Ex. slow to fast
```C
volatile uint32_t slow_to_fast;
uint32_t slow_to_fast_READ();
void slow_to_fast_WRITE(uint32_t data[R]);
```
Ex. fast to slow
```C
volatile uint32_t fast_to_slow;
uint32_t[R] fast_to_slow_READ();
void fast_to_slow_WRITE(uint32_t data);
```

Pseudo code showing both funcs:
```C
fast()
{
  // Write a data into slow
  fast_to_slow_WRITE(uint32_t single_data);
  // Read a data from slow
  uint32_t single_data = slow_to_fast_READ();
}

slow()
{
  // Write R datas into fast
  slow_to_fast_WRITE(uint32_t datas[R]);
  // Read R datas from fast
  uint32_t[R] datas = fast_to_slow_READ();
}
```

In the `fast()` domain, only single units of data, `uint32_t` are used. In the slow domain, `R` times much more bandwidth is needed and thus the `slow()` domain functions use `uint32_t[R]` arrays of data. The elements of these arrays cross to and from the `fast()` domain as single units of data.

## Volatile Clock Crossings - Experimental/Old
Above, the global variable representing the clock crossing is defined as `volatile` because the clock crossing is between two different clocks and some buffering inserting `volatile` zeros are inserted. R can be rounded to the next nearest integer (rounded down or up depending on clock cross direction, non integer ratios, etc). For example, slow@100Mhz, fast@120Mhz, R=1.2. R could be rounded to 1 or 2 for moving data in/out of the domains without a bandwidth reduction.

## Wires / Non-Volatile Clock Crossings
These shouldn't really be thought of as clock crossings since non volatile here means that the clocks are synchronous (specifically same freq for now, R=1 only). Such 'crossings' can really be thought of as arbitrary direct connection wires between functions. These can be used for exposing connections to/from modules with globally visible ports/wires. **For most use cases using shared [Global Variable Wires](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables) is easier than 'defining a clock crossing that doesnt cross clocks'.**

# C Syntax

The above examples are pseudo code. C doesn't support returning arrays so the actual implementation of this involves a bit of ugly [code generation](https://github.com/JulianKemmerer/PipelineC/wiki/Automatically-Generated-Functionality). 

## Example 1, flow controlled async fifo crossing

![asyncfifo](https://i.imgur.com/3j8trQN.png)

See [examples/async_clock_crossing.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/async_clock_crossing.c).

## Example 2, integer ratio volatile crossing - Experimental/Old

See [examples/clock_crossing.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/clock_crossing.c).
