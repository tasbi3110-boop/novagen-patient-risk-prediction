# novagen-patient-risk-prediction
A machine learning classification project comparing multiple models for patient risk prediction.


## Project Overview

This project was developed as a supervised machine learning classification assignment for NovaGen Research Labs.

The objective is to predict a binary patient risk outcome using available patient-related features. The target variable is `Target`, which contains two classes: `0` and `1`.

The project compares multiple machine learning algorithms and evaluates their performance, with particular attention to **Recall**, because identifying positive cases is an important objective in this problem.

## Objectives

- Understand and prepare the dataset for machine learning.
- Split the data into training and testing sets.
- Apply feature scaling where required.
- Train and evaluate multiple classification models.
- Compare model performance using Accuracy and Recall.
- Identify the best-performing model based on the evaluation results.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn

## Machine Learning Models

The following models were implemented:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Random Forest Classifier
4. Gradient Boosting Classifier
5. Soft Voting Classifier

## Project Workflow

1. Import the required Python libraries.
2. Load the dataset.
3. Separate the independent features (`X`) and target variable (`y`).
4. Split the dataset into training and testing sets using an 80:20 ratio.
5. Apply StandardScaler to the features for models that require scaling.
6. Train the classification models.
7. Generate predictions on the test dataset.
8. Evaluate and compare model performance.
9. Select the model with the highest Recall score.

## Model Performance

The following results were obtained during evaluation:

| Model | Accuracy | Recall |
|---|---:|---:|
| Logistic Regression | 81.41% | 82.83% |
| KNN | 88.32% | 88.35% |
| Random Forest | **93.77%** | **95.88%** |
| Gradient Boosting | 93.04% | 94.98% |
| Soft Voting Classifier | 91.62% | 93.07% |

## Best Performing Model

Based on the evaluation results, **Random Forest Classifier** achieved the highest performance among the tested models.

- Accuracy: 93.77%
- Recall: 95.88%

Recall was given particular attention because it measures how many actual positive cases the model correctly identifies.

## Key Learnings

Through this project, I practiced:

- Understanding supervised machine learning classification.
- Separating features and target variables.
- Training and testing machine learning models.
- Understanding feature scaling and why it matters.
- Working with Logistic Regression, KNN, Random Forest, and Gradient Boosting.
- Comparing classification models using evaluation metrics.
- Understanding why Recall can be important in risk-prediction problems.


## Important Note

This is an educational machine learning project. Its results are based on the available dataset and test split. They do not establish clinical validity or suitability for real-world medical decision-making.

## Author

**Tasbi Kaspiya Osrow**

Aspiring Machine Learning Engineer

GitHub: https://github.com/tasbi3110-boop
