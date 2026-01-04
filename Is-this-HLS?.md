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



TODO

mult retiming
using functions
if = mux
loops are unrolled
can make use of manufacturer synth retiming but doesnt/cant rely on it for large clouds of comb logic

# PipelineC Autopipelining

