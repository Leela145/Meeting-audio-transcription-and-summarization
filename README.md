# Meeting Audio Transcription and Summarization System

## 🎯 Overview
An AI-powered web application that transcribes meeting audio files and generates comprehensive summaries with actionable insights. Built with Flask, the system uses Google Speech Recognition for transcription and Llama3 (via Ollama) for intelligent summarization, automatically extracting key decisions, action items, and task assignments from meeting recordings.

---

## ✨ Key Features

### 🎤 Audio Transcription
- **Large File Support**: Handles audio files up to 500MB
- **Smart Chunking**: Automatically splits audio on silence for optimal processing
- **High Accuracy**: Uses Google Speech Recognition API
- **Multiple Formats**: Supports WAV, MP3, M4A, MP4, and AVI

### 📝 Intelligent Summarization
- **LLM-Powered Analysis**: Uses Llama3 model via Ollama for contextual understanding
- **Structured Output**: Generates organized summaries with clear sections
- **Action Items Extraction**: Automatically identifies tasks and assignments
- **Key Decisions Tracking**: Highlights important decisions made during meetings

### 🌐 Web Interface
- **User-Friendly Design**: Modern, responsive UI with drag-and-drop upload
- **Real-Time Progress**: Visual feedback during processing
- **Downloadable Results**: Export both transcript and summary as text files
- **Background Processing**: Non-blocking uploads with status tracking

---

## 📁 Project Structure
```
assignment/
├── app.py                          # Flask web application (main entry point)
├── large_audio_transcribe.py      # Audio transcription module
├── ollama_summarize.py             # LLM summarization module
├── requirements.txt                # Python dependencies
├── README.md                       # Project documentation
├── templates/
│   └── index.html                  # Web interface
├── vosk-model-small-en-us-0.15/   # Vosk ASR model (optional)
│   ├── README
│   ├── am/
│   ├── conf/
│   ├── graph/
│   └── ivector/
├── uploads/                        # Temporary audio file storage (auto-created)
├── outputs/                        # Generated transcripts & summaries (auto-created)
├── audio-chunks/                   # Temporary audio chunks (auto-created)
└── __pycache__/                    # Python cache files
```

---

## 🚀 Installation

### Prerequisites
- **Python**: Version 3.8 or higher
- **ffmpeg**: Required for audio processing (see installation below)
- **Ollama**: Required for LLM summarization (see installation below)
- **Git**: For repository management

### System Dependencies

#### Install ffmpeg (Critical Requirement)

**Windows:**
```powershell
# Using Chocolatey
choco install ffmpeg

# Or download from: https://ffmpeg.org/download.html
# Add ffmpeg to your system PATH
```

**Linux:**
```bash
sudo apt update
sudo apt install ffmpeg
```

**macOS:**
```bash
brew install ffmpeg
```

#### Install Ollama

**Windows:**
1. Download from: https://ollama.com/download/windows
2. Run the installer
3. Verify installation:
```powershell
ollama --version
```

**Linux/macOS:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

#### Pull Llama Model

**For Low Memory Systems (< 4GB RAM) - Recommended:**
```powershell
# This downloads the smaller Llama3.2 1B model (~1.3GB)
ollama pull llama3.2:1b

# Verify the model is available
ollama list
```

**For Systems with 4GB+ RAM:**
```powershell
# This downloads the full Llama3 model (~4.7GB)
ollama pull llama3

# Verify the model is available
ollama list
```

**Note:** The project is configured to use `llama3.2:1b` by default for better compatibility with lower-spec systems.

### Project Setup

1. **Clone or Download the Repository:**
```powershell
# If you have the repository URL:
git clone https://github.com/YOUR-USERNAME/meeting-transcription-summary.git
cd meeting-transcription-summary

# Or if working with downloaded files:
cd C:\Users\reddy\Downloads\assignment
```

2. **Create Virtual Environment (Recommended):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

3. **Install Python Dependencies:**
```powershell
pip install -r requirements.txt
```

4. **Verify Ollama is Running:**
```powershell
# Start Ollama service (if not auto-started)
ollama serve

# In another terminal, test:
ollama run llama3 "Hello"
```

5. **Create Required Directories:**
```powershell
# These will be auto-created by the app, but you can create them manually:
mkdir uploads, outputs, audio-chunks
```

