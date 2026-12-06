[iris_classification_readme.md](https://github.com/user-attachments/files/35929819/iris_classification_readme.md)
# Multi-Class Benchmark Classification Pipeline (Iris Dataset)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)

An end-to-end supervised machine learning classification pipeline built with **Scikit-Learn** on the classic **Iris dataset**. This project demonstrates leak-free preprocessing with `Pipeline` and `StandardScaler`, model benchmarking across **Logistic Regression** and **Decision Tree** classifiers, and visual evaluation using confusion matrix heatmaps and 2D decision boundaries.

---

## Project Overview

The goal of this project is to classify iris flowers into three species (`setosa`, `versicolor`, `virginica`) based on four morphological features:
- `sepal_length` (cm)
- `sepal_width` (cm)
- `petal_length` (cm)
- `petal_width` (cm)

**Dataset Source:** [Seaborn Iris Dataset (CSV)](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv)

---

## Methodology

1. **Exploratory Data Analysis (EDA):** Inspected class balance and feature separability using Seaborn pairplots (`sns.pairplot`).
2. **Train/Test Splitting:** Applied a stratified **80/20** split (`random_state=42`) to preserve class proportions across training and test sets.
3. **Feature Scaling & Pipelines:** Wrapped `StandardScaler()` and each classifier inside a Scikit-Learn `Pipeline` so scaling parameters are fit strictly on the training set, preventing data leakage.
4. **Model Training & Benchmarking:** Trained and compared:
   - `LogisticRegression`
   - `DecisionTreeClassifier`
5. **Evaluation & Visualization:** Evaluated both models using Accuracy, Macro Precision, Macro Recall, Macro F1-Score, confusion matrix heatmaps, and 2D decision boundary plots (`petal_length` vs. `petal_width`).

---

## Benchmark Results

*(Update the values below with the exact scores from your notebook output if you modified any hyperparameters.)*

| Model | Accuracy | Precision (Macro) | Recall (Macro) | F1-Score (Macro) |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** | 93.33% | 0.9333 | 0.9333 | 0.9333 |
| **Decision Tree** | 93.33% | 0.9333 | 0.9333 | 0.9333 |

---

## Visualizations

The notebook generates the following diagnostic plots:
- **Seaborn Pairplot:** Visualizes pairwise feature relationships and class clusters.
- **Confusion Matrix Heatmaps:** Side-by-side error breakdown for Logistic Regression and Decision Tree predictions.
- **2D Decision Boundaries:** Compares linear decision boundaries (Logistic Regression) against axis-aligned splits (Decision Tree) on petal dimensions.

> **Tip:** If you export your plots to an `images/` folder, uncomment the lines below to display them directly on GitHub:
> ```markdown
> ![Confusion Matrix](images/Confusion_Matrix.png)
> ![Decision Boundary](images/decision_boundary.png)
> ```

---

## Repository Structure

```text
├── Multi-Class-Benhmark-Classification-Pipeline-Iris-Wine-.ipynb   # Main Jupyter Notebook with full pipeline & plots
├── requirements.txt                                                # Python dependencies
├── .gitignore                                                      # Ignored temporary and environment files
└── README.md                                                       # Project documentation
```

---

## Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/<Kanishk00creator>/<Multi-Class-Benchmark-Classification-Pipeline-Iris-Wine-.ipynb>.git
cd <Multi-Class-Benchmark-Classification-Pipeline-Iris-Wine-.ipynb>
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Notebook
```bash
jupyter notebook iris_classification.ipynb
```

---

## Tech Stack
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning:** Scikit-Learn
- **Visualization:** Matplotlib, Seaborn
