# Troubleshooting & Frequently Asked Questions (FAQ)

Find quick answers to common questions and troubleshooting steps for the Auto-Clips studio.

---

## ❓ Common Questions

### Q: Where are my generated short videos saved?
**A**: Rendered clips are stored locally on your machine in:
```text
Auto-clips/videoshorts/outputs/clips/<Job-ID>/
```
You can preview and play them directly in the browser video player or click **Download** to save them to your default downloads folder.

### Q: Are my uploaded videos or generated clips sent to GitHub?
**A**: **No.** All media files, clips, downloads, and SQLite databases are strictly excluded by `.gitignore` rules. Everything stays locally on your system.

### Q: Why does the engine slice long YouTube videos into 10-minute segments?
**A**: Analyzing very long videos (1–3 hours) in one pass can cause AI API rate limit or quota issues. Auto-Clips automatically slices long videos into high-signal 10-minute segments, guaranteeing optimal performance without hitting API rate caps.

---

## 🔧 Troubleshooting

### Issue 1: "FFmpeg is not installed or not in PATH"
- **Cause**: The application cannot locate the `ffmpeg.exe` binary.
- **Resolution**:
  1. Open a terminal and check if FFmpeg is detected:
     ```bash
     ffmpeg -version
     ```
  2. If FFmpeg is installed in a custom location, specify its directory in `videoshorts/.env`:
     ```ini
     FFMPEG_PATH=C:/path/to/ffmpeg/bin
     ```
  3. Restart the studio server. The top status badge will switch to **AutoClip Engine Ready**.

### Issue 2: "Video is too short" or "No audible speech detected"
- **Cause**: Auto-Clips requires at least 20 seconds of video containing spoken dialogue to identify conversational hooks.
- **Resolution**: Provide source videos with audible voice tracks. Background music without speech will not produce scored viral dialogue clips.

### Issue 3: "Invalid AI Provider API Key"
- **Cause**: The Gemini API key in `.env` is either missing, has expired, or was entered incorrectly.
- **Resolution**: Verify your API key at [Google AI Studio](https://aistudio.google.com/) and update your `videoshorts/.env` file. Restart the application.

---

### Need Further Help?
If you encounter an issue not covered above, please open an issue on the [GitHub Issues](https://github.com/piyushk20/auto-clips/issues) page.
