**WORK IN PROGRESS**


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

decoder and simple filter based on position, not pipeline but could be
make ascii diagram

# Scale

recirculating fifo buffer to repeat pixels and lines of pixels

could make last re-cycle when dropping also enqueue next line
can add extra fifo to fill and swap to ping pong style

make ascii diagram

# Position

decoder and pipeline for mult+add for relative position and frame buffer address
connects to AXI shared resource bus with helper fsm

make ascii diagram
