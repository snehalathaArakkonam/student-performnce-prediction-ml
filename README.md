# 🎓 Student Performance Prediction — Machine Learning

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

A complete end-to-end machine learning project that analyzes and predicts **student academic performance** based on demographic, behavioral, and educational factors. Multiple classification algorithms are compared to identify the most accurate model, with rich visual outputs including confusion matrices, heatmaps, and feature importance charts.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Technologies Used](#-technologies-used)
- [ML Models & Classifiers](#-ml-models--classifiers)
- [Visualizations](#-visualizations)
- [Results](#-results)
- [Setup & Installation](#-setup--installation)
- [Usage](#-usage)
- [Key Findings](#-key-findings)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔍 Overview

This project addresses the real-world challenge of identifying which factors most significantly affect student grades. By training and evaluating multiple machine learning classifiers on a rich student dataset, the project provides:

- Accurate prediction of student performance levels (Low / Medium / High)
- Comparative analysis of classifier performance (accuracy, precision, recall, F1-score)
- Data-driven insights into behavioral and demographic determinants of academic success
- Clear visual representations of results to support educational decision-making

---

## 📊 Dataset

The dataset contains student records across multiple nationalities and grade levels. Each record includes a mix of **behavioral**, **demographic**, and **engagement** features:

| Feature | Description |
|---|---|
| `gender` | Student's gender |
| `NationalITy` | Student nationality |
| `PlaceofBirth` | Country of birth |
| `StageID` | Educational stage (Primary / Middle / High) |
| `GradeID` | Grade level |
| `SectionID` | Class section |
| `Topic` | Subject/course |
| `Semester` | First or second semester |
| `Relation` | Primary caregiver (Father / Mother) |
| `raisedhands` | Number of times the student raised their hand in class |
| `VisITedResources` | Number of times the student visited course resources |
| `AnnouncementsView` | Number of announcements viewed |
| `Discussion` | Number of discussion group contributions |
| `ParentAnsweringSurvey` | Whether parent answered the survey (Yes/No) |
| `ParentschoolSatisfaction` | Parent satisfaction with the school (Good/Bad) |
| `StudentAbsenceDays` | Absence level (Under-7 / Above-7) |
| `Class` | **Target variable** — Performance level (L / M / H) |

**Source:** [UCI Machine Learning Repository — Student Academic Performance Dataset (xAPI-Edu-Data)](https://archive.ics.uci.edu/ml/datasets/Educational+Process+Mining+%28EPM%29%3A+A+Learning+Analytics+Data+Set)

---

## 📁 Project Structure

```
StudentPerformancePrediction-ML/
│
├── studentperformance.py        # Main script — full ML pipeline
├── xAPI-Edu-Data.csv            # Dataset (CSV)
│
├── outputs/                     # Generated visualizations (auto-created)
│   ├── confusion_matrix_*.png
│   ├── heatmap_correlation.png
│   ├── feature_importance.png
│   ├── class_distribution.png
│   ├── model_comparison.png
│   └── ...
│
└── README.md                    # Project documentation
```

---

## 🛠 Technologies Used

| Library | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, and manipulation |
| `numpy` | Numerical computations |
| `matplotlib` | Plotting and chart generation |
| `seaborn` | Statistical visualizations and heatmaps |
| `scikit-learn` | ML model training, evaluation, and preprocessing |
| `warnings` | Suppress non-critical runtime warnings |

---

## 🤖 ML Models & Classifiers

The following classifiers are trained and evaluated:

| Model | Description |
|---|---|
| **Decision Tree** | Rule-based tree splits on feature thresholds |
| **Random Forest** | Ensemble of decision trees, reduces overfitting |
| **K-Nearest Neighbors (KNN)** | Classifies based on closest training samples |
| **Support Vector Machine (SVM)** | Finds optimal decision boundary in high-dimensional space |
| **Naive Bayes** | Probabilistic classifier using Bayes' theorem |
| **Logistic Regression** | Linear model for multiclass classification |

Each model is evaluated using:
- **Accuracy Score**
- **Precision, Recall, F1-Score** (per class and weighted average)
- **Confusion Matrix**
- **Cross-validation** (k-fold)

---

## 📈 Visualizations

The project generates the following visual outputs:

| Visualization | Description |
|---|---|
| **Correlation Heatmap** | Pearson correlation between all numeric features |
| **Class Distribution Bar Chart** | Count of students in each performance class (L/M/H) |
| **Confusion Matrix** | Per-model prediction accuracy across classes |
| **Model Comparison Bar Chart** | Accuracy comparison across all classifiers |
| **Feature Importance Plot** | Top contributing features (from Random Forest) |
| **Pairplot / Scatter Matrix** | Pairwise relationships between behavioral features |
| **Box Plots** | Distribution of engagement metrics by performance class |

---

## 📋 Results

> Results are generated dynamically on each run based on train/test split.

Sample results (representative):

| Model | Accuracy |
|---|---|
| Random Forest | ~85–88% |
| Decision Tree | ~78–82% |
| SVM | ~80–84% |
| KNN | ~75–80% |
| Logistic Regression | ~78–82% |
| Naive Bayes | ~70–75% |

**Random Forest** consistently achieves the highest accuracy by leveraging an ensemble of decision trees and capturing complex feature interactions.

---

## ⚙️ Setup & Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### 1. Clone the Repository

```bash
git clone https://github.com/snehalathaArakkonam/student-performnce-prediction-ml.git
cd student-performnce-prediction-ml/StudentPerformancePrediction-ML-main
```

### 2. (Optional) Create a Virtual Environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Or if a `requirements.txt` is present:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Run the main script to execute the full pipeline — data loading, preprocessing, model training, evaluation, and visualization:

```bash
python studentperformance.py
```

This will:
1. Load and preprocess the `xAPI-Edu-Data.csv` dataset
2. Encode categorical variables using Label Encoding
3. Split data into training and test sets (80/20)
4. Train all classifiers
5. Print evaluation metrics to the console
6. Generate and display/save all visualizations

---

## 🔑 Key Findings

Based on feature importance and model analysis:

- **`raisedhands`**, **`VisITedResources`**, and **`AnnouncementsView`** are the strongest predictors of academic performance — students who actively engage with course content consistently score higher.
- **`StudentAbsenceDays`** is a significant negative predictor — students absent for more than 7 days are far more likely to fall into the low-performance category.
- **`Discussion`** participation positively correlates with medium-to-high performance.
- **`ParentAnsweringSurvey`** and **`ParentschoolSatisfaction`** show meaningful correlation with student outcomes, indicating parental involvement matters.
- Demographic factors like `NationalITy` and `gender` have relatively lower predictive power compared to behavioral engagement metrics.

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork this repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add: description of your change"`
4. Push to your branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

Please ensure your code follows consistent formatting and includes comments where necessary.

---

## 📄 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT). You are free to use, modify, and distribute this project with attribution.

---

## 👩‍💻 Author

**Snehalatha Arakkonam**
[GitHub Profile](https://github.com/snehalathaArakkonam)

---

> *"Data is the new oil — and in education, it can light the path for every learner."*
