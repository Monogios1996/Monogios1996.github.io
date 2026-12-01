---
title: "Unit 7 — Perceptrons and Neural Networks"
permalink: /modules/machine-learning/activities/unit-07-perceptron-neural-networks/
description: Three executed notebook exercises covering a simple perceptron, the AND operator and a multilayer perceptron with sigmoid activation.
---

# ML-04 — Unit 7: Perceptrons and Neural Networks

**Module:** Machine Learning · **Unit:** 7 · **Evidence type:** e-Portfolio formative activity · **Recorded in portfolio:** 1 December 2026

[Machine Learning overview]({{ '/modules/machine-learning/' | relative_url }}) · [Artefact register]({{ '/modules/machine-learning/artefacts/' | relative_url }})

## Aim and evidence

The activity asks for three university-supplied Python exercises to be run **in sequence** using Jupyter Notebook: (1) a simple perceptron, (2) a perceptron representing the AND operator, and (3) a multilayer perceptron using the sigmoid activation function. The three uploaded notebooks contain **106 executed code cells in total (14 + 22 + 70)**, saved outputs, and no recorded cell errors. This verifies the saved notebook state, **not an independent rerun** in the Essex Software Hub environment.

| Exercise | Complete notebook with results | Colab option |
|---|---|---|
| 1 — Simple perceptron | [View executed notebook on GitHub](https://github.com/Monogios1996/Monogios1996.github.io/blob/main/modules/machine-learning/evidence/unit-07/Unit_7_Exercise_1_Simple_Perceptron_Completed.ipynb) | [Open in Colab](https://colab.research.google.com/github/Monogios1996/Monogios1996.github.io/blob/main/modules/machine-learning/evidence/unit-07/Unit_7_Exercise_1_Simple_Perceptron_Completed.ipynb) |
| 2 — Perceptron and AND | [View executed notebook on GitHub](https://github.com/Monogios1996/Monogios1996.github.io/blob/main/modules/machine-learning/evidence/unit-07/Unit_7_Exercise_2_Perceptron_AND_Completed.ipynb) | [Open in Colab](https://colab.research.google.com/github/Monogios1996/Monogios1996.github.io/blob/main/modules/machine-learning/evidence/unit-07/Unit_7_Exercise_2_Perceptron_AND_Completed.ipynb) |
| 3 — Multilayer perceptron and sigmoid | [View executed notebook on GitHub](https://github.com/Monogios1996/Monogios1996.github.io/blob/main/modules/machine-learning/evidence/unit-07/Unit_7_Exercise_3_Multilayer_Perceptron_Completed.ipynb) | [Open in Colab](https://colab.research.google.com/github/Monogios1996/Monogios1996.github.io/blob/main/modules/machine-learning/evidence/unit-07/Unit_7_Exercise_3_Multilayer_Perceptron_Completed.ipynb) |

**Source and provenance:** The course notebooks retain original teaching content credited to the named academic authors in the files (including Dr Mike Lakoju in Exercises 1 and 2). The uploaded completed versions include additional experiments, validations and reflections developed with AI assistance. They should not be represented as independently authored teaching materials.

## Exercise 1 — Simple perceptron

A NumPy dot product produces a weighted sum, followed by a step function with threshold **1**. The first example used inputs **(45, 25)** with weights **(0.7, 0.1)**: weighted sum **34**, output **1**. Changing the first weight to **−0.7** produced **−29**, output **0**.

Additional recorded experiments changed the inputs and weights:

| Inputs | Weights | Weighted sum | Step output |
|---|---|---:|---:|
| (10, 5) | (0.2, 0.1) | 2.5 | 1 |
| (2, 1) | (0.2, 0.1) | 0.5 | 0 |
| (2, 2) | (0.4, 0.1) | 1.0 | 1 |

**Interpretation:** Inputs, weights and decision thresholds determine the binary output. **This exercise does not train a perceptron**: the weights are selected manually, so it only illustrates the forward calculation and activation rule.

## Exercise 2 — The AND operator

The second notebook trains a single perceptron on the four cases of the Boolean AND truth table. It begins with weights **(0, 0)**, learning rate **0.1** and step threshold **1**. Its saved training run reaches weights **(0.5, 0.5)**.

| Input | Target AND | Trained prediction |
|---|---:|---:|
| (0, 0) | 0 | 0 |
| (0, 1) | 0 | 0 |
| (1, 0) | 0 | 0 |
| (1, 1) | 1 | 1 |

**Recorded training-set accuracy:** **100% (4/4 cases)**. Unlike the manually weighted first exercise, the second shows how a learning rule changes weights until the training truth table is reproduced. However, the supplied update rule uses absolute error rather than signed error, so it cannot make all necessary corrective updates on arbitrary datasets; the training loop also has no maximum epoch safeguard. Four correct Boolean cases do **not** establish generalisation to independent data.

## Exercise 3 — Multilayer perceptron, sigmoid and XOR

The third notebook builds a **2–3–1 network** (two inputs, three hidden neurons and one output) and works through the sigmoid function and backpropagation. It uses a fixed random seed **42**, learning rate **0.6** and **400,000 training epochs** in its final recorded run.

The sigmoid maps input sums to values between 0 and 1:

\[
\sigma(z) = \frac{1}{1+e^{-z}}
\]

The saved verification results are:

| XOR input | Target | Sigmoid prediction | Binary prediction |
|---|---:|---:|---:|
| (0, 0) | 0 | 0.00443324 | 0 |
| (0, 1) | 1 | 0.99312188 | 1 |
| (1, 0) | 1 | 0.99420899 | 1 |
| (1, 1) | 0 | 0.00550547 | 0 |

**Recorded training-set classification accuracy:** **100% (4/4)**, with final **mean absolute error 0.00565196**. The first reported error is approximately **0.500357**. The notebook contains saved error plots and additional checks of sigmoid behaviour.

**Interpretation:** A single linear-threshold perceptron can represent AND but not XOR. The multilayer architecture introduces nonlinear hidden representations that can fit XOR. This notebook is a demonstration rather than evidence of robust performance on an unseen dataset. It uses no explicit bias terms, and 400,000 training epochs is a costly teaching setup rather than a demonstrated efficient approach.

## Critical discussion and learning

Across the three notebooks, the exercise progresses from **manually chosen weights** to **weight updates on linearly separable data** and finally **nonlinear representation through a hidden layer**. The key distinction is between implementing the computation, fitting the four training records and evaluating performance beyond those records. The supplied AND and XOR truth tables are complete synthetic domains for their logical functions; nevertheless, their perfect training fit is not evidence that the architectures will perform well on noisy, imbalanced or real-world datasets.

The results also highlight methodological choices that matter for larger datasets: activation functions, random initialisation, learning rate, training duration, bias terms, convergence monitoring and independent validation. A sigmoid output is **not automatically a calibrated probability**. In a professional application, dataset quality, class balance, fairness and interpretability would also require attention before relying on predictions.

**Learning outcome supported:** **LO2 — Understand the applicability and challenges associated with different datasets for the use of machine learning algorithms.** The Boolean truth tables are deliberately tiny teaching examples and not substitutes for realistic dataset evaluation. This work also provides introductory supporting evidence for LO3, without claiming external validity or a deployed solution.

## Integrity and scope

The files were supplied as completed notebooks from an earlier ChatGPT-assisted study session. The notebook outputs were **inspected**, not independently rerun during the portfolio upload. The HTML result exports supplied alongside them are alternative presentations of the same executed notebooks, not additional exercises. No tutor mark or formal submission is claimed.

[Unit 7 evidence tracker]({{ '/modules/machine-learning/unit-evidence/' | relative_url }}) · [Learning outcomes]({{ '/modules/machine-learning/learning-outcomes/' | relative_url }}) · [Learning log]({{ '/modules/machine-learning/learning-log/' | relative_url }})
