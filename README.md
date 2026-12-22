# Hyperparameter Optimization and AI Model Accuracy

Study of how model hyperparameters affect binary classification performance on the [Kaggle Spaceship Titanic competition](https://www.kaggle.com/competitions/spaceship-titanic/overview).

Developed for COMP-4730 (Advanced AI Concepts I), Project 2, University of Windsor, Fall 2023.

- [Project report](4730%20Final%20Report.pdf)

## Overview

The task is to predict whether passengers were transported to another dimension using the competition's tabular passenger data. The project compares decision trees, random forests, logistic regression and neural networks, including baseline and hyperparameter-tuned configurations.

The notebooks use grid search, Bayesian optimization with Keras Tuner and exploratory automated model comparison with PyCaret. They produce model evaluation outputs, search results and formatted Kaggle submissions.

## Methodology

1. Clean and encode the original training and test data, including missing values and categorical features.
2. Train baseline classifiers.
3. Search hyperparameters using validation or cross-validation as implemented in each notebook.
4. Compare configurations and produce predictions for the Kaggle competition.

Data preparation maps booleans to -1 for missing, 0 for false and 1 for true. It encodes HomePlanet and Destination, splits Cabin into deck, number and side, and splits Name into first- and last-name encodings. See [data_prep.ipynb](data_prep.ipynb) for the precise mappings.

## Results

The report contains the original project comparison. The notebooks include saved search results and predictions: for example, the logistic regression notebook selects a configuration with C=100 and L2 regularization, while the neural network notebook records a Keras Tuner validation accuracy of approximately 78.09% in its saved run.

Validation metrics are not Kaggle leaderboard test scores. The stored prediction CSVs do not contain the competition's withheld true test labels, so leaderboard performance cannot be independently verified from this repository alone.

## Repository contents

| File or directory | Purpose |
| --- | --- |
| [data_prep.ipynb](data_prep.ipynb) | Data cleaning and categorical feature encoding |
| [DTC.ipynb](DTC.ipynb) | Decision tree classifier and grid search |
| [quiring_algo.ipynb](quiring_algo.ipynb) | Random forest classifier and grid search |
| [logistic_regression.ipynb](logistic_regression.ipynb) | Logistic regression |
| [neural_network.ipynb](neural_network.ipynb) | Neural network and Bayesian hyperparameter optimization |
| [Pycaret.ipynb](Pycaret.ipynb) | Exploratory model comparison |
| [submission_example.ipynb](submission_example.ipynb) | Kaggle submission template |
| [data/](data/) | Original and preprocessed data |
| [results/](results/) | Saved competition predictions |
| [requirements.txt](requirements.txt) | Original dependency specification |

## Getting started

The original notebooks use Python, Jupyter, pandas, NumPy, scikit-learn, PyCaret, TensorFlow 2.15 and Keras Tuner 1.4.6. Python 3.10 or 3.11 is a reasonable starting point for this historical environment; PyCaret and TensorFlow dependencies may need compatibility adjustments.

```bash
python -m venv .venv
# Activate the environment for your operating system.
python -m pip install -r requirements.txt jupyter
python -m jupyter notebook
```

Run the notebooks from the repository root. Use `data_prep.ipynb` to regenerate the cleaned training/test data if necessary, then choose one or more model notebooks. Grid search and Bayesian optimization may be computationally expensive. Review the project report and committed outputs rather than assuming modern dependency versions will produce identical results.

## Attribution

This was a collaborative university course project; see the [original team repository](https://github.com/CadenQ/comp4730-p2). Source code is distributed under the existing [MIT license](LICENSE). The Kaggle dataset and competition submissions are subject to the competition's separate terms.
