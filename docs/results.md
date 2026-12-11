# Experimental Results

This document presents the experimental evaluation of the proposed Intelligent VoIP Intrusion Prevention System (IPS).

The evaluation was conducted in two successive phases: initial development using synthetic data and subsequent validation using real traffic data.

Both datasets followed a 60/20/20 split for training, validation, and testing.

---

## 1. Synthetic Dataset — Initial Development

### 1.1 Dataset Description

The initial development phase used a synthetic dataset containing **6,500 samples**.

This dataset was designed to establish the system's initial architecture, develop the machine-learning models, and evaluate the hybrid detection approach.

The dataset included four traffic categories:

- Normal
- Known attacks
- Novel attacks (Zero-Day)
- Suspicious traffic

### 1.2 Dataset Split

The dataset was divided into three subsets:

| Subset | Proportion | Number of samples |
|---|---:|---:|
| Training | 60% | 3,900 |
| Validation | 20% | 1,300 |
| Testing | 20% | 1,300 |
| **Total** | **100%** | **6,500** |

### 1.3 Experimental Results

The following figure presents the results obtained during the synthetic-data evaluation, including feature distributions, ROC curves, the confusion matrix, and Random Forest feature importance.

![Hybrid v7 - Synthetic Dataset Results](assets/figures/synthetic_dataset_results.png)

*Experimental evaluation of Hybrid v7 using synthetic data.*

### 1.4 Hybrid Model Performance

The Hybrid v7 model achieved an accuracy of **98.92%** on the 1,300-sample test subset.

Its confusion matrix reported the following results:

| Metric | Number of samples |
|---|---:|
| True Negatives | 396 |
| False Positives | 4 |
| False Negatives | 10 |
| True Positives | 890 |
| **Total** | **1,300** |

These results indicate strong classification performance during the initial development phase.

---

## 2. Real Dataset — Experimental Validation

### 2.1 Dataset Description

Following the initial development phase, the system was evaluated using a dataset containing **640 real traffic samples**.

This phase aimed to assess the behavior of the developed system using real VoIP traffic rather than relying exclusively on synthetic data.

### 2.2 Dataset Split

The real dataset followed the same 60/20/20 split:

| Subset | Proportion | Number of samples |
|---|---:|---:|
| Training | 60% | 384 |
| Validation | 20% | 128 |
| Testing | 20% | 128 |
| **Total** | **100%** | **640** |

### 2.3 Experimental Results

The following figure presents the comparison between Random Forest, Isolation Forest, and the final Hybrid v7 model.

![Hybrid v7 - Real Dataset Results](assets/figures/graphique%20v7.png)

*Experimental evaluation of the models using real traffic data.*

### 2.4 Model Comparison

The following accuracy values were obtained on the real-data test subset:

| Metric | Random Forest | Isolation Forest | Hybrid v7 |
|---|---:|---:|---:|
| Accuracy | 97.7% | 40.6% | 93.8% |
| Recall | 94.23% | 100% | 100% |
| False Positives | 0 | 76 | 8 |
| False Negatives | 3 | 0 | 0 |

The Hybrid v7 model correctly identified all 52 attack samples in the test subset, while producing 8 false positives.

Random Forest achieved higher overall accuracy, whereas the hybrid approach maintained complete attack detection while substantially reducing false positives compared with Isolation Forest.

### 2.5 Hybrid Model Confusion Matrix

The Hybrid v7 confusion matrix on the real-data test subset is:

| Actual / Predicted | Normal | Attack |
|---|---:|---:|
| Normal | 68 | 8 |
| Attack | 0 | 52 |

The results correspond to:

- 68 correctly classified normal samples.
- 8 normal samples incorrectly classified as attacks.
- 52 correctly identified attack samples.
- 0 missed attack samples.

---

## 3. Overall Experimental Assessment

The experimental work was conducted in two complementary phases.

The synthetic dataset supported the initial development and evaluation of the machine-learning architecture, while the real dataset provided a subsequent validation stage using actual traffic samples.

The results demonstrate the potential of combining supervised classification and unsupervised anomaly detection for SIP-based VoIP intrusion prevention.

However, these findings remain limited to the evaluated datasets and experimental conditions. Further testing under larger and more diverse real-world traffic conditions would be necessary before considering production deployment.

---

## 4. Scope of Published Results

This repository provides a high-level presentation of the experimental approach and its main findings.

The original datasets, packet captures, complete source code, trained models, internal model configurations, and sensitive implementation details are not included in this public repository.
