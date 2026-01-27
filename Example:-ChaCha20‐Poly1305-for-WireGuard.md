**WORK IN PROGRESS**


https://github.com/chili-chips-ba/wireguard-fpga

https://en.wikipedia.org/wiki/WireGuard#Protocol

https://en.wikipedia.org/wiki/ChaCha20-Poly1305


***

This page describes using PipelineC to implement the [ChaCha20‐Poly1305](https://en.wikipedia.org/wiki/ChaCha20-Poly1305) encryption and decryption blocks that are used as part of the [Chili.CHIPS](https://www.chili-chips.xyz/) [open-source, FPGA-based implementation of WireGuard](https://github.com/chili-chips-ba/wireguard-fpga).

I want to extend a big thank you to [Discord](https://discord.gg/9sWgH8gARY) user `Dutra_CGI` as well as Nikola and the rest of the Chili.CHIPS team. Really appreciated all your help in making this implementation work and enjoyed working together.

![chilichips wireguard fpga top level diagram](https://github.com/chili-chips-ba/wireguard-fpga/raw/main/0.doc/Wireguard/wireguard-fpga-muxed-Architecture-HW-SW-Partitioning.webp)

# Software Reference

TODO C code start, much of pure math funcs used with little/no modification

needed actual hardware design for state machines connecting pure math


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







