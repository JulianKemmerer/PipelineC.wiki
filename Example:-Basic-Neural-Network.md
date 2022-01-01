**This page is a work in progress.**

Need Diagram of code hardware when multiple instances makes more sense since fsms are comb logic blobs
Comb logic drawing for inner loop, show duplicated N times

https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/mnist/neural_network_fsm.c


***

This page describes design iterations from basic C code to working FPGA implementation of a basic single layer neural net inference computation (MNIST).

* [C Code]
* [PipelineC Code]
  * [Basic FSMs]
  * [Memory, Arrays, RAMs, ROMs, etc]
* [Initial Results]
* [Lower Latency]
* [Higher Throughput]
  * [Auto-pipelining]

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
However, as one would _very slowly_ find out running the tool on that code: PipelineC `unrolls all loops by default`. Essentially the PipelineC tool is preparing [combinatorial logic](https://en.wikipedia.org/wiki/Pure_function) for pipelining. But in this case - the pipeline of the entirely unrolled above functionality is massive: `MNIST_LABELS*MNIST_IMAGE_SIZE=7840`. That means ex. `7840 FP multipliers` for just the `w * scaled_pixel` inner loop operation. (again not shown after the above loop is a softmax like loop to return the `i` of the maximum value in the `activation` array).

Because of the scale of this computation, and limited FPGA resources, it becomes apparent that some sort of iterative approach, dividing the computation into chunks that execute on fewer resources repeatedly over time is appropriate. Thus introducing the [finite state machine style](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style) of writing PipelineC code.

## Basic Finite State Machines

Writing in [FSM style PipelineC](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style) requires at some point using the `__clk()` function to control what is happening sequentially over time in one clock cycle to the next. See FSM style docs for how this works, but summarizing: 

If a for loop is not unrolled, then there must be some marker of where 'this clock' ends when forming the combinatorial logic of each loop iteration (otherwise could have combinatorial loops). This essentially means somewhere in the loop body(s) there needs to be one or more `_clk()` function. For example:
```c
for(i = 0; i < MNIST_LABELS; i+=1) 
{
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
(and the not shown final maximum finding operation after the loop) are `combinatorial logic`.

However, there is yet one more step regarding memory/arrays/RAMs/etc before the design is really practical for synthesis.

## Synthesis Friendly RAMs/ROMs

Summarizing documentation on [how arrays work](https://github.com/JulianKemmerer/PipelineC/wiki/Arrays): ex. the weight lookup as written in basic C `weight[i][j]` describes pipelineable [combinatorial logic](https://en.wikipedia.org/wiki/Pure_function) for a `MNIST_LABELS*MNIST_IMAGE_SIZE = 7840 to one multiplexer` where `i` and `j` are used as the mux selection input. This is a huge chunk of logic for no particular reason, in reality this array 'memory' can be limited to being a more efficient single port RAM/ROM structure.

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
```

_Do take note that the activation array was not changed into a RAM/ROM structure._ All combinatorial logic (ex. built in RAM functions) create a new function instance per invocation/call in code. **Using some `activation_RAM_SP_RF_0()` function multiple times, first for reads, then for later writes does not work as expected / is not yet addressed here**. Instead, for now, the relatively small `activation` `MNIST_LABELS=10 to one de/multiplexing` logic written using basic C arrays is fine to use.

# Initial Results 

## Simulation

Starting up a [simulation](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool) with `--sim --comb --modelsim` shows that the inner `j` loop takes 1 clock cycle each:
![sim1](https://imgur.com/AOw9ehL.png)

Since `MNIST_LABELS*MNIST_IMAGE_SIZE=7840` it will take ~`7840 cycles` to complete the state machine. But how long is each clock cycle?

## Synthesis

When synthesized on a Xilinx `xc7a35ticsg324-1l` Artix 7 FPGA, the critical path has an `FMAX of ~22MHz`:
```
Source:          ...[j][0]/C 
Destination:     ...[activation][0][20]/D
Data Path Delay: 41.428ns  (logic 19.422ns (46.882%)  route 22.006ns (53.118%))
Logic Levels:    48  (CARRY4=11 DSP48E1=4 LUT1=2 LUT2=2 LUT3=1 LUT4=3 LUT5=8 LUT6=16 RAMS32=1)
```
Meaning that the operating frequency is most limited by the amount of logic+routing it takes to determine an `activation` array value based on some `j` value. This is very likely the long read-modify-write path `activation[i] = activation[i] + act_inc; // Array RMW (FP add)` in code (where `act_inc` depends on `j`).

Resources used - _hello bulky FP32 in FPGA_
```
Report Cell Usage: 
+------+----------+------+
|      |Cell      |Count |
+------+----------+------+
|1     |CARRY4    |   144|
|2     |DSP48E1   |     4|
|3     |LUT1      |    71|
|4     |LUT2      |   123|
|5     |LUT3      |   240|
|6     |LUT4      |   655|
|7     |LUT5      |   690|
|8     |LUT6      |  1291|
|9     |MUXF7     |   120|
|10    |RAM128X1S |    32|
|11    |RAM16X1S  |    40|
|12    |RAM256X1S |   984|
|13    |RAM32X1S  |    32|
|14    |FDRE      |   489|
+------+----------+------+
```

Rounding to a `~22MHz = 45 ns period` clock, this FSM taking ~`7840 cycles` means the `total latency` of the state machine, the time to infer one MNIST image->label, is ~`45ns*7840=352.8 us` (2800 frames per second?). 


# Lower Latency

Computation can be spread out across space/time|resources/latency. The lowest possible latency implementation would have the entire unrolled computation in combinatorial logic - however this also uses prohibitively many resources for implementation in hardware. Instead consider the options available for lowering the latency of the current design:

## Lower latency by doing N times more 'work' per loop

Consider how the existing inner loop does a single `w * scaled_pixel` multiplication per `j` loop iteration. If instead `each j loop does N times more work`, i.e. N weight*pixel multiplications, then it would take N times fewer iterations of the `j` loop to complete the computation.

In order to do N weight*pixel multiplications in parallel you must change the code to operate on N pixels and weights at a time. For ex. a _BAD_ code modification to read multiple pixels at the same time:

```c
// 2 pixels at a time with two copies of the pixel RAM
pixel_t pixel0 = pixel_RAM_SP_RF_0(j, 0, 0); // ROM lookup
pixel_t pixel1 = pixel_RAM_SP_RF_0(j+1, 0, 0); // ROM lookup
...
// loop j+=2
```
The above snippet shows invoking the `pixel_RAM` built in function twice. This does read two pixel values in parallel, but wastefully uses two copies of the same single port RAM.

Instead divide memory into groups of N values at a time. I.e. Use structs that each contain N values, this way a single instance of a single port RAM can be used instead.

```c
typedef struct n_pixels_t
{
  pixel_t data[N_PIXELS_PER_ITER];
}n_pixels_t;
...
static n_pixels_t pixel[(MNIST_IMAGE_SIZE/N_PIXELS_PER_ITER)];
...
for(j = 0; j < (MNIST_IMAGE_SIZE/N_PIXELS_PER_ITER); j+=1)
{
  ...
  // ROM lookup
  n_pixels_t pixels = pixel_RAM_SP_RF_0(j, null_pixels, 0); 
  ...
}
```
In the above code there are `N_PIXELS_PER_ITER` times fewer `j` loop iterations because each iteration reads `N_PIXELS_PER_ITER` pixel values from a single RAM instance at the same time.

A similar structure is used for the weights RAM. After having N pixels and weights read from memory a loop is used to do the `N` parallel `weight * pixel` multiplications:

```c
// Compute N activation increments, W*Pixel in parallel
float act_increments[N_PIXELS_PER_ITER];
uint32_t n_iter;
for(n_iter=0; n_iter<N_PIXELS_PER_ITER; n_iter+=1)
{
  float scaled_pixel = (float)pixels.data[n_iter] * (1.0/255.0); // FP mul
  float act_inc = weights.data[n_iter] * scaled_pixel; // FP mul
  act_increments[n_iter] = act_inc;
}
```

Since there are now N activation increment values, those must be summed into the `activation[i]` array index similar to the original single increment `activation[i] = activation[i] + act_inc`.

```c
// Sum the increments (built in binary tree function)
float act_inc_total = float_array_sum(act_increments);
// And do the final Array RMW (FP add)
activation[i] = activation[i] + act_inc_total;
```

The entire N-times wider code looks like:

```c
// Loop computing activation for each label
for(i = 0; i < MNIST_LABELS; i+=1) 
{
    float b = bias_RAM_SP_RF_0(i, 0.0, 0); // ROM lookup
    activation[i] = b; // Array write
    for(j = 0; j < (MNIST_IMAGE_SIZE/N_PIXELS_PER_ITER); j+=1)
    {
      __clk(); // Combinatorial logic dividing marker
      n_pixels_t pixels = pixel_RAM_SP_RF_0(j, null_pixels, 0); // ROM lookup
      // ROM lookup
      n_floats_t weights = weight_RAM_SP_RF_0(i*(MNIST_IMAGE_SIZE/N_PIXELS_PER_ITER) + j, null_floats, 0); 
      // Compute N activation increments, W*Pixel in parallel
      float act_increments[N_PIXELS_PER_ITER];
      uint32_t n_iter;
      for(n_iter=0; n_iter<N_PIXELS_PER_ITER; n_iter+=1)
      {
        float scaled_pixel = (float)pixels.data[n_iter] * (1.0/255.0); // FP mul
        float act_inc = weights.data[n_iter] * scaled_pixel; // FP mul
        act_increments[n_iter] = act_inc;
      }
      // Sum the increments (built in binary tree function)
      float act_inc_total = float_array_sum(act_increments);
      // And do the final Array RMW (FP add)
      activation[i] = activation[i] + act_inc_total;
    }
}
```

### Hardware Results

Since there are now N weight*pixel multiplications existing as parallel combinatorial logic (used in each `j` loop iteration) it is expected that resources will scale `linearly with N`. However there are also more addition operators used to sum the N activation increments: a binary tree via built in `float_array_sum` function; expected to grow in resources like `log2(N)`.

Its not just the _amount_ of additional resources that is important but also the _structure/dataflow_ of the resources: Each of the N weight*pixel multiplications occurs in parallel, meaning the total delay/depth of the combinatorial logic for the entire `for(n_iter=0; n_iter<N_PIXELS_PER_ITER; n_iter+=1)` loop does not vary (~in theory) with increasing N - it is always as deep/long as one multiply operation. That would mean the depth/critical path/FMAX of the circuit to be roughly the same as N increases. _However_ the extra addition operators used in `float_array_sum` do not all occur in parallel, they are arranged in a binary tree, and such a tree has a depth that grows like `log2(N)`. This means we expect the critical path to grow / FMAX to decrease in a way that in more prominent for smaller N and less for larger N.

Below is a table of trying various N `N_PIXELS_PER_ITER` values:
![nwide](https://imgur.com/qziJG8q.png)

In this way it is possible to lower latency by scaling up resource usage up to what chip resources allow.

## Lower latency by dividing loop iterations into N parallel 'threads'

Designs are often limited in resources/space (and/or are not focusing exclusively on latency). In this situation smaller chunks of resources (combinatorial logic here) are used repeatedly over time to accomplish the same overall computation just in a longer time (ex. inner loop reused as opposed to unrolled/resource duplication). Doing so accumulates extra latency as measured in clock cycles but not necessarily in absolute time. These smaller chunks of combinatorial logic create shorter timing paths and can, if structured correctly, allow the design to run at a faster FMAX clock rate. 

For example: consider the long read-modify-write path `activation[i] = activation[i] + act_inc; // Array RMW (FP add)` that showed up as the critical path limiting FMAX to ~22MHz in the original example. It is possible to split the read, modify(FP add), and write into separate cycles by moving+adding clock cycles:

```c
// j loop body
pixel_t p = pixel_RAM_SP_RF_0(j, 0, 0); // ROM lookup
float scaled_pixel = (float)p * (1.0/255.0); // FP mul
float w = weight_RAM_SP_RF_0(i*MNIST_IMAGE_SIZE + j, 0.0, 0); // ROM lookup
float act_inc = w * scaled_pixel; // FP mul
float read_act = activation[i]; // Array read
__clk(); 
float write_act = read_act + act_inc; // FP Add
__clk(); 
activation[i] = write_act; // Array write
```

Doing so increases the latency of the inner `j` loop, now taking 2 cycles the total latency is ~7840*2=`15680 cycles`. However the design can now run at an `FMAX of ~35MHz` (~28ns critical path):

```
Source:          ...[state_regs][i][3]/C
Destination:     ...[state_regs][act_inc][28]/D
Data Path Delay: 27.523ns  (logic 16.165ns (58.733%)  route 11.358ns (41.267%))
Logic Levels:    24  (CARRY4=8 DSP48E1=4 LUT2=1 LUT5=7 LUT6=3 RAMS32=1)
```
thus `total latency is not twice as long` but instead only `~28ns*15680 cycles = 439.04 us ~1.2x longer` than original `352.8 us @ ~22MHz`.

With no further changes, this is not really beneficial. There is a faster clock, but it takes an overall longer latency to perform the inference calculation lowering overall throughput as well.

However, consider the current wastefulness of having just a single 'thread' of the finite state machine existing in the design. In the code below there are three chunks of combinatorial logic that are used sequentially, array read, FP add, array write.

```c
float read_act = activation[i]; // Array read during clock 0
__clk(); 
float write_act = read_act + act_inc; // FP Add during clock 1
__clk(); 
activation[i] = write_act; // Array write during clock 2
```

The physical hardware for each step, ex. the FP adder, is sitting idle while the FSM is off doing other steps, ex. doing the reads and writes. Why not allow the sharing of those resources to be used during idle time?

### Single Instance FSMs

In order to share a resource you need to override PipelineC's default behavior of creating new duplicate hardware for each function call. Instead specify that certain functions exist as a [single instance](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style) to be shared by many call locations.

```c
// Read or write activation RAM
float rw_act(uint32_t i, float write_data, uint1_t write_enable)
{
  static float act[MNIST_LABELS]; // init to zeros
  // RAM built in function
  return act_RAM_SP_RF_0(i, write_data, write_enable);
}
// Only one fsm can run this func at a time
// (only a single rw_act module will exist)
#include "rw_act_SINGLE_INST.h"
```

As was mentioned earlier, using some built in RAM function like `act_RAM_SP_RF_0` multiple times to do read and writes would create multiple instances of the RAM / incorrect behavior. Instead, as signaled by the `#include` above, only a single `rw_act` function and `float act[MNIST_LABELS]` `act_RAM` RAM will exist.

Helper functions were added to read/write/increment values using the single instance `rw_act`:
```c
float get_act(uint32_t i)
{
  float unused_write_val;
  float act = rw_act(i, unused_write_val, 0);
  return act;
}
void set_act(uint32_t i, float val)
{
  rw_act(i, val, 1);
}
void inc_act(uint32_t i, float inc)
{
  float act = get_act(i); // rw_act RAM read
  act += inc; // FP Add
  set_act(i, act); // rw_act RAM write
}
```

The remaining code rewritten with such functions looks like so:
```c
for(i = 0; i < MNIST_LABELS; i+=1) 
{
    float bias = get_bias(i); // Memory lookup
    set_act(i, bias); // Memory write 
    for(j = 0; j < MNIST_IMAGE_SIZE; j+=1)
    {
      pixel_t pixel = get_pixel(j); // Memory lookup
      float scaled_pixel = (float)pixel * (1.0/255.0); // FP mult
      float weight = get_weight(i, j); // Memory lookup
      float act_inc = weight * scaled_pixel; // FP mul weight * scaled_pixel
      inc_act(i, act_inc); // Memory RMW
    }
}
```

#### Hardware Results

![lineimage](https://imgur.com/1OMPDWcl.png)

![sim2](https://imgur.com/eFETObS.png)

In a simulation of the still 'single threaded' code it can be seen that the inner `j` loop now takes 4 cycles per iteration. Tracking the state by line numbers, the above image shows 1 clock each for `get_pixel|line 24` and `get_weight|line 126` (includes the comb logic in between those func calls too). `inc_act|line 128` contains a call to `get_act` and `set_act` and thus takes 2 cycles.

Synthesizing this design shows a `critical path delay ~35ns ~= 28MHz FMAX`. making the total latency `~7840 j loops * 4 cycles = 31360 cycles @ 28MHz ~= 1097us` about ~3x longer than the original FSM design. However now resources are ready to be shared.

### Multiple 'Threads' of an FSM with Shared Resources

As opposed to having one `inference_fsm_shared` function where `i` and `j` go from zero to their upper bounds as show below:

```c
uint32_t inference_fsm_shared()
{
  static uint32_t i; // Label
  static uint32_t j; // Per image pixel
  for(i = 0; i < MNIST_LABELS; i+=1) 
  {
      for(j = 0; j < MNIST_IMAGE_SIZE; j+=1)
      {
```

The function signature can be modified to accept range bounds for the loops:

```c
uint32_t inference_fsm_shared(
  uint32_t thread_id,
  uint32_t i_start, uint32_t i_end,
  uint32_t j_start, uint32_t j_end
)
{
  static uint32_t i; // Label
  static uint32_t j; // Per image pixel
  for(i = i_start; i < i_end; i+=1) 
  {
      for(j = j_start; j < j_end; j+=1)
      {
```

Up until now the top level 'wrapper' of the inference FSM was not shown. However at this point it becomes interesting as there will be N instances of `inference_fsm_shared` setup to run in parallel:

```c
uint32_t inference_fsm_shared_wrapper()
{
  static uint1_t thread_dones[N_THREADS];
  uint32_t tid;
  for(tid=0;tid<N_THREADS;tid+=1)
  {
    inference_fsm_shared_INPUT_t thread_input;
    thread_input.thread_id = tid;
    thread_input.i_start = tid*(MNIST_LABELS/N_THREADS);
    thread_input.i_end = (tid+1)*(MNIST_LABELS/N_THREADS);
    thread_input.j_start = 0;
    thread_input.j_end = MNIST_IMAGE_SIZE;
    thread_input.input_valid = !thread_dones[tid];
    thread_input.output_ready = 1;
    inference_fsm_shared_OUTPUT_t thread_output = inference_fsm_shared_FSM(thread_input);
    if(thread_output.output_valid)
    {
      thread_dones[tid] = 1;
      ...
    }
  }
  ...
}
```

The `i` loop has been divided `N_THREADS` times while the `j` loop bounds remain the same. Simulating with `N_THREADS=2`:

![sim3](https://imgur.com/wYGudZ3.png)

Similar to the single threaded version, each inner `j loop takes 4 cycles`. However there are now `two instances` of the FSM. One with `i` bounds 0->4, and the other other 5->10. The two threads start in lock step, upon reaching a shared resource `get_bias|line 124` only `Thread 1` enters/returns from that FSM and moves onto `set_act|line 125`. `Thread 0` waits doing `get_bias|line 124` until it gets its turn in the following cycle. The total latency is `~7840 j loops * 4 cycles = 31360 cycles / N_THREADS=2 = 15680 cycles`. Synthesis shows a critical path delay of ~35 Ns ~= `~28 MHz`, meaning that the total latency is `35 ns * 15680 cycles = 548.8 us`. About ~1.5x longer than the original FSM design.

`MNIST_LABELS=10` is also divisible by `N_THREADS=5`. However, summarizing best practices for [FSM style shared resources](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style), consider that it takes just ~2 logical steps `get_act -> FP add -> set_act` 
```c
float read_act = get_act(i); // rw_act RAM read
float write_act = read_act + inc; // FP Add
set_act(i, write_act); // rw_act RAM write
```
before the next step/clock `requires use of the same resource again`: the activation RAM. Having more threads than logical states/steps between resource access does not leave room for all threads to be running at the same time. Instead threads compete for resources and end up accumulating extra latency waiting around to take their turn. The additional latency decreases overall throughput down from an the ideal, 5x improvement expected. This is as opposed to how the `N_THREADS=2` example can 'fit' round-robin style into sharing the `inc_act` functionality without accumulating excess latency waiting to share resources.

![sim5thread](https://imgur.com/d74korK.png)

As was expected with `N_THREADS=5` they spend many cycles all waiting for access to activation memory `rw_act` shared single instance via the `inc_act` function|`inc_act_FSM` state(which accesses the RAM twice). No longer does each thread's `j` loop take a fixed amount of time (4 cycles), instead, the threads repeatedly access the same activation memory shared resource, spending significant time waiting for other threads to finish. The `j` loop now takes on average `~11 clock cycles`. The total latency is `~7840 j loops * 11 cycles = 86240 cycles / N_THREADS=5 = 17248 cycles`. Synthesis shows a critical path delay of ~40 Ns ~= `25 MHz`, meaning that the total latency is `40 ns * 17248 cycles = 689.92 us`. About ~1.96x longer than the original FSM design.

What this shows is that the current code structure (access patterns of resources, etc) does not really benefit from more than two simultaneous state machine threads. Even having two threads was questionable and would need more work to be an improvement really. There are many other structural improvements that could be made in regards to number of resources and access patterns. As an one example: allowing multiple threads to simultaneously read and write activation memory, ex. during `inc_act` (or any memory read-modify-write) can be done safely if the memory addresses are not shared. Similar for other read-only memory like bias+weights memory, dont need to be strictly sequential/one at a time when doing memory lookups. For more information on how neural nets are spread out over space/time with various access patterns check out [this video from Hot Chip 33](https://youtu.be/nwum1ZaDZ-w).

Finally, it hasn't been mentioned that, instead of N threads trying to compute one thing faster, a similar structure could be used to do N separate inference computations in parallel (as opposed to one inference done N times faster).


## Lower Latency using both methods

Combining the 'N times wider inner j loop' code and the 'N threads' code looks like so:

```c
thread_input.i_start = tid*(MNIST_LABELS/N_THREADS);
thread_input.i_end = (tid+1)*(MNIST_LABELS/N_THREADS);
thread_input.j_start = 0;
thread_input.j_end = MNIST_IMAGE_SIZE/N_PIXELS_PER_ITER;
```
FSM threads split the `i` loop, while extra work is done per `j` loop iteration.

```c
for(i = i_start; i < i_end; i+=1) 
{
    float bias = get_bias(i); // Memory lookup
    set_act(i, bias); // Memory write 
    for(j = j_start; j < j_end; j+=1)
    {
      n_pixels_t pixels = get_pixels(j); // Memory lookup
      n_floats_t weights = get_weights(i, j); // Memory lookup
      // Compute N activation increments, W*Pixel in parallel
      float act_increments[N_PIXELS_PER_ITER];
      uint32_t n_iter;
      for(n_iter=0; n_iter<N_PIXELS_PER_ITER; n_iter+=1)
      {
        float scaled_pixel = (float)pixels.data[n_iter] * (1.0/255.0); // FP mul
        float act_inc = weights.data[n_iter] * scaled_pixel; // FP mul
        act_increments[n_iter] = act_inc;
      }
      // Sum the increments (built in binary tree function)
      float act_inc_total = float_array_sum(act_increments);
      inc_act(i, act_inc_total); // Memory RMW
    }
}
```
As written the inner `j` loop takes 4 cycles. With `N_THREADS=2` and `N_PIXELS_PER_ITER=8` the total latency is `~7840/N_PIXELS_PER_ITER=8 j loops * 4 cycles = 3920 cycles / N_THREADS=2 = 1960 cycles`. Synthesis shows a critical path delay of ~90 Ns ~= `11MHz`, meaning that the total latency is `90 ns * 1960 cycles = 176.4 us`. About `2x faster` than the original FSM design.

Looking to reduce latency, the ROM lookups for `get_pixels` and  `get_weights` can occur in parallel. As written above they are two sequential FSM function calls taking at least 1 clock cycle each. The can be combine into a single FSM function call accessing both memory instances in parallel:

```c
typedef struct n_floats_and_pixels_t
{
  n_floats_t floats;
  n_pixels_t pixels;
}n_floats_and_pixels_t;
n_floats_and_pixels_t get_weights_and_pixels(uint32_t i, uint32_t j)
{
  n_floats_and_pixels_t rv;
  
  // Weights lookup
  // Flatten two indicies into one dimensional array
  uint32_t addr = i*(MNIST_IMAGE_SIZE/N_PIXELS_PER_ITER) + j;
  static n_floats_t weight[MNIST_LABELS*(MNIST_IMAGE_SIZE/N_PIXELS_PER_ITER)] = 
    #include "random_weights_by_8.c"
  ;
  // RAM built in function
  n_floats_t unused_float_write_data;
  rv.floats = weight_RAM_SP_RF_0(addr, unused_float_write_data, 0);
  //return weight[i][j];
  
  // Pixel lookup
  static n_pixels_t pixel[(MNIST_IMAGE_SIZE/N_PIXELS_PER_ITER)] = 
    #include "random_pixels_by_8.c"
  ;
  // RAM built in function
  n_pixels_t unused_pixel_write_data;
  rv.pixels = pixel_RAM_SP_RF_0(j, unused_pixel_write_data, 0);
  //return pixel[j];
  
  return rv;
}
#include "get_weights_and_pixels_SINGLE_INST.h"
```
and used in code as such:
```c
// Memory lookups, two in parallel
n_floats_and_pixels_t weight_and_pixels = 
  get_weights_and_pixels(i, j);
n_floats_t weights = weight_and_pixels.floats;
n_pixels_t pixels = weight_and_pixels.pixels;
```
This lowers the latency of a single thread's inner `j` loop down to 3 cycles.

### Lower latency via reducing delay of critical path

Having ~'maxed out' resource usage with `N_THREADS=2` and `N_PIXELS_PER_ITER=8`, any remaining latency reduction needs to come from increasing operating frequency. The critical path of the current design looks like so:
```
Source:          ...[FSM_STATE][4]/C
Destination:     ...[act_inc_total][21]/D           
Data Path Delay: 83.945ns  (logic 31.660ns (37.715%)  route 52.285ns (62.285%))
Logic Levels:    109  (CARRY4=31 DSP48E1=3 LUT1=3 LUT2=2 LUT3=5 LUT4=6 LUT5=9 LUT6=49 RAMS32=1)
```
meaning that the current operating frequency limiting computation involves using the `FSM_STATE` (i.e. what line of code is executing) to determine the `act_inc_total` value. This is certainly the large `float act_inc_total = float_array_sum(act_increments)` operation done as combinatorial logic.

To reduce that path, the array sum can be rewritten to spit the computation into two combinatorial logic chunks ex:
```c
float two_clock_array_sum8(float act_increments[8])
{
  float partial_sums[4];
  partial_sums[0] = act_increments[0] + act_increments[1];
  partial_sums[1] = act_increments[2] + act_increments[3];
  partial_sums[2] = act_increments[4] + act_increments[5];
  partial_sums[3] = act_increments[6] + act_increments[7];
  __clk();
  float next_partial_sums[2];
  next_partial_sums[0] = partial_sums[0] + partial_sums[1];
  next_partial_sums[1] = partial_sums[2] + partial_sums[3];
  // Could alternatively do __clk(); here
  float rv = next_partial_sums[0] + next_partial_sums[1];
  return rv;
}
```
this brings the latency back to 4 cycles per `j` iteration, but reduces the critical path to ~`45ns`, increasing the operating frequency to ~`22MHz`. With `N_THREADS=2` and `N_PIXELS_PER_ITER=8` the total latency is `~7840/N_PIXELS_PER_ITER=8 j loops * 4 cycles = 3920 cycles / N_THREADS=2 = 1960 cycles`. The total latency is `45 ns * 1960 cycles = 88.2 us`. About `4x faster` than the original FSM design.

There are still slight improvements in FMAX that can come from down getting down to a critical path of ~1 operations ~= 1 FP adder ~= 20ns. However, each time the path length is reduced by inserting a `__clk()`, the latency increases as well. The conclusion of these latency focused sections being that, it is possible to do low latency designs with multiple FSM threads operating over multiple clock cycles but ultimately the lowest latency design will always be dumb, simply, big, combinatorial logic chunks. As was discussed for this example: in theory you'd want to unroll all loops to combinatorial logic but the chip isn't large enough, instead 16-wide single threaded FSM version is the next best thing given resource constraints, reaching a lowest latency of ~`59 us` per inference.

## Higher Throughput

Pipelined processing elements as shared resources




