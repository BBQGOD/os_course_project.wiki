# proj202-Serverless-WASM-AIGC

Contest project repository: [OSCOMP](https://github.com/oscomp/proj202-Serverless-WASM-AIGC)

- Basic Requirements

  - 支持在 serverless 环境中部署和运行两种或以上的 AIGC 引擎，并且能够快速加载和执行预训练模型；
  - 实现一种可靠、高效的微调方法，能够针对特定任务对预训练模型进行微调，并且在精度和效率方面有较好的表现，并提供一种特定领域的微调结果作为示例（例如针对某种特定小众语言的代码生成，比如 Coq）；
  - 设计和实现一个 serverless 推导框架，能够自动地部署和调度 AIGC 模型，并且在计算资源利用和成本方面有较好的表现；
  - 使用 WASM 技术来加速推理和 serverless 的启动，提高系统的执行效率和响应速度；
  - 实现一种可视化界面，可以方便地展示和管理 AIGC 模型和任务，并且能够实现自动化调度和监控。

- Related Work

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

- Background

- Motivation

  - Scenario

  - Method

- Plans

- Problems
