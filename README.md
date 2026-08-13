# Titanic Survival Prediction using XGBoost

## Project Overview

This project predicts whether a passenger survived the Titanic disaster using Machine Learning. An **XGBoost Classifier** is used to build the prediction model.

The project demonstrates the complete machine learning workflow, including data collection, data exploration, preprocessing, model training, evaluation, hyperparameter tuning, and feature importance analysis.

## Dataset

The project uses the **Titanic Dataset** obtained from Kaggle.

* Dataset: Titanic Dataset
* Records: 891
* Target Variable: `Survived`
* Problem Type: Classification
* Dataset Source: Kaggle

The target variable contains:

* `0` – Did not survive
* `1` – Survived

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* KaggleHub
* Jupyter Notebook / Google Colab

## Features

The dataset contains passenger-related information such as:

* Pclass
* Sex
* Age
* SibSp
* Parch
* Fare
* Embarked

Columns such as `PassengerId`, `Name`, `Ticket`, and `Cabin` are removed during preprocessing.

## Data Preprocessing

The following preprocessing steps are performed:

1. Load the Titanic dataset.
2. Check the structure and missing values.
3. Fill missing `Age` values using the mean.
4. Fill missing `Embarked` values using the mode.
5. Encode categorical variables using `LabelEncoder`.
6. Remove unnecessary columns.
7. Separate features (`X`) and target (`y`).
8. Split the dataset into training and testing sets using an 80:20 ratio.

## Machine Learning Model

The project uses **XGBoost Classifier**.

### Main Model Parameters

* `n_estimators = 200`
* `learning_rate = 0.1`
* `max_depth = 5`
* `random_state = 42`

XGBoost is a boosting algorithm that combines multiple decision trees to create a strong predictive model.

## Model Evaluation

The model is evaluated using:

* Accuracy
* F1 Score
* Precision
* Recall
* Classification Report
* Feature Importance

## Results

The main XGBoost model achieved:

| Metric   |  Score |
| -------- | -----: |
| Accuracy | 81.01% |
| F1 Score | 76.71% |

The classification report shows an overall accuracy of approximately 81% on 179 test samples.

## Hyperparameter Tuning

Two additional XGBoost configurations were tested.

### Model 1

* `n_estimators = 100`
* `learning_rate = 0.3`
* `max_depth = 3`
* Accuracy: **81.01%**

### Model 2

* `n_estimators = 300`
* `learning_rate = 0.05`
* `max_depth = 6`
* Accuracy: **81.01%**

Both alternative configurations produced the same test accuracy in the notebook.

## Feature Importance

XGBoost feature importance is calculated using the model's `feature_importances_` attribute and visualized using a bar chart. This helps identify which passenger characteristics contribute most to the prediction.

## Project Structure

```text
Titanic-Survival-Prediction/
│
├── minor5(2).ipynb
├── README.md
└── dataset/
    └── Titanic-Dataset.csv
```

## How to Run

1. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost kagglehub
```

2. Open the Jupyter Notebook:

```text
minor5(2).ipynb
```

3. Run the notebook cells sequentially.

4. The dataset is downloaded using KaggleHub.

5. View the model evaluation results and feature importance graph.

## Conclusion

This project demonstrates how XGBoost can be applied to a real-world classification problem. After preprocessing the Titanic dataset and training the model, the classifier achieved approximately **81% test accuracy**. The project also demonstrates the importance of hyperparameter selection and feature importance analysis in machine learning.

## Author

**Sai Varun**

AIML / Machine Learning Project
