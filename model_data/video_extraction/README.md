# 📼 Video Extraction Source Media

This directory is the primary storage repository for the raw source video assets used by the **Video Scene Extractor** pipeline to slice and extract high-interest, short-form clips.

## 📂 Files Included

* **`movie.mp4`**: The raw, high-definition source video containing the full-length feature movie or episode.

## ⚙️ How the Video Scene Extractor Pipeline Works

1. **Subtitle Alignment**: Subtitles (`.srt`) corresponding to the video are processed to discover high-intensity action timestamps.
2. **Precision Slicing**: The `extract_clips.py` script matches timestamps in `timestamps/generated_timestamps.json` with this `movie.mp4` file.
3. **FFmpeg Slicing**: The script invokes `ffmpeg` as a subprocess to perform lossless or fast-transcode cutting of specific segments:
   ```bash
   ffmpeg -i movie.mp4 -ss [START_TIME] -to [END_TIME] -c:v libx264 -c:a aac [OUTPUT_CLIP_PATH]
   ```
4. **Output Generation**: Sliced clips are saved under `extracted_clips/` to be subsequently analyzed by emotion models and compiled into final vertical/horizontal video shorts.

## ⚠️ Notes for Custom Video Uploads

If you wish to substitute `movie.mp4` with a custom video:
* Ensure it is placed in this directory and named exactly `movie.mp4` (or update `VIDEO_PATH` inside `extract_clips.py`).
* Verify that the corresponding subtitle file exists under `subtitles/` named `movie.srt` so that subtitle timings align correctly with the video track.
* Standard `.mp4` format using H.264 video codec and AAC audio codec is highly recommended to prevent playback or rendering errors in downstream video composers (like MoviePy).
