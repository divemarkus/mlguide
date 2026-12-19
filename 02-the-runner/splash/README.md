# Splash + Pi on Apple Silicon

Currently for Apple Macbook M3 and above, as of December 18, 2026

Impressive coding experience using [Splash](https://github.com/incoai/splash) as the local inference runner and [Pi](https://pi.dev/) as the coding agent on my MacBook Pro with an M4 Max and 36 GB of unified memory. I used this setup while working on a browser-based **Space Invaders** game.

Splash handled the local model and exposed it to Pi, while Pi worked in the project directory as a terminal coding agent. The combination made it possible to keep inference on the Mac and use the same agent workflow I would use with a remote model. The screenshot below captures Splash serving Qwen3.6-35B-A3B while Pi is open in the Space Invaders project.

![Splash running Qwen3.6-35B-A3B with Pi in the Space Invaders project](images/splash-pi-qwen3-6.png)

## What the screenshot shows

The captured Splash Activity panel reports **144 tokens/s** while answering, **1,828 tokens/s** reading prompts, **1.5 seconds** to first token, a **256K** context limit, and **22.7 GB** of memory. Splash lists `unsloth/Qwen3.6-35B-A3B-GGUF:UD-Q4_K_M` as running, with a 24 GB model size. These are readings from this run on this machine, not a general performance guarantee.

Pi is running in Splash's terminal area, and its working directory is the `09-sample-prompts/space-invaders/qwen3.6-35b-a3b` project. The image shows the active setup and project context; it is a snapshot rather than a recording of the game itself.

## Install Splash with the macOS desktop app

For the GUI desktop setup, download and install Splash from its DMG; no command-line installation of Splash is needed:

1. Open the [latest Splash release](https://github.com/incoai/splash/releases/latest) and download the macOS `.dmg` asset. The [Splash 1.8.2 DMG](https://github.com/incoai/splash/releases/download/1.8.2/Splash-1.8.2.dmg) is a direct release download.
2. Open the downloaded disk image.
3. Drag **Splash** into **Applications**, then launch it from Applications.
4. In Splash, download or add a compatible model and start it. The screenshot shows the model selected in Splash and the server running on port `8000`.

Check the [Splash release notes](https://github.com/incoai/splash/releases) for current macOS and Apple Silicon requirements before installing. Splash documents its desktop app for Apple M3 or newer and macOS 26.4 or later.

## Install Pi

Pi is a CLI coding agent. Install it from Terminal with either the official installer or npm. Pi currently requires Node.js 22.19 or newer; the installer can install Node.js if needed.

**Official installer:**

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

**Or install with npm:**

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

## Start 
- Start Splash by running the App.
- Download the required models. 
- Splash Desktop App (Server) to change working directory, then launch "coding" plus pick "Pi" as coding agent. 
- That's it, no need to proceed further instructions below.


You can start Pi from the code directory you want it to work in:

```bash
cd /path/to/space-invaders
pi
```

## Connect Pi to Splash

Start a model in Splash and confirm its local server is running. In the screenshot Splash reports port `8000`. Then configure Pi to use Splash's OpenAI-compatible local endpoint and the model name shown by Splash. The precise provider setup can vary with Pi's current configuration; refer to [Pi's provider documentation](https://docs.pi.dev/) and Splash's [API documentation](https://github.com/incoai/splash#use-the-api). Keep the endpoint on localhost for a local-only setup.

## Project links

- [Splash: local inference engine for Apple silicon](https://github.com/incoai/splash)
- [Pi: minimal, extensible coding agent](https://pi.dev/)
- [Space Invaders sample project](../../09-sample-prompts/space-invaders/)
