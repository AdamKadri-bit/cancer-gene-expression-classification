# Cancer Gene Expression Classification

End-to-end **data analysis and machine learning** project on high-dimensional RNA-Seq gene expression data, classifying patient samples into one of five cancer types using both supervised and unsupervised learning.

## Overview

Cancer remains a leading cause of mortality, and early, accurate subtype identification directly improves treatment outcomes. This project applies a full data-analysis-to-modeling pipeline on RNA-Seq gene expression profiles to:

1. **Analyze** the structure of a high-dimensional biological dataset (801 samples × 20,531 gene features).
2. **Classify** patient samples into one of five cancer types using supervised models (Random Forest and a deep neural network).
3. **Discover** hidden structure with unsupervised dimensionality reduction (PCA) and clustering (KMeans).

## Dataset

- **Source:** [UCI Machine Learning Repository — Gene Expression Cancer RNA-Seq](https://archive.ics.uci.edu/dataset/401/gene+expression+cancer+rna+seq)
- **Samples:** 801 patients
- **Features:** 20,531 gene expression values per sample
- **Classes (5):**
  | Code | Cancer Type | Samples |
  |------|-------------|---------|
  | BRCA | Breast invasive carcinoma | 300 |
  | KIRC | Kidney renal clear cell carcinoma | 146 |
  | LUAD | Lung adenocarcinoma | 141 |
  | PRAD | Prostate adenocarcinoma | 136 |
  | COAD | Colon adenocarcinoma | 78 |

No missing values; mild class imbalance handled via stratified train/test split.

## Pipeline

### 1. Exploratory Data Analysis
- Shape, type, and distribution checks across 20k+ features
- Class balance inspection across the five cancer subtypes
- Identification and removal of non-informative ID columns

### 2. Preprocessing
- Feature standardization with `StandardScaler` (zero mean, unit variance)
- Target label encoding with `LabelEncoder`
- Stratified 80/20 train-test split

### 3. Supervised Learning
- **Random Forest Classifier** — 100 trees, evaluated on a held-out test set
- **Artificial Neural Network** — Keras Sequential model, two hidden layers (512 → 256) with ReLU + Dropout(0.3), softmax output, trained for 30 epochs with Adam + categorical cross-entropy

### 4. Unsupervised Learning
- **PCA** — projection to 2 principal components for visualization and clustering
- **KMeans** — 5 clusters, evaluated with Silhouette Score
- Visual comparison of discovered clusters vs. true cancer labels

## Results

| Model | Accuracy | Macro F1 | Notes |
|---|---|---|---|
| Random Forest | **98.76 %** | 0.9893 | Near-perfect classification across all 5 classes |
| Neural Network (ANN) | **99.38 %** | — | Stable convergence, dropout prevents overfitting |
| PCA + KMeans | Silhouette **0.4038** | — | Five separable clusters aligned with cancer types |

Both supervised models generalize strongly on a 20,531-dimensional feature space, and unsupervised clustering recovers biologically meaningful structure without using the labels.

## Tech Stack

- **Language:** Python 3
- **Data / Analysis:** pandas, NumPy
- **ML:** scikit-learn (RandomForest, PCA, KMeans, StandardScaler, LabelEncoder, metrics)
- **Deep Learning:** TensorFlow / Keras
- **Visualization:** matplotlib, seaborn
- **Environment:** Jupyter / Google Colab

## Repository Layout

```
.
├── cancer_gene_classification.ipynb   # Full analysis + modeling notebook
├── project_report.docx                # Written project report
├── requirements.txt                   # Python dependencies
└── README.md
```

## Running the Notebook

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/cancer-gene-expression-classification.git
   cd cancer-gene-expression-classification
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Download the dataset from UCI and place `data.csv` and `labels.csv` in a `data/` folder.
4. Open `cancer_gene_classification.ipynb` in Jupyter or Colab. If running locally, update the dataset paths in the notebook (originally pointed to Google Drive).

## Key Takeaways

- Demonstrated that classical ensembles (Random Forest) and deep neural networks both handle ultra-high-dimensional genomic data well, with the ANN edging out at 99.38 % accuracy.
- Showed that even after aggressive dimensionality reduction to 2 PCA components, KMeans recovers cluster structure that mirrors the true cancer subtypes — strong evidence that gene expression patterns carry distinct, class-separable signals.
- Full reproducible workflow from raw CSV to evaluated models, suitable as a template for other multiclass biological classification tasks.
