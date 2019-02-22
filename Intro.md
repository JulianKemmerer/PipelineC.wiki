PipelineC is synthesized into hardware so we can't avoid talking hardware for long. 

Hardware modules have input ports. Input ports are function arguments. Function return statements are the single output port. Do multiple outputs as a struct if ya feel.

The body of a PipelineC function is synthesized to a hardware pipeline. That is, a sequential series of combinatorial stages of logic separated by registers.

```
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

See some basic example code with diagrams [here](https://github.com/JulianKemmerer/PipelineC/wiki/Basic-Examples-With-Poorly-Drawn-Diagrams). A UDP packet loopback example is [here](https://github.com/JulianKemmerer/PipelineC/wiki/Simple-UDP-Example).

You can think of the PipelineC main function as executing over and over again in a loop, each time getting a new set of inputs. The body of PipelineC functions are data flow graphs.

A hardware pipeline for almost any operating frequency can be synthesized by increasing the depth/latency of the pipeline. All functions (ex. including floating point operations) are broken down into subpipelines thus allowing for fine grained control of synthesis results.

Any function that follows these rules should work - only the most basic C stuff works for now:
(as you go down the list this becomes a 'known issues' section rather than permanent rules)
1. **Only u/intN_t types, float, enums, structs, and arrays are supported.** (I mean any N - ex. uint13_t is OK).
2. **No dynamic memory allocation.** *Fundamentally non existent feature - implies a memory model.
3. **Only simple for-loops that can be unrolled** (need to manually code up unbounded behavior for now).
4. No case statements, only IFs. . *Will implement in time
5. No sizeof(). *Will implement as compile time constant replacement.
6. No mod,% function. *Will implement similar to division in time
7. No augmented assignment, ex. += . *Will implement in time
8. No bool operators since no bool types. Use bitwise operators on uint1_t. *Can implement in time
9. No conditional evaluation, ex. ? : , use IFs for now. *Can implement like IFs
10. No increment or decrement operators. *Will implement in time
11. No casting operation. *Can implement - if needed?
12. Only a single return statement per function. *Will fix in time - maybe?
13. No local variable declaration and initialization on same line. (ex. int x = 0;) *Will fix in time
14. Only global variables are able be initialized when declared. Defaults to zero if not specified. Local variables must be initialized or shit hits the fan. *Will fix in time
15. Avoid putting a bunch of stuff on a single line of code. The C parser is a little loose with its accuracy on column numbers when identifying code locations. *Will try to fix in time
16. Haven't implemented hex integer literals yet (ex. 0xABCD) - decimal only. *Will fix in time


Pretty much only function calls, simple binary operations, local variables, loops, IF statements, and global variables are available right now.

**Woah, global variables, how do they work?**

**Wait, wait, wait, what hardware does this actually implement?**

![diagram3](https://i.imgur.com/19kEiwQ.jpg)


The above example implements two separate floating point modules - one for the divide, one for the multiply.
The two operations are performed in parallel and their results muxed to get the return value.

Aw, wow, no resource sharing? Well ok, advanced user, the floating point operators are implemented as PipelineC functions that you can modify. Combine the code for the divide and multiply into one function, add in the muxing logic, and begin finding places where you can share variables/operators/etc to construct this shared multiplier/divider unit of yours.

**This is cool and all but what am I supposed to do with this limited version of C?**

Check out [this example with UDP packets](https://github.com/JulianKemmerer/PipelineC/wiki/Simple-UDP-Example) for something more fun.
