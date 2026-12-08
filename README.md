# Movie_Recommendation_System

A movie recommendation system built in Python. It predicts how many stars a user will give a movie, and
suggests a top-10 list of movies for each user. Five methods are built and compared with a proper
train / validation / test evaluation.

## Methods
1. **Popularity** – recommends movies with a high average rating and many ratings (baseline)
2. **Content-based** – recommends movies with genres and decade similar to the movies the user liked
3. **User-based KNN** – uses the ratings of the most similar users (collaborative filtering)
4. **SVD** – matrix factorisation that learns hidden "taste factors" to fill the missing ratings
5. **Hybrid** – a weighted mix of SVD, content-based and popularity scores

Extra: k-means clustering of movies, and a demo that handles a wrong movie title and a new user (cold start).

## Dataset
MovieLens small dataset, GroupLens Research, University of Minnesota
(https://grouplens.org/datasets/movielens/latest/)

| File | Content |
|---|---|
| `movies.csv` | 9,742 movies (title, genres) |
| `ratings.csv` | 100,836 ratings from 610 users (0.5 to 5 stars) |

About 98.3% of the user-movie table is empty (sparsity), which is the main challenge of the project.

## Project files
- `Movie_Recommendation_System.ipynb` – the full project (run this)
- `movies.csv`, `ratings.csv` – data (keep them in the same folder as the notebook)
- `requirements.txt` – required libraries
- `README.md` – this file

## How to run
1. Download or clone this repository.
2. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
3. Start Jupyter:
   ```
   jupyter notebook
   ```
4. Open `Movie_Recommendation_System.ipynb` and click **Kernel -> Restart & Run All**.
   Running takes about 15 seconds.

## Evaluation
- **Split:** 70% train, 10% validation (to choose parameters), 20% test (used once at the end).
- **RMSE:** average error between the predicted and the real stars (lower is better).
- **Precision@10 / Recall@10:** quality of the top-10 list. A movie is relevant if the user gave it 4 stars or more in the test set.

## Results (test set)

| Model | RMSE | Precision@10 | Recall@10 |
|---|---|---|---|
| Global mean (baseline) | 1.0488 | – | – |
| User mean (baseline) | 0.9497 | – | – |
| Movie mean (baseline) | 0.9675 | – | – |
| Popularity | – | 0.1098 | 0.0927 |
| Content-based | – | 0.0112 | 0.0097 |
| User-based KNN (k=200) | **0.8815** | 0.1249 | 0.1084 |
| SVD (10 factors) | 0.9210 | 0.1255 | 0.1011 |
| **Hybrid** | – | **0.1382** | **0.1186** |

- KNN gives the lowest RMSE (about 16% better than the global-mean baseline).
- The hybrid model gives the best top-10 list (about 26% better Precision@10 than popularity).

## Limitations
- The table is 98.3% empty, so predictions rest on little data.
- Cold start: 6,092 of 9,742 movies have fewer than 5 ratings, and a new user has no history (the demo shows popular movies for new users).
- Content features use only genres and decade (no actors, plot or tags).
- Popular movies are recommended more often (popularity bias).
- The best KNN value (k=200) is the last value tried, so a larger k might be better.
- Results are offline metrics only; real users were not tested.



