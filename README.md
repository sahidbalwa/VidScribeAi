# 🎬 VidScribeAi — Meeting Intelligence Platform

VidScribeAi is a next-generation, high-performance meeting intelligence and video analysis application. It automates the extraction, transcription, summarisation, and semantic exploration of audio and video content. Powered by local deep learning models (OpenAI Whisper) and advanced retrieval systems (LangChain RAG + Chroma), VidScribeAi turns any video file or YouTube URL into a fully interactive, searchable knowledge base.

---

## ✨ Key Features

- **🌐 Dual Source Input:** Seamlessly ingest YouTube video URLs or direct local media files (MP4, WAV, MP3, etc.).
- **⚙️ Bulletproof Audio Processing:** Automatically converts, sanitizes, and chunks large audio sources using custom-engineered pipelines designed to prevent file-system conflicts on Windows environments.
- **🎙️ Local Speech-to-Text:** Converts audio into precise transcripts locally utilizing OpenAI Whisper and PyTorch—no external API keys required for transcription.
- **📋 Automated Insights Extraction:** Generates structured, high-value summaries:
  - **🏷️ Smart Titles:** Dynamically creates clean, context-appropriate meeting titles.
  - **📋 Summaries:** Distills complex discussions into readable core points.
  - **✅ Action Items:** Identifies tasks, assignments, and follow-ups.
  - **🔑 Key Decisions:** Extracts critical outcomes and decisions made during the session.
  - **❓ Open Questions:** Tracks unsolved topics and queries.
- **💬 Semantic RAG Chat (Chat-with-Video):** Features a Retrieval-Augmented Generation (RAG) conversational engine powered by `langchain-chroma` and HuggingFace embeddings. Ask natural language questions and chat interactively with your transcript!

---

## 🛠️ Tech Stack

- **Frontend Interface:** Streamlit (Custom futuristic dark-grid theme)
- **Transcription Backend:** OpenAI Whisper (Local PyTorch runtime)
- **LLM Orchestration:** LangChain (LCEL)
- **Vector Database:** ChromaDB (`langchain-chroma`)
- **Embeddings Model:** HuggingFace `sentence-transformers`
- **Audio Manipulation:** `pydub` + `yt-dlp` (Video Acquisition) + Gyan FFmpeg

---

## 🚀 Installation & Local Setup

VidScribeAi uses `uv` for lightning-fast Python packaging and dependency resolution.

### 1. Prerequisites
Make sure you have Python 3.10+ installed on your system.

### 2. Setup Virtual Environment
Initialize and activate your virtual environment:
```powershell
# Create venv if not already present
uv venv

# Activate on Windows
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies
Install all required libraries using `uv` or `pip`:
```powershell
uv pip install -r Requirements.txt
```

### 4. FFmpeg Requirements
This project depends heavily on `ffmpeg` and `ffprobe` for audio conversions and downloads. 
- *Windows Setup:* The binaries are automatically hosted locally under `.venv\Scripts\` so you do not need to do any system-wide path configurations! The app dynamically resolves them.

---

## 💻 Running the Application

VidScribeAi can be run in two modes:

### A. Elegant Web UI (Streamlit)
To start the futuristic, responsive web application:
```powershell
streamlit run app.py
```
Open your browser and navigate to `http://localhost:8501`.

### B. Command Line Interface (CLI)
For a terminal-based interface:
```powershell
python main.py
```

---

## 📂 Project Structure

```
AI-Video-Assistant/
│
├── .venv/                      # Python virtual environment (contains local FFmpeg binaries)
├── core/                       # Core analytical pipelines
│   ├── transcriber.py          # Whisper speech-to-text runner
│   ├── summarizer.py           # LLM summary generator
│   ├── extractor.py            # Action item, decision & question parsers
│   └── rag_engine.py           # RAG retrieval system setup & chat handlers
│
├── utils/                      # Helper utility modules
│   └── audio_processor.py      # Audio downloader, converter & chunker (w/ robust FFmpeg binding)
│
├── app.py                      # Main Streamlit Web GUI
├── main.py                     # CLI entry point
├── Requirements.txt            # Package manifest
└── README.md                   # Project documentation
```

---

## 🔒 Environment Configurations
Create a `.env` file in the root directory to store your API keys:
```env
MISTRAL_API_KEY=your_mistral_api_key_here
WHISPER_MODEL = "small"
SARVAM_API_KEY =your_sarvam_api_key_here
SARVAM_MODEL = "saaras:v2.5"
```
*(The LLM orchestration uses Mistral AI by default; make sure your API key is correctly configured for summaries and RAG chat functionality).*
