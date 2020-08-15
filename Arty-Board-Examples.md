These examples have been crafted for the [Digilent Arty Artix-35T board](https://store.digilentinc.com/arty-a7-artix-7-fpga-development-board-for-makers-and-hobbyists/). If you want support for another board or have any questions at all feel free to reach out and ask!

##### Table of Contents  
* [Blinking LEDs](#leds)
* [UART Loopback](#uart)
* [Ethernet Packets](#eth)


# PipelineC -> Bitstream

1. Clone the PipelineC git repo which includes the Arty example files.
2. Uncomment ports from `examples/arty/Arty-A7-35-Master.xdc` and add/connect port wires as needed in `examples/arty/board.vhd`. 
3. Follow the [running the PipelineC tool](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool) steps. May need to remove old PipelineC files before running the `read_vhdl` Tcl commands output by the PipelineC tool.


<a name="leds"/>

# Blinking LEDs

The source for this example can be found [here](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/blink.c). Please see a full break down of the blinking leds example [here](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Blink-LEDs).

<a name="uart"/>

# UART Loopback

The source for this example can be found [here](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/arty/src). A full break down of PipelineC results can be found [here](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-UART-Loopback).

<a name="eth"/>

# Ethernet Packets

A UDP packet loopback example is [here](https://github.com/JulianKemmerer/PipelineC/wiki/Simple-UDP-Example). Is is kinda old at this point but willing to revive it! It uses a free trial, ultimately paid, Xilinx TEMAC core - would like to get rid of that.