6. **Run the Application:**
```powershell
python app.py
```

7. **Access the Web Interface:**
```
Open your browser and navigate to: http://127.0.0.1:5000
```

---

## 💡 Usage

### Web Interface
1. **Upload Audio**: Click the upload area or drag & drop your audio file
2. **Wait for Processing**: Monitor real-time progress (transcription → summarization)
3. **View Results**: See transcript and summary displayed on the page
4. **Download**: Save both transcript and summary as text files

### Supported Audio Formats
- **WAV** - Waveform Audio File Format
- **MP3** - MPEG Audio Layer III
- **M4A** - MPEG-4 Audio
- **MP4** - MPEG-4 Video (audio extracted)
- **AVI** - Audio Video Interleave (audio extracted)

**File Size Limit**: 500MB maximum

### Processing Time Estimates
- **Transcription**: ~1-2 minutes per minute of audio (depends on file size and silence)
- **Summarization**: ~30-60 seconds (depends on transcript length and hardware)
- **Total**: Expect 5-10 minutes for a typical 30-minute meeting

---

## 🎯 Action Items Extraction

The system is specifically designed to extract actionable insights from meetings:

### What Gets Extracted:
- ✅ **Executive Summary**: High-level meeting overview
- ✅ **Key Decisions**: Important outcomes and agreements
- ✅ **Action Items**: Specific tasks identified during the meeting
- ✅ **Task Assignments**: WHO is responsible for WHAT
- ✅ **Deadlines**: Timeline mentions and due dates
- ✅ **Discussion Points**: Key topics and concerns raised

### Example Output:
```
EXECUTIVE SUMMARY:
The product team discussed Q4 roadmap priorities...

KEY DECISIONS MADE:
- Approved migration to cloud infrastructure by end of October
- Postponed mobile app release to Q1 2026

ACTION ITEMS:
1. Set up AWS environment - Assigned to DevOps team
2. Conduct user research - Marketing to complete by Oct 30
3. Update documentation - Technical writers by Nov 5

TASK ASSIGNMENTS:
- John (DevOps): Configure AWS EC2 instances and RDS database
- Sarah (Marketing): Schedule 10 user interviews
- Mike (Tech Writing): Revise API documentation...
```

---

## 🧠 LLM Prompt Engineering

### Prompt Strategy
The system uses a carefully crafted prompt to ensure high-quality, structured output:

```python
prompt = (
    "Analyze this meeting transcript and provide a comprehensive summary with the following sections:\n\n"
    "1. EXECUTIVE SUMMARY: Brief overview of the meeting\n"
    "2. KEY DECISIONS MADE: Important decisions and outcomes\n"
    "3. ACTION ITEMS: Specific tasks that need to be completed\n"
    "4. TASK ASSIGNMENTS: For each task, specify WHO was assigned WHAT task and any deadlines mentioned\n"
    "5. IMPORTANT DISCUSSION POINTS: Key topics and concerns raised\n\n"
    "For task assignments, be very specific about:\n"
    "- Who is responsible for each task\n"
    "- What exactly needs to be done\n"
    "- Any mentioned deadlines or timelines\n"
    "- Any dependencies or requirements\n\n"
    "Meeting Transcript:\n\n" + transcript
)
```

### Why This Prompt Works:
- **Structured Format**: Clear section headers ensure organized output
- **Explicit Instructions**: Tells LLM exactly what information to extract
- **Specificity Focus**: Emphasizes WHO, WHAT, WHEN for accountability
- **Context Preservation**: Includes full transcript for accurate analysis
- **Action-Oriented**: Prioritizes actionable insights over general summary

---

## 🔧 Technical Architecture

### System Flow
```
┌─────────────────┐
│  Audio Upload   │
│  (Web Interface)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audio Chunking │ ◄── Split on silence (pydub)
│  (500ms silence)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transcription  │ ◄── Google Speech Recognition API
│  (Per Chunk)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Text Assembly  │ ◄── Concatenate all chunks
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Summarization  │ ◄── Ollama + Llama3 Model
│  (LLM Analysis) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Output Files   │
│ (Transcript +   │
│  Summary)       │
└─────────────────┘
```

### Key Components

