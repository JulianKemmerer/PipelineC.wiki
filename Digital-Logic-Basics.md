This page describes basic examples common to most HDLs. Ultimately these should not be very interesting. 

First understand how you can translate between PipelineC [global functions](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables) and regular HDL processes.

# Processes / Modules

Consider the following generic VHDL:

```vhdl
-- Combinatorial logic with a storage register
signal the_reg : some_type_t;
signal the_wire : some_type_t;
process(input_wire, the_reg) is -- inputs sync to clk
    variable input_variable: some_type_t;
    variable the_reg_variable : some_type_t;
begin
    input_variable := input_wire;
    the_reg_variable := the_reg;

    -- ... Do work with 'input_variable', 'the_reg_variable'
    -- and other variables, functions, etc and it kinda looks like C ...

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
    //... Do work with 'input', 'the_reg'
    //... and other variables, functions, etc...

    // Return connects output port
    return the_reg;
}
```

PipelineC functions are a single clock domain, rising edge assumed. Function arguments are input ports, the return value is the output port.

# Wires

These wires are contained within a single function/module/process and differ from the 'global clock crossing wires' discussed below.

```c
... 
{
    // Assigning to local variables creates wires; standard C assignment behavior
    // Data flows from function inputs to function return
    float x = y; // Wire from whatever is driving y to x
}
```

# Registers

```c
input_t input_reg;
output_t output_reg;
output_t func(input_t in_wire)
{
    // Reading directly from a register and assigning it to the return value is an output reg
    // Good practice to do at the start of function to ensure any future logic driving to output_reg
    // is not what is going out the output port
    output_t out_wire;
    out_wire = output_reg;

    // ... function combinatorial logic using output_reg and and input_reg variables as desired ...

    // Assigning to a register reading directly from an input is an input reg
    // Good practice to do the end of function to ensure any prior reads from input_reg 
    // are from the global state any not just a pass through of the in_wire
    input_reg = in_wire;

    return out_wire;
}
```

# Simple Gates

```c
uint1_t a_gate_example(uint1_t in0, uint1_t in1)
{
    return in0 & in1; // Or, xor, etc
}
```

# Counter
```c
uint32_t counter_reg;
uint32_t counter(uint1_t increment)
{
    if(increment)
    {
       counter_reg += 1
    }
    return counter_reg;
}
```

# Backwards propagating signals / Flow control / Moving data between functions / Clock domain crossings
In PipelineC signal flow is from inputs to return output. However, in digital logic it is often necessary to send signals in the opposite direction of data flow. Currently this is accomplished using the [clock domain crossing](https://github.com/JulianKemmerer/PipelineC/wiki/Main-Function-Clock-Crossings) mechanism in PipelineC = a clock crossing between the same clock domain == a wire. These backwards flowing signals can be though of as leaving a function, outside of the function propagating backwards towards the inputs, and then reentering the function in a forward direction to be read like a normal wire (though carrying backwards propagated value).

Clock domain crossings are the general mechanism for moving data between main functions. See the documentation [here](https://github.com/JulianKemmerer/PipelineC/wiki/Main-Function-Clock-Crossings).

# More Examples
Continue onto the LEDs and UART [examples](https://github.com/JulianKemmerer/PipelineC/wiki/Arty-Board-Examples) on a real board.