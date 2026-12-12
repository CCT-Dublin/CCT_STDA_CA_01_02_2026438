# ✈️ Flight Delay and Cancellation — Statistical Data Analysis

## 📌 Project Overview

This project investigates flight operational performance using statistical analysis of the **Flight Delay and Cancellation Dataset (2019–2023)**.

The analysis focuses on identifying relationships between flight delays, distance, actual flight duration, airline cancellation rates, and departure delay patterns across airlines.

The dataset contains **3,000,000 flight records** from 18 airlines, covering the period from January 2019 to August 2023.

The main objectives are to apply descriptive and inferential statistical techniques, construct confidence intervals, investigate research hypotheses, and develop regression models to quantify relevant operational relationships.

### Research Questions

| ID | Research Question |
|---|---|
| RQ1 | Is departure delay associated with arrival delay? |
| RQ2 | Is flight distance associated with actual flight duration? |
| RQ3 | Do cancellation rates differ across airlines? |
| RQ4 | Do departure delays differ across airlines? |

## 🧪 Methodology

The project follows a structured statistical analysis workflow:

1. **Loading and Understanding the Data:** Dataset inspection, data dictionary, dimensions, data types, missing values, and duplicate records.
2. **Exploratory Data Analysis (EDA):** Descriptive statistics, distributions, outlier analysis, correlation analysis, and comparisons across flight groups.
3. **Data Cleaning and Transformation:** Missing-value treatment, duplicate handling, data type corrections, validation, and feature derivation.
4. **Confidence Interval Analysis:** Estimation of cancellation proportions and mean flight delays using 90%, 95%, and 99% confidence levels.
5. **Inferential Statistical Analysis:** Application of parametric and non-parametric hypothesis tests.
6. **Statistical Findings and Business Insights:** Regression analysis, integrated findings, and operational recommendations.
7. **Challenges, Limitations and Ethical Considerations:** Evaluation of dataset coverage, data quality, statistical assumptions, sample size, and responsible interpretation.

### Statistical Test Selection

Five distinct statistical tests are applied to investigate the four research questions.

| Statistical Test | Research Question | Method |
|---|---|---|
| Spearman's Rank Correlation | RQ1 – Departure delay vs. arrival delay | Non-parametric |
| Pearson's Correlation | RQ2 – Flight distance vs. actual flight duration | Parametric |
| Chi-Square Test of Independence | RQ3 – Airline vs. cancellation status | Non-parametric |
| Kruskal-Wallis H-Test | RQ4 – Departure delay distributions across airlines | Non-parametric |
| Welch's ANOVA | RQ4 – Mean departure delays across airlines | Parametric |

### Regression Analysis

Two Simple Linear Regression models are developed to quantify the relationships investigated in RQ1 and RQ2.

| Model | Variables | Objective |
|---|---|---|
| **Model 1 – RQ1** | `DEP_DELAY` → `ARR_DELAY` | Estimate the relationship between departure and arrival delays. |
| **Model 2 – RQ2** | `DISTANCE` → `AIR_TIME` | Estimate the relationship between flight distance and actual flight duration. |

Both models are evaluated using regression coefficients, R-squared, statistical significance, and residual diagnostics. HC3 heteroscedasticity-robust standard errors are applied to support statistical inference under unequal error variance.


## 📁 Project Structure

```text
CCT_STDA_CA_02_60S_2026438/
│
├── data/
│   ├── flights_sample_3m.csv
│   └── dictionary.html
│
├── docs/
│   ├── AI_Declaration.docx
│   ├── Harvard_Referencing_Handbook__includes_AI_new.pdf
│   └── Stats-HDip DBA Sept-26 CA-2 60%.pdf
│
├── notebooks/
│   └── CCT_STDA_CA_02_60S_2026438.ipynb
│
└── README.md
```

## ⚙️ Environment Setup

It is recommended to create a dedicated Python virtual environment before installing the project dependencies.

### 1. Clone the repository

```bash
git clone https://github.com/CCT-Dublin/CCT_STDA_CA_01_02_2026438.git
cd CCT_STDA_CA_01_02_2026438
```

### 2. Create a virtual environment

**macOS / Linux / Windows**
```bash
conda create -n $(basename $(pwd)) python=3.14
```

### 3. Activate the virtual environment

**macOS / Linux**
```bash
conda activate $(basename $(pwd))
```

### 4. Install dependencies

Install the project dependencies:

```bash
pip install -r requirements-dev.txt
```


> Note: If `requirements-dev.txt` already includes `requirements.txt`, installing the development requirements may be sufficient. Otherwise, install both files as shown above.

## ▶️ Running the Project

### 1. Start JupyterLab

From the project root directory, execute:

```bash
jupyter lab
```

### 2. Open the notebook

Navigate to:

```text
notebooks/CCT_STDA_CA_02_60S_2026438.ipynb
```

### 3. Select the virtual environment kernel

Make sure the notebook is using the Python interpreter from the `.venv` environment.


### 4. Execute the notebook

Run the notebook cells sequentially, starting from the first cell.

**Important:** The notebook uses relative paths to access the dataset and project modules. Open and execute it with `notebooks/` as the working directory so that paths such as `../data/`  resolve correctly.


### Dataset Download

The notebook includes a `download_dataset()` function that checks whether the dataset is already available locally.

If the dataset is not found, it attempts to download it automatically using `kagglehub` from:

[Kaggle – Flight Delay and Cancellation Dataset (2019–2023)](https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023)

The dataset is then loaded into a Pandas DataFrame for analysis.

## 🛠️ Technologies and Libraries

| Technology / Library | Purpose |
|---|---|
| **Python** | Main programming language |
| **JupyterLab** | Interactive development environment |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computing |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical visualization |
| **SciPy** | Statistical tests and hypothesis testing |
| **Statsmodels** | Statistical modeling and regression analysis |
| **KaggleHub** | Dataset download and access |

## 📚 Documentation and References

Academic sources and supporting materials are documented throughout the notebook using the **Harvard referencing style**.

Additional academic documentation, assignment guidelines, and referencing materials are available in the `docs/` directory.

## ⚠️ Academic Integrity and AI Declaration

This is an individual academic assignment.

All technical implementations, data analysis, model evaluation, and interpretation of results are undertaken and verified by the student.

Generative AI tools, where permitted by the assignment guidelines, are used only as supporting tools for activities such as brainstorming, planning, research assistance, and improving written communication.

All permitted AI usage will be documented in accordance with the CCT College Dublin AI Declaration requirements. Supporting academic documentation, assignment guidelines and the [AI Declaration](./docs/AI_Declaration.docx) are available in the `docs/` directory.

## 🎓 Academic Information

| Field | Details |
|---|---|
| Institution | CCT College Dublin |
| Programme | Higher Diploma in Science in Data Analytics for Business |
| Module | HDSDAB Sep26 FT | Statistical Techniques for Data Analysis |
| Assignment | CA1 – Statistical Techniques for Data Analysis |
| Assignment Type | Individual |
| Weighting | 60% |
| Submission Date | 13 December 2026 |

---

## Document Version

| Versão Do Document |       Author     |      Editor      |    Data    |  Percentage Complete  |
|        :---:       |       :---:      |       :---:      |    :---:   |         :---:         |
|        1.0.0       | Matheus S. Silva | Matheus S. Silva | 2026-12-07 |          100%         |