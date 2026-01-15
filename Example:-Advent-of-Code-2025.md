**WORK IN PROGRESS**

***

This page describes a series of examples from the [Advent of Code 2025](https://adventofcode.com/2025) problem set. The solutions were implemented in hardware as part of the [Advent of FPGA 2025](https://blog.janestreet.com/advent-of-fpga-challenge-2025/) challenge.

# What is PipelineC? HLS?

[PipelineC](https://github.com/JulianKemmerer/PipelineC) is a C-like [RTL](https://en.wikipedia.org/wiki/Register-transfer_level) language that supports automatically pipelining combinatorial logic. [Is PipelineC HLS?](https://github.com/JulianKemmerer/PipelineC/wiki/Is-this-HLS%3F) No, not yet. All the important design decisions: 'what part of design is combinatorial logic? what is registers? what is an FSM? what is a RAM? what is a FIFO? what is a pipeline?' etc are all RTL-like and described directly in PipelineC code, not decided for you by the compiler. The automatic pipelining the compiler can do is conceptually similar to retiming that synthesis tools can do already.

# Building

Tools used:
```
Xilinx Vivado (synthesis, 2019.2, 7 Series)
Yosys+nextpnr (synthesis, Lattice ECP5)
GHDL+cocotb (simulation)
```

PipelineC is used to run synthesis and simulation. Instructions for setting up tools to work with PipelineC can be found [here](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool). In short, clone the PipelineC repo and have [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build) and/or Vivado executables in your Linux PATH. Compile [examples/aof25](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/aof25) files from within the PipelineC directory, specify the day number `<N>` and how many cycles to simulate `<CYCLES>`:

Simulation can be run like so:

```
PipelineC$ ./src/pipelinec examples/aof25/day<N>.c --sim --cocotb --ghdl --comb --run <CYCLES>
```

Synthesis (for autopipelining) can be run like so:

```
PipelineC$ ./src/pipelinec examples/aof25/day<N>.c
```

# Solution Structures

Solutions do not directly ingest the puzzle input text file. Some ASCII to/from binary and string manipulation is done in hardware, but much is avoided in favor of structuring design inputs to, for ex., take full multi-digit unsigned numbers as input per cycle as opposed to parsing one ASCII digit per cycle. These designs do not attempt to make tradeoffs for using the fewest possible resources (i.e. working at a low throughput spreading computation out over time). Instead, these designs are meant to be very high throughput, consuming as many resources as you are able to allocate. And of course, the lowest possible latency design would just be combinatorial logic :smirk:

Each `.c` file in [examples/aof25](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/aof25) contains a testbench that can be simulated and synthesized. By default the testbench is setup to run the small example version of the problem shown on the Advent of Code website. The small amount of resources used by the testbench is included in the total resource utilization numbers shown below. Running the full sized problem in this synthesizable testbench setup (ex. inputs are stored in shift registers) might be prohibitively large, but the DUT itself is meant to be sized for the full problem, could be tested with real FPGA hardware. PipelineC generates VHDL for these designs but can also generate Verilog with an extra added conversion step.

Simulation is done via [GHDL](https://ghdl.github.io/ghdl/) which is invoked via a small [cocotb](https://www.cocotb.org/) Makefile and Python script. These testbenches are very simple 'toggle the clock signal for N cycles and done' simulations. Ex. the cocotb PASS/FAIL reporting is unused/always passing. The testbench is not self checking and simply `printf`s the problem result to screen. It's still just a human looking at the output at the end for correctness. (Note: printfs that all occur in the same clock cycle will appear in random order in the console output, and additionally, if the printed string does not change, the duplicate string will not be printed again.) The number of cycles to simulate is specified with the `--run N` argument. Removing the `--comb` argument will make autopipelining happen first, this takes longer but more accurately simulates the longer latency of the fully pipelined design.

Synthesis is done via the `Xilinx Vivado` and/or `OSS Cad Suite` [GHDL](https://ghdl.github.io/ghdl/),[yosys](https://github.com/YosysHQ/yosys),[nextpnr](https://github.com/YosysHQ/nextpnr) tools. At the top of each `.c` file `#pragma PART` is used to specify the FPGA part, and thus the synthesis flow to use. The designs are all a single clock domain and don't rely on any manufacturer specific IP etc. The files have a `CLOCK_MHZ` constant to define the target clock rate as well as other problem specific preprocessor macros to parameterize the design's area/performance characteristics.

Each solution's `.c` file is roughly implemented as:
* Specify FPGA `PART` with `#pragma`
* Macros to `#define` problem parameters
  * Specify target `CLOCK_MHZ`
* Struct `typedef`s 
* Combinatorial logic pure pipeline-able function definitions
* FSMs/RAMs/FIFOs via impure stateful function definitions with `static` local variables
* Input stimulus `#pragma MAIN` function "processes"
* One or more `MAIN` functions that instantiate/call/invoke the pipeline/FSM/RAM/FIFO functions

All designs make use of latency insensitive [valid-ready](https://fpgacpu.ca/fpga/handshake.html) handshaking. FIFOs are configured as first word fall through to have a handshake interface. RAM read vs write, address vs. data are all separate handshakes. This means that for example, the block RAM based designs shown here could easily be connected to a larger capacity longer latency memory like off chip DDR.

Pipelines can take new input data every cycle and output data after some fixed number of cycles, free flowing without flow control. Autopipelining breaks the combinatorial logic of the pure function into multiple smaller comb. logic stages separated by pipeline registers (each adding a cycle of delay). For example, breaking a function in thirds, into three stages, requires 2 sets of pipeline registers and increases the latency to 2 cycles from input to output. In these designs the autopipelined section is also surrounded by input and output registers for a minimum latency of 2 cycles with no autopipelining (max latency depends on FMAX target for autopipelining). `input register -> autopipeline N>=0 cycle latency -> output register`. When wrapped with `valid-ready` handshaking a FIFO is included to support stalling/flow control (will see some extra RAM resources used).

In most of the designs, area/throughput|scale/efficiency of the hardware is configurable. Designs scale along two primary dimensions: pipeline size and RAM width. That is, how much compute is done per cycle and how much memory can be accessed per cycle. Using automatic pipelining it is easy to quickly scale to deeply pipelined and wide datapath designs that are limited only by chip level FPGA IO throughput.

# Day 7
```
inputs_process
      |
     \|/
beam_splitter
```
[Day 7](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/aof25/day7.c) was implemented in one of the simplest ways possible. Each cycle an entire input line of characters is processed to update the current line and count beam splits. This makes it a good place to start.

Data flows from the input stimulus `inputs_process` into the single state machine for solving the problem `beam_splitter`. There are no pipelines, FIFOs, or RAMs in this design. `inputs_process` has a shift register (static local array) holding the puzzle input. `beam_splitter` is a state machine that maintains a static local variable array of characters `current_line`. This line begins empty.

Each character from the input `input_line` and current line is processed in parallel and computes a flag for if that character is splitting the beam `is_splitting` and the update next cycle value for the current line register `next_line`. A binary tree of adders is used to sum the is splitting flags and increment a total beams split count `split_count`.

```
input_line  [0]
               -> is splitting? ---\
current_line[0]                      \

                 
input_line  [1]
               -> is splitting? ----- + ADDER TREE -> num splits this line
current_line[1]

...

input_line  [N]                      /
               -> is splitting? ---/
current_line[N]
```

One line per cycle means the problem `latency` scales linearly as more lines are processed. Use `--comb --run 16` to simulate long enough to see the problem solution `Split count 21` printed to console.

`Resources` grow with two components: the linear part from each character processed in parallel and the log2 portion from the binary tree of adders.

The `FMAX` bottleneck in this design comes from how the binary tree of adders is used to accumulate the number of splits this cycle. As the number of chars in each line `LINE_WIDTH` grows the path delay through these adders grows like a binary tree log2 etc.

`One line per cycle` with `LINE_WIDTH=142` means 142 bytes `1136 bits per cycle` is the throughput of the design. This entire line in one cycle design was easy to implement, and has a quite large throughput from operating with such a wide datapath. However, scaling to larger `LINE_WIDTH` manifold diagrams is not easy. Unlike later solutions, this approach does not scale well.

**Xilinx Artix 7 Vivado Synthesis:**

`LINE_WIDTH=142` Resources:
```
CARRY4 |    20
LUT2   |   143
LUT3   |   127
LUT4   |   195
LUT5   |   166
LUT6   |   365
SRL16E |    24
FDRE   |  1031
```
`FMAX: ~ 80 MHz ~ 80 million input lines per second, 90.88 Gbit per second throughput`

**Lattice ECP5 OSS Cad Suite Synthesis:**

`LINE_WIDTH=142` Resources:
```
CCU2C                           8
LUT4                         2807
TRELLIS_FF                   2300
```
`FMAX: ~ 60 MHz ~ 60 million input lines per second, 68.16 Gbit per second throughput`


# Day 3

```
inputs_process
      |
     \|/
find_max_2_digits_pipeline
      |
     \|/
accum_max2digits
      |
     \|/
bcd_to_value_pipeline
      |
     \|/
accum_joltage
```
[Day 3](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/aof25/day3.c) combines stateful functions as seen in Day 7, with new pipelined pure functions. This design does not require flow control 'ready' use and contains only the valid portion of handshakes. It does include an [AXI-Stream](https://documentation-service.arm.com/static/64819f1516f0f201aa6b963c) 'tlast-like' `is_last_digits_of_bank`.

Each cycle the input process `inputs_process` sends `DIGITS_PER_CYCLE` characters of digits into the `find_max_2_digits_pipeline` pipeline. Once all digits of an entire input line bank of characters is seen and the line's max two digits found in `accum_max2digits`, the final digits undergo a conversion from ascii to binary via the `bcd_to_value_pipeline` pipeline. The output of that pipeline accumulates the unsigned total joltage value problem solution in `accum_joltage`.

The `latency` for the problem grows as more digits of input are added, scales with total bank size divided by `DIGITS_PER_CYCLE`. Use `--comb --run 13` to simulate long enough to see the problem solution `Total output joltage: 357` printed to console.

`DIGITS_PER_CYCLE=8` means eight bytes `64 bits per cycle` is the throughput of the design. Scaling to more `DIGITS_PER_CYCLE` is easy: the increased pipeline datapath width is handled as long as your FPGA has enough resources to instantiate in parallel, and the increased combinatorial logic depth is handled by autopipelining. `FMAX` is only limited by things that cannot be autopipelined. In this case, the `accum_max2digits` state machine.

**Xilinx Artix 7 Vivado Synthesis:**

`DIGITS_PER_CYCLE=8, find_max_2_digits 8 stage pipeline, bcd_to_value 1 stage pipeline` Resources:
```
CARRY4 |    68
LUT1   |     8
LUT2   |    67
LUT3   |   132
LUT4   |    56
LUT5   |    43
LUT6   |    58
SRL16E |    43
FDRE   |   415
FDSE   |    12
```
`FMAX: ~ 180 MHz ~ 1.4 billion digits per second, 11.52 Gbit per second of input throughput`

**Lattice ECP5 OSS Cad Suite Synthesis:**

`DIGITS_PER_CYCLE=8, find_max_2_digits 5 stage pipeline, bcd_to_value 1 stage pipeline` Resources:
```
CCU2C                         126
LUT4                          206
TRELLIS_FF                    346
```
`FMAX: ~ 100 MHz ~ 800 million digits per second, 6.4 Gbit per second of input throughput`


# Day 2

```
inputs_process
     /|\
      |
     \|/
decode_range_pipeline
     /|\
      |
     \|/
range_iterator_fsm
      |
     \|/
invalid_check_pipeline
      |
     \|/
accum_invalids
```
[Day 2](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/aof25/day2.c) has a similar structure to Day 3, with more string manipulation/parsing and binary to ascii tricks etc present. Note the bidirectional arrows in diagram: intermediate state machines need to assert flow control `ready` (opposite direction of top to bottom feedforward dataflow). The way the design iterates over ranges requires the ability to stall the upstream pipeline.

Each cycle the input process `inputs_process` sends an entire `MAX_RANGE_STR_SIZE=21` characters long string like `"1188511880-1188511890"` (null/zero padding as needed) into the design. Each number in the range pair can have `MAX_DIGITS_WIDTH=10` digits, plus the single `-` separator character. Then a pipeline decodes the range string, `decode_range_pipeline` computes things like: the position of the `-` for parsing, size of digit chunk to be repeated, and iteration range for forming possible repeating unit invalid IDs. `range_iterator_fsm` iterates over the range of repeating digit units to check. The unit of digits to repeat is sent through the `invalid_check_pipeline`. The full ID created by repeating a set of digits is checked to see if it is within the range as specified. The unsigned value of invalid IDs are accumulated inside `accum_invalids` for the problem solution.

Because this design does some iteration, the `latency` for this problem is input dependent. Use `--comb --run 23` to simulate long enough to see the problem solution `Output updated invalids sum + 38593859 = 1227775554` printed to console.

An `entire range string per cycle` with `MAX_DIGITS_WIDTH=10` per number means 21 bytes (two numbers with separator char) `168 bits per cycle` is the peak throughput of the design. Scaling to a larger `MAX_DIGITS_WIDTH` is easy: the increased pipeline datapath width is handled as long as your FPGA has enough resources to instantiate in parallel, and the increased combinatorial logic depth is handled by autopipelining. `FMAX` is only limited by things that cannot be autopipelined. In this case, the `range_iterator_fsm` state machine.

**Xilinx Artix 7 Vivado Synthesis:**

`MAX_DIGITS_WIDTH=10, decode_range 15 stage pipeline, invalid_check 6 stage pipeline` Resources:
```
CARRY4 |   195
LUT1   |   198
LUT2   |   422
LUT3   |   394
LUT4   |   403
LUT5   |   271
LUT6   |   488
MUXF7  |    18
RAM32M |    18
SRL16E |   343
FDRE   |  2406
FDSE   |    29
```
`FMAX: ~ 280 MHz ~ 280 million input range strings per second ~ 47.04 Gbit per second peak input throughput`

**Lattice ECP5 OSS Cad Suite Synthesis:**

`MAX_DIGITS_WIDTH=10, decode_range 17 stage pipeline, invalid_check 4 stage pipeline` Resources:
```
CCU2C                         356
LUT4                         2669
TRELLIS_DPR16X4                27
TRELLIS_FF                   3808
```
`FMAX: ~ 140 MHz ~ 140 million input range strings per second ~ 23.52 Gbit per second peak input throughput`


# Day 9

```
            n_points_ram
             /|\     |
rd_addr_in    |      |  rd_in_ready
rd_valid_in   |      |    
              |      |
wr_addr_in    |      |  wr_in_ready 
wr_data_in    |      |     
wr_valid_in   |      |
              |      |
rd_out_ready  |      |  rd_data_out
              |      |  rd_valid_out
              |      |
wr_out_ready  |      |  wr_resp_out
              |      |  wr_valid_out
              |     \|/
              ctrl_fsm  <----------->  inputs_process
                 |
                \|/
         area_maximize_pipeline
                 |
                \|/
            get_max_area
```
[Day 9](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/aof25/day9.c) introduces use of a [RAM](https://github.com/JulianKemmerer/PipelineC/wiki/Automatically-Generated-Functionality#rams). In this case some [raw VHDL](https://github.com/JulianKemmerer/PipelineC/wiki/Raw-HDL-Insertion) is used to describe the synthesis-recognized block ram structure. That VHDL is exposed as a PipelineC function with valid-ready handshaking inputs and outputs. As seen in the diagram, the RAM has signals in both to and from directions forming four valid-ready handshakes for doing reads and writes (easily extendable to five-handshake [AXI](https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface#Channels)). 

The `n_points_ram` is a one cycle latency block RAM where each of the `RAM_DEPTH` entries holds `N_POINTS_PER_CYCLE` tile point `point_t`s (.x,.y structs). Those groups of points are wrapped in a `n_points_t` struct for convenience. The orchestrating control state machine `ctrl_fsm` first directs pre-parsed unsigned valued `point_t` data from the `inputs_process` into the RAM (`WRITE_INPUTS_INTO_RAM` state). After the RAM has been loaded with input points, the control FSM begins issuing reads from RAM, the `READ_FROM_RAM_INTO_PIPELINE` state. The first group of points read from RAM is paired with all other remaining groups of points (and this repeated to cover all possible rectangles that can be formed). The `area_maximize_pipeline` takes a pair of these groups of points, two `n_points_t`s, and computes the maximum of all NxN rectangle areas formed by pairing the two groups of N points. As max computed areas flow out of the pipeline, `get_max_area` simply accumulates the total overall max seen area value for the problem solution.

The iteration pairing points with all others means the total `latency` for the problem scales approximately like O(1/2 n^2). Use `--comb --run 10` to simulate long enough to see the problem solution `Maximum area so far: 50` printed to console.

`N_POINTS_PER_CYCLE=2` means the `area_maximize_pipeline` is computing `2x2=4 rectangle areas per cycle`. The input to the pipeline is two sets of `N_POINTS_PER_CYCLE`, four points with `17b x,y values` makes the throughput at pipeline input `136 bits per cycle`. Scaling to a larger `N_POINTS_PER_CYCLE`, or more complicated function than computing areas is easy: the increased RAM and pipeline datapath width is handled as long as your FPGA has enough resources to instantiate in parallel, and the increased combinatorial logic depth is handled by autopipelining. `FMAX` is only limited by things that cannot be autopipelined. In this case, the `ctrl_fsm` state machine (which includes the `n_points_ram`).

**Xilinx Artix 7 Vivado Synthesis:**

`N_POINTS_PER_CYCLE=2, RAM_DEPTH=512, area_maximize 7 stage pipeline` Resources:
```
CARRY4    |   164
DSP48E1   |     2
DSP48E1_3 |     1
DSP48E1_4 |     1
LUT1      |   178
LUT2      |   292
LUT3      |   436
LUT4      |    78
LUT5      |    87
LUT6      |    42
RAMB18E1  |     4
SRL16E    |    61
FDRE      |  1176
FDSE      |    60
```
`FMAX: ~ 150 MHz ~ 600 million rectangle areas per second ~ 20.4 Gbit per second pipeline input throughput`

**Lattice ECP5 OSS Cad Suite Synthesis:**

`N_POINTS_PER_CYCLE=2, RAM_DEPTH=512, area_maximize 4 stage pipeline` Resources:
```
CCU2C                         359
LUT4                         1382
MULT18X18D                      4
TRELLIS_DPR16X4               272
TRELLIS_FF                    834
```
`FMAX: ~ 80 MHz ~ 320 million rectangle areas per second ~ 10.88 Gbit per second pipeline input throughput`

# Day 5

```
                      n_ranges_ram
                          /|\
                           |
                          \|/
input_ids_process <---> ctrl_fsm <---> input_ranges_process
                           |
                          \|/
                    is_fresh_pipeline
                           |
                          \|/
                   get_fresh_ids_count
```

[Day 5](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/aof25/day5.c) is very similar to Day 9, almost a copy-paste. As such, all the handshake signals to/from the RAM are not shown, see Day 9 diagram. What is new can be seen in the above diagram: there are two processes that supply inputs to the design.

The `n_ranges_ram` is a one cycle latency block RAM where each of the `RAM_DEPTH` entries holds `N_RANGES_PER_CYCLE` fresh range `range_t`s (.lo,.hi range boundary struct). Those groups of ranges are wrapped in a `n_ranges_t` struct for convenience. The orchestrating control state machine `ctrl_fsm` first directs data from the `input_ranges_process` into the RAM (`WRITE_INPUTS_INTO_RAM` state). After the RAM has been loaded with input ranges, the control FSM uses the `NEXT_IDS_INPUT` state to take an input ID from the `input_ids_process`. Input IDs arrive in groups of `N_IDS_PER_CYCLE`. With a set of input IDs to query for 'is fresh?' the control FSM begins issuing reads from RAM, the `READ_FROM_RAM_INTO_PIPELINE` state. Groups of `N_RANGES_PER_CYCLE` fresh ID ranges along with `N_IDS_PER_CYCLE` IDs are sent into the `is_fresh_pipeline` pipeline. Similar to Day 3 there is a [AXI-Stream](https://documentation-service.arm.com/static/64819f1516f0f201aa6b963c) 'tlast-like' `is_last_ranges` bit used to know when all ranges have been checked for a given input set of IDs. The pipeline computes an `id_is_fresh` flag for each of the input IDs by comparing against each of the input ranges. As 'is fresh' flags flow out of the pipeline, `get_fresh_ids_count` simply accumulates the total overall number of fresh IDs seen for the problem solution.

The iteration of checking every ID against every range means the total `latency` for the problem scales approximately like O(n_ids * n_ranges). Use `--comb --run 13` to simulate long enough to see the problem solution `Total fresh IDs: 3` printed to console.

`N_RANGES_PER_CYCLE=2, N_IDS_PER_CYCLE=3` means the `is_fresh_pipeline` is computing `2x3=6 'ID in range?' queries per cycle`. IDs are `50 bit values`, a range is two of them. The throughput at the pipeline input is then `7*50=350 bits per cycle`. Scaling to larger `N_RANGES_PER_CYCLE` and `N_IDS_PER_CYCLE`, or a more complicated function than `is_fresh` is easy: the increased RAM and pipeline datapath width is handled as long as your FPGA has enough resources to instantiate in parallel, and the increased combinatorial logic depth is handled by autopipelining. `FMAX` is only limited by things that cannot be autopipelined. In this case, the `ctrl_fsm` state machine (which includes the `n_ranges_ram`).

**Xilinx Artix 7 Vivado Synthesis:**

`N_RANGES_PER_CYCLE=2, N_IDS_PER_CYCLE=3, RAM_DEPTH=256, is_fresh 3 stage pipeline` Resources:
```
CARRY4     |   184
LUT1       |     2
LUT2       |   635
LUT3       |    12
LUT4       |    21
LUT5       |    20
LUT6       |    18
RAMB36E1_1 |     4
SRL16E     |     2
FDRE       |   782
FDSE       |   338
```
`FMAX: ~ 220 MHz ~ 1.3 billion 'ID in range?' computations per second ~ 77 Gbit per second pipeline input throughput`

**Lattice ECP5 OSS Cad Suite Synthesis:**

`N_RANGES_PER_CYCLE=2, N_IDS_PER_CYCLE=3, RAM_DEPTH=256, is_fresh 1 stage pipeline` Resources:
```
CCU2C                         374
LUT4                         2496
TRELLIS_DPR16X4               800
TRELLIS_FF                    550
```
`FMAX: ~ 90 MHz ~ 540 million 'ID in range?' computations per second ~ 31.5 Gbit per second pipeline input throughput`


# Day 4

```
inputs_process
     /|\
      |
     \|/
sliding_window
      |
     \|/
center_roll_accessible_pipeline
      |
     \|/
accum_pipeline_output
```
[Day 4](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/aof25/day4.c) requires checking eight adjacent positions around a central one on a grid. This is a `3x3` sliding window that computes a [kernel](https://en.wikipedia.org/wiki/Kernel_(image_processing)) function that counts neighbors. This design involves FIFOs forming a sliding window buffer and a pipeline for the kernel function. It is the most complicated PipelineC to read code in these examples and had to have a bunch of magic number constants to get the 'sliding' working right (off by one bugs etc): actually needed to run simulation for debug not just to get problem solution.

`inputs_process` sends one character per cycle into the `sliding_window` which expects a fixed `LINE_WIDTH` characters per line. After buffering enough input in FIFOs (see details in later section) the sliding window produces a `WINDOW_HEIGHT=3` `WINDOW_WIDTH=3` nine element window of characters. These windows are sent into the `center_roll_accessible_pipeline` which computes the neighbor counting kernel. The single bit 'is accessible' flag out of the pipeline is accumulated by `accum_pipeline_output` to get the problem solution.

The majority of code for this solution went into crafting the sliding window module `sliding_window` which consists of three FIFOs and a 3x3 shift register:
```
                              Sliding Window:
                              One column per cycle       3x3 shift registers
Input chars                   by reading from 3 fifo     output per cycle

--------------> LINE FIFO 0 ->| -> window next y[2] -> [x0y2, x1y2, x2y2]
            |-----------------| 
            |-> LINE FIFO 1 ->| -> window next y[1] -> [x0y1, x1y1, x2y1]
            |-----------------|   
            |-> LINE FIFO 2 --> -> window next y[0] -> [x0y0, x1y0, x2y0]
```
The `line_fifo` FIFO is sized to hold an entire `LINE_WIDTH` line of characters. Three instances of that FIFO are chained in series. Characters flow into the first FIFO, then into the second, and finally third. The state machine logic inside `sliding_window` reads from the FIFOs in such a way as to get new columns of data to shift into the 3x3 nine element set of registers. Each cycle the new shifted register contents are output from the window. The flow control `ready` feedback for one FIFO's outputs into another FIFOs inputs requires use of PipelineC specific [#pragma FEEDBACK](https://github.com/JulianKemmerer/PipelineC/wiki/Digital-Logic-Basics#feedback--backwards-propagating-signals--flow-control) wires that breaks normal feedforward C-like reasoning about variable values/'execution order'.

The `latency` for this design increases for larger `LINE_WIDTH` and `WINDOW_HEIGHT` due to sliding window buffering. Use `--comb --run 135` to simulate long enough to see the problem solution `Current total roll locations accessible: 13` printed to console.

The `center_roll_accessible_pipeline` computes the kernel function for `one window per cycle`, with `WINDOW_WIDTH|HEIGHT=3` nine bytes of input, the throughput at the pipeline input is `72 bits per cycle`. Scaling to a larger `WINDOW_HEIGHT` and `WINDOW_WIDTH` window sizes with more complicated kernel functions than `center_roll_accessible`, and more characters per line `LINE_WIDTH` is easy: the increased RAM and pipeline datapath width is handled as long as your FPGA has enough resources to instantiate in parallel, and the increased combinatorial logic depth is handled by autopipelining. `FMAX` is only limited by things that cannot be autopipelined. In this case, the `sliding_window` state machine (which includes the `line_fifo`s).

**Xilinx Artix 7 Vivado Synthesis:**

`WINDOW_WIDTH|HEIGHT=3, LINE_WIDTH=136 center_roll_accessible 1 stage pipeline` Resources:
```
CARRY4   |    30
LUT1     |     8
LUT2     |    27
LUT3     |    68
LUT4     |    52
LUT5     |    36
LUT6     |    73
RAMB18E1 |     3
SRL16E   |    27
FDRE     |   406
FDSE     |    19
```
`FMAX: ~ 170 MHz ~ 170 million window kernel functions per second ~ 12.24 Gbit per second pipeline input throughput`

**Lattice ECP5 OSS Cad Suite Synthesis:**

`WINDOW_WIDTH|HEIGHT=3, LINE_WIDTH=136 center_roll_accessible 1 stage pipeline` Resources:
```
CCU2C                          90
DP16KD                          3
LUT4                          222
TRELLIS_FF                    457
```
`FMAX: ~ 100 MHz ~ 100 million window kernel functions per second ~ 7.2 Gbit per second pipeline input throughput`


# Happy Holidays and Happy New Year!

Doing traditionally software focused programming problems like these Advent of Code puzzles in FPGA was quite the [nerd sniping](https://xkcd.com/356/) over the holiday break. These solutions take alot more effort when implemented in custom hardware than your typical simple software program. Thanks to the folks at Jane Street for the fun challenge :nerd_face: and for anyone taking the time to be reading this. 

-Julian

