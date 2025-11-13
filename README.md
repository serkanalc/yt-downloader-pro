# yt-downloader-pro 🎬

**Download YouTube videos in maximum quality and make them QuickTime compatible!**  
This repository provides a simple way to download YouTube videos with **yt-dlp** and optionally convert them to a **QuickTime-friendly format** using **ffmpeg**. Works on macOS Terminal.

## 📌 Requirements

- **macOS Terminal**
- **yt-dlp** (latest version recommended)
- **ffmpeg** (for merging and conversion)

### Installation

```bash
brew install yt-dlp
brew install ffmpeg
```

Or using Python pip:

```bash
python3 -m pip install -U yt-dlp
```

### 🔹 1. Download the Video in Maximum Quality

Download the video with the best video + best audio and save as MP4:

```bash
yt-dlp -f "bestvideo+bestaudio/best" --merge-output-format mp4 -o "~/Downloads/%(title)s.%(ext)s" "YOUTUBE_VIDEO_LINK"
```

- `bestvideo+bestaudio/best` → selects the best available video and audio streams
- `--merge-output-format mp4` → merges into MP4
- `-o "~/Downloads/%(title)s.%(ext)s"` → saves to Downloads folder with video title

### 🔹 2. QuickTime Compatible Conversion
Some videos (HDR, VP9, AV1) may not open in QuickTime. Convert them:

```bash
ffmpeg -i "~/Downloads/DOWNLOADED_VIDEO.mp4" \
-c:v libx265 -preset fast -crf 28 -vf "format=yuv420p" \
-c:a aac -b:a 320k -ac 2 \
"~/Downloads/Video_QuickTimeReady.mp4"
```

- `-vf "format=yuv420p"` → Converts HDR to SDR (QuickTime compatible)
- `-c:a aac -ac 2` → Converts 5.1 audio to stereo
- `libx265` → QuickTime-compatible H.265 codec

### 🔹 3. Download + QuickTime Conversion in One Command

```bash
yt-dlp -f "bestvideo+bestaudio/best" "YOUTUBE_VIDEO_LINK" -o - | \
ffmpeg -i - -c:v libx265 -preset fast -crf 28 -vf "format=yuv420p" -c:a aac -b:a 320k -ac 2 "~/Downloads/Video_QuickTimeReady.mp4"
```
- Downloads and converts in one step

### 🔹 4. Download Specific Resolution

```bash
# Up to 1080p
yt-dlp -f "bv*[height<=1080]+ba/best" --merge-output-format mp4 "YOUTUBE_VIDEO_LINK"

# Up to 720p
yt-dlp -f "bv*[height<=720]+ba/best" --merge-output-format mp4 "YOUTUBE_VIDEO_LINK"
```
- `bv*` → selects video-only streams
- `ba` → selects best audio

### 🔹 5. List All Available Formats
```bash
yt-dlp -F "YOUTUBE_VIDEO_LINK"
```
- Lists all available video and audio streams, including resolution, codec, and FPS

### ⚠️ Notes

1. Make sure yt-dlp is updated to avoid `nsig extraction failed` errors:

```bash
brew upgrade yt-dlp
# or
python3 -m pip install -U yt-dlp
```

2. HDR / 8K videos may not open in QuickTime. Use conversion for compatibility.
3. Videos are saved to the folder you specify with `-o`. Default is Downloads.
