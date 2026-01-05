**WORK IN PROGRESS**


***

This page describes a series of examples from the [Advent of Code 2025](https://adventofcode.com/) problem set. The solutions were implemented in hardware as part of the [Advent of FPGA 2025](https://blog.janestreet.com/advent-of-fpga-challenge-2025/) challenge.

# What is PipelineC? HLS?

[Is PipelineC HLS?](https://github.com/JulianKemmerer/PipelineC/wiki/Is-this-HLS%3F) No, not yet. All the important design decisions: 'what part of design is is comb logic? what is registers? what is an FSM? what is a RAM? what is a FIFO? what is a pipeline?' etc are all RTL-like and described directly in PipelineC code, not decided for you by the compiler. The automatic pipelining the compiler can do is conceptually similar to retiming that synthesis tools can do already.

# Building

Tools used:
```
Xilinx Vivado (synthesis, 2023.2, 7 Series)
Yosys+nextpnr (synthesis, Lattice ECP5)
GHDL+cocotb (simulation)
```

PipelineC is used to run synthesis and simulation. Instructions for setting up tools to work with PipelineC can be found [here](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool). In short, clone the PipelineC repo and have [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build) and/or Vivado executables in your PATH. Compile [examples/aof25](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/aof25) files from within the PipelineC directory:

Simulation can be run like so:

```
PipelineC$ ./src/pipelinec examples/aof25/dayN.c --sim --comb --cocotb --ghdl
```

Synthesis (for autopipelining) can be run like so:

```
PipelineC$ ./src/pipelinec examples/aof25/dayN.c
```

# Solution Structures

Each `.c` file in [examples/aof25](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/aof25) can be simulated and synthesized.

Simulation is done via...
cocotb pass/fail not used
can remove `--comb` arg to allow autopipeline then sim


Synthesis is done via...


synthesizable testbench setup to run the example small version of problem show on advent of code problem page.
printfs used to output final value for human to read.

pragma set PART selects synth tool
preprocessor parameters
set clock rate
design sizing/throughput constants
struct types as needed
comb logic functions
input 'process'
one or more fsms/pipelines/rams
pipeline, ram, fifo etc

```
Consider exploring:
Scalability: can your design handle inputs 10× or even 1000× larger?
Efficiency: push area/performance trade-offs in the hardware.
Architecture: exploit FPGA-native parallelism and pipelining you can’t do on a CPU.
Language features: showcase unique features of your favorite HDL language to generate elegant hardware beyond what you can do in Verilog/VHDL.
```

Note valid ready latency insensitive for pipelines and RAMs used, could expand to high latency off chip DDR

# Day7




# Day3? Day9?







# 





