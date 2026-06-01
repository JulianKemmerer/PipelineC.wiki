<img alt="streamsoc av demo diagram" src="https://github.com/user-attachments/assets/05052359-b63c-44d3-8ab5-ecabf34106b9" />

This page describes StreamSoC - a System on Chip (SoC) implemented in FPGA, focused on streaming data processing, and built using the PipelineC hardware description language. This first demonstration design is built from smaller examples that also have their own (now several years old) documentation like: [blinking LEDs](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Blink-LEDs), [VGA graphics](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-VGA-Graphics), and [using an AXI DDR3 IP core](https://github.com/JulianKemmerer/PipelineC/wiki/Example%3A-DDR3-Memory-Buffer-UART-Loopback/). This StreamSoC design extends the [FFT SoC](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-FFT-SoC) with basic [video signal processing](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Video-Pipelines) using a [camera as input](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Camera), and [audio](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-I2S-Audio) streamed between two dev boards over [Ethernet](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Ethernet).
The design serves as both a fun demo and as a reference architecture for building your own streaming dataflow SoC in PipelineC.

Contents:
- [Why PipelineC?](#why-pipelinec)
- [StreamSoC: Overview](#streamsoc-overview)
  - [Dataflow Nodes](#dataflow-nodes)
  - [Software Prototyping](#software-prototyping)
  - [Hardware Acceleration](#hardware-acceleration)
- [Application Example: FFT Visualizer and Video Feedback Experiment](#application-example-fft-visualizer-and-video-feedback-experiment)
  - [DDR3 Memory](#ddr3-memory)
  - [Camera Input](#camera-input)
  - [Video Pipeline](#video-pipeline)
  - [pico-ice Audio -> Ethernet](#pico-ice-audio---ethernet)
  - [Ethernet Input](#ethernet-input)
  - [Audio Pipeline](#audio-pipeline)
    - [FFT and Power Spectrum](#fft-and-power-spectrum)
  - [Drawing Accelerator](#drawing-accelerator)
  - [VGA Output](#vga-output)
  - [Management CPU](#management-cpu)
  - [FPGA Implementation](#fpga-implementation)
- [Other Applications](#other-applications)
- [Future Work](#future-work)
- [StreamSoC: User Guide](#streamsoc-user-guide)
  - [Directory Structure](#directory-structure)
  - [The Management CPU](#the-management-cpu)
  - [Memory Space](#memory-space)
  - [Memory Mapped Peripherals](#memory-mapped-peripherals)
    - [Registers](#registers)
    - [Block RAM](#block-ram)
    - [Shared Resource Busses (AXI-like)](#shared-resource-busses-axi-like)
  - [Dataflow Devices](#dataflow-devices)
  - [Using Raw HDL / IP](#using-raw-hdl--ip)
  - [Build Flow](#build-flow)
    - [Building Software](#building-software)
    - [Building Hardware](#building-hardware)
      - [Board Files and Top-Level IO](#board-files-and-top-level-io)
      - [Dev Board Migration](#dev-board-migration)

Questions? Comments? Stop by the [PipelineC Discord](https://discord.gg/9sWgH8gARY) to chat. Always happy to help!

New to PipelineC? Start with [Getting Started / Dev Board Setup](https://github.com/JulianKemmerer/PipelineC/wiki/Dev-Board-Setup).

---

# Why PipelineC?

PipelineC is a C-like hardware description language that adds some high level synthesis (HLS)-like features. Namely automatic pipelining of combinatorial logic. [Is PipelineC HLS?](https://github.com/JulianKemmerer/PipelineC/wiki/Is-this-HLS%3F)
Pipelining is not the only reason for choosing to use PipelineC: To start, I am the PipelineC tool author so there is purely a fun aspect to using the tool for this.
But from an outside perspective these features were very helpful:

* Software prototyping of hardware: shared data types and functions between software and hardware
* Easy memory mapping of registers, just adding a field to a shared struct
* Global point to point wires make composing the system on chip top level convenient
* Support for creating AXI-like system memory bus topologies for sharing devices
* Multiple clock domain aware/checked, built in async FIFOs are typical CDC
* Support for launching simulations, can use printf for debugging even
* Automatic pipelining that is helpful for math-y datapath design, DSP etc.

Custom hardware rarely sits alone without a companion CPU anymore so it's a huge benefit to have a language that can be compiled to run in software on the CPU and also be used to describe hardware.
It's not about C. C is the initial target because it is simple and familiar to both software and hardware folks.
([PipelineC++?](https://github.com/JulianKemmerer/PipelineC/discussions/32), [PYpeline](https://github.com/JulianKemmerer/PipelineC/blob/master/docs/PY_TO_LOGIC_DESIGN.md)?, PipelineSV? next?). The core idea applies to almost any language:
Pure functions describe combinatorial logic dataflow graphs, stateful 'static' local variables are registers, and invoking a function is instantiating a module. Reach out if interested in discussing language design choices and future directions.


# StreamSoC: Overview

StreamSoC is a small CPU surrounded by peripheral hardware dataflow nodes designed to process streaming data. 
The CPU acts as management orchestrating data movement, issuing control signals, and running any algorithm that hasn't yet been moved into a hardware accelerator.

What happens if you ask an LLM for a generic StreamSoC diagram? Perfectly generic.
<img alt="generic streamsoc" src="https://github.com/user-attachments/assets/de10907b-ec9f-49ae-8b86-0e5576086163" />


## Dataflow Nodes

A StreamSoC dataflow network is made up of nodes that each consume and/or produce streams of data. For ex.:

- CPUs: ex. the small management core; reads/writes to other nodes via memory-mapped registers, or over an AXI-lite like shared resource bus.
- Memory access nodes: direct DMA-style writers and readers using AXI-lite like shared resource bus (ex. shared DDR3).
- Compute pipeline nodes: often based on purely combinatorial autopipelined compute blocks (DSP ex., the FFT butterfly pipeline, power spectrum `sqrt(I^2+Q^2)` unit, video transform blocks ex. crop, scale, position-in-frame-buffer).
- I/O source/sink nodes: hardware interfaces that produce or consume streams (ex. DVP camera input, I2S audio input, VGA output, Ethernet MAC).

Currently the flow of data between these nodes is fully configurable: it is just more PipelineC HDL connecting wires between modules.
A new algorithm can be prototyped in software on the CPU first, then incrementally moved into reconfigurable hardware.


## Software Prototyping

StreamSoC designs benefit from following a workflow that is hopefully already familiar to many:

1. Desktop prototype: 
   Write and validate the algorithm in any software language. C is an easy choice given eventually moving to PipelineC, but Python is also popular.
   Generate test inputs, run software prototypes, debug results, etc before touching any hardware.

2. Embedded C:
   Create a 'plain C' version of the algorithm that can be compiled for the baremetal management CPU.
   The StreamSoC CPU with its memory mapped connection to shared DDR3 memory (or registers, BRAMs, etc) makes a good staging area for preparing data to move to/from hardware accelerated dataflow nodes.
   At this point the algorithm is expected to be working correctly on device, just too slowly.

3. Incremental hardware acceleration:
   Using types and functions shared with the embedded C software version, portions of the algorithm can easily be moved piece by piece into hardware described in PipelineC.
   It is typical to make a bit accurate software model of that hardware that can be 'simulated' by just running a C program.
   Can verify and test incrementally, adjusting to finding new bottlenecks in the implementation.
   

## Hardware Acceleration

Hardware acceleration can cover a large spectrum of throughput and latency performance which often stems from how data is required to move through the system. 

The goal is to take advantage of what FPGA/ASIC custom hardware is intended for: low latency / high throughput data streams. PipelineC's autopipelining often helps meet these requirements.


### CPU Memory Mapped Registers

![reg comb logic reg](https://github.com/user-attachments/assets/7c37a01d-d933-42e2-b148-8fc0e3b5d8b5)

Taking a pure C function and putting that comb. logic between two registers is the simplest way of moving some functionality into hardware. The CPU writes an input into a register and then reads the output one or more cycles later. 

It requires at least one clock cycle for the data to be available at the output register. That is, the combinatorial delay of the logic must fit into one clock cycle of time. If more time is required it is possible to instruct timing analysis tools to allow for a multi-cycle path. However, an alternative is to use PipelineC's autopipelining to convert the comb. logic into a pipeline of some number of stages to meet the timing requirement. This pipeline can come with flow control signals (also exposed via CPU memory mapped registers, not shown in diagram) allowing the CPU to async issue back to back inputs into the pipeline, and later receive back to back outputs from the pipeline.

<img width="1080" alt="pipeline diagram" src="https://github.com/user-attachments/assets/ec74cd1c-ab97-4f9a-b182-f28eb57d4559" />

Note that movement of data through these memory mapped registers is limited to the CPU clock rate * 32bit wide bus total bandwidth at theoretical maximum. Relying on the CPU to rapidly move data in and out of these registers as a method of data transfer is unlikely to be high performing (i.e. don't want to do a memory bound computation via this style).


### CPU Shared RAMs

A next common practice is to dedicate some chunk of RAM local to the accelerator for inputs and outputs. Ex. CPU writes input data into processing element RAM, then 'hits go', accelerator uses RAM to do some compute, putting result in shared RAM to read out by CPU when 'done' is signaled.

The shared RAM can take the form of FPGA block RAMs directly (maybe even as part of a FIFO) or by having a system memory bus to talk to a RAM (ex. AXI). See later sections describing 'shared resource busses'.

<img width="1080" alt="shared rams diagram" src="https://github.com/user-attachments/assets/1063c8ff-5c62-497c-a8bd-96e42eb28f60" />

Again, applications should not rely on the limited memory bandwidth between the slow MGMT CPU and the RAMs, is better for compute bound jobs that do not require lots of data movement through CPU.


### Accelerator Direct Memory Access

As opposed to the management CPU first moving data into some memory local to the accelerator processing element block, why not just have the block able to directly access the CPU's memory? The CPU can simply pass a pointer to the accelerator for where to get inputs and put outputs. The hardware can manage the DMA of its own data without involving the CPU. 'Shared resource busses' are one way of sharing access to a resource like a RAM, see later sections. Blocks can use this shared memory to communicate, similar to with the CPU, pointers to locations in the shared memory can be passed from block to block instead of moving the actual data.

<img width="1080" alt="shared dma mem diagram" src="https://github.com/user-attachments/assets/90ca3d8d-4c17-4f61-8b3b-b8670c632467" />

Unlike above, it is not the limited slow CPU memory bus being used to exchanged data with the processing elements (assuming the data already exists in CPU memory somehow). Instead the blocks can directly access the same shared memory, only limited by memory controller arbitration and underlying memory bandwidth.


### Chaining Accelerator Dataflow Blocks

Finally, most efficient is to never require data to be moved through a shared memory at all. For example: instead of sending some input stream of data into a shared memory, and then reading that data stream out of memory later for processing, just send the stream of data directly to the hardware processing element. Similarly, instead of having blocks exchange data via shared memory, simply interconnect the blocks to stream data to each other directly. 

In PipelineC this custom dataflow network wiring is just more plain HDL - connecting some streaming interfaces. Built-in valid-ready handshaking and clock domain crossing FIFOs make stiching things together easy.

<img width="1080" alt="generic dataflow network" src="https://github.com/user-attachments/assets/d54e60d7-8da3-4940-b380-ebff6ba13ca3" />

This point to point wiring of blocks directly together allows for the highest possible data movement throughput with on chip streaming busses able to transfer huge amounts of data.


# Application Example: FFT Visualizer and Video Feedback Experiment

<img width="1080" alt="streamsoc av demo diagram" src="https://github.com/user-attachments/assets/05052359-b63c-44d3-8ab5-ecabf34106b9" />

Demo Video:

[![streamsoc dev board setup video](https://img.youtube.com/vi/dzF3okigyog/0.jpg)](https://www.youtube.com/watch?v=dzF3okigyog)

The first demo for StreamSoC is an audio spectrum visualizer and camera video feedback experiment. A hobby project that runs in my basement studio for fun. But aside from being fun eye-candy, the demo of real-time stream processing in custom hardware has some interesting technical aspects:

A core part of the SoC is sharing the Arty dev board's DDR3 memory among multiple places in the design. A camera PMOD provides an input video stream that is processed and ultimately written into a frame buffer in DDR3. Audio samples received over Ethernet (from a separate small ice40 dev board with I2S PMOD, mostly for fun) are also stored in the DDR3 memory. The audio samples are sent through FFT and power spectrum computation blocks, where that result is stored in DDR3 as well. Finally the management CPU uses a primitive "GPU" to draw the audio spectrum results to the screen, writing pixels into the the DDR3 frame buffer. A VGA PMOD is used for display output, where DDR3 is continuously read from in order to stream pixels out to the monitor.

PipelineC provides many helper macros/types/functions/'libraries' of various sorts for working with StreamSoC essentials in both software and hardware: easy memory mappings, DMA style data movement, and streaming flows of data. Check out details on each part of the demo in below sections.


## DDR3 Memory

The DDR3 included with the [Arty](https://digilent.com/shop/arty-a7-100t-artix-7-fpga-development-board/) dev board is made available to the SoC via an instance of a Xilinx DDR3 MIG memory controller IP core with an AXI interface. Because of the bidirectional ports on the IP core needed for the DDR3 physical interface, it must be instantiated outside of PipelineC (only unidirectional wires supported) in some top level wrapper VHDL. See later user guide sections on using raw HDL with IP cores and the top level wrapper Vivado project for the Arty dev board.

The AXI interface for the DDR3 is shared via an instance of a [Shared Resource Bus](https://github.com/JulianKemmerer/PipelineC/wiki/Shared-Resource-Bus). Using shared resource bus helper libraries like [include/multi_host_clk_shared_resource_bus_decl.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/multi_host_clk_shared_resource_bus_decl.h) the [shared_ddr/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/shared_ddr/hardware/device.c) file shows the `axi_shared_bus_t` AXI-Lite-like bus type, makes an instance of it called `axi_xil_mem`, and connects an arbitration module to allow multiple `host` 'M' manager ports to talk to the subordinate 'S' DDR3 `device`. Each host can have multiple in flight 32b reads/writes going across the bus.

For working with streaming interfaces [include/axi/axi_shared_bus.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/axi/axi_shared_bus.h) provides: `u32_stream_to_axi_writes` and `axi_reads_to_u32_stream` which can DMA style source/sink streams of data and drive the AXI shared resource bus to DDR3. The 'write' module has two primary inputs: the stream of data to write, and an address+size descriptor of where in memory to put the data. The 'read' module outputs a stream of data from memory given an input descriptor of where in memory to read from. Both modules output a descriptor of the memory just read from or written to. It's typically the MGMT CPU which is supplying / reading back these descriptors to know when chunks of memory are being used or has become available while maintaining circular buffers.

![axi like shared resource bus](https://imgur.com/xxJlLcb.png)

In addition to a standard N hosts -> one device equal priority arbitration, the port for the VGA frame buffer is an additional host that is given highest priority over others. This shared resource bus instance is configured to support two clock domains for host ports and in total six hosts share the DDR3 device:

* Device: 83.33 MHz 32b AXI Xilinx DDR3 memory controller IP core.
* Hosts:
  * 4 hosts on 62.5 MHz CPU clock:
    * The MGMT CPU itself reading and writing RAM
    * Camera video stream of pixels written into RAM
    * 'GPU' pixels written into RAM
    * Power spectrum result from FFT written into RAM
  * 1 host on 25.0 MHz Xilinx Ethernet MAC IP core:
    * Audio samples from Ethernet written into RAM
  * 1 host priority over others on fastest 83.33 MHz device clock, VGA frame buffer pixels read from RAM

The user memory map module inside [cpu/hardware/devices.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/devices.c) is where 32b wide memory mapped accesses get translated into shared resource bus transactions. That means the CPU software side of reading and writing the DDR3 appears the same as using memory mapped registers, just dereferencing a specific address volatile pointer.


## Camera Input

An [OV2640 DVP camera PMOD](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Camera) is used as video input. 

The SCCB bus top level IO and bus controller is instantiated and connected to memory mapped FIFOs in [sccb/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/sccb/hardware/device.c). The FIFOs contain SCCB read/write requests from the CPU and bus response data back to the CPU.

Once configured over SCCB, the digital video port (DVP) begins transmitting video frames. In [dvp/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/dvp/hardware/device.c) top level IO and a video signal decoding module are instantiated and connected to a globally visible streaming data bus (to be connected to other dataflow blocks).

This design uses the SCCB bus with a 24MHz system clock to configure a video signal of 800x600@15FPS with ~25MHz pixel clock. [sccb/software/sccb.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/sccb/software/sccb.h) shows the `sccb_write` write function used to implement `ov2640_cam_init` in [cam/ov2640/software/device.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cam/ov2640/software/device.h) which is a copy of some example initialization code from the camera software user guide.


## Video Pipeline

<img width="1080" alt="video pipeline three module chain" src="https://github.com/user-attachments/assets/47657e8e-5764-4de9-bab5-eca4f945e9e0" />

A series of [basic video processing blocks](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Video-Pipelines) is used to crop, scale, and position an image in the output VGA frame buffer. [stream_soc/video](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/stream_soc/video) contains the related files: primarily the three blocks of crop, scale, and position and also the software for controlling those blocks in [video/software/device.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/video/software/device.h). The hardware streams pixels into the frame buffer by using a port on the AXI-like shared resource bus being used by devices to access DDR3 memory.


## pico-ice Audio -> Ethernet

<img width="1080" alt="pico-ice audio to eth diagram" src="https://github.com/user-attachments/assets/fa4fbaa0-d2de-4820-bc2f-5547260fc664" />

Mostly for fun, and sorta to save PMOD connectors on the main Arty board: a small [pico-ice](https://pico-ice.tinyvision.ai/) Lattice ice40 dev board is used to stream audio over Ethernet. The ice40 connects to two interfaces: an [I2S audio pmod](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-I2S-Audio) and a [RMII](https://github.com/JulianKemmerer/PipelineC/blob/master/include/net/rmii_eth_mac.h) LAN8720 Ethernet PMOD.

The design running on the ice40 can be found in the [i2s_rx_eth_tx](https://github.com/JulianKemmerer/PipelineC/blob/14ddd280b10b91671f7087f0798a2517e0eca037/examples/pico-ice/ice_makefile_pipelinec/Makefile#L17) portion of the pico-ice example design mostly in [i2s_rx_eth_tx_top.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/pico-ice/ice_makefile_pipelinec/i2s_rx_eth_tx/i2s_rx_eth_tx_top.c).

```sh
make clean all PIPELINEC_TOP_FILE=i2s_rx_eth_tx/i2s_rx_eth_tx_top.c PLL_CLK_MHZ=22.579 NEXTPNR_ARGS="--pre-pack i2s_rx_eth_tx/i2s_rx_eth_tx_clocks.py"
```

44.1KHz 24-bit stereo digital audio from the [I2S decoder](https://github.com/JulianKemmerer/PipelineC/blob/master/include/i2s/i2s_mac.c) 22.579MHz clock domain is moved over to the [8b wide Ethernet](https://github.com/JulianKemmerer/PipelineC/blob/master/include/net/eth_8.h) 50MHz domain and transmitted to the main Arty board as the payload content of simple unrouted frames over a point to point direct connection.


## Ethernet Input

Mostly for wanting to show [Raw HDL Insertion](https://github.com/JulianKemmerer/PipelineC/wiki/Raw-HDL-Insertion) used with an external VHDL IP core, this design on the [Arty dev board uses a Xilinx Tri-Mode Ethernet MAC (TEMAC)](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Ethernet) IP core to receive the frames of audio sample data from the pico-ice. [eth/hardware/xil_temac.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/eth/hardware/xil_temac.c) is where the instance of the 25MHz clock domain IP core is connected to top level IO and some globally visible bus wires to connect downstream processing of received frames.


## Audio Pipeline

<img width="1080" alt="bytes to samples into memory diagram" src="https://github.com/user-attachments/assets/3c59167a-505c-4aa1-acb6-41961700494f" />

In [eth_to_i2s/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/eth_to_i2s/hardware/device.c) frames received from the TEMAC are [parsed in a 32b wide datapath](https://github.com/JulianKemmerer/PipelineC/blob/master/include/net/eth_32.c) and I2S samples recovered. Samples split into two paths: the first path goes into the shared DDR3 memory for the CPU to later draw out the time domain waveform on screen, second path is wired up to a globally visible bus for the downstream FFT to consume. The writes to shared DDR3 use the helper module `u32_stream_to_axi_writes` from [include/axi/axi_shared_bus.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/axi/axi_shared_bus.h): the MGMT CPU provides where to put samples in memory using the `i2s_rx_enq_write` function from [i2s/software/device.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/i2s/software/device.h) and the module takes care of doing writes over AXI-like bus to move the input stream there.


### FFT and Power Spectrum

The FFT hardware accelerator (NFFT=1024 via Cooley-Tukey iterations with 2-point butterfly pipeline) has been fully described on the [FFT SoC](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-FFT-SoC#data-directly-to-fft-compute-unit) page.

![fft block diagram of 2x and 1x domains with ram fsm and pipeline](https://github.com/user-attachments/assets/8f724ec9-4588-43c5-8d89-ea448aa19c75)

* FFT Compute Clock = 100MHz, RAM Clock = 200MHz
* `fft_2pt_w_omega_lut` 3 cycle pipeline (4 stages)
* At `NFFT=1024` supports ~`18.9 MSPS` ideal sustained input rate

In summary of [fft/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/fft/hardware/device.c): samples are loaded into a RAM, an FSM iterates over the samples and computes using a 2-point FFT butterfly auto-pipelined unit, the result is streamed out at the end of iterations.

New to this StreamSoC design the final computation of the power spectrum based on the FFT result has also been moved into hardware. Using a very [lazily copied software implementation of `sqrt`](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/power/software/power.h) [power/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/power/hardware/device.c) shows the instance of the `sample_power_pipeline` auto-pipelined function for computing the `sqrt(I^2+Q^2)` as needed for a proper spectrum display on screen.

The MGMT CPU receives this power result by using the helper function `u32_stream_to_axi_writes` from [include/axi/axi_shared_bus.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/axi/axi_shared_bus.h) to direct the stream into shared memory: the MGMT CPU provides where to put the power result in memory using the `fft_config_power_result` function from [power/software/device.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/power/software/device.h) and the module takes care of doing writes over the AXI-like bus to move the input stream there.


## Drawing Accelerator

A very basic 2D drawing accelerator "GPU" renders single color rectangles by writing pixels into the frame buffer. [gpu/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/gpu/hardware/device.c) shows the GPU device which consists of the `gpu_rect_iter_fsm` state machine for iterating over rectangle bounds one pixel at a time, and the connection to a `axi_shared_bus_t_write_start_logic` shared resource bus helper FSM instance from [include/axi/axi_shared_bus.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/axi/axi_shared_bus.h). The helper FSM allows multiple writes to be started back to back which is much faster than having the CPU do it via its slow memory mapped connection with only one write in flight at a time. The management CPU issues 'draw rectangle' commands to the GPU using the `drawRect` function from [gpu/software/device.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/gpu/software/device.h) to draw the time domain audio waveform and output power spectrum on screen.


## VGA Output

The device for providing [VGA output via a PMOD](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-VGA-Graphics) can be found in [vga/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/vga/hardware/device.c). It contains an instance of the VGA PMOD connection compatible with [include/board](https://github.com/JulianKemmerer/PipelineC/tree/master/include/board) `.h` header files, and a request response setup for getting pixels from the frame buffer in shared DDR3. The request side maintains a continuous chasing the beam style iteration over screen x,y positions and issues reads from memory to retrieve the corresponding pixel data. The shared resource bus arbitration instance for the DDR3 memory exposes a priority port for these read requests to maintain a consistent VGA signal output regardless of bus activity by other hosts. The response side receives a stream of pixels from memory and stores them in a FIFO before being streamed out of the VGA PMOD at 640x480 60FPS 25MHz pixel clock.

It is preferred for devices to write pixels directly into the frame buffer via the shared resource bus (ex. the GPU drawing rectangles, and the camera video pixels). But is also possible to have the CPU read and write the frame buffer using `frame_buf_read` and `frame_buf_write` from [frame_buffers/software/device.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/frame_buffers/software/device.h).


## Management CPU

The management CPU running at 62.5 MHz in this design is the same small `RISC-V` `rv32i` core from the [previous FFT SoC](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-FFT-SoC#cpu-summary). The top level file for the CPU is found in [cpu/hardware/top.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/top.c). See the below user guide for more information.

In this audio visualizer + video feedback demo application the CPU orchestrates the realtime audio and video processing and draws audio spectrum results to the screen using the "GPU". [cpu/software/main.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/software/main.c) contains the main thread running on the MGMT CPU, it does several things:

* Initialize the video processing pipeline
  * Just sets some control register values
* Initialize the OV2460 camera over SCCB bus
  * Many `sccb_write()` calls copied from camera user guide docs
  * Uses SCCB controller memory mapped interface for making requests and receiving responses
* Clear the output frame buffer ('GPU' draws single rectangle)
* Configure buffer of I2S audio samples buffers inside shared DDR3 memory
  * Writes descriptors of memory 'address,size' into `eth_to_i2s` block
* Configure buffer of FFT power spectrum results inside shared DDR3 memory
  * Writes descriptors of memory 'address,size' into `power` block
* Main Loop `while(1)`:
  * Check for switch and button presses, adjust video pipeline control registers
  * Check for I2S audio samples from hardware, polls for a response memory 'address,size' descriptor from `eth_to_i2s` block
    * If samples were received, draw the time domain waveform to screen using the 'GPU'
  * Check for FFT power spectrum result from hardware, polls for a response descriptor from `power` block
    * If power result was received, draw the frequency domain spectrum to screen using the 'GPU'
  * After response descriptors are received from blocks indicating they have data in shared DDR3, the CPU can signal it has consumed that data by re-enqueueing the descriptor back into the block so memory can be filled with data again.


## FPGA Implementation

The design fills around half of the `Xilinx Artix 7 100t` on the [Arty](https://digilent.com/shop/arty-a7-100t-artix-7-fpga-development-board/) dev board.

<img width="1080" alt="utilization table" src="https://github.com/user-attachments/assets/a41df006-c020-46f9-a0c8-43e5dc9a5700" />

The SoC has eight clock domains in use:

* MGMT CPU clock 62.5MHz, sorta arbitrary
* FFT compute clock 100MHz, trying to be as fast as possible
* FFT memory clock 200MHz (double compute)
* DDR3 AXI Memory Controller 83.33MHz from Xilinx MIG
* Camera I2C bus output 24MHz
* Camera video bus input ~25MHz variable 
* VGA pixel clock. 480p 25MHz
* Ethernet 25MHz from Xilinx TEMAC

<img width="1080" alt="device view" src="https://github.com/user-attachments/assets/e86f1021-415b-4a3a-9b7e-00cc8ff3798a" />

* Red: The Xilinx DDR3 controller IP and related Shared Resource Bus arbitration, FIFOs, etc for primary memory interconnect
* Yellow: Audio FFT Power computation `sqrt` pipeline (overkill)
* Orange: Ethernet->Audio->FFT->Power datapath (minus the `sqrt` pipeline)
* Green: The RISC-V management CPU
* Purple: Video manipulation datapath


# Other Applications

PipelineC has been used for [several other designs](https://github.com/JulianKemmerer/PipelineC/wiki/Examples), many of which do not include a CPU like the StreamSoC.

<img width="1080" alt="sphery diagram" src="https://github.com/user-attachments/assets/a3211e62-3d8e-412f-8088-615780fbad81" />

[Sphery vs. Shapes](https://github.com/JulianKemmerer/PipelineC-Graphics) is an interactive raytraced game written in C++ and translated to hardware via PipelineC. It primarily features a very deep fixed graphics pipeline for the rendering of pixels. Adapting this design for StreamSoC could feature multiple graphics pipelines (programmable even?) as dataflow blocks orchestrated by the CPU that is running a more complex game engine.

![sdr diagram](https://imgur.com/gnZvzMr.png)

[FM Radio Demodulation with an SDR](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-FM-Radio-Demodulation) is another example  that worked with a software prototype in C (and Python) before moving to hardware implemented in PipelineC. The FFT from the StreamSoC design could be integrated to make an RF spectrum analyzer or other more advanced hardware accelerated SDR application. [GNU Radio](https://www.gnuradio.org/)-like streaming blocks stitched together in a dataflow can be easily implemented in hardware.

![chilichips wireguard fpga top level diagram](https://github.com/chili-chips-ba/wireguard-fpga/raw/main/0.doc/Wireguard/wireguard-fpga-muxed-Architecture-HW-SW-Partitioning.webp)

The [Chili.CHIPS WireGuard FPGA](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-ChaCha20%E2%80%90Poly1305-for-WireGuard) is a perfect example of a entire existing SoC that maps very well to a StreamSoC architecture. A management RISC-V CPU controls a dataplane of blocks that exchange streaming data. PipelineC was used for the deep pipelines needed for high throughput ChaCha20‐Poly1305 cryptography.


# Future Work

There are many avenues to explore if looking to continue work with StreamSoc designs, here are some ideas:

* CPU Memory:
  * Runtime loading of CPU instruction and data memory. Currently the CPU memory is initialized with the loading of the FPGA bitstream.
  * Improve memory mapped address decoding logic, can make multi cycle. This is currently CPU critical path, improve helper RISC-V include dir macros.
  * Larger CPU instruction and data memory (ex. off chip memory). Currently limited on-chip block RAMs are used.
  * Improve memory mappings to support bit fields and unaligned access. Currently all memory mapped fields have not required any unaligned accesses due to using nice round size fields like full int32's.
* More/improved AXI-like shared resource bus infrastructure:
  * Add multiple data word burst support. Currently only single words (ex. 32b AXI-Lite like) are exchanged over the bus.
  * Make 1 host <-> many device standalone decoder. Already have many hosts <-> 1 device arbitration.
  * Add guide for using external raw VHDL or Verilog AXI-Lite modules.
* More generic reusable video pipeline blocks (color space conversion, blur, edge detect, etc.).
* Improve drawing accelerator 'GPU'. Currently only supports drawing single color rectangles.
* Output Display
  * Add waterfall display below spectrum. Seeing spectrum is nice, but seeing it over time would be cool too.
  * More video processing blocks for better video feedback control, ex. left/right (top/bottom?) flip and image rotation.
* Dataflow topologies:
  * Runtime reconfigurable dataflow networks: instead of configuring dataflow network via HDL, describe some fixed but configurable topology of interconnected blocks that can change the behavior of how data flows between nodes from software.
  * Networks on Chip (NoCs): If wanting to scale to a programmable network of many interconnected dataflow nodes, then replacing the current point-to-point topology with an on-chip network is one option.
* Revive old basic handwritten digit image processing [MNIST neural net demo](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Basic-Neural-Network) to use real live camera.
  * Maybe can even do entire training process in hardware too not just inference? Get sorta ~realtime learning?
* Move more computation into companion pico-ice Lattice ice40 board, ex. maybe small FSM version of `sqrt` for power spectrum
* Linux on management CPU?
  * Maybe some kind of [LiteX](https://github.com/enjoy-digital/litex) integration
* Multiple CPUs interconnected as dataflow blocks not just as management.
  * Allow scheduling of CPUs to run specific threads
  * Many CPUs could share off chip DDR3 and other devices
* Improve PipelineC tool compile times/strategies for larger SoC with many components, especially if many auto-pipelines.
* Power spectrum `sqrt` implementation is likely overkill. Currently is large lazily put together auto-pipeline copied from some software implementation.
* Support RISC-V interrupts in MGMT CPU
* Replace the Xilinx MIG DDR3 memory controller IP core with a custom/open source one.
* Replace the Xilinx Eth MAC IP core with a custom/open source one.


# StreamSoC: User Guide

## Directory Structure

The [stream_soc](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/stream_soc) directory contains the source files for the SoC's software and hardware. In PipelineC `.h` files tend to be used for definitions and `.c` files used to instantiate hardware.

```
FILES                      | DESCRIPTION
                               
stream_soc/                | top level directory for project
├── cpu                    | special management CPU device files
│   ├── hardware           | hardware portion of CPU
│   │   ├── devices.c      | includes of device files, memory map module, and wiring of dataflow network
│   │   ├── top.c          | top level PipelineC file for entire SoC: instances CPU,mem map,devices, etc
│   │   └── top.h          | board top level hardware config, mostly dev board IO
│   ├── software           | software portion of CPU
│   |   ├── bootstrap.S    | bootstrap assembly for setting stack pointer and jumping to main
│   |   ├── link.ld        | linker script describing IMEM and DMEM location
│   |   ├── main.c         | top level entry point for CPU software
│   |   └── Makefile       | for running gcc and generating IMEM and DMEM memory init files
│   └── mem_map.h          | shared memory map, includes of device/ mem_map.h, and mm_regs.h. files, defines constants
├── <device name>          | device specific files
│   ├── hardware           | hardware portion of device
│   │   ├── board_config.h | top level IO config, dev board info, specific to this device
│   │   ├── device.c       | instance of the device hardware
│   │   └── mm_regs.c      | hardware description of connecting CPU memory mapped regs to-from device
│   ├── software           | software portion of the device
│   │   └── device.h       | software functions for using the device via memory mappings
|   ├── mem_map.h          | things needed to define memory mappings, types, absolute address constants etc
│   └── mm_regs.h          | list of memory mapped registers for this device, names and types
```

### Template Directory

If wanting to start from a fresh and empty version of the StreamSoC design the [stream_soc/TEMPLATE](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/stream_soc/TEMPLATE) directory contains just the management CPU and a few simple devices: clock, and LEDs.

As an additional template design reference: [examples/pico-ice](https://github.com/JulianKemmerer/PipelineC/blob/14ddd280b10b91671f7087f0798a2517e0eca037/examples/pico-ice/ice_makefile_pipelinec/Makefile#L25) contains a `Makefile` based flow for the [pico-ice](https://pico-ice.tinyvision.ai/) small Lattice ice40 dev board.


## The Management CPU

![cpu part of overview diagram](https://imgur.com/g2LAHKe.png)

### Design

The management CPU in this design is the same `RISC-V` `rv32i` core from the [previous FFT SoC](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-FFT-SoC#cpu-summary). In this case the CPU is not pipelined, is a finite state machine with one instruction in flight at a time. The module for the CPU is declared using the helper header [include/risc-v/fsm_riscv_decl.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/risc-v/fsm_riscv_decl.h) inside the top level `.c` file [cpu/hardware/top.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/top.c).

As seen in the diagram above, the CPU has the following states:
```
FETCH_START
FETCH_END / DECODE / REG_READ_START
REG_READ_END / EXECUTE_START
EXECUTE_END
MEMORY_START
MEMORY_END
NEXT_PC / WRITE_BACK
```

* `rv32i` Multi Cycle Design: ~3-N clocks per instruction
* All instructions make use of the FETCH, DECODE, EXECUTE, WRITE_BACK states.  
* Can pass through multiple FSM states in a single cycle.
  * Red lines in diagram represent single cycle register delays.
* Memory mapped registers and block ram takes an extra clock cycle.
* Memory mapped AXI access takes variable amounts of time.

Having a few iterations of the CPU core design has resulted in a small 'library' of helper macros, types, and functions for creating RISC-V cores: [include/risc-v](https://github.com/JulianKemmerer/PipelineC/tree/master/include/risc-v). If changes to the CPU are required, chances are that a helper of some kind exists to make that easier, see later detail sections on memory mapping etc.


### Simulation

The CPU core design was simulated and tested independent of this final SoC setup with all peripheral devices etc. The RISC-V CPU example page discusses how [simulations](https://github.com/JulianKemmerer/PipelineC/wiki/RISC-V#simulation) can be run. Simulations done using [built-in GHDL and cocotb support](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool) will show `printf`'s in the simulation console, for ex.:
```
Clock: 348
PC = 0x000001B8
Next PC: Default = 0x000001BC...
Instruction: 0x00E7A023
SW: addr = r15 + 0, mem[addr] <- r14 
Read RegFile[15] = 268435456
Read RegFile[14] = 5
SW: addr = 268435456 + 0 = 268435456, mem[0x10000000] <- 5 
Write Mem[0x10000000] = 5
```


## Memory Space

The management CPU 32b `address[31:0]` address range is broken up as follows in [cpu/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/mem_map.h) and the [linker script](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/software/link.ld):

Upper bits of address are used for decoding:
* `address[31]` - upper half of address range given to MMIO
* `address[30]` - upper half of remaining addresses are data memory, lower half instruction memory

Instruction and data memory are two separate (block) RAM instances initialized with output from the software C compiler via helper script [include/risc-v/bin2vhdl.py](https://github.com/JulianKemmerer/PipelineC/blob/master/include/risc-v/bin2vhdl.py).

The instance of the multi-cycle CPU FSM in [cpu/hardware/top.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/top.c) is where compiled software RAM initializations, user custom memory mapping modules (ex. `my_mem_map_module` function with `mm_regs_t` type), and some other config (like if RAMs should be 1 cycle block RAM or 0 cycle comb. for reads) all come together to be used with the helper header for declaring a RISC-V multi cycle CPU [include/risc-v/fsm_riscv_decl.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/risc-v/fsm_riscv_decl.h).

The data memory module declared via the `include/risc-v/fsm_riscv_decl.h` helper includes decoding the memory map as specified above. Accesses to data memory that are in the `address[31]` MMIO region are handled by an instance of the users custom memory map module. A small FSM uses valid-ready handshaking to know when memory operation requests start and when responses are returned.


## Memory Mapped Peripherals

Mapping some peripheral to memory means that software writes and read to/from selected addresses correspond to specific functionality of some physical device. As such, the hardware for doing this memory mapping takes the form of a decoder on write and read signals from the CPU:

```c
// Code like this is handled for you via helper macros and functions
// But this is what those macros are doing for you...

// User memory mapped registers
typedef struct mm_regs_t
{
   uint32_t leds;
}mm_regs_t;

// Outputs from the memory map module
typedef struct riscv_mem_map_mod_out_t
{
  uint1_t addr_is_mapped;
  uint32_t rd_data;
  uint1_t valid;
  uint1_t ready_for_inputs;
  mm_regs_t mm_regs_out;
}riscv_mem_map_mod_out_t;
riscv_mem_map_mod_out_t my_memory_map_module(
  // Inputs to the memory mapped module
  uint32_t addr,
  uint32_t wr_data, uint1_t wr_byte_ens[4],
  uint1_t rd_byte_ens[4],
  uint1_t valid,
  uint1_t ready_for_outputs,
  mm_regs_t mm_regs_in
){
  // Example decoding logic handled for you
  // (handshake logic omitted)
  riscv_mem_map_mod_out_t o;
  if(addr==LEDS_ADDR){
    o.addr_is_mapped = 1;
    o.rd_data = mm_regs_in.leds;
    if(wr_en){
      o.mm_regs_out.leds = wr_data;
    }
  }
  return o;
}
```

In the above code notice the following:
* Primary inputs are memory write signals: write data, byte enables, and address
* Primary outputs are memory read signals: the read data
* Address is compared to constants to select an output read data or enable writing
* User specific memory mapped registers are put into a struct like `mm_regs_t`
* Connections from the registers to peripherals could be routed through convenient global variable wires
  * Or more traditionally manually through hierarchy levels via `mm_regs_in` and `mm_regs_out` inputs and outputs
* Has input and output valid-ready handshaking signals: used to support variable delay memory operations

The [include/risc-v/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/risc-v/mem_map.h) file has helper macros for working with types and functions like those shown above.

[cpu/hardware/devices.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/devices.c) declares `my_mem_map_module` the memory mapping module in use for the current StreamSoc design. It supports memory mapping registers, block RAMs, and AXI-lite like devices.

### Registers

As opposed to manually defining new memory mapped addresses for every new register, all register definitions are combined into one `struct` type. A single manually chosen base address for the memory mapped register struct instance is all that's required. All other addresses are defined by the structure's byte alignment that is shared between software C and PipelineC (little endian).

For example, memory mapping an LED, with a flow built around the helpers found in [include/risc-v](https://github.com/JulianKemmerer/PipelineC/tree/master/include/risc-v) looks like so:

1) Add a field to the memory mapped registers struct `mm_regs_t` in [cpu/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/mem_map.h) (which typically takes the form of adding includes to the `<device>/mm_regs.h` section).
```c
uint32_t led; // new struct member
```

2) Connect it in hardware as needed in [cpu/hardware/devices.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/devices.c) (which typically takes the form of adding includes inside the memory map module).
```c
led_output = mm_regs.led; // register driving wire
```

`cpu/hardware/devices.c` memory map module includes the address compare decoding logic for the `static mm_regs_t mm_regs;` register structure already.

3) Use it in software. See the definition of the pointer the memory mapped register struct in [cpu/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/mem_map.h).
```c
static volatile mm_regs_t* mm_regs = (mm_regs_t*)MM_REGS_ADDR;
...
mm_regs->leds = 1; // Set leds memory mapped register
```


### Block RAM

Similar to the Shared Resource Busses discussed below, the CPU's memory read and write signals can be decoded and connected to block RAM enable signals etc. This is not currently used in the StreamSoc design, but has been used in past versions of the [FFT SoC](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-FFT-SoC) and original [RISC-V CPU](https://github.com/JulianKemmerer/PipelineC/wiki/RISC-V) design.

The memory map module inside [cpu/hardware/devices.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/devices.c) contains a small state machine for handling the block RAM extra cycle for read data (or any latency memory operation: FSM uses variable latency valid ready handshaking).


### Shared Resource Busses (AXI-like)

The arbitration of managers (M) / 'hosts' making requests to and receiving responses from subordinates (S) / 'devices' is common in SoC design. PipelineC's [Shared Resource Bus](https://github.com/JulianKemmerer/PipelineC/wiki/Shared-Resource-Bus) provides a handshaking based infrastructure for connecting multiple hosts and devices, even across multiple clock domains.

One type of of shared resource bus is 32b [AXI-Lite](https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface#AXI-Lite). PipelineC's [include/axi/axi_shared_bus.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/axi/axi_shared_bus.h) defines helper macros and functions for instantiating and connecting these busses.

The CPU's memory map module inside [cpu/hardware/devices.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/devices.c) contains a small state machine that issues a read or write request and then waits for the response using helper FSMs from `include/axi/axi_shared_bus.h`. The `axi_shared_bus_t_write_start_logic` or `axi_shared_bus_t_read_start_logic` FSM is used to initiate the bus transaction and a simple state waiting for a valid read or write response is used (only one transfer in flight from CPU at a time). The memory address map from [cpu/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/mem_map.h) is used to decode which AXI shared bus subordinate (S) device the FSMs are communicating with.

Three examples exist as references for making simple shared AXI bus peripheral (S) devices:

* Buttons GPIO input for the audio-video demo in [buttons/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/buttons/hardware/device.c)
* [examples/pico-ice](https://github.com/JulianKemmerer/PipelineC/blob/14ddd280b10b91671f7087f0798a2517e0eca037/examples/pico-ice/ice_makefile_pipelinec/Makefile#L25) has the blue LED GPIO output memory mapped in [led_b_axi_lite/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/pico-ice/ice_makefile_pipelinec/stream_soc/led_b_axi_lite/hardware/device.c).
* Demo plain few 32b registers. Also pico-ice based in [axi_lite_demo/hardware/device.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/pico-ice/ice_makefile_pipelinec/stream_soc/axi_lite_demo/hardware/device.c). Unconnect to anything, mostly for showing how to write a shared AXI bus device.


#### Define Device

The first two example devices show using the `DECL_AXI_SHARED_BUS_CSR_DEV` macro from [include/axi/axi_shared_bus.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/axi/axi_shared_bus.h) to define an AXI-Lite (S) device that simply maps some control and status registers onto the bus. Similar to plain non-AXI memory mapped registers: a simple shared C type is used to define the registers to be mapped.

The final example `axi_lite_demo` device shows how `DECL_AXI_SHARED_BUS_CSR_DEV` is implemented without hiding behind helper macros. Useful if wanting to make a more custom peripheral that needs to do specific AXI handshaking things.


#### Connect Device

These devices expose global variable shared bus wires to connect to/from the host CPU. The CPU's memory map in [cpu/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/mem_map.h) defines the 
start and end address bounds for these `SHARED_AXI` type peripherals attached to the CPU.

The memory map module is implemented inside [cpu/hardware/devices.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/devices.c) where the helper macro `MM_SHARED_AXI_TO_FROM_HOST` from [include/axi/axi_shared_bus.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/axi/axi_shared_bus.h) is used to connect memory mapped address regions to device specific bus global variable port wires.


### Device Memory Mappings

[cpu/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/mem_map.h) contains a table of the start and end addresses for devices the MMIO region. Relative to base MMIO address of `1<<31`, the LSB address range of 31 bits `address[30:0]` is available for decoding device specific ranges. Full 31b address values are distributed to devices, but it is expected that devices will simply look at only the LSBs of their address bus as needed.


## Dataflow Devices

The StreamSoC design is trying to demonstrate one easy way of being able to connect streaming dataflow blocks. The Lattice ice40 pico-ice partner dev board connected over Ethernet to the main SoC is even the first hints that these streams should be extendable across dev boards, across networks even.

The [stream_soc](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/stream_soc) directory has a structure of devices included into the SoC via a set of `.c` and `.h` files which define the block's software and hardware.

Generally, adding a new dataflow block into the SoC is some combination of new memory mappings (registers, RAMs, etc) and new dataflow wiring of streams into, out of, and between blocks. It consists of one or more of these steps:

**1) Define any types, macros, etc shared between software and hardware.**

Shared types and constants end up in `<device>/mem_map.h`.

**2) Define the memory mapped interface using types shared between software and hardware**

`<device>/mm_regs.h` is used to list the new memory mapped registers (is adding members to the `mm_regs_t` struct). If specific address constants relative to other devices are required the are included in the shared CPU memory map [cpu/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/mem_map.h).

The `MM_STREAM` helper macro from [include/risc-v/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/risc-v/mem_map.h) can be used to define registers that will connect to a hardware [valid-ready stream handshake](https://github.com/JulianKemmerer/PipelineC/wiki/Streams-and-Handshakes).

**3) Define the hardware device**

The instance of the device is put into a `<device>/hardware/device.c` file. If board top level IO is needed for this device a `device/hardware/board_config.h` is common to see. The device instance will typically have one or more [#pragma MAIN](https://github.com/JulianKemmerer/PipelineC/wiki/Modules,-Hierarchy,-Composability) functions that define the clock domains for the device, as well as globally visible wires for 'ports'. These wires are what the SoC will use to connect to the device (ex. control and status register wires, shared resource bus wires, etc) or what the device will use to connect to other dataflow blocks (streaming data busses, etc).

**4) Connect the hardware device to the SoC via memory mappings**

`<device>/hardware/mm_regs.c` is the hardware description of how the device memory mapped registers connect to the rest of the SoC.

If the memory mapped registers are simple control and status bits, often it's just assigning the register to a wire connection in one line of HDL.

Another common case is using memory mapped registers to write into or read from a hardware [valid-ready](https://github.com/JulianKemmerer/PipelineC/wiki/Streams-and-Handshakes) streaming handshake interface (ex. a FIFO). The `HANDSHAKE_MM_WRITE` and `HANDSHAKE_MM_READ` macros from [include/risc-v/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/risc-v/mem_map.h) can be used to connect CPU register writes into the device or read device data out into CPU registers (one streaming element at a time).

Using AXI-like [Shared Resource Busses](https://github.com/JulianKemmerer/PipelineC/wiki/Shared-Resource-Bus) is another common practice for connecting things in the SoC. Above sections detail how to use the CPU as host (M) side of the bus and map simple control and status registers for the (S) device. The CPU demonstrates having one host able to talk to many devices. However, it is also possible to share one (S) device among many host (M) side users. The AXI DDR3 IP core in this design shared among many dataflow devices to directly access memory is an example of this. All that is typically needed for such configurations is use of the [include/shared_resource_bus_decl.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/shared_resource_bus_decl.h) header to declare more `PORTS` on the bus arbiter to connect to, and sometimes specifying new `CLK_MHZ` clock domain crossing info.


**5) Connect the device to other dataflow blocks**

Often in addition to exchanging data with the management CPU, blocks are directly connected from board level IO or to each other to form a dataflow network. [cpu/hardware/devices.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/devices.c) is where devices are instantiated and where connections between devices can be made.

If connecting streams of data in the same clock domain then can use simple assignment to connect signals as normal:
```c
// Pass through stream(type_t) stream_in -> stream(type_t) stream_out
stream_out = stream_in; // type_t .data and uint1_t .valid forward dataflow
ready_for_stream_in = ready_for_stream_out; // uint1_t feedback flow control ready
```

If the streams need to [cross clock domains](https://github.com/JulianKemmerer/PipelineC/wiki/Main-Function-Clock-Crossings) then built in helper macros from [include/global_fifo.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/global_fifo.h) like `GLOBAL_STREAM_FIFO` are one easy way to create async FIFOs to bridge the two domains.

**6) Use the new device from software**

Typically a `<device>/software/device.h` file is used to hold any software functions for utilizing the hardware via memory mappings. For reading and writing memory mapped streaming registers macros like `mm_handshake_read` and `mm_handshake_write` from [include/risc-v/mem_map.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/risc-v/mem_map.h) can be used.


## Using Raw HDL / IP

PipelineC primarily supports using VHDL for including existing IP. More experimental VHDL->Verilog based conversions exist as well. See the [Raw HDL Insertion](https://github.com/JulianKemmerer/PipelineC/wiki/Raw-HDL-Insertion) wiki page for more information.

In this demo on the Arty board, a Xilinx Tri-mode Ethernet MAC (TEMAC) IP core is instantiated via a PipelineC function signature wrapper. See the `xil_temac` function in [eth/hardware/xil_temac.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/eth/hardware/xil_temac.h).

PipelineC does not support bidirectional / internal tri-state signals (only unidirectional `In,Out,Tri-state enable` tristate buffer signals can be used if required). For that reason the Xilinx DDR3 controller IP in this demo is instantiated outside of PipelineC in the SoC's final top level VHDL wrapper (the memory controller unidirectional AXI signals are IO for the PipelineC design).


## Build Flow

### Building Software

The [stream_soc/cpu/software](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/stream_soc/cpu/software) directory contains the files needed for building the SoC software. A standard `Makefile` based flow that uses `gcc` is invoked followed by a script to convert `.bin` files into RAM initialization strings. The flow is very similar to the previously documented

```sh
make hex PIPELINEC_REPO=/path/to/PipelineC
```

based flow shown in the original [RISC-V](https://github.com/JulianKemmerer/PipelineC/wiki/RISC-V#how-to-build-c---risc-v-binary) design. Just make sure to have your `riscv32-unknown-elf` `/bin` directory in your `PATH` and your `PIPELINEC_REPO` local PipelineC repo directory environment variable specified.

The generated RAM initialization files `text_mem_init.h` and `data_mem_init.h` contain VHDL strings to be used when instantiating instruction and data memories. IMEM is a ROM that is only loaded by RAM initialization values set during FPGA bitstream generation. See future work sections for related improvements.


### Building Hardware

The top level PipelineC file for the SoC design is [cpu/hardware/top.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/cpu/hardware/top.c). As such the command to build from within the `PipelineC` repo looks like:

```sh
./src/pipelinec ./examples/stream_soc/cpu/hardware/top.c
```

Autopipelining for the Xilinx FPGA in this design requires having `Vivado` [installed](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool).

Eventually the PipelineC tool produces the final list of generated output VHDL files in a helpful Vivado TCL script: `pipelinec_output/read_vhdl.tcl`. That TCL file is combined with a wrapper project top level [board.vhd](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/board.vhd) and Vivado project [arty_100t.xpr](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/arty_100t.xpr) to produce the final bitstream.


#### Board Files and Top-Level IO

PipelineC has some support for creating top level interfaces that retain the same name / can be easily swapped between development boards. This is discussed further in [Dev Board Setup](https://github.com/JulianKemmerer/PipelineC/wiki/Dev-Board-Setup). To summarize: [include/board](https://github.com/JulianKemmerer/PipelineC/tree/master/include/board) has `.h` header files that expose globally visible wires for connecting top level pins to named top level IO interfaces. Devices can configure the board via `device/hardware/board_config.h` files.

For example: moving the VGA PMOD in this design to a different PMOD connector on the Arty board means only setting different `board_config.h` macros to configure `board/arty.h`. In the PipelineC code using the VGA signals nothing needs to change. Only the generated output VHDL has changed to use the different PMOD port pins. Similarly, re-using the VGA code on a different board with a different set of PMOD connectors is as easy as swapping in a different `board/` include. For ex. `board/pico_ice.h` is used for PMODs on the ice40 dev board. This helps eliminate the need for manually keeping constraints files with dev board specific pin locations/names in sync with signal names in the RTL.


#### Dev Board Migration

When moving a StreamSoC design from one dev board to another a few things need to be considered: as mentioned above, some `board/` `.h` files make many interfaces easy to move to a new board. So the majority of work required would be finding alternatives for the Xilinx IP cores (DDR3 + Eth) used in the Arty board Artix 7 design and determining what operating frequencies are suitable for your new FPGA target.

[examples/pico-ice](https://github.com/JulianKemmerer/PipelineC/blob/14ddd280b10b91671f7087f0798a2517e0eca037/examples/pico-ice/ice_makefile_pipelinec/Makefile#L25) contains an instance of the small template StreamSoC design. It uses a `BOARD` macro to select different `board/` `.h` files and can be a helpful reference for configuring [platform specific clocks and resets](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/pico-ice/ice_makefile_pipelinec/stream_soc/clock/hardware/device.c) that might be configured by a preexisting build flow.

