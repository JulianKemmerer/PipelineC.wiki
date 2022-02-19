This page is a work in progress.


***

The basic C concept of 'an array of elements' does not map directly to FPGA resources. Arrays in C can range from a few bytes to gigabytes in size. What size arrays should be implemented in registers v.s. what size in block RAM v.s. should there be more advanced memory interfaces too?

Its possible to imagine some dividing line, ~any array >X bytes in size is implemented an RAM, etc. But then on FPGA this is particularly complicated since block ram resources also require input/output registers, bringing timing behavior outside of the basic combinatorial 'C array of elements' as expected.

Additionally, array reads and writes are seen as pure functions, and can be autopipelined by the tool. If arrays were being inferred as an efficient block/RAM structure by default, then upon conversion to LUTs for autopipelining, resource usage and timing characteristic of the design would change drastically (where once there was a RAM, now there are a bunch of LUTs?).

For those reasons `PipelineC does not decide if/when arrays should be implemented as RAMs`. Instead `all arrays/array access is implemented in LUTs`. The user is required to `explicitly call out when RAM structures` are to be inferred by synthesis tools.


# Arrays 
Arrays read and write use muxes

Multi dim arrays are pow2 extended muxing

# RAM

Use built in ram prim instead