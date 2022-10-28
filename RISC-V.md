This page describes creating a RISC-V CPU in PipelineC.

* [CPU Design](#cpu-design-intent)
  * [Top Level](#top-level)
  * [Memory and Register File](#memory-and-register-file-rams)
  * [Stages](#logical-stages-single-cycle-not-pipelined)
* [Compiling C Programs](#how-to-build-c---risc-v-binary)
* [Building CPU Hardware](#how-to-build-pipelinec---risc-v-cpu-hardware)
  * [Simulation](#simulation)
  * [Synthesis](#synthesis-results)
* [Basic Memory Mapped Peripherals](#basic-memory-mapped-peripherals)
* [Blinking LEDs](#blinking-leds-demo)
* [Game of Life Demo](#game-of-life-demo)
  * [Frame Buffer](#frame-buffer)

# CPU Design Intent

* Single cycle: pipelining is not an initial focus
  * PipelineC's feed-forward dataflow pure function autopipelining does not apply to CPU computations with writeback/feedback signals that require specialized manual stall logic for each pipeline stage added.
* 0 latency LUTRAM memories used
  * BRAMs arent used yet since >=1 clock latency typical
* Shared instruction and data memory
  * Keeps linker script simple
* Only partial RV32I instructions implemented
  * As much as was needed for demos
* Primary focus is on integration of PipelineC hardware modules with software C functions

## Top Level

The single cycle of execution is contained within the `MAIN` function `risc_v()` in [risc-v.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/risc-v.c):
```c
// Empty start
uint32_t risc_v()
{
  static uint32_t pc = 0;
  ...
  // Dummy output the current
  // program counter value
  return pc;
}
```

## Memory and Register File RAMs

In verisons preceding what is documented here a few inefficient things were done. Using [basic C arrays](https://github.com/JulianKemmerer/PipelineC/wiki/Arrays) the data memory and register file were implemented as simple arrays of registers/signals + many muxes. This is highly resource inefficient because it lacks the the proper structure for inferring register files or LUT/block RAMs by the synthesis tool. The root of the problem comes from the register file where the write back data is not known until after inputting the addresses for register reads. See more details on this [issue here](https://github.com/JulianKemmerer/PipelineC/issues/121). 

So the below code uses helper functions from [reg_file.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/reg_file.c) and [mem.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/mem.c). These modules essentially make one RAM module with multiple ports look like one or more separate modules/functions that can be used in different places (working around any feedback/apparent dependency ordering).

The register file is exposed as three helper functions, two read ports `reg_read0` and `reg_read1`, and one write port `reg_write`:
```c
// Register file reads, from port0 and port1
uint32_t rd_data1 = reg_read0(decoded.src1);
uint32_t rd_data2 = reg_read1(decoded.src2);
// Second half of reg file
// Reg file write, assemble inputs
reg_file_wr_in_t reg_wr_inputs;
reg_wr_inputs.wr_en = decoded.reg_wr;
reg_wr_inputs.wr_addr = decoded.dest;
// Determine data to write back
reg_wr_inputs.wr_data = ...;
reg_write(reg_wr_inputs);
```

The shared data+instruction memory is exposed as a read only port for instructions `inst_read` and a read|write port for general loads and stores `mem_read_write`:
```c
// Read instruction at PC
uint32_t inst = inst_read(pc>>2);
// Memory stage, assemble inputs
mem_rw_in_t mem_rw_in;
mem_rw_in.addr = exe.result;
mem_rw_in.wr_data = rd_data2;
mem_rw_in.wr_en = decoded.mem_wr;
// Actual connection to memory read+write port
uint32_t data_mem_rd_val = mem_read_write(mem_rw_in);
```

# Logical Stages (single cycle, not pipelined)

The body of that `MAIN` `risc_v()` C function maps directly the classic CPU pipeline stages found in computer architecture books (though this design is not pipelined).

## Program Counter
```c
// Program counter
static uint32_t pc = 0;
uint32_t pc_plus4 = pc + 4;
printf("PC = 0x%X\n", pc);
```

## Fetch Instruction
```c
// Read instruction at PC
uint32_t inst = inst_read(pc>>2);
printf("Instruction: 0x%X\n", inst);
```

## Decode Instruction
```c
// Decode the instruction to control signals
decoded_t decoded = decode(inst);
```

## Register File Read
```c
// Register file reads, from port0 and port1
uint32_t rd_data1 = reg_read0(decoded.src1);
uint32_t rd_data2 = reg_read1(decoded.src2);
if(decoded.print_rs1_read){
  printf("Read RegFile[%d] = %d\n", decoded.src1, rd_data1);
}
if(decoded.print_rs2_read){
  printf("Read RegFile[%d] = %d\n", decoded.src2, rd_data2);
}
```

## Execute / ALU
```c
// Execute stage
execute_t exe = execute(pc, pc_plus4, decoded, rd_data1, rd_data2);
```

## Memory (Read or Write)
```c
// Memory stage, assemble inputs
mem_rw_in_t mem_rw_in;
mem_rw_in.addr = exe.result; // TEMP addr always from execute module
mem_rw_in.wr_data = rd_data2;
mem_rw_in.wr_en = decoded.mem_wr;
// Actual connection to memory read+write port
uint32_t data_mem_rd_val = mem_read_write(mem_rw_in);
if(decoded.mem_wr){
  printf("Write Mem[0x%X] = %d\n", mem_rw_in.addr, mem_rw_in.wr_data);
}
if(decoded.mem_rd){
  printf("Read Mem[0x%X] = %d\n", mem_rw_in.addr, data_mem_rd_val);
}  
```

## Write Back to Registers
```c
// Second half of reg file
// Reg file write, assemble inputs
reg_file_wr_in_t reg_wr_inputs;
reg_wr_inputs.wr_en = decoded.reg_wr;
reg_wr_inputs.wr_addr = decoded.dest;
// Determine data to write back
if(decoded.mem_to_reg){
  printf("Write RegFile: MemRd->Reg...\n");
  reg_wr_inputs.wr_data = data_mem_rd_val;
}else if(decoded.pc_plus4_to_reg){
  printf("Write RegFile: PC+4->Reg...\n");
  reg_wr_inputs.wr_data = pc_plus4;
}else{
  if(decoded.reg_wr)
    printf("Write RegFile: Execute Result->Reg...\n");
  reg_wr_inputs.wr_data = exe.result;
}
if(decoded.reg_wr){
  printf("Write RegFile[%d] = %d\n", decoded.dest, reg_wr_inputs.wr_data);
}
// Actual connection to reg file write port
reg_write(reg_wr_inputs);
```

## Branch / Jump PC Logic
```c
// Branch/Increment PC
if(decoded.exe_to_pc){
  printf("Next PC: Execute Result = 0x%X...\n", exe.result);
  pc = exe.result;
}else{
  // Default next pc
  printf("Next PC: Default = 0x%X...\n", pc_plus4);
  pc = pc_plus4;
}
```

# How to build C -> RISC-V binary

Much of what is inside the [gcc_test](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/risc-v/gcc_test) directory was so happily shown to me by the [fantastic microrv32 project](https://github.com/agra-uni-bremen/microrv32/).

In particular the [make flow](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/gcc_test/Makefile) that drives [elf2bin.py](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/gcc_test/elf2bin.py) which converts standard executable and linkable format (ELF) files to the initialization data needed inside the shared instruction and data memory.

Produce a `mem_init.h` file using the make flow that compiles [main.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/gcc_test/main.c):
```
# From inside gcc_test examples dir
export PATH=$PATH:/opt/riscv/bin # your local RISC-V toolchain install
make hex
```

# How to build PipelineC -> RISC-V CPU hardware

The `gcc_test/mem_init.h` memory initialization header from the software C compile is used when declaring the shared data and instruction memory in [mem.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/mem.c):
```c
// Combined instruction and data memory initialized from gcc compile
#define MEM_SIZE_IN_BYTES 2048
#define MEM_NUM_WORDS (MEM_SIZE_IN_BYTES/4)
#include "gcc_test/mem_init.h"
// Need a RAM with one read port for instructions, one r/w port for data mem
DECL_RAM_DP_RW_R_0(
  uint32_t,
  the_mem,
  MEM_NUM_WORDS,
  MEM_INIT
)
```

## Simulation

```sh
# From inside gcc_test examples dir
# Have main.c setup to use fibonacci demo.
make hex # Compile the main.c code into CPU memory initialization mem_init.h
cd ../../../ # Into PipelineC repo
# Build the CPU hardware and used cocotb to launch a ghdl simulation
./src/pipelinec ./examples/risc-v/risc-v.c --comb --sim --cocotb --out_dir ~/pipelinec_output --makefile ./examples/risc-v/cocotb/Makefile
```
```
Clock: 348
PC = 0x000001B8
Next PC: Default = 0x000001BC...
Instruction: 0x00E7A023
SW: addr = r15 + 0, mem[addr] <- r14 
Read RegFile[15] = 268435456
Read RegFile[14] = 5
SW: addr = 268435456 + 0 = 268435456, mem[0x10000000] <- 5 
Write Mem[0x10000000] = 5
CPU Halted: returned 5
   348.50ns INFO     cocotb.regression                  run_cpu passed
   348.50ns INFO     cocotb.regression                  **************************************************************************************
                                                        ** TEST                          STATUS  SIM TIME (ns)  REAL TIME (s)  RATIO (ns/s) **
                                                        **************************************************************************************
                                                        ** test_top.run_cpu               PASS         348.50           2.90        120.00  **
                                                        **************************************************************************************
                                                        ** TESTS=1 PASS=1 FAIL=0 SKIP=0                348.50           3.36        103.71  **
                                                        **************************************************************************************
```


## Synthesis Results

The design can be synthesized for specific FPGA targets by specifying a `#pragma PART`. For example, when synthesized for a Xilinx 7 Series Artix part ex. `#pragma PART "xc7a100tcsg324-1"` (with instruction+data memory size = 2048 bytes):
```
./src/pipelinec ./examples/risc-v/risc-v.c --comb
```
```
+------+----------+------+
|      |Cell      |Count |
+------+----------+------+
|1     |CARRY4    |    74|
|2     |LUT1      |     2|
|3     |LUT2      |   133|
|4     |LUT3      |    93|
|5     |LUT4      |   282|
|6     |LUT5      |   127|
|7     |LUT6      |   347|
|8     |RAM128X1D |   128|
|9     |RAM32M    |    12|
|10    |FDRE      |   142|
+------+----------+------+
Data Path Delay: 14.028ns  (logic 3.909ns (27.866%)  route 10.119ns (72.134%))
Logic Levels: 19  (CARRY4=3 LUT2=1 LUT4=4 LUT5=2 LUT6=7 MUXF7=1 RAMD64E=1)
Source:      risc_v_...pc_reg...              
Destination: mem_...the_ram_reg...
~FMAX: 68.306 MHz
```


# Basic Memory Mapped Peripherals 

In C code it is possible to mark a variable as residing at a specific address in data memory:

```c
// The output/stop/halt peripheral
#define RETURN_OUTPUT_ADDR 0x10000000
static volatile uint32_t* RETURN_OUTPUT = (uint32_t*)RETURN_OUTPUT_ADDR;
```

The above example defined an address that, is used similar to `return x;`, doing `*RETURN_OUTPUT = x;` is setup to stop the simulator and pass the return value on for special handling.

These specially mapped addresses are handled inside the load-store memory unit code [mem.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/mem.c). Specifically the `mem_map_module` used inside the main `mem` module.

`mem_map_module` has a module IO that looks like so:
```c
typedef struct mem_map_out_t
{
  uint1_t addr_is_mapped;
  uint32_t rd_data;
}mem_map_out_t;
mem_map_out_t mem_map_module(
  uint32_t addr,
  uint32_t wr_data,
  uint1_t wr_en)
```
It takes an address and write signals, it outputs if the address was mapped to a peripheral and any read data from that address.

Inside the `mem` module `mem_map_module` is used before the regular data mem RAM instantiation:
```c
typedef struct mem_out_t
{
  uint32_t inst_read;
  uint32_t mem_read_write;
}mem_out_t;
typedef struct mem_rw_in_t{
  uint32_t addr;
  uint32_t wr_data;
  uint1_t wr_en;
}mem_rw_in_t;
mem_out_t mem(
  uint32_t rd_addr,
  mem_rw_in_t mem_rw
){
  // Check for write to memory mapped IO addresses
  mem_map_out_t mem_map_out = mem_map_module(
    mem_rw.addr,
    mem_rw.wr_data,
    mem_rw.wr_en);

  // Mem map write does not write actual RAM memory
  mem_rw.wr_en &= !mem_map_out.addr_is_mapped;

  ...etc
```

The normal write enable to data memory is gated by this ~bypass to any memory mapped IO peripherals (since these addresses don't have to reside in real existing data memory ranges). Similarly, not shown, the output read data can come from the data memory or from the peripheral if mapped.


# Blinking LEDs demo

Four LEDs were memory mapped.

```c
// LEDs
#define LEDS_ADDR 0x10000004
static volatile uint32_t* LEDS = (uint32_t*)LEDS_ADDR;
```

With this branch/entry added to the CPU's `mem_map_module`:
```c
#include "leds/leds_port.c" // for 'leds'
...
  if(addr==LEDS_ADDR){
    // LEDs
    o.addr_is_mapped = 1;
    o.rd_data = leds;
    if(wr_en){
      leds = wr_data;
    }
  }
```

Finally in C code you can [blink.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/gcc_test/blink.c) LEDs like so:
```c
#include "../mem_map.h"
void main() {
  int count = 0;
  while(1){
     // 4b leds get slow changing upper bits
     *LEDS = count >> 22;
     count += 1;
  }
}
```

# Game of Life Demo

## Frame Buffer

The Game of Life demo uses a grid of 640x480 black and white pixels. [frame_buffer.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/frame_buffer.c) contains the RAM that holds those pixels flattened into a 640*480=307200 element array. 

```c
// Helper function to flatten 2D x,y positions into 1D RAM addresses
uint32_t pos_to_addr(uint16_t x, uint16_t y)
{
  return (x*FRAME_HEIGHT) + y;
}
```

Inside of [frame_buffer.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/frame_buffer.c) the `MAIN` `frame_buf_function()` instance is used to create VGA timing signals and connect to the pixel RAM for reading pixels to display. This design is very similar to past examples done with [VGA graphics](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-VGA-Graphics).

```c
  // VGA timing for fixed resolution
  vga_signals_t vga_signals = vga_timing();

  // Convert VGA timing position
  // and application x,y pos to RAM addresses
  uint32_t frame_buffer_addr = pos_to_addr(frame_buffer_x_in, frame_buffer_y_in);
  uint32_t vga_addr = pos_to_addr(vga_signals.pos.x, vga_signals.pos.y);

  // Do RAM lookup
  // First port is for user application, is read+write
  // Second port is read only for the frame buffer vga display
  frame_buf_ram_outputs_t frame_buf_outputs
    = frame_buf_ram(frame_buffer_addr, 
                         frame_buffer_wr_data_in, 
                         frame_buffer_wr_enable_in,
                         vga_addr);
```

Most importantly is the interface exposed for the CPU's memory map to use this hardware. The user supplies a `x,y` position, a single write pixel + enable bit - and as an output receives a pixel read from that position.
```c
// Frame buffer application/user global wires for use once anywhere in code
//  Inputs
uint1_t frame_buffer_wr_data_in;
uint16_t frame_buffer_x_in;
uint16_t frame_buffer_y_in;
uint1_t frame_buffer_wr_enable_in; // 0=read
//  Outputs
uint1_t frame_buffer_rd_data_out;
```

These [global wires](https://github.com/JulianKemmerer/PipelineC/wiki/Modules,-Hierarchy,-Composability#global-wiresports) can be used  from anywhere else in the design. Inside of the CPU's [mem.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/mem.c) `mem_map_module()` module the frame buffer entry looks like:
```c
  frame_buffer_wr_enable_in = 0;
...
  else if(addr==FRAME_BUF_X_ADDR){
    // Frame buffer x
    o.addr_is_mapped = 1;
    o.rd_data = frame_buffer_x_in;
    if(wr_en){
      frame_buffer_x_in = wr_data;
    }
  }else if(addr==FRAME_BUF_Y_ADDR){
    // Frame buffer y
    o.addr_is_mapped = 1;
    o.rd_data = frame_buffer_y_in;
    if(wr_en){
      frame_buffer_y_in = wr_data;
    }
  }else if(addr==FRAME_BUF_DATA_ADDR){
    // Frame buffer data
    o.addr_is_mapped = 1;
    o.rd_data = frame_buffer_rd_data_out;
    frame_buffer_wr_enable_in = wr_en;
    if(wr_en){
      frame_buffer_wr_data_in = wr_data;
    }
  }
```

The user is expected to load the `x,y` values and then write or read a single pixel of data. The application C code from [frame_buffer.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/risc-v/frame_buffer.h) looks like so:
```c
void frame_buf_write(int32_t x, int32_t y, int32_t wr_data){
  *FRAME_BUF_X = x;
  *FRAME_BUF_Y = y;
  *FRAME_BUF_DATA = wr_data;
}
int32_t frame_buf_read(int32_t x, int32_t y){
  *FRAME_BUF_X = x;
  *FRAME_BUF_Y = y;
  return *FRAME_BUF_DATA;
}
```

This code uses `entire 32b words for single bit pixel values`. Its possible to pack the `640*480=307200 one bit pixels=38400 bytes=9600 32b words` into data memory, and write/read words of 32 pixels|bits at a time through more software coordination. But this work is intentionally kept simple and `not going in the direction of being optimized for CPUs` specifically. Instead further custom hardware accelerators is the main goal of these experiments.

Finally - the Game of Life demo also include `two more small RAMs, one for each of two lines buffered` in computing the next frame. These line buffers are opposed to having two full frame buffers. The code/interfaces/etc for using these line buffers looks just like the frame buffer RAM for the most part.


***


# OLD ARTICLE

This page previously was a partially complete example of 'a CPU copied from C++ code' that has since been revived in the form of a custom PipelineC implementation instead. Below is the old article:


***


This page describes the process of taking Alex Lao's 
LittleRiscy RISC-V emulator (#TODO git link?) written in C++ and converting that into a fully synthesizeable PipelineC RISC-V design. This example was synthesized as `#pragma PART "xc7a35ticsg324-1l"`, a Xilinx Artix 7 35T.

# Original C++ Emulator and RISCV Core
I can't thank Alex Lao enough for sharing the original LittleRiscy C++ project. Please visit their blog over at [Voltage|Divide](http://www.voltagedivide.com/) for a bunch of hardware and software excellence.

# Conversion to PipelineC
The emulator C++ was ever so nicely organized into classes mimicing hardware modules. So the first step was flattening out all those classes into a single C file of just `functions, structs, enums without namespaces`. `switch` statements needed to be converted to if-else's since `break;` fall through is not implemented yet. `cout` stuff needed to be switched to printf's. Instead of loading instructions `from file` they are hard coded into array init values (with some helper scripts). And finally the `data and instruction memory sizes` were shrunk down from 32768 to more manageable 128 elements.

The next phase was converting the logical execution (as opposed to just syntax) of the original C++ into something synthesizable. The structure of this emulator's main function was already an `instruction by instruction while loop`. So that while loop was removed and the sequence of cpu stages remained as the PipelineC main function executing one instruction per cycle. Some main functionality was wrapped in helper functions as to be more easily identified in schematic/synthesis.

Functions (modules in PipelineC) need to be converted to `pass by value` (input wires in PipelineC). Any values modified by references were converted to pass by value input and included in the return output. Luckily this emulator was again structured to nicely have a `state` variable being modified by individual stage functions in just this way.

//TODO CODE

# Single Cycle #1 (Simple, inefficient)

This initial version does a few inefficient things. The data memory and register file are implemented as arrays of registers/arrays of signals lacking the proper structure for inferring register files or block RAM by the synthesis tool.  This causes there to be a large number of registers for the data memory with lots of muxing LUTs. This shows up in the utilization report in the `execute_instruction` (seems to be fetch,decode,execute all in one giant arithmetic and muxing thing) and `execute_memory_operation` (again more muxing, to from data memory registers) functions.

![1util](https://imgur.com/8TGzUq9l.png)

The critical path of this design is provided by the PipelineC tool (via Vivado) and shows a maximum operating frequency of ~54 MHz.

```
Current MHz: 54.87871803314674
Problem computation path:
START:  riscv/registers_r_reg[state_regs][program_counter][7] =>
 ~ 18.222 ns of logic ~
END: => riscv/registers_r_reg[state_regs][program_counter][0]
```

Vivado can provide more details on the path, ex. that is it through 22 levels of logic.

![1time](https://imgur.com/8U0pJP3l.png)

The PipelineC tool produces a (currently crude) visual aid 'pipeline map' for identifying the critical path delay through your code.
The clock cycle delay goes from top to bottom. The Y axis size is the delay relative to the entire path - good for seeing the order of operations and how much delay they have. The X axis size is a poor visual representation or ~roughly how much is going on in parallel. _Now would be a good time to mention I am very open to code contributors if they wanted to spruce of some of this stuff with some quick python jazz._

<img src="https://i.imgur.com/bEXQC6l.png" alt="1pipemap" width="250"/>

Now that we know this design is realizable in hardware, lets simulate it to make sure its actually correct.

The PipelineC tool is able to start `ModelSim` with VHDL files compiled and ready to simulate from various points in the tool flow. 

![1model](https://imgur.com/H94k1xfl.png)

![1model2](https://imgur.com/Tb3yCZMl.png)

This is where those `printf` debug statements come in handy.
On the right is the original LittleRiscy C++ emulator. On the left is ModelSim clock by clock `printf`'s from the generated PipelineC VHDL modules.

![1emu](https://i.imgur.com/sfUupcL.png)

Interesting to notice that because of the inherent parallelism of what is being described the simulator produces an arbitrary looking order of print outs from various modules/functions in the code.


# Single Cycle #2 (Simple, less inefficient)

The first optimization in this round of changes was to refactor the code such that register file reads of the left and right operand values were done only once in `execute_instruction` as opposed to multiple times in each execute sub-function/module. This was likely creating a-bunch-o-logic. The utilization shows about 3K fewer LUTs and 1K fewer muxes after this change. In theory this should be something a compiler could detect and optimize away. Anyone want to help with graph optimizations?

By opening the PipelineC generated Vivado files I was able to look the synthesis results without flattening the design hierarchy. This gave the least optimized but most accurate relative utilization numbers for optimizing the PipelineC code.

![2noflat](https://imgur.com/PRpwAXOl.png)

And... we have an problem with the `execution_memory_operation`. This contains a 128x32b array of registers acting at the data memory. With a bunch of muxing logic to and from those registers doing the read and write enable logic. A compiler should be able to detect this and reorganize it into synthesis-tool-compatible register file / RAM structure - anyone want to help with graph optimizations and stuff?  The solution for now is to use PipelineC built in `pragma`s and generated [RAM primitive](https://github.com/JulianKemmerer/PipelineC/wiki/Automatically-Generated-Functionality#prim) function calls that ensure proper inference from the synthesis tool. The utilization report shows ~75% fewer resources overall (and a ~58MHz fmax, no big change).

TODO CODE

![utilwram](https://imgur.com/joRxQw2l.png)


