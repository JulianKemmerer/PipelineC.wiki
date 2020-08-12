This is an in depth break down of a uart loopback design example to show the PipelineC tool flow.

This example is from a series of examples designed for the [Arty Board](https://github.com/JulianKemmerer/PipelineC/wiki/Arty-Board-Examples).


# Source

```c
// TODO
```

# PipelineC Tool Output
## Pipeline Map
The compiler produces a text representation of what operations occur at which point during the pipeline (i.e. how long each operation takes and when). Inputs flow from top to bottom. Functions listed on the same lines are occurring in parallel.

```
Synthesizing function: sys_clk_main
Pipeline Map:
TODO
```

# Throughput Sweep (Uneventful for simple blinking...)
In more advanced examples you will want to use the auto-pipelining features of PipelineC. This [global-variable-using](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables) example cannot be further pipelined, no further latency can be traded off for throughput. Luckily as-written it is expected to run at a maximum of ~TODOMHz, plenty of margin to meet timing on the 100MHz system clock, no further design changes are needed.

```
================== Beginning Throughput Sweep ================================
TODO
================== Writing Results of Throughput Sweep ================================
Done.
```


# VHDL wrapper for Vivado
```vhdl
TODO
```

# Vivado Results

Function elaboration to combinatorial logic:
TODO
Resource usage:
TODO
