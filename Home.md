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