**WORK IN PROGRESS**


***

`Is PipelineC high level synthesis (HLS)?`

It is certainly HLS-like in being able to automatically pipeline combinatorial logic. Outside of HLS-like automatic pipelining, much of the language behaves like Verilog with a different syntax _(people like Verilog because it's C-like right? We'll here ya go...)_.

All the important design decisions: 'what part of the design is is comb logic? what is registers? what is an FSM? what is a RAM? what is a FIFO? what is a pipeline? etc' are all described directly in PipelineC code and not decided for you by the compiler.

The only HLS-like thing is automatic pipelining which behaves alot like [retiming](https://en.wikipedia.org/wiki/Retiming).

# RTL Retiming

So regarding the 'high levelness' of autopipelining consider this Verilog and a design flow familiar to digital designers:
```sv
always_ff@(posedge clk)begin
  product <= a * b;
end
```

Typically you have some maximum operating frequency `FMAX` you want to achieve, say for example `150MHz`.

`1. Run synthesis/pnr to find out design current FMAX`

You might find that the design has combinatorial delay that is longer than your allotted FMAX clock period, say reaches just ~`50MHz`.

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

However, this retiming is only meant to work for a handful of pipeline stages and doesn't reliably work for arbitrary combinational logic.

# 'Verilog is C-like'

Above the combinatorial logic discussed was a multiply `*` operator. What about functions?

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
This does not work. Ex. adding 32 stages of registers will not get you a 32 stage pipelined divider. (Let me know if your synthesis tool does this!). What results is a handful of retimed stages and empty stages / shift registers.

Luckily division can be easily pipelined and here enters a human to manually decide how many pipeline stages are needed to break the comb logic of the division into chunks small enough to meet the FMAX.

Oh no again!:
```sv
function some_type_t my_func(other_type_t x);
  

  return x / y;
endfunction
```



using functions
if = mux
loops are unrolled





# PipelineC Autopipelining

can make use of manufacturer synth retiming but doesnt/cant rely on it for large clouds of comb logic