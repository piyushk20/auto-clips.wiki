# User Guide & Studio Workflow

This guide walks you through generating viral 9:16 short videos using the Auto-Clips studio interface.

---

## 🎬 Generating Your First Clip

### 1. Ingest Your Video
Open **`http://127.0.0.1:8000/`** in your browser:
- **YouTube Link**: Paste any valid public YouTube URL into the input field. The built-in downloader will retrieve the video stream and extract dialogue subtitles automatically.
- **Local File Upload**: Switch to the **Upload File** tab and drop any video file (`.mp4`, `.mov`, `.mkv`, `.webm`, or `.avi`).

### 2. Configure Generation Settings
- **Target Platform Preset**: Select where you intend to publish:
  - **YouTube Shorts**
  - **TikTok**
  - **Instagram Reels**
  - **Douyin**
- **Content Category**: Select the theme of the source video (e.g. Podcast, Interview, Financial Education, Gaming, Tech Commentary). This tailors the AI scoring criteria to look for category-specific hooks.
- **AI Engine**: Select the active scoring model (default: `gemini-3.1-flash-lite` for high speed and long context).

### 3. Click "Generate Shorts"
Click the primary **Generate Shorts** button to initiate the background workflow.

---

## ⚡ Monitoring Real-Time Progress

Once submitted, the studio displays a live real-time progress monitor:
- **Progress Gauge**: Shows the current pipeline percentage (0% to 100%).
- **Stage Badges**: Tracks progress through:
  1. *Downloading / Ingestion*
  2. *Dialogue & Subtitle Extraction*
  3. *Multimodal AI Viral Moment Scoring*
  4. *9:16 Vertical Cropping & Active Reframing*
  5. *Dynamic Word-Level Subtitle Burning*
  6. *Final MP4 Render*
- **Live Event Log**: Displays real-time status messages streamed directly from the background processor.

---

## 📱 Reviewing & Downloading Outputs

When processing completes:
1. **Clip Gallery**: All generated shorts appear in the **Generated Shorts / Clips** section, ranked by virality score (e.g., 0.95, 0.88).
2. **Built-in Preview Player**: Click on any clip card to watch the 9:16 vertical video directly inside the studio. Verify subtitle positioning, dialogue timing, and speaker centering.
3. **One-Click Download**: Click the **Download** button on any clip to save the finished MP4 video directly to your computer's `Downloads` directory.

---

## 📁 Accessing Finished Files Locally

All rendered videos are automatically saved in:
```text
Auto-clips/videoshorts/outputs/clips/<Job-ID>/
```
Inside this folder, each short video is saved as a clean `.mp4` file ready to be uploaded to your social media accounts.
