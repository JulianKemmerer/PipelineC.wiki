This is a break down of an Arty board based example that receives Ethernet frames, does some work on the payload, and sends a response frame back.

This example is from a series of examples designed for the [Arty Board](https://github.com/JulianKemmerer/PipelineC/wiki/Arty-Board-Examples). See that page for basic instruction for using the Arty board.

![somecode](https://i.imgur.com/CV0JMtV.png)

# Source

The source code for this project can be primarily found in [work_app.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/eth/work_app.c). This project uses the [Xilinx TEMAC core](https://www.xilinx.com/products/intellectual-property/temac.html) at this time for [easy access to the off chip Ethernet PHY](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/eth/xil_temac.c). `work_app.c` describes three main functions / clock domains: `rx_main()` which is connected the receive part of the TEMAC core, `tx_main()` which is connected to the transmit part of the TEMAC core, and `work_pipeline()` which has the `work()` function to be done.

In both the RX and TX functions two things occur: 1) The 8b AXIS to/from the TEMAC is converted to 32b AXIS. This is done using [raw VHDL](https://github.com/JulianKemmerer/PipelineC/wiki/Raw-HDL-Insertion) code as to easily make use of existing AXIS data width converter IP freely available from Xilinx. 2) The 32b AXIS from the TEMAC is parsed to pull out Ethernet header info, ex. mac addresses, see [eth_32.c](https://github.com/JulianKemmerer/PipelineC/blob/master/eth_32.c).

Bytes from Ethernet are (de)serialized, converted to user struct types, buffered in [clock crossing](https://github.com/JulianKemmerer/PipelineC/wiki/Main-Function-Clock-Crossings) FIFOs `inputs_fifo` and `outputs_fifo`, and sent to/from the `work_pipeline()` function.

```c
// This pipeline does the following:
//    Reads work inputs from rx fifo
//    Does work on the work inputs to form the work outputs
//    Writes outputs into tx fifo
#pragma MAIN_MHZ work_pipeline 150.0   // Actually running at 100MHz but need margin since near max utilization
void work_pipeline()
{
  // Read incoming work inputs from rx_main
  inputs_fifo_read_t input_read = inputs_fifo_READ_1(1); 
  work_inputs_t inputs = input_read.data[0]; 
  
  // Do work on inputs, get outputs
  work_outputs_t outputs = work(inputs);

  // Write outgoing work outputs into tx_main
  work_outputs_t output_wr_data[1];
  output_wr_data[0] = outputs;
  outputs_fifo_write_t output_write = outputs_fifo_WRITE_1(output_wr_data, input_read.valid);
  // TODO overflow wire+separate state
}
```

# PipelineC Tool Output
## Pipeline Map
The compiler produces a text representation of what operations occur at which point during the pipeline (i.e. how long each operation takes and when). Inputs flow from top to bottom. Functions listed on the same lines are occurring in parallel.

```
rx_main() Pipeline Map:
0: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
1: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
2: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
3: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
4: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
5: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
6: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
7: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
8: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
9: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
10: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
11: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
12: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
13: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
14: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
15: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
16: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
17: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
18: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
19: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
20: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
21: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
22: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
23: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
24: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
25: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
26: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
27: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
28: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
29: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
30: ['eth_32_rx[work_app_c_l58_c23_c9d7]']
31: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
32: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
33: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
34: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
35: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
36: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
37: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
38: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
39: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
40: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
41: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
42: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
43: ['BIN_OP_AND[work_app_c_l75_c26_4d4b]', 'BIN_OP_EQ[work_app_c_l70_c23_2125]']
44: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
45: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
46: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
47: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
48: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
49: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
50: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
51: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
52: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
53: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
54: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
55: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
56: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
57: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
58: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
59: ['BIN_OP_EQ[work_app_c_l70_c23_2125]']
60: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
61: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
62: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
63: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
64: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
65: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
66: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
67: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
68: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
69: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
70: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
71: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
72: ['BIN_OP_AND[work_app_c_l73_c26_3e6f]', 'BIN_OP_AND[work_app_c_l75_c26_e236]']
73: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
74: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
75: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
76: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
77: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
78: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
79: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
80: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
81: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
82: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
83: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
84: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
85: ['BIN_OP_AND[work_app_c_l73_c3_17f4]']
86: ['axis_to_input[work_app_c_l85_c30_52b6]']
87: ['axis_to_input[work_app_c_l85_c30_52b6]']
88: ['axis_to_input[work_app_c_l85_c30_52b6]']
89: ['axis_to_input[work_app_c_l85_c30_52b6]']
90: ['axis_to_input[work_app_c_l85_c30_52b6]']
91: ['axis_to_input[work_app_c_l85_c30_52b6]']
92: ['axis_to_input[work_app_c_l85_c30_52b6]']
93: ['axis_to_input[work_app_c_l85_c30_52b6]']
94: ['axis_to_input[work_app_c_l85_c30_52b6]']
95: ['axis_to_input[work_app_c_l85_c30_52b6]']
96: ['axis_to_input[work_app_c_l85_c30_52b6]']
97: ['axis_to_input[work_app_c_l85_c30_52b6]']
98: ['axis_to_input[work_app_c_l85_c30_52b6]']
99: ['axis_to_input[work_app_c_l85_c30_52b6]']
100: ['axis_to_input[work_app_c_l85_c30_52b6]']
101: ['axis_to_input[work_app_c_l85_c30_52b6]']
102: ['axis_to_input[work_app_c_l85_c30_52b6]']
103: ['axis_to_input[work_app_c_l85_c30_52b6]']
104: ['axis_to_input[work_app_c_l85_c30_52b6]']
105: ['axis_to_input[work_app_c_l85_c30_52b6]']
106: ['axis_to_input[work_app_c_l85_c30_52b6]']
107: ['axis_to_input[work_app_c_l85_c30_52b6]']
108: ['axis_to_input[work_app_c_l85_c30_52b6]']
109: ['axis_to_input[work_app_c_l85_c30_52b6]']
110: ['axis_to_input[work_app_c_l85_c30_52b6]']
111: ['axis_to_input[work_app_c_l85_c30_52b6]']
112: ['axis_to_input[work_app_c_l85_c30_52b6]']
113: ['axis_to_input[work_app_c_l85_c30_52b6]']
114: ['axis_to_input[work_app_c_l85_c30_52b6]']
115: ['axis_to_input[work_app_c_l85_c30_52b6]']
116: ['axis_to_input[work_app_c_l85_c30_52b6]']
117: ['axis_to_input[work_app_c_l85_c30_52b6]']
118: ['axis_to_input[work_app_c_l85_c30_52b6]']
119: ['axis_to_input[work_app_c_l85_c30_52b6]']
120: ['axis_to_input[work_app_c_l85_c30_52b6]']
121: ['axis_to_input[work_app_c_l85_c30_52b6]']
122: ['axis_to_input[work_app_c_l85_c30_52b6]']
123: ['axis_to_input[work_app_c_l85_c30_52b6]']
124: ['axis_to_input[work_app_c_l85_c30_52b6]']
125: ['axis_to_input[work_app_c_l85_c30_52b6]']
126: ['axis_to_input[work_app_c_l85_c30_52b6]']
127: ['axis_to_input[work_app_c_l85_c30_52b6]']
128: ['axis_to_input[work_app_c_l85_c30_52b6]']
129: ['axis_to_input[work_app_c_l85_c30_52b6]']
130: ['axis_to_input[work_app_c_l85_c30_52b6]']
131: ['axis_to_input[work_app_c_l85_c30_52b6]']
132: ['axis_to_input[work_app_c_l85_c30_52b6]']
133: ['axis_to_input[work_app_c_l85_c30_52b6]']
134: ['axis_to_input[work_app_c_l85_c30_52b6]']
135: ['axis_to_input[work_app_c_l85_c30_52b6]']
136: ['axis_to_input[work_app_c_l85_c30_52b6]']
137: ['axis_to_input[work_app_c_l85_c30_52b6]']
138: ['axis_to_input[work_app_c_l85_c30_52b6]']
139: ['axis_to_input[work_app_c_l85_c30_52b6]']
140: ['axis_to_input[work_app_c_l85_c30_52b6]']
141: ['axis_to_input[work_app_c_l85_c30_52b6]']
142: ['axis_to_input[work_app_c_l85_c30_52b6]']
143: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
144: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
145: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
146: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
147: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
148: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
149: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
150: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
151: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
152: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
153: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
154: ['BIN_OP_AND[work_app_c_l88_c22_67db]']
155: ['BIN_OP_AND[work_app_c_l88_c22_67db]']

tx_main() Pipeline Map:
0: ['output_to_axis[work_app_c_l135_c30_969a]']
1: ['output_to_axis[work_app_c_l135_c30_969a]']
2: ['output_to_axis[work_app_c_l135_c30_969a]']
3: ['output_to_axis[work_app_c_l135_c30_969a]']
4: ['output_to_axis[work_app_c_l135_c30_969a]']
5: ['output_to_axis[work_app_c_l135_c30_969a]']
6: ['output_to_axis[work_app_c_l135_c30_969a]']
7: ['output_to_axis[work_app_c_l135_c30_969a]']
8: ['output_to_axis[work_app_c_l135_c30_969a]']
9: ['output_to_axis[work_app_c_l135_c30_969a]']
10: ['output_to_axis[work_app_c_l135_c30_969a]']
11: ['output_to_axis[work_app_c_l135_c30_969a]']
12: ['output_to_axis[work_app_c_l135_c30_969a]']
13: ['output_to_axis[work_app_c_l135_c30_969a]']
14: ['output_to_axis[work_app_c_l135_c30_969a]']
15: ['output_to_axis[work_app_c_l135_c30_969a]']
16: ['output_to_axis[work_app_c_l135_c30_969a]']
17: ['output_to_axis[work_app_c_l135_c30_969a]']
18: ['output_to_axis[work_app_c_l135_c30_969a]']
19: ['output_to_axis[work_app_c_l135_c30_969a]']
20: ['output_to_axis[work_app_c_l135_c30_969a]']
21: ['output_to_axis[work_app_c_l135_c30_969a]']
22: ['output_to_axis[work_app_c_l135_c30_969a]']
23: ['output_to_axis[work_app_c_l135_c30_969a]']
24: ['output_to_axis[work_app_c_l135_c30_969a]']
25: ['output_to_axis[work_app_c_l135_c30_969a]']
26: ['output_to_axis[work_app_c_l135_c30_969a]']
27: ['output_to_axis[work_app_c_l135_c30_969a]']
28: ['output_to_axis[work_app_c_l135_c30_969a]']
29: ['output_to_axis[work_app_c_l135_c30_969a]']
30: ['output_to_axis[work_app_c_l135_c30_969a]']
31: ['output_to_axis[work_app_c_l135_c30_969a]']
32: ['output_to_axis[work_app_c_l135_c30_969a]']
33: ['output_to_axis[work_app_c_l135_c30_969a]']
34: ['output_to_axis[work_app_c_l135_c30_969a]']
35: ['output_to_axis[work_app_c_l135_c30_969a]']
36: ['output_to_axis[work_app_c_l135_c30_969a]']
37: ['output_to_axis[work_app_c_l135_c30_969a]']
38: ['output_to_axis[work_app_c_l135_c30_969a]']
39: ['output_to_axis[work_app_c_l135_c30_969a]']
40: ['output_to_axis[work_app_c_l135_c30_969a]']
41: ['output_to_axis[work_app_c_l135_c30_969a]']
42: ['output_to_axis[work_app_c_l135_c30_969a]']
43: ['output_to_axis[work_app_c_l135_c30_969a]']
44: ['output_to_axis[work_app_c_l135_c30_969a]']
45: ['output_to_axis[work_app_c_l135_c30_969a]']
46: ['output_to_axis[work_app_c_l135_c30_969a]']
47: ['output_to_axis[work_app_c_l135_c30_969a]']
48: ['output_to_axis[work_app_c_l135_c30_969a]']
49: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
50: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
51: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
52: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
53: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
54: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
55: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
56: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
57: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
58: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
59: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
60: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
61: ['BIN_OP_AND[work_app_c_l160_c25_9e72]']
62: ['eth_32_tx[work_app_c_l165_c24_72b8]']
63: ['eth_32_tx[work_app_c_l165_c24_72b8]']
64: ['eth_32_tx[work_app_c_l165_c24_72b8]']
65: ['eth_32_tx[work_app_c_l165_c24_72b8]']
66: ['eth_32_tx[work_app_c_l165_c24_72b8]']
67: ['eth_32_tx[work_app_c_l165_c24_72b8]']
68: ['eth_32_tx[work_app_c_l165_c24_72b8]']
69: ['eth_32_tx[work_app_c_l165_c24_72b8]']
70: ['eth_32_tx[work_app_c_l165_c24_72b8]']
71: ['eth_32_tx[work_app_c_l165_c24_72b8]']
72: ['eth_32_tx[work_app_c_l165_c24_72b8]']
73: ['eth_32_tx[work_app_c_l165_c24_72b8]']
74: ['eth_32_tx[work_app_c_l165_c24_72b8]']
75: ['eth_32_tx[work_app_c_l165_c24_72b8]']
76: ['eth_32_tx[work_app_c_l165_c24_72b8]']
77: ['eth_32_tx[work_app_c_l165_c24_72b8]']
78: ['eth_32_tx[work_app_c_l165_c24_72b8]']
79: ['eth_32_tx[work_app_c_l165_c24_72b8]']
80: ['eth_32_tx[work_app_c_l165_c24_72b8]']
81: ['eth_32_tx[work_app_c_l165_c24_72b8]']
82: ['eth_32_tx[work_app_c_l165_c24_72b8]']
83: ['eth_32_tx[work_app_c_l165_c24_72b8]']
84: ['eth_32_tx[work_app_c_l165_c24_72b8]']
85: ['eth_32_tx[work_app_c_l165_c24_72b8]']
86: ['eth_32_tx[work_app_c_l165_c24_72b8]']
87: ['eth_32_tx[work_app_c_l165_c24_72b8]']
88: ['eth_32_tx[work_app_c_l165_c24_72b8]']
89: ['eth_32_tx[work_app_c_l165_c24_72b8]']
90: ['eth_32_tx[work_app_c_l165_c24_72b8]']
91: ['eth_32_tx[work_app_c_l165_c24_72b8]']
92: ['eth_32_tx[work_app_c_l165_c24_72b8]']
93: ['eth_32_tx[work_app_c_l165_c24_72b8]']
94: ['eth_32_tx[work_app_c_l165_c24_72b8]']
95: ['eth_32_tx[work_app_c_l165_c24_72b8]']
96: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
97: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
98: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
99: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
100: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
101: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
102: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
103: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
104: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
105: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
106: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
107: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
108: ['BIN_OP_AND[work_app_c_l169_c29_c4f1]', 'BIN_OP_AND[work_app_c_l172_c20_6e9c]']
109: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
110: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
111: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
112: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
113: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
114: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
115: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
116: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
117: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
118: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
119: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
120: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
121: ['BIN_OP_AND[work_app_c_l172_c20_5e9e]']
```

# Throughput Sweep
In this example the tool need to spend time automatically pipelining the `work()` function to meet timing. Below you can see the tool try 1,2,3 clocks of latency before finally meeting timing.

```
================== Beginning Throughput Sweep ================================
Function: xil_temac_rx_module Target MHz: 25.0
Function: xil_temac_tx_module Target MHz: 25.0
Function: rx_main Target MHz: 25.0
Function: tx_main Target MHz: 25.0
Function: work_pipeline Target MHz: 150.0
WARNING: headers_fifo async fifo depth increased to minimum allowed = 16
Starting with blank sweep state...
...determining slicing information for each main function...
xil_temac_rx_module : 0 clocks latency, sliced coarsely...
xil_temac_tx_module : 0 clocks latency, sliced coarsely...
rx_main : 0 clocks latency, sliced coarsely...
tx_main : 0 clocks latency, sliced coarsely...
work_pipeline : 1 clocks latency, sliced coarsely...
Running: /media/1TB/Programs/Linux/Xilinx/Vivado/2019.2/bin/vivado -journal /home/julian/pipelinec_syn_output/top/vivado.jou -log /home/julian/pipelinec_syn_output/top/vivado_e1ff.log -mode batch -source "/home/julian/pipelinec_syn_output/top/top_e1ff.tcl"
 Clock Goal (MHz): 150.0 , Current MHz: 95.4380606986066 ( 10.478 ns)
xil_temac_rx Clock Goal (MHz): 25.0 , Current MHz: 134.15615776764153 ( 7.454000000000001 ns)
xil_temac_tx Clock Goal (MHz): 25.0 , Current MHz: 171.05713308244964 ( 5.8459999999999965 ns)
Making coarse adjustment and trying again...
xil_temac_rx_module : 0 clocks latency, sliced coarsely...
xil_temac_tx_module : 0 clocks latency, sliced coarsely...
rx_main : 0 clocks latency, sliced coarsely...
tx_main : 0 clocks latency, sliced coarsely...
work_pipeline : 2 clocks latency, sliced coarsely...
Running: /media/1TB/Programs/Linux/Xilinx/Vivado/2019.2/bin/vivado -journal /home/julian/pipelinec_syn_output/top/vivado.jou -log /home/julian/pipelinec_syn_output/top/vivado_d177.log -mode batch -source "/home/julian/pipelinec_syn_output/top/top_d177.tcl"
 Clock Goal (MHz): 150.0 , Current MHz: 124.14649286157666 ( 8.055 ns)
xil_temac_rx Clock Goal (MHz): 25.0 , Current MHz: 134.15615776764153 ( 7.454000000000001 ns)
xil_temac_tx Clock Goal (MHz): 25.0 , Current MHz: 171.05713308244964 ( 5.8459999999999965 ns)
Making coarse adjustment and trying again...
xil_temac_rx_module : 0 clocks latency, sliced coarsely...
xil_temac_tx_module : 0 clocks latency, sliced coarsely...
rx_main : 0 clocks latency, sliced coarsely...
tx_main : 0 clocks latency, sliced coarsely...
work_pipeline : 3 clocks latency, sliced coarsely...
Running: /media/1TB/Programs/Linux/Xilinx/Vivado/2019.2/bin/vivado -journal /home/julian/pipelinec_syn_output/top/vivado.jou -log /home/julian/pipelinec_syn_output/top/vivado_5510.log -mode batch -source "/home/julian/pipelinec_syn_output/top/top_5510.tcl"
 Clock Goal (MHz): 150.0 , Current MHz: 161.70763260025873 ( 6.184 ns)
xil_temac_rx Clock Goal (MHz): 25.0 , Current MHz: 134.15615776764153 ( 7.454000000000001 ns)
xil_temac_tx Clock Goal (MHz): 25.0 , Current MHz: 171.05713308244964 ( 5.8459999999999965 ns)
Found maximum pipeline latencies...
================== Writing Results of Throughput Sweep ================================
Done.
```


# Vivado Results

Resource usage:
Inferring DSPs is still experimental, so the multiplication in this example is implemented entirely in fabric.

![ethres](https://i.imgur.com/vYpf2sc.png)

# C Driver/Test Code

Code for getting Ethernet frames to/from the FPGA is included in [eth_sw.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/eth/eth_sw.c). Make sure to set the `DEFAULT_IF` value to match the network interface name you want to use.

[eth_work.h](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/arty/src/eth/eth_work.h) uses autogenerated to-from bytes functions wrapping `eth_sw.c` functions for specifically getting `work` inputs and outputs transferred over Ethernet. The paths to these code gen'd files need to be modified once you have run the compiler and produced those files.

This design does some `work()` on the FPGA. The details of what this work is, how to verify its correctness, and a driver C program can be found [here](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/arty/src/work). 

This design is tested by sending Ethernet frames containing `work_inputs_t` structs over Ethernet. And then waiting for `work_outputs_t` structs in response.

Compile and run the code like so from the `work` [example directory](https://github.com/JulianKemmerer/PipelineC/tree/master/examples/arty/src/work).

```
gcc -I ../../../../ -Wall -pthread work_test.c -o work_test
sudo ./work_test 8192  # 8192 `works` done (per CPU thread)
```

The test first does the `work()` on the CPU. Next the test starts two threads, one for writing to the FPGA and one for reading from it. These threads write and read `work_inputs_t`,`work_outputs_t` structs over Ethernet as fast as possible to accomplish the same work the CPU did using the FPGA.

```
$ sudo ./work_test 8192
CPU threads: 2
n 'work()'s: 16384 
Total tx bytes: 1048576 
Total rx bytes: 524288 
CPU took 0.010933 seconds to execute 
CPU iteration time: 0.000001 seconds
CPU bytes per sec: 143861782.642912 B/s
FPGA took 0.148723 seconds to execute 
FPGA iteration time: 0.000009 seconds
FPGA bytes per sec: 10575786.349021 B/s
Speedup: 0.073514
```

No errors were printed, the work done by the FPGA matched the work done by the CPU. A successful, but slow, test. Ethernet frames sent and received can be monitored using something like Wireshark.


# Ethernet Loopback Example Breakdown

![ethloop](https://i.imgur.com/82n8wnP.png)