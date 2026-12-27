# Task 3: Movie Recommendation System

## Problem

Recommend movies a user has not seen, based on past ratings.

## Data

MovieLens 100K: 100,000 ratings from 943 users on 1,682 movies.
The dataset is not included here. Get it from
[GroupLens](https://grouplens.org/datasets/movielens/100k/) or Kaggle and put
`u.data` and `u.item` in an `ml-100k` folder next to the notebook.

## Approach

- Data audit and exploratory analysis
- Per-user split: 70% train, 10% validation, 20% test
- Popularity baseline
- User-based and item-based collaborative filtering (cosine similarity)
- Matrix factorisation (truncated SVD)
- Evaluation with Precision@K (relevant = rating of 4 or higher)

## Results (test set)

| Model               | Precision@10 |
| ------------------- | ------------ |
| Popularity baseline | 0.140        |
| **SVD (best)**      | **0.263**    |

The full comparison of all four models is in the notebook.

## Libraries

pandas, NumPy, scikit-learn, matplotlib
