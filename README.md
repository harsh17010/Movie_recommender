# CineMatch - Movie Recommender

A Streamlit movie recommendation application built with collaborative filtering. It provides movie-to-movie similarity recommendations and personalized recommendations based on an existing MovieLens user's rating history.

## Features

- Find movies similar to a selected movie
- Generate personalized recommendations for an existing MovieLens user
- Predict ratings for unseen movies
- Exclude movies already rated by the selected user
- Display similarity scores and predicted ratings
- Uses precomputed model artifacts for fast interactive recommendations
- Includes a fallback to the global mean rating when a prediction cannot be calculated

## Project structure

```text
Movie_recommender/
├── app.py
├── movie_info.csv
├── item_similarity.pkl
├── train_matrix.pkl
├── global_mean.pkl
├── requirements.txt
└── README.md
```

## Recommendation approach

The application uses an item-item collaborative-filtering workflow:

1. Load the precomputed user-movie rating matrix.
2. Load the item similarity matrix.
3. For a selected movie, rank other movies by similarity.
4. For a selected user, identify movies they have not rated.
5. Estimate ratings using the user's existing ratings weighted by item similarity.
6. Return the highest-scoring unseen movies.

## Run locally

```bash
git clone https://github.com/harsh17010/Movie_recommender.git
cd Movie_recommender

python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS/Linux
# source .venv/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

The application opens in the browser at the local Streamlit URL shown in the terminal.

## Model artifacts

The application expects these files in the project root:

- `item_similarity.pkl`: precomputed item-to-item similarity matrix
- `train_matrix.pkl`: user-movie rating matrix
- `global_mean.pkl`: global fallback rating
- `movie_info.csv`: movie IDs and titles

## Technology stack

- Python
- Streamlit
- Pandas
- NumPy
- Joblib
- Collaborative filtering
- MovieLens-style rating data

## Notes

This is an academic recommendation-system project. It currently recommends for users already present in the stored MovieLens rating matrix; it does not include a user-registration or online model-training workflow.
