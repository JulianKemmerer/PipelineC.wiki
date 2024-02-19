_**WORK IN PROGRESS**_


***

![diagramofdesign](https://imgur.com/gnZvzMr.png)

Files for this demo can be found in [examples/sdr](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/sdr).

# Design
RF samples flow from the radio front end through the data path and are finally output as audio samples.

1. Radio tuned center on FM station
2. FIR and decimate down to ~300KSPS needed for FM channel, ~150KHz frequency range.
3. Demodulate FM signal, still ~300KSPS, raw FM signal (has mono+stereo+etc)
4. FIR and decimate down to 15KHz band for mono audio, output 48KSPS audio.
5. FM deemphasis, flatten high freq noise

# Future Radio Platform
The specific rates and filtering required for the target SDR platform are as follows:
1. IQ from radio: 125MSPS
2. 125MSPS decimation by D=500 to 250KSPS
   * 3 decimation stages=[5,10,10]
3. FM Demodulation using differentiator 
4. Mono audio decimation
   * 250KSPS interpolate by N=24 = 6MSPS
   * then decimate by M=125 = 48KSPS
     * stages=[5,5,5 # reuse 5x decim]

## FIR Design
* FIR filters were designed with a transition width ~= 1/3 of band
* Stopband + transition width all fall WITHIN the Nyquist freq
* http://t-filter.engineerjs.com/
  * Helper script to calculate values for `t-filter`
```py
def print_fir_config(fs, decim_factors):
  for d in decim_factors: 
    bw_in = fs/2
    fs_out = fs/d
    bw_out = fs_out/2
    tw = bw_out/3
    pass_width = bw_out-tw
    stop = bw_out
    print(fs,"Hz decim by",d)
    print("pass",0,"Hz->",pass_width,"Hz","tw",tw)
    print("stop",stop,"Hz->",bw_in,"Hz")
    fs = fs_out

print_fir_config(125e6, [5,10,10])
print_fir_config(6e6, [5,5,5])
print_fir_config(6e6, [24])
```

# Code

TODO break down of code files structure etc

The build blocks of the design can be found in [fm_radio.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/fm_radio.h).



# Simulation
Individual components have been simulated decimation, interpolation, and demodulation.

The files in the testbench [tb/](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/tb/) directory.

* `compare_samples.py` produces input samples and compares output.
* `rm sim_output.log; python3 compare_samples.py && ../../../src/pipelinec tb.c --sim --comb --cocotb --ghdl --run 123 &> sim_output.log && python3 compare_samples.py`


# Hardware Test

TODO commit python script using soapy api
Hear audio? :)


# TODO:
How to deal with flow control needed for more complicated interpolation? Currently datapath is free flowing with valid flag - but not ready flag to push back flow control.


# Design

# Platform

# Tests