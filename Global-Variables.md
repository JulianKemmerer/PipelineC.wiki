Global variables maintain state between function calls... like you would expect in C.

Here is PipelineC code that toggles between multiplying or dividing two floating point numbers depending on a global select variable. First set of numbers is multiplied, the next divided, the next multiplied, etc. This global toggling variable is a single hardware register in addition to the pipeline registers for the main function.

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

![diagram3](https://i.imgur.com/19kEiwQ.jpg)


The above example implements two separate floating point modules - one for the divide, one for the multiply.
The two operations are performed in parallel and their results muxed to get the return value.

Aw, wow, no resource sharing? Well ok, advanced user, the floating point operators are implemented as PipelineC functions that you can modify. Combine the code for the divide and multiply into one function, add in the muxing logic, and begin finding places where you can share variables/operators/etc to construct this shared multiplier/divider unit of yours.

