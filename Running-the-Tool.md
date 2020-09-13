# Setup
1. Install one or more synthesis tools.

* **Xilinx Vivado**: Either set a `XILINX_VIVADO` environment variable (path like `/Xilinx/Vivado/2019.2`) or edit the `VIVADO_DIR` constant at the top of [VIVADO.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/VIVADO.py)
* **Intel Quartus**: Edit the `QUARTUS_PATH` constant at the top of [QUARTUS.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/QUARTUS.py)

2. Optionally edit the `SYN_OUTPUT_DIRECTORY` constant at the top of [SYN.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/SYN.py) (default: in your home dir)
3. If you plan to do Modelsim debugging, install Modelsim and edit the `MODELSIM_PATH` constant defined at the top of [MODELSIM.py](https://github.com/JulianKemmerer/PipelineC/blob/master/src/MODELSIM.py)

# Generate VHDL
1. Edit [main.c](https://github.com/JulianKemmerer/PipelineC/blob/master/main.c) for the functionality you desire.
2. Run the tool. `python3 ./src/main.py`
3. The output of the tool is generated VHDL.
* **Xilinx Vivado**: A `read_vhdl.tcl` script for use with Vivado
* **Intel Quartus**: Refer to generated shell and tcl scripts in the output directory. (TODO)

# Generate Bitstream
1. Include the generated PipelineC files in your project. Can be done with Vivado Tcl command line like so that removes all old PipelineC files and sources all the newly generated VHDL.

```tcl
remove_files /home/user/pipelinec_syn_output/*;
source /home/user/pipelinec_syn_output/read_vhdl.tcl;
```

2. Wait a few seconds for Vivado to ask you refresh / update / might ask you to "Refresh Changed Modules".
3. Click "Generate Bitstream" in the bottom left of the Vivado window and follow prompts.
