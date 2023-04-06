**WORK IN PROGRESS**

***

This page describes 'shared resource busses' which is very similar to system busses like [AXI](https://developer.arm.com/documentation/102202/0300/AXI-protocol-overview), where `managers` make requests to and receive responses from `subordinates` using five separate `valid+ready handshake` channels for simultaneous `reads` and `writes`.

# Requests and Responses
PipelineC's [shared_resource_bus.h](https://github.com/JulianKemmerer/PipelineC/blob/master/pipelinec/include/shared_resource_bus.h) generic shared bus header is used to create `hosts` that make `read+write requests` to and receive `read+write responses` from `devices`. 

For example, if the device is a simple `byte-address memory mapped RAM`, request and responses can be configured like so:

* `write_req_data_t`: Write request data
  * ex. RAM needs `address` to request write
    ```c
    typedef struct write_req_data_t
    {
      uint32_t addr;
      /*// AXI:
      // Address
      //  "Write this stream to a location in memory"
      id_t awid;
      addr_t awaddr; 
      uint8_t awlen; // Number of transfer cycles minus one
      uint3_t awsize; // 2^size = Transfer width in bytes
      uint2_t awburst;*/
    }write_req_data_t;
    ```
* `write_data_word_t`: Write data word
  * ex. RAM writes some `data` element, some number of bytes, to addressed location
    ```c
    typedef struct write_data_word_t
    {
      uint8_t data;
      /*// AXI:
      // Data stream to be written to memory
      uint8_t wdata[4]; // 4 bytes, 32b
      uint1_t wstrb[4];*/
    }write_data_word_t;
    ```
* `write_resp_data_t`: Write response data
  * ex. RAM write returns dummy single valid/done/complete bit 
    ```c
    typedef struct write_resp_data_t
    {
      uint1_t dummy;
      /*// AXI:
      // Write response
      id_t bid;
      uint2_t bresp; // Error code*/
    } write_resp_data_t;
    ```
* `read_req_data_t`: Read request data
  * ex. RAM needs `address` to request read
    ```c
    typedef struct read_req_data_t
    {
      uint32_t addr;
      /*// AXI:
      // Address
      //   "Give me a stream from a place in memory"
      id_t arid;
      addr_t araddr;
      uint8_t arlen; // Number of transfer cycles minus one
      uint3_t arsize; // 2^size = Transfer width in bytes
      uint2_t arburst;*/
    } read_req_data_t;
    ```
* `read_data_resp_word_t`: Read data and response word
  * ex. RAM read returns some `data` element
    ```c
    typedef struct read_data_resp_word_t
    {
      uint8_t data;
      /*// AXI:
      // Read response
      id_t rid;
      uint2_t rresp;
      // Data stream from memory
      uint8_t rdata[4]; // 4 bytes, 32b;*/
    } read_data_resp_word_t;
    ```


## Valid + Ready Handshakes

TODO summarize AXI-like 5 handshakes


# The Shared Bus Declaration
A 'shared bus' is declared by using the `SHARED_BUS_DECL` macro. The macros declares types, helper functions, and a pair of global wires. One of the global variable wires is used for `device to host` data, while the other wire is for the opposite direction `host to device`. PipelineC's `#pragma INST_ARRAY` [shared global variables](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables#shared-global-variable-instance-arrays) are used to resolve multiple simultaneous drivers of the wires pair into shared resource bus arbitration.
```c
SHARED_BUS_DECL(
  the_bus_name,
  NUM_HOST_PORTS,
  NUM_DEV_PORTS,
  uint32_t, // Write request type (ex. RAM address)
  uint8_t, // Write data type (ex. RAM data)
  uint1_t, // Write response type
  uint32_t, // Read request type (ex. RAM address)
  uint8_t // Read data type (ex. RAM data)
)
```



# Connecting the Device to the Shared Bus

The `SHARED_BUS_DECL` declares types like `<name>_dev_to_host_t` and `<name>_host_to_dev_t`.

Arbitrary devices are connected to the bus via `controller` modules that ~convert host to-from device signals into device specifics.

Again for example, a simple RAM device might have a controller module like:
```c
typedef struct ram_ctrl_t{
  // ex. RAM inputs
  uint32_t addr;
  uint32_t wr_data;
  uint32_t wr_enable;
  // Bus signals driven to host
  the_bus_name_dev_to_host_t to_host;
}ram_ctrl_t;
ram_ctrl_t ram_ctrl(
  // Ex. RAM outputs
  uint32_t rd_data;
  // Bus signals from the host
  the_bus_name_host_to_dev_t from_host
);
```
Where RAM specific signals are connected to the five `valid+ready` handshakes going `to_host` (ex. out from RAM) and `from_host` (ex. into RAM).

## Multiple Hosts and Instances of Devices

In above sections a `controller` function, ex. `ram_ctrl` describes how a device connects to a shared bus. Using the `SHARED_BUS_ARB_INST` macro the below code instantiate the multiple hosts and devices connected together through an `arbitration` module and a controller for each device.

```c
MAIN_MHZ(ram_arb_connect, DEV_CLK_MHZ)
void ram_arb_connect()
{
  // Arbitrate M hosts to N devs
  // Macro declares arb0_to_devs and arb0_from_devs
  SHARED_BUS_ARB_INST(the_bus_name, arb0, NUM_DEV_PORTS)

  // Connect devs to arbiter ports
  uint32_t i;
  for (i = 0; i < NUM_DEV_PORTS; i+=1)
  {
    ram_dev_ctrl_t port_ctrl
      = ram_ctrl(...RAM outputs..., arb0_to_devs[i]);
    ...RAM inputs... = port_ctrl....;
    arb0_from_devs[i] = port_ctrl.to_host;
  }
}
```

### Temporary Extra Syntax Required
Not everything can be squeezed into the `SHARED_BUS_DECL` macro. Specifically, the `five asynchronous FIFOs` (one for each request/response handshake) needed `for each host<->device connection` being arbitrated must be individually declared and wired separately like so:
```c
SHARED_BUS_ASYNC_FIFO_DECL(the_bus_name, 0, CLK_CROSS_FIFO_DEPTH)
#include "clock_crossing/the_bus_name_fifo0_write_req.h"
#include "clock_crossing/the_bus_name_fifo0_write_data.h"
#include "clock_crossing/the_bus_name_fifo0_write_resp.h"
#include "clock_crossing/the_bus_name_fifo0_read_req.h"
#include "clock_crossing/the_bus_name_fifo0_read_data.h"
SHARED_BUS_ASYNC_FIFO_DECL(the_bus_name, 1, CLK_CROSS_FIFO_DEPTH)
#include "clock_crossing/the_bus_name_fifo1_write_req.h"
#include "clock_crossing/the_bus_name_fifo1_write_data.h"
#include "clock_crossing/the_bus_name_fifo1_write_resp.h"
#include "clock_crossing/the_bus_name_fifo1_read_req.h"
#include "clock_crossing/the_bus_name_fifo1_read_data.h"
// fifo2, etc
```

Each of those FIFOs must be connected on the host-side and device-side of the clock crossing like so:
```c
// Wire ASYNC FIFOs to dev-host wires
MAIN_MHZ(host_side_fifo_wiring, HOST_CLK_MHZ)
void host_side_fifo_wiring()
{
  SHARED_BUS_ASYNC_FIFO_HOST_WIRING(the_bus_name, 0)
  SHARED_BUS_ASYNC_FIFO_HOST_WIRING(the_bus_name, 1)
  // 2, etc
}
MAIN_MHZ(dev_side_fifo_wiring, DEV_CLK_MHZ)
void dev_side_fifo_wiring()
{
  SHARED_BUS_ASYNC_FIFO_DEV_WIRING(the_bus_name, 0)
  SHARED_BUS_ASYNC_FIFO_DEV_WIRING(the_bus_name, 1)
  // 2, etc
}
```


# Using the Device from Host Threads

The `SHARED_BUS_DECL` macro declares [derived finite state machine](https://github.com/JulianKemmerer/PipelineC/wiki/FSM-Style) helper functions for reading and writing the shared resource bus. These functions are to be used from `NUM_HOST_PORTS` simultaneous host FSM 'threads'.

Below shows TODO

```c
// frame_buf_read and write
// wrappers around shared_resource_bus.h read() and write() dealing with request types etc
n_pixels_t frame_buf_read(uint16_t x_buffer_index, uint16_t y)
{
  frame_buf_req_t req;
  req.addr = pos_to_addr(x_buffer_index, y);
  n_pixels_t resp = read(req);
  return resp;
}
void frame_buf_write(uint16_t x_buffer_index, uint16_t y, n_pixels_t wr_data)
{
  frame_buf_req_t req;
  req.addr = pos_to_addr(x_buffer_index, y);
  uint1_t resp = write(req, wr_data); // dummy return resp val
}
```



# Graphics Demo

The [graphics_demo.c](https://github.com/JulianKemmerer/PipelineC/blob/master/examples/shared_resource_bus/graphics_demo.c) file contains an examples that exposes two frame buffer devices as a shared bus resources.

TODO reads and writes 

kernel

threads sequential

game of life



