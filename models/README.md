# 🧠 Trained Models & Pipeline Scripts (`models`)

This directory houses the complete set of trained machine learning models, weights, configuration indices, tokenizers, embeddings, and executable pipeline scripts that power the **AI Reel & Shorts Generator** pipeline.

---

## 📂 Subdirectory Overview

The directory is divided into six specialized folders representing stages of the processing and generation pipeline:

### 1. ⚡ [**`reel_composer`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/reel_composer/README.md)
* **Core Code**: `reel_composer.py`
* **Role**: The master orchestration engine. Programmatically loads sliced video clips and selected soundtracks, performs duration alignments, applies audio levels, stitches them using **MoviePy**, and exports the final high-definition MP4 reel (`final_reel.mp4`).

### 2. 🥰 [**`scene_emotion_classifier`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/scene_emotion_classifier/README.md)
* **Core Files**: `model.safetensors`, `config.json`, `tokenizer.json`, token mapping, vocabulary, etc.
* **Role**: A fine-tuned **DistilBERT Sequence Classifier** (from Hugging Face `transformers`) that analyzes dialogue text to determine the dominant emotional category of a scene across 8 labels.

### 3. 🎯 [**`scene_importance_ranker`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/scene_importance_ranker/README.md)
* **Core File**: `importance_model.pkl`
* **Role**: A serialized machine learning classifier (e.g., Random Forest or Logistic Regression) that scores each scene's text/context to rank narrative importance, ensuring only the most significant clips are compiled.

### 4. 🎧 [**`semantic_music_matcher`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/semantic_music_matcher/README.md)
* **Core Files**: `music_dataframe.pkl`, `music_embeddings.pt`
* **Role**: Matches scene emotions and energy levels with background soundtracks. Utilizes PyTorch embeddings to compute cosine similarity between scene context and track metadata.

### 5. 🔍 [**`semantic_recommender`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/semantic_recommender/README.md)
* **Core Files**: `netflix_dataframe.pkl`, `netflix_embeddings.pt`
* **Role**: A semantic search/recommendation model mapping description fields from `netflix_titles.csv` using embeddings to suggest highly relevant TV shows or movies.

### 6. ✂️ [**`video_scene_extractor`**](file:///c:/Users/ARAVPALSULE/OneDrive/Desktop/ML-MODELS-INFO/models/video_scene_extractor/README.md)
* **Core Code**: `generate_timestamps.py`, `extract_clips.py`
* **Role**: Parses SRT subtitles, scores scenes by searching for action/emotion keywords, outputs a `generated_timestamps.json`, and runs `ffmpeg` to automatically slice the source video file into discrete clips.

---

## ⚙️ Model Dependencies & Architecture

* **NLP Models**: Transformer pipeline built on Hugging Face's `transformers` library, optimizing `distilbert-base-uncased` checkpoints with `safetensors` for rapid, secure execution.
* **Classical ML Models**: Feature extraction and classification using standard `scikit-learn` algorithms serialized as Pickle (.pkl) binaries.
* **Tensor & Embeddings Calculations**: Vector matrix calculations (such as cosine similarities) handled via PyTorch (`torch`).
* **Media Composers**: Movie slicing is automated via low-level `ffmpeg` binaries, and multi-track audio-video rendering is completed through `moviepy`.
