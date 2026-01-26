**WORK IN PROGRESS**


https://github.com/chili-chips-ba/wireguard-fpga

https://en.wikipedia.org/wiki/WireGuard#Protocol

https://en.wikipedia.org/wiki/ChaCha20-Poly1305


***

This page describes using PipelineC to implement the [ChaCha20‐Poly1305](https://en.wikipedia.org/wiki/ChaCha20-Poly1305) encryption and decryption blocks that were used as part of the [Chili.CHIPS](https://www.chili-chips.xyz/) [open-source, FPGA-based implementation of WireGuard](https://github.com/chili-chips-ba/wireguard-fpga).

TODO thank Nikola and Dutra

![chilichips wireguard fpga top level diagram](https://github.com/chili-chips-ba/wireguard-fpga/raw/main/0.doc/Wireguard/wireguard-fpga-muxed-Architecture-HW-SW-Partitioning.webp)


# Design

TODO top level IO streams and CSR inputs
TODO diagrams
TODO pipelines fsms
TODO main file and data flow file modular to support designs that share encrypt components

## Pipelines

TODO chacha and poly

## Control FSMs


## Encryptor

## Decryptor

## Shared Encrypt and Decrypt

## Poly1305 Throughput Bottleneck

TODO diagram

# Simulation

TODO testbenches


# Poly1305 Throughput Improvement

Shared pipeline could interleave N slower streams

But MCP is lowest latency turn around for faster iterations and higher throughput







