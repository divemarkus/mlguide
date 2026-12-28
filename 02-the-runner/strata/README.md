# Strata: a local AI desktop for Mac and PC

[Strata](https://github.com/niko1221/strata) is a desktop app and inference engine for running AI models on your own computer. It brings together model setup, local chat, a built-in coding agent, hardware monitoring, and APIs for connecting other coding tools.

This makes Strata useful across a MacBook and a Windows PC with an **RTX 3090 Ti**: choose which machine runs the model, then use the agent interface that fits the work. The model can stay local on one computer, or a Mac can send requests to a model hosted by the PC over a private LAN.

## The product in one picture

```mermaid
flowchart LR
    subgraph MAC[Mac · project and optional local inference]
        Workspace[Project checkout]
        Pi[Pi]
        Claude[Claude Code]
        Codex[Codex CLI]
        MacAPI[Optional local Strata API]
        MacModel[Optional Strata model<br/>Apple Silicon · Metal]
        MacAPI --> MacModel
        Workspace --> Pi
        Workspace --> Claude
        Workspace --> Codex
    end

    subgraph PC[Windows PC · RTX 3090 Ti]
        DSH[Strata desktop app<br/>DeepSeek Harness]
        API[Strata local model API]
        Engine[Inference engine · CUDA]
        Model[Selected local model]
        DSH --> API
        API --> Engine --> Model
    end

    Pi -. if inference stays on Mac .-> MacAPI
    Pi -. private LAN to PC .-> API
    Claude -. private LAN .-> API
    Codex -. private LAN .-> API
```

**Agent and model are separate parts.** The agent provides the coding workflow and tools. Strata loads the model and generates its responses on the selected hardware. The project files stay on the computer where the coding agent is working.

## Start with the full desktop app

The desktop app is the easiest way to understand Strata. It gives you a graphical home for:

- finding, downloading, and managing supported models
- starting and monitoring local inference
- chatting with a model before connecting an agent
- using Strata’s built-in **DeepSeek Harness** for coding tasks
- configuring access to the model API

Download the installer for your operating system from the [latest Strata release](https://github.com/niko1221/strata/releases/latest). The app installs a hardware-appropriate inference engine and guides you through choosing a model. The small Terminal companion is optional; it is useful when you want commands such as `strata connect` to configure Pi, Claude Code, and Codex.

## DeepSeek Harness: an agent already inside Strata

Strata includes [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness), an open-source, plugin-based agent interface. It gives a model a workspace and tools so it can inspect project files, make edits, and run coding tasks through a conversation. Plugins can add tools and integrations to the workflow.

The word “DeepSeek” here names the harness project. It does **not** require a DeepSeek cloud account or a DeepSeek-hosted model. Choose a model served locally by Strata and the harness can use that local model. Strata packages a pinned Harness build with its app, so it is available as part of the desktop experience.

A simple way to start is to open Strata, download a compatible model, confirm that local chat works, and then open a project in the built-in coding harness. This lets you try the full local coding loop without first installing a separate agent.

## Windows PC and macOS roles

| | Windows PC with RTX 3090 Ti | Apple Silicon Mac |
|---|---|---|
| **Strata download** | Windows desktop installer from [Releases](https://github.com/niko1221/strata/releases/latest) | macOS arm64 DMG from [Releases](https://github.com/niko1221/strata/releases/latest) |
| **Hardware path** | NVIDIA GPU through CUDA; RTX 30-series cards are supported | Apple Silicon through Metal; M1 or newer, macOS 15 or newer |
| **Good role in this setup** | Host larger or faster local models using the 3090 Ti’s 24 GB VRAM, with system RAM available for supported overflow modes | Keep project files and coding tools nearby; run a Mac-compatible local model when you want inference on the Mac |
| **First setup** | Install the app, choose a pack that fits, and let Strata set up its engine | Install the app, select a model compatible with Apple Silicon, and let Strata set up its Metal engine |

Model packs are hardware-specific. A model’s download size is not its full memory requirement: context, cache, runtime buffers, and helper files also take memory. Check Strata’s compatibility and fit guidance for each machine. If the PC serves a model to the Mac, inference uses the PC GPU; the agent’s file and command tools still work in the project checkout on the Mac.

## Use Pi, Claude Code, and Codex with Strata

Strata can also be the local model backend for agents you already use:

| Agent | How it connects | Where its coding tools run |
|---|---|---|
| **Pi** | OpenAI-compatible local model endpoint | In the terminal on the machine with your project |
| **Claude Code** | Anthropic-compatible local endpoint | In the terminal or IDE on the machine with your project |
| **Codex CLI** | Strata’s supported Codex adapter and local endpoint | In the terminal on the machine with your project |

Install each agent as its own tool, then use Strata’s optional Terminal companion to view or write the matching connection settings:

```bash
strata connect pi
strata connect claude-code
strata connect codex
```

For a cross-machine setup, start the Strata model on the PC, enable **Share with other devices** in the desktop app, and use the displayed LAN endpoint and API key when configuring an agent on the Mac. The Terminal companion’s `strata connect` command can generate and check the agent-specific configuration. Keep the key private and limit access to your trusted LAN.

To keep inference local, make sure each agent is configured for the Strata endpoint and a model served by Strata. Do not select a hosted provider or use a cloud endpoint. Pi, Claude Code, and Codex remain separate applications; Strata provides their model connection.

## Two ways to use the Mac and PC together

### Run the built-in Harness on the PC

Use the Strata desktop app and DeepSeek Harness on the RTX 3090 Ti PC. The model, harness, and project workspace can all stay on the PC. This is the most direct way to explore Strata’s full desktop experience.

### Keep the project and agent on the Mac

Open your project on the Mac and run Pi, Claude Code, or Codex there. Let Strata serve the selected local model from the PC over your private LAN. The Mac handles the repository tools while the PC handles model inference.

You can also run Strata separately on each machine. That gives you a Mac-local option and a PC-local option; each model must support the hardware where it runs. Models do not automatically move between Metal and CUDA just because both computers run Strata.

## Local means local inference

Prompts sent to a local Strata model are processed by your own computer, or by your own PC over your LAN. You do not need a cloud model service for this workflow. Downloading Strata, agent applications, and model files may need internet access initially; after setup, local inference can work without sending prompts to a hosted model.

The agent’s tools and plugins are separate from inference. They can access the network if configured or asked to do so, so avoid enabling cloud-backed tools when you need the entire workflow to stay offline.

## Learn more

- [Strata project and downloads](https://github.com/niko1221/strata)
- [Strata installation guide](https://github.com/niko1221/strata/blob/main/docs/INSTALL.md)
- [Strata terminal launch and agent connections](https://github.com/niko1221/strata/blob/main/docs/TERMINAL_LAUNCH.md)
- [Strata on Apple Silicon](https://github.com/niko1221/strata/blob/main/docs/MAC.md)
- [Pi](https://pi.dev/)
- [Claude Code](https://code.claude.com/docs/en/overview)
- [Codex CLI](https://github.com/openai/codex)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
