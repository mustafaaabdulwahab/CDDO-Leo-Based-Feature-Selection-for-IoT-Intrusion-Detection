# IoT Intrusion Detection using CDDO-LEO Hybrid Algorithm

## Overview

This project implements an **IoT Intrusion Detection System (IDS)** based on the **CDDO-LEO hybrid feature selection algorithm**. The system monitors and classifies network traffic in IoT environments to detect various cyber threats.

The proposed method combines:
- **CDDO** – Child Drawing Development Optimization (global exploration)
- **LEO** – Lagrange Elementary Optimization (local refinement)

---

## Dataset

The dataset used is the **IoT Intrusion Dataset**, publicly available on Kaggle:

🔗 [IoT Intrusion Dataset – Kaggle](https://www.kaggle.com/datasets/subhajournal/iotintrusion)

---

## Project Structure

```
Coding with dataset/
├── IoT_Intrusion.csv       # Dataset file
├── code.ipynb              # Main Jupyter Notebook (full implementation)
└── README.md               # Project documentation
```

---

## Implementation (`code.ipynb`)

The notebook implements the full pipeline in the following steps:

### Step 1 – Data Loading & Preprocessing (`load_and_preprocess_data`)
- Loads `IoT_Intrusion.csv`
- Fills missing values in numeric columns with column means
- Separates features (`X`) and labels (`y`) using the `label` column
- Applies `StandardScaler` normalization
- Splits data: 80% training / 20% testing

### Step 2 – CDDO Algorithm (`cddo_algorithm`)
Implements the **Child Drawing Development Optimization** algorithm for binary feature selection:
- Uses a **Golden Ratio** (≈ 1.618) for position updates (Equation 5)
- **Relative Hand Pressure (RHP)** controls exploration vs. exploitation (Equation 2–3)
- **Pattern memory** stores best solutions for candidate learning (Equation 7)
- Fitness evaluated using `DecisionTreeClassifier`
- Parameters: `population_size=30`, `iterations=50`, `CR=0.8`

### Step 3 – LEO Algorithm (`leo_algorithm`)
Implements the **Lagrange Elementary Optimization** for local fine-tuning:
- Takes CDDO's best solution as its initial solution
- Performs **bit-flip neighborhood search** to refine selected features
- Parameters: `iterations=20`

### Step 4 – Hybrid CDDO-LEO (`hybrid_cddo_leo`)
Chains CDDO → LEO:
1. CDDO runs first to get a globally good feature subset
2. LEO refines that subset locally
3. Returns the final binary feature mask

### Step 5 – Model Evaluation (`evaluate_models`)
Tests the selected 17 features across **10 classifiers**:

| Classifier | Accuracy |
|-----------|----------|
| **Gradient Boosting** | **98.60%** ✅ Best |
| Decision Tree | 98.55% |
| Random Forest | 98.15% |


---

## Requirements

Install dependencies with:

```bash
pip install pandas numpy scikit-learn lightgbm jupyter
```

---

## How to Run

1. Download `IoT_Intrusion.csv` from the [Kaggle dataset](https://www.kaggle.com/datasets/subhajournal/iotintrusion) and place it in the same folder as `code.ipynb`.
2. Launch Jupyter Notebook:

```bash
jupyter notebook code.ipynb
```

3. Run all cells sequentially (`Kernel → Restart & Run All`).

