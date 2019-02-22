# PipelineC

Here is the short list of rules for writing PipelineC. It's regular C except...
1. No dynamic memory. No pointers.
2. Only simple for-loops that can be unrolled.
3. One return statement per function.
4. Global variables limit pipeline throughput - avoid using for complex logic.
5. Volatile global variables do not limit pipeline throughput but add latency. (see docs for use of volatiles)
6. No standard libraries.