#### 1. `app.py` - Flask Web Application
- **Routes:**
  - `GET /` - Home page with upload interface
  - `POST /upload` - Handle file uploads, initiate processing
  - `GET /status/<task_id>` - Check processing status
  - `GET /download/<task_id>/<file_type>` - Download results

- **Features:**
  - Background processing with threading
  - Status tracking for real-time updates
  - Secure file handling with `werkzeug`
  - 500MB file size limit

#### 2. `large_audio_transcribe.py` - Transcription Module
- **Main Function:** `get_large_audio_transcription_on_silence(path)`
  - **Input:** Path to audio file (any format)
  - **Output:** Full transcript as string
  - **Process:**
    1. Load audio with pydub
    2. Split on 500ms silence (threshold: -14dB)
    3. Export chunks as WAV files
    4. Transcribe each chunk with Google SR
    5. Concatenate results

- **Helper Function:** `transcribe_audio(path)`
  - Handles individual chunk transcription
  - Error handling for unclear audio

#### 3. `ollama_summarize.py` - Summarization Module
- **Main Function:** `summarize_transcript(transcript_file, output_file)`
  - **Input:** Path to transcript text file
  - **Output:** Summary text (also saved to file)
  - **Process:**
    1. Load transcript from file
    2. Construct structured prompt
    3. Send to Ollama Llama3 model
    4. Parse and save response

---

## 📦 Dependencies

### Python Packages
```
Flask              # Web framework
SpeechRecognition  # Google Speech Recognition API
pydub              # Audio manipulation and chunking
ollama             # Ollama LLM Python client
openai-whisper     # (Optional) Alternative transcription
torch              # (Optional) PyTorch for Whisper
```

### System Requirements
- **ffmpeg** - Audio format conversion and processing
- **Ollama** - Local LLM inference engine
- **Llama3 Model** - Downloaded via Ollama (~4.7GB)

### Optional Components
- **Vosk Model** - Offline speech recognition alternative (included in project)
- **OpenAI Whisper** - More accurate transcription (requires GPU for speed)

---

## 🐛 Troubleshooting

### Common Issues

#### 1. "Ollama not found" or Connection Error
```
Error: Failed to connect to Ollama
```
**Solution:**
```powershell
# Start Ollama service
ollama serve

# Verify it's running
ollama list
```

#### 2. "ffmpeg not found"
```
FileNotFoundError: [Errno 2] No such file or directory: 'ffmpeg'
```
**Solution:**
- Install ffmpeg (see Installation section)
- Ensure ffmpeg is in your system PATH
- Test with: `ffmpeg -version`

#### 3. Audio Format Errors
```
pydub.exceptions.CouldntDecodeError
```
**Solution:**
- Verify audio file is not corrupted
- Check file format is supported (WAV, MP3, M4A, MP4, AVI)
- Try converting to WAV with: `ffmpeg -i input.mp3 output.wav`

#### 4. Memory Issues with Large Files
```
MemoryError: Unable to allocate array
```
**Solution:**
- Reduce audio file size (compress or trim)
- Increase system virtual memory
- Process in smaller chunks by adjusting `min_silence_len` in code

#### 5. Port 5000 Already in Use
```
OSError: [Errno 98] Address already in use
```
**Solution:**
```powershell
# Find and kill process using port 5000
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Or change port in app.py:
# app.run(debug=True, port=5001)
```

#### 6. Slow Transcription
- **Cause**: Long audio files or poor silence detection
- **Solution**: 
  - Adjust `min_silence_len` parameter (increase to 1000ms)
  - Adjust `silence_thresh` (lower for quieter audio)
  - Pre-process audio to normalize volume

#### 7. Ollama Model Not Found
```
Error: model 'llama3' not found
```
**Solution:**
```powershell
ollama pull llama3
ollama list  # Verify installation
```

---

## 📊 Performance Notes

### Hardware Recommendations

**With llama3.2:1b (Default - Lower Memory):**
- **Minimum:** 
  - 2GB RAM available (1.3GB for model)
  - Dual-core CPU
  - 5GB free disk space
  
- **Recommended:**
  - 4GB+ RAM
  - Quad-core CPU
  - SSD storage

**With llama3 (Full Model - Better Quality):**
- **Minimum:** 
  - 8GB RAM available (4.7GB for model)
  - Dual-core CPU
  - 10GB free disk space
  
