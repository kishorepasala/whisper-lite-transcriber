# 🎙️ Whisper-Lite Speech Transcriber

A **lightweight, local speech-to-text** project powered by [OpenAI Whisper](https://github.com/openai/whisper), designed to run efficiently on **Apple Silicon (M1/M2)** using PyTorch's **MPS backend**.

---

## 🧠 Overview

Whisper-Lite enables **automatic transcription** of audio files into text, all **offline**, without relying on external APIs.  
It’s minimal by design — ideal for personal transcription tools, research pipelines, or as a base for future ASR (Automatic Speech Recognition) applications.

---

## ⚙️ Core Workflow

### 🔹 Step 1: Audio Input
- Accepts most common audio formats — `.mp3`, `.wav`, `.m4a`, `.flac`.
- Automatically converts input to `.wav` using **ffmpeg** for consistent processing.
- Verifies file duration, sampling rate, and audio integrity before transcription.

### 🔹 Step 2: Model Loading
- Loads a Whisper model (`tiny`, `base`, `small`, `medium`, `large`) using **openai-whisper**.
- Detects if **Apple Metal (MPS)** is available → runs on GPU for faster inference.
- Falls back to CPU automatically if GPU acceleration is unavailable.

### 🔹 Step 3: Transcription
- Feeds the audio file into the Whisper model.
- Generates transcribed text in segments, preserving timestamps.
- Displays progress (via terminal `tqdm` or Streamlit progress bar).
- Handles multi-language detection automatically.

### 🔹 Step 4: Post-processing
- Cleans text output (punctuation, capitalization).
- Formats timestamps for SRT/JSON export.
- Optionally merges short segments into readable paragraphs.

### 🔹 Step 5: Output & Export
- Saves results in `/data/output/` as:
  - `.txt` — raw transcription
  - `.json` — structured output (timestamps, text, confidence)
  - `.srt` — subtitle format for videos
- Displays a summary including:
  - Model used  
  - Processing time  
  - Detected language  
  - File duration  

---

## 🏗️ Project Structure

whisper-lite-transcriber/
│
├── app/
│ ├── main.py # Entry point for CLI or Streamlit app
│ ├── transcriber/
│ │ ├── transcriber.py # Core Whisper transcription logic
│ │ ├── utils.py # Audio preprocessing & file utilities
│ ├── models/
│ │ ├── model_loader.py # Model loading, caching, and device management
│ ├── init.py
│
├── data/
│ ├── samples/ # Input audio files
│ ├── output/ # Transcribed text, JSON, or SRT files
│
├── requirements.txt
├── README.md
└── .env


---

## 🧩 Requirements

### 🔧 Dependencies
Install using:
```bash
pip install -r requirements.txt
