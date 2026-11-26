# RCA-activity-2-AD3228.
# Heart Disease Prediction Using Logistic Regression

## 1. Project Overview

This project uses **Logistic Regression**, a machine learning algorithm, to predict whether a person has heart disease or not based on medical information.

The model analyzes different health-related features such as age, sex, chest pain type, resting blood pressure, cholesterol level, maximum heart rate and other medical measurements.

The project is implemented using Python in a Jupyter Notebook / Google Colab.

## 2. Dataset

- **Dataset Name:** Cleveland Heart Disease Dataset
- **Original Dataset Size:** 303 rows and 14 columns
- **Records After Data Cleaning:** 297
- **Target Column:** `target`
- **Dataset Source:** [StatQuest Cleveland Heart Disease Dataset](https://github.com/StatQuest/logistic_regression_demo)
- **Dataset CSV:** [Download Dataset](https://raw.githubusercontent.com/StatQuest/logistic_regression_demo/master/processed.cleveland.data)

### Target Variable

The original target values are converted into two classes:

- `0` = No Heart Disease
- `1` = Heart Disease

Any original target value greater than 0 is converted to 1.

## 3. Features Used

The model uses the following 13 input features:

| Feature | Description |
|---|---|
| age | Age of the person |
| sex | Sex |
| cp | Chest pain type |
| trestbps | Resting blood pressure |
| chol | Serum cholesterol |
| fbs | Fasting blood sugar |
| restecg | Resting electrocardiographic results |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina |
| oldpeak | ST depression |
| slope | Slope of peak exercise ST segment |
| ca | Number of major vessels |
| thal | Thalassemia-related category |

**Target Variable:** `target`

## 4. Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- IPyWidgets
- Joblib
- Jupyter Notebook
- Google Colab

## 5. Project Workflow

1. Import the required Python libraries.
2. Load the Cleveland Heart Disease dataset.
3. Explore the dataset using head(), tail(), info() and describe().
4. Check missing values and duplicate records.
5. Convert dataset columns into numerical values.
6. Remove duplicate records.
7. Remove rows containing missing values.
8. Convert the target variable into binary classes (0 and 1).
9. Visualize heart disease distribution using a bar chart.
10. Create a scatter plot between age and cholesterol.
11. Separate input features (X) and target variable (y).
12. Identify numerical and categorical features.
13. Handle numerical missing values using median imputation.
14. Apply StandardScaler to numerical features.
15. Handle categorical values using most frequent imputation.
16. Apply OneHotEncoder to categorical features.
17. Split the dataset into training and testing sets using an 80:20 ratio.
18. Train the Logistic Regression model.
19. Evaluate the model using accuracy, precision, recall and F1-score.
20. Create input fields using IPyWidgets.
21. Save the trained model using Joblib.

## 6. Model Evaluation Results

The Logistic Regression model achieved the following results on the test dataset:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 82% |
| Precision | 87% |
| Recall | 71% |
| F1-Score | 78% |

### Confusion Matrix

| Actual / Predicted | No Disease (0) | Heart Disease (1) |
|---|---:|---:|
| No Disease (0) | 29 | 3 |
| Heart Disease (1) | 8 | 20 |

### Result Explanation

The model achieved 82% accuracy, which means it correctly classified approximately 82% of the test records.

The precision score of 87% indicates good performance when predicting the positive class. The recall score of 71% shows that the model identified 71% of the actual positive cases.

**Note:** ROC-AUC is not calculated in the current notebook. The Logistic Regression model uses its default probability threshold of 0.5.

## 7. Important Model Decision

One important decision was converting the original target variable into two classes instead of keeping multiple target values.

Values greater than 0 were converted into 1 (Heart Disease), while 0 remained 0 (No Heart Disease). This made the problem suitable for binary classification using Logistic Regression.

I also used StandardScaler for numerical features and OneHotEncoder for categorical features to prepare the data before training.

For a health-related screening task, false negatives are especially important because they represent people with heart disease who are predicted as having no disease. Therefore, recall should be considered carefully when selecting a decision threshold.

## 8. How to Run the Project

### Option 1: Google Colab

1. Open Google Colab.
2. Upload `Logistics(Project).ipynb`.
3. Run all notebook cells from top to bottom.
4. The dataset is loaded directly from its GitHub source.
5. Review the model evaluation results.
6. Run the IPyWidgets cells to display the input interface.

### Option 2: Local Jupyter Notebook

Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn ipywidgets joblib notebook
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Logistics(Project).ipynb` and execute all cells.

## 9. Repository Structure

```text
heart-disease-prediction/
│
├── Logistics(Project).ipynb
├── README.md
└── heart_disease_model.pkl
```

The trained model is saved using Joblib when the final notebook cell is executed.

## 10. Important Notes

- The model is trained using Logistic Regression.
- The dataset is cleaned by removing missing-value rows and duplicates.
- ROC-AUC is not calculated in the current notebook.
- The default classification probability threshold is 0.5.
- The notebook creates IPyWidgets input fields, but a prediction-button callback is not implemented in the uploaded code.
- This project is for educational purposes only and must not be used as a medical diagnosis tool.

## 11. Conclusion

This project demonstrates how Logistic Regression can be used to perform binary classification for heart disease prediction.

It includes data preprocessing, missing-value handling, feature encoding, feature scaling, model training, evaluation and model saving.

The project helps understand the practical application of machine learning classification techniques using a real-world medical dataset.
