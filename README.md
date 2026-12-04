# ClearScript AI

**Local speech-to-text with LLM context correction for lecture and seminar recordings.**

ClearScript AI is a desktop app that transcribes audio on your own machine with OpenAI Whisper. Google Gemini then corrects the transcript using keywords and context that you supply. Technical terms and proper nouns come out right, and the result is split into readable paragraphs.

> 강의·세미나 녹음을 로컬 Whisper로 받아 적고, 사용자가 입력한 키워드와 맥락을 참고해 Gemini가 전문 용어·고유 명사·문단을 교정하는 데스크톱 앱입니다.

## Why

General-purpose speech recognition keeps getting domain vocabulary wrong in academic recordings. English technical terms spoken in a Korean lecture are a common case: *Auffusion* becomes “어퓨전” and *CLAP* becomes “클랩”. ClearScript adds a second, context-aware pass, so a few keywords from the user are enough to fix these errors across the whole transcript.

| Whisper transcript | After context correction (keywords: `Auffusion, Cross-Attention, CLAP`) |
|---|---|
| 어퓨전의 크로스 어텐션과 클랩 점수를 비교했습니다 | **Auffusion**의 **Cross-Attention**과 **CLAP** 점수를 비교했습니다 |

<sub>Illustrative example of the correction step.</sub>

## How it works

```mermaid
flowchart LR
    A["Audio file<br/>mp3 · m4a · wav"] --> B["Whisper small<br/>local, CUDA if available"]
    B --> C["Raw transcript"]
    C --> D["Gemini 2.5 Flash<br/>+ user context and keywords"]
    D --> E["Corrected text<br/>terms · spacing · paragraphs"]
    E --> F["Save as .txt"]
```

1. **Transcription (local).** Whisper `small` runs on your machine, so the audio file is never uploaded. The transcription language is set to Korean (`language="ko"`).
2. **Context correction.** Only the transcript text is sent to Gemini 2.5 Flash, together with the context and keywords you entered. The prompt asks Gemini to fix proper nouns, typos, grammar and spacing, and to split the text into indented paragraphs. It also tells Gemini not to add headings, greetings or commentary.
3. **Output.** The corrected text streams into the app as it is generated. You can then save it as a `.txt` file.

## Features

- **Local speech recognition.** Audio stays on your computer, and NVIDIA GPUs (CUDA) are used when available.
- **Keyword-guided correction.** Domain terms and names are fixed with a short list of keywords and an optional description of the recording.
- **Desktop GUI.** Dark-mode interface built with CustomTkinter, with drag-and-drop file input (TkinterDnD2) and live progress logs.
- **Standalone build.** Packaged with PyInstaller as a single Windows executable that bundles the Whisper engine and CUDA libraries.

## Getting started

### Requirements

- Python 3.11
- [FFmpeg](https://ffmpeg.org/) on your `PATH`: `winget install ffmpeg` (Windows) or `brew install ffmpeg` (macOS)
- A Google Gemini API key, free from [Google AI Studio](https://aistudio.google.com/)
- Optional: an NVIDIA GPU with CUDA for faster transcription

### Install and run

```bash
git clone https://github.com/freeycfreeyc/ClearScript-AI-Smart-Audio-Transcriber-Refiner.git
cd ClearScript-AI-Smart-Audio-Transcriber-Refiner

pip install -r requirements.txt
python app.py
```

### Usage

1. Paste your Gemini API key into the key field. It is kept in memory for the session and is not written to disk.
2. Drag an audio file onto the window, or click to choose one.
3. Optionally describe the recording, such as "AI seminar on text-to-audio models", and list key terms.
4. Click start. The Whisper log appears first, followed by the corrected text as it streams in.
5. Click **다운로드** to save the result as a `.txt` file.

### Windows build

A single-file Windows executable with GPU support is available. It is about 2.7 GB because it bundles the AI engine and CUDA libraries, and it needs no Python installation.

[Download (Google Drive)](https://drive.google.com/file/d/1n2WWV_7UvMRO-EtfzS-A1UyY9unB66Y-/view?usp=drive_link)

## Tech stack

| Part | Tool |
|---|---|
| Language | Python 3.11 |
| Speech recognition | OpenAI Whisper (`small`, local) |
| Context correction | Google Gemini 2.5 Flash API |
| GUI | CustomTkinter, TkinterDnD2 |
| Packaging | PyInstaller (with CUDA) |

## Project

Personal project, April 2026. Designed, built and packaged by [Wonseok Kim](https://github.com/freeycfreeyc), School of Artificial Intelligence, Chonnam National University.
