# Predicting High-Ownership Steam Games

ITCS 3156: Intro to Machine Learning, UNC Charlotte, Fall 2026. Ivan Bodnar.

Predicts whether a Steam game reaches high ownership (at least 35,000 estimated owners, the 75th percentile) using only store-page features, comparing logistic regression and a decision tree.

## Notebooks

- `SteamDataSet.ipynb`: data preparation, visual exploration, decision tree
- `Logistic_Regression_Steam_Data.ipynb`: logistic regression

## Data

**Download the exact file used:** [steam_games.csv on Google Drive](https://drive.google.com/file/d/1YAtzYzD6ZDHSvXwv0UlqTDeWILTBpuk8/view?usp=sharing) (89,618 games, 31 columns; too large for GitHub).

Original source: Steam Games Dataset 2025 (Ermilov et al., Kaggle), https://www.kaggle.com/datasets/artermiloff/steam-games-dataset. The file above is a 31-column version of its cleaned March 2025 file.

**To reproduce:** put `steam_games.csv` in Google Drive at `MyDrive/steam_games.csv` (or next to the notebooks), open each notebook in Colab, and run all cells top to bottom.

## Results (test set)

| Model | ROC AUC | Accuracy | Precision | Recall |
| --- | --- | --- | --- | --- |
| Logistic regression (cutoff 0.30) | 0.775 | 73.5% | 50.6% | 64.1% |
| Decision tree with release year | 0.796 | 75.5% | 53.7% | 65.9% |
