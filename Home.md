# PipelineC

Think of main functions as executing over and over again, as if from a callback or loop.

Functions = pipelines (a single C function describes an N>=0 clock pipeline).

Global variables = registers. Use a register and N=0, function using that global now describes combinatorial logic, think processes in HDL.

Volatile global variables = registers attached to regular N>0 clock pipeline logic

Clock crossings are function calls that "continue execution elsewhere and return immediately".

Here is the short list of rules for writing PipelineC. It's regular C except...
1. If it can execute in parallel, it will be implemented as parallel hardware. Can explicitly code sequentially as needed. 
2. No dynamic memory. No pointers.
3. Only for-loops that can be unrolled.
4. One return statement per function (or none).
5. All function calls are new instances of the function (and any global variables the function uses - not like regular C).
6. Functions that use global variables functions limit pipeline throughput - avoid using for complex logic.
6. Volatile global variables are just like global variables except A) they do not limit pipeline throughput but add latency and B) Volatile global variables change over time. (see [docs](https://github.com/JulianKemmerer/PipelineC/wiki/Volatile-Global-Variables) for how to maintain volatile state)
7. No real standard libraries. (some headers are faked, ideally gcc compatible for 'simulation')

Read the [intro](https://github.com/JulianKemmerer/PipelineC/wiki/Intro) for more technical details. 

