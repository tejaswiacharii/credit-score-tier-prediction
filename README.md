# Credit Score Tier Prediction

A machine learning project that predicts a customer's credit score category using customer and credit-related information. The project compares traditional machine learning classifiers with an Artificial Neural Network (ANN) built using TensorFlow/Keras.

> **Disclaimer:** This is an educational project using a dataset for demonstration. The predicted tiers are based on the thresholds defined in this project and are not official credit-rating categories. Do not use this model to make real lending, credit, or financial decisions.

## Project Objective

The goal is to classify customers into one of three credit tiers:

| Credit score | Project-defined tier |
|---|---|
| Below 580 | Poor |
| 580–669 | Standard |
| 670 and above | Good |

These thresholds are used only for this project.

## Models Used

The notebook trains and evaluates:

1. **Logistic Regression**
2. **Random Forest Classifier**
3. **Artificial Neural Network (ANN)** using TensorFlow/Keras

The ANN training uses a maximum of 200 epochs, a batch size of 32, validation data, and an EarlyStopping callback. With `verbose=2`, Keras displays epoch-level training and validation metrics, including accuracy, loss, validation accuracy, and validation loss.

## Dataset

The notebook expects a CSV file named:

```text
credit_score_prediction.csv
```

Place the CSV file in the same folder as the notebook before running it.

The dataset used in the project contains these original columns:

- `customer_id`
- `age`
- `annual_income`
- `employment_years`
- `credit_utilization`
- `payment_history`
- `num_credit_cards`
- `loan_balance`
- `debt_to_income`
- `credit_inquiries`
- `credit_score`

The notebook creates `credit_tier` from `credit_score`. The `customer_id` and original `credit_score` columns are excluded from the model features. Excluding `credit_score` avoids target leakage because it is used to create the target tier.

**Data privacy:** Only upload the CSV to a public repository if it is synthetic, public, or you have permission to share it. Never publish real or confidential customer financial information.

## Project Workflow

1. Load and inspect the dataset.
2. Check data quality and explore the data with visualizations.
3. Create the project-defined `credit_tier` target.
4. Separate input features and target labels.
5. Split the data into training and test sets.
6. Preprocess numerical and categorical features.
7. Train and evaluate Logistic Regression and Random Forest models.
8. Train and evaluate the ANN using training and validation data.
9. Compare model performance using suitable classification metrics.
10. Predict the credit tier for a new customer using the fitted preprocessing steps and trained model.

## Repository Structure

```text
credit-score-tier-prediction/
├── credit_score_tier_prediction.ipynb
├── credit_score_prediction.csv        # Include only if safe to share
├── README.md
└── requirements.txt
```

## Installation

Use Python 3.10 or 3.11 in a virtual environment for a straightforward TensorFlow setup.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/credit-score-tier-prediction.git
cd credit-score-tier-prediction
```

Replace `YOUR-USERNAME` with your GitHub username.

### 2. Create and activate a virtual environment (recommended)

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `credit_score_tier_prediction.ipynb` and run the cells in order.

## ANN Training

The ANN training cell uses the Keras `fit()` method with validation data and early stopping. The output includes metrics for each epoch, for example:

```text
Epoch 1/200
... - accuracy: ... - loss: ... - val_accuracy: ... - val_loss: ...
```

The actual metrics depend on the dataset, train/validation split, model initialization, and training run. Early stopping may end training before the maximum number of epochs.

## Evaluation

The notebook evaluates models using classification metrics such as:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

Use the results produced by your latest notebook run when reporting model performance. Results can change when the data split, preprocessing, or model configuration changes.

## Saved Models

Depending on which notebook cells you run, the project may save trained model files such as:

- `credit_tier_logistic_pipeline.joblib`
- `credit_tier_ann.keras`

These are generated artifacts and do not need to be committed to GitHub unless you specifically intend to publish the trained models.

## Limitations

- The tier labels are generated from score thresholds chosen for this educational project.
- Model performance reflects only the available dataset and may not generalize to other populations.
- Accuracy alone does not describe all classification errors; review class-level precision, recall, and the confusion matrix.
- This project is not a credit-scoring service and should not be used for real-world financial decisions.
