# CodSoft Data Science Projects

This repository contains three exploratory machine-learning notebooks completed as part of data-science practice/internship work. Each notebook walks through loading a tabular dataset, exploring it with pandas/visualizations, preparing features, training a baseline model, and reviewing its results.

## Projects

| Notebook | Task | Approach currently in the notebook |
| --- | --- | --- |
| `IRIS FLOWER CLASSIFICATION.ipynb` | Classify Iris flower species from sepal and petal measurements | Exploratory plots, label encoding, train/test split, Logistic Regression, K-Nearest Neighbors, and Decision Tree |
| `credit card fraud detection .ipynb` | Classify transactions as legitimate or fraudulent | Class distribution analysis, random undersampling of the majority class, Logistic Regression, and accuracy evaluation |
| `titanic_survival_.ipynb` | Explore passenger survival classification | Missing-value handling, categorical encoding, exploratory plots, and a Logistic Regression workflow |

## Repository contents

The notebooks are included in this repository. The datasets are **not** included, so obtain the relevant data files separately and place them in a local `data/` directory (or update the file paths in the notebooks).

Expected input filenames and columns:

- **Iris:** `IRIS.csv`; the notebook expects `sepal_length`, `sepal_width`, `petal_length`, `petal_width`, and `species`.
- **Credit-card fraud:** `creditcard.csv`; the notebook expects a target column named `Class` (0 = legitimate, 1 = fraud), plus transaction feature columns including `Time` and `Amount`.
- **Titanic:** `tested.csv`; the notebook expects passenger fields including `Survived`, `Pclass`, `Sex`, `Age`, `Fare`, and `Embarked`.

Use datasets only when you have the right to access and use them. Dataset licences and terms are separate from this repository's code licence.

## Run locally

1. Clone the repository and create a Python environment.
2. Install the notebook dependencies:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Put the three CSV files in a local `data/` directory.
4. Open a notebook:

   ```bash
   jupyter notebook
   ```

5. In each notebook, change its `pd.read_csv(...)` call to the path of the corresponding file, for example `data/IRIS.csv`.

The existing notebooks contain machine-specific paths (including a Windows desktop path and a Google Colab path). Updating those paths is required before running them in a different environment.

## Notes on interpreting results

- The Iris notebook contains a saved run reporting 97.78% test accuracy for Logistic Regression and K-Nearest Neighbors. The split is not seeded in the notebook, so this saved score is an example run, not a guaranteed reproducible result.
- The fraud notebook undersamples legitimate transactions to create a balanced working dataset before splitting. This is useful for demonstrating class imbalance techniques, but its test set no longer reflects the naturally rare fraud rate. Accuracy on this balanced sample should not be treated as production performance. For a more realistic evaluation, keep a naturally distributed holdout set and report precision, recall, F1-score, and a confusion matrix.
- The Titanic notebook is an exploratory workflow. Re-run it from top to bottom after configuring the input path, and verify the data source and target-column meaning before interpreting model results.

## Current scope and limitations

These are learning notebooks rather than production-ready prediction systems. They do not currently provide a shared command-line interface, pinned dependency lockfile, automated test suite, or bundled datasets. Results can vary when random sampling is not seeded.

## Licence

See [LICENSE](LICENSE.md) for the repository licence.
