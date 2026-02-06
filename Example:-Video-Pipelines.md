**WORK IN PROGRESS**


***

This page describes implementing a basic video manipulation pipeline in PipelineC. This work is used as part of the [StreamSoC](https://github.com/JulianKemmerer/PipelineC/wiki/Example:-StreamSoC) audio video demo.

<img alt="three module chain" src="https://github.com/user-attachments/assets/47657e8e-5764-4de9-bab5-eca4f945e9e0" />

# Video Stream

This design uses a `stream(video_t)` type to represent the bus for transferring video data.

A `stream` corresponds to the data bits and valid flag portion of a [valid-ready handshake](https://fpgacpu.ca/fpga/handshake.html). The [stream/stream.h](https://github.com/JulianKemmerer/PipelineC/wiki/Streams-and-Handshakes) header provides macros for creating and using stream types.

TODO 
Valid-ready handshaking is used for cycle-by-cycle flow controlled transfer of data, but 

A hardware data stream typically consists of


A hardware video stream typically consists of a bus that can deliver one or more pixels each clock cycle. However, this stream has bounds tha



TODO organize and explain ndarray_stream.h end of line last pixel, end of frame last line
then stream.h link to valid ready docs and stream handshake pipelinec docs
link to and update camera example to output video stream
TODO PipelineC types with valid eod etc
Show skeleton module of stream in and out with readys


## Decoder

TODO decode module organize into video/decoder.h dont need device dir?

# Crop

decoder and simple filter based on position, not pipeline but could be

# Scale

recirculating fifo buffer to repeat pixels and lines of pixels

# Position

decoder and pipeline for mult+add for relative position and frame buffer address
connects to AXI shared resource bus with helper fsm
