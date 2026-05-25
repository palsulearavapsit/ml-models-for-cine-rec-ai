# 🎧 Semantic Music Matcher

This directory houses the semantic indexing data structures and PyTorch tensors used to automatically recommend and match video scene clips with the most contextually relevant background music soundtracks.

## 📂 Files Included

* **`music_dataframe.pkl`**: A serialized Pandas DataFrame containing the soundtrack catalog metadata (track names, mood classifications, genres, and energy indices).
* **`music_embeddings.pt`**: A PyTorch tensor containing pre-computed high-dimensional vector embeddings for each music track, mapped using a shared semantic text-audio encoder.

---

## ⚙️ How the Semantic Matcher Works

The matching system leverages semantic vector spaces to align textual narrative moods with audio profiles:

```mermaid
graph LR
    A[Extracted Scene Text / Mood] --> B[Text Encoder]
    B -->|Generates Query Vector| C[Cosine Similarity Search]
    D[music_embeddings.pt] --> C
    C -->|Calculates Closest Matches| E[music_dataframe.pkl]
    E -->|Selects Track| F[Match Result]
```

1. **Embedding Generation**: The textual descriptions of soundtracks (`mood`, `genre`, `energy`) are mapped into a high-dimensional vector space.
2. **Scene Querying**: When a video scene is parsed, its dialogue text, classification emotion, and intensity rank are packaged into a textual search query.
3. **Similarity Search**: The pipeline uses PyTorch to compute the cosine similarity between the query's embedding vector and the pre-computed track embeddings in `music_embeddings.pt`:
   $$\text{Cosine Similarity} = \frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\| \|\mathbf{v}\|}$$
4. **Metadata Lookup**: It ranks the results and queries the index in `music_dataframe.pkl` to fetch the best-suited background track name, loading it programmatically for audio-video composition.

---

## 💻 Python Usage Example

You can load and compute cosine similarity matches using PyTorch and Pandas:

```python
import torch
import pickle

# Load track metadata and embeddings
with open("models/semantic_music_matcher/music_dataframe.pkl", "rb") as f:
    df_music = pickle.load(f)
embeddings_music = torch.load("models/semantic_music_matcher/music_embeddings.pt")

# Example: Say we generated a 384-dimensional query vector for a suspenseful scene
# (Ensure query_embedding is a PyTorch tensor of matching dimensions)
query_embedding = torch.randn(1, 384) 

# Compute cosine similarity
similarities = torch.nn.functional.cosine_similarity(query_embedding, embeddings_music)
best_match_idx = torch.argmax(similarities).item()

# Get matching track
matched_track = df_music.iloc[best_match_idx]
print(f"Matched Background Track: {matched_track['track_name']} (Mood: {matched_track['mood']})")
```
