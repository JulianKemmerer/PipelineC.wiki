**PipelineC**

PipelineC is synthesized into hardware so we can't avoid talking hardware for long. 

Hardware modules have input ports. Input ports are modeled as function arguments. Function return statements are the single output port.

The body of a PipelineC function is synthesized to a hardware pipeline. That is, a sequential series of combinatorial stages of logic separated by registers.

Here is the PipelineC code that multiplies two floating point numbers.

```
float main(float x, float y)
{
   return x * y;
}
```
