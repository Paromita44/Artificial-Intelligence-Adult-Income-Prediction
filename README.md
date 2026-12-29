# Adult Income Prediction

A machine learning project that predicts whether a person earns more than $50K a year from census data. It compares **logistic regression**, a **decision tree** and a **neural network**.

## Results

Measured on 14,653 test records (30% of the data):

| Model | Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|---|
| Logistic Regression | **0.851** | **0.735** | 0.593 | **0.656** | **0.904** |
| Neural Network | 0.830 | 0.652 | 0.616 | 0.634 | 0.877 |
| Decision Tree | 0.816 | 0.614 | **0.622** | 0.618 | 0.750 |

Precision, recall and F1 are for the ">50K" class. Always answering "<=50K" would give 0.761 accuracy.

- **Logistic regression did best overall**, even though it is the simplest model.
- All three models miss about 4 in 10 high earners, because that class is much smaller.

![Confusion matrices](figures/confusion_matrices.png)

![ROC curves](figures/roc_curves.png)

## Dataset

The [Adult dataset](https://archive.ics.uci.edu/dataset/2/adult) from the UCI Machine Learning Repository, based on the 1994 US census. A copy is in `data/adult_income.csv`.

- 48,842 records with 14 features, such as age, education, occupation and hours worked per week
- 37,155 people earn $50K or less and 11,687 earn more

![Income by education level](figures/income_by_education.png)

## Method

1. Explore the data with summary statistics and charts
2. Fill missing values with the most common value
3. Convert categories to numbers with one-hot encoding
4. Split into 70% training and 30% test data, keeping class proportions
5. Scale the numerical features using training data only
6. Train the three models and compare them on the test data

## Repository

```
data/adult_income.csv                      Dataset
notebooks/adult_income_prediction.ipynb    Full analysis with results
figures/                                   Charts used in this README
requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook adult_income_prediction.ipynb
```

It runs on a normal laptop in about a minute.

## Limitations

- The data is from 1994, so the patterns may not hold today.
- It includes sex and race, so a model can repeat unfair patterns. It should not be used for real decisions about people.
- The models use mostly default settings, without tuning.

## Team

Group project for CSE422 (Artificial Intelligence) at BRAC University:

- [Paromita Paul Katha](https://github.com/Paromita44)
- Teammate er full name

## Dataset citation

Becker, B. and Kohavi, R. (1996). Adult. UCI Machine Learning Repository. [https://doi.org/10.24432/C5XW20](https://doi.org/10.24432/C5XW20)
