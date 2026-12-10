---
title: "MiniMax MFlashKV: Putting Long-Context KV History on SSD"
date: 2026-12-10
permalink: /posts/minimax-mflashkv-ssd-kv-prefetch/en/
lang: en
translations:
  zh: /posts/minimax-mflashkv-ssd-kv-prefetch/
  en: /posts/minimax-mflashkv-ssd-kv-prefetch/en/
author_profile: false
read_time: true
excerpt: "A code-led tour of MFlashKV: how the model selects blocks early, how the GPU reads them from SSD, and what the key files in the open-source repository do."
tags:
  - AI Infrastructure
  - LLM Inference
  - Storage
---

An agent may finish writing code and then wait several minutes while a sandbox runs it. When the result comes back, the model still needs the earlier conversation and tool outputs to continue. To do that, the model keeps an intermediate state. As concurrent sessions grow, these states consume more GPU memory, or high-bandwidth memory (HBM). Once that memory fills, a serving system may discard some state and spend GPU time recomputing it later.

MiniMax MFlashKV moves this state to a larger NVMe SSD and reads it back when the model needs it. The challenge is that SSDs are much slower than GPU memory. Making this work depends on two things: the model must know early which parts of the history it will need, and the I/O engine must read them while the GPU is doing other work. We will follow one read from start to finish, then trace it through the paper and the key files in the repository.

## A single read from start to finish

As a model processes text, each layer produces keys and values, or KV. These intermediate states make up the KV cache. The model can reuse them when generating more text instead of processing the entire history again. The basic unit the model processes is a token, which you can think of as a short piece of text.

MFlashKV is designed for sparse attention: each layer selects only part of a long history for its computation. A read follows this pipeline:

```text
The model selects the history blocks it will need
                     ↓
The caller puts block IDs and GPU destination addresses in requests
                     ↓
The GPU submits SSD reads ─── The SSD reads while the GPU does other work
                     ↓
The GPU waits for completion and gives successful reads to attention
```

These steps belong to different parts of the system. The model described in the paper selects the blocks. The MFlashKV engine in the open-source repository moves the data. The inference service passes the selection to the engine and schedules work that can overlap with the reads. The public repository is not a complete model-serving system; it implements the block I/O path in the middle. Keeping that boundary in mind makes it easier to understand why the code does not contain a model or attention operators.

## Find a request in the smallest example

