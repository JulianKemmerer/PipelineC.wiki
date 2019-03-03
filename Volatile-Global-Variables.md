In C, a volatile global is one whose state can be changed by something other than the currently running code. In PipelineC it specifically means that the value of all global variables associated with a function change to 0 for some >=0 number of iterations. During this time writes to the global variable are invalid and cause malfunctions + incorrect behavior. After some >= 0 number of iterations the real value of the variable is available for reading. Writes to the global variable in that iteration can be read back as needed. The value for that write will show up after some >=0 number of iterations.

That sounds complicated. But in practice it just means keeping some 'valid' indicator around.

```
volatile global uint128_t sum;
volatile global uint1_t valid;

uint128_t main(uint128_t increment


```

Volatile global variables are just like [https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables](global variables) except that they A) do not limit the pipeline throughput but B) 