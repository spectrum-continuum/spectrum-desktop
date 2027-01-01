<p align="center"><img src="icon.png" width="180" alt="Spectrum icon"></p>

<h1 align="center">Spectrum Desktop</h1>

<p align="center">Continuum's small AI model, running entirely on your Mac.</p>

<p align="center"><b>Version 1.0.1b (24)</b> · Beta · <a href="../../releases">Download</a> · <a href="CHANGELOG.md">Changelog</a></p>

## What it does

- **Private.** Your messages stay on your Mac. The internet is needed to sign in the first time, to download a model and to check for new versions.
- **Fast.** The models run on your Mac's graphics chip.
- **Small to install.** The app comes with no models. You choose which to download.
- **Saved chats.** Your conversations are kept on your Mac.
- **Shows its work.** See how long each reply took and how many tokens it used. A token is a word or part of a word.
- **Light and dark.** Dark to start with. Change it in Settings.

## Models

| Model | Download | What to expect |
|---|---|---|
| **M1.1** | about 640 MB | The default. M1, trained further on code and on not making things up. |
| **M1** | about 640 MB | The first full model. It remembers recent messages. |
| **M0.9** | about 640 MB | An earlier model. Only reads your latest message. |
| **P0.1** | about 32 MB | An early prototype. Often wrong, and only reads your latest message. |

Open **Settings** to download or uninstall a model.

## Requirements

- An account (email and password), free to create in the app
- A Mac with Apple silicon (M1 chip or later)
- About 1 GB of free memory while a model is replying

## Installing

1. Download the `.dmg` from [Releases](../../releases), open it and drag **Spectrum** to **Applications**.
2. The beta is not checked by Apple yet, so macOS blocks it the first time. Open **System Settings → Privacy & Security** and choose **Open Anyway**.
3. In Spectrum, create an account and confirm it from the email you get.
4. Open **Settings** and download a model.

## Version numbers

The version is followed by the build number in brackets: **1.0.1b (24)** is version 1.0.1, beta, build 24. The build number counts the changes made to the app.

## Good to know

Spectrum is a very small model. It can be wrong, repeat itself, or agree with something false, so check anything important.

## Credits

M1.1, M1 and M0.9 are built on [Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base) (Apache 2.0). The app uses [llama.cpp](https://github.com/ggml-org/llama.cpp) and [Tauri](https://tauri.app).

© Continuum Technologies
