---
title: "MiniMax MFlashKV：把长上下文 KV 历史放进 SSD"
date: 2026-12-10
permalink: /posts/minimax-mflashkv-ssd-kv-prefetch/
lang: zh-CN
translations:
  zh: /posts/minimax-mflashkv-ssd-kv-prefetch/
  en: /posts/minimax-mflashkv-ssd-kv-prefetch/en/
author_profile: false
read_time: true
excerpt: "沿着一次 KV 读取拆解 MFlashKV：模型如何提前选块，GPU 如何批量读取 SSD，以及开源仓库中各个关键文件负责什么。"
tags:
  - AI Infrastructure
  - LLM Inference
  - Storage
---

一个 Agent 写完代码后，可能要等沙箱运行几分钟，再把运行结果交给模型继续分析。下一轮推理仍然要用到之前的对话和工具结果。模型为了继续计算，会保存一份中间状态；并发会话越多，这些状态占用的 GPU 显存（也称高带宽显存，HBM）也越多。显存装不下时，服务通常只能丢掉一部分状态，之后再花 GPU 时间重算。

MiniMax 的 MFlashKV 试着把这份状态放进容量更大的 NVMe SSD，并在模型需要时读回来。难点是 SSD 比 GPU 显存慢很多。它能工作，依赖两件事：模型尽早知道接下来要读哪些历史块，底层 I/O 引擎则把读取放到 GPU 正在做其他计算时。下面先看一次读取，再顺着这条路径拆解论文和仓库里的关键代码。

## 先看一次读取发生了什么

模型处理文本时，会在每一层产生键和值（Key 和 Value，简称 KV）。这些中间状态组成 KV Cache。模型继续生成时可以复用它们，不必重新处理全部历史。模型内部处理文本的基本单位叫 token，可以先把它理解成一小段文字。

MFlashKV 面向稀疏注意力：每一层只从很长的历史中挑一部分 KV 来计算。一次读取可以先想成下面这条流水线：

```text
模型选出后面要用的历史块
            ↓
调用方把块编号和 GPU 目标地址写进请求
            ↓
GPU 提交 SSD 读取 ─── SSD 取数时，GPU 继续做其他计算
            ↓
GPU 等待读取完成，把成功的 KV 交给注意力计算
```

这几步分属不同部分：论文里的模型负责选块；开源仓库里的 MFlashKV 引擎负责搬运数据；推理服务负责把选块结果交给引擎，并安排哪些计算可以与读取重叠。公开仓库不是完整的模型推理服务，它主要实现中间这段块读写路径。先记住这个边界，读到代码里没有模型或注意力算子时就不会迷路。

## 从最小示例找到一条请求

