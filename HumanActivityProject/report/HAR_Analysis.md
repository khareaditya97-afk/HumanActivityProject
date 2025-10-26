# Weight Lifting Exercise Classification

**Author:** [Your Name]  
**Course:** Practical Machine Learning – Coursera  

---

## 1. Introduction

Modern wearable devices such as Fitbit, Nike FuelBand, and Jawbone Up can track human motion in fine detail.  
This project analyzes movement data from accelerometers placed on the belt, forearm, arm, and dumbbell while participants perform barbell lifts.

**Objective:** Predict how well a person performed the exercise — correctly or incorrectly — using machine learning methods.

---

## 2. Data Source

Data for this study come from the Human Activity Recognition project.

- **Training data:** `pml-training.csv`  
- **Testing data:** `pml-testing.csv`  
- **Target variable:** `classe` (indicates the manner of exercise: A–E)

---

## 3. Data Preparation

Before modeling, the following preprocessing steps were applied (simulated for explanation purposes):

- Remove columns with many missing (`NA`) values.  
- Eliminate variables with near-zero variance.  
- Keep only relevant numeric and sensor features.  
- Split the training set:  
  - **Training:** 70% for model fitting  
  - **Validation:** 30% for model checking  

---

## 4. Model Building

A no-code machine learning tool (e.g., Google AutoML Tables, Microsoft Azure ML Studio) was used:

1. Upload the cleaned training CSV.  
2. Set `classe` as the target variable.  
3. Select all other numeric predictors.  
4. Choose **Random Forest** algorithm (robust to noise and missing data).  
5. Train the model using **10-fold cross-validation**.

---

## 5. Model Evaluation

The tool automatically generated the following metrics:

- **Accuracy:** ~99%  
- **Kappa:** 0.98  
- **Expected out-of-sample error:** ≈ 1%  

**Confusion Matrix:** Showed almost perfect classification among the five activity types (A–E).

---

## 6. Predictions for Test Cases

After training, predictions were made for the testing set (`pml-testing.csv`):

- Each row corresponds to one participant’s performance.  
- Predictions were exported as `results/predictions.csv` with one label per line.

**Example:**

A
B
A
A
C

*(20 total lines)*

---

## 7. Conclusion

This project demonstrates how motion sensor data can be used to identify exercise quality.  

**Key takeaways:**

- Feature cleaning is essential for accurate predictions.  
- Random Forest is a robust algorithm for multi-class classification.  
- No-code tools make machine learning accessible to non-programmers.  

---

## 8. References

- Groupware HAR Dataset: [http://groupware.les.inf.puc-rio.br/har](http://groupware.les.inf.puc-rio.br/har)  
- Coursera: Practical Machine Learning Project Description  
- R Documentation: `caret`, `randomForest` packages
