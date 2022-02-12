These examples have been crafted for the [Digilent Arty Artix-35T board](https://store.digilentinc.com/arty-a7-artix-7-fpga-development-board-for-makers-and-hobbyists/). If you want support for another board or have any questions at all feel free to reach out and ask!

##### Table of Contents  
* [Blinking LEDs](#leds)
* [UART Loopback](#uart)
* [DDR3 UART Loopback](#ddr)
* [Debug Probes](#debug)
* [Ethernet Packets](#eth)
* [I2S Audio](#i2s)
* [VGA Graphics](#vga)
* [Basic Neural Network](#nn)

# PipelineC -> Bitstream

1. Clone the PipelineC git repo which includes the [Vivado Arty example files](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/arty) (Vivado project: arty.xpr).
2. Follow the [running the PipelineC tool](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool) steps to generate VHDL and include the files in the Vivado project.
3. Uncomment ports from `examples/arty/Arty-A7-35-Master.xdc` and add/connect port wires as needed in `examples/arty/board.vhd`.
4. Run Vivado as normal (click Generate Bitstream).

<a name="leds"/>

# Blinking LEDs

The source for this example can be found [here](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/blink.c). Please see a full break down of the blinking leds example [here](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Blink-LEDs).

<a name="uart"/>

# UART Loopback

The source for this example can be found [here](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/arty/src). A full break down of PipelineC results can be found [here](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-UART-Loopback).

<a name="ddr"/>

# DDR3 UART Loopback

An example storing UART messages in DDR memory and then reading those messages back - [DDR loopback](https://github.com/JulianKemmerer/PipelineC/wiki/Example%3A-DDR3-Memory-Buffer-UART-Loopback/). Includes test driver C code as well.

<a name="debug"/>

# Debug Probes

An example probing and capturing data from an example memory test application is shown [here](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Debug-Probes).

<a name="eth"/>

# Ethernet Packets
An Ethernet packet, FPGA work() function example can be found [here](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Ethernet). It still uses a free trial, ultimately paid, Xilinx TEMAC core - would like to get rid of that.

If you are really exploratory, a very old UDP packet loopback example is [here](https://github.com/JulianKemmerer/PipelineC/wiki/Simple-UDP-Example).

<a name="i2s"/>

# I2S Audio

The source for this example can be found [here](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/arty/src/i2s). A full break down can be found [here](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-I2S-Audio).

<a name="vga"/>

# VGA Graphics

The source for this example can be found [here](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/arty/src/vga). A full break down can be found [here](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-VGA-Graphics).

<a name="nn"/>

# Basic Neural Network

All the source for this example can be found [here](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/arty/src/mnist). A full break down can be found [here](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Basic-Neural-Network).
