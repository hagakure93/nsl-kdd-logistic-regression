# Network Intrusion Detection

Network intrusion detection (IDS) classifier: it separates normal connections from anomalous ones using logistic regression, built with [scikit-learn](https://scikit-learn.org/stable/api/index.html) on the NSL-KDD dataset.

## Results

The model is trained on 75,583 connections.

| Notebook | Set | Connections | Precision | Recall | F1 |
|---|---|---|---|---|---|
| [intrusion_detection.ipynb](intrusion_detection.ipynb) | Validation | 25,195 | 97.8 % | 96.5 % | 97.2 % |
| [intrusion_detection.ipynb](intrusion_detection.ipynb) | Test | 25,195 | 97.6 % | 96.3 % | 96.9 % |

The metrics use `anomaly` as the positive class, so they measure how well the model detects intrusions:

- **Precision:** of the connections the model flags as anomalous, the percentage that really are. Low precision means many false alarms.
- **Recall:** of the truly anomalous connections, the percentage the model detects. Low recall means attacks slip through.
- **F1:** harmonic mean of precision and recall. It sums up both in a single number.

On the test set, the model detects 11,286 of the 11,723 anomalous connections and misses 437. It also flags 275 of the 13,472 normal connections as anomalous (false alarms). The results are very close to those on the validation set, so the model generalizes well to unseen data.

![Confusion matrix on the test set](images/confusion_matrix_test.png)

## How it works

1. **Data loading.** `KDDTrain+.arff` is read with `liac-arff` and converted into a pandas DataFrame.
2. **Dataset split** into training, validation and test sets (60 / 20 / 20).
3. **Data preparation**, with custom transformers (`DataFramePreparer` and `CustomOneHotEncoder`):
   - numeric attributes: fill missing values with the median and scale with `RobustScaler`
   - categorical attributes (protocol, service, flag...): One-Hot encoding
   - the transformer is fitted on the training set only, to avoid data leakage
4. **Training** of a [`LogisticRegression`](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) model (`solver="newton-cg"`, 1,000 iterations).
5. **Evaluation** with [scikit-learn metrics](https://scikit-learn.org/stable/modules/model_evaluation.html): confusion matrix, precision, recall, F1, and ROC and Precision-Recall curves on the validation set. Finally, precision, recall and F1 are computed on the test set.

## Dataset

The data is not included in the repository because of its size (about 70 MB). It can be downloaded from the Canadian Institute for Cybersecurity (UNB) website: [NSL-KDD](https://iscxdownloads.cs.unb.ca/iscxdownloads/NSL-KDD/#NSL-KDD).

Only `KDDTrain+.arff` is needed. Save it like this:

```
NSL-KDD/
└── KDDTrain+.arff
```

## How to run it

Requires Python 3.

```bash
pip install -r requirements.txt
jupyter notebook
```
