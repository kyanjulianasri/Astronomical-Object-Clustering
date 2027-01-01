
# Astronomical Object Clustering Using K-Means

## Project Overview

This project explores the application of unsupervised machine learning to identify patterns among astronomical objects, including stars, galaxies and quasars (QSOs).

Using Python, we analysed 9,985 astronomical observations and applied K-Means clustering to investigate how photometric characteristics and redshift measurements can distinguish different astronomical object types.

## Objectives

- Explore patterns and relationships within astronomical data.
- Perform data preprocessing and feature engineering to improve clustering performance.
- Apply and optimise K-Means clustering using different feature combinations.
- Evaluate clustering results against known astronomical classifications.

## Tools and Technologies

- **Language:** Python
- **Libraries:** pandas, NumPy, matplotlib, scikit-learn
- **Techniques:** Data Cleaning, Exploratory Data Analysis (EDA), Feature Engineering, Data Visualisation, Feature Scaling, K-Means Clustering, Unsupervised Learning

## Methodology

**1. Data Cleaning and Preprocessing**
- Removed 15 observations containing invalid measurements, retaining 9,985 observations.
- Excluded positional variables that were less relevant to photometric clustering.

**2. Exploratory Data Analysis**
- Examined photometric magnitudes and redshift distributions.
- Visualised feature distributions using histograms and scatter plots.
- Investigated relationships between astronomical object categories.

**3. Feature Engineering**
- Created four colour indices: u-g, g-r, r-i and i-z.
- Applied a signed logarithmic transformation to redshift to reduce skewness.
- Standardised selected features to prevent differences in scale from dominating clustering.

**4. K-Means Clustering**
- Used the elbow method to select the number of clusters (K = 4).
- Experimented with different feature combinations.
- Refined the clustering model using selected colour indices and transformed redshift.

**5. Model Evaluation**
- Mapped clusters to known astronomical classes using majority voting.
- Compared clustering accuracy across different model configurations.

## Results

| Metric | Result |
|---|---:|
| Initial Clustering Accuracy | 88.32% |
| Final Clustering Accuracy | **89.39%** |
| Improvement | +1.07 percentage points |
| QSO-Dominated Cluster Purity | ~97.5% |

The final model achieved **89.39% majority-mapped clustering accuracy**, demonstrating improved separation of certain astronomical populations after incorporating transformed redshift.

## Key Findings

- Photometric colour indices provided useful information for distinguishing astronomical objects.
- Incorporating transformed redshift improved the identification of a distinct QSO population.
- K-Means clustering struggled to distinguish stars from galaxies due to overlapping characteristics and class imbalance.
- Feature engineering and standardisation were important for improving clustering performance.

## Limitations

- The dataset was highly imbalanced, with galaxies representing the majority of observations.
- K-Means relies on distance-based clustering and may struggle with overlapping or non-spherical clusters.
- Majority-mapped clustering accuracy does not necessarily reflect performance across all astronomical classes.

## How to Run

1. Install Python and the required libraries:

   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```

2. Place `Code.ipynb` and `star-galaxy-quasar.csv` in the same project folder.
3. Open `Code.ipynb` using Jupyter Notebook or JupyterLab.
4. Check that the dataset file path in the notebook matches `star-galaxy-quasar.csv`.
5. Run the notebook cells sequentially to reproduce the analysis.

## Project Files

- `Code.ipynb` — Python notebook containing data preprocessing, visualisation, feature engineering and K-Means clustering.
- `star-galaxy-quasar.csv` — Astronomical observations dataset.
- `Report.pdf` — Detailed project methodology, results and discussion.

