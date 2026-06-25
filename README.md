# RecapAI

Turn any meeting, call, interview, or video into a transcript, a summary, extracted action items/decisions/open questions, and a chat interface you can ask questions against.

Works with:
- **YouTube URLs** — webinars, interviews, lectures, conference talks
- **Uploaded recordings** — Google Meet / Zoom / Teams exports, voice memos, podcast files (`.mp3`, `.wav`, `.m4a`, `.mp4`, `.mov`, `.mkv`)
- **Local file paths** — anything already on disk.

Supports **English** and **Hinglish** (Hindi-English mixed) audio.

---

## How it works

```
Source (URL / upload / path)
        │
        ▼
  Audio Processing   →  download / convert to WAV, chunk into segments
        │
        ▼
  Transcription      →  Whisper (English) or Sarvam AI (Hinglish → English)
        │
        ▼
  Title + Summary     →  Mistral LLM (map-reduce over transcript chunks)
        │
        ▼
  Extraction          →  Action items · Key decisions · Open questions
        │
        ▼
  RAG Engine          →  Chroma vector store (per-session, isolated) + Mistral
        │
        ▼
  Chat with your recording
```

Each analysis run gets its **own isolated vector store**, so chatting about one recording never mixes in content from a different one.

---

## Project structure

```
.
├── app.py                   # Streamlit UI — entry point
├── core/
│   ├── transcriber.py        # Whisper / Sarvam transcription
│   ├── summarize.py          # Title + summary generation (Mistral)
│   ├── extractor.py          # Action items / decisions / questions (Mistral)
│   ├── rag_engine.py         # RAG chain build + question answering
│   └── vector_store.py       # Chroma vector store (per-session isolation)
└── utils/
    └── audio_process.py      # YouTube download, format conversion, chunking
```

---

## Setup

### 1. Prerequisites

- Python 3.10+
- [ffmpeg](https://ffmpeg.org/download.html) installed and on your PATH (or see env var below)

### 2. Install dependencies

```bash
pip install streamlit python-dotenv yt-dlp pydub openai-whisper requests \
            langchain-mistralai langchain-core langchain-text-splitters \
            langchain-chroma langchain-community
```

### 3. Environment variables

Create a `.env` file in the project root:

```env
# Required — used for summarization, title generation, extraction, and RAG chat
MISTRAL_API_KEY=your_mistral_api_key

# Required only if you use Hinglish transcription
SARVAM_API_KEY=your_sarvam_api_key

# Optional — defaults shown
WHISPER_MODEL=small                # tiny | base | small | medium | large
SARVAM_STT_MODEL=saaras:v2.5

# Optional — only needed if ffmpeg isn't on your PATH
# and isn't at the default C:/ffmpeg/bin (Windows)
FFMPEG_DIR=C:/ffmpeg/bin
```

### 4. Run

```bash
streamlit run app.py
```

---

## Using the app

1. In the sidebar, choose a source type: **YouTube URL**, **Upload file**, or **Local file path**.
2. Pick the language (**english** or **hinglish**).
3. Click **⚡ Analyse** and watch the live progress panel — audio processing → transcription → title → summary → extraction → RAG setup.
4. Once done, you'll see:
   - 📋 **Summary**
   - 📝 **Full transcript** (with download button)
   - ✅ **Action items**
   - 🔑 **Key decisions**
   - ❓ **Open questions**
   - 💬 A chat box to ask questions about the recording

---

## Notes

- **Transcription is the slowest step**, especially for long recordings — this is expected, not a hang.
- If a single audio chunk fails to transcribe, it's marked as a gap and the rest continues; the whole run only fails if *every* chunk fails.
- Vector store collections older than 7 days are automatically cleaned up from the `vector_db/` folder.
- `downloads/` and `vector_db/` are created automatically on first run.

## License

Add your preferred license here (e.g. MIT).
