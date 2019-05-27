This isn't PipelineC++ folks. One step at a time.

I want PipelineC code to compatible with regular C compilers for easy functional verification of your hardware. There would need to be some extra work done to setup running main in a loop to mimic clock cycles, etc, but it can be done. I don't want to add new language features to standard C.

With that said, some concepts just beg to be implemented with template types and so really benefit from being implemented as auto generated C code.

##### Table of Contents
* [u/intN_t Types](#uintn)  
* [Bit Manipulation](#bitmanip)  

<a name="uintn"/>

# u/intN_t Types
* Any 'N' is supported, ex. uint13_t
* Generated typedefs in header files "uintN_t.h" and "intN_t.h"

<a name="bitmanip"/>

# Bit Manipulation
Unions can be complicated since they can rely on the layout of bytes in memory. There is no memory model. So for now there are auto generated bit manipulation functions for built in types.
* Bit select
  * uint<Y-X+1>_t <type_prefix>_Y_X(<type>)
  * Ex. uint16_t uintX_15_0(uintX_t data); // data[15:0], select bits 15 down to 0 
* Bit concatenation
  * uintX_t <type_prefix_0>_<type_prefix_1>(<type0>, <type1>)
  * Result size X is sum of input sizes
  * Ex. uint16_t uint14_uint4(uint14_t x, uint4_t y); // Upper 14 bits and lower 4 bits of a uint16_t
* Bit duplication
  * uint<Y>_t <type_prefix>_X(<type>)
  * Result width is X times the input width
  * Ex. uint16_t uint4_4(uint4_t x); // Repeat a uint4_t 4 times to form uint16_t
* Bit assignment
  * base_t <base_type_prefix>_<assignment_type_prefix>_X(<base>, <assignment>)
  * Assign data at bit position X in the base value. Result width is same as base.
  * Ex. uint64_t uint64_uint16_2(uint64_t in, uint16_t x); // in[17:2] = x

