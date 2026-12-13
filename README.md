# RAG based AI teaching assistant

A local AI teaching assistant for the Sigma Web Development course. It reuses your supplied course embeddings, retrieves the five closest transcript excerpts by cosine similarity, and asks Ollama to answer with lecture references.

## Quick preview

Open `index.html` directly in your browser and click **Where is CSS taught?** to see the sample answer and timestamp. Live course questions require the local app.

## Run the live website on Windows

Extract the ZIP, open the CourseLens folder in VS Code, and open its terminal. Use Python 3.10 or later and have Ollama open. Run these commands:

```powershell
python -m pip install -r requirements.txt
ollama pull bge-m3
ollama pull llama3.2
python app.py
```

Open http://localhost:8000 in your browser. Keep the terminal and Ollama running while you use the website. Press Ctrl+C in the terminal to stop the site.

If you already have another generation model in Ollama, use its exact name from `ollama list`. For example, with that model installed, in PowerShell run `$env:OLLAMA_MODEL = "llama3.2:1b"` before launching the app. Keep `bge-m3` for queries because the bundled index was built with it.

The website listens on your own computer. Questions are independent. Expand a retrieved excerpt to see the original transcript text and its timestamp. The transcript data contains lesson numbers and timestamps, so the interface displays these as references.

## Rebuilding the index

The included `embeddings.joblib` was copied from the uploaded project, so you can skip rebuilding it. Only load a joblib index you trust. The original video, transcription, and preprocessing scripts are included if you want to replace the course data later. They need the source videos, their expected folders, and FFmpeg and Whisper for the conversion stages.

## Add lecture videos and audio

1. Click **Add video or audio** in the sidebar and select a file. MP4 video and MP3 audio are widely supported choices.
2. Enter the lesson number if this file matches a lecture in your index. For example, enter **2** for *Your First HTML Website*.
3. Expand **Videos** or **Audio** and select a file to play it. In an AI answer, expand a matching excerpt and select **Open at** to jump to its timestamp. Use a full lecture recording or an audio version with the same timing.
4. Use **×** beside a file to remove the saved copy from CourseLens.

The website stores media in your current browser when its storage is available. Use the same browser profile and URL to find it later. The preview supports media playback too, though some browsers allow only session storage for locally opened HTML files. Original course videos and audio were not part of the supplied project.

Adding a file makes it available for playback. To include the content of a new lecture in AI answers, transcribe it and rebuild the index using the existing scripts, then restart the Python app.
