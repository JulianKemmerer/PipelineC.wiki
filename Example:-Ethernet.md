This is a break down of an Arty board based example that receives Ethernet frames, does some work on the payload, and sends a response frame back.

This example is from a series of examples designed for the [Arty Board](https://github.com/JulianKemmerer/PipelineC/wiki/Arty-Board-Examples).

![somecode](https://i.imgur.com/CV0JMtV.png)

# Source

```c
TODO C source
```

# PipelineC Tool Output
## Pipeline Map
The compiler produces a text representation of what operations occur at which point during the pipeline (i.e. how long each operation takes and when). Inputs flow from top to bottom. Functions listed on the same lines are occurring in parallel.

```
TODO PIPELINE MAP
```

# Throughput Sweep

```
TODO TOOL RESULTS
```


# Vivado Results

Resource usage:

TODO IMAGE

# C Driver/Test Code

TODO

# Ethernet Loopback Example

![ethloop](https://i.imgur.com/82n8wnP.png)