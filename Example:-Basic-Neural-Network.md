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
      __clk(); // Combinatorial logic dividing marker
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
and the (not shown) maximum finding operation after the loop are combinatorial logic.

However, there is yet another step to take before the design is really practical. Summarizing documentation on [how arrays work](https://github.com/JulianKemmerer/PipelineC/wiki/Arrays): ex. the weight lookup as written in basic C `weight[i][j]` describes pipelineable combinatorial logic for a `MNIST_LABELS*MNIST_IMAGE_SIZE=7840 to one multiplexer` where `i` and `j` are used as the mux selection input. This is a huge chunk of logic for not particular reason, in reality this array is more like RAM/ROM structure.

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

_Do take note that the activation array was not changed into a RAM/ROM structure._ For complex reasons involving reduction of common combinatorial logic, **invoking some `activation_RAM_SP_RF_0()` function multiple times, first for reads, then for later writes is not yet supported**. Instead, for now, the small `activation` `MNIST_LABELS=10 to one de/multiplexing` logic written using basic C arrays is fine to use.

When synthesized on a Xilinx Artix 7 FPGA, the following resources are used:

With a critical path FMAX of ~ MHz:

Simulation:

TODO syn results + sim latency


* break down code, fsm
* Diagram of code hardware
* Simulation runs, latency
* Synthesis, timing, resources
* Next optimizations

https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/mnist/neural_network_fsm.c