**This is a work in progress.**


***


This page describes the 'finite state machine style' of writing PipelineC code. Inspired by [Silice's](https://github.com/sylefeb/Silice) clock step operator, PipelineC introduced a `__clk()` function that allows the generation of complex derived finite state machines.

make diagram of comb logic -> regualr state cmahine -> to both auto pipelined and clock-marked fsm style (root is comb logic)

# Basic Example

Consider these three examples(todo link)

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

Comb adder

Add fsm with clock before Vs. clock after add
Adder/sum in a loop with clock before vs after

# Syntax

Need wrapper for top level, input valid and ready, output valid and ready signals, need _FSM.h include (mention .h included generated pipelinec FSM code)


# IO Functions / Yield


# Single Instance FSMs / Shared Regions

Sharing regions among N threads can be worst can ~1/N throughput /serialized access. Generally dont have more threads than stages/steps/ between returning to same shared resource. Adding a shared resource incurs resource cost too, width of inputs x number of arbitration inputs of muxes. Whats more util 2 resources or 1 resource + arb muxing to share?