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
  * uint<Y-X+1>-t <type_prefix>_Y_X(<type>)
  * Ex. uint16_t uintX_15_0(uintX_t data)


