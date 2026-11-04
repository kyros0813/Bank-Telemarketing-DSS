# Bank Telemarketing DSS

A dissertation project developing a simple Decision Support System (DSS) for bank telemarketing campaigns.

## Project structure

```text
project/
├── data/
│   └── bank-additional-full.csv
├── outputs/
│   ├── artifacts.pkl
│   ├── results.pkl
│   └── figures/
├── 01_eda.py
├── 02_preprocessing.py
├── 03_clustering.py
├── 04_classification.py
├── 05_threshold.py
├── 06_shap.py
├── 07_visualization.py
├── run_all.py
└── app.py
```

## Analysis workflow

1. `01_eda.py`: basic exploratory data analysis.
2. `02_preprocessing.py`: removal of `duration`, encoding, scaling and train/test splitting.
3. `03_clustering.py`: K-Means clustering with K=4 selected for customer segmentation.
4. `04_classification.py`: comparison of Logistic Regression, Random Forest and XGBoost.
5. `05_threshold.py`: decision threshold optimization based on expected profit.
6. `06_shap.py`: interpretation of the final model using SHAP values.
7. `07_visualization.py`: generation of the main charts.

## Installation

Using conda:

```bash
conda env create -f environment.yml
conda activate dss_project
```

Alternatively, using pip:

```bash
pip install pandas numpy scikit-learn xgboost streamlit matplotlib
```

## Running the project

To run the complete workflow:

```bash
python run_all.py
```

To run each step individually:

```bash
python 01_eda.py
python 02_preprocessing.py
python 03_clustering.py
python 04_classification.py
python 05_threshold.py
python 06_shap.py
python 07_visualization.py
```

To launch the DSS application:

```bash
streamlit run app.py
```

## Notes

- `duration` is removed because it is not available before a call takes place and may introduce data leakage.
- XGBoost is used as the final decision model to maintain a clear connection with the SHAP analysis.
- `outputs/artifacts.pkl` serves as a simple model bundle for the application. It contains the model, scaler, K-Means model and decision thresholds.
