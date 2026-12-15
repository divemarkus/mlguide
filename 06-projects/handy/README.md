# Handy: Free, offline speech to text for Mac

[Handy](https://github.com/cjpais/handy) is a free, open source desktop dictation app. Press a shortcut, speak, and Handy transcribes locally and pastes the text into the app that has focus. It supports macOS, Windows, and Linux.

## Why Handy is a strong free option

Handy is a compelling choice when you want speech input available across your Mac apps without a subscription or cloud transcription service:

- **Free and open source:** the project is MIT licensed.
- **Local transcription:** audio is processed on your computer using downloadable speech models; your voice does not need to be sent to a hosted transcription API.
- **System-wide dictation workflow:** hold a shortcut while speaking or toggle recording, then have the result pasted into your current text field.
- **Choice of models:** Whisper variants offer broad multilingual coverage; Parakeet V3 is a CPU-optimized alternative with automatic language detection.
- **Useful privacy and control features:** voice activity detection filters silence, and there are configurable shortcuts, model/language choices, history, and a dictionary. A Raycast integration can control Handy and manage several of those settings.
- **Cross-platform and extensible:** the same project works across desktop operating systems and supports integrations and transcription hooks.

“Best” depends on what you value. Handy stands out for combining no-cost use, local processing, open source, and convenient system-wide insertion. It is actively developed, so check the [current release notes](https://github.com/cjpais/Handy/releases) for changes and known issues.

## Recommended starting setup for your MacBook

Your MacBook notes describe Apple Silicon MacBook Pro systems, but do not identify the exact chip or memory. Speech models are much lighter than local LLMs, so begin with the model below and judge it with your own dictation before moving to a larger one.

| Setting | Recommended start | Why |
| --- | --- | --- |
| Install | Download the latest macOS release from [GitHub Releases](https://github.com/cjpais/Handy/releases). The project also lists `brew install --cask handy`; the cask is community maintained. | The release is the upstream download path. |
| Microphone | MacBook’s built-in mic, or a wired/USB mic in a quiet room | Avoids the Bluetooth headset microphone quality change described by the project. |
| Audio output | Keep your headphones/speakers as the Mac output; select the MacBook or external mic as Handy’s input | Bluetooth headsets can reduce playback quality or volume during recording when their mic is active. |
| Model | Start with **Whisper Small** for a quick baseline; try **Whisper Medium** if accuracy on names, punctuation, or mixed speech needs improvement. | Small is a practical first trial; Medium is a useful accuracy comparison. The project documents both and provides GPU acceleration for Whisper when available. |
| Language | Set the language you speak most often when your workflow is mostly one language; try automatic detection with Parakeet V3 if you regularly switch languages. | A fixed language is a sensible baseline; Parakeet is documented with automatic language detection. |
| Shortcut | Choose a comfortable hold-to-record shortcut using `Control`, `Option`, `Shift`, `Command`, or a regular key | Hold-to-record is easy to cancel by releasing. Avoid `fn`/Globe shortcuts if you use a third-party keyboard; macOS only exposes that key to Handy from Apple keyboards. |
| Paste method | Start with Handy’s default paste method; test it in the apps you use most | Different apps can handle simulated paste differently. Use the troubleshooting steps below if insertion is unreliable. |
| Post-processing | Leave it off initially | First assess raw transcription accuracy and latency; add text cleanup only if you want that extra step. |

Install Handy, launch it, grant microphone and Accessibility permissions when macOS requests them, then configure the shortcut in Settings. Start with short samples in Notes or a text editor and in your everyday target apps. Test a quiet room, normal speaking pace, your common names and technical terms, and a longer paragraph before settling on a model.

### Model selection in practice

- **Whisper Small:** first model to try for quick, everyday dictation.
- **Whisper Medium:** compare when Small misses words or specialized vocabulary. Try both on the same short sample; use whichever gives the better balance of accuracy and responsiveness on your particular Mac.
- **Whisper Turbo or Large:** consider only if the smaller models do not meet your accuracy needs. They use more storage and may take longer to process; test before making them your default.
- **Parakeet V3:** worth trying for CPU-focused operation and automatic language detection, especially if you switch languages. Check Handy’s Models settings for the available Parakeet variant and language support.

The right model is workload dependent; the repository does not publish a MacBook-specific benchmark that would justify promising a particular speed or accuracy on your hardware.

## macOS workflow and troubleshooting

### Shortcut behavior

Handy supports hold-to-record and toggle recording modes. On a MacBook keyboard, `fn`/Globe may work, but it will not trigger from many third-party keyboards. A shortcut built from standard modifiers is more reliable if you switch keyboards.

### Bluetooth audio

macOS may change Bluetooth headset playback quality or volume while using its microphone. To avoid that, keep the headset selected for output and choose the built-in MacBook mic or an external microphone in Handy.

### Text goes to the wrong place or old clipboard text is pasted

First confirm the desired app and text field still have focus when the recording finishes. Handy documents a clipboard timing issue where the transcript is correct in History but the target app receives earlier clipboard contents.

For that issue, open Handy’s settings and press `Cmd+Shift+D` to reveal Debug. On macOS, test **Reliable Paste (Beta)** with a clipboard paste method selected. It is experimental, so verify it in the affected app. If unavailable or ineffective, increase **Paste Delay (After)**; this delays restoration of the previous clipboard. **Paste Delay (Before)** instead delays sending the paste keystroke. These delay options apply to the standard paste path, not Reliable Paste.

### Local model downloads

Handy downloads models for local use. Internet access is needed for installation/model downloads and updates, but not for ordinary transcription after the model is available. The project documents the app data directory as:

```text
~/Library/Application Support/com.pais.handy/
```

If automatic model downloads are blocked, Handy’s README explains manually placing model files in the `models` subdirectory. Do not rename those files; restart Handy and select the model in **Settings → Models**.

## Privacy and trade-offs

Local inference means speech can remain on your Mac during transcription, which is a good fit for private notes, drafts, and day-to-day dictation. Downloads and optional integrations still involve network access, so use the app’s local transcription path and review any optional service before enabling it. Transcripts in History and model files are local application data; protect them with your normal Mac account and disk security practices.

Handy is a dictation utility, not a full transcription editor. It is strongest when you want to speak text directly into another app. If you need speaker diarization, team workflows, or a reviewed transcript workspace, those are separate requirements to evaluate.

## Sources

- [Handy GitHub repository and README](https://github.com/cjpais/handy)
- [Releases](https://github.com/cjpais/Handy/releases)
- [MIT license](https://github.com/cjpais/Handy/blob/main/LICENSE)
- [Homebrew cask](https://formulae.brew.sh/cask/handy)
