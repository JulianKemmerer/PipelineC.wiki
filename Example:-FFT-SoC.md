WIP


***

_First off, a big thanks to [Discord](https://discord.gg/9sWgH8gARY) user `Dutra_CGI`[(blog)](https://popolog.me/) for helping with all the practical FFT implementation advice and bug fixes to get things going._

TODO image of monitor spectrum and waveform output

This page describes creating a [System on Chip](https://en.wikipedia.org/wiki/System_on_a_chip) (SoC) that is capable of computing the [Fast Fourier Transform](https://en.wikipedia.org/wiki/Cooley%E2%80%93Tukey_FFT_algorithm) (FFT) of an input signal.

The target platform for this design is a [Digilent Arty FPGA dev board](https://github.com/JulianKemmerer/PipelineC/wiki/Arty-Board-Examples):
* The input signal is audio from an [I2S PMOD](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-I2S-Audio).
* The output is a [VGA PMOD](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-VGA-Graphics) based live display of the signal's frequency spectrum and time-domain samples.
* Compute is done primarily by:
  * a [RISC-V CPU](https://github.com/JulianKemmerer/PipelineC/wiki/RISC-V)
  * custom hardware accelerators 


![overview diagram](https://imgur.com/URrzDzw.png)

TODO update image?


# CPU Summary

![cpu part of overview digram](https://imgur.com/g2LAHKe.png)

The RISC-V CPU used in this design is based off of previous work shown [here](https://github.com/JulianKemmerer/PipelineC/wiki/RISC-V). In this case the CPU is not pipelined, is a finite state machine with one instruction in flight at a time. The top level `.c` file for this FSM based design is [fsm_risc-v.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/fsm_risc-v.c).

As seen in the diagram above, the CPU has the following states [defined in code](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/fsm_risc-v.c#L318):
```
FETCH_START
FETCH_END / DECODE / REG_READ_START
REG_READ_END / EXECUTE_START
EXECUTE_END
MEMORY_START
MEMORY_END
NEXT_PC / WRITE_BACK
```

* Multi Cycle Design: ~3-N clocks per instruction
* All instructions make use of the FETCH, DECODE, EXECUTE, WRITE_BACK stages.  
* Can pass through multiple FSM states in a single cycle.
  * Red lines in diagram represent single cycle register delays.
  * For example: The path from register file output, to and from memory mapped registers, and finally through the next PC/write back logic can occur in a single cycle.
* Long math operations, ex. division, take several cycles depending on CPU clock rate requiring extra pipelining.
* Data Memory RAM block ram access takes an extra clock cycle.
* Data Memory RAM AXI access takes variable amounts of time.

The memory map connecting data memory reads and write to peripherals can be found [here](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/fsm_risc-v.c#L60). PipelineC provided hooks for working with busses like AXI come from the use of the `Shared Resource Bus` library.


## Shared Resource Bus Summary
![axi like shared resource bus](https://imgur.com/xxJlLcb.png)

The arbitration of `managers (M) / 'hosts'` making requests to and receiving responses from `subordinates (S) / 'devices'` is common in SoC design. PipelineC's [Shared Resource Bus](https://github.com/JulianKemmerer/PipelineC/wiki/Shared-Resource-Bus) provides the handshaking based infrastructure for connecting multiple hosts and devices.

In this design I2S, VGA, and the CPU act as hosts making requests to read and write the shared off chip DDR memory. For example, the CPU connects to the AXI bus for the Xilinx DDR controller `axi_xil_mem` [here in the memory map](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/fsm_risc-v.c#L130).

# Input Samples
* Summarize how input audio works, cpu interface, include links to code
* I2S "PHY"
* AXI DDR interface shared resource bus
* Include extra discord link to #projects thread for DDR

# Output Display
* Summarize how VGA output works, cpu interface, functions for drawing, include links to code
* Chasing beam side reading AXI DDR interface shared resource bus
* Write side from CPU AXI DDR interface shared resource bus

# FFT Algorithm
* Algorithm overview, Bit reverse order, omega exp values, butterfly loop mult, add, sub, include links to code


## Floating Point
* First version is float
* link to original example from web?
* How to switch code, results in sec per frame?

## Fixed Point
* then switched to fixed
* How to switch code, results in frame per sec?

## Custom Hardware Accelerators

### Data via CPU Memory Mapped Registers
* TODO just compute pipeline with CPU managing data movement through regs

### Data via Direct Memory Access
* TODO custom hardware managing data movement and doing compute
