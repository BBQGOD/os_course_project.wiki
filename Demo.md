# Demo

## 多候选单轮对话

> 体现批处理与Prefix-based批处理的加速效果

### 背景简介

“多候选单轮对话”是一种常见的自然语言处理任务，它在一个对话轮次中生成多个可能的回复。例如，对一个提问“你今天怎么样？”，一个多候选单轮对话系统可能生成诸如“我很好，谢谢！”，“我很好，你呢？”，“非常好，感谢关心。”等多个可能的回复。这种方式允许更多元化的互动，增加了对话的丰富性。

OTP (On Top of Platform)方式实现的Demo基于Openfaas框架，利用了GPT模型进行对话生成。GPT，即生成预训练变换器，是一种自然语言处理深度学习模型，用于文本生成任务。该模型被预训练在大规模文本数据上，可以生成连贯而有意义的文本。

### Demo设计与效果

这个Demo提供了四种访问模式：顺序、直接并发、批处理、前缀优化批处理。顺序模式中，每一个请求都在前一个请求完成之后发送；在直接并发模式中，所有请求即时发送；在批处理模式中，所有请求组成批次后一起发送，依赖模型本身同时处理多个样本；在前缀优化批处理模式中，共享的最长前缀只计算一次，再复制到批次的每一部分。

效果图：

![]()

从效率和资源使用角度来看，批处理模式是最优的，因为它能够在有限的资源下处理更多的请求，而且访问延迟也更低。前缀优化批处理模式则进一步降低了计算用时，因为共享的前缀信息可以减少一部分计算。当对话内容较长时，这种优化的效果更为显著，因为长对话的上下文编码需要更多的计算资源。

### 访问方式

> 首先根据`Home.md`启动Openfaas服务。

1. 启动Flask服务

    ```bash
    cd batching/demo_conversation_server
    python3 app.py
    ```

2. 使用单个命令行即可切换不同的访问模式（替换“你好”为询问内容）

    ```bash
    # 顺序模式
    curl -X GET -H "Content-Type: application/json" -d '{"query": "你好"}' http://localhost:7050/send_sequential

    # 直接并发模式
    curl -X GET -H "Content-Type: application/json" -d '{"text": "你好"}' http://localhost:7050/send_concurrency

    # 批处理模式
    curl -X GET -H "Content-Type: application/json" -d '{"text": "你好"}' http://localhost:7050/send_batch

    # 前缀优化批处理模式
    curl -X GET -H "Content-Type: application/json" -d '{"text": "你好"}' http://localhost:7050/send_prefixbatch
    ```

## 多轮代码生成

> 体现前缀缓存的作用
