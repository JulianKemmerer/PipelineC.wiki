This page describes basic examples common to most HDLs. Ultimately these should not be very interesting. 

First understand how you can translate between PipelineC [global functions](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables) and regular HDL processes.

# Processes / Modules

Consider the following generic VHDL:

```vhdl
-- Combinatorial logic with a storage register
signal the_reg : some_type_t;
signal the_wire : some_type_t;
process(input, the_reg) is -- inputs sync to clk
    variable input_variable: some_type_t;
    variable the_reg_variable : some_type_t;
begin
    input_variable := input;
    the_reg_variable := the_reg;

    ... Do work with 'input_variable', 'the_reg_variable'
    and other variables, functions, etc and it kinda looks like C ...

    the_wire <= the_reg_variable;
end process;
the_reg <= the_wire when rising_edge(clk);

output <= the_wire;
```

The equivalent PipelineC is

```c
some_type_t the_reg;
some_type_t some_func_name(some_type_t input) 
{
    ... Do work with 'input', 'the_reg'
    ... and other variables, functions, etc...

    // Return==output
    return the_reg;
}
```

PipelineC functions are a single clock domain. Function arguments are input ports, the return value is the output port.

# Wires

```c
... 
{
    // Assigning to local variables creates wires
    float x = y; // Wire from whatever is driving y to x
}
```