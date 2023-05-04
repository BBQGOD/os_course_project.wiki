# OS Course Project

Welcome to the os_course_project wiki!

## Setup

### K3d

> Pre-requisite: docker, kubectl

### OpenFaas

1. Port Forwarding

    ```bash
    kubectl port-forward -n openfaas svc/gateway 8080:8080
    ```

2. Access Server UI on `localhost:8080`

    - Username: admin
    - Password:

        ```bash
        echo $(kubectl get secret -n openfaas basic-auth -o jsonpath="{.data.basic-auth-password}" | base64 --decode; echo)
        ```

3. Setup OpenFaas CLI

    ```bash
    echo $(kubectl get secret -n openfaas basic-auth -o jsonpath="{.data.basic-auth-password}" | base64 --decode; echo) > ~/faas_pass.txt
    cat ~/faas_pass.txt | faas-cli login --password-stdin
    ```

4. Monitoring by Grafana

    ```bash
    kubectl -n openfaas run \
        --image=stefanprodan/faas-grafana:4.6.3 \
        --port=3000 \
        grafana
    kubectl port-forward pod/grafana 3000:3000 -n openfaas
    ```

## Deployed Model Selection

- GPT-2

- Stable Diffusion

### Deployment

1. Openfaas Function

    - Template:

        ```bash
        faas-cli template pull
        faas-cli template pull https://github.com/openfaas-incubator/python-flask-template
        ```

    - Upload:

        ```bash
        faas-cli up -f gpt2.yml
        faas-cli up -f sd.yml
        ```

    - Download Huggingface GPT-2 Model to `functions\gpt2\hf_gpt2`, SD Model to `functions\sd\ckpts`

    - Deploy Serverless Function

        ```bash
        faas-cli up -f gpt2.yml
        faas-cli up -f sd.yml
        ```

2. Test Benchmark

## Next Step

- [ x ] Model Dockerization
- [ x ] Model Deployment
- [ x ] Inference(/Training) Testing
- [ - ] Function-level Batching
- [   ] Prefix-based Batching
- [   ] Prefix Cache
- [   ] KNN-based Batching
- [   ] Multi-model Deployment & Scheduling
