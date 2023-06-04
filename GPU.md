# GPU for Openfaas

## 实现思路

1. 通过OTP（On-The-toP of the service）方案，将GPU资源分配给Openfaas的每个函数。

    > reference: [tensorflow-gpu](https://github.com/dkozlov/openfaas-tensorflow-gpu/tree/master)

    缺点：需要在每个函数镜像中独立安装GPU驱动；一般只能通过先到先得式的资源分配方式，无法实现GPU资源的动态分配，只能伴随CPU资源的分配而分配。

2. 通过Kubernetes的GPU资源调度，将GPU资源分配给Openfaas的每个函数。

    > reference: [GPU-enabled Function-as-a-Service for Machine Learning Inference](https://arxiv.org/abs/2303.05601)

    缺点：也需要在每个函数镜像中独立安装GPU驱动；但可以实现GPU资源动态调度。

## 尝试对OpenFaas Function打通GPU资源

1. 硬件：单卡`RTX 3090`

2. 驱动：`nvidia-driver`

3. k8s GPU环境配置：

    ```bash
    kubectl create -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.14.0/nvidia-device-plugin.yml
    ```

4. OpenFaas GPU环境配置：

    未实现

5. Docker Image GPU环境配置：安装`pytorch`时，指定安装了对应版本的cuda toolkit；同时使用`nvidia-docker`插件，进行GPU资源的识别。

## GPU调度策略

1. 资源分配指标：显存占用量

2. 利用OpenFaas Scale to Zero特性释放资源，替换为待调度函数。

    > Scale to Zero时显存不一定（有概率不）被释放...需要进一步调研。

3. 多卡分配方式：仿照堆内存分配策略，采用最差分配策略，即每次分配显存最大的卡。
