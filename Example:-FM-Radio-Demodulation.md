First off, this was a learning experience for me. I took a DSP course in university, but just knowing some calculus doesn't help you implement real world DSP systems: it takes practical experience beyond theory. :fist_raised:

I wouldn't have gotten nearly as far as quickly as I did without the huge help from [Discord](https://discord.gg/9sWgH8gARY) users `Dutra_CGI`[(blog)](https://popolog.me/) and `Darkknight512`[(blog)](https://voltagedivide.com/). Also, I want to extend a big thanks to [Deepwave Digital](https://deepwavedigital.com/) for 1) their help and allowing me use of [AIR-T 8201 SDR hardware](https://deepwavedigital.com/hardware-products/air-t-edge-series/) with the [AirStack Sandbox FPGA Development Kit](https://deepwavedigital.com/software-products/airstack-sandbox/), and also for 2) being a wonderful place to work :nerd_face:.

***

![diagramofdesign](https://imgur.com/gnZvzMr.png)

Files for this demo can be found in [examples/sdr](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/sdr).

# Theory
RF samples flow from the radio front end through the data path and are finally output as audio samples.

1. Radio tuned center on FM station
2. FIR and decimate down to ~300KSPS needed for FM channel, ~150KHz frequency range.
3. Demodulate FM signal, still ~300KSPS, raw FM signal (has mono+stereo+etc)
4. FIR and decimate down to 15KHz band for mono audio, output 48KSPS audio.
5. FM radio deemphasis, flatten high freq

# Radio Platform

SDR: [AIR-T 8201](https://deepwavedigital.com/hardware-products/air-t-edge-series/) hardware and [AirStack Sandbox FPGA Development Kit](https://deepwavedigital.com/software-products/airstack-sandbox/)

The specific rates and filtering required for the Deepwave AIR-T SDR platform are as follows:
1. IQ from radio: 125MSPS
2. 125MSPS decimation by D=500 to 250KSPS
   * 3 decimation stages=[5,10,10]
3. FM Demodulation using differentiator 
4. Mono audio decimation
   * 250KSPS interpolate by N=24 = 6MSPS
   * then decimate by M=125 = 48KSPS
     * stages=[5,5,5] # reuses 5x decim
     * last decimation stage has low pass filter for 15KHz audio range
5. Deemphasis is done like a small one 1 tap FIR filter. `alpha` coefficient is region specific.
6. SDR platform requires output of 32 bits each cycle
   * two 16b samples buffer is not shown in diagrams
   * the second SDR channel is used as a debug stream of pre-demodulation 250KSPS data.

## FIR Configuration
* Anti-alias FIR filters were designed with a transition width ~= 1/3 of band
  * Except for final decimation stage with 15KHz LPF
* Transition width all falls WITHIN the Nyquist freq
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

Building blocks of the design can be found in [fm_radio.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/fm_radio.h). The top level using those components comes together in `fm_radio_datapath()` in [fm_radio.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/fm_radio.c).

The data path consists of decimation and interpolation FIR filters, FM demodulation, and FM radio deemphasis.

## Radio Data Path

The entire code for the FM radio data path is shown below:
```c
i16_stream_t fm_radio_datapath(ci16_stream_t in_sample){
  // First FIR+decimate to reduce frontend radio sample rate down to ~300KSPS
  //  Stage 0
  //    I
  decim_5x_in_t I_decim_5x_in = {.data=in_sample.data.real, .valid=in_sample.valid};
  decim_5x_out_t I_decim_5x_out = decim_5x(I_decim_5x_in);
  //    Q
  decim_5x_in_t Q_decim_5x_in = {.data=in_sample.data.imag, .valid=in_sample.valid};
  decim_5x_out_t Q_decim_5x_out = decim_5x(Q_decim_5x_in);
  //  Stage 1
  //    I
  decim_10x_in_t I_decim_10x_in = {.data=I_decim_5x_out.data, .valid=I_decim_5x_out.valid};
  decim_10x_out_t I_decim_10x_out = decim_10x(I_decim_10x_in);
  //    Q
  decim_10x_in_t Q_decim_10x_in = {.data=Q_decim_5x_out.data, .valid=Q_decim_5x_out.valid};
  decim_10x_out_t Q_decim_10x_out = decim_10x(Q_decim_10x_in);
  //  Stage 2 (same decim func as stage 1)
  //    I
  decim_10x_in_t I_decim_10x_in = {.data=I_decim_10x_out.data, .valid=I_decim_10x_out.valid};
  decim_10x_out_t I_radio_decim = decim_10x(I_decim_10x_in);
  //    Q
  decim_10x_in_t Q_decim_10x_in = {.data=Q_decim_10x_out.data, .valid=Q_decim_10x_out.valid};
  decim_10x_out_t Q_radio_decim = decim_10x(Q_decim_10x_in);

  // Connect debug output to be after decim, before demod
  debug_data = uint16_uint16(Q_radio_decim.data, I_radio_decim.data);
  debug_data_valid = I_radio_decim.valid & Q_radio_decim.valid;

  // FM demodulation
  ci16_stream_t fm_demod_in = {
    .data = {.real=I_radio_decim.data, .imag=Q_radio_decim.data},
    .valid = I_radio_decim.valid & Q_radio_decim.valid
  };
  i16_stream_t demod_raw = fm_demodulate(fm_demod_in);

  // Down sample to audio sample rate with fixed ratio
  // (N times interpolation/M times decimation) resampler
  //  Interpolation:
  interp_24x_in_t audio_interp_in = {.data=demod_raw.data, .valid=demod_raw.valid};
  interp_24x_out_t audio_interp_out = interp_24x(audio_interp_in);
  //  Decimation:
  decim_5x_in_t audio_decim_in = {.data=audio_interp_out.data, .valid=audio_interp_out.valid};
  decim_5x_out_t audio_decim_out = decim_5x(audio_decim_in);
  //
  decim_5x_in_t audio_decim_in = {.data=audio_decim_out.data, .valid=audio_decim_out.valid};
  decim_5x_out_t audio_decim_out = decim_5x(audio_decim_in);
  //    Last decimation stage is configured with extra audio low pass 15Khz
  decim_5x_audio_in_t final_audio_decim_in = {.data=audio_decim_out.data, .valid=audio_decim_out.valid};
  decim_5x_audio_out_t final_audio_decim_out = decim_5x_audio(final_audio_decim_in);

  // FM deemphasis of audio samples
  i16_stream_t deemph_in = {.data=final_audio_decim_out.data, .valid=final_audio_decim_out.valid};
  i16_stream_t deemph_out = deemphasis_wfm_pipeline(deemph_in);
  return deemph_out;
}
```

## SDR Interface

In addition to the core `fm_radio_datapath()`, [fm_radio.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/fm_radio.c) also includes a small wrapper `sdr_wrapper()` function to expose specifically structured and named ports for the top level generated HDL.

Building the design can be done like so:
```
./src/pipelinec examples/sdr/fm_radio.c --top fm_radio --out_dir ../pipelinec_output
```

The PipelineC tool outputs a `read_vhdl.tcl` script that can be sourced into the AirStack Sandbox Vivado project. The top level interface of the design when instantiated with the Deepwave Digital AXIS infrastructure looks like so:
```sv
// Always ready for input samples from radio
assign dwd_rx0_m_axis_tready = ~dwd_rx_axis_rst[0];
assign dwd_rx1_m_axis_tready = ~dwd_rx_axis_rst[1];
fm_radio fm_radio_inst(
    .clk_125p0(dwd_axis_clk),
    // Input IQ
    .i_data_val_input(dwd_rx0_m_axis_tdata[15:0]),
    .q_data_val_input(dwd_rx0_m_axis_tdata[31:16]),
    .iq_valid_val_input(dwd_rx0_m_axis_tvalid),
    // Output audio samples
    .audio_samples_data_return_output(dwd_rx0_s_axis_tdata),
    .audio_samples_valid_return_output(dwd_rx0_s_axis_tvalid),
    // Output debug data
    .debug_data_return_output(dwd_rx1_s_axis_tdata),
    .debug_data_valid_return_output(dwd_rx1_s_axis_tvalid)
);
// Always outputting two audio samples
assign dwd_rx0_s_axis_tkeep = '1;
assign dwd_rx0_s_axis_tlast = 0;
// Debug output full word too
assign dwd_rx1_s_axis_tkeep = '1;
assign dwd_rx1_s_axis_tlast = 0;
```

## FIR

[fm_radio.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/fm_radio.h) uses [dsp/fir_decim.h](https://github.com/JulianKemmerer/PipelineC/blob/master/pipelinec/include/dsp/fir_decim.h), [dsp/fir_interp.h](https://github.com/JulianKemmerer/PipelineC/blob/master/pipelinec/include/dsp/fir_interp.h), and the base [dsp/fir.h](#include "dsp/fir.h") header to declare various FIR filter configurations.

These header files are used with 'arguments' as if invoking a macro. For example, declaring a FIR filter function called `my_fir` looks like:
```c
#define fir_name my_fir
#define FIR_N_TAPS 4
#define FIR_LOG2_N_TAPS 2 // log2(FIR_N_TAPS)
#define fir_data_t uint16_t
#define fir_coeff_t uint8_t
#define fir_out_t uint26_t // data_width + coeff_width + log2(taps#)
#define FIR_COEFFS {1, 2, 3, 4}
#include "dsp/fir.h"
```
See [examples/fir.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/fir.c) for more syntax.


### Decimation
[dsp/fir_decim.h](https://github.com/JulianKemmerer/PipelineC/blob/master/pipelinec/include/dsp/fir_decim.h) is a header that is included as if invoking a macro. The decimation by N design includes a shifting window of samples, every N cycles the low pass FIR filter function is applied to the window and a single sample is output.

### Interpolation
[dsp/fir_interp.h](https://github.com/JulianKemmerer/PipelineC/blob/master/pipelinec/include/dsp/fir_interp.h) is a header that is included as if invoking a macro. The interpolation by N design first inserts N-1 zeros into the data stream (increasing sample rate). Then this stream of pulses surrounded by zeros is filtered using a low pass FIR to smoothly interpolate an output signal. The FIR includes output gain adjustment to normalize the signal since interpolation introduced gain of 1/N.

## Demodulation
![demoddifferentiatorimage](https://wirelesspi.com/wp-content/uploads/2023/06/figure-fm-demodulator-differentiate-divide.png)

![demoddifferentiatorimage-hardware](https://imgur.com/VjEY69yl.png)

The `fm_demodulate()` function defined in [fm_radio.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/fm_radio.h) implements [demodulation via differentiation](https://wirelesspi.com/frequency-modulation-fm-and-demodulation-using-dsp-techniques/) and
could be written like so:
```c
i16_stream_t fm_demodulate(ci16_stream_t iq_sample){
  static ci16_t iq_history[3];
  static ci16_t iq_dot;
  static int16_t output;
  if(iq_sample.valid){
    // save input
    iq_history[0].real = iq_sample.data.real;
    iq_history[0].imag = iq_sample.data.imag;
    // Calculate derivative
    iq_dot.real = iq_history[0].real - iq_history[2].real;
    iq_dot.imag = iq_history[0].imag - iq_history[2].imag;
    // Calculate output (I[1] * Q') - (Q[1] * I') w/ fixed point correction
    output = (iq_history[1].real * iq_dot.imag) >> 15;
    output -= (iq_history[1].imag * iq_dot.real) >> 15;
    // update history & return
    iq_history[1] = iq_history[0];
    iq_history[2] = iq_history[1];
  }
  // Output scaling factor
  float df = FM_DEV_HZ/SAMPLE_RATE_HZ;
  float scale_factor_f = 1.0 / (2.0 * 3.14 * df); // 1/(2 pi df)
  float f_i16_max = (float)(((int16_t)1<<15)-1);
  int32_t scale_factor_qN_15 = (int32_t)(scale_factor_f * f_i16_max);
  int16_t scaled_output_q1_15 = (output * scale_factor_qN_15) >> 15;
  i16_stream_t output_stream = {
    .data = scaled_output_q1_15,
    .valid = iq_sample.valid
  };
  return output_stream;
}
```
Note that in the final design, the demodulation function was modified to not include the output scaling factor, and to isolate the `static` registers into a separate window function for autopipelining.

## Deemphasis
Deemphasis is implemented with a specific coefficient `alpha':
```c
// Deemphasis
// 75e-6 Tau (USA)
// 50e-6 Tau (EU)
#define USA
#if defined(USA)
#define fm_alpha (int16_t)(7123)
#else
#define fm_alpha (int16_t)(9637)
#endif // TAU
i16_stream_t deemphasis_wfm(i16_stream_t input){
  /*
      Sample rate: 48000Hz
      typical time constant (tau) values:
      WFM transmission in USA: 75 us -> tau = 75e-6
      WFM transmission in EU:  50 us -> tau = 50e-6
      More info at: http://www.cliftonlaboratories.com/fm_receivers_and_de-emphasis.htm
      Simulate in octave: tau=75e-6; dt=1/48000; alpha = dt/(tau+dt); freqz([alpha],[1 -(1-alpha)])
  */
  static int16_t last_output = 0;
  int16_t output = 0;
  if(input.valid){
    // process
    output = (fm_alpha*input.data) >> 15;
    output += ((32767-fm_alpha)*last_output) >> 15;

    // save last & return
    last_output = output;
  }
  i16_stream_t output_stream = {.data = output, .valid = input.valid};
  return output_stream;
}
```

# Simulation
Individual components have been simulated: decimation, interpolation, and demodulation.

The files in the test bench [tb/](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/tb/) directory have been setup for testing a single component at a time, ex: the demodulation function alone.

## Test bench
[tb.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/tb/tb.c) consists of a single `MAIN` function wrapping the module to be tested. The test bench is configured with a set of input samples from a header file:
```c
  #include "samples.h"
...
  static in_data_t i_samples[I_SAMPLES_SIZE] = I_SAMPLES;
  static in_data_t q_samples[Q_SAMPLES_SIZE] = Q_SAMPLES;
  static uint1_t samples_valid[SAMPLES_VALID_SIZE] = SAMPLES_VALID;
```
And the function under test returns output samples that are printed to screen:
```c
  // Print valid output samples
  if(i_output.valid & q_output.valid){
    printf("Cycle,%d,Sample IQ =,"out_data_format","out_data_format"\n", cycle_counter, i_output.data, q_output.data);
  }
```

## Pre/Post Processing

[compare_samples.py](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/tb/compare_samples.py) generates input samples into `"samples.h"` and compares output by parsing the `sim_output.log` samples printed to screen during simulation.

From in [tb/](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/tb/) directory, the following is an example command line that will: clear previous output, generate input samples, run simulation using those samples, save log of output samples, and finally parse+display+compare the expected vs. simulation output waveforms.
```bash
rm sim_output.log; python3 compare_samples.py && ../../../src/pipelinec tb.c --sim --comb --cocotb --ghdl --run 123 &> sim_output.log && python3 compare_samples.py
```


# Hardware Test

The hardware test script [airt_test.py](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/sdr/airt_test.py) is based on the [Deepwave provided tutorial](https://docs.deepwavedigital.com/Tutorials/1_hello_world/) for reading samples from the AIR-T device. It otherwise includes minor changes to be compatible with the [AirStack Sandbox FPGA Development Kit](https://deepwavedigital.com/software-products/airstack-sandbox/) build in use. For example: the `int16_t` audio samples are pulled from `SOAPY_SDR_CS16` complex IQ data returned by `sdr.readStream()` - instead of interleaved IQ, its just 2 audio samples per complex sample returned.
```
python3 ./airt_test.py
```
The script can be configured with a number of seconds to record, ex. `audio_seconds = 5`. And the output file `fm_radio_audio.wav` can be played with a media player.


# Future Work

Running at 125MHz there should easily be ~500-2000x resource savings possible from the many decimation stages that reduce the sample rate well below the clock rate. Excited to try a go at saving resources? Reach out for more information - always happy to help!

## More Efficient Resource Use
TODO CIC filters, combining/multiplexing multiple decim FIRs (ex. I and Q)...

## Flow Control / Stalling Pipeline
How to deal with flow control needed for more complicated interpolation? Ex. if back-to-back interpolation is needed then stalling/flow control pushing back into data path is required. Currently data path is free flowing with valid flag - but no ready flag to push back flow control exists.
