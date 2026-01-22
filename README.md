# Multilingual Video Transcription & Translation Web App

## Problem Statement
Video content contains valuable information, but:
- Speech inside videos is not searchable
- Language barriers reduce accessibility
- Lack of timestamps makes referencing difficult

Manual transcription and translation are time-consuming and inefficient.

---

## Solution
This project enables users to upload a video and automatically:
- Extract audio from the video
- Convert speech to text with accurate timestamps
- Detect the spoken language automatically
- Translate the complete transcript into a user-selected language
- Display the full timestamped transcript on a web interface

The system is built using Python and supports multilingual video inputs.

---

## Features
- Video upload through web interface
- Audio extraction from video files
- Automatic language detection
- Speech-to-text conversion
- Timestamped transcription
- Multilingual translation
- Full transcript display on the web
- Optional text-to-speech output

---

## Tech Stack
**Backend**
- Python
- FastAPI / Flask

**AI / NLP**
- Speech Recognition (Whisper or equivalent)
- Language Detection
- Machine Translation

**Media Processing**
- FFmpeg

**Frontend**
- HTML
- CSS
- JavaScript

---

## Architecture Overview
1. User uploads a video via the web interface  
2. Audio is extracted from the video  
3. Speech-to-text engine converts audio into timestamped text  
4. Language is detected automatically  
5. Transcript is translated into the selected language  
6. Complete timestamped transcript is displayed on the web  

---

## How to Run the Project

### Prerequisites
- Python 3.8+
- FFmpeg installed and added to PATH

### Steps
```bash
git clone https://github.com/thaveedh/Natural-Language-Subtitle-Processor.git
cd Natural-Language-Subtitle-Processor
pip install -r requirements.txt
python app.py
