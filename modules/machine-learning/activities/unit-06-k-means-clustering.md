---
title: "Unit 6 — K-Means Clustering: Iris, Wine and WeatherAUS"
permalink: /modules/machine-learning/activities/unit-06-k-means-clustering/
description: Supplementary independent K-means clustering practical with an executed Jupyter notebook and critical evaluation.
---

# ML-03 — Unit 6: K-Means clustering

**Module:** Machine Learning · **Unit:** 6 · **Activity type:** Supplementary independent formative work, **not seminar attendance** · **Added:** 1 December 2026

[Machine Learning overview]({{ '/modules/machine-learning/' | relative_url }}) · [Artefact register]({{ '/modules/machine-learning/artefacts/' | relative_url }})

## Evidence file

- **[View the complete executed Jupyter notebook on GitHub](https://github.com/Monogios1996/Monogios1996.github.io/blob/main/modules/machine-learning/evidence/unit-06/Unit_6_K_Means_Completed.ipynb)** — the code, written interpretation, recorded outputs and figures are retained in the notebook.
- [Open the notebook's raw source]({{ '/modules/machine-learning/evidence/unit-06/Unit_6_K_Means_Completed.ipynb' | relative_url }}) · [Open in Google Colab](https://colab.research.google.com/github/Monogios1996/Monogios1996.github.io/blob/main/modules/machine-learning/evidence/unit-06/Unit_6_K_Means_Completed.ipynb)

**Reproduction requirement:** This notebook expects three original university datasets with the names `Unit06 iris.csv`, `Unit06 wine.csv` and `Unit06 weatherAUS.csv`. The CSV files are **not included in this repository entry**. The notebook contains saved output from prior execution, but running it again requires supplying the original CSVs in a compatible environment.

## Purpose

This supplementary practical explores **K-means clustering**, an unsupervised algorithm that iteratively assigns records to the closest centroid and recomputes centroid locations. The notebook examines the effect of feature standardisation, missing-data handling and cluster-number choice. It fits K-means with a fixed seed and compares **K = 2–6** using inertia and silhouette scores, plus external class agreement for Iris and Wine. Principal component analysis (PCA) is used for **visualisation**, not for model fitting.

The notebook was prepared with AI assistance as independent practice from the Unit 6 seminar materials. **No attendance or assessed seminar contribution is claimed.** The source seminar demonstration referred to a private Windows data path and could not be reproduced unchanged; the completed notebook instead uses the supplied named datasets.

## Results and critical evaluation

| Dataset | Records | Notable results from saved execution | Interpretation |
|---|---:|---|---|
| Iris | 150 | At K=3: silhouette **0.4590**, ARI **0.6201**, matched class agreement **83.33%**; the highest tested silhouette is **0.5802 at K=2** | Three botanical labels do not imply three equally well-separated Euclidean clusters. Setosa is separated, whereas versicolor and virginica overlap. |
| Wine | 178 | At K=3: silhouette **0.2849**, ARI **0.8975**, matched agreement **96.63%**; K=3 has the highest tested silhouette | External class agreement can be strong despite modest internal geometric separation. The PCA projection preserves only **55.4%** of variance. |
| WeatherAUS | 145,460 source records; **145,207 retained** | Highest sampled silhouette is **0.2218 at K=2**, versus **0.2170 at K=3**; cluster sizes **69,007** and **76,200** | K=2 offers a simple descriptive partition of weather conditions, but the low scores indicate substantial overlap; these are **not** predictions of rain. |

### Preprocessing and evaluation choices

- Numerical variables are median-imputed where missing and standardised before K-means so scales such as temperature, pressure and wind speed do not dominate merely through measurement units.
- Iris and Wine class labels are withheld from fitting and used only to assess correspondence afterwards. Adjusted Rand Index (ARI) is invariant to arbitrary cluster-number assignments; directly matching raw cluster IDs to class numbers would be misleading.
- WeatherAUS excludes the rain-outcome categories and uses the available numeric meteorological measurements. Of 145,460 source rows, **253** lacked every chosen measurement and were removed. The saved notebook uses **12 available measurements**; four other candidate measurements were absent from the provided CSV.
- WeatherAUS fits each candidate K on all **145,207 retained rows** but samples up to **3,000** for silhouette evaluation and **5,000** for scatter-plot display. Hence the reported weather silhouette scores are sample estimates, not exhaustive pairwise evaluations.
- Inertia generally falls as K increases, so selecting K solely from the lowest inertia would be invalid. A strong ARI against known labels also does not by itself prove that clusters are useful for a particular operational purpose.

### Limits and professional implications

These are exploratory results, not proof of optimal clustering or model suitability in production. K-means assumes distance-based, centroid-centred groupings and is sensitive to scaling, feature selection, outliers, imputation and initialization. PCA projections can obscure separation or overlap in the original high-dimensional data. Weather clusters may reflect geography, season, or measurement patterns rather than distinct actionable conditions; missingness could also be systematic. Further evaluation would examine cluster stability across seeds, alternatives such as density-based methods, and whether the groupings are interpretable and useful for a specific question.

**Learning outcomes supported:** LO2 (dataset suitability and preprocessing); LO3 (critical ML model selection, risks and evaluation). LO1 is relevant to discussing appropriate interpretation and responsible claims.

## Provenance and status

**Prepared with AI assistance** using the course exercise and datasets. The uploaded notebook contains saved outputs from execution. This entry is **supplementary independent practice**, not a substitute for seminar attendance, the **Unit 6 assessed project proposal**, an independently graded submission, or tutor feedback. The original course datasets are not redistributed here.

[Unit 6 assessed project placeholder]({{ '/modules/machine-learning/unit-06-project/' | relative_url }}) · [Unit coverage]({{ '/modules/machine-learning/unit-evidence/' | relative_url }}) · [Learning outcomes]({{ '/modules/machine-learning/learning-outcomes/' | relative_url }})
