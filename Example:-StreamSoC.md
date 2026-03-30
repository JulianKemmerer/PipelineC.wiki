**WORK IN PROGRESS**


***

This page describes a RISCV SoC that extends the FFT SoC design TODO link. is first attempt at SoC in pipelinec.

TODO bullet point list / table of contents links

TODO discord link at top + link to getting started
                              
add links from FFT soc page (and riscv page), and camera page to new StreamSoC page
top of writeup is hardware image with pmods and dev boards and monitor

# Intro

Why PipelineC? because am author of pipelinec AND...software C -> hardware easier.
Goal started with doing RTL design easier, and RTL design rarely sits alone without a companion CPU anymore
who what when where why
add note to pipelinec section about why C specifically? could be any other software lang is fine, C is simple start
is about pipelines, state machines, clock domain crossings, system buses AXI etc

RISCV CPU with custom dataflow accelerator hardware all created with PipelineC
with demo of audio and video stream processing

intro link to core CPU riscv example, FFT soc example, then video pipelines

add empty stream soc diagram without dataflow modules

## StreamSoc
RISCV cpu and network of dataflow elements mean to process streaming data
basic cpu summary, stages, memory map CSRs, shared resource bus DDR3, point to fft soc

list types of possible dataflow nodes, ex. CPU could be one, memory access, DSP, use demo as Examples. DVP input is also node

show 

TODO how was simulation done?

TODO structure of stream_soc/ dir  w hardware/software device directory style
      include cmds how to build software and hardware
      mention how top level io is done, board.h files 
    
Mention ex. how to memory map LED
 use as example throughout?
    
section on using raw hdl/ip
   also good to mention output is vhdl



# Software Prototype
Direct stream of data into memory (typically shared DDR3, could be local BRAM too)
Proove out algorithm slowly in Desktop software, then into embedded CPU, then
can incrementally move parts into hardware
all c

# Hardware Dataflow
take advantage of FPGA for what intended, low latnecy high throughput data streams
PipelineC autopipeling 
extendable across dev boards



# Applications

## FFT Visualizer and Video Feedback Experiment
link to VIDEO PIPELINE work Example: Video Pipeline
LINK TO CAMERA demo too
is FFT SoC plus camera input added to dataflow
with pico-ice ice40 dev board too just for fun all in pipelinec

This is hobby, fun audio visualizer and trying for video feedback visuals
love comp arch, want to help other people achieve their designs, learn new algorithms and hardware realizations

TODO show resource utilization in artix 7?breakdown by module?

# Other Applications
Mention wireguard project crypto dataflow

https://github.com/JulianKemmerer/PipelineC/wiki/Example:-ChaCha20%E2%80%90Poly1305-for-WireGuard


# Future work

improved core cpu design: better mmio logic addr decode etc, is critical path for cpu

improve any components
        better 2d gpu?
        more video blocks
        better FFT or sqrt

make mgmt run linux? work with litex?


best way to scale to large programmable dataflow network to large flexible networks is via on chip network (NoC)



