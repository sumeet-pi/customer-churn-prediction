# Customer Churn Prediction

Churn prediction on the IBM Telco dataset (7,032 customers). This beginner-
friendly notebook compares Logistic Regression and Random Forest using
leakage-free scikit-learn pipelines. Logistic Regression was selected (recall
0.80, ROC-AUC 0.835). It includes EDA, evaluation, feature importance, and a
saved model for reuse, using Python, pandas, and scikit-learn.

## Project structure

```text
customer-churn-prediction/
├── data/
│   └── telco_churn.csv
├── notebooks/
│   └── Customer_Churn_Prediction.ipynb
├── models/
│   └── churn_model.pkl
├── README.md
├── requirements.txt
└── .gitignore
```

The CSV is the original dataset and is never edited by the notebook. Running all
notebook cells creates or replaces `models/churn_model.pkl`.

## Open and run in VS Code

1. Install Python and the **Python** and **Jupyter** extensions in Visual Studio
   Code.
2. Open this project folder in VS Code.
3. Open a terminal in the project folder and create a virtual environment:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

4. Open `notebooks/Customer_Churn_Prediction.ipynb`.
5. Select the `.venv` Python environment as the notebook kernel when prompted.
6. Choose **Run All**. Cells run from top to bottom, display the analysis and
   model results, save the fitted model, and make a sample prediction.

If prompted to select an interpreter, choose the Python interpreter inside
`.venv`. The notebook locates the dataset when started from either the project
folder or the `notebooks` folder.

You can also execute every cell from an activated environment in the project
terminal:

```powershell
jupyter nbconvert --to notebook --execute notebooks/Customer_Churn_Prediction.ipynb --inplace --ExecutePreprocessor.timeout=300
```

## Notebook sections

The notebook follows the requested 12-section workflow:

1. Project introduction
2. Import libraries
3. Load dataset
4. Data cleaning
5. Exploratory data analysis
6. Feature preparation
7. Model training
8. Model evaluation
9. Random Forest feature importance
10. Save model
11. Test customer prediction
12. Final conclusion

The original CSV is cleaned in memory: blank or invalid `TotalCharges` values
become missing, exact duplicate rows and incomplete records are removed, the
target is encoded as 0/1, and `customerID` is excluded. The stratified 80/20
split uses random state 42. Imputation, scaling, and one-hot encoding are fitted
inside each model pipeline using training data only.

Logistic Regression and Random Forest are compared using accuracy, precision,
recall, F1-score, ROC-AUC, confusion matrices, and ROC curves. The final model
is selected by F1-score, balancing churn precision and recall. Its saved
scikit-learn pipeline contains both the fitted preprocessing and classifier, so
new records receive the same transformations as the training data.

## Latest notebook results

Results from executing the simplified notebook on the supplied 7,043-row
dataset (7,032 rows remain after cleaning):

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.726 | 0.490 | 0.797 | 0.607 | 0.835 |
| Random Forest | 0.760 | 0.541 | 0.647 | 0.590 | 0.815 |

Logistic Regression was selected by F1-score. The model performance and sample
prediction are also shown in the notebook's saved cell outputs.

The selected model's test-set confusion matrix, with rows as actual classes
(`Stayed`, `Left`) and columns as predictions, is `[[723, 310], [76, 298]]`.

## Historical results from the previous project

These are retained as a reference to the earlier, more complex workflow; they
are not results from additional models in the new notebook:

| Previous model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.726 | 0.490 | 0.797 | 0.607 | 0.835 |
| Random Forest | 0.758 | 0.538 | 0.636 | 0.583 | 0.814 |
| Tuned Random Forest | 0.738 | 0.505 | 0.797 | 0.618 | 0.835 |

The previous tuned Random Forest used hyperparameter tuning. It is documented
for historical comparison only; the simplified notebook trains only the two
requested baseline models and does not tune them.

## Model interpretation

The notebook displays the top 10 encoded feature importances from the Random
Forest. Importance indicates how useful a feature was for that fitted model's
tree splits; it does not prove that the feature causes churn or explain an
individual customer's decision. The final model may be Logistic Regression
even though the requested global importance chart describes Random Forest.

The prediction example is a modifiable held-out customer record. Its Low,
Medium, or High risk label uses illustrative probability cutoffs of 30% and
70%; the predicted class uses a 50% cutoff. These thresholds should be validated
against business costs before being used operationally.

## Limitations and future improvements

- Public historical data may not represent a company's current customers.
- A random holdout split does not establish performance on future time periods.
- Risk cutoffs are illustrative and are not calibrated business decisions.
- Predictions and feature importance describe statistical patterns, not causes
  or guaranteed customer behaviour.
- Future work could validate on a later time period, check probability
  calibration, and choose outreach thresholds using retention costs.
