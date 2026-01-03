**WORK IN PROGRESS**


***

`Is PipelineC high level synthesis (HLS)?`

It is certainly HLS-like in being able to automatically pipeline combinatorial logic. Outside of HLS-like pipelining, much of the language behaves like Verilog with a different syntax. People like Verilog because it's C-like right? We'll here ya go...

Regarding the 'high levelness' of autopipelining or [retiming](https://en.wikipedia.org/wiki/Retiming) consider this Verilog:
```sv
always_ff@(posedge clk)begin
  product <= a * b;
end
```





TODO

All the important design decisions: 'what part of design is is comb logic? what is registers? what is an FSM? what is a RAM? what is a FIFO? what is a pipeline? etc' are all described directly in PipelineC code and not decided for you by the tool.


only auto hls like thing is retiming

mult retiming
using functions
if = mux
loops are unrolled