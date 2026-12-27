# Heart disease: practice with classification models

Two notebooks that train simple models to predict heart disease from 13 health measurements.

> **For learning only.** Do not use this to judge anyone's health.

| Notebook | Data | Result on patients kept aside |
|---|---|---|
| [Statlog study](UCI%20Statlog%20Case%20Study.ipynb) (start here) | 270 records from the [UCI Statlog heart data](https://archive.ics.uci.edu/dataset/145/statlog+heart) | Random forest ROC AUC 0.90, logistic regression 0.86 |
| [Practice notebook](source-code/heart_disease_prediction.ipynb) | 303 made-up records | See below |

## The practice notebook

The records in `heart_disease.csv` look generated: their values and the share of sick patients do not match the well-known UCI data. Treat the results as practice, not as medical findings.

| Model | Accuracy | Precision | Recall | ROC AUC |
|---|---|---|---|---|
| Always say "disease" | 78.7% | 78.7% | 100% | 0.500 |
| Logistic regression | 83.6% | 86.5% | 93.8% | 0.917 |
| Random forest | 80.3% | 81.0% | 97.9% | 0.877 |
| Support vector machine | 82.0% | 83.6% | 95.8% | 0.921 |

The first row matters. Most records are marked "disease", so always guessing that is right 79% of the time. The test set has only 61 records, so small differences between models mean little.

An earlier version of this page listed higher scores that the notebook did not produce.

## Run it on Linux

```bash
git clone https://github.com/Harish-Mathematican/Health-and-Medicine.git
cd Health-and-Medicine
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

## License

[MIT](LICENSE)
