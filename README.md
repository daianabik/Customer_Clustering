# Customer Clustering: RFE Analysis Using CRISP-DM

Customer segmentation of an electronics e-commerce store using **RFE (Recency, Frequency, Engagement)** analysis and **K-Prototypes** clustering, following the **CRISP-DM** methodology.

## Project Overview

This project segments customers of a large online electronics store based on their behavioral patterns. By applying RFE analysis and clustering with mixed data types (numerical + categorical), we identify distinct customer groups to support business decisions.

### Key Highlights

- **RFE Framework** - Recency, Frequency, Engagement (adapted from traditional RFM)
- **K-Prototypes** - clustering algorithm that handles both numerical and categorical features natively
- **CRISP-DM** - industry-standard methodology for data mining projects
- **18 engineered features** from raw event logs (13 numerical + 5 categorical)

## Dataset

**Source:** [eCommerce Events History in Electronics Store](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-electronics-store) by Michael Kechinov

| Property | Value |
|---|---|
| Records | ~885,000 events |
| Time period | Sep 2020 – Feb 2021 (~5 months) |
| Unique users | ~407,000 |
| Event types | view, cart, purchase |
| File size | ~106 MB |

**License:** Data files © Original Authors. Free to use with attribution - link to the [dataset page](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-electronics-store) and [REES46 Marketing Platform](https://rees46.com/).

Data collected by [Open CDP](https://rees46.com/en/open-cdp) project.

## Project Structure

```
Customer_Clustering/
├── data/
│   ├── raw/              # Original dataset
│   └── processed/        # Cleaned & engineered features
├── notebooks/            # Jupyter notebooks (analysis pipeline)
├── src/                  # Reusable Python modules
├── models/               # Saved clustering models
├── reports/
│   └── figures/          # Visualizations and plots
├── requirements.txt      # Python dependencies
└── README.md
```

## Getting Started

### Requirements

- Python 3.10+
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/<username>/Customer_Clustering.git
cd Customer_Clustering
```

### 2. Set Up the Environment

```bash
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows

pip install -r requirements.txt
```

### 3. Download the Dataset

The dataset is **not included** in the repository due to its size (~106 MB).

**Manual download:**

1. Go to [Kaggle dataset page](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-electronics-store)
2. Click **Download** (requires a free Kaggle account)
3. Extract `events.csv` and place it in `data/raw/`:
   ```
   data/raw/events.csv
   ```

## Methodology (CRISP-DM)

| Phase | Description |
|---|---|
| **Business Understanding** | Define customer segmentation goals for an e-commerce store |
| **Data Understanding** | Explore raw event logs, assess data quality |
| **Data Preparation** | Clean data, engineer RFE features, handle missing values |
| **Modeling** | K-Prototypes clustering with mixed feature types |
| **Evaluation** | Elbow method (Cost), Silhouette score (precomputed), cluster profiling |
| **Deployment** | Business recommendations of customer segments |

## Technologies

- **Python 3.13** — core language
- **pandas, NumPy** — data processing
- **scikit-learn** — preprocessing, evaluation metrics, dimensionality reduction
- **kmodes** — K-Prototypes clustering for mixed data types
- **matplotlib, seaborn, plotly** — visualization
- **Jupyter Notebook** — interactive analysis

## Author

Bikmaeva Daiana — Diploma Thesis
