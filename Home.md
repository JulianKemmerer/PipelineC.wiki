# PipelineC

Here is the short list of rules for writing PipelineC. It's regular C except...
1. No dynamic memory. No pointers.
2. Only simple for-loops that can be unrolled.
3. One return statement per function.
4. Global variables can only be used in one function. Functions with global variables can only be called once. These functions limit pipeline throughput - avoid using for complex logic.
5. Volatile global variables do not limit pipeline throughput but add latency. Volatile global variables change over time. (see docs for how to maintain volatile state)
6. No standard libraries.

Read the [intro](https://github.com/JulianKemmerer/PipelineC/wiki/Intro) for more details. 