- **Recommended:**
  - 16GB+ RAM
  - Quad-core CPU
  - SSD storage
  - GPU (for Whisper alternative)

### Processing Speed
| Audio Length | Transcription Time | Summarization Time | Total Time |
|--------------|-------------------|--------------------|------------|
| 5 minutes    | ~5-10 min         | ~30 sec            | ~6-11 min  |
| 15 minutes   | ~15-30 min        | ~45 sec            | ~16-31 min |
| 30 minutes   | ~30-60 min        | ~60 sec            | ~31-61 min |
| 60 minutes   | ~60-120 min       | ~90 sec            | ~61-122 min|

*Note: Times vary based on audio quality, silence frequency, and hardware*

### Optimization Tips
- **Use WAV format** for fastest processing (no conversion needed)
- **Normalize audio volume** before upload for better silence detection
- **GPU acceleration**: Consider using Whisper with CUDA for 10x faster transcription
- **Batch processing**: Process multiple files sequentially during off-hours

---

## 🎥 Demo Video

📹 **Watch the Demo**: [Link to Demo Video]

### What the Demo Shows:
1. **System Setup**: Quick overview of dependencies
2. **Audio Upload**: Drag & drop interface demonstration
3. **Processing**: Real-time progress tracking
4. **Results Display**: Transcript and summary output
5. **Action Items**: Extracted tasks and assignments
6. **Download**: Exporting results as text files

*Demo video to be uploaded to [YouTube/Google Drive/GitHub Releases]*

---

## 🔮 Future Enhancements

### Planned Features
- [ ] **Multi-Language Support**: Transcription and summarization in Spanish, French, German
- [ ] **Speaker Diarization**: Identify and label different speakers
- [ ] **User Authentication**: Personal accounts with history tracking
- [ ] **Calendar Integration**: Auto-create tasks in Google Calendar/Outlook
- [ ] **PDF Export**: Professional formatting with company branding
- [ ] **Real-Time Transcription**: Live meeting transcription via microphone
- [ ] **Meeting Analytics**: Insights on meeting duration, participants, topics
- [ ] **Custom LLM Prompts**: User-configurable summarization templates
- [ ] **Webhook Integrations**: Push summaries to Slack, Teams, Discord
- [ ] **Database Storage**: PostgreSQL for persistent data storage

### Technical Improvements
- [ ] Replace Google SR with Whisper for better accuracy
- [ ] Add Redis for job queue management
- [ ] Implement WebSocket for real-time progress
- [ ] Docker containerization for easy deployment
- [ ] CI/CD pipeline with GitHub Actions
- [ ] Unit and integration tests

---

## 📄 License

This project is licensed under the **MIT License**.

### MIT License Summary:
- ✅ Commercial use
- ✅ Modification
- ✅ Distribution
- ✅ Private use
- ⚠️ Liability and warranty disclaimer

See the `LICENSE` file for full details.

---

## 🙏 Acknowledgments

### Technologies Used
- **[Flask](https://flask.palletsprojects.com/)** - Micro web framework for Python
- **[Google Speech Recognition](https://pypi.org/project/SpeechRecognition/)** - Speech-to-text API wrapper
- **[Pydub](https://pypi.org/project/pydub/)** - Audio manipulation library
- **[Ollama](https://ollama.ai/)** - Local LLM inference platform
- **[Llama3](https://ai.meta.com/llama/)** - Meta's open-source language model
- **[ffmpeg](https://ffmpeg.org/)** - Multimedia framework

### Inspiration
- Meeting transcription services: Otter.ai, Fireflies.ai
- Open-source LLM community
- Enterprise needs for meeting documentation

---

## 📞 Contact & Support

### Reporting Issues
- **GitHub Issues**: [Repository Issues Page]
- **Email**: your-email@example.com

### Contributing
Contributions are welcome! Please follow these steps:
1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m "Add feature"`
4. Push to branch: `git push origin feature-name`
5. Submit a Pull Request

---

## 📈 Project Status

**Current Version**: 1.0.0  
**Status**: ✅ Production Ready  
**Last Updated**: October 2025  

### Changelog
- **v1.0.0** (Oct 2025) - Initial release
  - Audio transcription with chunking
  - LLM-based summarization
  - Web interface with real-time progress
  - Action items extraction
  - Downloadable results

---

**Built with ❤️ for better meeting management**
