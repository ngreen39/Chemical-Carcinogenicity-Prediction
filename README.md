# Chemical Carcinogenicity Prediction

A machine learning benchmark comparing supervised classification models to determine which algorithm most accurately predicts known or suspected carcinogenic chemicals using experimental outcomes from the Carcinogenic Potency Database (CPDB).

---

## Project Purpose & Research Question

> **Research Question:** How accurately can supervised machine learning algorithms classify individual animal bioassay records as carcinogenic or non-carcinogenic based on experimental exposure parameters (maximum dose, number of dose groups, exposure duration, experiment duration, route, species, strain, sex) and the target tissue examined, using the author's reported carcinogenic opinions from the CPDB as target variables?

### Key Sub-Questions
- Which model achieves the highest ROC-AUC, accuracy, and recall on records from unseen chemicals?
- Does model complexity pay off, or do linear and distance-based models keep up?
- What tradeoff does each model make between catching carcinogenic records and avoiding false alarms?
- Which exposure parameters most influence the predictions?
---

## Dataset & Pipeline
- **Data:** [Carcinogenic Potency Database (CPDB) Archived Literature Data](https://datadiscovery.nlm.nih.gov/Literature/Carcinogenic-Potency-Database-CPDB-Archived-Data/s5hf-hv94/about_data) (`cpdb.lit.xls`, `cpdb.chemname.xls`, `cpdb.litdose.xls`)
- **Unit of Analysis:** One row per experiment × target tissue, not one row per chemical. A compound tested in several species, strains or organs contributes several rows. 7,245 such records survive cleaning, split 5,892 train / 1,353 test.
- **Target Variable (`y`):** Binary classification derived from CPDB author opinions at the experiment level (`1` = carcinogenic if any tissue row has a `+` opinion; `0` = non-carcinogenic if only `-` opinions). The 3,379 experiments whose opinions were all `0` (equivocal) are **excluded** and saved separately in `data/training/experiments_zero_only.csv`, so the models never see the genuinely ambiguous cases.
- **Input Features (`X`):** 364 columns, all drawn from the experiment record:
  - *Numeric:* log maximum dose, number of dose groups, number of doses, dosing duration (`xpotime`), experiment duration (`xprtime`).
  - *One-hot encoded:* species (5), sex (2), route (8), strain (209), and target tissue (135).
- **Train/Test Split:** Grouped by chemical ID so no chemical appears in both training and test sets, ensuring models are evaluated on genuinely unseen compounds.

---

## Models Evaluated
All models are trained and tested on the exact same chemical-grouped split (`X_train`, `X_test`, `y_train`, `y_test`) and compared using **ROC-AUC** (target ≥ 0.80), **Recall**, **Precision**, and **Accuracy**:

| Model | Purpose |
| :--- | :--- |
| **Majority-class baseline** | Benchmark floor — always predicts the most common class, so its accuracy is just the class balance and its ROC-AUC is 0.50 by definition |
| **Logistic Regression** | Linear baseline for binary classification |
| **K-Nearest Neighbors (KNN)** | Distance-based classification across chemical and dose features |
| **Gaussian Naive Bayes** | Probabilistic model assuming conditionally independent features |
| **Decision Tree** | Interpretable rule-based model to inspect feature splits |
| **Random Forest** | Ensemble tree model compared directly against the single Decision Tree |

---

## Results

All six models on the same held-out test set (1,353 records from 225 chemicals never seen in training; 896 chemicals in training, zero overlap), sorted by ROC-AUC:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Random Forest** | 0.841 | 0.880 | 0.735 | 0.801 | **0.937** |
| Decision Tree (tuned) | 0.811 | 0.784 | **0.779** | 0.782 | 0.907 |
| Logistic Regression | 0.813 | 0.836 | 0.709 | 0.767 | 0.905 |
| KNN (k=21) | 0.789 | 0.836 | 0.641 | 0.726 | 0.896 |
| Gaussian Naive Bayes | 0.673 | 0.892 | 0.281 | 0.427 | 0.833 |
| Majority-class baseline | 0.565 | 0.000 | 0.000 | 0.000 | 0.500 |

All five models clear the 0.80 ROC-AUC target and beat the 0.565 majority-class accuracy.

### ROC Curves
![ROC curves for all models](results/comparison_roc_curves.png)

### Metrics by Model
![Accuracy, precision, recall, F1 and ROC-AUC for each model](results/comparison_metrics_bars.png)

### Confusion Matrices
![Test-set confusion matrices for all six models](results/comparison_confusion_matrices.png)

### Random Forest Feature Importance
![Top Random Forest feature importances](results/comparison_feature_importance.png)

### Answers to the Research Questions

**Main question: how accurately can the models classify bioassay records?** Accurately. The best model (Random Forest) reaches 0.937 ROC-AUC and 84.1% accuracy on chemicals it never saw in training, compared with 56.5% for always guessing "non-carcinogenic."

**1. Which model performs best?** Random Forest has the highest ROC-AUC (0.937), accuracy (0.841) and F1 (0.801). The tuned Decision Tree has the highest recall (0.779).

**2. Does model complexity pay off?** Only a little. Plain Logistic Regression (0.905) is within 0.002 ROC-AUC of the tuned Decision Tree (0.907) and 0.032 behind Random Forest. KNN is close behind at 0.896.

**3. What tradeoff does each model make?** Random Forest is the most balanced: it raises the fewest false alarms of the strong models (59) but misses 156 carcinogenic records. The Decision Tree misses the fewest (130) at the cost of more false alarms (126). Naive Bayes is the most cautious: it has the highest precision (0.892) but misses 423 of 588 carcinogenic records (recall 0.281), so it is a poor screening tool.

**4. Which parameters matter most?** In Random Forest, the top features are exposure duration (`xpotime`, 0.136), log maximum dose (0.115), experiment duration (`xprtime`, 0.096), the "all tumor-bearing animals" tissue (0.086) and oral route (0.067). Dose and time matter more than species, strain or sex. These are impurity importances, so they show what the model relies on, not what causes cancer.

`notebooks/ModelComparison.ipynb` refits all five models in one place using each author's published settings and produces `results/model_comparison.csv` plus the comparison figures. It does not retune anything and does not modify the individual model notebooks.

---