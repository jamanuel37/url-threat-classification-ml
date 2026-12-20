# Detecting Cyber-Attacks through URL Analysis

A machine-learning project that classifies URLs as **benign, defacement, malware, or phishing** using features engineered from the URL string. Built by Joel Amanuel as a university project (2024).

## Overview

Malicious URLs are a common entry point for cyber-attacks. This project tests whether simple, interpretable URL features (length, character counts, digits, letters, shortening services, IP addresses, and hostname consistency) are enough to separate four URL types, and compares two classifiers on the task.

## Dataset

- `malicious_phish.csv`, a labeled URL dataset from Kaggle (651,191 rows; columns `url` and `type`).
- The dataset is **not included** in this repository. Download it from Kaggle and place it in the project folder before running the notebook.
- Class counts: benign 428,103; defacement 96,457; phishing 94,111; malware 32,520.

## Method

1. **Feature engineering:** URL length, counts of 12 special characters, digits, letters, URL-shortening-service match, IP-address match, and an "abnormal URL" flag (whether the hostname appears in the URL).
2. **Feature ranking:** mutual information, computed on a 60% training split. The top 10 features are `abnormal_url`, `.`, `=`, `letters`, `url_length`, `digits`, `?`, `has_ip_address`, `-`, and `%`.
3. **Models:** XGBoost and Random Forest, trained on an 80/20 split (`random_state=42`).

## Results

Evaluated on the 20% held-out test set (130,239 URLs). Precision, recall, and F1 are weighted averages across the four classes. ROC-AUC is one-vs-rest.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| XGBoost | 0.8975 | 0.8913 | 0.8975 | 0.8911 | 0.9711 |
| Random Forest | 0.9189 | 0.9156 | 0.9189 | 0.9163 | 0.9759 |

Random Forest per-class F1: benign 0.95, defacement 0.94, malware 0.93, phishing 0.72. Phishing is the hardest class to detect.

## Notes on evaluation

- The course paper describes this as a binary task (benign vs. not benign). The code in this repository classifies all four types, and the results above are for the four-class model.
- The mutual-information ranking used a separate 60/40 split, so the test set was not used for feature selection.

## Known limitations

- `StandardScaler` is fitted on the full dataset before the train/test split. This leaks a small amount of test-set information into the scaling. It has little effect on tree-based models, but it should be moved inside the split in a future version.
- No hyperparameter tuning was done; the models use scikit-learn and XGBoost defaults.
- Features come from the URL string only. The project does not fetch page content or use DNS, WHOIS, or certificate data.

## Requirements

Python 3.11 with:

```
pip install pandas numpy scikit-learn xgboost seaborn matplotlib tld url_parser chardet tldextract
```

## Running

Open `url_classifier.ipynb` in Jupyter and run the cells in order, with `malicious_phish.csv` in the same folder.

## Author

Joel Amanuel, University of Mary Washington, Bachelor of Science in Computer Science (2026).
