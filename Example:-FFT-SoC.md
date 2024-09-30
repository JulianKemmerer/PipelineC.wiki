WIP


***

_First off, a big thanks to [Discord](https://discord.gg/9sWgH8gARY) user `Dutra_CGI`[(blog)](https://popolog.me/) for helping with all the practical FFT implementation advice and bug fixes to get things going._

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

The RISC-V CPU used in this design is based off of previous work shown [here](https://github.com/JulianKemmerer/PipelineC/wiki/RISC-V).

TODO top level file
stages info
memory map file

include links to code

* Multi Cycle Design: ~2-N clocks per instruction
  * Reg-to-Reg operations take 2 cycles.
    * TODO what stages in which cycles?
  * Long math operations, ex. division take several cycles depending on CPU clock.
  * Data Memory RAM block ram access takes 2 cycles.
    * TODO what stages in which cycles?
  * Data Memory AXI access takes variable amounts of time.

## Shared Resource Bus Summary
* AXI like used for i2s samples and frame buffer access to ddr memory
* TODO link to srb docs page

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
