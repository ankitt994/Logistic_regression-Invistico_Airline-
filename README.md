# Airline Customer Satisfaction Prediction — Logistic Regression

A beginner machine learning project using **binary logistic regression** to examine whether passengers' ratings of in-flight entertainment are associated with overall airline customer satisfaction.

## Project Overview

The airline wants to understand whether a better in-flight entertainment experience is associated with higher customer satisfaction. This project builds a simple classification model using the **Invistico Airline** dataset.

The target is whether a passenger was satisfied. The model uses only one predictor: **Inflight entertainment**.

> **Important:** This is a learning exercise with a single independent variable. The results show an association in this dataset; they do not establish that improving entertainment alone will cause satisfaction to increase.

## Dataset

- **Dataset:** Invistico Airline
- **Original observations:** 129,880
- **Columns:** 22
- **Target variable:** `satisfaction`
- **Predictor:** `Inflight entertainment`
- **Missing values:** 393 in `Arrival Delay in Minutes`

The 393 rows containing missing values were removed, leaving **129,487 observations** for modelling. The target was encoded numerically, with satisfied customers represented as 1 and dissatisfied customers as 0.

The CSV file is included in this repository: [Invistico_Airline.csv](./Invistico_Airline.csv).

## Tools and Libraries

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook

## Workflow

1. **Load the data** — import the airline dataset into a Pandas DataFrame.
2. **Explore the data** — inspect sample records, data types, target counts and missing values.
3. **Clean and prepare** — remove rows with missing values, convert the predictor to a numeric type and encode the target.
4. **Select features** — use `Inflight entertainment` as the sole independent variable and `satisfaction` as the target.
5. **Split the data** — create a 70% training set and a 30% test set using `random_state=42`.
6. **Train the model** — fit Scikit-learn's `LogisticRegression`.
7. **Evaluate** — generate predictions and assess performance using classification metrics and a confusion matrix.

## Model

The model estimates the probability of customer satisfaction from the in-flight entertainment rating.

The fitted model parameters were:

| Parameter | Estimate |
|---|---:|
| Coefficient | 0.9975 |
| Intercept | -3.1936 |

The positive coefficient indicates that higher in-flight entertainment ratings are associated with higher predicted odds of satisfaction in this fitted model.

## Model Performance

Evaluation on the held-out test set:

| Metric | Score |
|---|---:|
| Accuracy | 80.15% |
| Precision | 81.61% |
| Recall | 82.15% |
| F1-score | 81.88% |

These results indicate that the single-feature model provides a useful baseline on the test split. Accuracy is higher than the overall satisfied-customer proportion in the original dataset (54.7%); however, accuracy alone is not sufficient to assess a classifier, which is why precision, recall, F1-score and the confusion matrix are also considered.

## Key Findings

- Higher in-flight entertainment ratings are associated with a higher likelihood of customer satisfaction in this dataset.
- The model achieved approximately **80.2% test accuracy** using just one predictor.
- The confusion matrix helps distinguish correct predictions from false positives and false negatives.
- The model is a baseline, not a complete explanation of passenger satisfaction.

## Limitations and Next Steps

- The model uses only one feature. Other factors such as seat comfort, online boarding, service quality, travel type and delays may also be relevant.
- The notebook uses a regular random train/test split rather than a stratified split.
- The model's performance should be compared with a majority-class baseline and with models using multiple relevant features.
- Further work could include feature selection, cross-validation, threshold analysis, and checking precision/recall trade-offs.
- Missing-value handling should be revisited if additional variables are included in a future model.

## Repository Files

- `Logistic_regression(Invistico_Airline).html` — exported, readable version of the Jupyter Notebook.
- `Invistico_Airline.csv` — dataset used in the analysis.

## Conclusion

This project demonstrates an end-to-end introductory binary classification workflow: data exploration, missing-value handling, target encoding, train/test splitting, logistic regression, prediction and evaluation.

The results suggest that in-flight entertainment ratings contain useful information about customer satisfaction. A stronger follow-up model should include additional passenger experience variables before making broader recommendations to the airline.
