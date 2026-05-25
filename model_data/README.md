# 📊 Model Data Directory (`model_data`)

This directory houses the diverse datasets, subtitle scripts, and media resources required to train, validate, and test the machine learning components of the **AI Reel & Shorts Generator** pipeline.

---

## 📂 Subdirectory Breakdown

The directory is structured into the following task-specific folders:

### 1. 🎬 [**`movie_recommendation`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/movie_recommendation/README.md)
* **Target File**: `netflix_titles.csv`
* **Purpose**: Serves as the repository of metadata for movies and TV shows. Used by the **Semantic Movie Recommender** to suggest similar or contextually relevant cinematic works based on titles and descriptions.

### 2. 🎵 [**`music_recommendation`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/music_recommendation/README.md)
* **Target File**: `music_dataset.csv`
* **Purpose**: Contains cataloged tracks categorized by emotion, mood (e.g., *action, suspense, emotional*), genre (e.g., *trailer, ambient, piano*), and intensity/energy (0.0 to 1.0). Used by the **Semantic Music Matcher** to find appropriate audio pairings for emotional scenes.

### 3. 🎭 [**`scene_classification`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/scene_classification/README.md)
* **Target Files**: `train.tsv`, `dev.tsv`, `test.tsv`
* **Purpose**: Split dataset containing transcript texts mapped to specific emotion indices. Used for fine-tuning the **DistilBERT Sequence Classifier** to evaluate speech/dialogue emotion.

### 4. 📝 [**`scene_importance`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/scene_importance/README.md)
* **Target Files**: Subtitles (`.srt` files) for the first five episodes of the sci-fi thriller series *DARK*.
* **Purpose**: Subtitle timing blocks parsed by the **Scene Importance Ranker** and **Video Scene Extractor** to isolate timestamps of critical dialogue.

### 5. 📼 [**`video_extraction`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/video_extraction/README.md)
* **Target File**: `movie.mp4`
* **Purpose**: The primary raw high-quality source video clip from which the **Video Scene Extractor** slices scene files using `ffmpeg`.

---

## 🔒 Data Privacy & Integrity

* Do not rename or restructure file configurations unless updating matching file loading paths in the `models/` execution scripts.
* Raw media file formats should strictly align with `ffmpeg` and `moviepy` decoders (prefer standard H.264 video with AAC audio inside `.mp4` container).
