# Movie Recommendation System

A command-line movie recommender built on the TMDB 5000 dataset, with three recommendation methods.

## Methods

1. **Most popular:** ranks movies with IMDb's weighted-rating formula, so films with only a handful of votes don't top the chart. Only movies above the 90th percentile of vote count qualify.
2. **Similar by title:** content-based filtering. It builds a TF-IDF matrix of plot overviews (English stop-words removed) and returns the 10 movies with the highest cosine similarity to the title you enter.
3. **Collaborative filtering:** user-based recommendations from the MovieLens ratings with `scikit-surprise` (KNN). This one is only in `MovieRecommenderv1.1`; in the main script it's still a placeholder.

## Run

```bash
pip install pandas scikit-learn
python MovieRecommender.py
```

Then choose a method from the menu. The CSV datasets (`tmdb_5000_movies.csv`, `tmdb_5000_credits.csv`, `ratings_small.csv`) are included in the repo.

A packaged Windows build (`MovieRecommender.exe`, made with PyInstaller) is also included.

## Tech

Python · pandas · scikit-learn · scikit-surprise · PyInstaller
