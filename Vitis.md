This page describes the current state of PipelineC+[Xilinx Vitis](https://www.xilinx.com/products/design-tools/vitis/vitis-platform.html) integration. It primarily consists of a demo showing a PipelineC pipeline in a Vitis streaming kernel based design running on [Alveo](https://www.xilinx.com/products/boards-and-kits/alveo.html) hardware.

Beginning in [PR 127](https://github.com/JulianKemmerer/PipelineC/pull/127), the primary person behind this fantastic work is [@bartokon](https://github.com/bartokon). If you have any Vitis-related questions or comments they are likely the best person to contact. The flow is very flexible and could be easily modified to work for another platform, ex. Zynq ARM based designs.

The files discussed here are in the PipelineC repo at [examples/vitis_import](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/vitis_import).

# Files

* [axis.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/axis.c): PipelineC main file
  * Pipeline `the_pipeline()`
    * Function is autopipelined to meet `MAIN_MHZ` specified
    * Has input and output wires connected to the IO and Control logic
  * IO and Control `io_and_ctrl()`
    * Has wires to and from the pipeline
    * Inputs go directly into pipeline
    * After being output from the pipeline, output data is stored in FIFO
    * Output data FIFO is used to read data out as `out_ready` is signaled
    * FIFO is required because [auto-pipelined functions cannot be directly connected to feedback/ready signals yet](https://github.com/JulianKemmerer/PipelineC/issues/122)
* [build.sh](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/build.sh): script to run `pipelinec` tool and produce VHDL
* [vitis_scripts](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/vitis_import/vitis_scripts): All Vitis files
  * [build_all.sh](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/build_all.sh): Run all builds for specified `TARGET`
    * Vivado: [package_xo.tcl](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/sources/package_xo.tcl)
    * Vitis: [vitis_compile.sh](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/vitis_compile.sh) and [vitis_link.sh](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/vitis_link.sh)
    * [gpp.sh](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/gpp.sh) C++ compile
    * Runs tests: [test.sh](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/test.sh)
  * [includes](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/vitis_import/vitis_scripts/includes) directory:
    * Xilinx Core Library [xcl2.cpp](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/includes/xcl2.cpp) and [xcl2.hpp](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/includes/xcl2.hpp)
  * [sources](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/vitis_import/vitis_scripts/sources) directory:
    * [xrt.ini](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/sources/xrt.ini) Xilinx Runtime Config
    * Vitis Config: [vitis_hls.cfg](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/sources/vitis_hls.cfg) and [vitis_link.cfg](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/sources/vitis_link.cfg)
    * [package_xo.tcl](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/sources/package_xo.tcl) script used by Vivado to package VHDL files with an AXIS interface into an IP `.XO` file
      * [utils.tcl](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/sources/utils.tcl) has helpers for configuring clocks and AXIS signals
    * [main.cpp](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/sources/main.cpp): 
      * Based on Vitis [Hello World](https://github.com/Xilinx/Vitis_Accel_Examples/blob/master/hello_world/src/host.cpp) demo and [Stream Kernel Integration Tutorial](https://xilinx.github.io/Vitis-Tutorials/2022-1/build/html/docs/Hardware_Acceleration/Design_Tutorials/03-rtl_stream_kernel_integration/doc/hw_emu_tutorial.html)
      * Host CPU program
      * Hardware Emulation (Simulation):
        * Xilinx runtime config `xrt.ini` file configures running `Vivado` `xsim` simulation.
      * Hardware Test (Alveo board):
        * Programs the programmable logic (target hardware is [Alveo](https://www.xilinx.com/products/boards-and-kits/alveo.html) in this example).
        * Creates IO buffers in the HBM memory.
        * Runs the hardware kernel that sends and receives streams to-from the FPGA.
      * Data received from FPGA is stored and checked against expected results.
      * Uses helper conversions of streaming data to and from AXI bus access: [maxi_to_stream.cpp](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/sources/maxi_to_stream.cpp) and [stream_to_maxi.cpp](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/vitis_import/vitis_scripts/sources/stream_to_maxi.cpp)

# Build

`Tested with Vivado/Vitis tools version 2022.2`

Streaming interfaces are used as communication channel. 

Scripts, ex. `build_all.sh`, are used to generate Vitis HLS IP from PipelineC generated VHDL. That IP can be used to simulate or drive real hardware that transfers streaming data to+from PipelineC hardware modules.

PipelineC IP is packaged as an `.XO` and connected with Vitis at linking stage.

* From in the `vitis_import` directory use `build.sh` run the PipelineC tool and produce Vivado `.xo` packaging `.tcl` script
* Source Xilinx env
  * for example: `source /tools/Xilinx/Vitis/2022.2/settings64.sh`
* From in the `vitis_scripts` directory use `build_all.sh` to build and run the example Vitis project.
  * If you wish to build for `hw` change `TARGET` in `build_all.sh` script.


# Hardware Emulation (Simulation)
Setting `TARGET=hw_emu` in the `build_all.sh` will cause `test.sh` to run `main.cpp` configured to do the following: 
* Reads `xrt.ini` file that specifies that `hw_emu` should be run with `xsim` and `gui`
* Data received from simulation is stored and checked against expected results.

# Hardware Test
Tested on [Alveo](https://www.xilinx.com/products/boards-and-kits/alveo.html) hardware.

Setting `TARGET=hw` in the `build_all.sh` will cause `test.sh` to run `main.cpp` configured to do the following: 
* Programs the programmable logic 
* Creates IO buffers in the HBM memory.
* Runs the hardware kernel that sends and receives streams to-from the FPGA.
* Data received from hardware is checked against expected results.