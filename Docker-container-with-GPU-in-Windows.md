
# Docker container with GPU in Windows

This document describes how to run a Docker container with GPU support in Windows. The document is based on the following environment:
- Windows 10 Pro
- NVIDIA GPU with CUDA support
- Latest Docker Desktop for Windows with WSL 2 backend
- Docker Compose
- Ollama`(https://ollama.com/)`

## Dockerfile for GPU support
```
FROM nvidia/cuda:12.5.1-runtime-ubuntu22.04
```
Dockerfile does not need any additional configuration for GPU support. The base image `nvidia/cuda:12.5.1-runtime-ubuntu22.04` already has GPU support.
Because Docker Desktop for Windows uses WSL 2 backend, the Docker container can access the GPU without nvidia-docker.

## Docker Compose file
```
services:
    llm:
        image: ollama-gpu:local
        build:
            context: ./
            dockerfile: Dockerfile_ollama
        container_name: 'ollama'
        hostname: 'ollama'
        ports:
            - 11435:11434
        volumes:
            - ../ollama-model/models:/home/appuser/.ollama/models
        restart: 'always'
        deploy:
            resources:
                reservations:
                    devices:
                        - driver: nvidia
                          count: all
                          capabilities: [gpu]

```
In order to access the GPU from the Docker container, the `deploy` section in the Docker Compose file is used. The `deploy` section is used to specify the resources that the container can access. In this case, the container can access all GPUs with the `nvidia` driver.


## Running the Docker container
```
$ nvidia-smi
Fri Dec 20 04:33:28 2024       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 555.58.02              Driver Version: 556.12         CUDA Version: 12.5     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce GTX 1050 Ti     On  |   00000000:01:00.0  On |                  N/A |
|  0%   50C    P8             N/A /   72W |     988MiB /   4096MiB |      4%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
                                                                                         
+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI        PID   Type   Process name                              GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A         1      C   /ollama                                     N/A      |
|    0   N/A  N/A        22      G   /Xwayland                                   N/A      |
|    0   N/A  N/A        29      G   /Xwayland                                   N/A      |
|    0   N/A  N/A        29      G   /Xwayland                                   N/A      |
+-----------------------------------------------------------------------------------------+
```
If you see the GPU information with `nvidia-smi` included ollama Process in process list, the Docker container has GPU support.

## Ollama displays logs with GPU is found
```
2024-12-20 13:33:01 time=2024-12-20T04:33:01.316Z level=INFO source=common.go:49 msg="Dynamic LLM libraries" runners="[cpu_avx2 cuda_v11 cuda_v12 rocm cpu cpu_avx]"
2024-12-20 13:33:01 time=2024-12-20T04:33:01.316Z level=INFO source=gpu.go:221 msg="looking for compatible GPUs"
2024-12-20 13:33:01 time=2024-12-20T04:33:01.549Z level=INFO source=types.go:123 msg="inference compute" id=GPU-95b9ec1a-f21e-d7af-6c4d-025114e8fa0c library=cuda variant=v12 compute=6.1 driver=12.5 name="NVIDIA GeForce GTX 1050 Ti" total="4.0 GiB" available="3.3 GiB"
```
Sometimes `nvidia-smi` properly displays GPU information not included ollama process. In this case, you should update Docker desktop to the 
latest version. (In my case, This is last puzzle to solve the problem)


## References
- https://data-scient2st.tistory.com/46
- tons of related small puzzles

Thank you for reading this document. 


