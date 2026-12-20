# Resource-Efficient Machine Learning for Fake News Detection

Source code and results of a master's thesis at the Transport and Telecommunication Institute (TSI), Riga.

The project compares five ways of learning from few labelled articles: Supervised Learning, Random Sampling, Active Learning, Semi-Supervised Learning and a hybrid of the last two. All use TF-IDF features and Logistic Regression.

## Main result

Macro F1-score on the WELFake test set (mean of 20 runs):

| Labelled articles | Supervised Learning | Active Learning |
|---|---|---|
| 1% | 0.849 | 0.896 |
| 5% | 0.907 | 0.942 |
| 10% | 0.925 | 0.951 |
| 20% | 0.937 | 0.956 |

Active Learning with 5% of the labels scores higher than Supervised Learning with 20%.

## Files

- `fake_news_thesis_final.ipynb`: complete code with all outputs
- `results/`: result tables (CSV)
- `figures/`: figures

## How to run

Open the notebook in Google Colab and choose *Runtime > Run all* (about 90 minutes). The datasets are downloaded automatically and are not stored in this repository.

Package versions used: Python 3.13, scikit-learn 1.6.1, NumPy 2.4.6, SciPy 1.16.3, pandas 2.2.3.

## Datasets

- WELFake (Verma et al., 2021): https://zenodo.org/records/4561253
- COVID-19 Fake News Dataset (Patwa et al., 2021): https://github.com/diptamath/covid_fake_news
- ReCOVery (Zhou et al., 2020): https://github.com/apurvamulay/ReCOVery
