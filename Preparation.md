# proj202-Serverless-WASM-AIGC

Contest project repository: [OSCOMP](https://github.com/oscomp/proj202-Serverless-WASM-AIGC)

## Basic Requirements

- 支持在 serverless 环境中部署和运行两种或以上的 AIGC 引擎，并且能够快速加载和执行预训练模型；
- 实现一种可靠、高效的微调方法，能够针对特定任务对预训练模型进行微调，并且在精度和效率方面有较好的表现，并提供一种特定领域的微调结果作为示例（例如针对某种特定小众语言的代码生成，比如 Coq）；
- 设计和实现一个 serverless 推导框架，能够自动地部署和调度 AIGC 模型，并且在计算资源利用和成本方面有较好的表现；
- 使用 WASM 技术来加速推理和 serverless 的启动，提高系统的执行效率和响应速度；
- 实现一种可视化界面，可以方便地展示和管理 AIGC 模型和任务，并且能够实现自动化调度和监控。

## Related Work

- INFless: A Native Serverless System for Low-Latency, High-Throughput Inference

    **背景**：由于无服务器计算系统资源免配置、自动扩缩容与“Pay-as-you-go”的付费模式，其已经被广泛应用到各种领域，包括将机器学习推理任务部署到无服务器计算系统中。

    **问题**：但是，常见的无服务器计算服务，包括 Amazon Lambda，Google Cloud 与 Azure Functions 不能满足推理服务低延迟、高吞吐量的性能需求。主要原因在于他们没有允许用户指定 SLO 需求，同时对于计算密集型的推理任务没有提供加速硬件支持。

    **已有方案**：已有的解决方案包括 Mark (ATC‘ 19)、BATCH (SC’ 20) ，它们为了满足吞吐量的需求都采用了批处理的方案——将多个任务集成到一次执行。这种 On-Top-of-Platform (OTP) 的设计在已有的无服务器计算框架的基础上增加新的批处理层，尽管可以提高系统的吞吐量，但是低延时的性能需求没有妥善的解决。而且，这种设计也不利于对底层资源进行合理的调度。

    **设计**：因此，研究者提出了一个基于无服务器计算的原生的机器学习推理框架，该框架可以满足低延时、高吞吐量、低开销的性能需求。该方案的主要设计包括：

  - 内置批处理解决方案与异构硬件支持；
  - Combined Operator Profiling 方法找到资源配置方案；
  - Long-Short Term Histogram (LSTH) 策略降低冷启动时间与减少资源浪费。

    **结果**：最终的实验表明在满足低延时的系统需求的基础上，可以提高2到5倍的系统吞吐量。

- Tetris: Memory-efficient Serverless Inference through Tensor Sharing

    **背景**：在无服务器计算框架中执行复杂、内存密集的深度学习推理服务是一个巨大的挑战，这些框架需要以高吞吐量密集部署和维护推理模型。我们观察到在无服务器推理系统中存在过多的内存消耗问题，这是由于大型模型和高数据冗余造成的。

    **设计**：TETRIS是专为推理服务量身定制的无服务器平台。TETRIS的设计仔细考虑了运行时和张量的可扩展内存共享，支持通过批处理和并发执行来优化运行时冗余，并使用轻量级和安全的张量映射机制消除来自相同或不同函数实例的张量冗余。主要方法为运行时共享与张量共享，分别通过cluster level和instance level的方法实现。

    **结果**：综合评估表明，TETRIS可为推理服务节省高达93%的内存占用，而不会影响延迟，并且可以将函数密度提高30倍。

- Cocktail: Leveraging Ensemble Learning for Optimized Model Serving in Public Cloud

    **核心思想**：利用Model Ensembling提升模型的准确率，同时动态选取集成的模型提升推理性能。

## Background

- Decoder-only Transformer

    **模型原理**见[GPT原文](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)。

    **模型推理**：模型从输入的token序列中逐个预测下一个token，由于模型中仅有Attention层为非Position-wise运算，因此可以将当前时间步之前的token对应的key和value向量保存下来，从而减少计算量。每次推理时，只需要当前时间步的token对应的Embedding与之前保存的key和value向量。

- Diffusion Models

    **模型原理**见[Diffusion原文](https://arxiv.org/pdf/2006.11239.pdf)。

    **模型推理**：模型从高斯噪声开始，逐步还原原始图像，指导模型一般为VAE，从输入生成的向量称为 Guidance。扩散模型每一步都会按照 Guidance 预测下一步的噪声，因此可以将 Guidance 相似的请求（在噪声大的时间步上）合并，从而减少计算量。每次推理时，只需要当前时间步的Guidance与之前时间步去噪的扩散对象。

## Design

### Scenario

- 系统：提供一个serverless的推理平台，支持模型的部署、微调、推理、监控等功能。

- 用户：通过平台部署自己的模型，也可以使用平台提供的模型，编写 Serverless 函数，实现自己的业务逻辑。

### Method：Runtime Rebatching

#### 优化目标：提升吞吐量、提升推理性能

#### Motivation

AIGC中广泛应用的模型有两种：Decoder-only Transformer和Diffusion Models。这两种模型分别用于文本生成和图像生成，比较火的应用有ChatGPT、Stable Diffusion等。

在优化吞吐量层面，简单的方法是采用batch的方法进行解决。一般的scheduler会采用adaptive的方法进行设定batch的大小，例如，Cliper和Rafiki使用了一种AIMD的算法来自适应的根据latency进行调整整个batch的size，在GSLICE中使用了一种online-traing的方法来取得optimal的batchsize。但是这些方法都需要在推理之前就确定batchsize，这样会导致吞吐量的不稳定。

用户在使用模型的过程中，可能会（1）随机给出多样的输入序列，（2）给出数量各异的输入序列，这两种情况都会导致模型的推理时间不稳定。例如用户启动实例后，仅进行了1次推理，这时模型的冷启动成本高，实际计算时间反而短，吞吐量低；用户启动实例后，进行了多次推理，但每次推理的输入序列长度不同，这时进行Batch后，实际计算时间反而长，吞吐量低。

为了解决这个问题，我构想了一种方法：Runtime Rebatching。该方法的主要思想是在推理过程中，根据针对同一模型的请求，动态调整batch的组成，从而达到提升吞吐量的目的。

对于Decoder-only Transformer，我们可以将每个请求的输入序列建立Trie树，从而在综合考虑最长公共前缀和batchsize的基础上进行batching。这样，可以提取出每个batch的公共前缀，从而减少计算量，同时，可以基于KV数据库建立Prefix Store，如果匹配到相同的前缀，可以直接从Prefix Store中取出结果，进一步减少计算量。

对于Diffusion Models，我们可以将每个请求的指导模型生成的向量建立连续空间，通过k-近邻算法进行batching。同样的，可以建立Vector Store，如果匹配到相同的向量，可以直接从Vector Store中取出结果，进一步减少计算量。

方法的缺点是（1）只能用于针对同一模型的多个请求间的batching，（2）可能会导致请求同一模型的多个用户间隔离性降低，因为batching的结果会影响到其他用户的推理结果，（3）生成的结果可能会有一定的偏差。

*由于AIGC任务的特点，用户会对生成内容有多样性的需求，因此（3）可能不是主要的缺点。*

> 与已有方法：并发、Tensor Sharing、Ensemble Learning垂直，最终可尝试一并实现。

## Plans

### [ x ] 基础要求-初步

1. [ x ] 确定应用的 Severless 框架
2. [ x ] 确定部署的 AIGC 模型
3. [ x ] 完成基础要求1
4. [ x ] 完成基础要求2

### [  ] 基础要求-主要

1. [ x ] 确定具体的优化方案
2. [  ] 完成基础要求3
3. [  ] 基于 WASM 设计并实现优化方案
4. [  ] 完成基础要求4

### [  ] 基础要求-次要

1. [  ] 完成基础要求5

## Problems

- 问题1：支持AIGC Serverless 框架的选择？

  > 一般的Serverless框架是通用的，支持容器化的应用。部署AI框架推理制作对应的容器镜像即可，可以打包专门的model server（如TensorFlow Serving），也可以打包python代码。
  >
  > 论文提的比较多的是OpenFaaS这个Serverless框架，它相对简单但功能也会简陋一点，我跑起来过，可能对于我们还比较合适。
  >
  > KNative是另一个Serverless框架。事实上你们可以看到一个成熟的Serverless ML推理框架KServe，我感觉在设计上可以参考它。这个组合看起来功能十分大而全，但可能不太适合作为我们的起点。

- 问题2：如何实现模型的部署？

  > 将模型服务器或者python代码打包成容器并利用Serverless平台的部署方法即可。如果你指的是模型的量化、专为推理的优化，这些可能得额外做。

- 问题3：当前设想的优化方法的可行性？

  > 可以在本地试一试。

- 问题4：是否需要先复现现有的方法？

  > 复现过tetris的tensor sharing，这个本质的修改不多；这篇文章的实验做得有些trick，实际提升未必有它声称的那么大。我认为在我们比较关注的组件上可以尝试下复现，这样后续修改也更熟悉，但不必完整实现。
