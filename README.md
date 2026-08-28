# 🎬 AI Video Assistant

> **Transcribe · Summarise · Extract Insights · Chat with Your Meetings**

An AI-powered meeting intelligence application that converts audio/video content into actionable information. The application accepts **YouTube URLs or local audio/video files**, generates an accurate transcript, summarizes the meeting, extracts key decisions and action items, and allows users to **ask questions about the meeting using Retrieval-Augmented Generation (RAG)**.

---

## ✨ Features

- 🎥 **YouTube & Local File Support**
  - Accepts YouTube URLs
  - Supports local audio/video files
  - Automatically converts input audio to WAV format

- 📝 **Automatic Transcription**
  - Uses **OpenAI Whisper** for English audio
  - Uses **Sarvam AI Speech-to-Text Translation** for Hinglish
  - Long audio is divided into manageable chunks for processing

- 📋 **AI Meeting Summarization**
  - Generates concise, professional meeting summaries
  - Uses a map-and-combine summarization pipeline for long transcripts

- ✅ **Action Item Extraction**
  - Identifies tasks discussed during the meeting
  - Extracts the responsible owner
  - Identifies deadlines when mentioned

- 🔑 **Key Decision Extraction**
  - Automatically identifies important decisions made during the meeting

- ❓ **Open Question Detection**
  - Identifies unresolved questions and topics requiring follow-up

- 💬 **Chat with Your Meeting**
  - Ask natural-language questions about the transcript
  - Uses RAG to retrieve relevant transcript sections
  - Answers are restricted to information found in the meeting transcript

- 🖥️ **Interactive Streamlit UI**
  - Modern dashboard interface
  - Pipeline progress indicators
  - Transcript viewer
  - Summary and insights cards
  - Interactive meeting chatbot

---

## 🏗️ System Architecture

```text
                ┌──────────────────────┐
                │   YouTube URL /      │
                │   Local Audio/Video  │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │   Audio Processing   │
                │  Download / Convert  │
                │      / Chunk         │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │    Transcription     │
                │                      │
                │ English → Whisper    │
                │ Hinglish → Sarvam    │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │      Transcript      │
                └──────────┬───────────┘
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
       ┌──────────┐  ┌────────────┐  ┌────────────┐
       │ Summary  │  │ Extraction │  │ RAG Engine │
       └──────────┘  └────────────┘  └──────┬─────┘
                                           │
                                           ▼
                                  ┌──────────────────┐
                                  │ Chroma Vector DB │
                                  └────────┬─────────┘
                                           │
                                           ▼
                                  ┌──────────────────┐
                                  │ Meeting Chatbot  │
                                  └──────────────────┘
```

---

## 🔄 Processing Pipeline

The complete pipeline consists of the following stages:

### 1. Input Processing

The application accepts either a YouTube URL or a local file.

For YouTube inputs, `yt-dlp` downloads the best available audio and FFmpeg converts it to WAV. Local files are directly converted to mono, 16 kHz WAV audio. 
The audio is then divided into **10-minute chunks** to make processing long recordings more manageable.

### 2. Speech-to-Text

The transcription engine uses two different approaches:

| Language | Engine |
|---|---|
| English | OpenAI Whisper |
| Hinglish | Sarvam AI |

Whisper runs locally using the configured Whisper model. For Hinglish, audio is sent to Sarvam's speech-to-text translation API, which produces an English transcript. 
Sarvam's synchronous API accepts audio of up to 30 seconds, so each chunk is further divided into **25-second pieces** before being sent to the API. 
### 3. Meeting Title Generation

The transcript is passed to a Mistral LLM which generates a short professional meeting title of up to 8 words.

### 4. Summarization

Long transcripts are split into chunks using a `RecursiveCharacterTextSplitter` with:

- Chunk size: **3000 characters**
- Chunk overlap: **200 characters**

Each chunk is summarized individually, after which the partial summaries are combined into a final professional bullet-point summary. 
### 5. Insight Extraction

The system uses separate LLM chains to identify:

**Action Items**
- Task description
- Owner
- Deadline

**Key Decisions**
- Important decisions made during the meeting

**Open Questions**
- Unresolved questions
- Topics requiring follow-up

These extraction chains are implemented using LangChain and Mistral. 
### 6. RAG-Based Meeting Chat

The transcript is split into smaller chunks and converted into vector embeddings using the **`all-MiniLM-L6-v2`** embedding model.

The embeddings are stored locally using **ChromaDB**. 
When a user asks a question:

```text
User Question
      ↓
Similarity Search
      ↓
Retrieve Top 4 Transcript Chunks
      ↓
Add Retrieved Context to Prompt
      ↓
Mistral LLM
      ↓
Answer
```

The RAG system explicitly instructs the LLM to answer **only from the retrieved meeting transcript context**. If the information is not present, it responds that the information could not be found in the transcript.

---

## 🛠️ Tech Stack

### AI / Machine Learning

- **OpenAI Whisper** — Speech-to-text
- **Sarvam AI** — Hinglish speech-to-text translation
- **Mistral AI** — LLM for summarization, extraction and question answering
- **Hugging Face Sentence Transformers** — Text embeddings

### RAG

- **LangChain**
- **ChromaDB**
- **RecursiveCharacterTextSplitter**
- **all-MiniLM-L6-v2**

### Audio / Video

- **yt-dlp**
- **FFmpeg**
- **PyDub**

### Application

- **Python**
- **Streamlit**
- **python-dotenv**

