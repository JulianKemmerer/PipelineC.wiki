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
      activation[i] += act_inc; // Array RMW (FP add)
    }
}
```
However, as one would _very slowly_ find out running the tool on that code: PipelineC unrolls all loops by default. Essentially the PipelineC tool is preparing combinatorial logic for pipelining. But in this case - the pipeline of the entirely unrolled above functionality is massive: `MNIST_LABELS*MNIST_IMAGE_SIZE=7840`. That means ex. `7840 FP multipliers` for just the `w * scaled_pixel` inner loop operation. (again not shown after the above loop is a softmax like loop to return the `i` of the maximum value in the `activation` array).

Because of the scale of this computation, and limited FPGA resources, it becomes apparent that some sort of iterative approach, dividing the computation into chunks that execute on fewer resources repeatedly over time is appropriate. Thus introducing the [finite state machine style](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style) of writing PipelineC code.

## Basic Finite State Machines

When writing in [FSM style](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style) PipelineC requires at some point using the `__clk()` function to control what is happening sequentially over time in one clock cycle to the next. See FSM style docs for how this works, but summarizing our initial options: Put the `clock in the i loop, or the j loop, or both`?.

Putting the clock in the `i` loop like so:
```c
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
      activation[i] += act_inc; // Array RMW (FP add)
    }
    __clk(); // Combinatorial logic up to here
}
```
means that the entirety of the `j` inner loop still unrolls to combinatorial logic.
That means we are down to only ex. `MNIST_IMAGE_SIZE=784 FP multipliers` for just the `w * scaled_pixel` inner loop operation. The hardware is now ~`MNIST_LABELS=10`x smaller since only inner `j` loop is unrolled. The `i` loop is accomplished iteratively over ~10 clock cycles. Sadly the design scale is still too large to fit into most(all?) FPGAs.

Putting the clock in the `j` loop like so:
```c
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
      activation[i] += act_inc; // Array RMW (FP add)
      __clk(); // Combinatorial logic up to here
    }
}
```
means that roughly only that inner section of loop is combinatorial logic
```
pixel_t p = pixel[j]; // Array lookup
float scaled_pixel = (float)p * (1.0/255.0); // FP mul
float w = weight[i][j]; // Array lookup
float act_inc = w * scaled_pixel; // FP mul
activation[i] += act_inc; // Array RMW (FP add)
```
This is now at a practical design scale.


TODO NEED BOTH CLKS
ALL LOOPS MUST TAKE AT LEAST 1 CLOCK - USE CLK FUNC OR FUNC CALLING CLK FUNC



Adding a second `__clk()` in the `i` loop only like so:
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
      activation[i] += act_inc; // Array RMW (FP add)
      __clk(); // Combinatorial logic up to here
    }
}
```
can help increase fmax but also increases latency


* break down code, fsm
* Diagram of code hardware
* Simulation runs, latency
* Synthesis, timing, resources
* Next optimizations

https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/mnist/neural_network_fsm.c