**WORK IN PROGRESS**


***

`Is PipelineC high level synthesis (HLS)?`

It is certainly HLS-like in being able to automatically pipeline combinatorial logic. Outside of HLS-like automatic pipelining, much of the language behaves like Verilog with a different syntax _(people like Verilog because it's C-like right? We'll here ya go...)_.

All the important design decisions: 'what part of the design is is comb logic? what is registers? what is an FSM? what is a RAM? what is a FIFO? what is a pipeline? etc' are all described directly in PipelineC code and not decided for you by the compiler.

Th only HLS-like thing is automatic pipelining which behaves alot like [retiming](https://en.wikipedia.org/wiki/Retiming). 

So regarding the 'high levelness' of autopipelining consider this Verilog:
```sv
always_ff@(posedge clk)begin
  product <= a * b;
end
```

TODO

mult retiming
using functions
if = mux
loops are unrolled
can make use of manufacturer synth retiming but doesnt/cant rely on it for large clouds of comb logic