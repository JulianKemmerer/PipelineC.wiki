Alot of functionality is [automatically generated](https://github.com/JulianKemmerer/PipelineC/wiki/Automatically-Generated-Functionality) based on C design patterns/macros/special headers.

But - essentially being a custom C compiler - there are some pragmas involved:

* `MAIN_MHZ` : The frequency of main function in megahertz. Ex.
  * `#pragma MAIN_MHZ 100.0`

