# Batching for GPT

## Motivation of Batching

假设硬件平台共有2个CPU核心，连续发送请求，如果正常并发调用Serverless服务，则会出现下图所示的调度情况：

![bmotiv1](./batch_motivation.png)

此时，单个请求的延迟会随着请求个数线性增加，吞吐量也仅约为2，效率极低。

那么，如何提高吞吐量呢？我们可以将请求进行批处理，即将多个请求合并为一个请求，然后再调用Serverless服务。这样，单个请求的延迟随着请求个数的增加而增长的速率缓慢，吞吐量也会随之提高为 $2BatchSize$。如下图所示：

![bmotiv2](./batch_motivation2.png)

## Prefix-based Batching

但实际上，GPT在推理时，共分两部分：1、编码上文；2、推理下文。在编码上文的时候，如果出现共同前缀，那么编码的结果是一样的，因此，我们可以将共同前缀的请求合并为一个请求，然后再调用Serverless服务。从而减少冗余计算：

![prebatch](./prebatch_motivation.png)

具体实现可以通过字典树数据结构，寻找最长公共前缀，并考虑延迟：

1. 字典树每个节点存储（字符串最大长度、最长等待时间）
2. 每接受一个请求，存入字典树
3. 从树中等待时间最长的串向根遍历，计算当前共同前缀包含的batch的平均开销
4. 取“平均开销”最小的相应字符串组成Batch，从树中移除这些串

## Analysis

### Theory

从理论上分析这种方法的优势，我们可以得到如下结论：

![theory_batch](./theory_batch.png)

### Simulation

通过模拟实验，我们可以分别计算并发、朴素批处理和该算法在一定batch size和硬件下的吞吐量和延迟：

> 实验代码见`batching\benchmark_batching.py`

![sim_batch](./sim_batch.png)

### Experiment

TODO
