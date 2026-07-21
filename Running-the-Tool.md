# Setup

See [Dev Board Setup](https://github.com/JulianKemmerer/PipelineC/wiki/Dev-Board-Setup) for an intro to using PypelineC for the first time.

**The PypelineC tool is pure Python** other than calls to the synthesis+simulation tools which need additional setup and configuration. It is possible to run PypelineC without specifying an FPGA part / without installing a synthesis tool, _however_ there will be no automatic pipelining or timing feedback provided for you (i.e. only basic VHDL is generated in this `--comb --no_synth` mode).

[ghdl](https://github.com/ghdl/ghdl), [yosys](https://github.com/YosysHQ/yosys), and [ghdl-yosys-plugin](https://github.com/ghdl/ghdl-yosys-plugin) are required for `--verilog` and `--verilator` support.

Currently **only Linux based environments are supported**, it is expected that the system has a C preprocessor `cpp` executable installed. Native Windows+[Mac](https://github.com/JulianKemmerer/PipelineC/issues/286) support requires work, the best option for Windows+Mac users at the moment is use PypelineC, synthesis, and simulation tools through either 1) Linux in a virtual machine or 2) [Windows Subsystem for Linux (WSL)](https://docs.microsoft.com/en-us/windows/wsl/about).

1. Install one or more synthesis tools:

    * **Xilinx Vivado**: Defaults to `vivado` executable in user path. Otherwise either set a `XILINX_VIVADO` environment variable (path like `/Xilinx/Vivado/2019.2`) or edit the `VIVADO_DIR` constant at the top of [VIVADO.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/VIVADO.py)
      * Test: `pypelinec ./examples/tool_tests/vivado.c`
    * **Intel Quartus**: Defaults to `quartus_sh` executable in user path. Otherwise Edit the `QUARTUS_PATH` constant at the top of [QUARTUS.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/QUARTUS.py)
      * Test: `pypelinec ./examples/tool_tests/quartus.c`
    * **Lattice Diamond**: Defaults to `diamondc` executable in user path. Otherwise edit the `DIAMOND_PATH` and `DIAMOND_TOOL` constants at the top of [DIAMOND.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/DIAMOND.py)
      * Test: `pypelinec ./examples/tool_tests/diamond.c`
    * **ghdl + yosys + ghdl-yosys-plugin + nextpnr**: The easiest install option is via the [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build). Extract the most recent nightly build archive and update the single constant `OSS_CAD_SUITE_PATH` at the top of [OPEN_TOOLS.py](https://github.com/JulianKemmerer/PipelineC/blob/9c4ed94cff24446836ef9f9b30b39f0bd2960c26/src/OPEN_TOOLS.py#L16). Otherwise defaults to executables in user path. 
      * **WARNING:** Versions of tools installed using `apt-get` are likely too old to work.
        * Install and build latest versions of [ghdl](https://github.com/ghdl/ghdl), [yosys](https://github.com/YosysHQ/yosys), and [ghdl-yosys-plugin](https://github.com/ghdl/ghdl-yosys-plugin) for `--verilog` and `--verilator` support. [nextpnr](https://github.com/YosysHQ/nextpnr) is needed for autopipelining.
        * Older `ghdl` versions do not support the `IEEE` `float` library.
        * `Yosys` will fail to load the `ghdl` shared library if the `ghdl-yosys-plugin` is not installed.
      * Test: `pypelinec ./examples/tool_tests/open_tools.c`
    * **Gowin EDA**: Defaults to `gw_sh` executable in user path. Otherwise edit the `GOWIN_PATH` constant at the top of [GOWIN.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/GOWIN.py)
      * Test: `pypelinec ./examples/tool_tests/gowin_pipeline.c`
    * **Efinix Efinity**: Defaults to `efx_run.py` executable in user path. Otherwise edit the `EFINITY_PATH` path at the top of [EFINITY.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/EFINITY.py)
      * Test: `pypelinec ./examples/tool_tests/efinity.c`
    * **Cologne Chip Toolchain**: Defaults to `p_r` executable in user path. Otherwise edit the `CC_TOOLS_PATH` path at the top of [CC_TOOLS.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/CC_TOOLS.py). In both cases it is expected that the [most recent build](https://www.colognechip.com/programmable-logic/gatemate/gatemate-download) of `cc-toolchain` directory has been extracted.
      * Test: `pypelinec ./examples/tool_tests/cc_tools.c`
    * **PyRTL Models**: Have the python3 packages `pyrtl` and its dependency `pyparsing` installed. Do not specify an FPGA `PART` pragma and these models will be used by default. Experimental for ~single `MAIN` function/pipeline designs only.
      * Test: `pypelinec ./examples/tool_tests/pyrtl.c`

    **WARNING: The default tool for Lattice ECP5U parts is set to the GHDL+Yosys+NextPNR flow. See [SYN.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/SYN.py) to change**.

2. Optionally supply the `--out_dir` command line argument, otherwise a new `pipelinec_output` directory inside the current one is created for output files.
   * The [output directory structure](https://github.com/JulianKemmerer/PipelineC/issues/183) is [subject to change](https://github.com/JulianKemmerer/PipelineC/discussions/214) but currently looks like: 
     * `<your_file>.parsed`: Ex. `main.c.parsed` would be a cached already-parsed version of `main.c` file.
     * `vhdl_files.txt` is a plain text list of the VHDL files the tool intends for you to use.
       * As mentioned below, individual synthesis tools also have some specific output files generated just for them.
     * `built_in/`: this directory has the VHDL files for all basic built-into-C features (ex. simple operators, muxes)
     * `top/`: this directory is named based on the `--top` command line argument. By default `top/top.vhd` is the final output top level file produced by PypelineC.
     * Other directories are based on the file path to where code lives:
       * Ex. code generated from parsing `examples/arty/top.c` is put in an output directory called `examples/arty/top.c/`
   * Be aware of some things regarding generated output files:
     * There can be [stale output directory files](https://github.com/JulianKemmerer/PipelineC/issues/82), recommend starting from a fresh output directory if any odd behavior is encountered.
       * Stopping the tool after code parsing completes means the code will not be parsed again - delete `<your_file>.parsed` from your output directory if code is modified after parsing.
       * Stopping the tool during synthesis creates a failing synthesis run log - delete that log file (synthesis tool specific) before trying again.
     * Pipelining iterations produce many VHDL files, some simple setups [like those for sim](https://github.com/JulianKemmerer/PipelineC/issues/75) mistakenly include all VHDL files found in the output directory as opposed to just those listed in `vhdl_files.txt`.


3. If you plan to do `--sim` simulation then install one or more simulation tools:
    * **Native Python**: Pypeline HDL comes with a native simulator that can be used with no other install or setup. Provide only the `--sim` flag with no specified simulator and native simulation will be used if possible. 
    * **Modelsim**: Install Modelsim. Make sure the `vsim` executable is in your path or edit the `MODELSIM_PATH` constant defined at the top of [MODELSIM.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/MODELSIM.py). Use the `--modelsim` command line option.
    * **Verilator or CXXRTL**: The easiest install option is via the [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build). Extract the most recent nightly build archive and update the single constant `OSS_CAD_SUITE_PATH` at the top of [OPEN_TOOLS.py](https://github.com/JulianKemmerer/PipelineC/blob/9c4ed94cff24446836ef9f9b30b39f0bd2960c26/src/OPEN_TOOLS.py#L16). Otherwise defaults to executables in user path. Use `--verilator` or `--cxxrtl` command line options.
   * **[cocotb](https://github.com/JulianKemmerer/PipelineC/issues/101)**: See [cocotb install instructions](https://docs.cocotb.org/). Currently only `ghdl` is supported as the simulator. `ghdl` must be in the user path. Use: `--cocotb --ghdl`.
    
    _Use `--sim` or `--sim --comb` for starting simulations._
  

_See `pypelinec -h` for all command line options._ 

# Generate VHDL
1. Write PypelineC code, see repo README for getting started links.
2. Run the tool. `pypelinec your_file.py`.
3. If the tool is stopped before completion you can rerun the tool specifying the same `--out_dir` to try and pick up where you left off. This is good for large designs / long synthesis sweeps.
4. The output of the tool is generated VHDL in the output directory (see `vhdl_files.txt`):
    * **Xilinx Vivado**: A `read_vhdl.tcl` script is also generated
    * **Intel Quartus**: A `pipelinec_top.qip` Quartus IP file is also generated.
    * **Lattice Diamond**: Refer to generated 'top' module project file in the output directory.
    * **GHDL+Yosys+NextPNR**: Refer to generated 'top' module build script `.sh` in the output directory.
    * **Gowin EDA**: Refer to generated 'top' module build `.tcl` script in the output directory.
    * **Efinix Efinity**: Refer to generated 'top' module build script `.sh` and project `.xml` in the output directory.
    * **Cologne Chip Toolchain**: Refer to generated 'top' module build script `.sh` in the output directory.
    * **PyRTL Models**: Refer to generated 'top' module build script `.sh` in the output directory.

# Generate Bitstream

## Existing Projects:

The most simple and flexible way of using PypelineC is to consume only the output VHDL files into an existing bitstream generation build flow (see above section and [Dev Board Setup](https://github.com/JulianKemmerer/PipelineC/wiki/Dev-Board-Setup) for more information).

* **Xilinx Vivado**: Can be done with Vivado Tcl command line like so that removes all old PypelineC files and sources all the newly generated VHDL.

  ```tcl
  remove_files /home/user/pypelinec_output/*;
  source /home/user/pypelinec_output/read_vhdl.tcl;
  ```

* **Intel Quartus**: Refer to generated `pipelinec_top.qip` Quartus IP file in the output directory.
* **Lattice Diamond**: Refer to generated `vhdl_files.txt` and 'top' module project file in the output directory.
* **GHDL+Yosys+NextPNR**: Refer to generated `vhdl_files.txt` and 'top' module build script `.sh` in the output directory.
* **Gowin EDA**: Refer to generated `vhdl_files.txt` and 'top' module files in the output directory.
* **Efinix Efinity**: Refer to generated `vhdl_files.txt` and 'top' module build script `.sh` and project `.xml` in the output directory.
* **Cologne Chip Toolchain**: Refer to generated `vhdl_files.txt` and 'top' module build script `.sh` in the output directory.
* **PyRTL Models**: Refer to generated `vhdl_files.txt` and 'top' module build script `.sh` in the output directory.

## Full Build

However, for some FPGA tools PypelineC also supports running the full build through to the final bitstream generation step.

* **Gowin EDA**: Supply a `.cst` constraints file with pin mapping information using the `--pins` command line argument. By default the flow produces a `top.fs` bitstream file in an output directory like `pypelinec_output/top/impl/pnr/`.
  * Test: `pypelinec ./examples/tool_tests/gowin_bitstream.c --pins ./examples/gowin/blink.cst`
