# Breast Cancer Detection

A machine learning project that classifies breast mass nuclei as either Malignant (cancerous) or Benign (non-cancerous). We trained and compared three different classifiers on a real medical dataset to see which one performs best for this binary classification problem.

---

## The problem

Early detection of breast cancer significantly increases the chances of successful treatment. The goal here was to build a model that can analyze cell geometry features from digital mammography data and make an accurate diagnosis — fast and objectively, without human bias.

---

## Dataset

569 samples, 32 features each. The features describe measurements of cell nuclei from breast mass images:

- **Mean features** — average size and shape (radius, area, texture, etc.)
- **Standard error features** — variance of measurements
- **Worst features** — largest values recorded per nucleus

Target variable: `diagnosis` — Malignant (1) or Benign (0)

---

## What we did

1. Dropped the `id` column (no predictive value)
2. Encoded the diagnosis column from M/B to 1/0
3. Explored the data with histograms and boxplots
4. Split into train/test sets
5. Trained three models and compared their accuracy
6. Used GridSearchCV to try to tune Logistic Regression (spoiler: default settings were already better)

---

## Models & Results

| Model | Test Accuracy |
|-------|--------------|
| Logistic Regression (default) | ~95.6% ✅ Best |
| Logistic Regression (GridSearchCV) | ~94.7% |
| KNN | ~94.7% |
| Decision Tree | ~90.1% |

The Logistic Regression model with default settings came out on top. GridSearchCV actually made it slightly worse in this case — the default was already well-fitted for this dataset.

---

## Confusion Matrix highlights (Logistic Regression)

- 72 correctly identified as Benign (True Negatives)
- 40 correctly identified as Malignant (True Positives)
- 0 False Positives — never misclassified a healthy patient as having cancer
- 2 False Negatives — 2 malignant cases missed

---

## Files

```
├── Breat_Cancer_Final_Project.ipynb   # full notebook with all 3 models
├── AI_project_report.pdf              # project report
└── README.md
```

---

## How to run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Breat_Cancer_Final_Project.ipynb
```

---

## Tech

- Python 3, Jupyter Notebook
- pandas, numpy
- matplotlib, seaborn
- scikit-learn (LogisticRegression, KNeighborsClassifier, DecisionTreeClassifier, GridSearchCV)

---

## Team

Caren Moheb, Marvel Fady, Mohamed Tariq, Adham Sameh
