Alot of functionality is [automatically generated](https://github.com/JulianKemmerer/PipelineC/wiki/Automatically-Generated-Functionality) based on C design patterns/macros/special headers.

But - essentially being a custom C compiler - there are some pragmas involved:

* `MAIN_MHZ` : Function is a top level main instance with operating frequency in megahertz. Ex.
  * `#pragma MAIN_MHZ my_main 100.0`
* `MAIN` : Function is a top level main instance. Ex.
  * `#pragma MAIN_MHZ my_main`

