# The Runner: how a model runs

A **runner** is the software that loads a model and executes it on a computer. Model weights by themselves are just files; the runner turns them into generated text and, in some cases, images, tool calls, or other outputs.

## The short version

```mermaid
flowchart LR
    Person[You] --> App[App or coding agent]
    App --> Runner[Runner / inference engine]
    Runner --> Model[Model weights]
    Model --> Hardware[CPU · GPU · unified memory]
    Hardware --> Answer[Generated response]
```

Think of the parts this way:

- **Model:** learned weights and architecture.
- **Runner:** loads the model, manages memory and context, and runs its computations on available hardware.
- **App or agent:** gives you a chat, coding, or other workflow and sends requests to the runner.

Some products combine these roles in one app. The boundaries are useful ideas, not always separate programs.

## Why llama.cpp matters

A major starting point for today’s local-LLM ecosystem was [llama.cpp](https://github.com/ggml-org/llama.cpp). It began as a compact C/C++ way to run Meta’s LLaMA models on everyday computers, including Macs. Its focus on efficient inference and quantized models helped make local model use practical without a large data-center GPU.

Today, llama.cpp supports many model families and hardware backends. It includes command-line tools and `llama-server`, which can expose a local API to other applications. It is both an inference engine and a foundation that other software can build on.

## What happens when you send a prompt?

The runner tokenizes the prompt, loads the needed model data into memory, runs the model’s calculations on the CPU or accelerator, and generates tokens one at a time. It also manages context and the KV cache so it can keep track of the conversation.

That is the runner’s job: **connect a model to hardware and make inference usable by apps.**
