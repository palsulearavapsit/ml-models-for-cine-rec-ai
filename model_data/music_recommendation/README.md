# 🎵 Music Recommendation Metadata

This folder contains the catalog of background soundtrack files and metadata descriptions used by the **Semantic Music Matcher** to find the most fitting audio pairing for extracted video clips.

## 📂 Files Included

* **`music_dataset.csv`**: Metadata indexing background tracks by their musical styles, emotional characteristics, and energy levels.

## 📊 Dataset Schema

The columns of `music_dataset.csv` are structured as follows:

| Column | Type | Description |
| :--- | :--- | :--- |
| `track_name` | String | Name of the audio track file (e.g., `Epic Battle Rise`, `Sad Piano Echo`). |
| `mood` | String | Emotional category (e.g., `action`, `suspense`, `emotional`, `motivational`). |
| `genre` | String | Architectural style/arrangement (e.g., `trailer`, `ambient`, `piano`, `orchestral`). |
| `energy` | Float | Narrative intensity value ranging from `0.0` (low energy, quiet) to `1.0` (high energy, powerful action). |

### Example Entries

```csv
track_name,mood,genre,energy
Epic Battle Rise,action,trailer,0.95
Dark Suspense Drone,suspense,ambient,0.4
Sad Piano Echo,emotional,piano,0.25
Heroic Victory,motivational,orchestral,0.85
```

## 🧠 Integration with the Video Pipeline

1. **Clip Extraction**: The video parser slices raw video into clips and assigns them an emotional class and intensity score.
2. **Text-Music Embeddings**: The **Semantic Music Matcher** encodes the clip description and mapped emotion, then searches the music embeddings (`music_embeddings.pt`) created from this metadata.
3. **Soundtrack Pairing**: Matches the clip's energy and mood with the appropriate track from this database, programmatically downloading or binding it to the clip during the reel composition stage.
