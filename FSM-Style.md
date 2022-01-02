**This is a work in progress.**

make diagram of comb logic -> regular state machine -> to both auto pipelined and clock-marked fsm style (root is comb logic)

***


This page describes the 'finite state machine style' of writing PipelineC code. Inspired by [Silice's](https://github.com/sylefeb/Silice) clock step operator, PipelineC introduced a `__clk()` function that allows the generation of complex derived finite state machines.


# Basic Example

Consider these [three examples](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/fsm_style.c):

```c
// No clock cycles, combinatorial logic
uint32_t test0(uint32_t x)
{
  uint32_t rv = x + 1;
  return rv;
}

// One clock cycle before add, a FSM
uint32_t test1(uint32_t x)
{
  __clk();
  uint32_t rv = x + 1;
  return rv;
}

// One clock cycle after add, a FSM
uint32_t test2(uint32_t x)
{
  uint32_t rv = x + 1;
  __clk();
  return rv;
}
```
and how they behave over time:
![sim0](https://imgur.com/ZRvcXwY.png)
These test cases drive the input `x` with `2`, thus expecting `3` as the returned output.
`test0` is combinatorial logic. The output is immediately, in the same cycle, available at the output.

`test1` introduces a clock cycle `__clk()` of delay. Notice how the return value `registers_r.state_regs.rv` for `test1` compares with `test2`: there is a one clock cycle delay in `test1` before the `rv` state register takes its value.

However note the return value output of the function `return_output.return_output` and its associated handshake valid signal `return_output.output_valid`: In both `test1` and `test2` the returned value is `3` during the second cycle. This is because both functions are describing two clock cycles of computation, only slightly different combinatorial logic data paths.

In `test1` the `x` input value is registers and saved for after the `__clk()`. Meaning the data path for `test1` is from an `x` register through an adder  to the output return value port. (the `rv` register is actually unused and optimizes away in synthesis)

In `test2` the `x` input value is used before the `__clk()`. This means the data path for `test2` is from an input port `x` (no register) through an adder as combinatorial logic to an `rv` register. In the second cycle the `rv` register drives the output return value port.

`__clk()` is essentially used as dividing marker for how combinatorial logic should be divided / where registers will be used.

# Syntax

Need wrapper for top level, input valid and ready, output valid and ready signals, need _FSM.h include (mention .h included generated pipelinec FSM code)

# Loops

Need manual __clk() if not using funcs that use __clk()

# Multiple IO Functions / Yield


# Single Instance FSMs / Shared Regions

Sharing regions among N threads can be worst can ~1/N throughput /serialized access. Generally dont have more threads than stages/steps/ between returning to same shared resource. Adding a shared resource incurs resource cost too, width of inputs x number of arbitration inputs of muxes. Whats more util 2 resources or 1 resource + arb muxing to share?