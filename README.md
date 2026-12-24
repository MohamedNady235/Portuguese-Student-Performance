# Portuguese Student Performance Prediction

<p align="center">
  <strong>Machine Learning | Data Mining | Student Performance Classification</strong>
</p>

## 📌 Project Overview

This project applies Data Mining and Machine Learning techniques to predict students' academic performance in the Portuguese language course.

The main objective is to classify students into two categories:

- **Pass:** Final grade (G3) ≥ 10
- **Fail:** Final grade (G3) < 10

The project explores student-related factors, compares multiple classification algorithms, and identifies patterns that may help detect students at academic risk.

## 🎯 Project Objectives

- Analyze and understand student performance data.
- Perform data cleaning and preprocessing.
- Apply feature selection and data transformation.
- Build and compare machine learning classification models.
- Evaluate model performance using appropriate metrics.
- Identify important factors associated with student outcomes.

## 📂 Dataset

The project uses the Portuguese student performance dataset.

The modeling dataset contains:

| Description | Value |
|---|---:|
| Student records | 374 |
| Pass cases | 344 |
| Fail cases | 30 |
| Selected original features | 30 |
| Encoded features | 39 |

**Important:** Previous and final grade columns (G1, G2, G3) are excluded from model inputs to prevent data leakage.

## ⚙️ Project Workflow

1. Data Understanding and Exploration
2. Data Cleaning and Preprocessing
3. Feature Selection
4. Data Transformation and Encoding
5. Train-Test Splitting
6. Machine Learning Modeling
7. Model Evaluation and Comparison
8. Feature Importance Analysis

## 🤖 Machine Learning Algorithms

Five classification approaches were evaluated:

- Dummy Classifier
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)

## 📊 Model Evaluation

The models were compared using 5-Fold Cross-Validation Macro F1-score.

| Model | CV Macro F1 |
|---|---:|
| Logistic Regression | **0.606** |
| Decision Tree | 0.560 |
| KNN | 0.542 |
| Dummy Classifier | 0.479 |
| Random Forest | 0.479 |

These figures come from the evaluation notebook (5-fold stratified cross-validation, shuffled, `random_state=42`). The mining script uses unshuffled folds, so it reports slightly different CV values: Logistic Regression 0.613, Decision Tree 0.525, Random Forest 0.507, KNN 0.502 (see `results.txt` and `model_comparison.csv`). The test-set results are identical in both runs, and the ranking of the best model does not change.

### Best Performing Model: Logistic Regression

Test performance:

| Metric | Score |
|---|---:|
| Accuracy | 84% |
| Macro F1-score | 0.68 |
| ROC-AUC | 0.841 |
| Fail Recall | 83% |
| Fail Precision | 31% |

The model correctly identified 5 out of 6 students who failed in the test set.

## 🔍 Feature Importance

The analysis highlighted several influential predictive features, including:

- Higher Education Aspiration
- Previous Failures
- Alcohol Consumption
- School Type
- Health
- Age
- Absences
- Family and Social Factors

These findings represent statistical associations, not causal relationships.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Git & GitHub

## ⚠️ Limitations

- The dataset is relatively small.
- The target classes are imbalanced.
- Only six failing students were present in the test set.
- Fail predictions include false positives.
- Further validation is needed before any real-world application.

## 🚀 Future Improvements

- Collect additional student records.
- Improve minority-class prediction.
- Perform hyperparameter tuning.
- Apply threshold optimization.
- Evaluate models using repeated stratified cross-validation.
- Investigate fairness and responsible educational applications.

## 🎓 Conclusion

This project demonstrates how Data Mining and Machine Learning can be applied to educational data to identify patterns associated with academic performance.

Logistic Regression achieved the strongest overall results in the reported evaluation and provides a useful starting point for an early-warning support system.

**The model should support human decisions and academic assistance, not replace educators or determine students' futures.**


## 📊 Project Presentation

Explore the complete project presentation:

- [Download PowerPoint Presentation](presentation/Portuguese_Student_Performance_Presentation.pptx)
- [View PDF Presentation](presentation/Portuguese_Student_Performance_Presentation.pdf)

## 📈 Key Results

- Best CV Macro F1: Logistic Regression (0.606 with shuffled folds; 0.613 in the mining script's unshuffled run)
- Best Test ROC-AUC: Logistic Regression (0.841)
- Fail Class Recall: 0.83
- Models Compared: Logistic Regression, Decision Tree, Random Forest, KNN, and Dummy Classifier.

## 🛠️ Technologies

Python | Pandas | NumPy | Scikit-learn | Matplotlib | Jupyter Notebook

## 👨‍💻 Author

Mohamed Nady Mousa

GitHub: [MohamedNady235](https://github.com/MohamedNady235)


---

**Project:** Portuguese Student Performance Prediction  
**Category:** Data Mining & Machine Learning  
**Repository:** MohamedNady235 / Portuguese-Student-Performance
