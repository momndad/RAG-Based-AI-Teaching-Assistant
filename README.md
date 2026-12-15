# 🎓 RAG-Based AI Teaching Assistant

An AI-powered teaching assistant built using **Retrieval-Augmented Generation (RAG)** and **Large Language Models (LLMs)**. It helps students ask course-related questions and receive context-aware answers with relevant lecture references and timestamps.

---

## 🚀 Features

- 🤖 AI-powered question answering using RAG
- 🔍 Semantic search using cosine similarity
- 🎙️ Automated audio transcription using Whisper
- 🧠 Local LLM integration using Ollama
- ⏱️ Lecture references with timestamps
- 📹 Integrated video and audio player
- 📂 Upload and manage lecture materials
- 🎨 Interactive and responsive web interface

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python
- **LLM:** Llama 3.2, Ollama
- **Embeddings:** BGE-M3
- **Audio Processing:** Whisper, FFmpeg
- **Libraries:** NumPy, Pandas, Scikit-learn, Joblib

---

## 🧩 System Workflow

Course Videos → Audio Extraction → Whisper Transcription → Text Chunking → Vector Embeddings → Semantic Search → LLM Response

---

## ⚙️ How to Run

1. Install the required dependencies:

   `pip install -r requirements.txt`

2. Download Ollama models:

   `ollama pull bge-m3`

   `ollama pull llama3.2`

3. Run the application:

   `python app.py`

4. Open http://localhost:8000 in your browser.

---

## 🌟 Key Highlights

- End-to-end RAG implementation
- Context-aware AI response generation
- Retrieval of the top five relevant transcript chunks
- Local AI processing without paid APIs
- Timestamp-based lecture navigation

---

## 🔮 Future Improvements

- Vector database integration
- Automatic indexing of new lectures
- AI-generated quizzes and summaries
- Conversational memory
- Multi-course support

---

## 👩‍💻 Author

**Mitalee Ghadge**

---

## ⭐ Support

If you find this project useful, give it a ⭐ on GitHub!

The website stores media in your current browser when its storage is available. Use the same browser profile and URL to find it later. The preview supports media playback too, though some browsers allow only session storage for locally opened HTML files. Original course videos and audio were not part of the supplied project.

Adding a file makes it available for playback. To include the content of a new lecture in AI answers, transcribe it and rebuild the index using the existing scripts, then restart the Python app.
