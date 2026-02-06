**WORK IN PROGRESS**


***

This page describes implementing a basic video manipulation pipeline in PipelineC. This work is used as part of the StreamSoC audio video demo TODO link.

TODO add readme point here from stream_soc/video/README.md

TODO image of 3 block chain of modules

# Video Stream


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
