**WORK IN PROGRESS**

***

This page will describe the current state of PipelineC+[Xilinx Vitis](https://www.xilinx.com/products/design-tools/vitis/vitis-platform.html) integration.

The files discussed here are in the PipelineC repo at [examples/vitis_import](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/vitis_import).


***

Begins with Bartus's work in https://github.com/JulianKemmerer/PipelineC/pull/127

```
These scripts are used to generate Vitis HLS IP's that transfer data to/from PipelineC generated IP. 
Streaming interfaces are used as communication channel. PipelineC IP is packaged as .XO and connected with Vitis at linking stage.
```