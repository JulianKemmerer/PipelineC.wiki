**WORK IN PROGRESS**

TODO SoC interface global wires?
how to adjust settings?
use UART WASD IJKL? 

***

This page describes implementing a basic video manipulation pipeline in PipelineC. This work is used as part of the [StreamSoC](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-StreamSoC) audio video demo.

<img alt="three module chain" src="https://github.com/user-attachments/assets/47657e8e-5764-4de9-bab5-eca4f945e9e0" />

A pixel stream from something like an [OV2640 camera](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-Camera) digital video port [DVP](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/stream_soc/dvp/hardware) is cropped to a selected area of the image, scaled up by an integer factor, and finally positioned somewhere in the output frame buffer.

# Video Stream

This design uses [valid-ready handshaking](https://fpgacpu.ca/fpga/handshake.html) to transfer individual clock cycles of data. A PipelineC `stream` is used to represent the data bits and valid flag portion of the handshake. A `stream(type_t)` is a struct with `uint1_t .valid` flag and `type_t .data` data field. The [stream/stream.h](https://github.com/JulianKemmerer/PipelineC/wiki/Streams-and-Handshakes) header provides macros for creating and using these stream types.

A hardware video stream typically consists of a bus that can deliver one or more pixels each clock cycle along with frame boundary flags marking the last pixel in a line (EOL) and last line in a frame (EOF). The [ndarray.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/ndarray.h) header is used to define a `video_t` type used in this design. `ndarray(NDIMS, type_t)` is a struct type with `type_t .data` field and `uint1_t .eod[NDIMS]` flags for the end of each dimension.

```c
// Types for streaming a two dimensional frame one pixel at a time
#include "ndarray.h"
DECL_NDARRAY_TYPE(2,pixel_t)
DECL_STREAM_TYPE(ndarray(2,pixel_t))
#define video_t ndarray(2,pixel_t)
```

In this `stream(video_t)` design with a two dimensional image: eod[0] is the end of line `EOL` 'last pixel in line' flag, and eod[1] is the end of frame `EOF` 'last line of pixels' flag (a third dimension eod[2] could be end of a group of frames over time, etc).

The blocks described below typically have inputs and outputs like:

```c
// Input video handshake
stream(video_t) video_in; // input into module
uint1_t ready_for_video_in; // output from module

// Output video handshake
stream(video_t) video_out; // output from module
uint1_t ready_for_video_out; // input into module
```

A just-wires pass through of data from input to output looks like:

```c
video_out = video_in; // .data and .valid forward dataflow
ready_for_video_in = ready_for_video_out; // feedback flow control ready 
```

For more info on reading PipelineC code, check out some [digital logic basics](https://github.com/JulianKemmerer/PipelineC/wiki/Digital-Logic-Basics).

## Test Pattern

Below is some test code for a pattern generator module. This design uses a `pixel_t` that has 8b RGB channels. The output is a square made of three vertical rectangle stripes: red, green, and blue.

```c
#define TPW 60
#define TPH 60
stream(video_t) test_pattern(
  uint1_t ready_for_video_out
){
  // Counters for x,y position
  static uint16_t x;
  static uint16_t y;
  // test square rgb pattern
  stream(video_t) video_out;
  uint16_t color_width = TPW / 3;
  if(x < (1*color_width)){
    video_out.data.data.r = 255;
  }else if(x < (2*color_width)){
    video_out.data.data.g = 255;
  }else{
    video_out.data.data.b = 255;
  }
  video_out.valid = 1;
  video_out.data.eod[0] = x==(TPW-1); // last pixel / EOL
  video_out.data.eod[1] = y==(TPH-1); // last line / EOF
  if(video_out.valid & ready_for_video_out){
    x += 1;
    if(video_out.data.eod[0]){
      y += 1;
      x = 0;
      if(video_out.data.eod[1]){
        y = 0;
      }
    }
  }
  return video_out;
}
```

## Frame Decoder

Using the `stream(video_t)` type with end of line (EOL) and end of frame (EOF) flags available with each pixel it is possible to decode the current frame position from a video stream. As EOL/EOF is asserted it is known that the next pixel begins the next line or next frame.

```c
typedef struct frame_decoder_t{
  // Output video stream with position x,y
  stream(video_t) video_out;
  uint16_t dim[2]; // 2d x,y pos
  // Output ready signal for input stream
  uint1_t ready_for_video_in;
}frame_decoder_t;
frame_decoder_t frame_decoder(
  // Input video stream to be decoded
  stream(video_t) video_in,
  uint1_t ready_for_outputs
)
```

The [frame_decoder](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/video/video_stream.h) takes an input video stream and outputs a copy of that stream with x,y position values for the current pixel. The output stream is only active once the frame boundaries signals (EOL/EOF) have been seen and internal counters aligned.

# Crop

The [cropping module](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/video/crop/hardware/device.c) takes a video stream as input and outputs only a selected area of the image in a smaller frame size output stream. 

```
                               parameters --|
                                            |
                                           \|/
input video stream -> frame_decoder -> pixel filter -> output video stream

```

First the input pixel x,y position is decoded from the video stream. Once the position of the pixel is known, there is a simple set of comparisons made against the cropping parameters to filter out all pixels that are not inside the cropped area. The math of doing the compare is not pipelined, but could be. See later frame buffer position section for a pipeline example.

```c
typedef struct crop2d_params_t{
  uint16_t top_left_x;
  uint16_t top_left_y;
  uint16_t bot_right_x;
  uint16_t bot_right_y;
}crop2d_params_t;
```

TODO new EOL/EOF flags

# Scale

The [scaling module](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/video/scale/hardware/device.c) of this design does simple integer ratio upscaling via pixel duplication. For example, if the input is four pixels in a 2x2 grid, scaling the output by 2 creates a 4x4 output frame where each pixel has been duplicated 2x2=4 times.

```
2x2   2x    4x4
     scale

A  B      A A B B
      ->  A A B B 
C  D      C C D D  
          C C D D
```

Outputting the sequence of repeated pixels is accomplished by recirculating data through a FIFO that is large enough to hold and entire input line.

```
video in --> line_fifo --> video out
          |             |
          |    state    |
          |-< machine <-|
```

TODO fsm states

recirculating fifo buffer to repeat pixels and lines of pixels

could make last re-cycle when dropping also enqueue next line
can add extra fifo to fill and swap to ping pong style
TODO new EOL/EOF flags


# Position

The [frame buffer positioning module](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/stream_soc/video/fb_pos/hardware/device.c) TODO

TODO 
decoder and pipeline for mult+add for relative position and frame buffer address
connects to AXI shared resource bus with helper fsm

make ascii diagram
