# Video Frame Extractor (Web)

A simple Flask web app that lets anyone paste a YouTube URL, enter timestamps, and download extracted frames.
Optionally exports a PDF and PPTX from the frames.

## ✨ Features
- YouTube download via `yt-dlp` (falls back across safe formats)
- Extract frames at custom timestamps
- Auto-skip blurry frames (Laplacian threshold = 80)
- Export PDF or PPTX
- Clean Bootstrap UI

## 🧰 Requirements
- Python 3.10+
- ffmpeg (ensure it's installed and on PATH)
- The Python packages in `requirements.txt`

## 🚀 Run locally
```bash
python3 -m venv .venv
source .venv/bin/activate  # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
export FLASK_ENV=production  # optional
python app.py
```
Open: http://localhost:7860

## 🌐 Deploy (Render/Railway)
- Add `STARTUP COMMAND`: `python app.py`
- Add environment variable `PORT` to 7860 (or match platform)
- Ensure ffmpeg is available (Render native, or add buildpack)
- Use a persistent disk if you want to keep previous runs

## ⚙️ Adjust quality
- Blur threshold: edit `BLUR_LAPLACIAN_THRESH` in `app.py`
- Output directory: `runs/run_<id>`
