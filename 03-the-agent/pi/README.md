# Pi: a coding agent you can shape

[Pi](https://pi.dev/) is an AI coding agent that runs in your terminal. Point it at a project, describe a task, and it can inspect files, edit code, and run commands with a connected AI model.

Pi is often described as an **agent harness**: the working shell around a model that gives it tools, project context, and a way to carry out multi-step work. Pi is designed to stay small and adaptable. You can use its defaults, connect different model providers, or extend the workflow to fit your needs.

## The pieces at work

```mermaid
flowchart LR
    You[You describe a task] --> Pi[Pi coding agent<br/>reads files · edits code · runs tools]
    Pi <--> Model[AI model<br/>local or hosted]
    Pi --> Project[Your project<br/>source · docs · command output]
    Project --> Pi
    Model --> Pi
    Pi --> Result[Changes and explanation]
```

Pi is the agent and tool interface. The model supplies the language and reasoning capabilities. Your project and the tools available to Pi provide the work context. These pieces can be on one Mac or distributed across local and hosted services.

## What Pi does

A typical session looks like this:

1. Open a terminal in your project and start Pi.
2. Ask for a change, investigation, or explanation.
3. Pi reads relevant files, proposes or makes edits, and can run commands.
4. Review the result, steer the work, and ask for another pass.

Pi supports interactive terminal use, one-shot and JSON output, RPC control, and a TypeScript SDK for embedding Pi in other software. It can use project instructions, reusable prompts, skills, themes, and extensions. Its session history is branchable, so you can revisit an earlier point and try another direction.

Pi works with multiple hosted providers and compatible local model endpoints. You can switch models during a session and customize providers and model settings. That flexibility is useful when you want to choose the model for the task, cost, speed, privacy, or hardware you have available.

## Pi and Claude Code

Both [Pi](https://pi.dev/) and [Claude Code](https://code.claude.com/docs/en/overview) can work from a codebase, edit files, run commands, and help with multi-step development tasks. The main difference is their default approach:

| | Pi | Claude Code |
|---|---|---|
| **Core idea** | A minimal, extensible agent harness | A more integrated coding agent from Anthropic |
| **Model choice** | Connect many providers, including compatible local models | Designed around Claude; the CLI and IDE integrations also support some third-party providers |
| **Default workflow** | Terminal-first, with a compact core you can customize | Terminal, IDE, desktop, and web options with more built-in workflows |
| **Customization** | Build or install extensions, skills, prompts, themes, and packages | Configure project instructions, skills, hooks, plugins, and other integrations |
| **Best fit** | People who value model choice, local endpoints, and shaping their own workflow | People who want a polished, integrated workflow and choose Claude as their primary model |

This is a difference in emphasis, not a claim that one agent is universally better. Claude Code includes more guided workflows out of the box. Pi gives you a smaller starting point and more freedom to decide what belongs in the harness. Both tools change over time, so check their current documentation for exact features and provider support.

## Why Pi pairs well with local AI on a Mac

A local model runs on your Mac instead of sending prompts to a hosted model service. Pairing it with Pi means the coding agent can use a local endpoint while still working directly with your local project files and terminal tools.

That setup can be appealing when you want to:

- Keep model inference and prompts on your own machine, subject to the model runner and any tools or services you connect.
- Experiment with different local models without changing your coding-agent workflow.
- Avoid per-token hosted-model charges for local inference; hardware, electricity, storage, and setup still have costs.
- Work offline after downloading the model and installing the tools.
- Choose how much of the coding-agent workflow you want to customize.

Local inference is not automatically private in every configuration: a hosted provider, extension, or external tool can still send data elsewhere. Pi also runs tools with the permissions of the process that launched it; using a local model does not itself sandbox file or command access. Review project changes and use isolation or other safeguards when needed.

## A real Mac setup

On my MacBook Pro with an **M4 Max and 36 GB of unified memory**, I had a great experience using Pi as the coding agent with [Splash](https://github.com/incoai/splash) serving a local Qwen model. I used the setup while working on a browser-based Space Invaders game. It brought together a model running on my Mac, a terminal agent working in the project, and the normal edit-and-run loop for building software.

In the screenshot from that session, Splash reports Qwen3.6-35B-A3B running with 144 tokens/s answering speed, 1.5 seconds to first token, and 22.7 GB memory use. Those are readings from that run, not performance guarantees for every Mac, model, or prompt.

![Splash running a local Qwen model while Pi is open in the Space Invaders project](../../02-the-runner/splash/images/splash-pi-qwen3-6.png)

See the [Splash + Pi setup notes](../../02-the-runner/splash/README.md) for the runner and installation details.

## Getting started

Install Pi with its official installer:

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

Or install it globally with npm:

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

Then start it in a project directory:

```bash
cd /path/to/your/project
pi
```

Connect a model using Pi's setup flow. For a local model, start a compatible server such as Splash, then configure Pi to use that local provider endpoint. Follow the [Pi quickstart](https://docs.pi.dev/) and the chosen runner's current setup instructions. Pi's official installer can install Node.js if needed; direct npm installation requires Node.js 22.19 or newer.

## Learn more

- [Pi website](https://pi.dev/)
- [Pi documentation](https://docs.pi.dev/)
- [Pi source code](https://github.com/earendil-works/pi)
- [Claude Code overview](https://code.claude.com/docs/en/overview)
- [Splash local inference runner](https://github.com/incoai/splash)
