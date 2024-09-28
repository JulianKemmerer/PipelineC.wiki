WIP


***

This page describes creating a System on Chip (SoC) that is capable of computing the [Fast Fourier Transform](https://en.wikipedia.org/wiki/Cooley%E2%80%93Tukey_FFT_algorithm) (FFT) of an input signal.

The target platform for this design is the [Digilent Arty FPGA dev board](https://github.com/JulianKemmerer/PipelineC/wiki/Arty-Board-Examples):
* The input signal is audio from an [I2S PMOD](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-I2S-Audio).
* The output is a [VGA PMOD](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-VGA-Graphics) based live display of the signal's frequency spectrum and time-domain samples.
* Compute is done primarily by:
  * a [RISC-V CPU](https://github.com/JulianKemmerer/PipelineC/wiki/RISC-V)
  * custom hardware accelerators 


TODO OVERVIEW BLOCK DIAGRAM


# CPU Summary
Include just CPU part of diagram?

* Multi Cycle Design: ~2~N clocks per instruction
  * Reg-to-Reg operations take 2 cycles.
  * Long math operations, ex. division take several cycles.
  * BRAM access takes 2 cycles.
  * AXI access takes variable amount of time.

# Input Samples
* Summarize how input audio works, cpu interface

# Output Display
* Summarize how VGA output works, cpu interface, functions for drawing

# FFT Algorithm
* Algorithm overview, Bit reverse order, omega exp values, butterfly loop mult, add, sub


## Floating Point
* First version is float
* link to original example from web?
* How to switch code, results in sec per frame?

## Fixed Point
* then switched to fixed
* How to switch code, results in frame per sec?


