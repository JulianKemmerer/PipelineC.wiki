WORK IN PROGRESS

This page is describes using an [Arty](https://reference.digilentinc.com/programmable-logic/arty-a7/reference-manual) and a [PMOD I2C DAC+ADC standard 1/8 in (3.5mm) stereo audio jacks adapter](https://reference.digilentinc.com/pmod/pmodi2s2/reference-manual) to do basic audio signal processing.

This example is from a series of examples designed for the [Arty Board](https://github.com/JulianKemmerer/PipelineC/wiki/Arty-Board-Examples). See that page for instructions on using the Arty board with PipelineC generated files.

# Setup
Digilent provides reference files: Here is the [.xdc](https://github.com/Digilent/Pmod-I2S2/blob/master/arty-a7-35/src/constraints/Arty-A7-35-Master.xdc) file describing the PMOD ports for the I2S adapter.

Following Digilent's instructions a basic I2S passthrough example was the first step confirmed working. The code for the I2S passthrough, and included top level ports,etc can be seen [here](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/i2s/i2s_passthrough_app.c).