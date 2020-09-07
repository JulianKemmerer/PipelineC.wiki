PipelineC is pure python other than calls to the manufacturer specific synthesis tool. See how to setup and [run the tool](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool).

PipelineC is synthesized into hardware so we can't avoid talking hardware for long. 

Hardware modules have input ports. Input ports are function arguments. Function return statements are the single output port. Do multiple outputs as a struct if ya feel. Each function is a single clock domain.

The body of a PipelineC function is synthesized to a hardware pipeline. That is, a sequential series of combinatorial stages of logic separated by registers.

```C
// Simple example of math pipeline
float main(float x1, float x2, float y1, float y2)
{
   float x_sum;
   x_sum = x1 + x2;
   float y_sum;
   y_sum = y1 + y2;
   return x_sum + y_sum;
}
```
The above example instantiates 3 floating point adders. Two in parallel, and a third for the return. You can think of the PipelineC main function as executing over and over again in a loop, each time getting a new set of inputs. The body of PipelineC functions are data flow graphs. 

**Examples:**

* [Digital logic basics](https://github.com/JulianKemmerer/PipelineC/wiki/Digital-Logic-Basics) common to all hardware description.
* [Arty board based examples](https://github.com/JulianKemmerer/PipelineC/wiki/Arty-Board-Examples) are available. 
* Some basic example code with (poorly hand drawn) diagrams [here](https://github.com/JulianKemmerer/PipelineC/wiki/Basic-Examples-With-Poorly-Drawn-Diagrams).
* Amazon AWS F1 example design [here](https://github.com/JulianKemmerer/PipelineC/wiki/AWS-F1-DMA-Example).
* A weird POSIX-like Hello World example is [here](https://github.com/JulianKemmerer/PipelineC/wiki/%22Hello,-World!%22-in-PipelineC.-A-Big-Lie).

PipelineC can generate a hardware pipeline for almost any operating frequency by increasing the depth/latency of the pipeline. All functions (ex. including floating point operations) are broken down into subpipelines thus allowing for fine grained control of synthesis results.

Any function that follows these rules should work - only the most basic C stuff works for now:
(as you go down the list this becomes a 'known issues' section rather than permanent rules)
1. **Only u/intN_t types, float, char, enums, structs, and arrays are supported.** (I mean any N - ex. uint13_t is OK).
2. **No dynamic memory allocation.** *Fundamentally non existent feature - implies a memory model. Unless you want to implement [POSIX](https://github.com/JulianKemmerer/PipelineC/wiki/POSIX-Experiment) malloc together :)
3. **Only for-loops that can be unrolled** (need to manually code up unbounded behavior for now).
4. No case statements, only IFs. . *Will implement in time
5. No augmented assignment, ex. += . *Will implement in time
6. No bool operators since no bool types. Use bitwise operators on uint1_t. *Can implement in time
7. No conditional evaluation, ex. ? : , use IFs for now. *Will implement like IFs
8. No increment or decrement operators. *Will implement in time
9. Only casting to+from float<->integers is supported. *Can implement others if needed?
10. Modulo(%) only for floating point  *Will implement integer similar to integer division in time
11. Only a single return statement (or none) per function. * Unlikely to change soon
12. Only global variables defaults to all bits zero if not specified. Local variables must be initialized or shit hits the fan. *Might fix in time
13. Avoid putting a bunch of stuff on a single line of code. The C parser is a little loose with its accuracy on column numbers when identifying code locations. *Think I have a working fix but dont push your luck
14. Only hex and base-10 integer literals. Decimals literals are assumed to be float. *Can add other literal types in time

Pretty much only function calls, simple binary operations, local variables, loops, IF statements, and global variables are available right now. Additionally, some functionality is auto [generated for you.](https://github.com/JulianKemmerer/PipelineC/wiki/Automatically-Generated-Functionality)

**Woah, global variables, how do they work?**
[Well they're pretty neat.](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables)

