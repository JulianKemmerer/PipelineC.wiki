# PipelineC

**Intro**

PipelineC is synthesized into hardware so we can't avoid talking hardware for long. 

Hardware modules have input ports. Input ports are modeled as function arguments. Function return statements are the single output port.

The body of a PipelineC function is synthesized to a hardware pipeline. That is, a sequential series of combinatorial stages of logic separated by registers.

Here is the PipelineC code that describes a pipelined floating point multiplier.

```
float main(float x, float y)
{
   return x * y;
}
```

You can think of the above function as executing over and over again in a loop, each time getting new inputs.

A hardware pipeline for almost any operating frequency can be synthesized by increasing the depth/latency of the pipeline. All functions (ex. including floating operations) are broken down into subpipelines thus allowing for fine grained control of synthesis results.

Any function that follows these rules should work - only the most basic C stuff works for now:
1. Only u/intN_t types, float, and structs are supported. (I mean any N - ex. uint13_t is OK).
2. No pointers. *Fundamentally non existent feature - implies a memory model.
3. No arrays. *For now... is complicated because kinda implies pointers.
3. No loops. *Yet, will be implemented via unrolling
4. No case statements, only IFs. . *Will implement in time
5. No sizeof(). *Will implement as compile time constant replacement.
6. No mod,% function. *Will implement similar to division in time
7. No augmented assignment, ex. += . *Will implement in time
8. No bool operators since no bool types. Use bitwise operators on uint1_t. *Can implement in time
9. No conditional evaluation, ex. ? : , use IFs for now. *Can implement like IFs
10. No increment or decrement operators. *Will implement in time
11. No casting operation. *Can implement - if needed?
12. Only a single return statement per function. *Will fix in time
13. Don't put a bunch of stuff in a single line of code since I haven't implemented column numbers yet in tagging code locations.

Pretty much only function calls, simple binary operations, local variables, global variables, and IF statements are available right now.

**Woah, global variables how do they work?**

Well, they just barely started working and are kinda where I hope some magic happens. I am looking for feedback on how this interpretation of global variables resonates with software developers.

Here is PipelineC code that toggles between multiplying or dividing two floating point numbers depending on a global select variable. This global variable is modeled as a single hardware register in addition to the pipeline registers for the main function.

```
uint1_t select;
uint1_t toggle_select()
{
   if(select)
   {
      select = 0;
   }
   else
   {
     select = 1;
   }
   return select;
}

float main(float x, float y)
{
   uint1_t select_local;
   select_local = toggle_select();
   float rv;  
   if(select_local)
   {
       rv = x * y;
   }
   else
   {
       rv = x / y;
   }
   return rv;
}
```

But whats the deal with 'select_local' and putting the toggle in a separate function?
Take a look at these rules for globals:
1. Any function using a global variable cannot be pipelined. That is, these functions fundamentally limit the operating frequency of your pipeline and should be made as simple as possible.
2. Functions that use global variables or call other functions that use global variables can only be called once. *Currently a second invocation of the function would act like a separate instance (ex. duplicates the 'select' global/register - not like regular C - want to fix).
3. Functions that use global variables or call other functions that use global variables cannot be called conditionally, ex. can't be inside IF. *Really want to fix this... but is really difficult

**Wait, wait, wait, what hardware does this actually implement?**
The above example implements two separate floating point modules - one for the divide, one for the multiply.
The two operations are performed in parallel and their results muxed to get the return value.

Aw, wow, no resource sharing? Well ok, advanced user, the floating point operators are implemented as PipelineC functions that you can modify. Combine the code for the divide and multiply into one function, add in the muxing logic, and begin finding places where you can share variables/operators/etc to construct this shared multiplier/divider unit of yours.

**This is cool and all but what am I supposed to do with this limited version of C?**

I am working on a basic 100Mb/s networking (eth/ip/udp) implementation.

The example uses a Digilent Arty Artix-35T board.
https://store.digilentinc.com/arty-a7-artix-7-fpga-development-board-for-makers-and-hobbyists/

It uses a 32 bit AXIS (Advanced eXtensible Interface Streaming 4) interface from a Xilinx Tri-Mode Ethernet MAC. You might need to obtain an additional free license for the TEMAC - yeah, super annoying.

**Don't put too much weight behind the name 'AXIS' - its really simple:**

Say I want to send you 7 bytes. I can send it over in one chunk of 7 bytes or maybe I'll use 32b AXIS to do it in chunks of 4 bytes.
```
uint32_t data;
```
If you think of the main function as being run in a loop then AXIS is how you receive a byte array over time. Sometimes in this loop you may have a valid set of 4 bytes to receive and sometimes not.
```
uint32_t data;
uint1_t valid; // The data is valid right now - do something with it
```
How will I know when I have received all the bytes? Tell me when I get the last bytes.
```
uint32_t data;
uint1_t valid; // The data is valid right now - do something with it
uint1_t last; // Last 4 bytes flag
```
But wait - two chunks of 4 bytes is 8 bytes total not 7! Well, only keep 3 bytes of the last chunk.
```
uint32_t data;
uint1_t valid; // The data is valid right now - do something with it
uint1_t last; // Last 4 bytes flag
uint4_t keep; // A bit for each byte in data (ex. keep = 7 (binary 0111) means keep only the first 3 bytes of data)
```
Ok so sending 7 bytes would look like this over time:
```
// 0+ iterations with valid=0
[... valid = 0; ...]
// The first chunk of 4 bytes
[data = (byte3, byte2, byte1, byte0); valid = 1; last = 0; keep=15]
// 0+ iterations with valid=0
[... valid = 0; ...]
// The last chunk of 3 bytes
[data = (<invalid>, byte6, byte5, byte4); valid = 1; last = 0; keep=7]
```
You can use AXIS to send any length byte array.
```
typedef struct axis32_t
{
	uint32_t data;
	uint1_t valid;
	uint1_t last;
	uint4_t keep;
} axis32_t;
```
So receiving a packet can look like:
```
... receive(axis32_t payload_axis)
{

}
```
And transmitting a packet can look like:
```
axis32_t transmit(...)
{
  axis32_t payload_axis;
  ...
  return payload_axis;
}
```

**So what does this example project do?**

I'll tell you when I'm done.

