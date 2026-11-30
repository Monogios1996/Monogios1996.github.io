---
title: "Unit 5 — Jaccard Distance and Dissimilarity"
permalink: /modules/machine-learning/activities/unit-05-jaccard-distance/
description: Worked calculation and critical interpretation of Jaccard distance for three example records.
---

# ML-02 — Unit 5: Jaccard distance / dissimilarity

**Module:** Machine Learning · **Unit:** 5 · **Evidence type:** e-Portfolio calculation exercise · **Added to portfolio:** 30 November 2026

[Machine Learning overview]({{ '/modules/machine-learning/' | relative_url }}) · [Artefact register]({{ '/modules/machine-learning/artefacts/' | relative_url }})

## Task and supplied data

The module activity provides the following *illustrative pathological test results* and asks for Jaccard distances between Jack and Mary, Jack and Jim, and Jim and Mary.

| Name | Gender | Fever | Cough | Test-1 | Test-2 | Test-3 | Test-4 |
|---|---|---|---|---|---|---|---|
| Jack | M | Y | N | P | N | N | A |
| Mary | F | Y | N | P | A | P | N |
| Jim | M | Y | P | N | N | N | A |

Following the module's **Hints and Solution**, map **Y (yes)** and **P (positive)** to **1**, and **N (no/negative)** and **A (as coded by the activity)** to **0**. **Gender is a symmetric categorical variable**, not part of this asymmetric binary Jaccard calculation, so it is excluded from the six-feature comparison.

| Name | Fever | Cough | Test-1 | Test-2 | Test-3 | Test-4 |
|---|---:|---:|---:|---:|---:|---:|
| Jack | 1 | 0 | 1 | 0 | 0 | 0 |
| Mary | 1 | 0 | 1 | 0 | 1 | 0 |
| Jim | 1 | 1 | 0 | 0 | 0 | 0 |

## Method

For two binary records, let:

- **f₁₁:** features where both values are **1**;
- **f₁₀:** features where the first record is **1** and the second is **0**;
- **f₀₁:** features where the first record is **0** and the second is **1**.

The *Jaccard distance* is:

\[
d_J(A,B) = \frac{f_{10}+f_{01}}{f_{11}+f_{10}+f_{01}} = 1 - \frac{f_{11}}{f_{11}+f_{10}+f_{01}}
\]

Pairs of shared zeros (**f₀₀**) are omitted because this version of Jaccard compares the presence of positive features, not matching absences. **Distance** is not the same as **similarity**: a distance of 0 means matching sets of positive features, while 1 means they share no positive features.

## Worked calculations

| Pair | f₁₁ (shared ones) | f₁₀ | f₀₁ | Calculation | Jaccard distance |
|---|---|---|---|---|---:|
| **Jack – Mary** | 2: fever, Test-1 | 0 | 1: Mary's Test-3 | (0 + 1) / (2 + 0 + 1) = 1/3 | **0.33** |
| **Jack – Jim** | 1: fever | 1: Jack's Test-1 | 1: Jim's cough | (1 + 1) / (1 + 1 + 1) = 2/3 | **0.67** |
| **Jim – Mary** | 1: fever | 1: Jim's cough | 2: Mary's Test-1 and Test-3 | (1 + 2) / (1 + 1 + 2) = 3/4 | **0.75** |

These results agree with the **0.33, 0.67 and 0.75** values provided in the module's Hints and Solution.

## Interpretation and limitations

Of the three pairs, **Jack and Mary are closest under this specific coding**, while **Jim and Mary are most dissimilar**. That is a statement about *these six binary features under the exercise's rules*, **not** about medical risk, diagnosis or patient similarity in general.

The choice of representation matters. In this example, **fever is present in all three records**, which reduces each calculated distance; common absent findings do not contribute at all. The exercise also combines “N” and “A” into zero as instructed. In genuine clinical data, it would be necessary to establish what “A” represents and whether equating it with a negative result is appropriate. Different tests may carry different clinical significance, while an unweighted Jaccard calculation treats all included features equally. Gender is ignored here because the supplied example separates symmetric and asymmetric variables; a different mixed-data analysis would require an appropriately justified method.

### Professional and ethical implications

Computing a distance correctly does not establish that the chosen encoding or measure is clinically appropriate. Before using comparable patient data in a real machine-learning application, practitioners would need to assess data provenance, missing-value meanings, confidentiality, potential group bias and whether the intended use is justified. The calculation illustrates feature representation and data suitability; **it does not validate any medical decision**.

## Evidence and attribution

- **Source:** University of Essex Online, Machine Learning, **Unit 5: “e-Portfolio Activity: Jaccard Distance/Dissimilarity Calculations”**, and accompanying **“Hints and Solution”** (screenshots and table supplied for this portfolio entry).
- **Worked explanation:** Prepared with AI assistance from the supplied data and checked against the university's posted answers. This entry does not claim an independent original student submission, grading or tutor feedback.
- **Learning outcomes:** LO2 (dataset representation and suitability); LO1 (ethical and professional limits of interpreting medical data).

[Unit coverage]({{ '/modules/machine-learning/unit-evidence/' | relative_url }}) · [Learning outcomes]({{ '/modules/machine-learning/learning-outcomes/' | relative_url }})
