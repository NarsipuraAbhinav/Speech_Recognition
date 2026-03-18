# 🎙️ Speech Recognition — Audio to Text Transcription

A Python-based speech recognition project that converts audio files into accurate text transcripts using a Jupyter Notebook. Demonstrated on a real-world **Marketplace podcast** episode, the project produces a complete, readable transcription saved to a text file.

---

## 📌 Overview

This project takes MP3 audio files as input and transcribes the spoken content into text using a speech recognition pipeline. The included sample audio is a full episode of the **Marketplace** podcast (American Public Media) covering Elon Musk's acquisition of Twitter, inflation, and shareholder value — resulting in a detailed, multi-paragraph transcript.

---

## 📁 Repository Structure

```
Speech_Recognition/
│
├── voice.ipynb              # Main notebook: audio loading & transcription pipeline
│
├── marketplace.mp3          # Sample audio clip (short excerpt)
├── marketplace_full.mp3     # Sample audio file (full podcast episode)
│
└── transcript.txt           # Output: generated text transcript of the audio
```

---

## ⚙️ How It Works

The transcription pipeline follows these steps:

1. **Load** the MP3 audio file into the notebook
2. **Process** the audio using a speech recognition engine
3. **Transcribe** the spoken words into raw text
4. **Save** the resulting transcript to `transcript.txt`

The included `transcript.txt` is a full transcription of a Marketplace podcast episode, covering topics like the Elon Musk–Twitter deal, inflation disparities across income groups, and the history of shareholder value maximization.

---

## 🚀 Getting Started

### 1. Prerequisites

Install the required Python libraries:

```bash
pip install SpeechRecognition pydub jupyter
```

> **Note:** For MP3 support, `pydub` requires `ffmpeg` to be installed on your system.

**Install ffmpeg:**

- **Windows:** Download from [ffmpeg.org](https://ffmpeg.org/download.html) and add to PATH
- **macOS:** `brew install ffmpeg`
- **Linux:** `sudo apt install ffmpeg`

### 2. Clone the Repository

```bash
git clone https://github.com/NarsipuraAbhinav/Speech_Recognition.git
cd Speech_Recognition
```

### 3. Run the Notebook

```bash
jupyter notebook voice.ipynb
```

Run all cells to transcribe the included audio file. The output will be saved to `transcript.txt`.

---

## 🎧 Sample Audio

The project includes two sample MP3 files from a **Marketplace** (American Public Media) podcast episode aired on April 25, 2022. The episode covers:

- Elon Musk's acquisition of Twitter for $54.20 per share
- Inflation and its disproportionate impact on low-income households
- The history of shareholder value maximization in American capitalism

The generated `transcript.txt` is a complete, continuous transcription of this episode — demonstrating the pipeline's ability to handle long-form, real-world audio content.

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Notebook:** Jupyter
- **Speech Recognition:** `SpeechRecognition` library (Google Web Speech API or offline engine)
- **Audio Processing:** `pydub`, `ffmpeg`
- **Input Format:** MP3
- **Output Format:** Plain text (`.txt`)

---

## 💡 Usage with Your Own Audio

To transcribe a different audio file, replace the input file path in `voice.ipynb` with your own MP3:

```python
# In voice.ipynb, update the file path:
audio_file = "your_audio.mp3"
```

Then re-run all cells to generate a new transcript.

---
