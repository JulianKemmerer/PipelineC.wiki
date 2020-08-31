
_Right now only parts of this are actually implemented._ See [Arty Board](https://github.com/JulianKemmerer/PipelineC/wiki/Arty-Board-Examples) and [AWS example](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/aws-fpga-dma/aws_fpga_dma.c) for most recent working code.

Each PipelineC function is a single clock domain. So crossing between clock domains equates to moving data into and out of main functions.

Ex. Consider two functions:
1. slow() - running at 100 Mhz
2. fast() running R times the rate of slow(), ex. R=3 fast running at 300 MHz

# Unidirectional crossings / no flow control / minimal buffering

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

In the 'fast()' domain, only single units of data, uint32_t are used. In the slow domain, R times much more bandwidth is needed and thus the 'slow()' domain functions use uint32_t[R] arrays of data. The elements of these arrays cross to and from the 'fast()' domain as single units of data.

## Volatile Clock Crossings
Above, the global variable representing the clock crossing is defined as 'volatile' because the clock crossing is between two different clocks. R is rounded to the next nearest integer. For example, slow@100Mhz, fast@120Mhz, R=1.2. R is rounded to 2 and 'volatile' zeros are inserted into the clock crossing data as needed.

## Non-Volatile Clock Crossings
These shouldn't really be thought of as clock crossings since non volatile here means that the clocks are synchronous (specifically same freq for now, R=1 only). Such 'crossings' can really be thought of as arbitrary direct connections between main functions. These are required for doing back pressure / flow control since single functions are feed forward only - backwards datapaths need to be crossed out and back in.

# Flow Controlled Clock Crossings / I.e. ASYNC FIFOs

Data can be moved between arbitrary clock domains at arbitrary rates with async FIFO buffers.

Ex. any clock domain to any other
```C
volatile uint32_t async_fifo[FIFO_DEPTH]; // Specify type and depth of fifo, depth rounded as needed to accommodate read and write sizes
uint32_t[3] data, uint1_t read_valid = async_fifo_READ_3(uint1_t read_enable); // Any read size is allowed, ex. 3
uint1_t write_ready = async_fifo_WRITE_5(uint32_t data[5], uint1_t write_enable); // Any write size is allowed, ex. 5
```

# C Syntax
The above example are pseduo code. C doesn't support returning arrays so the actual implementation of this involves a bit of ugly code generation. See examples mentioned at the top of this page.