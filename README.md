# Machine Learning Projects

Classification notebooks built with Python and scikit-learn.

## Notebooks

| Notebook | What it does | Test accuracy |
|---|---|---|
| [KNN_Algorithm](KNN_Algorithm.ipynb) | K-Nearest Neighbors on global health data, comparing K from 1 to 20 | 97.9% (K = 1) |
| [Logistic_Regression](Logistic_Regression.ipynb) | Logistic Regression on the same data | 88.8% |
| [Titanic_Practice](Titanic_Practice.ipynb) | Logistic Regression, Decision Tree and Random Forest on Titanic survival | See notebook |

## Health status task

The target `Health_Status` is 1 when a country's life expectancy is at or above the dataset median. The life expectancy columns are removed from the features to avoid target leakage.

**Limitations:** rows are country-year records split at random, so the same country can appear in both training and test sets. K was also chosen using the test set. Both make the KNN accuracy optimistic.

## How to run

**Google Colab:** open a notebook, click *Open in Colab*, and upload the dataset (`global_health.csv` or `titanic.csv`) to `/content/`. The datasets are not included in this repository.

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook
```

Then change the `/content/...` path in the notebook to where your CSV file is.
