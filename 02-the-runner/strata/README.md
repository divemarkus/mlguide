# Strata: local AI across your Mac and RTX 3090 Ti PC

[Strata](https://github.com/niko1221/strata) is an open source local inference app and engine for macOS, Windows, and Linux. It downloads and runs supported models on your own hardware, then serves them through local APIs that chat apps and coding agents can use.

For a two-computer setup, a useful division of work is:

- **RTX 3090 Ti PC:** runs the Strata model server and uses its NVIDIA GPU.
- **Mac:** holds your project checkout and runs coding agents such as Pi, Claude Code, or Codex.
- **Private LAN:** carries prompts and model responses between the Mac and the PC. No hosted model API is needed.

The agent can edit files on the Mac while inference runs on the PC. You can also run Strata locally on the Mac and use a Mac-compatible model when you want both the project and inference to stay on one machine.

## How the pieces fit

```mermaid
flowchart LR
    subgraph MAC[Mac · project and coding tools]
        Repo[Project files]
        Pi[Pi]
        Claude[Claude Code]
        Codex[Codex CLI]
    end

    subgraph LAN[Private home or office LAN]
        API[Strata API<br/>authenticated local network access]
    end

    subgraph PC[PC · RTX 3090 Ti]
        DSH[DeepSeek Harness<br/>Strata desktop app]
        Engine[Strata inference engine]
        Model[Selected local model]
        VRAM[24 GB VRAM + system RAM]
        Engine --> Model
        Model --> VRAM
    end

    Pi --> API
    Claude --> API
    Codex --> API
    DSH --> Engine
    API --> Engine
    Repo -. agent tools read and edit .-> Pi
    Repo -. agent tools read and edit .-> Claude
    Repo -. agent tools read and edit .-> Codex
```

In the cross-machine layout, the coding agent runs where your project files are, while the model runs where the GPU is. Strata speaks OpenAI-compatible and Anthropic-compatible APIs; its `strata connect` command can generate connection settings for supported agents.

## What Strata provides

Strata brings together a desktop app, an inference engine, model setup, and API serving:

- **Desktop app:** choose and download models, chat, and monitor the running engine.
- **Hardware-specific inference:** Apple Silicon uses a Metal engine; supported NVIDIA PCs use a CUDA engine. The app downloads or installs the right engine for the machine.
- **Model and memory planning:** choose a model pack based on available VRAM and RAM. Some supported models can use system RAM when they exceed GPU memory, with a speed tradeoff.
- **Agent APIs:** expose local OpenAI-compatible and Anthropic-compatible endpoints for coding tools.
- **Terminal tools:** `strata launch` starts and manages a server, and `strata connect` prints or writes settings for agent clients.

A model’s download size is not its complete memory requirement. Context length, KV cache, draft/vision sidecars, runtime buffers, and other apps also use memory. On a 24 GB RTX 3090 Ti, start with a model pack marked for 24 GB class hardware and a moderate context; use Strata’s fit guidance and monitor VRAM during load.

## DeepSeek Harness: the built-in coding agent

**DeepSeek Harness (DSH)** is an agent experience bundled with the Strata desktop app. It is separate from the model: the name does not mean you must use a DeepSeek-branded model or send requests to DeepSeek’s hosted service.

The harness is the part that turns a model into a coding assistant. It manages a conversation, supplies tools, and lets the model ask the agent to inspect a project, make changes, or run commands. Strata’s release includes a pinned Harness component, so it is installed with the app rather than set up as a separate cloud account or separate model server.

For a local-only session, select a model served by Strata and open a local project/workspace in the Harness. Keep the model provider pointed at Strata’s local server. The model does the reasoning on the selected local hardware; the harness runs tools on the computer where the workspace is open. DeepSeek Harness also has a plugin-based architecture, so tools and integrations can be added to its workflow.

> **Harness vs. model:** DeepSeek Harness is an agent application. A model such as Qwen, DeepSeek, or another Strata-supported model is the engine it talks to. You can use the Harness with local models without using a cloud model API.

## Use Pi, Claude Code, or Codex with a local Strata model

The same Strata server can serve different coding tools. Install each agent separately on the Mac (or on the PC if that is where your project and terminal are), then configure it to use Strata. Strata documents `pi`, `claude-code`, and `codex` as supported `strata connect` targets.

### 1. Install and start Strata on the PC

Install the [Strata desktop app](https://github.com/niko1221/strata/releases/latest) on the Windows or Linux RTX 3090 Ti PC, choose a model pack that fits, and confirm local chat works. The desktop app includes the DeepSeek Harness.

To let agents on the Mac reach the PC’s model, install Strata’s Terminal companion on the PC too. The desktop app and Terminal can share Strata’s installed engine and model files. On Windows, use PowerShell:

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

Open a new terminal after installation, then start Strata with LAN access:

```bash
strata launch --access lan
```

Follow the prompts to select the model and start serving. Strata creates an API key and prints the PC address. Keep both private. Allow the server through the PC firewall only on your trusted private network. Do not use Strata’s public tunnel options for this local-only setup.

For Linux, install the Terminal with the [official install instructions](https://github.com/niko1221/strata/blob/main/docs/INSTALL.md) before running the same `strata launch --access lan` command.

The server address is printed by Strata. It will usually look like:

```text
http://192.168.1.50:8080
```

Use the actual address and port shown on your PC. See the [official install guide](https://github.com/niko1221/strata/blob/main/docs/INSTALL.md) for platform details and updates.

### 2. Install the Strata Terminal on the Mac

`strata connect` is provided by Strata’s Terminal install. On macOS, install it with the official command:

```bash
curl -fsSL --connect-timeout 15 --max-time 120 \
  https://github.com/Niko1221/Strata/releases/latest/download/install.sh \
  -o install.sh && sh install.sh
```

Open a new Terminal if needed, then confirm the command is available:

```bash
strata --version
strata connect
```

### 3. Point an agent at the PC’s local endpoint

From the Mac, run the adapter for the agent you want to use. Replace the example address and key with the values shown by the PC, and set `MODEL_NAME_FROM_STRATA` to the model name reported by the running server:

```bash
strata connect pi \
  --url http://192.168.1.50:8080 \
  --key 'YOUR_STRATA_API_KEY' \
  --model 'MODEL_NAME_FROM_STRATA' \
  --write
```

For Claude Code or Codex, use their corresponding adapter names:

```bash
strata connect claude-code --url http://192.168.1.50:8080 --key 'YOUR_STRATA_API_KEY' --model 'MODEL_NAME_FROM_STRATA' --write
strata connect codex       --url http://192.168.1.50:8080 --key 'YOUR_STRATA_API_KEY' --model 'MODEL_NAME_FROM_STRATA' --write
```

`strata connect` prints the configuration first; `--write` asks before updating the agent’s local configuration and backs up files it replaces. Review the displayed values and keep the key out of source control. You can check a connection with:

```bash
strata connect pi --url http://192.168.1.50:8080 --key 'YOUR_STRATA_API_KEY' --model 'MODEL_NAME_FROM_STRATA' --check
```

Repeat with `claude-code` or `codex` to test those clients. Then open your project directory on the Mac and start the agent there. The agent’s file and shell tools operate on that local checkout; Strata performs model inference on the PC.

### What “local-only” means here

With this layout, prompts go over your private LAN to your own Strata server, and inference runs on your RTX 3090 Ti. They do not need to go to a hosted model API. Model files, installers, and agent packages generally need internet access for initial downloads and updates; once installed and downloaded, local inference can run without a cloud model service.

For a fully local-only configuration:

- Choose the Strata endpoint and model in each client; do not select a hosted provider.
- Use the PC’s LAN address and Strata API key, not a tunnel or cloud endpoint.
- Keep the server behind your private network and firewall it to trusted devices.
- Remember that an agent’s tools can still use the network if you ask them to or enable plugins that do so.

## Using both computers independently

You can also install Strata on both the Mac and PC. Each machine can run its own compatible local model and serve agents on that machine. This gives you a smaller Mac-side option for travel or quiet tasks and a GPU-backed PC option for larger models.

The model choices are not automatically interchangeable across hardware. Strata uses different backends for Apple Silicon and NVIDIA, and not every model pack supports both. Check each model’s current compatibility and memory notes before downloading it to both systems. To use the PC’s model from the Mac, configure the Mac-side agent to the PC’s LAN endpoint as above.

## Quick reference

| Piece | Runs where | Job |
|---|---|---|
| Strata engine + model | PC with RTX 3090 Ti, or Mac when running a Mac-local model | Generates responses locally |
| DeepSeek Harness | Strata desktop app and its chosen workspace | Built-in agent UI and tool workflow |
| Pi / Claude Code / Codex | The computer containing the project checkout | Coding-agent interface and local file/command tools |
| Strata API | Same machine as the model server, optionally reachable over trusted LAN | Connects agents to local inference |

## Further reading

- [Strata project](https://github.com/niko1221/strata)
- [Strata installation guide](https://github.com/niko1221/strata/blob/main/docs/INSTALL.md)
- [Strata terminal launch and connect guide](https://github.com/niko1221/strata/blob/main/docs/TERMINAL_LAUNCH.md)
- [Strata on Apple Silicon](https://github.com/niko1221/strata/blob/main/docs/MAC.md)
- [Strata AI and provider reference](https://github.com/niko1221/strata/blob/main/docs/AI_REFERENCE.md)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
- [Pi](https://pi.dev/)
- [Claude Code](https://code.claude.com/docs/en/overview)
- [Codex CLI](https://github.com/openai/codex)
