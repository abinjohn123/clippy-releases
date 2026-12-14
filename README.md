# Clippy

Clippy turns long videos (podcasts, interviews, talking-head videos) into short clips. You tell it
which video to use and what you want, and it finds the best moments, edits them and saves them as
video files.

This page only hosts Clippy's installer and releases.

## What you need

- A Mac with Apple Silicon (M1 or later)
- About 2.5 GB of free space
- Two API keys, which the installer asks for:
  - [OpenRouter](https://openrouter.ai/keys), for the AI that picks and edits clips
  - [AssemblyAI](https://www.assemblyai.com/app/api-keys), for transcribing your videos

## Install

Open **Terminal** (press ⌘ Space, type "Terminal", press Return), paste this line and press Return:

```bash
curl -fsSL https://github.com/abinjohn123/clippy-releases/releases/latest/download/install.sh | bash
```

The first install takes 5–10 minutes. When it's done, open a new Terminal window and type:

```bash
clippy
```

## Later

- `clippy update` installs the newest version.
- `clippy uninstall` removes Clippy from your Mac. Your videos and clips are kept.
- To change your API keys, run `open -e ~/.clippy/.env`, edit the file and save it.

If something goes wrong, send the message Terminal shows to whoever shared Clippy with you.
