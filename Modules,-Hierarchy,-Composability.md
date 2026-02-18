# Top Level IO


It has [proved useful](https://github.com/JulianKemmerer/PipelineC/wiki/Dev-Board-Setup#top-level-inputs-and-outputs) to use [shared global variable wires](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables) to create globally visible versions of ports so multiple function instances can easily use the port. Helper macros from [compiler.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/compiler.h) can be used to do this:

```c
#include "compiler.h"
DECL_INPUT(type_t, name)
DECL_OUTPUT(type_t, name)

// Register versions have '_REG' appended to top level port names in output HDL
DECL_INPUT_REG(type_t, name)
DECL_OUTPUT_REG(type_t, name)
```

Otherwise any function marked as a [pragma](https://github.com/JulianKemmerer/PipelineC/wiki/Pragmas) 'MAIN',  ex. `#pragma MAIN my_main_inst`, will have its inputs and output exposed as ports on the top level generated VHDL module.
ex.

```c
#pragma MAIN_MHZ my_main 100.0
uint8_t my_main(uint8_t input_port_name)
{
  return ...
}
```
```vhdl
entity top is
port(
  clk_100p0 : in std_logic;
  -- IO for each main func
  my_main_input_port_name : in unsigned(7 downto 0);
  my_main_return_output : out unsigned(7 downto 0)
);
end top;
```

## Clocks

By default PipelineC names clock ports with the rate included, ex. `clk_100p0`. This behavior can be overidden by creating an input with a constant name and telling the tool that input signal is a clock of specific rate:
```c
// Make top level 'clk' port
// that maps to the 100MHz clock in the design
#include "compiler.h"
DECL_INPUT(uint1_t, clk)
CLK_MHZ(clk, 100.0)
```

# Global Wires/Ports

## Feed forward vs point to point

![stylediagram](https://i.imgur.com/cJaG0CF.png)

## Feed forward nested functions
```c
// sub.c
output_t sub(input_t input)
{
  // Do work on input to get output 
  return work(input);
}
``` 
```c
// top.c
#include "sub.c"
output_t top(input_t input)
{
  return sub(input);
}
``` 

## Point to point wires between modules

```c
// top.c
// Globally visible ports/wires
input_t top_to_sub; // Output from top, input to sub
output_t sub_to_top; // Input into top, output from sub
output_t top(input_t input)
{
  top_to_sub = input;
  return sub_to_top;
}
```
```c
// sub.c
#include "top.c"
void sub()
{
  // Do work on input to get output
  input_t input = top_to_sub;
  output_t output = work(input);
  sub_to_top = output;
}
```

# Using both - debug/status LEDs example

![bothstyles](https://i.imgur.com/0zWLVrZ.png)

As opposed to rewiring the LEDs manually through the ports of `top`,`sub`, and `work` using a globally visible point to point wire makes reading and writing arbitrary signals in the design possible.

```c
// leds.c
uint4_t leds; // Globally visible port/wire name
uint4_t leds_module()
{
  // Drive the output port with the global wire
  return leds;
}
```
```c
#include "leds.c"
output_t work(input_t input)
{
  // Doing lots of complicated stuff
  // ...
  // Lets drive status leds
  leds = 0xF;
  // ...
} 
output_t sub(input_t input)
{
  return work(input);
} 
output_t top(input_t input)
{
  return sub(input);
}
```
