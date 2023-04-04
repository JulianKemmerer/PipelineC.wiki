**WORK IN PROGRESS**

***

This page describes 'shared resource busses': Very similar to system busses like [AXI](https://developer.arm.com/documentation/102202/0300/AXI-protocol-overview), where `managers` make requests to and receive responses from `subordinates` using five separate `valid+ready handshake` channels for simultaneous reads and writes...

# Requests and Responses
PipelineC's [shared_resource_bus.h](https://github.com/JulianKemmerer/PipelineC/blob/master/pipelinec/include/shared_resource_bus.h) generic shared bus header is used to create `hosts` that make `read+write requests` to and receive `read+write responses` from `devices`. 

For example, if a device is `byte address memory mapped RAM`, request and responses can be configured like so:

* `write_req_data_t`: Write request data
  * RAM needs `address` to request write
    ```c
    typedef struct write_req_data_t
    {
      uint32_t addr;
      /*// AXI-like:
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
  * RAM writes some `data` element, some number of bytes, to addressed location
    ```c
    typedef struct write_data_word_t
    {
      uint8_t data;
      /*// AXI-like:
      // Data stream to be written to memory
      uint8_t wdata[4]; // 4 bytes, 32b
      uint1_t wstrb[4];*/
    }write_data_word_t;
    ```
* `write_resp_data_t`: Write response data
  * RAM write returns dummy single valid/done/complete bit 
    ```c
    typedef struct write_resp_data_t
    {
      uint1_t dummy;
      /*// AXI-like
      // Write response
      id_t bid;
      uint2_t bresp; // Error code*/
    } write_resp_data_t;
    ```
* `read_req_data_t`: Read request data
  * RAM needs `address` to request read
    ```c
    typedef struct read_req_data_t
    {
      uint32_t addr;
      /*// AXI-like
      // Addresswrite_data_t
      //   "Give me a stream from a place in memory"
      //   Must be valid before data starts
      id_t arid;
      addr_t araddr;
      uint8_t arlen; // Number of transfer cycles minus one
      uint3_t arsize; // 2^size = Transfer width in bytes
      uint2_t arburst;*/
    } read_req_data_t;
    ```
* `read_data_resp_word_t`: Read data and response word
  * RAM read returns some `data` element
    ```c
    typedef struct read_data_resp_word_t
    {
      uint8_t data;
      /*// AXI-like
      // Read response
      id_t rid;
      uint2_t rresp;
      // Data stream from memory
      uint8_t rdata[4]; // 4 bytes, 32b;*/
    } read_data_resp_word_t;
    ```


# The Shared Bus Wires Pair
A 'shared bus' is obtained by using PipelineC's `#pragma INST_ARRAY` to resolve multiple reads and writes to a pair of [shared global variables](https://github.com/JulianKemmerer/PipelineC/wiki/Global-Variables#shared-global-variable-instance-arrays).

One of the global variable wires is used for `device to host` data, while the other wire is for the opposite direction `host to device`.










