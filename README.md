# machine_learning — a worked pass through 『파이썬 머신러닝 완벽 가이드』, one notebook per section

46 Jupyter notebooks following 권철민's *파이썬 머신러닝 완벽 가이드* (Wikibooks) from NumPy/pandas through recommendation systems, plus a short visualization appendix.

- **What these are**
    - notebooks re-typed and re-run section by section, not copied — outputs are from my own runs, and the Korean commentary is where I restated a concept until it held
    - folder numbering follows the **book's chapters**; file numbering follows the **book's section numbers**, so `3.classification_evaluation/4.2_결정트리.ipynb` is section 4.2
- **What they are not**
    - not a tutorial series and not a library — there is no shared module, and each notebook stands alone
    - not a faithful reproduction of the book's code; where an API had moved on since publication, the notebook uses the current one

## Chapter map

| Folder | Book chapter | Contents |
|---|---|---|
| `0.data` | 1. 파이썬 기반 머신러닝 | NumPy, pandas data handling |
| `1.ml_python` | 2. 사이킷런으로 시작하는 머신러닝 | first model (iris), built-in datasets, model selection, preprocessing, Titanic survival |
| `2.ml_sklearn` | 3. 평가 | accuracy → precision/recall → F1 → ROC-AUC, Pima diabetes |
| `3.classification_evaluation` | 4. 분류 | decision tree, ensembles (RF·GBM·XGBoost·LightGBM), Bayesian hyperparameter tuning, stacking, credit-card fraud, Santander |
| `4.regression` | 5. 회귀 | gradient descent, linear/polynomial/regularized models, logistic regression, regression trees, Bike Sharing, House Price |
| `5.dimension_reduction` | 6. 차원 축소 | PCA, LDA, SVD, NMF |
| `6.clustering` | 7. 군집화 | K-Means, cluster evaluation, Mean Shift, GMM, DBSCAN, customer segmentation |
| `7.text_vectorization` | 8. 텍스트 분석 | preprocessing·BOW, 20 Newsgroups classification, sentiment analysis, topic modeling, document clustering/similarity, Korean text (Naver movie reviews), Mercari |
| `8.recommendation` | 9. 추천 시스템 | content-based (TMDB 5000), item-based collaborative filtering, latent-factor CF, the Surprise package |
| `9.visual_library` | — | matplotlib and seaborn reference notebooks, written alongside rather than from the book |

## Structure

```
0.data/
  1.3 넘파이.ipynb · 1.4 데이터 핸들링 - 판다스.ipynb
  titanic/               train.csv · test.csv · gender_submission.csv · aggregate_clicks.txt
1.ml_python/             2.2 ~ 2.6 — scikit-learn fundamentals
2.ml_sklearn/            3.1 ~ 3.6 — evaluation metrics
3.classification_evaluation/  4.2 ~ 4.11 + feature_selection_basic.ipynb
4.regression/            5.3 ~ 5.10
5.dimension_reduction/   6-2 ~ 6-5
6.clustering/            7-1 ~ 7-6
7.text_vectorization/    8.2 ~ 8.10 (8.10 Mercari ships in two variants: Kaggle-kernel and local)
8.recommendation/        9.1 ~ 9.4
9.visual_library/        Visualization_Matplotlib.ipynb · Visualization_Seaborn.ipynb + titanic_train.csv
```

## Data

Only Titanic is committed — `0.data/titanic/` and `9.visual_library/titanic_train.csv`. Everything else is too large or too licensed to vendor, and each notebook expects its file **next to itself** (paths are relative, mostly `./`):

| Expected file | Source | Used by |
|---|---|---|
| `titanic_train.csv` | Kaggle — Titanic (`train.csv`, renamed) | 2.6, 9.visual_library |
| `diabetes.csv` | Kaggle — Pima Indians Diabetes | 3.6 |
| `human_activity/{train,test}/{X,y}_*.txt` | UCI — Human Activity Recognition Using Smartphones | 4.2 |
| `train_santander.csv` | Kaggle — Santander Customer Satisfaction | 4.9 |
| `creditcard.csv` | Kaggle — Credit Card Fraud Detection | 4.10 |
| `bike_train.csv` | Kaggle — Bike Sharing Demand | 5.9 |
| `house_price.csv` | Kaggle — House Prices: Advanced Regression Techniques | 5.10 |
| `labeledTrainData.tsv` | Kaggle — Bag of Words Meets Bags of Popcorn | 8.5 |
| `ratings_train.txt` · `ratings_test.txt` | Naver sentiment movie corpus (NSMC) | 8.9 |
| `mercari_train.tsv` | Kaggle — Mercari Price Suggestion Challenge | 8.10 |
| `tmdb-5000-movie-dataset/tmdb_5000_movies.csv` | Kaggle — TMDB 5000 Movie Dataset | 9.1 |
| `ml-latest-small/{movies,ratings}.csv` | MovieLens — ml-latest-small | 9.2 ~ 9.4 |

A notebook that cannot find its file fails at the first read — that is the expected state on a fresh clone, not a broken notebook.

## Prerequisites

| | Required | Notes |
|---|---|---|
| **Python 3.8+** | ✔ | Jupyter Notebook or JupyterLab. |
| **Core stack** | ✔ | `numpy` · `pandas` · `matplotlib` · `seaborn` · `scikit-learn` |
| **Per-chapter extras** | as needed | ch4: `xgboost` · `lightgbm` · `hyperopt` · `imbalanced-learn` (SMOTE) — ch8: `nltk` (plus `nltk.download`ed corpora) and `konlpy` for the Korean notebook, which additionally needs a JDK — ch9: `scikit-surprise` |
| **Pinned versions** | none | There is no `requirements.txt`; the notebooks were run against whatever was current at the time. Some deprecation warnings on a fresh install are expected. |

## Principles

- one notebook per section, run top to bottom — a notebook whose outputs I did not reproduce does not get committed
- commentary in Korean, in my own words, at the point where the concept first bites — restating is the study, the code alone is not
- practice notebooks keep the failed attempts' surrounding cells where the failure taught something

## Attribution

Follows *파이썬 머신러닝 완벽 가이드* by 권철민 (Wikibooks). The book's structure, worked examples, and dataset choices are the author's; the code and commentary here are my own retyping and notes. Personal study material — no license grant of its own. Buy the book if you are working through it.
