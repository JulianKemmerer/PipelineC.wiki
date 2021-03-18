This page describes the process of taking DK'S#TODO 
Littleriscy RISCV emulator written in C++ and converting that into a fully synthesizeable PipelineC RISCV design.

# Original C++ Emulator and RISCV Core
I can't thank DK#TODO enough for sharing the original Littleriscy C++ project. #TODO LINK/pic

# Conversion to PipelineC
The emulator C++ was ever so nicely organized into `class`es mimicing hardware modules. So the first step was flattening out all those classes into a single C file of functions, structs, enums without namespaces. `switch` statements needed to be switched to if-else's since  `break;` fall through is complicated and not implemented yet. `cout` stuff needed to be converted to printf's. 

And finally the data and memory size were shunk down from 32768 to more manageable 128 elements.

insts load from C array


The next phase was converting the logical execution (as opposed to just syntax) of the original C++.

main func while loop into clock cycles

pure functions for all the logic

