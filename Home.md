# PipelineC
![DIAGRAM](https://i.imgur.com/NOvXnE6.png)

```c
// Example foo() using state registers
typedef enum state_t {
  IDLE,
  ...
  DONE
} state_t;
state_t state;
output_t foo(inputs_t i)
{
  if(state==IDLE)
  {
    ...
  }
  else if(state==...)
  {
    ...
  }
  else
  {
    state = IDLE;
  }
}
```

```c
// Example bar() which is a pure function
float bar(float a, float b)
{
  float c = a/b;
  float d = b*a;
  ...
  return z;
}
```
Think of main functions, ex. foo() and bar(), as "executing" over and over again, as if from a callback or loop. Main functions are "executing simultaneously" in parallel.

Functions = pipelines (a single C function describes an N>=0 clock pipeline).

[Global variables](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables) = registers. Use a register and N=0, function using that global now describes combinatorial logic, think processes in HDL. Generally speaking, isolate and minimize your use of global variables for higher performance.

[Volatile global variables](https://github.com/JulianKemmerer/PipelineC/wiki/Volatile-Global-Variables) = registers attached to regular N>0 clock pipeline logic.

[Clock crossings](https://github.com/JulianKemmerer/PipelineC/wiki/Main-Function-Clock-Crossings) are function calls that "continue execution elsewhere and return immediately" in order to pass information between main functions.

Here is the short list of rules for writing PipelineC. It's regular C except...
1. If it can execute in parallel, it will be implemented as parallel hardware. Can explicitly code sequentially as needed. 
2. No dynamic memory. No pointers.
3. Only for-loops that can be unrolled.
4. One return statement per function (or none).
5. All function calls are new instances of the function (and any global variables the function uses - not like regular C right now).
6. Functions that use [global variables](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables)  limit pipeline throughput - avoid using for complex logic.
6. Volatile global variables are just like global variables except A) they do not limit pipeline throughput but add latency and B) Volatile global variables change over time. (see [docs](https://github.com/JulianKemmerer/PipelineC/wiki/Volatile-Global-Variables) for how to maintain volatile state)
7. No real standard libraries. (some headers are faked, ideally gcc compatible for 'simulation')

Read the [intro](https://github.com/JulianKemmerer/PipelineC/wiki/Intro) for more technical details. 

