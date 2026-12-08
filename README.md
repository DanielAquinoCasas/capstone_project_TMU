# Housing Affordability Dissatisfaction in Canada

A data analytics and machine learning capstone project investigating housing affordability dissatisfaction among Canadian households using the 2022 Canadian Housing Survey (CHS).

**Author:** Daniel Aquino  
**Institution:** Toronto Metropolitan University (TMU)  
**Course:** CIND 820 – Capstone Project

## Project Overview

Housing affordability is an important dimension of household well-being. This project examines how dissatisfaction with housing affordability varies across socioeconomic and housing characteristics, and evaluates whether machine learning can identify households more likely to report dissatisfaction.

The project combines survey-weighted statistical analysis, exploratory data analysis and binary classification in Python.

## Research Questions

1. What proportion of Canadian households report dissatisfaction with housing affordability?
2. How does housing affordability dissatisfaction vary across household and dwelling characteristics?
3. How effectively can machine learning models predict housing affordability dissatisfaction?

## Dataset

The analysis uses Statistics Canada's 2022 Canadian Housing Survey Public Use Microdata File (PUMF) and accompanying bootstrap weights file.

- Original microdata: 38,657 observations and 103 variables.
- Analytical dataset: 38,349 observations after excluding 308 unstated target responses.
- Target variable: `dissatisfied` (0 = not dissatisfied, 1 = dissatisfied).
- Minority class: approximately 11.75% of the analytical sample.
- Survey weights (`PFWEIGHT`) are used to estimate population-level dissatisfaction; bootstrap weights are used to estimate uncertainty for the overall prevalence.

Selected predictors include household income, shelter cost, dwelling type, dwelling condition, household size, ownership status and province.

## Methodology

1. **Data profiling and cleaning:** inspect data structure, missing values, reserved response codes and class distribution.
2. **Exploratory and statistical analysis:** examine weighted dissatisfaction rates, categorical associations using Cramér's V, and numerical associations using point-biserial correlation.
3. **Data preprocessing:** use median and most-frequent imputation, one-hot encoding and standardization within preprocessing pipelines.
4. **Machine learning:** compare a dummy baseline, Logistic Regression, Decision Tree, Random Forest and Support Vector Machine (SVM).
5. **Class imbalance and validation:** use a stratified 70/30 train-test split for the final modelling stage, stratified five-fold cross-validation and random oversampling restricted to training folds. Evaluate class weighting and hyperparameter optimization as additional strategies.
6. **Model selection:** compare effectiveness, stability, computational efficiency and interpretability; evaluate the selected model on the reserved test split.
7. **Model interpretation:** use permutation importance to examine the predictive contribution of individual features.

## Key Findings

- Estimated survey-weighted housing affordability dissatisfaction is **14.55%** (95% confidence interval: 13.80%–15.31%). The unweighted sample rate is approximately 11.75%.
- Households in apartments in buildings with five or more storeys report a weighted dissatisfaction rate of **26.70%**, compared with **10.71%** for single-detached houses.
- Weighted dissatisfaction increases from **11.78%** among households spending less than 30% of income on shelter to **27.36%** among those spending more than 100%.
- Households dissatisfied or very dissatisfied with their dwelling condition report an affordability dissatisfaction rate of **37.92%**, compared with **4.79%** among those very satisfied with their dwelling condition.
- Shelter cost is the most important predictor in the selected model according to permutation importance. These results indicate associations and predictive contributions, not causal relationships.

## Machine Learning Results

Logistic Regression with random oversampling was selected as the champion model. Although the optimized Random Forest achieved a higher mean cross-validation F1-score (0.3175 versus 0.3025), Logistic Regression offered a practical balance of recall, computational efficiency and interpretability.

| Metric | Cross-validation mean | Final test set |
|---|---:|---:|
| Accuracy | 0.6535 | 0.6578 |
| Balanced accuracy | 0.6477 | 0.6484 |
| Precision | 0.1981 | 0.1998 |
| Recall | 0.6400 | 0.6361 |
| F1-score | 0.3025 | 0.3040 |
| ROC-AUC | 0.6928 | 0.6981 |
| Average precision | 0.2332 | 0.2351 |

The selected model identifies approximately 64% of dissatisfied observations in the test set. However, its precision of approximately 20% means that many positive predictions are false positives. The model is therefore more appropriate as an exploratory analytical tool than as a standalone system for individual eligibility or benefit decisions.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Analytical programming |
| Pandas and NumPy | Data manipulation and numerical analysis |
| Matplotlib | Data visualization |
| SciPy | Statistical analysis |
| Scikit-learn | Preprocessing, classification and model evaluation |
| Imbalanced-learn | Random oversampling and modelling pipelines |
| Jupyter Notebook | Documented analytical workflow |
| GitHub | Project documentation and version control |

## Project Files

- **Jupyter Notebook (.ipynb):** complete Python workflow, methodology, visualizations and findings.
- **HTML analysis (.html):** browser-readable export of the notebook, with saved results.
- **Final research report (.pdf):** detailed research methodology, results and conclusions.
- **Final presentation (.pptx and .pdf):** concise summary of the project and its findings.
- **[requirements.txt](requirements.txt):** Python project dependencies.

## Reproducing the Analysis

### 1. Clone the repository

```bash
git clone https://github.com/DanielAquinoCasas/capstone_project_TMU.git
cd capstone_project_TMU
```

### 2. Install dependencies

Python 3.13 is the version used for the project environment. Creating a dedicated virtual environment is recommended.

```bash
python -m venv .venv
```

Activate the environment on Windows (Command Prompt):

```bat
.venv\Scripts\activate.bat
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

Install the project dependencies:

```bash
python -m pip install -r requirements.txt
```

### 3. Obtain the survey data

Obtain the 2022 Canadian Housing Survey PUMF and accompanying bootstrap weights from Statistics Canada, subject to the applicable access and use conditions.

The notebook expects these files:

- `Chs2022ecl_pumf.csv`
- `Chs2022ecl_pumf_bsw.csv`

Update the dataset paths in the notebook to point to your local copies, including the bootstrap file path in the additional statistical analysis section.

### 4. Run the notebook

Open the Jupyter Notebook in VS Code with the Python and Jupyter extensions, or in another compatible Jupyter environment. Select the environment created above as the kernel, then execute the cells in order.

If you only want to review the existing analysis, download and open the HTML file in a web browser. No Python installation is required for this option.

## Limitations and Future Work

- Survey responses are self-reported, and observed associations do not establish causality.
- Class imbalance and limited precision constrain the model's usefulness for individual predictions.
- Survey-weighted descriptive estimates and model evaluation metrics serve different purposes and should not be interpreted interchangeably.
- The final test split is drawn from the same survey dataset; independent external validation would be needed before operational use.
- Future work could explore additional predictors, decision-threshold optimization, alternative imbalance-handling strategies and validation on independent survey data.

## Data Source and Acknowledgements

Statistics Canada – Canadian Housing Survey (CHS), 2022, Public Use Microdata File and bootstrap weights.

This project was completed as part of the Data Analytics capstone at Toronto Metropolitan University. The analysis and interpretations are the author's own and do not represent official findings or recommendations from Statistics Canada.
