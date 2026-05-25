# 🔍 Semantic Movie Recommender

This directory contains the indexing metadata and semantic vector representations used to power the **Semantic Movie Recommender**, which suggests contextually related movies and TV shows based on the mood, description, or genre of target clips.

## 📂 Files Included

* **`netflix_dataframe.pkl`**: A serialized Pandas DataFrame storing Netflix titles, ratings, release years, and detailed description summaries.
* **`netflix_embeddings.pt`**: A PyTorch tensor containing pre-computed semantic embeddings for each title's descriptive metadata.

---

## ⚙️ How the Recommendation Model Works

The recommender uses state-of-the-art **sentence embeddings** to map natural language plot descriptions into a high-dimensional vector space where semantic similarity corresponds to physical proximity:

1. **Text Encoding**: Titles and plot summaries from `netflix_titles.csv` are encoded using a pre-trained SentenceTransformer model to construct deep text representations.
2. **Indexing**: These embeddings are compiled into a unified tensor file `netflix_embeddings.pt`, while original metadata fields are indexed in `netflix_dataframe.pkl`.
3. **Semantic Querying**: Users can input text descriptions (e.g., *"dark time travel mystery with family secrets"* or *"epic futuristic action sci-fi"*). The system encodes this query and measures cosine similarity against the indexed representations.
4. **Ranking & Filtering**: It outputs the top $N$ titles that have the highest cosine similarity score, serving to suggest relevant inspiration, background soundtracks, or source movies.

---

## 💻 Python Usage Example

You can implement custom semantic search queries using the code block below:

```python
import torch
import pickle

# Load database and pre-computed embeddings
with open("models/semantic_recommender/netflix_dataframe.pkl", "rb") as f:
    df_netflix = pickle.load(f)
embeddings_netflix = torch.load("models/semantic_recommender/netflix_embeddings.pt")

# Assume we encoded our text query: "tense, psychological thriller with plot twists"
# (Ensure query_embedding matches the dimensions of embeddings_netflix, e.g., 384 or 768)
query_embedding = torch.randn(1, 384)

# Calculate cosine similarities
similarities = torch.nn.functional.cosine_similarity(query_embedding, embeddings_netflix)
top_k_indices = torch.topk(similarities, k=3).indices.tolist()

# Print Top 3 Recommendations
print("\nTop 3 Recommended Matches:")
for rank, idx in enumerate(top_k_indices, 1):
    row = df_netflix.iloc[idx]
    print(f"{rank}. {row['title']} ({row['release_year']}) - Genre: {row['listed_in']}")
    print(f"   Summary: {row['description']}\n")
```
