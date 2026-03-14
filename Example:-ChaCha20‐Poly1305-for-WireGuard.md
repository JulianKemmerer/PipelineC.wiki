This page describes using PipelineC to implement the [ChaCha20‐Poly1305](https://en.wikipedia.org/wiki/ChaCha20-Poly1305) encryption and decryption blocks that are used as part of the [Chili.CHIPS](https://www.chili-chips.xyz/) [open-source, FPGA-based implementation](https://github.com/chili-chips-ba/wireguard-fpga) of [WireGuard's](https://www.wireguard.com/) [protocol](https://en.wikipedia.org/wiki/WireGuard#Protocol).

I want to extend a big thank you to [Discord](https://discord.gg/9sWgH8gARY) user `Dutra_CGI` as well as Nikola, Enio, Jasmin and the rest of the Chili.CHIPS team. Really appreciate all your help in making this implementation a success and enjoyed working together.

![chilichips wireguard fpga top level diagram](https://github.com/chili-chips-ba/wireguard-fpga/raw/main/0.doc/Wireguard/wireguard-fpga-muxed-Architecture-HW-SW-Partitioning.webp)

**Table of Contents**

- [Software to Hardware Conversion](#software-to-hardware-conversion)
- [Software Reference](#software-reference)
  - [ChaCha20](#chacha20)
  - [Poly1305](#poly1305)
- [Design](#design)
  - [Top Level Dataflow](#top-level-dataflow)
    - [Preparing Authentication Data](#preparing-authentication-data)
    - [Encryptor](#encryptor)
    - [Decryptor](#decryptor)
  - [Pipelines and FSMs](#pipelines-and-fsms)
    - [ChaCha20](#chacha20-1)
    - [Poly1305](#poly1305-1)
  - [Shared Encrypt and Decrypt](#shared-encrypt-and-decrypt)
- [Simulation](#simulation)
- [Evaluation](#evaluation)
  - [Results](#results)
  - [Poly1305 Throughput Bottleneck](#poly1305-throughput-bottleneck)
  - [Poly1305 Throughput Improvement: Multi Cycle Paths](#poly1305-throughput-improvement-multi-cycle-paths)
  - [Shared Resources and Multi-Cycle Paths](#shared-resources-and-multi-cycle-paths)
- [Future Work](#future-work)

# Software to Hardware Conversion

[High level synthesis](https://en.wikipedia.org/wiki/High-level_synthesis) (HLS) tools offer many ways to turn software into gates. [Is PipelineC HLS?](https://github.com/JulianKemmerer/PipelineC/wiki/Is-this-HLS%3F) Probably not yet when compared to the powerful capabilities that other HLS tools offer, particularly the proprietary manufacturer specific ones. 

PipelineC still requires a human to make the choice of what part of the design is implemented as a state machine vs. what is implemented as a pipeline. In this case, that meant reading through the ChaCha20-Poly1305 algorithm and identifying stateful loop iterations to be made into state machines, and stateless pure math functions that can be automatically pipelined. Often the majority of software code goes into complex domain specific math-y pure functions that require little modification to be accepted as a PipelineC pipeline (ex. ChaCha20 and Poly1305 per-block computation). Because of that, the majority of the hardware design effort and new code that is written goes into mimicking the complex iteration patterns of simple software for-loops with handwritten RTL state machines that link pipelines together.

PipelineC only supports a subset of actual C: no pointers, require everything passed by value, and 'invocation is instantiation' makes for a near 1 to 1 mapping of function calls to HDL modules. As such PipelineC does not do any time-space trade offs for you. The datapath width as written in the C code (ex. `sizeof()` input argument and return value output structs) and the clock rate specified determine the maximum throughput of a given automatically pipelined function. 

# Software Reference

At the highest level, the [build/pipelinec_build/src](https://github.com/chili-chips-ba/wireguard-fpga/tree/main/3.build/pipelinec_build/src) hardware is intended to implement these software C functions found in [sw/app/chacha20poly1305.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/2.sw/app/chacha20poly1305.c).

```c
// Software argument:          // Hardware equivalent

int chacha20poly1305_encrypt(
    uint8_t *ciphertext,       // AXI-Stream output
    uint8_t *auth_tag,         // Output in ciphertext stream
    const uint8_t *key,        // Input from control register
    const uint8_t *nonce,      // Input from control register
    const uint8_t *plaintext,  // AXI-Stream input
    size_t plaintext_len,      // Based on AXI-Stream tlast
    const uint8_t *aad,        // Input from control register
    size_t aad_len             // Input from control register
);

int chacha20poly1305_decrypt(
    uint8_t *plaintext,        // AXI-Stream output
    const uint8_t *key,        // Input from control register
    const uint8_t *nonce,      // Input from control register
    const uint8_t *ciphertext, // AXI-Stream input
    size_t ciphertext_len,     // Based on AXI-Stream tlast
    const uint8_t *auth_tag,   // Input in plaintext stream
    const uint8_t *aad,        // Input from control register
    size_t aad_len             // Input from control register
)
```

These functions primarily convert one byte array into another. In this application the byte arrays being processed are the payloads of Ethernet/IP/UDP frames, at maximum ~1500 bytes in length. The byte arrays are transported using [AXI-Stream](https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface#AXI-Stream) signalling. As necessary, AXI-Stream FIFOs deep enough for an entire packet can be used.

Encryption takes `plaintext` as input and outputs `ciphertext`, decryption the reverse. Both functions require additional inputs: the `key`, `nonce`, and additional authentication data `aad` fields. The authentication tag `auth_tag` is an output from the encryption process and an input for decryption. The decryptor recalculates the auth tag and compares it against the expected input to verify the contents of the message.

Encryption Procedure:
| Step | Software   | Hardware |
| ---- | ------------- | ------------- |
| 1. Generate poly1305_key | `poly1305_key_gen` function | `chacha20_fsm` FSM and `chacha20_loop_body` pipeline with counter=0 |
| 2. Encrypt plaintext | `chacha20_encrypt` function  | `chacha20_fsm` FSM and `chacha20_loop_body` pipeline with counter=1+ |
| 3. Prepare authenticated data | `memcpy` into byte arrays  | `prep_auth_data_fsm` FSM |
| 4. Compute Poly1305 tag | `poly1305_mac` function  | `poly1305_mac_fsm` FSM and `poly1305_mac_loop_body` pipeline |

Decryption Procedure:
| Step | Software   | Hardware |
| ---- | ------------- | ------------- |
| 1. Generate poly1305_key | `poly1305_key_gen` function | `chacha20_fsm` FSM and `chacha20_loop_body` pipeline with counter=0 |
| 2. Prepare authenticated data | `memcpy` into byte arrays  | `prep_auth_data_fsm` FSM |
| 3. Compute+Verify Poly1305 tag | `poly1305_mac`,`poly1305_verify` function  | `poly1305_mac_fsm` FSM, `poly1305_mac_loop_body` pipeline, `poly1305_verify` and `wait_to_verify` FSMs |
| 4. Decrypt ciphertext | `chacha20_decrypt` function  | `chacha20_fsm` FSM and `chacha20_loop_body` pipeline with counter=1+ |

Software C components can be mapped to hardware counterparts. Preparing authentication data along with some other authentication tag specifics are handled by small state machines like `prep_auth_data_fsm` and `append/strip_auth_data`. The majority of hardware resources are for the compute done by the body of the per-data-block loops inside the ChaCha20 and Poly1305 functions:

## ChaCha20

The software `chacha20_encrypt/decrypt` functions contain a per-block loop of `chacha20_init`, `chacha20_block` and some `XOR`s.
```c
while (length > 0) // Loop iterator becomes hardware FSM
{
    // Loop body gets turned into hardware pipeline:

    chacha20_init(&state, key, nonce, counter);
    chacha20_block(&state, &block);

    size_t chunk_size = length > 64 ? 64 : length;
    for (size_t i = 0; i < chunk_size; i++)
    {
        out[i] = in[i] ^ block_bytes[i];
    }

    counter++;
    length -= chunk_size;
    out += chunk_size;
    in += chunk_size;
}
```
This corresponds to the PipelineC [chacha20_loop_body](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20/chacha20.h) synthesizable pure C function to be autopipelined. Notice how each software loop operates on a block of 64 bytes. The hardware copies this and as such, primary inputs and outputs of the pipeline are 512b wide blocks of data transported over AXI-Stream.
```c
typedef struct chacha20_loop_body_in_t
{
  axis512_t axis_in; // Stream of 64 byte blocks
  uint8_t key[CHACHA20_KEY_SIZE]; 
  uint8_t nonce[CHACHA20_NONCE_SIZE];
  uint32_t counter;
} chacha20_loop_body_in_t;
axis512_t chacha20_loop_body(chacha20_loop_body_in_t inputs)
{
  // Pure function does one iteration of software loop
  ...

  chacha20_state state = chacha20_init(key, nonce, counter);
  chacha20_state block = chacha20_block(state);

  ...

  uint8_t out_data[CHACHA20_BLOCK_SIZE];
  for(uint32_t i = 0; i < CHACHA20_BLOCK_SIZE; i+=1)
  {
    out_data[i] = in_data[i] ^ block_bytes[i];
  }

  ...
}
```
The logic of using the pipeline to iterate over the incoming block stream is in the [chacha20_fsm](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20/chacha20.h) finite state machine.

## Poly1305

The software `poly1305_mac` function contains a per-block loop of `uint320_t` addition, multiplication, and modulo prime operations. 
```c
for (size_t i = 0; i < blocks; i++) // Loop iterator becomes hardware FSM
{
    // Loop body gets turned into hardware pipeline:

    uint320_t n;
    bytes_to_uint320(&n, message + (i * BLOCK_SIZE), BLOCK_SIZE);

    // Set the high bit (2^128)
    n.limbs[2] |= 0x1;

    // a += n
    uint320_add(&a, &a, &n);

    // a *= r
    uint320_t temp = a;
    uint320_mul(&a, &temp, &r);

    // a %= p
    uint320_mod_prime(&a);
}
```
This corresponds to the PipelineC [poly1305_mac_loop_body](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/poly1305/poly1305.h) synthesizable pure C function to be autopipelined. Notice how each software loop updates the `a` value. The hardware copies this and as such, primary inputs and outputs of the pipeline are for a single iteration update of `a`. The pipeline takes a data block and current `r`,`a` values as input and outputs the next `a` value to be used with the next data block.
```c
typedef struct poly1305_mac_loop_body_in_t{
    uint8_t block_bytes[POLY1305_BLOCK_SIZE];
    u320_t r;
    u320_t a;
} poly1305_mac_loop_body_in_t;
u320_t poly1305_mac_loop_body(poly1305_mac_loop_body_in_t inputs)
{
    // Pure function does one iteration of software loop
    ...

    uint8_t n_bytes[sizeof(u320_t)] = {0};
    for(uint32_t i = 0; i < POLY1305_BLOCK_SIZE; i+=1){
        n_bytes[i] = block_bytes[i];
    }
    u320_t n = bytes_to_uint320(n_bytes);

    // Set the high bit (2^128)
    n.limbs[2] |= 0x1;

    // a += n
    a = uint320_add(a, n);

    // a *= r
    u320_t temp = a;
    a = uint320_mul(temp, r);

    // a %= p
    a = uint320_mod_prime(a);

    return a;
}
```
The logic of using the pipeline to iterate over the incoming block stream is in the [poly1305_mac_fsm](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/poly1305/poly1305.h) finite state machine.

### Poly1305 Key Generation

Poly1305 key generation `poly1305_key_gen` uses `chacha20_encrypt/decrypt` functions with an input block of all zeros and counter of zero. As such there is not a separate hardware block for generating the poly1305_key, the ChaCha20 blocks are reused with different inputs (zeros vs real data, counter=0 vs 1). These two cases are controlled by the `chacha20_fsm`.

# Design

The highest level of both encryptor and decryptor designs can be thought of as a dataflow network. For example:

<img alt="generic dataflow network" src="https://github.com/user-attachments/assets/d54e60d7-8da3-4940-b380-ebff6ba13ca3" />

Each node/block/module of the network is one or more PipelineC [#pragma MAIN](https://github.com/JulianKemmerer/PipelineC/wiki/Modules,-Hierarchy,-Composability#top-level-io) functions that are interconnected with each other via [global variable wires](https://github.com/JulianKemmerer/PipelineC/wiki/Modules,-Hierarchy,-Composability#global-wiresports). Control register input fields like the `key`, `nonce`, and `aad` are top level ports that are globally wired to where they are used (these are not shown in the below diagrams).

[Valid-ready handshaking](https://fpgacpu.ca/fpga/handshake.html) is used throughout. Arrows in the below diagrams only reflect the feedforward part of the handshake, the feedback ready signal going in the opposite direction is not shown.

The top level `.c` files for the encryptor and decryptor blocks are [chacha20poly1305_encrypt.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20poly1305_encrypt.c) and [chacha20poly1305_decrypt.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20poly1305_decrypt.c). Inside those files is simply more `#include`s of other files. This is done to organize definitions into header `.h` files and instances of hardware into `.c` files. This makes it easier to craft testbenches and have the two designs share resources (both discussed in later sections).

The bus used in these designs for plaintext/ciphertext data streams is `128bit` wide [AXIS](https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface#AXI-Stream). Some helper macros and PipelineC headers like [stream/stream.h](https://github.com/JulianKemmerer/PipelineC/wiki/Streams-and-Handshakes) are used especially when using existing AXIS modules like those in [axi/axis.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/axi/axis.h).

```c
#include "stream/stream.h"
#include "axi/axis.h"

// ChaCha20 types
#define CHACHA20_STATE_NWORDS 16
#define CHACHA20_KEY_SIZE 32
#define key_uint_t uint256_t
#define CHACHA20_NONCE_SIZE 12
#define nonce_uint_t uint96_t
#define CHACHA20_BLOCK_SIZE 64
// Poly1305 types
#define POLY1305_BLOCK_SIZE 16
#define POLY1305_KEY_SIZE 32
#define poly1305_key_uint_t uint256_t
#define poly1305_key_uint_from_bytes uint8_array32_le
#define POLY1305_AUTH_TAG_SIZE 16
#define poly1305_auth_tag_uint_t uint128_t
#define poly1305_auth_tag_uint_from_bytes uint8_array16_le

// Data, valid, ready stream for example:
//     feedforward data and valid signals
stream(poly1305_key_uint_t) poly1305_mac_key; // .valid, .data struct
//     feedback flow control ready signal
uint1_t poly1305_mac_key_ready;

// 16 byte wide AXIS
stream(axis128_t) data_in;
// struct:
//   .valid
//   .data.tdata
//   .data.tkeep
//   .data.tlast
```

## Top Level Dataflow

### Preparing Authentication Data

The software memory copies that create the byte array of data to be authenticated by Poly1305 is implemented in hardware as a small FSM. The [prep_auth_data_fsm](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/prep_auth_data/prep_auth_data.h) adds leading and trailing bytes around the message stream.
```
AAD || padding || message || padding || AAD length || message length
```

### Encryptor

![encryption diagram](https://github.com/chili-chips-ba/wireguard-fpga/raw/main/3.build/pipelinec_build/doc/Encryption.png)

The encryption dataflow shown above was derived from the software `chacha20poly1305_encrypt` function. [encrypt_dataflow.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20poly1305/encrypt_dataflow.c) is the hardware that implements that dataflow wiring. Note that the chacha20 pipeline and poly1305 pipeline are able to (but not required to) be shared with the decrypt hardware for resource savings (see later evaluation sections).

Specific to encryption the [append_auth_tag](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/auth_tag/append_auth_tag.c) state machine appends the bytes of the Poly1305 produced authentication tag into the output stream after the ciphertext.

### Decryptor

![decryption diagram](https://github.com/chili-chips-ba/wireguard-fpga/raw/main/3.build/pipelinec_build/doc/chacha20poly1305_decrypt.png)

The decryption dataflow shown above was derived from the software `chacha20poly1305_decrypt` function. [decrypt_dataflow.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20poly1305/decrypt_dataflow.c) is the hardware that implements that dataflow wiring. Note that the chacha20 pipeline and poly1305 pipeline are able to (but not required to) be shared with the encrypt hardware for resource savings (see later evaluation sections).

There are a few components specific to decryption: the [strip_auth_tag](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/auth_tag/strip_auth_tag.c) state machine removes the bytes of the Poly1305 produced authentication tag from the input stream after the ciphertext. The [poly1305_verify](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/poly1305/poly1305_verify_decrypt.c) state machine first receives the incoming stripped auth tag, then waits to compare it to the calculated tag that poly1305 produces based on the received ciphertext. Finally the [wait_to_verify](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/auth_tag/wait_to_verify.c) state machine and FIFO buffer output plaintext while waiting for the poly1305_mac computation to complete and plaintext contents to be verified. The output is-verified bit is presented as an [AXIS tuser](https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface#AXI-Stream) bit alongside the outgoing plaintext data stream.

## Pipelines and FSMs

Both the ChaCha20 and Poly1305 components make use of an auto-pipelined chunk of combinatorial logic in the form of a C function. The PipelineC `global_func_inst.h` header and `GLOBAL_PIPELINE_INST_W_VALID_ID` macro are used to instantiate pipelines, for ex.:

```c
#include "global_func_inst.h"
// poly1305_mac_compute :
//   global pipeline out of u320_t poly1305_mac_loop_body(poly1305_mac_loop_body_in_t) function
GLOBAL_PIPELINE_INST_W_VALID_ID(poly1305_mac_compute, u320_t, poly1305_mac_loop_body, poly1305_mac_loop_body_in_t)
```

Connected to those pipelines are state machines that implement iteration logic specific to each use case. The ChaCha20 `chacha20_loop_body` pipeline and `chacha20_fsm` state machine are instantiated and connected in [chacha20.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20/chacha20.c). The Poly1305 `poly1305_mac_loop_body` pipeline and `poly1305_mac_fsm` state machine are instantiated and connected in [poly1305_mac.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/poly1305/poly1305_mac.c).

### ChaCha20

#### Pipeline

The [chacha20_loop_body](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20/chacha20.h) pipeline is used by the [chacha20_fsm](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20/chacha20.h) which has a few functions:

<img alt="chacha20 dwidth pipeline diagram" src="https://github.com/user-attachments/assets/b2d70a72-95fb-4e6f-a7b5-a638c46235da" />

The ChaCha20 block size is `64 bytes | 512bits` wide. This is four times larger than the `stream(axis128_t)` AXIS bus that is used everywhere else in the design. For that reason AXIS data width converting components from [axi/axis.h](https://github.com/JulianKemmerer/PipelineC/blob/master/include/axi/axis.h) are used at the input and output. Because of this bus width conversion factor of 4, the 512bit wide pipeline only receives input / produces output every four cycles, operating at one fourth its maximum throughput. This is what enables the sharing of resources between encryptor and decryptor blocks discussed in later sections.

<img alt="chacha20 poly1305 key pipeline diagram" src="https://github.com/user-attachments/assets/9f7f51b5-69f3-4e45-b63e-008376458bf1" />

The ChaCha20 compute pipeline is also used to produce the `poly1305_key`. This is accomplished by muxing in zeros into the compute pipeline, and demuxing the output result as the key value. The input side and output side are decoupled and use AXIS tlast flowing through the pipeline to distinguish key data from message data. It is not required to wait for the `poly1305_key` output, the actual input data stream can begin flowing into pipeline after the initial key zeros input word.

#### FSM

The [chacha20_fsm](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20/chacha20.h) has primary inputs and outputs like:
* `stream(axis128_t)`: type input and output AXIS data streams
* `stream(axis512_t)`: 4x wider type input and output data streams for `to_pipeline`/`from_pipeline`
* `stream(poly1305_key_uint_t)`: type output for the `poly_key` that the ChaCha20 pipeline can also generate

```c
typedef struct chacha20_fsm_t{
  // Outputs
  uint1_t ready_for_axis_in;
  stream(poly1305_key_uint_t) poly_key;
  stream(axis128_t) axis;
  stream(chacha20_loop_body_in_t) to_pipeline;
  uint1_t ready_for_from_pipeline;
}chacha20_fsm_t;
chacha20_fsm_t chacha20_fsm(
  // Inputs
  uint8_t key[CHACHA20_KEY_SIZE],
  uint8_t nonce[CHACHA20_NONCE_SIZE],
  stream(axis128_t) axis_in,
  uint1_t ready_for_poly_key_out,
  uint1_t ready_for_axis_out,
  uint1_t to_pipeline_ready,
  stream(axis512_t) from_pipeline
)
```

As shown in above diagrams, the ChaCha20 pipeline has surrounding FSM logic on the input and output sides of the pipeline for toggling between Poly1305 key generation and normal handling of message data. This is reflected as the two states `POLY_KEY` and `PLAINTEXT`.

```c
typedef enum chacha20_state_t{
  POLY_KEY,
  PLAINTEXT
} chacha20_state_t;
```

Since the input and output sides of the ChaCha20 pipeline do not need to be connected (there is no recirculating/iterating/accumulation like Poly1305 requires) there is actually two independent FSMs inside of the single `chacha20_fsm` module, ex. has two separate `chacha20_state_t` registers `input_side_state` and `output_side_state`. The only link between the two FSMs is the pipeline itself. The AXIS `tlast` end of data flag flowing through the pipeline is used to know when message data has ended and following will be the next packet Poly1305 key.

Additionally, this implementation uses 4-to/from-1 data width conversion modules on both the input and output sides of the pipeline. These blocks are also contained within the `chacha20_fsm` module. The state machines tracking packet start and end bounds has special logic for handling the small extra buffering that these data width conversion modules insert.

### Poly1305

#### Pipeline

The [poly1305_mac_loop_body](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/poly1305/poly1305.h) pipeline is used by the [poly1305_mac_fsm](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/poly1305/poly1305.h) to 'accumulate' as needed:

<img alt="poly1305 iteration diagram" src="https://github.com/user-attachments/assets/8b3c3fa8-b2ea-4073-acc6-469101ac1a48" />

A new block of data can only be processed once the `a` value from the previous block has been computed. For this reason the `poly1305_mac_fsm` does not use the pipeline at full throughput. The state machine sends input into the pipeline and waits for the output some cycles later. For a pipeline of `latency=N cycles` this 'only one in flight' behavior causes overall `throughput of 1/N maximum rate`. 

Because of this reduced throughput use of the compute pipeline it is possible to share resources between encryptor and decryptor blocks. However, this reduced throughput is also the primary bottleneck of the design. Both of these points are addressed in later sections.

#### FSM

The [poly1305_mac_fsm](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/poly1305/poly1305.h) has primary inputs and outputs like:
* `stream(axis128_t)`: type input data stream
* `poly1305_mac_loop_body_in_t`: type connection to compute pipeline input
* `u320_t`: type connection from compute pipeline output
* `stream(poly1305_key_uint_t)`: type input for the `key` that the ChaCha20 pipeline generates
* `stream(poly1305_auth_tag_uint_t)`: type output of the final computed authentication tag

```c
typedef struct poly1305_mac_fsm_t{
    uint1_t ready_for_key;
    uint1_t ready_for_data_in;
    stream(poly1305_auth_tag_uint_t) auth_tag;
    poly1305_mac_loop_body_in_t to_compute;
    uint1_t to_compute_valid;
    uint1_t ready_for_from_compute;
}poly1305_mac_fsm_t;
poly1305_mac_fsm_t poly1305_mac_fsm(
    // Inputs
    stream(poly1305_key_uint_t) key,
    stream(axis128_t) data_in,
    uint1_t ready_for_auth_tag_out,
    u320_t from_compute,
    uint1_t from_compute_valid,
    uint1_t ready_for_to_compute
)
```

As shown in above diagrams, the Poly1305 state machine manages the accumulation of `a` by sending one iteration at a time through the pipeline. This is reflected in the `START_ITER` and `FINISH_ITER` states.

```c
typedef enum poly1305_state_t{
    IDLE,
    START_ITER,
    FINISH_ITER,
    A_PLUS_S,
    OUTPUT_AUTH_TAG
} poly1305_state_t;
```

The `IDLE` state first waits for the input `key` from ChaCha20. Then with `r`, `s`, and `a` variables initialized, it begins the loop of `START_ITER` and `FINISH_ITER`. `START_ITER` puts data into the compute pipeline. `FINISH_ITER` waits for output from the pipeline, then either repeating `START_ITER` for the next block, or doing last `A_PLUS_S` next. After all data blocks have been processed the last step to produce the authentication tag is a `uint320_t` addition `a += s` done in the `A_PLUS_S` state. Finally the `OUTPUT_AUTH_TAG` state is used for outputting the resulting tag.

## Shared Encrypt and Decrypt

As mentioned in above sections, both the ChaCha20 and Poly1305 pipelines are not used at their full throughput, with only some pipeline stages actively doing useful compute at a given time. Because of this, it is possible to interleave the data streams from both the encrypt and decrypt dataflows through shared pipelines. This creates a single `encrypt_decrypt_shared` design that can still operate at the same throughput as before for both data streams but uses half the pipelined compute resources.

The top level file for the shared design is [chacha20poly1305_encrypt_decrypt_shared.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20poly1305_encrypt_decrypt_shared.c). A modular set of `#include`'s of other files along with preprocessor macros like `CHACHA_EXCLUDES_PIPELINE` and `POLY_EXCLUDES_PIPELINE` configure the design to not instantiate individual pipelines inside each encrypt|decrypt specific dataflow.

Instead, inside the new files [chacha20_pipeline_shared.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20/chacha20_pipeline_shared.c) and [poly1305_pipeline_shared.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/poly1305/poly1305_pipeline_shared.c) single pipelines are wrapped with 2->1 input muxing, and 1->2 output demuxing. This shared round-robin mux-demux based interleaving is exposed via a set of global variable interface wires that is identical to the not shared case and is a drop in replacement.

# Simulation

The [pipelinec_build](https://github.com/chili-chips-ba/wireguard-fpga/tree/main/3.build/pipelinec_build) directory has `.sh` shell scripts for running simulations. They require the `PIPELINEC` environment variable to be set pointing to your local PipelineC repo [src/pipelinec](https://github.com/JulianKemmerer/PipelineC/blob/master/src/pipelinec) executable path. These simulations are done using PipelineC's `--sim` [support](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool) for launching basic single clock domain simulations of output VHDL using [--cocotb](https://www.cocotb.org/) and [--ghdl](https://ghdl.github.io/ghdl/). Each script specifies an output directory, simulation `--run` duration in cycles, and type of simulation. Autopipelining requires `vivado` to be installed.

Pre-autopipelining combinatorial logic `--comb` simulations:
* `build_sim_comb.sh` : encryption
* `build_sim_comb_dec.sh` : decryption
* `build_sim_comb_shared.sh` : shared encryption+decryption

Post-autopipelining simulations:
* `build_sim_pipe.sh` : encryption
* `build_sim_pipe_dec.sh` : decryption
* `build_sim_pipe_shared.sh` : shared encryption+decryption

Testbenches contain two pairs of `plaintext` and `ciphertext`. The encryption testbench drives plaintext bytes into the design and checks for the expected output ciphertext - decryption does the reverse. The generated cocotb testbench will always report a passing test. To determine if the simulation had any actual errors, look for `ERROR`s printed out at any point prior to the `Test <num> DONE!` messages.

Primary testbench files:
* Encryption: [encrypt_tb.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20poly1305/encrypt_tb.c)
* Decryption: [decrypt_tb.c](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/chacha20poly1305/decrypt_tb.c)

# Evaluation

To build the final output Verilog, more scripts are available in the [pipelinec_build](https://github.com/chili-chips-ba/wireguard-fpga/tree/main/3.build/pipelinec_build) directory:

* `build_verilog.sh` : encryption
* `build_verilog_decrypt.sh` : decryption
* `build_verilog_shared.sh` : shared encryption+decryption

These scripts first do PipelineC autopipelining that produces output VHDL, this requires `vivado` [to be installed](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool). Then a final conversion to Verilog is done via [GHDL+yosys](https://github.com/ghdl/ghdl-yosys-plugin).

## Results

### Autopipelining

Autopipelining ensures that the large combinatorial logic pure functions of ChaCha20 and Poly1305 math are pipelined to meet the required `80 MHz FMAX`.

* ChaCha20: `31 stage pipeline`
* Poly1305: `6 stage pipeline`

### Throughput

The Poly1305 pipeline (like rest of design) is `128bit | 16bytes wide`, `max throughput 10.24 Gbps`. The ChaCha20 pipeline operates at a bus width / block size four times that of the rest of the design: `512bit | 64bytes wide`, `max throughput 40.96 Gbps`.

In addition to auto-pipelining added latency, these pipelines are instantiated with surrounding input and output registers that add a few extra cycles of latency. Finally, Poly1305 iterations require an extra clock cycle for the 'turn-around' cycle of compute output being registered back into input. For those reasons the throughput dividing factor shown below is slightly longer than pipeline latency alone.

* Separate Encryption + Decryption Designs: 
  * ChaCha20 pipeline used at `1/4 max throughput = 10.24 Gbit per sec`
  * Poly1305 pipeline used 'one in flight' through pipeline for `1/7 max throughput = 1.46 Gbit per sec`
  * Bottleneck is Poly1305
* Shared Encryption + Decryption Pipelines Design: 
  * ChaCha20 pipeline used at `1/2 max throughput = 20.48 Gbit per sec` sharing that total throughput between encrypt and decrypt
  * Poly1305 pipeline used 'two in flight' sharing cycles between encrypt and decrypt streams that are both able to have `1/8 max throughput = 1.28 Gbit per sec` each. Extra latency / throughput reduction is from inefficient toggling round-robin sharing of pipeline inputs. Could improve with better arbitration logic.
  * Bottleneck is still Poly1305, shared design only saves resources, does not improve throughput overall.

### Area

* Encryption: 
```
FDRE     | 23363 |        Flop & Latch
LUT3     | 10902 |                 LUT
LUT2     |  5691 |                 LUT
CARRY4   |  3843 |          CarryLogic
LUT4     |  3164 |                 LUT
LUT5     |  2502 |                 LUT
LUT6     |  1925 |                 LUT
LUT1     |  1326 |                 LUT
SRLC32E  |   962 |  Distributed Memory
DSP48E1  |   150 |    Block Arithmetic
SRL16E   |    38 |  Distributed Memory
RAMB36E1 |     8 |        Block Memory
RAMB18E1 |     1 |        Block Memory
```
* Decryption: 
```
FDRE     | 23795 |        Flop & Latch
LUT3     | 10665 |                 LUT
LUT2     |  5671 |                 LUT
CARRY4   |  3854 |          CarryLogic
LUT4     |  3209 |                 LUT
LUT5     |  3064 |                 LUT
LUT6     |  1942 |                 LUT
LUT1     |  1328 |                 LUT
SRLC32E  |   962 |  Distributed Memory
DSP48E1  |   150 |    Block Arithmetic
SRL16E   |    38 |  Distributed Memory
RAMB36E1 |    10 |        Block Memory
RAMB18E1 |     2 |        Block Memory
MUXF7    |     1 |               MuxFx
```
* Shared Encryption + Decryption: 
```
FDRE     | 27951 |        Flop & Latch |
LUT3     | 13021 |                 LUT |
LUT5     |  5358 |                 LUT |
LUT2     |  5115 |                 LUT |
LUT4     |  4731 |                 LUT |
LUT6     |  4044 |                 LUT |
CARRY4   |  4022 |          CarryLogic |
LUT1     |  1899 |                 LUT |
SRLC32E  |   963 |  Distributed Memory |
DSP48E1  |   150 |    Block Arithmetic |
SRL16E   |    39 |  Distributed Memory |
RAMB36E1 |    10 |        Block Memory |
RAMB18E1 |     2 |        Block Memory |
```

## Poly1305 Throughput Bottleneck

As seen above, the way the Poly1305 computation 'accumulates' iteratively ultimately limits the throughput of the design. The limiting factor is how many cycles each iteration takes.

When pipelined, the `poly1305_mac_loop_body` combinatorial logic is spread across multiple cycles by inserting register stages to break the long path. This adds resources in the form of pipelining flip flops and also a small amount of additional LUTs for the 'uneven' breaking of some logic across stages. However, the pipeline is not fully utilized. As shown above this does allow sharing cycles of one pipeline between encryptor and decryptor dataflows which effectively doubles the throughput of the pipeline at any given time. But this interleaving does not increase the throughput for an individual encryption or decryption stream. Both are still limited to the Poly1305 iterative 'one in flight' throughput at max.

# Poly1305 Throughput Improvement: Multi Cycle Paths

Because we are not using the pipeline at full utilization - the opposite actually just 'one in flight', there is no requirement that the computation be implemented as a pipeline. Instead [multi-cycle paths](https://en.wikipedia.org/wiki/Static_timing_analysis#False_Path_Problem) (MCPs) are a better alternative. MCP constraints generated by PipelineC instruct the timing analysis tool to allow for multiple cycles of clock time for a signal to propagate from a source to destination flip flop. No additional retiming/pipelining registers are needed. The combinatorial logic does not need to be 'split' at any point. Because of this the total latency for an iteration of Poly1305 should be significantly reduced. The only downside of using MCPs is that sometimes smaller FPGA companies and/or open source offerings do not support such constraints.

The PipelineC `mcp.h` header and `GLOBAL_VALID_READY_MCP_INST` macro are used to instantiate multi-cycle path compute modules that have the same valid-ready style interface as the `GLOBAL_PIPELINE_INST_W_VALID_ID` pipeline instance macro used before, for ex.:

```c
#include "mcp.h"
// poly1305_mac_compute :
//   global MCP out of u320_t poly1305_mac_loop_body(poly1305_mac_loop_body_in_t) function, 4 cycles
GLOBAL_VALID_READY_MCP_INST(poly1305_mac_compute, u320_t, poly1305_mac_loop_body, poly1305_mac_loop_body_in_t, 4)
```

Through some PipelineC assisted synthesis runs, it was determined that the timing requirement for the multi-cycle-path (MCP) is `4 clock cycles`. After the Poly1305 compute four cycle MCP there is still an extra fifth clock cycle for the turn-around cycle of compute output being registered back into input. With this reduced latency per iteration, throughput is now `1/5 max throughput = 2.048 Gbit per sec`, nearly a 50% improvement over original pipelined version.

Not only is the latency through this path less than when pipelined, not needing registers for each pipelined stage also saves some resources: thousands of flip-flops (including dozens of shift-register primitives) and a few hundred LUTs are no longer present in the MCP version of the design.

Note: multi-cycle paths do not allow the same kind of pipelined interleaving of data for resource sharing. [(Unless you are riding the wave.)](https://www.youtube.com/watch?v=R2ak8KVo0F0) As such, using MCPs is separate from the shared encryptor/decryptor design discussed above, MCPs were not originally used in the shared design. Combining the two techniques is discussed in the next section.

# Shared Resources and Multi-Cycle Paths

The original version of the shared resources design treated the Poly1305 compute like the ChaCha20 one. It saved half of the resources by having just one instance of the pipeline that interleaves both encrypt and decrypt data streams. However, the Poly1305 per-stream throughput is notably lower when done via a long latency deep pipeline. The multi-cycle path version is the preferred choice for throughput. Luckily the Poly1305 compute is not the majority use of FPGA resources (ChaCha20 is) and it's a small cost (most in DSPs, not LUTs) to require two separate instances. Perhaps when scaling the design further it will become critical to save DSP resources and a single interleaved Poly1305 pipeline will be required, see later sections.

The latest version of the shared design now only shares resources in regards to the ChaCh20 pipeline. There are two independent Poly1305 MCPs in the design, one for encrypt, the other for decrypt.

Autopipelining results (unchanged):
* ChaCha20: `31 stage pipeline`
* Poly1305: `4 cycle MCP`

Throughput results (Poly1305 bottleneck, MCP limited):
* ChaCha20: `1/4 max throughput = 10.24 Gbit per sec` for both encryption and decryption streams
* Poly1305: `1/5 max throughput = 2.048 Gbit per sec` for both encryption and decryption streams

Area results (sharing big ChaCha20 pipeline):
```
FDRE     | 26239 |        Flop & Latch
LUT3     | 12464 |                 LUT
LUT2     |  7267 |                 LUT
LUT5     |  6243 |                 LUT
CARRY4   |  4979 |          CarryLogic
LUT4     |  4912 |                 LUT
LUT6     |  4076 |                 LUT
LUT1     |  2280 |                 LUT
SRLC32E  |   963 |  Distributed Memory
DSP48E1  |   300 |    Block Arithmetic
MUXF7    |    30 |               MuxFx
RAMB36E1 |    10 |        Block Memory
RAMB18E1 |     2 |        Block Memory
```


# Future Work

Opportunities exists to improve the overall ChaCha20-Poly1305 encryptor and decryptor designs. Some changes will improve throughput, others resource usage - and some both:

## Poly1305 Combinatorial Logic Optimization

The [poly1305_mac_loop_body](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/poly1305/poly1305.h) function was mostly directly copied from the software C implementation. For example, software style bit manipulation is present in the hardware too:
```
// Set the high bit (2^128)
n.limbs[2] |= 0x1;
```
The PipelineC tool does not currently optimize away these bit manipulations and renders output HDL that does ANDs/ORs with some constant inputs. Some synthesis tools do not seem optimize away these operations and as such the current design may be using LUTs unnecessarily. Instead there are built in [bit manipulation functions](https://github.com/JulianKemmerer/PipelineC/wiki/Automatically-Generated-Functionality#bitmanip) specific to PipelineC that should be used. 

The [poly1305_mac_loop_body](https://github.com/chili-chips-ba/wireguard-fpga/blob/main/3.build/pipelinec_build/src/poly1305/poly1305.h) function makes use of a few arithmetic operations. For example `320bit unsigned add and multiply` functions: `uint320_add` and `uint320_mul`. Currently `uint320_add` uses the PipelineC built in `+` operator on two 320b arguments. This is in contrast to the `uint320_mul` implementation which is more directly copied from software: working on 64b limb chunks of the 320b value to implement a 'schoolbook multiplication algorithm' that can likely be further optimized.

However, it is unlikely that these small optimizations alone would be enough for the logic depth reduction required: The goal would be to decrease the multi-cycle path length from `4 cycles` down to `3 or less cycles`. With a clock rate of 80MHz that is `12.5ns per clock`. That is, through likely a series of several different optimizations, trying to get the `combinatorial depth of the function decreased by ~25%`, ~12.5ns or more.

Similar optimizations might be able to decrease the depth of the ChaCha20 function as well, but are less important since those don't result in a throughput increase due to how the ChaCha20 pipeline is used.

## Alternative Loop Structures

PipelineC is not yet capable of doing time-space trade offs (ex. with fancier pragmas familiar to other HLS tools). The width and depth of datapaths are described directly by the C code. As such, changing the implementation of the functions will result in different hardware.

ChaCha20 is what is primarily discussed below, but points made can also apply to Poly1305 computation restructuring too.

### Block Sizes / Datapath Width

The ChaCha20 `chacha20_loop_body` function, like the software implementation, operates on `64 byte blocks`. If it is possible for ChaCha20 to work with a smaller block size, and/or the software to be written to operate on smaller size chunks iteratively then the datapath width of the pipeline can be reduced. Currently the 64 byte block per cycle size results in a throughput that is four times larger than is needed (2x too large for shared design).

### Number of Iterations / Datapath Depth

The ChaCha20 `chacha20_loop_body` function consists of a repeated sequence of `chacha20_block_step` steps which themselves consists of repeated `quarter_round` rounds. Concatenating all of the block steps in one combinatorial `chacha20_loop_body` function makes for a deep datapath to be pipelined. Because there is a throughput excess as discussed above, the ChaCha20 pipeline could be reduced in depth, doing only some of the repetition steps required. Data blocks could be sent through a reduced-depth pipeline multiple times instead of requiring one trip through a long pipeline, saving resources.

## Packet Level Parallelism / More Streams

The primary performance gap for this project is in regard to single packet throughput, and the limit imposed by the Poly1305 MAC accumulation feedback loop. The design is currently limited to processing a single packet at ~2Gbit per sec. The project development platform with four 1G Ethernet ports requires 4Gbps total throughput. Internally the 128b AXIS bus at 80MHz supports up to 10G max throughput. Meaning that to reach that maximum ~5 instances of the Poly1305 compute must be processing in parallel. One way of achieving this in the current design is to take the primary 10Gbit per sec datapath and split that 1->5 demuxed round robin by packet into five FIFOs/streams. The streams can then be processed in parallel and by-packet reassembled 5->1 muxed into a single stream. The parallel compute can be accomplished by multiple instances of the MCP or by interleaving multiple streams through a single pipeline.

Wanting to scale the design beyond the 10Gbit per second limit of this project, for ex. to 100G, we are then limited by the ChaCha20 pipeline operating at 40Gbit per second 512bit wide 80MHz. Similar to above, multiple compute units can be instantiated and packets spread round robin across them in parallel. Because the ChaCha20 pipeline currently has a 4x throughput excess, each ChaCha20 pipeline can act like four individual 10G stream units. For example, to reach 100G three of the original 40G ChaCha20 units are required. Four streams per ChaCha20 pipeline means 3*4=`12 parallel 10G streams` could be processed in this way.

## Clock Rate Changes

The current design uses a single 80MHz clock. In addition to changing datapath width and depth characteristics as discussed above, different portions of the datapath could be run at different clock rates. PipelineC makes this particularly easy to do: 1) automatic pipelining means the only real limit to design FMAX comes from not-autopipelined things like state machines and MCPs, 2) clock domain crossings are checked and FIFOs are ready to use with drop-in valid-ready handshaking signals.

Running the pipelines at lower clock rates could simplify the design: a lower rate would mean fewer cycles for the Poly1305 MCP, potentially not requiring an MCP at ~20MHz or less. Running the ChaCha20 pipeline slower could be used to match the throughput of the 4x wider per block pipeline to the reset of the design operating with a smaller datapath width (and then wouldn't need to do any interleaving to fully utilize pipeline). These situations using a slower clock might save some power consumption and aren't particularly interesting in regards to throughput performance.

Raising clock rates is where more throughput increasing design possibilities are present. The Xilinx Artix 7 platform has an absolute device FMAX (~1 LUT path depth) of above 300MHz. It should be possible to double or even triple the current 80MHz clock rate being used.

## Control Register Values

Note that the additional control register based input fields required for encryption and decryption: `key`, `nonce`, and `aad` have not been specified in terms of how often / when they change in relation to the packets in the data stream. Ex. If every packet requires new values for those fields then a more complex way of queueing and handling multiple packets in flight and their CSR parameters must be implemented.

## Organizational

These changes are purely organizational to make the code more maintainable and reusable:

### Combine Decryption Poly1305 FSMs

The decryptor specific `poly1305_verify` and `wait_to_verify` FIFO+FSM can be combined into one block/module. It is unlikely either module would ever be used alone. Comparing the auth tag and waiting for that comparison to complete are simple and related enough they don't need separate modules.

### Fewer Files

Shared `de|encrypt_shared.c` and original `chacha20poly1305_de|encrypt.c` files can likely be combined to reduce duplicated code.