The main dependencies are listed in `Requirements.txt`, including Whisper, PyTorch, LangChain, ChromaDB, Sentence Transformers, Streamlit, and related packages. 
---

## 📁 Project Structure

```text
AI-Video-Assistant/
│
├── app.py                  # Streamlit application
├── main.py                 # CLI pipeline entry point
│
├── core/
│   ├── transcriber.py      # Whisper / Sarvam transcription
│   ├── summarizer.py       # Meeting summarization & title generation
│   ├── extractor.py        # Action items, decisions & questions
│   ├── rag_engine.py       # RAG pipeline
│   └── vector_store.py     # ChromaDB vector store
│
├── utils/
│   └── audio_processor.py  # Download, conversion & chunking
│
├── vector_db/              # Persistent Chroma vector database
│
├── Requirements.txt        # Python dependencies
├── packages.txt            # System dependency
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd AI-Video-Assistant
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Python dependencies

```bash
pip install -r Requirements.txt
```

### 4. Install FFmpeg

FFmpeg must be installed separately because it is required for audio/video processing. The project uses FFmpeg through PyDub and `yt-dlp`.

Make sure `ffmpeg` is available in your system `PATH`.

---

## 🔐 Environment Variables

Create a `.env` file in the project root:

```env
MISTRAL_API_KEY=your_mistral_api_key
SARVAM_API_KEY=your_sarvam_api_key

WHISPER_MODEL=small
SARVAM_STT_MODEL=saaras:v2.5
```

The application loads environment variables using `python-dotenv`.

---

## ▶️ Running the Application

### Streamlit Web App

Run:

```bash
streamlit run app.py
```

Then open the local Streamlit URL displayed in the terminal.

The UI allows you to:

1. Enter a YouTube URL or local file path
2. Select `English` or `Hinglish`
3. Click **Analyse**
4. View the generated title and summary
5. Review action items, decisions and open questions
6. Read the complete transcript
7. Chat with the meeting

The Streamlit application implements the complete processing pipeline and maintains chat history using Streamlit session state. 
---

## 💻 Command-Line Usage

The project also includes a CLI interface.

```bash
python main.py
```

You will be prompted for:

```text
Enter YouTube URL or local file path:
Language (english/hinglish):
```

After processing, the application displays:

- Meeting title
- Summary
- Action items
- Key decisions
- Open questions

It then enters an interactive mode where you can ask questions about the meeting transcript.

---

## 🧠 RAG Implementation

The RAG pipeline uses:

```text
Transcript
    ↓
Text Splitting
    ↓
Sentence Transformer Embeddings
    ↓
ChromaDB
    ↓
Similarity Retrieval
    ↓
Top 4 Relevant Chunks
    ↓
Mistral LLM
    ↓
Context-Aware Answer
```

The vector store uses:

- **Embedding model:** `all-MiniLM-L6-v2`
- **Vector database:** ChromaDB
- **Chunk size:** 500 characters
- **Chunk overlap:** 50 characters
- **Retriever:** Similarity search
- **Retrieved chunks:** 4

These settings are defined directly in the vector-store implementation. 
---

## 🔒 Grounded Question Answering

A key design feature is that the chatbot is instructed **not to use outside knowledge** when answering questions.

For example:

```text
User:
Who was responsible for preparing the presentation?

Assistant:
[Answer based on retrieved transcript context]
```

If the transcript does not contain the required information:

```text
I could not find this information in the meeting transcript.
```

This reduces the risk of the LLM inventing information that was not discussed in the meeting.

---

## 📊 Output

For every processed meeting, the system produces:

```text
┌─────────────────────────────┐
│       Meeting Title         │
├─────────────────────────────┤
│         Summary             │
├─────────────┬───────────────┤
│ Action Items│ Key Decisions │
├─────────────┴───────────────┤
│       Open Questions        │
├─────────────────────────────┤
│       Full Transcript       │
├─────────────────────────────┤
│       RAG Chatbot           │
└─────────────────────────────┘
```

The application stores these outputs together with the RAG chain as the result of the processing pipeline.

---

## 🚀 Future Improvements

Potential extensions to the current implementation include:

- 👥 Speaker diarization
- ⏱️ Timestamped transcripts
- 📄 PDF/TXT report export
- 📧 Automatic meeting follow-up emails
- 📅 Calendar/task integration
- 🎯 Automatic task tracking
- 🌐 Support for additional languages
- 💾 Persistent multi-meeting history
- 🔍 Search across multiple meetings
- 🎙️ Real-time meeting transcription
- 📊 Meeting analytics and sentiment analysis

---

## ⚠️ Notes

- Whisper runs locally and therefore requires sufficient CPU/RAM depending on the selected model.
- Sarvam API access requires a valid `SARVAM_API_KEY`.
- Mistral-powered features require a valid `MISTRAL_API_KEY`.
- FFmpeg must be installed separately.
- The current RAG implementation creates a vector store from the processed transcript.

---

## 📌 Project Highlights

This project demonstrates the integration of several modern AI components into a complete end-to-end application:

**Speech → NLP → LLM → Embeddings → Vector Database → RAG → Interactive UI**

It combines traditional audio processing with modern LLM and retrieval techniques to transform long-form meeting/video content into **structured, searchable and actionable information**.

---

## 👩‍💻 Author

**Sanjana Nimmagadda**

Built using Python, LangChain, Mistral AI, Whisper, ChromaDB, Hugging Face and Streamlit.