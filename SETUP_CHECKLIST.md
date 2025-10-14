# Setup Checklist

Use this checklist to ensure your environment is properly configured before running the application.

## ✅ System Dependencies

- [ ] **Python 3.8+** installed
  ```powershell
  python --version
  # Should show: Python 3.8.x or higher
  ```

- [ ] **ffmpeg** installed
  ```powershell
  ffmpeg -version
  # Should show version info, not "command not found"
  ```

- [ ] **Ollama** installed
  ```powershell
  ollama --version
  # Should show version info
  ```

- [ ] **Llama3 model** downloaded
  ```powershell
  ollama list
  # Should show llama3 in the list
  ```
  If not listed:
  ```powershell
  ollama pull llama3
  ```

## ✅ Project Setup

- [ ] **Repository cloned** or files downloaded
  ```powershell
  cd C:\Users\reddy\Downloads\assignment
  ```

- [ ] **Virtual environment created** (optional but recommended)
  ```powershell
  python -m venv venv
  .\venv\Scripts\Activate.ps1
  ```

- [ ] **Dependencies installed**
  ```powershell
  pip install -r requirements.txt
  ```

- [ ] **Folders exist** (will be auto-created, but verify after first run)
  ```powershell
  ls uploads, outputs, audio-chunks -ErrorAction SilentlyContinue
  ```

## ✅ Pre-Run Verification

- [ ] **Ollama service running**
  ```powershell
  # In a separate terminal:
  ollama serve
  ```
  Or test if already running:
  ```powershell
  ollama run llama3 "Hello"
  ```

- [ ] **Port 5000 available**
  ```powershell
  netstat -ano | findstr :5000
  # Should return nothing if port is free
  ```

- [ ] **Test audio file ready** (WAV, MP3, M4A, MP4, or AVI)
  - Recommended: 2-5 minute meeting recording
  - Max size: 500MB

## ✅ Running the Application

- [ ] **Start Flask app**
  ```powershell
  python app.py
  ```
  Expected output:
  ```
  * Running on http://127.0.0.1:5000
  ```

- [ ] **Open browser** to http://127.0.0.1:5000

- [ ] **Upload test file** and verify:
  - Progress bar appears
  - Status updates (Transcribing → Summarizing → Complete)
  - Transcript displays
  - Summary displays
  - Download buttons work

## 🐛 Troubleshooting

### If Python not found:
- Install from: https://www.python.org/downloads/
- Ensure "Add to PATH" was checked during installation

### If ffmpeg not found:
- Windows: `choco install ffmpeg` (requires Chocolatey)
- Or download from: https://ffmpeg.org/download.html

### If Ollama not responding:
- Restart Ollama: `ollama serve`
- Check if another instance is running
- Verify model: `ollama list`

### If port 5000 in use:
- Kill process: `taskkill /PID <PID> /F`
- Or change port in app.py

### If upload fails:
- Check file format (WAV, MP3, M4A, MP4, AVI only)
- Check file size (max 500MB)
- Check uploads/ folder permissions

## 🎯 Quick Test

After setup, run this quick test:

1. Start Ollama: `ollama serve` (in separate terminal)
2. Start app: `python app.py`
3. Upload a 1-minute audio sample
4. Wait for processing (~2-3 minutes)
5. Verify transcript and summary appear
6. Download both files

If all steps work, your setup is complete! ✅

## 📋 Next Steps

- [ ] Read the full README.md
- [ ] Test with your own meeting audio
- [ ] Review the code structure
- [ ] Record demo video (see DEMO_VIDEO_GUIDE.md)
- [ ] Push to GitHub repository
- [ ] Share your project!
