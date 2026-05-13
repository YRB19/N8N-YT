# 🎨 Comic Style Story Video Generator — n8n Workflow

> Automatically convert story chapter text files into fully-rendered **comic-style videos** with AI-generated images, voice narration, subtitles, and auto-upload to YouTube & Google Drive — triggered via Telegram.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Workflow Architecture](#workflow-architecture)
- [Pipeline Stages](#pipeline-stages)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Triggers](#triggers)
- [Node Reference](#node-reference)
- [Output Structure](#output-structure)
- [Usage](#usage)
- [Notes & Limitations](#notes--limitations)

---

## Overview

This is an **n8n automation workflow** (`Comic_Style_Final_Working.json`) that takes a plain-text story chapter and fully automates the production of a narrated comic-book-style video. The pipeline handles everything from scene splitting to final upload — no manual editing required.

**What it does, end to end:**

1. Reads a `.txt` story chapter from disk
2. Splits it into scenes (~150 words each)
3. Analyzes character clothing & emotion per scene using a local LLM
4. Generates a visual image prompt per scene
5. Renders a comic-style image using a local diffusion model
6. Synthesizes narration audio using Orpheus TTS
7. Generates SRT subtitle files per scene
8. Encodes each scene as an `.mp4` clip using FFmpeg
9. Concatenates all clips into a final video
10. Uploads the final video to **YouTube** and **Google Drive**
11. Sends a **Telegram notification** on completion

---

## Tech Stack

| Category | Tool / Service |
|---|---|
| **Automation Platform** | [n8n](https://n8n.io) |
| **Trigger & Notifications** | [Telegram Bot API](https://core.telegram.org/bots/api) |
| **Local LLM (Prompts & Character Analysis)** | [Ollama](https://ollama.com) + `gemma4:e4b` |
| **Image Generation** | [Ollama](https://ollama.com) + `x/flux2-klein:4b` (local diffusion) |
| **Text-to-Speech** | [Orpheus TTS](https://github.com/canopyai/Orpheus-TTS) (local, voice: `leo`) |
| **Video Encoding & Concatenation** | [FFmpeg](https://ffmpeg.org) |
| **Cloud Storage** | [Google Drive API](https://developers.google.com/drive) |
| **Video Platform** | [YouTube Data API v3](https://developers.google.com/youtube/v3) |
| **Scripting Language** | Node.js (n8n Code nodes) |

---

## Workflow Architecture

```
[ Trigger ]
     │
     ▼
[ Story Config ] ──► [ Read Chapter File ] ──► [ Show Stats ]
                                                      │
                                                      ▼
                                           [ Create Output Dirs ]
                                                      │
                                                      ▼
                                              [ Scene Splitter ]
                                                      │
                                                      ▼
                                         [ Character Analyser (LLM) ]
                                                      │
                                                      ▼
                                          [ Telegram Approval Gate ]
                                                      │
                                              ┌───────┘
                                              ▼
                                    ┌─[ Loop Over Scenes ]─┐
                                    │                      │
                              ┌─────┼─────┐                │
                              ▼     ▼     ▼                │
                         [Gemma] [TTS] [Image]             │
                         Prompt  Audio  Gen                 │
                              │     │     │                 │
                              └──┬──┘     │                 │
                                 ▼        ▼                 │
                           [ Gen SRT ] [Encode Clip]        │
                                 └────────┬────────┘        │
                                          ▼                 │
                                  [ Scene Update Msg ]      │
                                          │                 │
                                          └───────────► repeat ┘
                                                      │
                                                      ▼
                                       [ Concatenate Final Video ]
                                                      │
                                          ┌───────────┼───────────┐
                                          ▼           ▼           ▼
                                   [ YouTube ]  [ G-Drive ]  [ Telegram
                                    Upload       Upload      Done Msg ]
```

---

## Pipeline Stages

### 1. Trigger
The workflow supports three trigger modes:
- **Telegram message** — send a message to the bot to kick off the pipeline
- **Schedule** — run automatically on a cron schedule
- **Manual** — execute directly from the n8n editor

### 2. Story Config
All configurable parameters are set in a single `Set` node, making the workflow easy to customize without touching code.

### 3. Read & Validate Chapter
Reads the `.txt` chapter file, validates it (minimum 100 characters), computes word count, estimated scene count, and expected processing time.

### 4. Scene Splitting
Splits the story into scenes of approximately **150 words** each, respecting paragraph boundaries. Each scene gets its own audio, image, subtitle, and clip filenames.

### 5. Character Analysis (LLM)
Sends batches of 5 scenes to a local **Gemma 4** model via Ollama. The model tracks character continuity — clothing, emotional state, body language — across all scenes and carries forward state when a scene doesn't introduce changes.

### 6. Approval Gate
Before committing compute resources, the bot sends a **Telegram approval message** with chapter stats. You have 60 minutes to approve or deny the run.

### 7. Per-Scene Loop
For each scene, in parallel:
- **Gemma Prompt** — generates a detailed comic-style image prompt
- **Orpheus TTS** — synthesizes narration audio (MP3)
- **Flux2-Klein Image Gen** — renders a comic-book image (PNG) via local diffusion

### 8. SRT Generation
Generates time-stamped subtitle (`.srt`) files per scene, synced to the TTS audio duration.

### 9. Scene Clip Encoding
FFmpeg combines the image + audio + subtitles into a single `.mp4` scene clip.

### 10. Final Assembly & Upload
All clips are concatenated into a final video, which is then uploaded to:
- **YouTube** (via YouTube Data API v3)
- **Google Drive** (to the configured folder)

A final **Telegram notification** confirms success with chapter title and duration.

---

## Prerequisites

Before importing the workflow, ensure the following are running and accessible:

### Local Services
| Service | Default Port | Notes |
|---|---|---|
| **n8n** | `5678` | Self-hosted instance |
| **Ollama** | `11434` | With `gemma4:e4b` and `x/flux2-klein:4b` pulled |
| **Orpheus TTS** | (local HTTP) | Running as a local API server |
| **FFmpeg** | — | Must be in system `PATH` |

### Pull Required Ollama Models
```bash
ollama pull gemma4:e4b
ollama pull x/flux2-klein:4b
```

### n8n Credentials Required
Configure the following credentials inside n8n before activating the workflow:

| Credential | Used By |
|---|---|
| `telegramApi` | Telegram Trigger, all notification nodes |
| Google OAuth2 | Google Drive upload node |
| YouTube OAuth2 | YouTube upload node |

---

## Configuration

All workflow parameters live in the **`Story Config`** node. Edit this single node to change behaviour:

| Parameter | Default Value | Description |
|---|---|---|
| `chapterFilePath` | `/Users/yoboxo/story_chapters/chapter_01.txt` | Path to your `.txt` chapter file |
| `chapterTitle` | `Chapter 1 - The Day Everything Changed` | Title shown in notifications and video metadata |
| `orpheusVoice` | `leo` | TTS voice ID for Orpheus |
| `imageStylePrefix` | `comic book panel, bold ink outlines, cel-shaded...` | Style prefix prepended to every image prompt |
| `gemmaModel` | `gemma4:e4b` | Ollama model for prompt and character analysis |
| `zimageModel` | `x/flux2-klein:4b` | Ollama model for image generation |
| `outputDir` | `/tmp/story_video` | Local scratch directory for generated files |
| `gdriveFolderId` | `root` | Google Drive folder ID for final upload |

---

## Triggers

| Trigger Node | Type | Description |
|---|---|---|
| `Telegram Trigger` | `telegramTrigger` | Activates on any incoming Telegram message to the bot |
| `Schedule Trigger` | `scheduleTrigger` | Cron-based automatic run |
| `When clicking 'Execute workflow'` | `manualTrigger` | One-click execution from the n8n UI |

> The configured Telegram Chat ID is used for both receiving triggers and sending all progress/approval/completion notifications.

---

## Node Reference

| Node Name | Type | Purpose |
|---|---|---|
| `Telegram Trigger` | telegramTrigger | Entry point via Telegram |
| `Schedule Trigger` | scheduleTrigger | Entry point via cron |
| `When clicking 'Execute workflow'` | manualTrigger | Entry point via UI |
| `Story Config1` | set | Central config — all parameters here |
| `Read Chapter File1` | code | Reads & validates the `.txt` file |
| `Show Chapter Stats1` | code | Logs word count, scene count, ETA |
| `Create Output Dirs1` | code | Creates `/audio`, `/images`, `/srt`, `/clips` subdirs |
| `Spliter1` | code | Splits story into ~150-word scenes |
| `Character Analyser1` | code | Tracks character state via Gemma (Ollama) |
| `Approval for loop to start2` | telegram | Sends approval request, waits up to 60 min |
| `Loop Over Scenes1` | splitInBatches | Iterates over all scenes one at a time |
| `Gemma Prompt2` | code | Generates image prompt via Gemma |
| `Orpheus TTS1` | code | Generates narration audio via Orpheus TTS |
| `Generate Image2` | code | Renders comic image via Flux2-Klein |
| `Generate SRT1` | code | Creates `.srt` subtitle file for scene |
| `Encode Scene Clip1` | code | Encodes scene to `.mp4` using FFmpeg |
| `Update after each scene2` | telegram | Sends per-scene progress notification |
| `Concatenate Final Video1` | code | Merges all clips into final `.mp4` |
| `Read Video for Upload1` | code | Reads final video binary for upload |
| `Upload to YouTube1` | youTube | Uploads final video to YouTube |
| `Upload file` | googleDrive | Uploads final video to Google Drive |
| `Done Notification` | telegram | Sends completion message with chapter info |
| `Merge`, `Merge1`...`Merge6` | merge | Flow control / branch merging nodes |
| `Combine` | code | Combines scene outputs before final assembly |

---

## Output Structure

The workflow generates the following file structure under `outputDir`:

```
/tmp/story_video/
├── audio/
│   ├── scene_001.mp3
│   ├── scene_002.mp3
│   └── ...
├── images/
│   ├── scene_001.png
│   ├── scene_002.png
│   └── ...
├── srt/
│   ├── scene_001.srt
│   ├── scene_002.srt
│   └── ...
└── clips/
    ├── clip_001.mp4
    ├── clip_002.mp4
    └── ...
final_video.mp4   ← uploaded to YouTube & Google Drive
```

---

## Usage

### 1. Import the Workflow
In your n8n instance:
```
Settings → Import Workflow → Upload Comic_Style_Final_Working.json
```

### 2. Configure Credentials
Set up Telegram, Google Drive, and YouTube credentials in n8n's credential manager.

### 3. Update Story Config
Open the `Story Config1` node and update:
- `chapterFilePath` → path to your story `.txt` file
- `chapterTitle` → title for your chapter
- `gdriveFolderId` → target Google Drive folder ID (or keep `root`)

### 4. Start Ollama Models
```bash
ollama serve
# in another terminal:
ollama run gemma4:e4b
```

### 5. Activate the Workflow
Toggle the workflow to **Active** in n8n, then trigger it via Telegram, schedule, or the manual button.

### 6. Approve via Telegram
When the bot sends the approval message, tap **Approve** to begin scene generation. You have **60 minutes** before the request times out.

---

## Notes & Limitations

- **Processing time** scales linearly with scene count. Expect roughly `(scenes × 2) + TTS time + 8 minutes` total.
- The **Gemma character analyser** uses batches of 5 scenes. If Ollama times out (90s per batch), character state is carried forward from the previous scene.
- Image generation uses a **local Flux2-Klein model** — GPU is strongly recommended for reasonable speed.
- The `outputDir` (`/tmp/story_video`) is cleared between runs if you re-run; back up any outputs you want to keep.
- Telegram Chat ID is hardcoded in node parameters — update it to match your bot and user ID.
- The workflow was built and tested on **macOS** (note the `/Users/yoboxo/` default path). Adjust paths for Linux/Windows deployments.

---

## License

This workflow is provided as-is. Adapt freely for personal or commercial projects.
