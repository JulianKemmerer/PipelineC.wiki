
This example discusses the compiler-autopipelining of a rather large cryptographic hash function. 

@Wolf9466_TODO created a highly pipelined hand written Verilog implementation in addition to some test C code. It is the test C code which is synthesized as PipelineC and compared to the Verilog implementation.

Some information on the hash function from @Wolf9466_TODO: The cryptocurrency Nexus uses a SK1024 proof-of-work which consists of two Skein block processes and three Keccak block processes. It's run on the block header - `Keccak-1024(Skein-1024(data))`

Original C code test for the Verilog [NXSTest.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/NXSTest.c)

Modified C code for synthesis [NXSTest_syn.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/NXSTest_syn.c)

# C Code Changes for Synthesis

Pointers to fixed size arrays were replaced with `fixed size arrays passed by value`. This include the creation of `structs to return` when this was necessary.  `Run-time constant values` as variables were replaced with `macro unrolling, and inlining of some functions` and some bulky bit manipulations ORing bits together were replaced by `compiler built in bit manipulations functions`. (need better constant propagation across function boundaries and graph partitioning/pattern matching to use as originally written - anyone want to help with graph optimizations?). memcpy and memset replaced with some `arrays.h` macros for copying array contents. Finally some function `inner loops were made into isolated single iteration functions`: for synthesis time/quality of results.

# Main pipeline structure

```c
#pragma MAIN_MHZ DoNXSTest 850.0 // Timing goal
// Two input port u64 arrays, and one u64 output
uint64_t DoNXSTest(uint64_t State[27], uint64_t Key[17])
{
  // T constants inside func
  SkeinRoundTest_t srt = SkeinRoundTest0(State, Key); 
  State = srt.State;
  Key = srt.Key;
  
  //memcpy(Key, State, 128); // Key[127:0] = State[127:0]
  ARRAY_COPY(Key, State, 16)
  //memset(State, 0x00, 128);  
  ARRAY_SET(State, 0x00, 16)
   
  Key[16] = SKEIN_KS_PARITY;
  uint32_t i;
  for(i = 0; i < 16; i+=1) Key[16] ^= Key[i];
  
  // T constants inside func
  SkeinRoundTest_t srt = SkeinRoundTest1(State, Key);
  State = srt.State;
  Key = srt.Key;
  
  //printf("Result after full Nexus second block process:\n");
  
  uint64_t KeccakState[25];
  // memset(KeccakState, 0x00, 200);
  ARRAY_SET(KeccakState, 0x00, 25)
  // memcpy(KeccakState, State, 72);
  ARRAY_COPY(KeccakState, State, 9) 
  
  keccackf_t k = keccakf(KeccakState);
  KeccakState = k.st;
  
  for(i = 0; i < 7; i+=1) KeccakState[i] ^= State[i + 9];

  KeccakState[7] ^= 0x0000000000000005ULL;
  KeccakState[8] ^= 0x8000000000000000ULL;
  
  k = keccakf(KeccakState);
  KeccakState = k.st;

  k = keccakf(KeccakState);
  KeccakState = k.st;
  
  return(KeccakState[6]);
}
```

Data flows from inputs to the output return value. This is a pure function and all function inputs and outputs are passed by value.

The PipelineC tool produces a (currently crude) visual aid 'pipeline map' for identifying the critical path delay through your code. Being text based it is too large to show here but it can be seen _TODO LINK_ that the two `SkeinRoundTest` blocks are ~1/2 of the datapath total length. Followed by the three `keccakf` blocks which take up the later ~1/2 of the datapath.

The comb. logic path 
```
  Source:                 Key_input_reg_reg[13][1]/C           
  Destination:            return_output_output_reg_reg[16]/D                      
  Path Group:             clk
  Path Type:              Setup (Max at Slow Process Corner)
  Data Path Delay:        221.741ns  (logic 74.309ns (33.512%)  route 147.431ns (66.488%))
  Logic Levels:           974  (CARRY8=362 LUT1=2 LUT2=25 LUT3=38 LUT4=318 LUT5=155 LUT6=74)
```

It is this comb. logic that the PipelineC compiler begins to autopipeline.


# Synthesis Results

Part: `xcvu9p-flgb2104-2-i`

# Original Hand Written Verilog Comparison

Structure: A 390 stage pipeline splitting the two Skein block processes and three Keccak block processes.

Part: `xcvu33p-fsvh2104-2L-e`

Utilization
```
+----------------------------+--------+-------+-----------+-------+
|          Site Type         |  Used  | Fixed | Available | Util% |
+----------------------------+--------+-------+-----------+-------+
| CLB LUTs*                  | 333899 |     0 |    439680 | 75.94 |
|   LUT as Logic             | 331829 |     0 |    439680 | 75.47 |
|   LUT as Memory            |   2070 |     0 |    205440 |  1.01 |
|     LUT as Distributed RAM |      0 |     0 |           |       |
|     LUT as Shift Register  |   2070 |     0 |           |       |
| CLB Registers              | 529262 |     0 |    879360 | 60.19 |
|   Register as Flip Flop    | 529262 |     0 |    879360 | 60.19 |
|   Register as Latch        |      0 |     0 |    879360 |  0.00 |
| CARRY8                     |  15280 |     0 |     54960 | 27.80 |
| F7 Muxes                   |      0 |     0 |    219840 |  0.00 |
| F8 Muxes                   |      0 |     0 |    109920 |  0.00 |
| F9 Muxes                   |      0 |     0 |     54960 |  0.00 |
+----------------------------+--------+-------+-----------+-------+
```

Timing Report:

![wtiming](https://imgur.com/PaXbkBel.png)

An `fmax` of roughly ~`846MHz` = ~1.182ns period.

