
This example discusses the pipelining of a rather large cryptographic hash function. 

Original C code:
https://github.com/JulianKemmerer/PipelineC/blob/master/examples/NXSTest.c

Modified for synthesis code:
https://github.com/JulianKemmerer/PipelineC/blob/master/examples/NXSTest_syn.c

# Changes for synthesis

Pointers to fixed size arrays were replaced with `fixed size arrays passed by value`. This include the creation of `structs to return` when this was necessary.  `Run-time constant values` as variables were replaced with `const function calls, macros, and inlining of some functions` (need better constant propagation across function boundaries to use as originally written - anyone want to help with graph optimizations?). memcpy and memset replaced with some `arrays.h` macros for copying array contents. Finally some function inner loops were made into isolated single iteration functions: for synthesis time/quality of results.
