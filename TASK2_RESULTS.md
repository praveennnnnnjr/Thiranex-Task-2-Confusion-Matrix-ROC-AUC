# Task 2 Results

## Project setup
- Topic source: DigitalSreeni video, *145 - Confusion matrix, ROC and AUC in machine learning*.
- Demonstration dataset: scikit-learn Breast Cancer Wisconsin dataset.
- Dataset size: 569 samples, 30 numeric features.
- Split: 80% training, 20% testing, stratified, random_state=42.
- Classifier: StandardScaler + Logistic Regression.

## Test-set results
| Metric | Score |
|---|---:|
| Accuracy | 0.9825 |
| Precision | 0.9861 |
| Recall | 0.9861 |
| F1-score | 0.9861 |
| ROC AUC | 0.9954 |

## Confusion matrix
Rows are actual classes and columns are predicted classes:
```
[[41,  1],
 [ 1, 71]]
```

## Interpretation
The classifier correctly classified 112 of 114 test samples. There was one false positive and one false negative. The ROC AUC of 0.9954 indicates excellent separation of the two classes on this held-out test split.

## Reproducibility
Run all cells in `notebooks/Task_2_Confusion_Matrix_ROC_AUC.ipynb`. The notebook regenerates the confusion-matrix plot, ROC curve and metrics CSV in `visualizations/`.

**Note:** These are results from this repository's reproducible example, not results copied from the YouTube video.
