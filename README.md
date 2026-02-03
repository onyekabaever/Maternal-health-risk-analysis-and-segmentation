# Maternal Health Risk Analysis and Segmentation

This workspace contains Jupyter notebooks that explore maternal health risk factors and build **risk segments** using clustering. The main notebook combines EDA, feature engineering, preprocessing, and K-Means (including a **custom clinically-weighted distance metric**) to compare clustering quality and produce interpretable clusters.

## Contents

- **Main notebook:** `Maternal Risk Analysis.ipynb`
- **Dataset:** `data/Maternal Health Risk Data Set.csv`

## Dataset

The dataset includes the following fields (risk factors):

- `Age`
- `SystolicBP`
- `DiastolicBP`
- `BS` (blood sugar)
- `BodyTemp`
- `HeartRate`
- `RiskLevel` (target label provided in the dataset)

## Analysis workflow (what the notebooks do)

Typical steps covered in the analysis:

1. Load and inspect the dataset (shape, schema, summary stats)
2. Exploratory Data Analysis (boxplots by `RiskLevel`, correlation heatmap, pairplot)
3. Feature engineering (e.g., `BP_Ratio`, `BP_Diff`, `Temp_Heart_Ratio`)
4. Select clinically-relevant features for clustering (e.g., BP + BS + vitals)
5. Preprocess features with `PowerTransformer(method='yeo-johnson')` + `StandardScaler`
6. Segment with K-Means and compare distance metrics (Euclidean/Manhattan/Cosine vs custom health metric)
7. Evaluate and visualize results (silhouette score, cluster→risk mapping, accuracy, confusion matrix, PCA plots)

## Key methods used

- **Preprocessing pipeline:** `PowerTransformer` (Yeo–Johnson) → `StandardScaler`
- **Clustering:** K-Means (`sklearn.cluster.KMeans`) and a custom K-Means implementation that supports a custom distance function
- **Custom distance metric:** `MaternalHealthDistance` (weights + threshold-aware penalties for clinically meaningful ranges)
- **Evaluation:** silhouette score, cluster-to-label mapping via majority class, accuracy, confusion matrix
- **Visualization:** seaborn/matplotlib + PCA for 2D projections

## Setup

### Option A — Run locally (recommended for VS Code)

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

3. Open a notebook in VS Code and run cells.

### Option B — Run in Google Colab

The main notebook contains Colab-specific code to mount Google Drive. If you run in Colab, upload the project (or at least the CSV) to Drive and update the path as needed.

## Important: Colab vs local path differences

In `Final Maternal Risk Analysis-Everistus Onyekaba.ipynb`, the dataset is currently loaded from a Google Drive path (Colab), e.g.:

```python
data = pd.read_csv("/content/drive/MyDrive/Assessment/Applied AI/data/Maternal Health Risk Data Set.csv")
```

If you’re running locally from this repository/workspace, change it to the relative path:

```python
data = pd.read_csv("data/Maternal Health Risk Data Set.csv")
```

If you are running locally, you can also **remove/comment out** the Colab-only section:

```python
from google.colab import drive
drive.mount('/content/drive')
```

## Reproducibility notes

- If you re-run clustering, results can vary depending on initialization; set `random_state` in clustering algorithms (e.g., `KMeans(random_state=42)`) for repeatability.
- Some cells may rely on plots/outputs already stored in the notebook; re-running from top ensures outputs match your environment.

## Outputs you should expect

- EDA plots (feature vs `RiskLevel`, correlation heatmap, pairplot)
- Distance-metric comparison table (silhouette + accuracy)
- Final clustering accuracy and confusion matrix
- Visualizations of clustering results (including PCA 2D views)


