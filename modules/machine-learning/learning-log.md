---
title: Machine Learning — Learning Log
permalink: /modules/machine-learning/learning-log/
---

# Machine Learning — Learning log

[Module overview]({{ '/modules/machine-learning/' | relative_url }})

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
