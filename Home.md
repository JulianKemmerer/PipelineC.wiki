# PipelineC

```
git clone https://github.com/JulianKemmerer/PipelineC.git
cd PipelineC/
./src/pipelinec ./examples/blink.c
```
Output:
```
██████╗ ██╗██████╗ ███████╗██╗     ██╗███╗   ██╗███████╗ ██████╗
██╔══██╗██║██╔══██╗██╔════╝██║     ██║████╗  ██║██╔════╝██╔════╝
██████╔╝██║██████╔╝█████╗  ██║     ██║██╔██╗ ██║█████╗  ██║     
██╔═══╝ ██║██╔═══╝ ██╔══╝  ██║     ██║██║╚██╗██║██╔══╝  ██║     
██║     ██║██║     ███████╗███████╗██║██║ ╚████║███████╗╚██████╗
╚═╝     ╚═╝╚═╝     ╚══════╝╚══════╝╚═╝╚═╝  ╚═══╝╚══════╝ ╚═════╝

Output directory: /home/julian/pipelinec_syn_output
================== Parsing C Code to Logical Hierarchy ============================
Parsing: /home/julian/Desktop/test/PipelineC/examples/blink.c
...
Parsing function: blink
Elaborating pipeline hierarchies down to raw HDL logic...
Writing generated PipelineC code from elaboration to output directories...
Doing obvious logic trimming/collapsing...
Writing cache of parsed information to file...
================== Writing Resulting Logic to File ================================
Starting with combinatorial logic...
Writing VHDL files for all functions (as combinatorial logic)...
Writing func blink ...
Writing func BIN_OP_EQ_uint1_t_uint28_t_uint28_t ...
Writing func MUX_uint1_t_uint1_t_uint1_t_uint1_t ...
Writing func MUX_uint28_t_uint1_t_uint28_t_uint28_t ...
Writing func UNARY_OP_NOT_uint1_t_uint1_t ...
Writing func BIN_OP_PLUS_uint29_t_uint28_t_uint1_t ...
Writing multi main top level files...
Writing the constant struct+enum definitions as defined from C code...
Writing clock cross defintions as parsed from C code...
Writing finalized comb. logic files...
Output VHDL files: /home/julian/pipelinec_syn_output/vhdl_files.txt
```

* [Get started](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool) setting up the tool for synthesis and simulation.
* Get an LED blinking on your board based on the [Arty example](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Blink-LEDs).  
* Read over [digital logic basics](https://github.com/JulianKemmerer/PipelineC/wiki/Digital-Logic-Basics) common to all hardware description.
* See the [examples](https://github.com/JulianKemmerer/PipelineC/wiki/Examples) page for more code.
* Reach out for help if needed :)

Tools:
```
Currently Supported Tools (tested on Linux):
Synthesis: Xilinx Vivado, Intel Quartus, Lattice Diamond, GHDL+Yosys+NextPNR
Simulation: Modelsim
```

**Everyone wants to blink LEDs right? Check out this intro video!**
[![blinkvid](http://img.youtube.com/vi/UJYEon7NRSk/0.jpg)](https://youtu.be/UJYEon7NRSk "PipelineC Blink LEDs")

![DIAGRAM](https://i.imgur.com/3j0GHNb.png)

```c
// Example foo() blinking LEDs with counter state registers
#include "uintN_t.h"  // uintN_t types for any N
#pragma PART "xc7a35ticsg324-1l"
// Count to 200000000 iterations * 5ns each = 1sec
uint28_t counter;
// LED on off state
uint1_t led;
// 'Executes' every 5ns (200MHz)
#pragma MAIN_MHZ blink 200.0
uint1_t blink()
{
  // If reached 1 second
  if(counter==(200000000-1))
  {
    // Toggle led
    led = !led;
    // Reset counter
    counter = 0;
  }
  else
  {
    counter += 1; // one 5ns increment
  }
  return led;
}
```

```c
// Example bar() which is a pure function
float bar(float a, float b)
{
  float c = a/b;
  float d = b*a;
  ...
  return z;
}
```

```c
// Pseudo code of a multi cycle feed forward dataflow pipeline
// Composed of
//     pure,variable compile time latency,autopipelined pipelines
//     static,stateful func calls of single clock cycles
multi_cycle_pipeline(i)
{
   a = pipeline1(i)
   b = a_single_clk_w_stateful_static(a)
   c = pipeline2(b)
   ...
   return c
}
```

# Basic concepts

Functions = pipelines (a single C function describes an N>=0 clock pipeline). Pure functions, ex. `bar()`, can be pipelined to 'arbitrary' N>0 clock cycle pipelines.

[Global variables](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables) = registers. Use a register, ex. `foo()`, and N=0. The function now describes combinatorial logic, think processes in HDL. Generally speaking, isolate and minimize your use of global variables for higher operating frequencies.

[Volatile global variables](https://github.com/JulianKemmerer/PipelineC/wiki/Volatile-Global-Variables) = registers attached to regular N>0 clock pipeline logic.

[Clock crossings](https://github.com/JulianKemmerer/PipelineC/wiki/Main-Function-Clock-Crossings) are function calls that "continue execution elsewhere and return immediately" in order to pass information between main functions.

C isn't a great hardware description language in itself. Some functionality is [auto generated](https://github.com/JulianKemmerer/PipelineC/wiki/Automatically-Generated-Functionality) for you to bridge the gap and provide very basic 'template' type like functionality for common needs.

PipelineC can replace VHDL/Verilog almost entirely. However, if the need arises there are [hooks for writing arbitrary VHDL](https://github.com/JulianKemmerer/PipelineC/wiki/Raw-HDL-Insertion) instead of PipelineC code.

Here is the short list of rules for writing PipelineC. It's regular C except...
1. All function calls are new instances of the function (and any global variables the function uses - not like regular C). 
2. No dynamic memory. No pointers. 
3. If it can execute in parallel, it will be implemented as parallel hardware. Can explicitly code sequentially as needed. 
4. Only for-loops that can be unrolled.
5. One return statement per function (or none). 
6. No real standard libraries. (some headers are faked, ideally gcc compatible for 'simulation')
7. Reserved keywords are a union of both [C](https://en.wikipedia.org/wiki/C_syntax#Reserved_keywords) and [VHDL](https://www.seas.upenn.edu/~ese171/vhdl/keywordlist.html) keywords for now...

Read the [intro](https://github.com/JulianKemmerer/PipelineC/wiki/Intro) for more information.

