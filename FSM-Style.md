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

It is possible to write a state machine in 'regular' PipelineC without `__clk()` operators. Instead each FSM state and transition logic is explicitly written as PipelineC code (similar to regular HDL) - this is verbose but works. Instead, the FSM style discussed  here is essentially a layer of code generation creating that verbose code for the user, states are derived from `__clk()` use.

The full syntax for declaring an instance of the `test1` FSM looks like so:
```c
uint32_t test1(uint32_t x)
{
  __clk();
  uint32_t rv = x + 1;
  return rv;
}
#include "test1_FSM.h"
#pragma MAIN test1_wrapper
uint32_t test1_wrapper()
{
  test1_INPUT_t i;
  i.x = 2;
  i.input_valid = 1;
  i.output_ready = 1;
  test1_OUTPUT_t o = test1_FSM(i);
  return o.return_output;
}
```
The `#include "test1_FSM.h"` signals that the `test1` function is a finite state machine, and is also the name of the generated file where PipelineC code describing the derived FSM will go.

These FSM style functions include input and output handshaking signals `_valid/_ready` - for function entry and return. As such, inside the generated `_FSM.h` are structs that define input and output types like `test1_INPUT_t` and `test1_OUTPUT_t`. These types are used for the generated `test1_FSM` function, which is used when instantiating the module in the top level `MAIN` of the design.

Using the generated `_FSM()` function and handshake signal structs from generated code is only needed when the function is at the top level of the design or connecting with other non-FSM style PipelineC. I.e. Calling other FSM functions from in an FSM looks as expected, regular C function call syntax.

# Loops

Consider the below function that first waits for 5 clocks, then 4, ... down to 1. It does this via a `wait` function the pressuably does `__clk()` a number of times specified by the input argument. This code compiles fine.
```c
uint32_t wait_test()
{
  uint32_t clocks_to_wait = 5;
  while(clocks_to_wait > 0)
  {
    wait(clocks_to_wait);
    clocks_to_wait -= 1;
  }
  return clocks_to_wait;
}
```

This implementation of the `wait()` function `will not compile`:
```c 
uint32_t wait(uint32_t clocks)
{
  while(clocks > 0)
  {
    clocks -= 1;
  }
  return clocks;
}
```

`By default all loops are unrolled`, i.e. could decrement the `clocks` value any number of times in one clock cycle by concatentating subtractors in combinatorial logic. The tool does not know how to spread the loop across multiple clock cycles unless instructed how to do so. A `__clk()` can be added to the loop body and the code now `compiles fine`.
```c
uint32_t wait(uint32_t clocks)
{
  while(clocks > 0)
  {
    __clk();
    clocks -= 1;
  }
  return clocks;
}
```

The `wait_test()` function does not need a `__clk()` in it's loop body since use of the FSM style `wait` function now includes the clock delay markers.

![sim1](https://imgur.com/BoTyVHV.png)


# Single Instance FSMs / Shared Regions

By default in PipelineC, multiple function calls at multiple times/places in code does not refer to the same hardware. Instead, typically new duplicate instances of the subroutine FSM logic are created for each ~'call location'.

This can be overridden by signalling that a certain function call should not be duplicated, and only a single instance will be shared among many calling locations in code.

```c
todo
```

Sharing regions among N threads can be worst can ~1/N throughput /serialized access. Generally dont have more threads than stages/steps/ between returning to same shared resource. Adding a shared resource incurs resource cost too, width of inputs x number of arbitration inputs of muxes. Whats more util 2 resources or 1 resource + arb muxing to share?


# Multiple IO Functions / Yield

Only works/makes sense for FSMs wired to non-FSM code. I.e. using `_FSM()` functions from generated headers.