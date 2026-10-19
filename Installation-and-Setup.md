# Installation & Setup Guide

This guide covers installing dependencies, setting up the isolated virtual environments, and running the Auto-Clips studio locally.

---

## 📋 System Prerequisites

1. **Operating System**: Windows 10/11, macOS, or Linux.
2. **Python**: Python 3.10 or higher.
3. **FFmpeg**: Version 5.0+ installed and added to your system `PATH` (verify via `ffmpeg -version`).
4. **AI Provider Credentials**: Google Gemini API key (free or paid) from [Google AI Studio](https://aistudio.google.com/).

---

## 🛠️ Step-by-Step Installation

### Step 1: Set Up the AutoClip Engine Environment
The AutoClip processing engine runs in an isolated virtual environment at the repository root:

```bash
# From the root directory: Auto-clips/
python -m venv autoclip-venv

# Activate the venv:
# On Windows (PowerShell):
.\autoclip-venv\Scripts\Activate.ps1
# On Linux / macOS:
source autoclip-venv/bin/activate

# Install the included AutoClip engine wheel:
pip install autoclip-1.5.6-py3-none-any.whl

# Verify the CLI binary:
autoclip --version
deactivate
```

### Step 2: Set Up the Web Application Studio
Navigate into the `videoshorts` application directory and set up its environment:

```bash
# Navigate to videoshorts:
cd videoshorts

# Create and activate project virtual environment:
python -m venv .venv

# On Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# On Linux / macOS:
source .venv/bin/activate

# Install dependencies:
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables
Inside `videoshorts/`, create your local `.env` configuration from the provided template:

```bash
cp .env.example .env
```

Open `.env` in any text editor and fill in your settings:
- Provide your AI provider key under the designated environment variable.
- Configure local paths to the AutoClip binary and system FFmpeg if not in your default system `PATH`.
- Set your preferred local server host and port.

---

## 🏃 Launching the Studio

Start the web application studio:

```bash
cd videoshorts
& ".\.venv\Scripts\python.exe" -m uvicorn app.main:app --host 127.0.0.1 --port 6400
```

Once started, open your web browser and visit:
👉 **`http://127.0.0.1:6400/`**

You should see the green **"AutoClip Engine Ready"** health badge indicating all components are connected.