The easiest place to follow a request is [`examples/cuda/read.cc`](https://github.com/MiniMax-AI/MFlashKV/blob/main/examples/cuda/read.cc). It connects the steps for one read: open an SSD connection, prepare a GPU buffer, submit the read, check its result, and save the returned data to a file. The connection and buffer setup live in [`common.hpp`](https://github.com/MiniMax-AI/MFlashKV/blob/main/examples/cuda/common.hpp) in the same directory. Reading these two files first shows the full path from request setup to completion.

In `common.hpp`, the example allocates a 4 KiB buffer on the GPU, then combines a block ID, the buffer address, and a result status into an `IoRequest`. It puts that request into an `IoBatch`. The names sound abstract, but their jobs are simple: an `IoRequest` says “which block should I read, and where should I put it?” An `IoBatch` groups requests for one SSD queue. The data structures are defined in [`include/mflashkv/batch.hpp`](https://github.com/MiniMax-AI/MFlashKV/blob/main/include/mflashkv/batch.hpp).

The request can be sketched like this (with the real types and some fields omitted):

```cpp
IoRequest request{
    block_id,       // SSD block to read
    gpu_address,    // destination buffer on the GPU
    lkey            // NIC access key; zero for a local read
};
```

This is a simplified illustration, not a copy of the repository example.

For a remote transfer, `lkey` is a key that lets the network interface card (NIC) verify that it can access this GPU memory. A local SSD read does not need one. An `IoRequest` describes a location; it does not contain the KV data itself. Once a read completes, a result array tells the caller whether each request succeeded, failed, or is still pending.

The example passes its `IoBatch` to the CUDA API. The public interface is in [`include/mflashkv/cuda.hpp`](https://github.com/MiniMax-AI/MFlashKV/blob/main/include/mflashkv/cuda.hpp). The key calls in `read.cc` are `submit_batches` followed by `finish_batches`. Understanding their order matters more than reading the whole repository at once.

## `submit` and `finish` hide reads behind computation

If the GPU waits as soon as it submits an SSD read, it still spends the whole read latency idle. MFlashKV splits the work into two calls: start the reads, then confirm that they have finished. The gap gives the model time to do computation that does not depend on those KV blocks. Here is a simplified sketch of that order:

```cpp
submit_batches(batches, batch_count, stream, Operation::Read);
launch_independent_layer<<<grid, block, 0, stream>>>(...);
finish_batches(batches, batch_count, stream);
```

A `stream` is a queue of GPU tasks that execute in order. The GPU submits the reads, does independent work, and only then waits for the results. The actual API declarations are in [`cuda.hpp`](https://github.com/MiniMax-AI/MFlashKV/blob/main/include/mflashkv/cuda.hpp); [`DESIGN.md`](https://github.com/MiniMax-AI/MFlashKV/blob/main/DESIGN.md) summarizes this two-stage contract.

An SSD queue can accept only a limited number of requests at once. Think of an NVMe queue as the device’s inbox: the GPU puts commands in a submission queue, and the SSD reports completed work in a completion queue. MFlashKV cannot put an unlimited number of requests in the queue at once. In [`src/cuda/batch_kernels.cu`](https://github.com/MiniMax-AI/MFlashKV/blob/main/src/cuda/batch_kernels.cu), `issue_link` submits the first wave based on the queue capacity. `finish_link` waits for that wave to complete before submitting the next one. The GPU handles this scheduling, so the CPU does not have to step in for every block read.

The two-stage API does not make the SSD itself faster. If there is not enough independent computation between the calls, or there are too many blocks to read, the GPU will still wait at `finish_batches`. The next step is to see how a request reaches the SSD and how the data gets back.

## The GPU reaches the SSD through a local queue or a NIC

The repository provides two CUDA data paths: local and remote. For a local read, the GPU operates an NVMe queue on the same machine. That path is in [`src/cuda/local.cuh`](https://github.com/MiniMax-AI/MFlashKV/blob/main/src/cuda/local.cuh). The SSD first writes data into a staging area prepared by the target, a kernel module on the SSD host that takes control of the device and provides its queues. The GPU then moves the data into the buffer named by the request. Depending on configuration, the staging area can live in host memory or GPU memory.

A remote read sends the request to a different machine that has the SSD. The GPU submits an RDMA operation to the NIC over RoCE. RoCE carries RDMA over Ethernet; RDMA lets the NIC move data between registered memory regions without the CPU forwarding each transfer.

For a remote read, the GPU first writes an NVMe read command into a queue on the SSD host and notifies the SSD that a command is ready. The SSD writes the 4 KiB page into a staging area on that host. The requesting GPU then uses its NIC to read the page into its own buffer. Most of the queue and transport details are in [`src/cuda/rdma.cuh`](https://github.com/MiniMax-AI/MFlashKV/blob/main/src/cuda/rdma.cuh). Its `publish_nvme_sq` function makes sure the command is visible to the SSD before notifying it that work is ready.

On the SSD host, the target module [`target/mflashkv_target.c`](https://github.com/MiniMax-AI/MFlashKV/blob/main/target/mflashkv_target.c) takes control of the NVMe controller, creates queues, and manages the staging area. [`target/target_ctl.c`](https://github.com/MiniMax-AI/MFlashKV/blob/main/target/target_ctl.c) is the utility for preparing and shutting down those queues. The CPU still handles connections, memory registration, and cleanup; it just does not forward every read request on the hot path.

This is not software that runs with any ordinary SSD plugged in. The target needs exclusive access to the selected NVMe controller, so Linux unbinds its normal NVMe driver. The remote CUDA path also requires a supported NVIDIA GPU, a RoCE NIC, and DOCA GPUNetIO. The repository includes backends for other accelerator platforms as well. See the [build requirements](https://github.com/MiniMax-AI/MFlashKV#build) and [target device notes](https://github.com/MiniMax-AI/MFlashKV/blob/main/target/README.md).

## The paper explains how the model selects blocks early

The repository code we have followed only reads the block IDs supplied by its caller. The logic that decides which blocks to read is described in the paper’s model, not in the MFlashKV I/O repository.

MiniMax Sparse Attention 2 (MSA2) runs each layer’s block selector two layers before the corresponding attention computation. For example, the KV blocks needed by layer ℓ are selected early using the intermediate state from layer ℓ−2. The model then has two layers of computation in which to submit SSD reads. The challenge is to make sure that blocks selected from this earlier state match what the later attention layer actually needs. The paper addresses this by continuing to train the model for early selection. [MFlashKV paper](https://arxiv.org/abs/2612.09588)

On the RULER-32K multi-key retrieval benchmark, the paper reports that selecting blocks two layers early without adaptation lowered accuracy from 81.8% to 70.2%. Continued training brought the measured tasks back close to the original model’s performance. This shows that early prediction is part of the system design; the I/O engine alone cannot solve it.

The paper also aligns each read with the data layout. KV is stored in FP8, an 8-bit representation for each value. Each block contains 16 tokens and is exactly 4 KiB, the size of one SSD page read. The index used to select blocks is smaller. The paper compresses it with a learned operation called Softmax Pool and stores it in FP4, a 4-bit representation for each value. The full KV history lives on SSD, while GPU memory holds the index, a small set of permanently retained blocks, and hot KV. A cache planner shared across layers decides which blocks stay on the GPU and which must be fetched from SSD. These model and cache-planning details come from the paper; the public code mainly covers the lower-level reads and writes.

## Performance depends on lookahead, batching, and the workload

The paper measures a median latency of 32.3 microseconds for a single local 4 KiB read and 65.6 microseconds for a remote read. A remote batch of 64 blocks has a median latency of 137 microseconds. Reading 16 blocks one at a time takes a median of 802 microseconds, close to the roughly 812 microseconds measured for one decode layer. Batching and overlapping reads with computation are what keep SSD access from noticeably slowing generation.

In a replay of MiniMax-M4 agent sessions, MFlashKV reaches 38.5K output tokens per second at 768 concurrent sessions, compared with 38.8K for the GPU-memory-only baseline. At 1,152 concurrent sessions, the paper reports that the baseline falls to 2.1K tokens per second because evicted KV history has to be recomputed. MFlashKV reaches 47.6K tokens per second, with SSD wait accounting for 0.8% of decode time. These results come from a particular model, cluster, and session trace; other services should not assume they will see the same numbers. [Evaluation in the paper](https://arxiv.org/html/2612.09588)

Janus is another project that directly studies sparse KV reads from SSD. It keeps the original model, predicts which blocks will be accessed, and reads missed blocks later as a correction. It also studies historical KV reads during appended input in multi-turn agent requests, and how background writes can contend with foreground reads for SSD bandwidth. The difference is how the early read list is produced: MFlashKV adapts the model to select blocks early, while Janus keeps the model unchanged and combines prediction with correction. [Janus paper](https://arxiv.org/abs/2609.36938)

Evaluating this kind of system therefore takes more than measuring one SSD read. It also means measuring how long it takes to restore context after a tool returns, the time to the first token after new input is appended, and whether background writes interfere with foreground reads. MFlashKV’s core design is one continuous path: the model says early what it will need, the GPU batches requests and overlaps them with computation, and the target lets an accelerator drive the SSD queues. The repository implements how to move the data; the paper explains why deciding when to read and what to read requires joint model and storage design.

## References

- [MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving](https://arxiv.org/abs/2612.09588)
- [MiniMax-AI/MFlashKV source repository](https://github.com/MiniMax-AI/MFlashKV)
- [Janus: Efficient Agentic LLM Serving over SSD-based Sparse KV Storage](https://arxiv.org/abs/2609.36938)
- [MiniMax: MFlashKV open-source announcement](https://www.minimax.io/blog/mflashkv-open)
