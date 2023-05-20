# GPU for Openfaas

## 实现思路

1. 通过OTP（On-The-toP of the service）方案，将GPU资源分配给Openfaas的每个函数。

    > reference: [tensorflow-gpu](https://github.com/dkozlov/openfaas-tensorflow-gpu/tree/master)

    缺点：需要在每个函数镜像中独立安装GPU驱动；一般只能通过先到先得式的资源分配方式，无法实现GPU资源的动态分配，只能伴随CPU资源的分配而分配。

2. 通过Kubernetes的GPU资源调度，将GPU资源分配给Openfaas的每个函数。

    > reference: [GPU-enabled Function-as-a-Service for Machine Learning Inference](https://arxiv.org/abs/2303.05601)

    缺点：也需要在每个函数镜像中独立安装GPU驱动；但可以实现GPU资源动态调度。

## TODO
