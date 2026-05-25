# 🥰 Scene Emotion Classifier (Fine-Tuned DistilBERT)

This directory contains the model checkpoint files for the **Scene Emotion Classifier**, a fine-tuned transformer model that predicts the dominant emotional profile of a scene based on dialogue transcripts or subtitles.

## 📂 Files Included

* **`model.safetensors`**: The main serialized model weights, stored in the secure and fast Hugging Face Safetensors format.
* **`config.json`**: Architectural configuration outlining the DistilBERT transformer hyperparameters and label mappings.
* **`tokenizer.json` / `tokenizer_config.json` / `special_tokens_map.json`**: Hugging Face tokenizer assets configured to parse raw text inputs into tokenized tensor representations.
* **`vocab.txt`**: Vocabulary mapping file consisting of 30,522 tokens aligned with standard uncased vocabulary.
* **`training_args.bin`**: Binary file storing the exact training arguments used during the Hugging Face Trainer execution.

---

## 🧠 Model Architecture

* **Base Model**: `distilbert-base-uncased` (a lightweight, fast, and efficient variant of BERT).
* **Task Type**: Single-label sequence classification (`DistilBertForSequenceClassification`).
* **Layers**: 6 transformer layers, 12 attention heads.
* **Embedding Dimension**: 768.
* **Vocab Size**: 30,522 tokens.
* **Output Labels**: 8 discrete emotion classes (`LABEL_0` through `LABEL_7`).

## 📊 Label Configuration

The model maps dialogue text inputs to 8 numeric classes, which represent key emotional profiles fine-tuned on the GoEmotions dataset:

| Label ID | Classification Name | Description / Emotional Context |
| :--- | :--- | :--- |
| **`0`** | `LABEL_0` | **Admiration & Approval**: Expressing positive validation or respect. |
| **`1`** | `LABEL_1` | **Amusement & Joy**: High-spirited comedy, humor, or happy moments. |
| **`2`** | `LABEL_2` | **Anger & Annoyance**: High-intensity aggression, conflict, or irritation. |
| **`3`** | `LABEL_3` | **Disapproval & Disgust**: Dislike, wincing, or moral disagreement. |
| **`4`** | `LABEL_4` | **Fear & Nervousness**: Terror, panic, warnings, or intense suspense. |
| **`5`** | `LABEL_5` | **Sadness & Grief**: Heartbreak, emotional crying, loss, or regret. |
| **`6`** | `LABEL_6` | **Surprise & Curiosity**: Inquisitive lines, shock, or plot twists. |
| **`7`** | `LABEL_7` | **Neutral / Flat**: Baseline factual narrative or passive dialogue. |

---

## 💻 Python Usage Example

You can load and query the model directly using the Hugging Face `transformers` library:

```python
from transformers import AutoTokenizer, AutoModelForSequenceClassification
import torch

model_path = "models/scene_emotion_classifier"

# Load tokenizer and model
tokenizer = AutoTokenizer.from_pretrained(model_path)
model = AutoModelForSequenceClassification.from_pretrained(model_path)

# Example subtitle dialogue
text = "Run! There is no time, the entire bridge is about to collapse!"

# Tokenize and predict
inputs = tokenizer(text, return_tensors="pt", truncation=True, padding=True)
with torch.no_grad():
    outputs = model(**inputs)
    logits = outputs.logits
    predicted_class_id = torch.argmax(logits, dim=-1).item()

print(f"Predicted Emotion Label ID: {predicted_class_id}")
```
