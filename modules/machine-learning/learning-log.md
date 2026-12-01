---
title: Machine Learning — Learning Log
permalink: /modules/machine-learning/learning-log/
---

# Machine Learning — Learning log

[Module overview]({{ '/modules/machine-learning/' | relative_url }})

## 1 December 2026 · Unit 7 perceptron neural-network activity

**Evidence:** [ML-04 — Unit 7 perceptron neural-network exercises]({{ '/modules/machine-learning/activities/unit-07-perceptron-neural-networks/' | relative_url }})

### Work and saved results

Three supplied Jupyter exercises were completed and saved: a simple weighted perceptron using a dot product and step activation, perceptron training for the AND operator, and a 2–3–1 multilayer network using sigmoid activation and backpropagation for XOR. The manually selected weights in Exercise 1 changed the binary output as expected. The AND perceptron reached weights (0.5, 0.5) and 4/4 correct truth-table predictions; the multilayer network also produced all four correct XOR outputs with training mean absolute error **0.00565196** after 400,000 epochs.

### Analysis and limitations

The exercise distinguishes **manual weights**, **training a linear separator**, and **learning a nonlinear function**. The AND teaching update rule is asymmetric and the training loop unbounded. XOR learning required a hidden layer in the supplied architecture, but the four observed data points provide no independent generalisation test. The learning schedule is computationally substantial and sigmoid outputs should not be assumed calibrated probabilities.

**Evidence status:** The notebooks retain executed outputs from a prior ChatGPT-assisted study session. Results and code were inspected, not independently rerun during portfolio upload.

---

## 1 December 2026 · Unit 6 K-means clustering (independent practice)

**Evidence:** [ML-03 — K-means clustering (Iris, Wine and WeatherAUS)]({{ '/modules/machine-learning/activities/unit-06-k-means-clustering/' | relative_url }}) — executed notebook with outputs.

### Work and findings

The supplementary notebook examined Iris, Wine and WeatherAUS, comparing K-means over K=2–6 and evaluating inertia and silhouette; Iris and Wine were also compared to known class labels using adjusted Rand index. At K=3 Iris reached ARI 0.6201 and 83.33% optimally matched agreement, while Wine reached ARI 0.8975 and 96.63% agreement. WeatherAUS attained its highest sampled silhouette of 0.2218 at K=2, indicating relatively weak separation.

### Critical considerations

Numeric variables were imputed and standardised; class labels were not used for fitting. The WeatherAUS results reflect descriptive groupings rather than rain prediction, and silhouette was assessed using a sample. The clustering results depend on preprocessing, K, feature choice and distance assumptions; a high class agreement or declining inertia alone is not proof of useful group structure.

**Evidence status:** This was completed as AI-assisted independent supplementary practice. It does **not** establish seminar participation or completion of the Unit 6 assessed project. Original CSV inputs are not included with the published notebook.

---

## 30 November 2026 · Unit 5 Jaccard distance exercise

**Evidence:** [ML-02 — Jaccard distance / dissimilarity]({{ '/modules/machine-learning/activities/unit-05-jaccard-distance/' | relative_url }})

### Exercise and calculation

Used the Unit 5 table for three illustrative individuals. Fever, cough and four test variables were converted to asymmetric binary features (Y/P = 1; N/A = 0), while gender was excluded. The worked pairwise Jaccard distances were **0.33 (Jack–Mary), 0.67 (Jack–Jim), and 0.75 (Jim–Mary)**, matching the module's answer key.

### Critical interpretation

Jaccard distance ignores joint absence of the selected features: that makes it useful where shared positive features matter more than shared negatives, but its results depend on the encoding and feature selection. Conflating coded absence with a negative test or assuming equal clinical relevance would be unsafe in a real healthcare dataset. The exercise demonstrates calculation and thoughtful interpretation, not a validated clinical application.

**Evidence provenance:** Coursework question and supplied answer key; worked explanation added with AI assistance rather than an independently submitted student solution.

[View Unit 5 evidence]({{ '/modules/machine-learning/activities/unit-05-jaccard-distance/' | relative_url }})

---

## 5 November 2026 · Unit 3 practical activity

**Evidence:** [ML-01 — Correlation and regression]({{ '/modules/machine-learning/activities/unit-03-correlation-regression/' | relative_url }})

### Work recorded

Four teaching notebooks were corrected, extended and executed. The experiments varied noise, measurement scale, individual observations, predictors and polynomial degree. The saved evidence contains comparison tables, plotted results and an account of the execution method.

### Findings

- Pearson r fell from 0.8876 to 0.3737 when noise increased; rescaling y changed covariance but not r.
- A symmetric squared relationship produced r close to zero, demonstrating the limits of a linear association measure.
- Changing one observation reversed the simple-regression slope from −1.7513 to +1.5703.
- Adding weight to engine volume did not improve held-out RMSE in the small automotive split.
- A degree-10 polynomial slightly improved held-out interpolation error but extrapolated implausibly at x = 25.

### Interpretation

The results support evaluating the relationship between a model and its dataset rather than treating a high score as sufficient evidence. Coefficients, training fit, held-out performance and extrapolation answer different questions. Small datasets and a single split limit the strength of any conclusion.

### Next steps

Repeat the experiments with a second seed, add residual plots, and compare repeated validation results. A future forecasting exercise should use a chronological split and observations across multiple days. These are development actions, not experiments claimed as completed in this entry.

[Skills and development]({{ '/modules/machine-learning/skills-development/' | relative_url }})
