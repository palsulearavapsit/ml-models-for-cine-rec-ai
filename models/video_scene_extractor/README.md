# ✂️ Video Scene Extractor Pipeline

This directory contains the automation scripts responsible for analyzing subtitles, identifying high-tension narrative timestamps, and slicing raw input video into isolated scene clips using `ffmpeg`.

## 📂 Files Included

* **`generate_timestamps.py`**: Reads subtitles (`.srt`), scans for key trigger words, and outputs a timestamp index.
* **`extract_clips.py`**: Loads the timestamp index and executes `ffmpeg` command-line processes to slice the source video file.

---

## ⚙️ How the Extraction Pipeline Operates

```mermaid
graph TD
    A[movie.srt] --> B[generate_timestamps.py]
    B -->|Keyword-Based Extraction| C[generated_timestamps.json]
    D[movie.mp4] --> E[extract_clips.py]
    C --> E
    E -->|Runs FFmpeg Subprocess| F[extracted_clips/clip_*.mp4]
```

### Step 1: Timestamp Generation (`generate_timestamps.py`)
1. Uses `pysrt` to open and parse subtitle records from `subtitles/movie.srt`.
2. Loops through subtitle blocks, converting text to lowercase.
3. Evaluates blocks by counting occurrences of critical trigger words representing action or emotional spikes:
   * **Keywords**: `kill`, `run`, `danger`, `love`, `revenge`, `fight`, `gun`, `war`, `death`, `escape`.
4. If a match occurs, the script:
   - Converts standard subtitle comma timings (`00:01:23,456`) to period formats (`00:01:23.456`) required by FFmpeg.
   - Appends start, end, text, and score metrics to a list.
5. Saves the results to `timestamps/generated_timestamps.json`.

### Step 2: Clip Slicing (`extract_clips.py`)
1. Reads `timestamps/generated_timestamps.json`.
2. Loops through target timestamps and calls `ffmpeg` as a shell subprocess:
   ```bash
   ffmpeg -i input_videos/movie.mp4 -ss [start] -to [end] -c:v libx264 -c:a aac extracted_clips/clip_[index].mp4
   ```
   * `-c:v libx264`: Sets H.264 video codec.
   * `-c:a aac`: Sets AAC audio codec.
3. Saves resulting subclips sequentially into the `extracted_clips/` folder, ready for downstream processing.

---

## 🚀 Execution Instructions

First, generate the timestamp annotations:
```bash
python models/video_scene_extractor/generate_timestamps.py
```

Second, run the ffmpeg clipper:
```bash
python models/video_scene_extractor/extract_clips.py
```

*Ensure that `input_videos/movie.mp4` and `subtitles/movie.srt` are populated and present under their respective directories before running.*
