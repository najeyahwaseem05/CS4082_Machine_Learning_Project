# Hospital Readmission Prediction

Predicting which diabetic patients will be readmitted to hospital within 30 days.

![Class distribution](images/class_distribution.png)

## Overview

The project uses 71,515 patient encounters from the Diabetes 130-US Hospitals dataset (1999 to 2008). Only about 9% of patients were readmitted within 30 days, so a model can look accurate while missing nearly all of them. The work covers five phases, from literature review to final evaluation, and handles the imbalance with SMOTE, class weighting and threshold tuning.

## Key results

Six models were compared in Phase 3: Logistic Regression, Decision Tree, Naive Bayes, Random Forest, KNN and XGBoost. XGBoost was then tuned and tested on held-out data in Phase 5:

| Model | Accuracy | Recall | Precision | F1 | AUC-ROC |
|---|---|---|---|---|---|
| **XGBoost, threshold tuned** | 0.77 | **0.36** | 0.16 | **0.22** | **0.63** |
| Adversarial condition model | 0.91 | 0.01 | 0.22 | 0.01 | 0.60 |
| Baseline model | 0.91 | 0.00 | 1.00 | 0.00 | 0.59 |

- The baseline reached 91% accuracy but found only 1 of the 944 readmitted patients. The tuned model found 344.
- Recall and precision are still low, so this is a study of the problem and not a tool for clinical use.

![Phase 5 test results](images/phase5_test_comparison.png)

## Tools used

Python, pandas, scikit-learn, XGBoost, imbalanced-learn (SMOTE), Matplotlib, Seaborn, Jupyter

## What is in the repo

| Folder | Contents |
|---|---|
| `notebooks/` | Phase 2 preprocessing, Phase 3 baselines, Phase 4 improvements, Phase 5 evaluation |
| `data/` | The dataset as a zip file |
| `reports/` | Phase 1 literature review and final presentation |
| `images/` | Charts from the notebooks |

## How to run it

```bash
git clone https://github.com/najeyahwaseem05/CS4082_Machine_Learning_Project.git
cd CS4082_Machine_Learning_Project
pip install -r requirements.txt xgboost imbalanced-learn
jupyter notebook
```

Unzip the dataset in `data/` and run the notebooks in phase order. They were written in Google Colab and read files from Google Drive, so update the file paths first.

## Project website

[View the project website](https://nafeesa-mahek.github.io/MLprojecct--Website--portfolio/), hosted by Nafeesa Mahek.

## Team

Najeyah Waseem, Nafeesa Mahek, Sarah Alsebae and Sara Imran.

## Course and licence

CS4082 Machine Learning, Effat University, Spring 2026. Shared for academic and portfolio use.
