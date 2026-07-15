# Rolling Stones Song Cohorts

This repository contains a machine-learning capstone project that groups Rolling Stones songs into audio-feature cohorts using Spotify-style track data.

The workflow cleans and explores song metadata, compares popularity patterns, reduces audio features with PCA, and applies MiniBatch K-Means clustering to create interpretable song cohorts.

## Highlights

- Rolling Stones Spotify song dataset
- Audio-feature cohort analysis
- Exploratory data analysis and visualizations
- PCA dimensionality reduction
- MiniBatch K-Means clustering
- Cluster profile summary
- Executive scholarly report

## Project Structure

```text
rolling-stones-song-cohorts/
├── data/
│   ├── Data_Dictionary_Creating_Cohorts_of_Songs.xlsx
│   ├── README.md
│   ├── rolling_stones_cluster_profiles.csv
│   ├── rolling_stones_song_clusters.csv
│   └── rolling_stones_spotify_cleaned.csv
├── docs/
│   ├── Executive_Scholarly_Report.pdf
│   └── project_summary.md
├── figures/
│   └── *.png
├── notebooks/
│   └── rolling_stones_song_cohorts.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## Methods

The notebook uses the following modeling features:

- acousticness
- danceability
- energy
- instrumentalness
- liveness
- loudness
- speechiness
- tempo
- valence
- duration
- popularity

The features are scaled with `StandardScaler`, visualized with PCA, and clustered with MiniBatch K-Means.

## Cluster Summary

The saved cluster profile file summarizes four song cohorts. In plain language:

- Cluster 0: longer, energetic live-feeling tracks with high liveness.
- Cluster 1: high-energy, more upbeat tracks with stronger valence.
- Cluster 2: more danceable and moderate-energy tracks.
- Cluster 3: very high-energy, fast-tempo, live-feeling tracks.

## Setup

Create a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

For macOS/Linux:

```bash
source .venv/bin/activate
```

## Run the Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/rolling_stones_song_cohorts.ipynb
```

## Notes

The notebook was cleaned to use repository-relative data paths, so it can run from the repo without depending on the original Desktop folder.
