I wanted to do this amateur 'copy and paste some DCT algorithm' example to show what PipelineC does at it's core. When used at the most basic level. You can often make the trade off of latency v.s. resource usage. As written, the below code is relatively well parallelized and uses quite a bit of resources.

```
// 8x8 DCT
// https://www.geeksforgeeks.org/discrete-cosine-transform-algorithm-program/
#define DCT_PI 3.14159265359
#define DCT_M 8
#define DCT_N 8
#define dct_iter_t uint3_t // 0-7
#define dct_pixel_t uint8_t // 0-255
typedef struct dct_t
{
	float matrix[DCT_M][DCT_N];
} dct_t;
  
// Function to find discrete cosine transform and return it 
dct_t dctTransform(dct_pixel_t matrix[DCT_M][DCT_N]) 
{ 
    dct_iter_t i;
    dct_iter_t j;
    dct_iter_t k;
    dct_iter_t l;
  
    // dct will store the discrete cosine transform 
    dct_t dct;
  
    float ci;
    float cj;
    float dct1;
    float sum; 
  
    for (i = 0; i < DCT_M; i=i+1) { 
        for (j = 0; j < DCT_N; j=j+1) { 
  
            // ci and cj depends on frequency as well as 
            // number of row and columns of specified matrix 
            if (i == 0) 
                ci = 1.0 / sqrt(DCT_M); 
            else
                ci = sqrt(2) / sqrt(DCT_M);
            if (j == 0) 
                cj = 1.0 / sqrt(DCT_N);
            else
                cj = sqrt(2) / sqrt(DCT_N); 
  
            // sum will temporarily store the sum of  
            // cosine signals 
            sum = 0.0; 
            for (k = 0; k < DCT_M; k=k+1) { 
                for (l = 0; l < DCT_N; l=l+1) { 
                    dct1 = (float)matrix[k][l] *  // Float * constant       
                             ( cos((float)((2 * k + 1) * i) * DCT_PI / (float)(2 * DCT_M)) *  
                               cos((float)((2 * l + 1) * j) * DCT_PI / (float)(2 * DCT_N))
                             );
                    sum = sum + dct1;
                }
            } 
            dct.matrix[i][j] = (ci * cj) * sum;
        } 
    }
    
    return dct; 
}
```

What does this synthesize to?

Alot of the above code becomes constant when the loops are unrolled. So all that really remains, in time order, is:

* 4096 multipliers in parallel: Inner most 'l' loop O(n^4), 8^4=4096 multipliers. In each iteration 'dct1' does not depend on any previous iteration so they all occur in parallel

* 64x64=4096 adder array: Accumulating into 'sum' inside the 'l' loop creates a sequential chain of 8 adders. The 'k' loop around that then duplicates the chain sequentially 8 more times for a total of 8*8=64 adders in series. The 'i' and 'j' loops duplicate that 64-chain in parallel 8*8=64 times. This is because 'sum' is reset to 0.0 in the 'j' loop, breaking the sequential accumulation into sum for 'i' and 'j' loops. This creates a 64x64 adder array.

* 64 multipliers in parallel: The multiply at the end of the 'j' loop can occur in parallel in each iteration. 'dct.matrix[i][j]' does not depend on any previous iterations of the 'i' or 'j' loop.

All of that is fully pipelined, matrix in, matrix out, each clock cycle with some N>=0 clock latency.

I would love to give you some results (Mhz, latency in clocks, resource usage) but my desktop PC would not synthesize this behemoth. I gave up after ~16 hours.

Results will be more useful for what I am currently working on: the opposite end of the spectrum in terms of latency and resource usage. Use fewer resources by unrolling the execution of over time.

