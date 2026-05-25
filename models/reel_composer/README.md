# ⚡ Reel Composer (Master Orchestrator Engine)

This folder contains the master composition and video rendering engine that stitches together the selected subclips and matched background music tracks into the final AI-generated reel or short.

## 📂 Files Included

* **`reel_composer.py`**: The core execution script that utilizes `moviepy` to assemble, sync, and export the final video.

---

## ⚙️ How the Script Works

The `reel_composer.py` script performs the following sequential operations:

1. **Loads Sliced Video Clips**:
   - Searches in `input_clips/` for all `.mp4` video clips.
   - Iterates through the sorted files, loading them via MoviePy's `VideoFileClip`.
2. **Computes Timings & Durations**:
   - Accumulates clip durations up to the target reel limit (default: **60 seconds**).
   - If a clip exceeds the target duration or remaining timeline room, it programmatically extracts a random continuous subclip from it.
3. **Stitches Video Tracks**:
   - Concatentates all clips into a single continuous video timeline using `concatenate_videoclips` with composition blending modes.
4. **Loads & Combines Soundtracks**:
   - Reads soundtrack files (`.mp3`) from the `soundtrack/` folder.
   - Combines multiple tracks (if needed) using `concatenate_audioclips`.
5. **Aligns Audio and Video**:
   - Compares the total duration of the combined video track against the audio track.
   - Trims the audio track or video track so that they are perfectly aligned down to the millisecond, preventing dead silence or static video frames.
6. **Exports & Renders**:
   - Programmatically binds the matched audio track to the video timeline.
   - Renders and exports the final video to `outputs/final_reel.mp4` using high-performance settings:
     * **Video Codec**: `libx264` (H.264 video encoding).
     * **Audio Codec**: `aac` (Advanced Audio Coding).
     * **Frame Rate**: `24 FPS` (cinematic standard).

---

## 🔧 Configurable Settings

Inside `reel_composer.py`, you can modify these hyperparameters:

* `FINAL_REEL_DURATION` (default: `60`): Total maximum length of the output reel in seconds.
* `MIN_CLIP_DURATION` (default: `5`): Minimum threshold length for an individual scene subclip.
* `MAX_CLIP_DURATION` (default: `20`): Maximum threshold length for an individual scene subclip.
* `CLIPS_FOLDER` (default: `"input_clips"`): Path to the folder containing scene files to stitch.
* `SOUNDTRACK_FOLDER` (default: `"soundtrack"`): Path to the folder containing matched audio files.
* `OUTPUT_PATH` (default: `"outputs/final_reel.mp4"`): Destination path for the exported short video.

---

## 🚀 Execution Instructions

Run the script directly from your terminal:

```bash
python models/reel_composer/reel_composer.py
```

*Make sure the directories specified under paths (`input_clips/`, `soundtrack/`, and `outputs/`) exist before executing.*
