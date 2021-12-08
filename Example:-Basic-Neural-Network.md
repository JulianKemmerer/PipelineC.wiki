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
However, as one would _very slowly_ find out running the tool on that code: PipelineC unrolls all loops by default. Essentially the PipelineC tool is preparing combinatorial logic for pipelining. But in this case - the pipeline of the entirely unrolled above functionality is massive: `MNIST_LABELS*MNIST_IMAGE_SIZE=7840`. That means ex. `7840 FP multipliers` for just the `w * scaled_pixel` inner loop operation. (again not shown after the above loop is a softmax like loop to return the `i` of the maximum value in the `activation` array).

Because of the scale of this computation, and limited FPGA resources, it becomes apparent that some sort of iterative approach, dividing the computation into chunks that execute on fewer resources repeatedly over time is appropriate. Thus introducing the [finite state machine style](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style) of writing PipelineC code.

## Basic Finite State Machines

When writing in [FSM style](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style) requires at some point using the `__clk()` function to control what is happening sequentially over time in one clock cycle to the next. See FSM style docs for how this works, but summarizing: 

If a for loop is not unrolled, then there must be some marker of where 'this clock' ends when forming the combinatorial logic (otherwise could have combinatorial loops). This essentially means that both the `i` and `j` loops need to use the `__clk()` function at least once(or a call a function that uses __clk() - dont have those here yet). For example:
```c
for(i = 0; i < MNIST_LABELS; i+=1) 
{
    float b = bias[i]; // Array lookup
    activation[i] = b; // Array write
    __clk(); // Combinatorial logic up to here
    for(j = 0; j < MNIST_IMAGE_SIZE; j+=1)
    {
      pixel_t p = pixel[j]; // Array lookup
      float scaled_pixel = (float)p * (1.0/255.0); // FP mul
      float w = weight[i][j]; // Array lookup
      float act_inc = w * scaled_pixel; // FP mul
      activation[i] = activation[i] + act_inc; // Array RMW (FP add)
      __clk(); // Combinatorial logic up to here
    }
}
```
meaning that roughly only the bias lookup
```c
float b = bias[i]; // Array lookup
activation[i] = b; // Array write
```
and the inner section of loop
```c
pixel_t p = pixel[j]; // Array lookup
float scaled_pixel = (float)p * (1.0/255.0); // FP mul
float w = weight[i][j]; // Array lookup
float act_inc = w * scaled_pixel; // FP mul
activation[i] = activation[i] + act_inc; // Array RMW (FP add)
```
are combinatorial logic.
This is now at a practical design scale.

For example, when synthesized on a Xilinx Artix 7 FPGA, the following resources are used:

With a critical path FMAX of ~ MHz:

Simulation:

TODO syn results + sim latency


* break down code, fsm
* Diagram of code hardware
* Simulation runs, latency
* Synthesis, timing, resources
* Next optimizations

https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/mnist/neural_network_fsm.c