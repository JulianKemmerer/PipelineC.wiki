# PipelineC

**Intro**

PipelineC is synthesized into hardware so we can't avoid talking hardware for long. 

Hardware modules have input ports. Input ports are function arguments. Function return statements are the single output port. Do multiple outputs as a struct if ya feel.

The body of a PipelineC function is synthesized to a hardware pipeline. That is, a sequential series of combinatorial stages of logic separated by registers.

Here is the PipelineC code that describes a pipelined floating point adder:

```
float main(float x, float y)
{
   return x + y;
}
```  
<img align="right" width="300" height="300" src="https://i.imgur.com/p0hx8vd.jpg">  
<br/>
<br/><br/><br/><br/><br/>




Here is the PipelineC code that describes a pipelined binary tree summation of 8 values by instantiating 7 floating point adders:


```
float main(float x0, float x1, float x2, float x3,
           float x4, float x5, float x6, float x7)
{
   // First layer of 4 sums in parallel
   float sum0;
   float sum1;
   float sum2;
   float sum3;
   sum0 = x0 + x1;
   sum1 = x2 + x3;
   sum2 = x4 + x5;
   sum3 = x6 + x7;
   
   // Next layer of two sums in parallel
   float sum4;
   float sum5;
   sum4 = sum0 + sum1;
   sum5 = sum2 + sum3;
   
   // Final layer of a single sum
   float sum6;
   sum6 = sum4 + sum5;
   
   return sum6;
}
```  
<img align="right" width="300" height="300" src="https://i.imgur.com/HC3MRa7.jpg">  

<br/>





You can think of the above functions as executing over and over again in a loop, each time getting new inputs. The body of the function is essentially a data flow graph.

A hardware pipeline for almost any operating frequency can be synthesized by increasing the depth/latency of the pipeline. All functions (ex. including floating operations) are broken down into subpipelines thus allowing for fine grained control of synthesis results.

Any function that follows these rules should work - only the most basic C stuff works for now:
(as you go down the list this becomes a 'known issues' section rather than permanent rules)
1. Only u/intN_t types, float, enums, structs, and arrays are supported. (I mean any N - ex. uint13_t is OK).
2. No dynamic memory allocation. *Fundamentally non existent feature - implies a memory model.
3. Only simple for-loops that can be unrolled (no while loops or other unbounded behavior).
4. No case statements, only IFs. . *Will implement in time
5. No sizeof(). *Will implement as compile time constant replacement.
6. No mod,% function. *Will implement similar to division in time
7. No augmented assignment, ex. += . *Will implement in time
8. No bool operators since no bool types. Use bitwise operators on uint1_t. *Can implement in time
9. No conditional evaluation, ex. ? : , use IFs for now. *Can implement like IFs
10. No increment or decrement operators. *Will implement in time
11. No casting operation. *Can implement - if needed?
12. Only a single return statement per function. *Will fix in time - maybe?
13. No variable declaration and initialization on same line. (ex. int x = 0;) *Will fix in time
13. Don't put a bunch of stuff in a single line of code since. The C parser is a little loose with its accuracy on column numbers in tagging code locations. *Will try to fix in time
14. Haven't implemented hex integer literals yet (ex. 0xABCD) - decimal only. *Will fix in time
15. Only global variables are initialized to zero. Local variables must be initialized or shit hits the fan. *Will fix in time

Pretty much only function calls, simple binary operations, local variables, loops, IF statements, and global variables are available right now.

**Woah, global variables, how do they work?**

Well, they just barely started working and are kinda where I hope some magic happens.
They maintain state between function calls... like you would expect in C. I am looking for feedback on how this interpretation of global variables resonates with software developers.

Here is PipelineC code that toggles between multiplying or dividing two floating point numbers depending on a global select variable. This global variable is a single hardware register in addition to the pipeline registers for the main function.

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
1. Any function using a global variable cannot be pipelined. That is, these functions fundamentally limit the operating frequency of your design and should be made as simple as possible.
2. Functions that use global variables or call other functions that use global variables can only be called once per iteration of the main function. *Currently a second invocation of the function would act like a separate instance (ex. duplicates the 'select' global/register - not like regular C - want to fix).
3. Functions that use global variables or call other functions that use global variables cannot be called conditionally, ex. can't be inside IF. *Really want to fix this... but is really difficult

**Wait, wait, wait, what hardware does this actually implement?**
The above example implements two separate floating point modules - one for the divide, one for the multiply.
The two operations are performed in parallel and their results muxed to get the return value.

Aw, wow, no resource sharing? Well ok, advanced user, the floating point operators are implemented as PipelineC functions that you can modify. Combine the code for the divide and multiply into one function, add in the muxing logic, and begin finding places where you can share variables/operators/etc to construct this shared multiplier/divider unit of yours.

**This is cool and all but what am I supposed to do with this limited version of C?**

Check out this example with UDP packets for something more fun.
https://github.com/JulianKemmerer/PipelineC/wiki/Simple-UDP-Example