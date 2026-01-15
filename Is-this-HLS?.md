`Is PipelineC high level synthesis (HLS)?`

It is certainly HLS-like in being able to automatically pipeline combinatorial logic. But outside of HLS-like automatic pipelining, much of the language behaves like Verilog RTL with a different syntax _(people like Verilog because it's C-like right? We'll here ya go...)_.

```c
// Functions = Modules
// Invocation = Instantiation
// Pass by value only
// Multiple outputs requires a struct to return
typedef struct my_outputs_t{
  // These are 'out' direction signals
  uint1_t one_bit;
  type_t a_struct;
}my_outputs_t;
my_outputs_t my_module(
  // These are 'in' direction signals
  uint2_t two_bits_unsigned,
  uint1_t two_bits_array[2]
){
  // Static local variables are registers
  static uint32_t my_counter;
  static state_t my_state;
  // Maintains state cycle to cycle, call to call
  my_counter += 1;
  // FSMs are just functions with stateful static local variables
  my_state = IDLE;
  // Using functions is module instantiation
  type_t thing = foo(my_counter);
  // Return drives output ports
  return stuff;
}
```

All the important design decisions: 'what part of the design is is comb logic? what is registers? what is an FSM? what is a [RAM](https://github.com/JulianKemmerer/PipelineC/wiki/Arrays)? what is a FIFO? what is a pipeline? etc' are all described directly in PipelineC code and not decided for you by the compiler. It's just calling functions instead of instantiating modules for the most part. Check out some more basic examples [here](https://github.com/JulianKemmerer/PipelineC/wiki/Digital-Logic-Basics).

The only HLS-like thing in PipelineC is automatic pipelining which behaves a lot like [retiming](https://en.wikipedia.org/wiki/Retiming). In the next few sections we will see how this is done manually but mechanically in traditional HDLs, and how PipelineC can automate it.

# RTL Retiming

Regarding the 'high levelness' of autopipelining consider this Verilog and a flow familiar to digital designers:
```sv
always_ff@(posedge clk)begin
  product <= a * b;
end
```

Typically you have some maximum operating frequency `FMAX` you want to achieve.

`1. Run synthesis/pnr to find out design current FMAX`

You might find that the design has combinatorial delay that is longer than your allotted FMAX clock period.

`2. Add registers around the long combinatorial logic`
```sv
always_ff@(posedge clk)begin
  a_reg <= a;
  b_reg <= b;
  product <= a_reg * b_reg;
end
```

Now the multiplier is given an entire clock cycle between and input and output register. 

But oh darn, it's a big multiplier and doesn't meet timing even given a full clock cycle.

`3. Add more registers and rely on retiming`
```sv
always_ff@(posedge clk)begin
  a_reg <= a;
  b_reg <= b;
  product <= a_reg * b_reg;
  product_reg2 <= product;
end
```

Modern synthesis tools typically have the ability the use the extra pipeline stages added to retime the combinatorial logic of the `*` multiply operator.

Then enjoy the pain point of:

`4. Change surrounding modules to account for pipeline delay`

Now that this multiplier has been determined to require ~2-3 cycles of pipelining to meet the FMAX goal, the rest of the design that uses this multiplier needs to be changed to account for the new delay.

`5. Deal with unexpected/varying results`

Sometimes synthesis tool retiming doesn't behave as expected (or worse doesn't work/exist at all). Retiming is only meant to work for a handful of pipeline stages and doesn't reliably work for arbitrary combinational logic.

# 'Verilog is C-like'

Above the combinatorial logic discussed was a multiply `*` operator. But what about functions in general?

```sv
function [31:0] mul (int x, y);
  return x * y;
endfunction
```

Works fine:
```sv
always_ff@(posedge clk)begin
  product <= mul(a, b);
end
```

Should also work and retime correctly:
```sv
always_ff@(posedge clk)begin
  a_reg <= a;
  b_reg <= b;
  product <= mul(a_reg, b_reg);
  product_reg2 <= product;
end
```

Uh oh:
```sv
function [31:0] div (int x, y);
  return x / y;
endfunction
```

The combinatorial logic has changed from being a multiplier to something with even longer comb. delay. A divider!

~2-3 pipeline stages of retiming isn't enough to meet the FMAX. Surely we can just keep adding registers!?
```sv
always_ff@(posedge clk)begin
  a_reg0 <= a;
  b_reg0 <= b;
  a_reg1 <= a_reg0;
  b_reg1 <= b_reg0;
  ...
  a_regN <= ...;
  b_regN <= ...;

  result <= div(a_regN, b_regN);

  result_reg0 <= result;
  result_reg1 <= result_reg0;
  ...
  result_regN <= ...;
end
```
This does not work. Ex. adding 32 stages of registers will not get you a 32 stage pipelined divider. (Let me know if your synthesis tool does this!). What results is a handful of retimed stages and empty stages / shift registers for the rest.

Luckily division can be easily pipelined and here enters a human to manually decide how many pipeline stages are needed to break the comb logic of the division into chunks small enough to meet the FMAX.

Uh oh again!:
```sv
function [31:0] my_alu(int x, y, logic op);
  logic [31:0] result;
  if(op)begin
    result = mul(x,y);
  end else begin
    result = div(x,y);
  end
  return result;
endfunction
```
The function continues to grow! It now has `if` statements in there!? Just muxes after synthesis...

And `for` loops too!? Just unrollable loops for synthesis...
```sv
function [31:0] cubed(int x);
  logic [31:0] result = x;
  for(int i=0; i<2; i+=1)begin
     result *= x;
  end
  return result;
endfunction
```

Wow Verilog really is C-like for functions with blocking assignments, loops, if-else etc.

```c
int32_t my_alu(int32_t x, y, uint1_t op){
  int32_t result;
  if(op){
    result = mul(x,y);
  }else{
    result = div(x,y);
  }
  return result;
}
```

It's just too bad retiming doesn't work for arbitrarily deep comb logic and reliably across synthesis tools...

# PipelineC Autopipelining

PipelineC is an HDL built around the core feature of taking pure C functions and producing pipelines.

The PipelineC tool works by automating the above flow that digital designers are already familiar with: run synthesis/pnr for timing feedback, and repeatedly add more pipeline stages to meet increasing FMAX goals. (Can also be run in reverse, tell me the FMAX for a design with N stages).

If some section of RTL needs to be hand pipelined by some human to meet timing on different FPGA platforms, then that code is no longer portable for reusable libraries. The answer to how many pipeline stages are needed to meet a timing goal is just a function of the comb logic and physical timing characteristics of the device. Why do we need a human in the loop to produce such a mechanical result?

HLS is alot more than evaluating `fmax = f(comb logic, pipeline latency)` for pipelining. It's true HLS tools do offer automatic pipelining as a feature. However, autopipelining of pure combinatorial logic functions alone - which is little more than an expanded version of basic synthesis retiming - is not HLS.
