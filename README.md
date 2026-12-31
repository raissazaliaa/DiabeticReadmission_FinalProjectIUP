# Hospital Readmission Prediction for Diabetic Patients

Course final project comparing four tree-based models that predict hospital readmission of diabetic patients.

## Objective
Classify each hospital encounter into one of three classes of the `readmitted` variable:

| Class | Meaning |
|---|---|
| `<30` | Readmitted within 30 days |
| `>30` | Readmitted after more than 30 days |
| `NO` | No recorded readmission |

Models compared: **Decision Tree, Random Forest, XGBoost, LightGBM**. SHAP is used to interpret the predictions.

## Dataset
[Diabetes 130-US Hospitals for Years 1999–2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008), UCI Machine Learning Repository (CC BY 4.0). It contains 101,766 encounters.

The repository includes the original UCI zip file, `diabetes+130-us+hospitals+for+years+1999-2008.zip`, which holds `diabetic_data.csv` and `IDS_mapping.csv`. **Do not extract or rename it.** The notebook reads it directly.

## Repository Structure
```
.
├── Diabetes_Readmission_3Class.ipynb
├── diabetes+130-us+hospitals+for+years+1999-2008.zip
├── requirements.txt
└── README.md
```

## How to Run
Requires Git and Python 3.13 (developed with 3.13.2).

1. Clone the repository:
   ```bash
   git clone https://github.com/<username>/<repo-name>.git
   cd <repo-name>
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate         # Windows
   source .venv/bin/activate      # macOS / Linux
   ```
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open `Diabetes_Readmission_3Class.ipynb` in VS Code or Jupyter and select the `.venv` kernel.
5. Keep the notebook in the same folder as the zip file, then **Run All**. Cells must run in order, from top to bottom:
   1. Stage 1: data loading, cleaning and EDA. Saves `clean_data_3class.parquet`.
   2. Stage 2: preprocessing, tuning, evaluation and SHAP. Reads that parquet file.

Hyperparameter tuning took about 19 minutes on our machine.

## Output Files
| File | Content |
|---|---|
| `clean_data_3class.parquet` | Cleaned data |
| `model_comparison_3class.csv` | Test metrics per model |
| `per_class_results_3class.csv` | Test metrics per class |

## Team
| Name | Student ID |
|---|---|
| `<Syafinka Zahra Riandina>` | `<5003241002>` |
| `<Dan Rasendria Haviawan>` | `<5003241003>` |
| `<Ailsa Sidra Abduldjalil>` | `<5003241046>` |
| `<Raissa Azalia Gavra Kyla Az Zahra>` | `<5003241084>` |
