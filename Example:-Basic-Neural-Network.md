**This page is a work in progress.**


***

# C Code

Beginning with [Andrew Carter](https://github.com/AndrewCarterUK)'s [MNIST Neural Network in Plain C](https://github.com/AndrewCarterUK/mnist-neural-network-plain-c) the [inference/hypothesis loop](https://github.com/AndrewCarterUK/mnist-neural-network-plain-c/blob/57f00a26fbd4b57be4c81e06d40671fe615d5148/neural_network.c#L60) looks like so:
```c
for (i = 0; i < MNIST_LABELS; i++) {
    activations[i] = network->b[i];
    for (j = 0; j < MNIST_IMAGE_SIZE; j++) {
        activations[i] += network->W[i][j] * PIXEL_SCALE(image->pixels[j]);
    }
}
```

For each label (ten digits 0-9) an activation is initialized to a trained bias value. Then for each pixel, the pixel value multiplied by a trained weight value is accumulated. Not shown is a `softmax` that occurs after this loop to select the maximally activated neuron.

# PipelineC Code

## Initial C copy

A slightly expanded version of the original C code can be compiled by PipelineC:
```c
// Loop computing activation for each label
for(i = 0; i < MNIST_LABELS; i+=1) 
{
    float b = bias[i]; // Array lookup
    activation[i] = b; // Array write
    for(j = 0; j < MNIST_IMAGE_SIZE; j+=1)
    {
      pixel_t p = pixel[j]; // Array lookup
      float scaled_pixel = (float)p * (1.0/255.0); // FP mul
      float w = weight[i][j]; // Array lookup
      float act_inc = w * scaled_pixel; // FP mul
      activation[i] = activation[i] + act_inc; // Array RMW (FP add)
    }
}
```
However, as one would _very slowly_ find out running the tool on that code: PipelineC `unrolls all loops by default`. Essentially the PipelineC tool is preparing combinatorial logic for pipelining. But in this case - the pipeline of the entirely unrolled above functionality is massive: `MNIST_LABELS*MNIST_IMAGE_SIZE=7840`. That means ex. `7840 FP multipliers` for just the `w * scaled_pixel` inner loop operation. (again not shown after the above loop is a softmax like loop to return the `i` of the maximum value in the `activation` array).

Because of the scale of this computation, and limited FPGA resources, it becomes apparent that some sort of iterative approach, dividing the computation into chunks that execute on fewer resources repeatedly over time is appropriate. Thus introducing the [finite state machine style](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style) of writing PipelineC code.

## Basic Finite State Machines

Writing in [FSM style PipelineC](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style) requires at some point using the `__clk()` function to control what is happening sequentially over time in one clock cycle to the next. See FSM style docs for how this works, but summarizing: 

If a for loop is not unrolled, then there must be some marker of where 'this clock' ends when forming the combinatorial logic (otherwise could have combinatorial loops). This essentially means that both the `i` and `j` loops need to use the `__clk()` function at least once(or a call a function that uses __clk() - dont have those here yet). For example:
```c
for(i = 0; i < MNIST_LABELS; i+=1) 
{
    __clk(); // Combinatorial logic dividing marker
    float b = bias[i]; // Array lookup
    activation[i] = b; // Array write
    for(j = 0; j < MNIST_IMAGE_SIZE; j+=1)
    {
      __clk(); // Combinatorial logic dividing marker
      pixel_t p = pixel[j]; // Array lookup
      float scaled_pixel = (float)p * (1.0/255.0); // FP mul
      float w = weight[i][j]; // Array lookup
      float act_inc = w * scaled_pixel; // FP mul
      activation[i] = activation[i] + act_inc; // Array RMW (FP add)
    }
}
__clk(); // Combinatorial logic dividing marker
```
meaning that roughly only the bias lookup
```c
float b = bias[i]; // Array lookup
activation[i] = b; // Array write
```
the inner section of loop
```c
pixel_t p = pixel[j]; // Array lookup
float scaled_pixel = (float)p * (1.0/255.0); // FP mul
float w = weight[i][j]; // Array lookup
float act_inc = w * scaled_pixel; // FP mul
activation[i] = activation[i] + act_inc; // Array RMW (FP add)
```
(and the not shown maximum finding operation after the loop) are `parallel combinatorial logic`.

However, there is yet another step to take before the design is really practical. Summarizing documentation on [how arrays work](https://github.com/JulianKemmerer/PipelineC/wiki/Arrays): ex. the weight lookup as written in basic C `weight[i][j]` describes pipelineable combinatorial logic for a `MNIST_LABELS*MNIST_IMAGE_SIZE=7840 to one multiplexer` where `i` and `j` are used as the mux selection input. This is a huge chunk of logic for no particular reason, in reality this array 'memory' can be limited to being a more efficient single cycle RAM/ROM structure.

# Synthesis Friendly RAMs/ROMs

As opposed to [massive arrays](https://github.com/JulianKemmerer/PipelineC/wiki/Arrays) it is best to put  weights, biases, etc into more appropriate RAMs/ROMs. PipelineC has [built in RAM/ROM functions](https://github.com/JulianKemmerer/PipelineC/wiki/Automatically-Generated-Functionality#rams) that are structured to map directly to RAMs/ROMs synthesis tools expect. For example, the weight lookup related code looks like:
```c
// Flatten two indices into one dimensional array
uint32_t addr = i*MNIST_IMAGE_SIZE + j;
...
// RAM built in function
//   Address, write data, write enable
weight_i_j = weight_RAM_SP_RF_0(addr, 0.0, 0);
// RAM Single Port Read First 0 Cycle (comb. logic)
// Write port is unused - is actually a ROM
```
doing something similar for bias and pixel lookups make this design practical to synthesize now.

```c
// Loop computing activation for each label
for(i = 0; i < MNIST_LABELS; i+=1) 
{
    __clk(); // Combinatorial logic dividing marker
    float b = bias_RAM_SP_RF_0(i, 0.0, 0); // ROM lookup
    activation[i] = b; // Array write
    for(j = 0; j < MNIST_IMAGE_SIZE; j+=1)
    {
      __clk(); // Combinatorial logic dividing marker
      pixel_t p = pixel_RAM_SP_RF_0(j, 0, 0); // ROM lookup
      float scaled_pixel = (float)p * (1.0/255.0); // FP mul
      float w = weight_RAM_SP_RF_0(i*MNIST_IMAGE_SIZE + j, 0.0, 0); // ROM lookup
      float act_inc = w * scaled_pixel; // FP mul
      activation[i] = activation[i] + act_inc; // Array RMW (FP add)
    }
}
__clk(); // Combinatorial logic dividing marker
```

_Do take note that the activation array was not changed into a RAM/ROM structure._ All combinatorial logic (ex. built in RAM functions) create a new function instance per invocation/call in code. **Using some `activation_RAM_SP_RF_0()` function multiple times, first for reads, then for later writes does not work as expected / is not yet addressed here**. Instead, for now, the relatively small `activation` `MNIST_LABELS=10 to one de/multiplexing` logic written using basic C arrays is fine to use.

# Initial Results 

Simulation:

Starting up a [simulation](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool) with `--sim --comb --modelsim` shows that the inner `j` loop takes 1 clock cycle each:
![sim1](https://imgur.com/AOw9ehL.png)

Since `MNIST_LABELS*MNIST_IMAGE_SIZE=7840` it will take ~`7840 cycles` to complete the state machine. But how long is my clock cycle?

Synthesis:

When synthesized on a Xilinx Artix 7 FPGA, the critical path has an `FMAX of ~20MHz`:
```
Source:          ...[j][0]/C 
Destination:     ...[activation][0][30]/D
Data Path Delay: 41.262ns  (logic 20.486ns (49.649%)  route 20.776ns (50.351%))
Logic Levels:    50  (CARRY4=13 DSP48E1=4 LUT1=2 LUT2=3 LUT3=3 LUT4=3 LUT5=6 LUT6=15 RAMS32=1)
```
Meaning that the operating frequency is most limited by the amount of logic+routing it takes to determine an `activation` array value based on some `j` value. This is very likely the long read-modify-write path `activation[i] = activation[i] + act_inc; // Array RMW (FP add)` in code.

Resources used - _hello bulky FP32 in FPGA_
```
Report Cell Usage: 
+------+----------+------+
|      |Cell      |Count |
+------+----------+------+
|1     |CARRY4    |   144|
|2     |DSP48E1   |     4|
|3     |LUT1      |    71|
|4     |LUT2      |   125|
|5     |LUT3      |   462|
|6     |LUT4      |   529|
|7     |LUT5      |   546|
|8     |LUT6      |  1365|
|9     |MUXF7     |   120|
|10    |RAM128X1S |    32|
|11    |RAM16X1S  |    40|
|12    |RAM256X1S |   984|
|13    |RAM32X1S  |    32|
|14    |FDRE      |   539|
+------+----------+------+
```

Rounding to a `~22MHz = 45 ns period` clock, this FSM taking ~`7840 cycles` means the `total latency` of the state machine, the time to infer one MNIST image->label, is ~`45ns*7840=352.8 us` (2800 frames per second?). 


Next optimizations - space/time -
 try to increase fmax first? Can do but adds latency? Try it anyway
 Then come back to do multiple instance/ space - start off with how comb logic duplication is not shared
Diagram of code hardware when multiple instances makes more sense since fsms are comb logic blobs

https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/mnist/neural_network_fsm.c