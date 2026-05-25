# 🎬 AI Reel & Shorts Generator (ML-MODELS-INFO)

Welcome to the **AI Reel & Shorts Generator**! This repository contains the complete suite of machine learning models, training data, and processing pipelines designed to automatically transform raw long-form videos (like movies or episodes) into engaging, high-impact, short-form content such as Instagram Reels, YouTube Shorts, or TikToks.

By leveraging advanced natural language processing (NLP), computer vision pipelines, semantic retrieval, and programmatic video editing, the system analyzes subtitles, extracts the most dramatic/emotional scenes, pairs them with contextually fitting audio tracks, and compiles a polished final video.

---

## 🚀 System Architecture & Pipeline Workflow

The generative pipeline is divided into distinct, modular steps:

```mermaid
graph TD
    A[Raw Input Video & Subtitles] --> B[Video Scene Extractor]
    B -->|Generates Timestamps & Subclips| C[Scene Emotion Classifier]
    B -->|Subtitle Intensity Data| D[Scene Importance Ranker]
    C & D --> E[Semantic Music Matcher]
    E -->|Selects Soundtrack| F[Reel Composer]
    B -->|Slices Clips| F
    F -->|Renders & Stitches| G[Final AI Reel/Short .mp4]
    
    H[Semantic Recommender] -.->|Optional: Suggest Source Content| A
```

1. **Extraction (`models/video_scene_extractor`)**:
   - Parses subtitle files (`.srt`).
   - Flags emotional triggers, intense keywords (e.g., *danger, fight, gun, war, love, revenge*).
   - Generates timestamps and uses `ffmpeg` to automatically slice raw input videos into isolated high-potential clips.
2. **Emotion Classification (`models/scene_emotion_classifier`)**:
   - A fine-tuned **DistilBERT** Sequence Classifier analyzes clip dialogues to categorize the underlying emotion (e.g., joy, anger, fear, sadness, surprise) into 8 distinct emotional profiles.
3. **Importance Ranking (`models/scene_importance_ranker`)**:
   - A serialized machine learning classifier ranks clip importance and narrative density, ensuring only the most significant clips are shortlisted for the final composition.
4. **Semantic Music Matching (`models/semantic_music_matcher`)**:
   - Compares the semantic embeddings of the scenes against a database of music tracks containing metadata fields like `mood`, `genre`, and `energy`.
   - Uses PyTorch embeddings to select the best corresponding track.
5. **Contextual Recommendation (`models/semantic_recommender`)**:
   - A recommendation engine mapping descriptions of Netflix movies and shows (`netflix_titles.csv`) using semantic embeddings to recommend contextually related media content.
6. **Reel Composition (`models/reel_composer`)**:
   - The master orchestrator script (`reel_composer.py`) loads video subclips and matched soundtracks.
   - Programmatically cuts, trims, aligns audio levels, applies timings, stitches everything together via `MoviePy`, and outputs a high-definition vertical or landscape short video (`outputs/final_reel.mp4`).

---

## 📂 Repository Structure

The project is structured into two main directories:

* **`model_data/`**: The raw datasets, training splits, and source assets used to train, evaluate, and test the machine learning models.
* **`models/`**: The trained model weights, tokenizer configs, embeddings, metadata indices, and execution scripts.

```directory
ML-MODELS-INFO/
├── model_data/                    # Raw datasets & source media
│   ├── movie_recommendation/      # Netflix title CSV for semantic recommender
│   ├── music_recommendation/      # Soundtrack CSV with mood & energy tags
│   ├── scene_classification/      # Emotion classification train/dev/test TSV files
│   ├── scene_importance/          # Subtitle files (.srt) from the TV show "DARK"
│   └── video_extraction/          # Raw input movie mp4 file
│
└── models/                        # Models, weights, & pipeline code
    ├── reel_composer/             # Final stitcher & video rendering pipeline
    ├── scene_emotion_classifier/  # Fine-tuned DistilBERT transformer model checkpoints
    ├── scene_importance_ranker/   # Pickled scene significance classifier
    ├── semantic_music_matcher/    # PyTorch soundtrack embedding matcher
    ├── semantic_recommender/      # Netflix semantic recommender indices
    └── video_scene_extractor/      # ffmpeg-based video slicing & subtitle keyword parser
```

---

## 🛠️ Prerequisites & Installation

To run the complete pipeline locally, you will need the following system dependencies installed:

1. **FFmpeg**: Required for high-performance video slicing and audio manipulation.
   - *Windows*: Install via Chocolatey `choco install ffmpeg` or download from [ffmpeg.org](https://ffmpeg.org).
   - *macOS*: Install via Homebrew `brew install ffmpeg`.
   - *Linux*: Install via APT `sudo apt install ffmpeg`.
2. **Python 3.8+**: Make sure Python and `pip` are updated.

### Install Python Dependencies

```bash
pip install torch transformers moviepy pysrt scikit-learn pandas numpy
```

---

## 📖 Subdirectory Documentation

For detailed information about individual datasets, configurations, model architectures, and custom parameters, refer to the READMEs in each folder:

### 📊 Model Data
* [**`model_data/` Overview**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/README.md)
* [🎬 **Movie Recommendation Dataset**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/movie_recommendation/README.md)
* [🎵 **Music Recommendation Metadata**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/music_recommendation/README.md)
* [🎭 **Scene Emotion Classification splits**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/scene_classification/README.md)
* [📝 **Scene Importance Subtitles (DARK)**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/scene_importance/README.md)
* [📼 **Video Extraction Source Media**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/model_data/video_extraction/README.md)

### 🧠 Trained Models & Scripts
* [**`models/` Overview**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/README.md)
* [⚡ **Reel Composer (Orchestration Engine)**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/reel_composer/README.md)
* [🥰 **Scene Emotion Classifier (DistilBERT)**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/scene_emotion_classifier/README.md)
* [🎯 **Scene Importance Ranker (Random Forest/Regressor)**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/scene_importance_ranker/README.md)
* [🎧 **Semantic Music Matcher (Embeddings Index)**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/semantic_music_matcher/README.md)
* [🔍 **Semantic Movie Recommender**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/semantic_recommender/README.md)
* [✂️ **Video Scene Extractor (PySRT & ffmpeg Pipeline)**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/video_scene_extractor/README.md)

---

## 📝 Authors & License

This project is curated for automating advanced media content creation via custom-trained AI pipelines.
Licensed under the [MIT License](LICENSE).
