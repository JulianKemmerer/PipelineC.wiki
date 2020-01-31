# Setup
1. Install Xilinx Vivado. Either set a `XILINX_VIVADO` environment variable or edit the `VIVADO_DIR` constant at the top of [VIVADO.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/VIVADO.py)
2. Optionally edit the `SYN_OUTPUT_DIRECTORY` constant at the top of [SYN.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/SYN.py) (default: in your home dir)
3. If you plan to do Modelsim debugging, install Modelsim and edit the `MODELSIM_PATH` constant defined at the top of [MODELSIM.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/MODELSIM.py)

# Generate VHDL
1. Edit [main.c](https://github.com/JulianKemmerer/PipelineC/blob/master/main.c) for the functionality you desire.
2. Set the target operating frequency `mhz` by editing the top of [main.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/main.py)
2. Run the tool. `python ./src/main.py`
3. The output of the tool is a generated VHDL and a `read_vhdl.tcl` script for use with Vivado.

# Generate Bitstream
1. Paste those TCL commands into Vivado.
2. Click "Refresh Changed Modules" any time Vivado asks you to.
3. Click on the "Hierarchy" tab of the "Sources" window. Right click on the design and "Refresh Hierarchy".
4. Wait a few seconds for Xilinx to ask you to "Refresh Changed Modules" again.
5. Click "Generate Bitstream" in the bottom left of the Vivado window and follow prompts.

(yes yes yes, want to script this)