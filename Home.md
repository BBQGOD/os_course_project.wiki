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

- CodeGen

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
        faas-cli up -f codegen.yml
        ```

    - Download Huggingface GPT-2 Model to `functions\gpt2\hf_gpt2`, SD Model to `functions\sd\ckpts`

    - Deploy Serverless Function

        ```bash
        faas-cli up -f gpt2.yml
        faas-cli up -f sd.yml
        ```

2. Test Benchmark

3. Code Generator Demo

    - Deployment

        ```bash
        faas-cli up -f codegen.yml
        ```

        > `https://github.com/bigcode-project/starcoder` contains a 15.5B model, which is overwhelming for our server. Instead, we use a 0.5B model from `Salesforce/codegen-350M-mono` in Huggingface Hub.

    - Functionality

      - `test/codegen/src.py`

        ```python
        def hello_world():
        ```

      - `test/codegen/tgt.py`

        ```python
        def hello_world():
            print("Hello World!")

        # Hello World in Python!
        hello_world()

        # Add a print statement to the function.
        def div(a, b):
            return a // b

        # Call div().
        print(div(4, 5))

        # Convert the result to an integer.
        print("4 is " + str(div(4, 5)))

        # Convert the result to a string
        ```

    - Demo

        ```bash
        cd test
        python demo_codegen.py
        ```

## Next Step

- [ x ] Model Dockerization
- [ x ] Model Deployment
- [ x ] Inference(/Training) Testing
- [ x ] Function-level Batching
- [ x ] Prefix-based Batching
- [ x ] Prefix Cache
- [ = ] KNN-based Batching
- [ - ] GPU-model Deployment & Scheduling
