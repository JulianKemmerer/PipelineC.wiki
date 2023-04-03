**WORK IN PROGRESS**

***

This page describes 'shared resource busses': Very similar to system busses like [AXI](https://developer.arm.com/documentation/102202/0300/AXI-protocol-overview), where `managers` make requests to and receive responses from `subordinates`, PipelineC's [shared_resource_bus.h](https://github.com/JulianKemmerer/PipelineC/blob/master/pipelinec/include/shared_resource_bus.h) generic shared bus header is used to create `hosts` that make requests to and receive responses from `devices`. For example, a host might make read+write requests to a RAM device, and that device would send read and write response data back to the host.

# The Shared Bus Wires

A 'shared bus' is obtained by using PipelineC's `#pragma INST_ARRAY` to resolve multiple reads and writes to a single [shared global variable](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables#shared-global-variable-instance-arrays].








