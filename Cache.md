# Prefix Cache

## Introduction

针对GPT多轮对话时需要重复编码上文的问题，我们提出了基于前缀的缓存方法。该方法通过缓存上文的编码结果，从而减少重复计算，提高推理效率，增强系统并发能力。

实现思路：建立KV数据库，将上文作为key，编码结果作为value，存入数据库。每次推理时，先从数据库中查询上文是否存在，若存在，则直接返回结果；若不存在，则调用GPT编码上文，并将结果存入数据库。

## Implementation

### KV Database

我们采用了Redis作为KV数据库，Redis是一个开源的使用ANSI C语言编写、支持网络、可基于内存亦可持久化的日志型、Key-Value数据库，并提供多种语言的API。

### GPT Encoder

我们采用了HuggingFace的transformers库，该库提供了多种预训练模型，包括GPT、GPT2、BERT等。我们采用了GPT2模型，利用该模型实现多轮对话任务。

### Serverless Function

我们采用了OpenFaas作为Serverless框架，OpenFaas是一个Serverless框架，用户提交的请求会被分配到一个OpenFaas的worker上，worker会调用用户的函数，将请求的参数传入函数中，函数执行后，将结果返回给worker，worker再将结果返回给用户。

## Experiment

1. 部署Redis数据库

    ![redis](./redis.png)

    > 由于OpenFaaS Function内无法建立tcp连接，因此需要独立进程部署Redis数据库，并完成http接口的封装。代码见`batching/redis_server`，基于Flask框架实现。

    后续发现，可以通过docker提供的虚拟网桥技术，直接在OpenFaaS Function中调用Redis数据库，因此可以省去独立进程的部署。需要在`redis.conf`中配置`bind 172.0.0.1 -::1`，以及`protected-mode no`等参数。同时在运行时，指定`--port`以及`--protected-mode no`。

2. 建立历史对话缓存

3. 进行简单测试

    - 实验设置：采用真实单轮对话数据集（处理方式见`Batching4GPT.md`），开启缓存进行测试。

    - 实验结果

      - 高并发场景：

        ![burstc](./burst_avec.png)

      - 连续请求场景：

        ![durac](./duration_avec.png)

    - 分析

        缓存对于高并发场景和连续请求的场景的效果均较好，可以有效减少重复计算，提高系统并发能力。但缓存通信开销较大，导致缓存的加速效果没法进一步提升。

4. 尝试不同缓存策略

    > 在redis配置文件中`maxmemory-policy`处进行配置。

    在数据库存储下，数据存储在文件系统中，常用数据存储于缓存。存储在文件系统中的数据通过定时删除策略进行管理（外存系统海量容量）；但存储在缓存中的数据，由于缓存容量有限，因此需要采用缓存策略进行管理。

    测试了常用的缓存策略：
    - LRU
    - LFU
    结果：多次实验平均后，两者没有明显差异。

    结论：由于缓存内容较大，缓存规模为`历史对话长度*隐藏层维度`，主要开销在于通信开销。因此，缓存策略对缓存效果影响不大。

## 待解决问题

- 缓存的有效性问题：缓存的有效性与上文的内容有关，若上文内容发生变化，则缓存失效。因此，需要考虑何时缓存内容失效，何时进行替换。

    可能探索：针对LRU，LFU等简单策略性能进行测试。

    已解决：缓存替换策略对于缓存效果影响不大。

- 真实测试数据获取：目前我们采用的是随机生成的测试数据，需要考虑如何获取真实的多轮对话测试数据。

    使用[任务导向型多轮对话数据集](https://github.com/thu-coai/CrossWOZ)，该数据集包含了多轮对话的真实数据。

    > 来自论文：“CrossWOZ: A Large-Scale Chinese Cross-Domain Task-Oriented Dialogue Dataset”

- Redis数据库伸缩：目前我们采用的是单机版的Redis数据库，需要考虑如何进行伸缩，以适应大规模的多轮对话任务。

    可能探索：将数据库部署于Serverless框架中，利用Serverless框架的伸缩性，实现数据库的伸缩。