仓库里最容易跟读的入口是 [`examples/cuda/read.cc`](https://github.com/MiniMax-AI/MFlashKV/blob/main/examples/cuda/read.cc)。它把一次读取串起来：打开 SSD 连接，准备一块 GPU 缓冲区，提交读取，检查结果，再把读回的数据保存到文件。连接和缓冲区的初始化细节放在同目录的 [`common.hpp`](https://github.com/MiniMax-AI/MFlashKV/blob/main/examples/cuda/common.hpp) 里。先读这两个文件，就能看到一次请求从准备到完成的全貌。

在 `common.hpp` 中，示例先为 GPU 分配一页 4 KiB 缓冲区，然后把块编号、缓冲区地址和结果状态组装成一条 `IoRequest`，再装进 `IoBatch`。这两个名字看起来抽象，作用很简单：`IoRequest` 是“读哪个块、放到哪儿”的单条说明；`IoBatch` 是交给一条 SSD 队列的一组说明。数据结构定义在 [`include/mflashkv/batch.hpp`](https://github.com/MiniMax-AI/MFlashKV/blob/main/include/mflashkv/batch.hpp)。

可以把请求缩写成这样理解（省略了真实结构中的类型和字段）：

```cpp
IoRequest request{
    block_id,       // 要读的 SSD 块编号
    gpu_address,    // GPU 上接收数据的缓冲区
    lkey            // 网卡访问这段内存的凭证；本机读取时为 0
};
```

这是帮助理解字段含义的简化写法，不是仓库示例的原样拷贝。

`lkey` 是跨机传输时网卡用来确认“这段 GPU 内存允许访问”的凭证；本机 SSD 路径不需要它。`IoRequest` 只描述位置，不包含 KV 内容本身。读取完成后，结果数组会告诉调用方每个请求是成功、失败还是尚未完成。

示例代码把 `IoBatch` 交给 CUDA API。公开接口在 [`include/mflashkv/cuda.hpp`](https://github.com/MiniMax-AI/MFlashKV/blob/main/include/mflashkv/cuda.hpp)，示例里的核心调用则在 `read.cc`：先 `submit_batches`，再 `finish_batches`。理解这两个调用的先后，比先通读整个仓库更重要。

## `submit` 和 `finish` 把读盘时间藏在计算后面

SSD 读取如果一发出就立刻等待，GPU 还是会空等数据。MFlashKV 把一次读取分成“开始读”和“确认读完”两步，中间留给模型做不依赖这批 KV 的计算。下面是表达这个顺序的简化示例：

```cpp
submit_batches(batches, batch_count, stream, Operation::Read);
launch_independent_layer<<<grid, block, 0, stream>>>(...);
finish_batches(batches, batch_count, stream);
```

`stream` 是 GPU 上按顺序排队执行任务的队列。于是 GPU 先发出读取，再做独立计算，最后才等待读取结果。真实的 API 声明可以在 [`cuda.hpp`](https://github.com/MiniMax-AI/MFlashKV/blob/main/include/mflashkv/cuda.hpp) 找到；[`DESIGN.md`](https://github.com/MiniMax-AI/MFlashKV/blob/main/DESIGN.md) 用几句话概括了这套“两阶段”约定。

SSD 队列一次能接收的请求有限。一条 NVMe 队列可以粗略理解成设备的收件箱：GPU 把命令放进提交队列，SSD 完成后把结果写入完成队列。MFlashKV 不会一次把任意多请求全塞进去。[`src/cuda/batch_kernels.cu`](https://github.com/MiniMax-AI/MFlashKV/blob/main/src/cuda/batch_kernels.cu) 里的 `issue_link` 先按队列容量提交第一波；`finish_link` 等这一波完成后，再发下一波。这个调度在 GPU 上执行，不需要 CPU 每读一个块都介入一次。

但两阶段调用本身不会让 SSD 变快。如果中间没有足够的独立计算，或者读取块数太多，GPU 到 `finish_batches` 时仍会等数据。因此，下一步要弄清楚：这条请求最终怎样到 SSD，又怎样回来。

## GPU 通过本机队列或网卡访问 SSD

仓库提供本机和跨机两种 CUDA 数据路径。本机路径由 GPU 直接操作同一台主机上的 NVMe 队列，对应 [`src/cuda/local.cuh`](https://github.com/MiniMax-AI/MFlashKV/blob/main/src/cuda/local.cuh)：SSD 先把数据写入 target（SSD 主机端接管设备并提供队列的内核模块）准备的暂存区，GPU 再把数据放进请求指定的缓冲区。暂存区可以按配置放在主机内存或 GPU 显存中。跨机路径需要把请求送到装有 SSD 的另一台主机：GPU 通过 RoCE 网络向网卡提交 RDMA 操作。RoCE 是在以太网上使用 RDMA 的方式；RDMA 让网卡在已登记的内存之间传数据，避免 CPU 逐条搬运。

跨机读取时，GPU 先把 NVMe 读命令写进 SSD 主机的队列，再通知 SSD 有新命令。SSD 把 4 KiB 页面写进主机侧暂存区，发起请求的 GPU 随后通过网卡把这页数据读回自己的缓冲区。这个队列和传输细节主要在 [`src/cuda/rdma.cuh`](https://github.com/MiniMax-AI/MFlashKV/blob/main/src/cuda/rdma.cuh)；其中 `publish_nvme_sq` 会确保命令内容先对 SSD 可见，再发出队列通知。

SSD 主机上的 target 模块 [`target/mflashkv_target.c`](https://github.com/MiniMax-AI/MFlashKV/blob/main/target/mflashkv_target.c) 负责接管 NVMe 控制器、建立队列并管理暂存区；[`target/target_ctl.c`](https://github.com/MiniMax-AI/MFlashKV/blob/main/target/target_ctl.c) 是操作这些队列的管理程序。CPU 仍要做连接、内存登记和资源清理，只是不需要在每次读取时替 GPU 转发请求。

这不是插上普通 SSD 就能运行的软件。target 要独占所选 NVMe 控制器，Linux 原有 NVMe 驱动会解绑；跨机 CUDA 路径还要求受支持的 NVIDIA GPU、RoCE 网卡和 DOCA GPUNetIO。仓库还提供其他加速器平台的后端；具体依赖见[项目构建说明](https://github.com/MiniMax-AI/MFlashKV#build)和[target 设备说明](https://github.com/MiniMax-AI/MFlashKV/blob/main/target/README.md)。

## 论文解释模型如何提前选块

刚才的仓库代码只会读取调用方给出的块编号。真正决定“读哪些块”的逻辑在论文描述的模型中，而不是 MFlashKV I/O 仓库里。

MiniMax 的 MSA2（MiniMax Sparse Attention 2）让每一层的选块器比对应注意力计算早两层运行。举例说，第 ℓ 层需要的 KV 块由第 ℓ−2 层的中间状态提前选出。模型于是有两层计算时间来发出 SSD 请求。难点是早期状态选出的块要与后续注意力真正需要的块一致；论文通过继续训练模型来适配这种提前选择。[MFlashKV 论文](https://arxiv.org/abs/2612.09588)

论文给出的 RULER-32K 多关键信息检索结果显示，未经适配的两层提前选择让准确率从 81.8% 降到 70.2%；继续训练后，论文测得的任务表现恢复到接近原水平。这个结果说明模型的提前预测能力是系统设计的一部分，不是 I/O 引擎单独就能解决的问题。

论文也把每次读取的大小与数据布局对齐：KV 用 FP8（每个数值 8 位）保存，每块含 16 个 token，正好 4 KiB，也就是一次 SSD 页面读取。用于选择块的索引更小，论文用一种可学习的压缩操作 Softmax Pool 缩短索引，并以 FP4（每个数值 4 位）保存。完整 KV 历史位于 SSD；GPU 显存留给索引、少量固定保留块和热点 KV。跨层缓存规划器据此决定哪些块留在 GPU，哪些需要从 SSD 取回。这些模型和缓存规划细节来自论文，公开代码主要覆盖底层读写。

## 性能来自提前量、批量读取和具体工作负载

论文测得单块 4 KiB 本机读取的中位延迟为 32.3 微秒，跨节点读取为 65.6 微秒；跨机一次读取 64 块的中位延迟为 137 微秒。16 块逐个串行读取时，中位延迟达到 802 微秒，接近论文测得的约 812 微秒解码层计算时间。批量提交和计算重叠，是读取历史 KV 不明显拖慢生成的关键。

在 MiniMax-M4 的 Agent 会话回放中，768 个并发会话时，MFlashKV 吞吐为每秒 38.5K 个输出 token，GPU 显存对照组为每秒 38.8K；并发增加到 1,152 后，论文报告显存方案因历史 KV 被逐出后需要重算，吞吐降到每秒 2.1K，MFlashKV 为每秒 47.6K，等待 SSD 读取的解码时间占比为 0.8%。这些数字来自特定模型、集群和会话轨迹，不代表其他服务能得到相同结果。[论文评测](https://arxiv.org/html/2612.09588)

Janus 是另一项直接研究 SSD 稀疏 KV 读取的工作。它不继续训练模型，而是提前预测访问块，预测遗漏时再补读；它也分析了 Agent 多轮请求中追加输入时的历史读取，以及后台写入对 SSD 读取带宽的影响。MFlashKV 与 Janus 的差别可以归结为：一个通过模型适配提前得到准确的块清单，一个保留原模型并用预测加纠错。[Janus 论文](https://arxiv.org/abs/2609.36938)

因此，评估这类系统不能只测 SSD 的单次延迟。还需要看工具返回后恢复上下文要多久、追加输入后的首 token 延迟，以及后台写入是否挤占前台读取。MFlashKV 的关键设计可以概括为一条连续路径：模型提前说出要读什么，GPU 把请求合批并与计算重叠，target 让 SSD 队列可由加速器直接驱动。仓库把“怎样搬运”具体实现出来，论文则解释“何时搬、搬哪些”为什么需要模型和存储共同设计。

## 参考资料

- [MFlashKV 论文：LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving](https://arxiv.org/abs/2612.09588)
- [MiniMax-AI/MFlashKV 源码仓库](https://github.com/MiniMax-AI/MFlashKV)
- [Janus：Efficient Agentic LLM Serving over SSD-based Sparse KV Storage](https://arxiv.org/abs/2609.36938)
- [MiniMax：MFlashKV 开源介绍](https://www.minimax.io/blog/mflashkv-open)
