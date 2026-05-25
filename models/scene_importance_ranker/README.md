# 🎯 Scene Importance Ranker

This directory contains the machine learning classification model used to rank and score the significance or narrative intensity of video scenes based on their parsed subtitle contents.

## 📂 Files Included

* **`importance_model.pkl`**: A serialized Python Pickle binary containing the trained scikit-learn machine learning model.

---

## ⚙️ Model Details & Features

The **Scene Importance Ranker** is designed to distinguish between baseline filler scenes and high-intensity narrative spikes (e.g., action sequences, dramatic confrontations, critical plot points).

### Input Features Evaluated
* **Dialogue Word Count**: Length of the spoken text (longer lines can mean heavy exposition).
* **Capitalization Ratio**: Upper-case character frequency (indicating shouting, high tension, or alarms).
* **Keyword Density**: Relative occurrence of critical action/emotion trigger keywords (e.g., *danger, gun, revenge, death*).
* **Punctuation Intensity**: Occurrence of exclamation points `!` or question marks `?` (signaling emotional volatility).
* **Speech Velocity**: Number of words spoken per second (derived from subtitle duration timecodes).

---

## 💻 Python Usage Example

You can deserialize the model and use it within your pipeline using Python's `pickle` library:

```python
import pickle
import numpy as np

model_path = "models/scene_importance_ranker/importance_model.pkl"

# Load the trained classifier/regressor
with open(model_path, "rb") as f:
    importance_model = pickle.load(f)

# Example feature vector representing a scene:
# [word_count, caps_ratio, keyword_density, exclamation_count, speech_velocity]
features = np.array([[12, 0.4, 2.0, 3, 4.5]])

# Predict importance score (0.0 = low priority, 1.0 = highly critical)
importance_score = importance_model.predict(features)
print(f"Narrative Importance Rank: {importance_score[0]:.4f}")
```

## ⚙️ Role in the Generation Pipeline

During video processing, the pipeline feeds each extracted clip's subtitle text and timing features to the `importance_model`. The generated scores are then sorted, allowing the **Reel Composer** to filter out low-importance segments and stitch together only the highest-intensity peaks for the final vertical reel.
