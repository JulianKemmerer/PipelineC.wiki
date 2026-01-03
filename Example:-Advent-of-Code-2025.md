**WORK IN PROGRESS**


***

This page describes a series of examples from the [Advent of Code 2025](https://adventofcode.com/) problem set. The solutions were implemented in hardware as part of the [Advent of FPGA](https://blog.janestreet.com/advent-of-fpga-challenge-2025/) challenge.

# What is PipelineC? HLS?

[Is PipelineC HLS?](https://github.com/JulianKemmerer/PipelineC/wiki/Is-this-HLS%3F) No, not yet. All the important design decisions: 'what part of design is is comb logic? what is registers? what is an FSM? what is a RAM? what is a FIFO? what is a pipeline? etc' are all described directly in PipelineC code and not decided for you by the tool.

# Building

Sim and synth see wiki page etc

# Solution Structures

pipeline, ram, fifo etc

```
Consider exploring:
Scalability: can your design handle inputs 10× or even 1000× larger?
Efficiency: push area/performance trade-offs in the hardware.
Architecture: exploit FPGA-native parallelism and pipelining you can’t do on a CPU.
Physical synthesis: try an open-source ASIC flow (e.g., TinyTapeout).
Language features: showcase unique features of your favorite HDL language to generate elegant hardware beyond what you can do in Verilog/VHDL.
```

Note valid ready latency insensitive for pipelines and RAMs used, could expand to high latency off chip DDR

# Day9

# Day5







# 





