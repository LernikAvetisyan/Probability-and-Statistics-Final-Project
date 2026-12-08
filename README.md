# Probability and Statistics Final Project

## Predicting Vehicle Fuel Efficiency Using the Auto MPG Dataset

> AAI 500: Probability and Statistics for Artificial Intelligence, Fall 2026.
> University of San Diego (USD), Master of Science in Applied Artificial Intelligence.

![Python](https://img.shields.io/badge/Language-Python-blue)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)
![Statistics](https://img.shields.io/badge/Topic-Statistics-purple)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-orange)
![Models](https://img.shields.io/badge/Models-Linear%20Regression%20%7C%20Random%20Forest-green)
![Course](https://img.shields.io/badge/Course-AAI%20500-lightgrey)

---

## About

This repository presents the completed AAI 500 final team project from the University of San Diego. The project applies statistical analysis and machine learning to investigate the relationship between vehicle characteristics and fuel efficiency, measured in miles per gallon (MPG).

The original team consisted of Lernik Avetisyan and Tejasvika Mukundh. This personal portfolio edition preserves the original executed notebook, final technical report, and presentation and acknowledges the contributions of both team members.

## Research Question

How accurately can vehicle characteristics predict a car's MPG, and which characteristics have the strongest relationship with fuel efficiency?

## Project Objectives

- Clean and explore historical vehicle data.
- Examine distributions, correlations, and relationships between predictors and MPG.
- Compare Multiple Linear Regression and Random Forest Regression using training-only cross-validation.
- Evaluate the selected model on a held-out test set.
- Analyze residuals, predictive feature importance, and limitations.

---

## Dataset

The project uses the [UCI Auto MPG dataset](https://archive.ics.uci.edu/dataset/9/auto+mpg).

| Item | Value |
|---|---:|
| Original records | 398 |
| Predictor variables | 7 |
| Missing horsepower records | 6 |
| Duplicate rows | 0 |
| Records retained for modeling | 392 |
| Training records | 313 |
| Test records | 79 |

| Variable | Role |
|---|---|
| mpg | Continuous target |
| displacement, cylinders, horsepower, weight | Engine and vehicle characteristics |
| acceleration, model_year | Performance and year |
| origin | Categorical predictor |
| car_name | Descriptive identification only, excluded from modeling |

Data are retrieved directly through the `ucimlrepo` package. No local dataset CSV is required.

---

## Project Workflow

| Section | Analysis |
|---|---|
| 1. Introduction and Data Loading | Research question, dataset retrieval, variable identification |
| 2. Data Cleaning and Preparation | Missing values, duplicate checks, complete-case selection |
| 3. Exploratory Data Analysis | Descriptive statistics, distributions, scatterplots, correlations, boxplots |
| 4. Model Selection | 80/20 train/test split, preprocessing pipelines, five-fold cross-validation |
| 5. Model Analysis | Held-out evaluation, actual versus predicted values, residuals, feature importance |
| 6. Conclusion and Recommendations | Findings, limitations, observed MPG rankings, future work |

## Exploratory Data Analysis

The cleaned dataset has a mean MPG of approximately 23.45 and an observed range of 9.0 to 46.6 MPG.

| Predictor | Pearson correlation with MPG |
|---|---:|
| Weight | -0.83 |
| Displacement | -0.81 |
| Horsepower | -0.78 |
| Cylinders | -0.78 |
| Model year | 0.58 |

Heavier vehicles and vehicles with larger engines generally had lower fuel efficiency. These associations do not establish causation.

---

## Modeling and Evaluation

Multiple Linear Regression provides an interpretable baseline. Random Forest Regression captures nonlinear relationships and interactions. The dataset is split using `random_state=42`, and preprocessing is fitted within each training fold. Origin is one-hot encoded. The Random Forest uses 100 trees and `random_state=42`. No hyperparameter tuning was performed.

| Model and evaluation | R² | MAE (MPG) | RMSE (MPG) |
|---|---:|---:|---:|
| Linear Regression, five-fold CV | 0.82 | 2.62 | 3.37 |
| Random Forest, five-fold CV | 0.86 | 2.04 | 2.87 |
| Random Forest, training | 0.98 | 0.76 | 1.09 |
| **Random Forest, held-out test** | **0.89** | **1.72** | **2.41** |

Random Forest was selected using cross-validation before test evaluation. It explains approximately 89% of the observed variation in held-out MPG, with an average absolute prediction error of 1.72 MPG.

### Residual Analysis

| Metric | Test result |
|---|---:|
| Mean residual (actual minus predicted) | -0.37 MPG |
| Residual standard deviation | 2.40 MPG |
| Largest absolute residual | 9.10 MPG |

The negative mean residual indicates slight average overprediction. The training-to-test performance gap suggests some overfitting, although held-out performance remains strong.

### Feature Importance

| Feature | Random Forest impurity-based importance |
|---|---:|
| Displacement | 0.416 |
| Horsepower | 0.168 |
| Weight | 0.144 |
| Cylinders | 0.138 |
| Model year | 0.104 |

These values characterize predictive contributions within the fitted model, not independent causal effects.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Language | Python |
| Analysis | NumPy, pandas, SciPy |
| Visualization | Matplotlib, Seaborn |
| Machine learning | scikit-learn |
| Dataset access | ucimlrepo |
| Development | Google Colab, Jupyter Notebook |

## Repository Structure

```text
Probability-and-Statistics-Final-Project/
├── docs/
│   ├── Final-Project-Report-Team-9.pdf
│   └── Final-Project-Presentation-Team-9.pptx
├── notebooks/
│   └── Auto_MPG_Final_Project.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

The [executed notebook](notebooks/Auto_MPG_Final_Project.ipynb) includes all six project sections, saved outputs, figures, and explanations.

## Project Documents

The original final project deliverables, dated October 19, 2026, are available in the `docs/` folder.

| Document | Description |
|---|---|
| [Final Project Report (PDF)](docs/Final-Project-Report-Team-9.pdf) | 40-page technical report covering methodology, statistical analysis, model evaluation, conclusions, and the executed notebook appendix. |
| [Final Project Presentation (PowerPoint)](docs/Final-Project-Presentation-Team-9.pptx) | 13-slide presentation summarizing the project workflow, exploratory visualizations, regression results, and recommendations. |

Both documents preserve the original team attribution and submitted content.

---

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/LernikAvetisyan/Probability-and-Statistics-Final-Project.git
cd Probability-and-Statistics-Final-Project
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Windows Command Prompt:

```bat
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Open the notebook

```bash
jupyter notebook notebooks/Auto_MPG_Final_Project.ipynb
```

Run all cells in order. Internet access is required to retrieve the dataset. Saved outputs can be reviewed without rerunning the notebook. Dependency versions may affect reproduced results.

---

## Key Skills Demonstrated

- Statistical analysis and exploratory data visualization
- Missing-data handling and categorical encoding
- Regression modeling and preprocessing pipelines
- Train/test separation and cross-validation
- Model selection using R², MAE, and RMSE
- Residual analysis and feature-importance interpretation
- Reproducible notebook documentation

## Team Contributions

| Team member | Primary responsibility |
|---|---|
| Lernik Avetisyan | Introduction and Data Loading, Exploratory Data Analysis, Model Analysis |
| Tejasvika Mukundh | Data Cleaning and Preparation, Model Selection, Conclusion and Recommendations |

Both team members reviewed the final project materials. Original team repository: [AAI_500-501](https://github.com/tejasvika-m/AAI_500-501).

## Limitations and Future Work

The historical dataset does not establish generalization to modern vehicles. Complete-case removal may introduce bias, correlated predictors complicate interpretation, and impurity-based importance can favor variables with more possible splits. Future work could incorporate modern vehicle data, additional predictors, hyperparameter tuning, and further validation.

## Resume Summary

Completed a graduate-level statistical analysis and regression project using the UCI Auto MPG dataset. Applied exploratory data analysis, cross-validation, and residual analysis to compare Linear Regression and Random Forest Regression. The selected Random Forest achieved a held-out R² of 0.89, MAE of 1.72 MPG, and RMSE of 2.41 MPG.

## Reference

Quinlan, R. (1993). *Auto MPG* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5859H

## License, Usage, and Academic Integrity Notice

The original shared project is licensed under the [MIT License](LICENSE), with its original copyright notice preserved. This repository is presented for educational and professional portfolio purposes. Reuse must comply with the license, retain required copyright notices, and acknowledge original contributors. Do not misrepresent authorship or submit this work as your own coursework.

This is an academic project, not a validated production fuel-efficiency prediction system.
