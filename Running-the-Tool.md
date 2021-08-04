# Setup

PipelineC is pure python other than calls to the manufacturer specific synthesis tools which need additional setup and configuration. It is possible to run PipelineC without specifying an FPGA part/synthesis tool, _however_ there will be no automatic pipelining or timing feedback  provided for you (i.e. only basic VHDL is generated).

1. Install one or more synthesis tools to enable automatic pipelining and timing closure feedback. Configure:

    * **Xilinx Vivado**: Either set a `XILINX_VIVADO` environment variable (path like `/Xilinx/Vivado/2019.2`) or edit the `VIVADO_DIR` constant at the top of [VIVADO.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/VIVADO.py)
    * **Intel Quartus**: Edit the `QUARTUS_PATH` constant at the top of [QUARTUS.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/QUARTUS.py)
    * **Lattice Diamond**: Edit the `DIAMOND_PATH` and `DIAMOND_TOOL` constants at the top of [DIAMOND.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/DIAMOND.py)
    * **GHDL+Yosys+NextPNR**: Edit the paths at the top of [OPEN_TOOLS.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/OPEN_TOOLS.py).
      * The easiest install option is via the [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build). (Previously-and-maybe-still-whats-up-GHDL? the [FPGA Toolchain](https://github.com/open-tool-forge/fpga-toolchain)). Extract the most recent nightly build archive and update the single constant `FPGA_TOOLCHAIN_PATH` at the top of [OPEN_TOOLS.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/OPEN_TOOLS.py)
    * **Efinix Efinity**: Edit the `EFINITY_PATH` path at the top of [EFINITY.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/EFINITY.py)

2. Optionally supply the `--out_dir` command line argument or edit the `SYN_OUTPUT_DIRECTORY` constant at the top of [SYN.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/SYN.py) (default: in your home dir).
3. If you plan to do Modelsim debugging, install Modelsim and edit the `MODELSIM_PATH` constant defined at the top of [MODELSIM.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/MODELSIM.py). Then see the boolean switches inside the main `src/pipelinec` [source file](https://github.com/JulianKemmerer/PipelineC/blob/553f09d3e07ccfd242be60277a46b936909f7db1/src/pipelinec#L132).


**WARNING: The default tool for Lattice ECP5U+iCE40 parts is set to the GHDL+Yosys+NextPNR flow. See [SYN.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/SYN.py) to change**.

# Generate VHDL
1. Write [PipelineC code](https://github.com/JulianKemmerer/PipelineC/wiki/Digital-Logic-Basics). Examples can be uncommented and included from [main.c](https://github.com/JulianKemmerer/PipelineC/blob/master/main.c).
2. Run the tool. `./src/pipelinec your_file.c`. _Defaults to main.c if file not specified._
3. If the tool is stopped while running, upon next start it attempts to restart where it left off. Good for large designs / long synthesis sweeps. But bad for other yet-to-be-resolved reasons:
    * Stopping the tool after code parsing completes means the code will not be parsed again - delete `your_file.c.parsed` from within `SYN_OUTPUT_DIRECTORY` directories if code is modified after parsing.
    * Stopping the tool during synthesis creates a failing synthesis run log - delete that log file from it's `SYN_OUTPUT_DIRECTORY` before trying again.
    * If all else fails, try removing the `SYN_OUTPUT_DIRECTORY` before running the tool as a sanity check.
      * Ex.`rm -r ~/pipelinec_syn_output/*; ./src/pipelinec`
4. The output of the tool is generated VHDL in the `SYN_OUTPUT_DIRECTORY`.
    * **Xilinx Vivado**: A `read_vhdl.tcl` script is also generated
    * **Intel Quartus**: Refer to generated 'top' module project file, shell and tcl scripts in the output directory. (More info: TODO)
    * **Lattice Diamond**: Refer to generated 'top' module project file in the output directory.
    * **GHDL+Yosys+NextPNR**: Refer to generated 'top' module build script `.sh` in the output directory.
    * **Efinix Efinity**: Refer to generated 'top' module build script `.sh` and project `.xml` in the output directory.

# Generate Bitstream
1. Include the generated PipelineC VHDL files in your project. 

    * **Xilinx Vivado**: Can be done with Vivado Tcl command line like so that removes all old PipelineC files and sources all the newly generated VHDL.

    ```tcl
    remove_files /home/user/pipelinec_syn_output/*;
    source /home/user/pipelinec_syn_output/read_vhdl.tcl;
    ```

    * **Intel Quartus**: Refer to generated vhdl_files.txt and 'top' module project files in the output directory. (More info: TODO)
    * **Lattice Diamond**: Refer to generated vhdl_files.txt and 'top' module project file in the output directory. (More info: TODO)
    * **GHDL+Yosys+NextPNR**: Refer to generated vhdl_files.txt and 'top' module build script `.sh` in the output directory. (More info: TODO)
    * **Efinix Efinity**: Refer to generated vhdl_files.txt and 'top' module build script `.sh` and project `.xml` in the output directory. (More info: TODO)

2. Proceed with normal bitstream generation flow. 
    * PipelineC does not provide clock generation modules or timing constraints for the user. I.e. manufacturer generated clocking modules create constraints, user should make minimal wrapper VHDL module instantiating clock generators and the final connection to board IOs. See the [Xilinx Vivado + Arty Board example project](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/arty). Maybe someday the PipelineC tool will be able to generate the whole top level (clocks, constraints, io wiring, etc) for you...Maybe some day the synthesis tool will take PipelineC description as the top level directly...
