# Waz Editor

A private, local Linux video editing automation tool built for **Waz / Mahfil** recordings. It streamlines the workflow from raw multi-clip camera footage to audio extraction, customizable color grading, and automated transcript generation.

> **Note:** This public repository hosts the project documentation, homepage, and privacy policy for GitHub Pages. No application source code, API credentials, OAuth tokens, or video files are stored here.

---

## Key Features

- **Safe Multi-Clip Stitching:** Automatically validates and joins camera clips (`.mov`, `.mp4`, `.m4v`) in natural order using FFmpeg stream copy with preflight disk and tool checks.
- **Audio Extraction & Dummy Generation:** Extracts 48kHz stereo master audio (`WAV`) and builds lightweight proxy clips for transcript processing.
- **Color Tuning Studio:** Interactive web-based grading interface featuring side-by-side **Before / After** live preview and editable baseline presets (**ডিফল্ট**, **মসজিদ**, **মাহফিল**) tailored for Canon 700D footage.
- **Transcript Automation:** Integrates with the **YouTube Data API v3** using the owner's own Google account to generate private transcript drafts for editing.
- **AI-Assisted Workflow:** Supports Gemini AI-assisted processing while keeping final video control and uploads manual.
- **Job Queue & Safety Guards:** Includes a background job runner, atomic preview rendering, and safe workspace cleanup.

---

## Workflow Overview

```text
Raw Clips (Inbox)
   └──► Preflight Validation (disk space, codec/fps match)
           └──► FFmpeg Stream-Copy Stitch + 48kHz Audio Extract
                   └──► Lightweight Proxy Video for Transcript (YouTube Data API)
                           └──► Color Tuning Studio & Final Render (Local)
```

---

## Tech Stack

- **OS:** Linux (local desktop)
- **Backend:** Python 3, Flask
- **Media Processing:** FFmpeg
- **APIs & AI:** YouTube Data API v3 (OAuth 2.0), Gemini AI
- **Frontend:** Vanilla HTML, CSS, JavaScript

---

## Privacy & Security

- **Single-owner personal use:** Designed and operated exclusively by its owner.
- **Local-first processing:** All source footage, audio, and renders stay on the owner's local machine.
- **No data sharing:** Google OAuth credentials are stored locally and never shared with third parties. Usage adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy).

---

## Links

- **Homepage:** https://adswithmonir.github.io/waz-editor/
- **Privacy Policy:** https://adswithmonir.github.io/waz-editor/privacy.html
- **Contact:** [darululommoinulislammadrasha@gmail.com](mailto:darululommoinulislammadrasha@gmail.com)
