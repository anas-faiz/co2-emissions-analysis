# CO₂ Emissions Analysis — Automotive Data Analytics Case Study

**Business domain:** Automotive / Sustainability  
**Analysis type:** Exploratory Data Analysis (EDA) and supervised regression  
**Primary outcome:** `CO2 Emissions(g/km)`

## Business problem

The Global Automotive Council wants to understand which vehicle characteristics are associated with tailpipe CO₂ emissions, estimate emissions from vehicle specifications, and identify practical areas for further engineering and policy investigation.

## Objectives

- Assess data quality, missing values, exact duplicates, and potential outliers.
- Explore emissions patterns across vehicle classes and fuel types.
- Examine numerical relationships and diagnose multicollinearity.
- Build a reproducible Ridge regression pipeline.
- Compare an operational model (includes measured combined fuel consumption) with a design-only model (excludes fuel-consumption measurements).
- Translate findings into cautious, actionable business recommendations.

## Dataset overview

The supplied dataset contains **7,385 records and 12 columns**. The target is `CO2 Emissions(g/km)`. The notebook checks data quality and removes exact duplicate rows; in the supplied file, **1,103 exact duplicate rows** were identified, leaving **6,282 records** for analysis. No missing values were found in the initial dataset check.

The raw dataset is intentionally **not committed** in this repository because the supplied materials do not establish a redistribution licence or public source. Place an authorised copy at `data/CO2_Emissions.csv` before running the notebook. See [`data/README.md`](data/README.md).

## Analysis workflow

1. Business understanding and dataset inspection.
2. Data quality checks and duplicate handling.
3. Outlier review using the IQR rule; flagged records are retained unless a justified reason for removal exists.
4. EDA: correlation analysis, consumption/emissions relationship, and comparisons by fuel type and vehicle class.
5. Multicollinearity diagnosis using correlation and VIF.
6. Preprocessing with median/mode imputation, standardisation, and one-hot encoding.
7. Ridge regression with a held-out test set and five-fold cross-validation.
8. Permutation importance, residual diagnostics, and business recommendations.

## Two modelling use cases

| Model | Inputs | Intended use |
|---|---|---|
| Operational model | Engine size, cylinders, vehicle class, transmission, fuel type, and combined fuel consumption | Estimate emissions when measured fuel-consumption data are available. |
| Design-only model | Engine size, cylinders, vehicle class, transmission, and fuel type | Preliminary screening before fuel-consumption measurements are available. |

The notebook computes R², MAE, and RMSE for both models. Results are deliberately not copied into this README as fixed claims; run the notebook in your environment to reproduce the metrics from the dataset version you use.

## Key analytical considerations

- Fuel-consumption variables overlap substantially; the primary operational model retains combined consumption as a single representative measure.
- Fuel-type averages are unadjusted for vehicle mix, engine size, and consumption; they should not be interpreted as causal fuel effects.
- Natural gas has only one observation after duplicate removal in this sample, so broad conclusions for that group are not reliable.
- Vehicle mass, model year, power output, hybrid/electric architecture, and driving-cycle details are not included.
- The target represents tailpipe CO₂, not full lifecycle emissions.
- Random train/test splitting estimates performance on a similar distribution; future-year or manufacturer-held-out validation would be useful before deployment.

## Tools and libraries

Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, scikit-learn, and Statsmodels.

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/co2-emissions-analysis.git
cd co2-emissions-analysis
```

### 2. Create an environment and install dependencies

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Add the authorised dataset

Save the CSV as `data/CO2_Emissions.csv`. Do not upload it publicly unless you have permission to redistribute it.

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open `CO2_Emissions_Case_Study.ipynb` and run all cells from top to bottom.

## Repository structure

```text
co2-emissions-analysis/
├── README.md
├── CO2_Emissions_Case_Study.ipynb
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
└── docs/
    └── data_dictionary.md
```

## Author

**Anas Faiz**  
GitHub: [@anas-faiz](https://github.com/anas-faiz)

---
*This is an analytical portfolio project. Findings describe associations in the supplied sample and should not be treated as proof of causation or as certified vehicle-emissions measurements.*
