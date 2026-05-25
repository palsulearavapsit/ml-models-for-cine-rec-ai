# 📝 Scene Importance Subtitle Files (DARK Series)

This folder contains subtitle files (`.srt`) from the acclaimed German sci-fi thriller series ***DARK*** (Season 1, Episodes 1 to 5). These files are utilized by both the **Scene Importance Ranker** and the **Video Scene Extractor** pipelines.

## 📂 Files Included

* **`DARK.S01E01.720p.NF.WEBRip.DD5.1.x264-NTb.srt`**: Subtitles for Episode 1 (*"Secrets"*).
* **`DARK.S01E02.Lies.2160p.NF.WEBRip.DDP5.1.x264-NTb.srt`**: Subtitles for Episode 2 (*"Lies"*).
* **`DARK.S01E03.Past.And.Present.2160p.NF.WEBRip.DDP5.1.x264-NTb.srt`**: Subtitles for Episode 3 (*"Past and Present"*).
* **`DARK.S01E04.Double.Lives.1080p.NF.WEBRip.DDP5.1.x264-NTb.srt`**: Subtitles for Episode 4 (*"Double Lives"*).
* **`dark.s01e05.internal.1080p.web.x264-strife.srt`**: Subtitles for Episode 5 (*"Truth"*).

## 📄 Subtitle Format

Subtitles follow the standard **SubRip (SRT)** format, containing sequential block counters, precise start/end timecodes, and the spoken dialogue:

```srt
1
00:00:23,000 --> 00:00:26,050
We trust that time is linear.

2
00:00:26,200 --> 00:00:30,120
That it proceeds eternally, uniformly.
Into infinity.
```

## ⚙️ How the Pipeline Uses Subtitles

1. **Dialogue Parsing**: The **Video Scene Extractor** script (`generate_timestamps.py`) parses the SRT files using `pysrt`.
2. **Keyword Scoring**: It scans subtitle text for semantic trigger words indicating emotional peaks or high-tension narrative moments (e.g., *kill, run, danger, love, revenge, fight, gun, war, death, escape*).
3. **Timestamp Generation**: If trigger words are found, the script generates timestamp coordinates (converting commas `,` to periods `.` for compatability with ffmpeg) and writes them to a JSON mapping file.
4. **Significance Ranking**: The **Scene Importance Ranker** evaluates these textual blocks to calculate scene narrative weight, which determines if the scene should be selected for the compiled AI reel.
