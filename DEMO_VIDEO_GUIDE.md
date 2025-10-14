# Demo Video Recording Guide

## 🎥 Demo Video Requirements

### Duration: 3-5 minutes

### What to Show:

---

## 📋 Recording Script

### 1. **Introduction (30 seconds)**
```
"Hello! Today I'm demonstrating a Meeting Transcription and Summarization System 
that automatically converts meeting audio into actionable insights using AI."

- Show project repository
- Quick overview of features
```

### 2. **System Setup (30 seconds)**
```
"First, let me show you the setup requirements:"

- Open terminal and show:
  - Python version: python --version
  - Ollama running: ollama list (show llama3 model)
  - ffmpeg installed: ffmpeg -version
- Show project folder structure briefly
```

### 3. **Starting the Application (15 seconds)**
```
"Let's start the Flask application:"

- Run: python app.py
- Show terminal output (server starting)
- Open browser to http://127.0.0.1:5000
```

### 4. **User Interface Tour (30 seconds)**
```
"Here's the web interface:"

- Show the landing page
- Highlight the upload area
- Mention supported formats (WAV, MP3, M4A, MP4, AVI)
- Mention 500MB file size limit
```

### 5. **Upload Audio File (20 seconds)**
```
"Now I'll upload a sample meeting recording:"

- Drag and drop OR click to upload an audio file
- Show file selection
- Upload confirmation message
```

### 6. **Processing Demo (60 seconds)**
```
"The system is now processing the audio in two stages:"

STAGE 1 - Transcription:
- Show progress bar moving
- Explain: "Audio is being split into chunks and transcribed using Google Speech Recognition"
- Show status changing to "Transcribing..."

STAGE 2 - Summarization:
- Show progress advancing
- Explain: "Now the transcript is being analyzed by Llama3 to extract key insights"
- Show status changing to "Summarizing..."
```

### 7. **Results Display (60 seconds)**
```
"And here are the results!"

TRANSCRIPT:
- Scroll through the full transcript
- Highlight: "This is the complete word-for-word transcription"

SUMMARY:
- Show Executive Summary section
- Point out KEY DECISIONS MADE
- **Emphasize ACTION ITEMS** (This is a critical requirement!)
- Show TASK ASSIGNMENTS with WHO/WHAT details
- Show IMPORTANT DISCUSSION POINTS
```

### 8. **Download Feature (20 seconds)**
```
"You can download both files for your records:"

- Click "Download Transcript" button
- Click "Download Summary" button
- Show downloaded files in file explorer
- Open one file to show content
```

### 9. **Code Walkthrough (Optional - 30 seconds)**
```
"Let me briefly show the code structure:"

- Open large_audio_transcribe.py
  - Show get_large_audio_transcription_on_silence() function
  - Explain chunking logic
  
- Open ollama_summarize.py
  - Show the LLM prompt
  - Highlight structured sections
  - Point out "WHO, WHAT, WHEN" instructions
```

### 10. **LLM Prompt Effectiveness (30 seconds)**
```
"The key to accurate results is our carefully designed prompt:"

- Show the prompt in code:
  - Structured sections (Executive Summary, Decisions, Actions, etc.)
  - Specific instructions for task assignments
  - Emphasis on WHO, WHAT, WHEN, dependencies
  
- Explain: "This structured approach ensures the LLM extracts exactly 
  what meeting participants need - not just a generic summary, but 
  actionable tasks with clear ownership."
```

### 11. **Conclusion (20 seconds)**
```
"This system helps teams:"
- ✅ Save time on manual note-taking
- ✅ Never miss action items
- ✅ Ensure accountability with clear task assignments
- ✅ Generate searchable meeting records

"The code is available on GitHub - check the README for setup instructions!"

- Show GitHub repository URL
- Show README.md briefly
```

---

## 🎬 Recording Tips

### Software Options:
1. **OBS Studio** (Free, Windows/Mac/Linux) - Recommended
2. **Loom** (Free tier available, web-based)
3. **Windows Game Bar** (Win + G on Windows)
4. **QuickTime Player** (Mac screen recording)

### Recording Settings:
- **Resolution**: 1920x1080 (1080p)
- **Frame Rate**: 30 FPS minimum
- **Audio**: Clear voiceover with no background noise
- **Format**: MP4 (most compatible)

### Best Practices:
- 🎤 Use a good microphone (not laptop mic if possible)
- 🔇 Record in a quiet environment
- 🖱️ Move mouse slowly and deliberately
- ⏸️ Pause between sections for easier editing
- 📝 Use a script (like the one above)
- 💡 Good lighting if showing your face
- 🔍 Zoom in on important details

### Editing Tips:
- Cut out mistakes or long loading times
- Speed up slow processes (2x)
- Add text overlays for key features
- Add arrows/highlights to draw attention
- Background music at low volume (optional)
- Add intro/outro cards with title and GitHub link

---

## 📤 Upload Locations

### Option 1: YouTube (Recommended)
1. Create unlisted or public video
2. Title: "AI Meeting Transcription & Summarization System - Demo"
3. Add description with GitHub link
4. Tags: AI, transcription, summarization, LLM, Flask, Python
5. Copy shareable link

### Option 2: Google Drive
1. Upload video to Drive
2. Right-click → Share → Anyone with link can view
3. Copy shareable link

### Option 3: GitHub Release
1. Go to your repository
2. Releases → Create new release
3. Upload video as asset
4. Copy download link

### Option 4: Vimeo
1. Upload to Vimeo (free tier)
2. Set privacy settings
3. Copy shareable link

---

## 📄 After Recording

### Update README.md:
Replace placeholder:
```markdown
📹 **Watch the Demo**: [Link to Demo Video]
```

With actual link:
```markdown
📹 **Watch the Demo**: [YouTube Video](https://youtu.be/YOUR_VIDEO_ID)
```

### Commit Changes:
```bash
git add README.md
git commit -m "Add demo video link"
git push
```

---

## ✅ Demo Video Checklist

- [ ] Script written and practiced
- [ ] Recording software installed and tested
- [ ] Sample meeting audio prepared (3-5 min)
- [ ] Ollama service running
- [ ] Flask app working correctly
- [ ] Audio/video quality tested
- [ ] Screen resolution set to 1920x1080
- [ ] Browser zoom at 100%
- [ ] Desktop cleaned (close unnecessary windows)
- [ ] Microphone tested
- [ ] Recording length: 3-5 minutes
- [ ] Shows transcription process
- [ ] Shows summarization process
- [ ] Highlights action items extraction ✨ (CRITICAL!)
- [ ] Shows download functionality
- [ ] Explains LLM prompt effectiveness
- [ ] Shows code briefly
- [ ] Video edited (cuts, speed-ups)
- [ ] Uploaded to platform
- [ ] Link added to README
- [ ] Repository updated

---

## 🎯 Key Points to Emphasize

### For Task Evaluation:

1. **Transcription Accuracy**
   - Show clear, readable transcript
   - Mention Google Speech Recognition
   - Show chunking approach for large files

2. **Summary Quality**
   - Structured format (not just paragraph)
   - Clear sections
   - Professional formatting

3. **LLM Prompt Effectiveness** ⭐
   - Show the actual prompt code
   - Explain structured approach
   - Demonstrate action items extraction
   - Show task assignment specificity (WHO/WHAT/WHEN)

4. **Code Structure**
   - Modular design (separate files)
   - Flask web framework
   - Clean, readable code
   - Error handling

5. **User Experience**
   - Simple upload process
   - Real-time progress
   - Downloadable results
   - Professional UI

---

**Good luck with your recording! 🎬**
