# 🎭 Scene Emotion Classification Splits

This folder contains the training, validation, and testing dataset splits used to fine-tune the **DistilBERT Emotion Sequence Classifier** (`models/scene_emotion_classifier`).

## 📂 Files Included

* **`train.tsv`**: The primary dataset split used to train the sequence classification model weights.
* **`dev.tsv`**: The validation set used for checking performance and tuning model hyperparameters during training.
* **`test.tsv`**: The final held-out test split used to compute unbiased accuracy, F1 score, and validation metrics.

## 📊 Dataset Format

All files are Tab-Separated Values (TSV) containing three unnamed columns:

1. **Dialogue Text**: The exact line of spoken text, subtitle block, or scene description (e.g., `WHY THE FUCK IS BAYLESS ISOING`).
2. **Emotion Label ID**: An integer label identifier ranging from `0` to `7` representing grouped emotion classes.
3. **Internal Hash ID**: A unique string hash matching individual dataset sources (e.g., `eezlygj`).

### Example Rows

```tsv
My favourite food is anything I didn't have to cook myself.	27	eebbqej
Now if he does off himself, everyone will think hes having a laugh screwing with people instead of actually dead	27	ed00q6i
WHY THE FUCK IS BAYLESS ISOING	2	eezlygj
To make her feel threatened	14	ed7ypvh
Dirty Southern Wankers	3	ed0bdzj
```

## 🧠 Training & Model Mapping

The dataset is mapped to the Hugging Face transformer pipeline. The 8 label indices in this dataset (aligned to the model's `id2label` config: `LABEL_0` through `LABEL_7`) correspond to standard categorized emotional profiles:
* **Anger / Annoyance**
* **Fear / Nervousness**
* **Joy / Excitement / Amusement**
* **Sadness / Grief / Remorse**
* **Love / Caring / Admiration**
* **Surprise / Confusion / Curiosity**
* **Approval / Optimism / Gratitude**
* **Neutral / Others**

These labels enable the system to automatically analyze the tone of the spoken dialogues in subtitles and classify their emotional contexts.
