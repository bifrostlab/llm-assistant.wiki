The current design of this bot provides 2 command function on Discord.

1. `/askllm <query(required):the question to ask the LLM, similar to chatGPT> <model(optional):selectable model available>`: Submit the question directly to the LLM backend.
2. `/reviewresume <url(required):link to the chat>` Fetch the attached PDF in the linked chat and feed to LLM backend to review. Will require the use of PDF parser. This command could also be a context command.

# Component Overview

## Option 1

```mermaid
flowchart LR
  subgraph docker
    Ollama <-- API --> monolithbot
    Ollama <--> B[NVIDIA Container Toolkit]
  end
  monolithbot -. websocket .-> Discord
```

## Option 2
```mermaid
flowchart LR
  subgraph docker
    Ollama <-- API --> A[askllm bot] & R[resumereview bot]
    Ollama <--> B[NVIDIA Container Toolkit]
  end
  A & R  -. websocket .-> Discord
```

# Infrastructure Overview

```mermaid
---
title: Hyperstack
---
classDiagram
  VM <--> ModelVolume1
  VM <--> ModelVolume2
  VM: +vCPUs 16
  VM: +RAM 59.5GB
  VM: +Disk 425GB
  VM: +OS Ubuntu Server 22.04 LTS
  VM: +GPU(RTX-A6000)
  VM: +GPUMEM(48GB GDDR6)
  VM: +GPUIO(768 GB/s)

  ModelVolume1: +Disk 1GB-1TB
  ModelVolume2: +Disk 1GB-1TB
```

# Workflow Overview

```mermaid
mindmap
  root((Github Board))
    System Team
       Deploy docker images
       Build pipeline to retrieve AI model
       Automate installation
       Setup Github CI
    Dev Team
       Write Discord bot
       Write tests
       Build & Package Discord bot in Docker image
    AI Team
       Test performance of new AI models
       Construct prompts for bots
       Provide AI model download link
       Publish AI models benchmark
```