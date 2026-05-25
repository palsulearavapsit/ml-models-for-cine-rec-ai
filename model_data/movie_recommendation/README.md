# 🎬 Movie Recommendation Dataset

This directory contains the metadata registry used to power the **Semantic Movie Recommender**.

## 📂 Files Included

* **`netflix_titles.csv`**: A structured database of Netflix movies and TV shows.

## 📊 Dataset Schema

The `netflix_titles.csv` file contains the following metadata fields:

| Column | Type | Description |
| :--- | :--- | :--- |
| `show_id` | String | Unique identifier for each show (e.g., `s1`, `s2`). |
| `type` | String | Classification of content: `Movie` or `TV Show`. |
| `title` | String | The official title of the movie or show. |
| `director` | String | Director(s) of the movie/show. |
| `cast` | String | Main cast members listed sequentially. |
| `country` | String | Country or countries of production. |
| `date_added` | String | Date when the title was added to Netflix. |
| `release_year`| Integer | Original release year of the content. |
| `rating` | String | Content rating classification (e.g., `PG-13`, `TV-MA`). |
| `duration` | String | Runtime of movie (e.g., `90 min`) or number of seasons (`2 Seasons`). |
| `listed_in` | String | Genres/categories (e.g., `Documentaries`, `Action & Adventure`). |
| `description` | String | A brief summary paragraph of the plot. |

## 🧠 Connection to Machine Learning Models

The `description` and `title` fields in this dataset are passed to a semantic text encoder (like sentence-transformers) to construct high-dimensional vector embeddings (`netflix_embeddings.pt`), which are indexed and stored inside the `models/semantic_recommender/` folder. This allows the system to recommend contextually related media works based on cosine similarity of natural language descriptions.
