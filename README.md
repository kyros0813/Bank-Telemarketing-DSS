# Bank Telemarketing DSS

A dissertation project developing a simple Decision Support System (DSS) for bank telemarketing campaigns.

## Results overview

### Exploratory data analysis

The dataset has 41,188 calls and is strongly imbalanced: only 11.3% of clients subscribed. Response rates vary a lot by month and are much higher for clients whose previous campaign was a success (65.1%). The macro-economic indicators (`nr.employed`, `euribor3m`, `emp.var.rate`) have the strongest correlation with the target.

![Exploratory data analysis](outputs/figures/01_eda.png)

### Customer segmentation (K-Means)

K-Means was evaluated for K=2..8 with Silhouette, Davies-Bouldin and Calinski-Harabasz scores. K=4 was chosen because it gives interpretable segments. Response rates per segment range from 4.8% (C0) to 26.5% (C3, the segment with the most previous successes).

![Clustering metrics](outputs/figures/02_clustering_metrics.png)
![Cluster profiles](outputs/figures/03_cluster_profiles.png)

### Classification models

Logistic Regression, Random Forest and XGBoost reach similar performance (test ROC-AUC 0.80–0.81, PR-AUC 0.46–0.49).

![Model comparison](outputs/figures/04_model_comparison.png)

| ROC curves | Confusion matrices (t = 0.50) |
|---|---|
| ![ROC curves](outputs/figures/05_roc_curves.png) | ![Confusion matrices](outputs/figures/06_confusion_matrices.png) |

### Profit-based threshold optimization

The default threshold (0.50) is replaced by thresholds chosen to maximize expected net profit. Per-cluster thresholds give the highest net profit (€36,334 compared with €28,575 at t=0.50), at the cost of more calls.

![Threshold strategies](outputs/figures/07_threshold_strategies.png)

### Model interpretation (SHAP)

SHAP values for the XGBoost model show that the macro-economic context (`nr.employed`, `emp.var.rate`, `euribor3m`) and the contact channel drive the predictions, both globally and within each segment.

| Global importance | Per cluster |
|---|---|
| ![SHAP global](outputs/figures/08_shap_global.png) | ![SHAP per cluster](outputs/figures/09_shap_per_cluster.png) |

### DSS application

The Streamlit app takes a client's profile, campaign details and macro-economic indicators. It returns the subscription probability, the client's segment and that segment's profit-optimal threshold, plus a call / don't call decision.

![DSS application](outputs/screenshots/dss_app.png)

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
