# Intelligent VoIP Intrusion Prevention System (IPS)

**An intelligent hybrid machine-learning approach for securing SIP-based VoIP communications.**

## Overview

This project presents the design and implementation of an intelligent Intrusion Prevention System (IPS) for Voice over IP (VoIP) communications.

It combines supervised classification and unsupervised anomaly detection to identify suspicious activity in SIP-based VoIP traffic and support risk-based prevention decisions.

The system was developed as part of a Master's research project in Networks and Telecommunications.

## Experimental Workflow

![Intelligent VoIP IPS - Experimental Workflow](docs/assets/figures/ips_workflow.png)

*Overview of the proposed hybrid IPS, from SIP traffic collection and feature extraction to machine-learning analysis and prevention decisions.*

## Research Objectives

- Explore machine-learning approaches for VoIP security.
- Identify suspicious patterns in SIP traffic.
- Combine known-attack classification with anomaly detection.
- Investigate intelligent risk-assessment and intrusion-prevention mechanisms.

## System Architecture

The proposed system combines two complementary machine-learning approaches:

- **Random Forest:** supervised classification of known attack patterns.
- **Isolation Forest:** unsupervised anomaly detection for potentially unusual traffic patterns.

Their outputs contribute to a hybrid risk-assessment mechanism supporting three possible decisions:

| Decision | Description |
|---|---|
| PASS | Allow legitimate traffic |
| ALERT | Flag suspicious activity for further attention |
| DROP | Block traffic assessed as malicious |

The architecture and methodology are documented at a high level. Internal implementation details and model configurations are intentionally withheld.

## Experimental Approach

The experimental work was conducted in two main phases:

### 1. Initial Development

A synthetic dataset containing **6,500 samples** was used to establish the initial system design, develop the machine-learning models, and build the hybrid detection approach.

### 2. Validation with Real Data

The developed system was subsequently evaluated using a dataset containing **640 real traffic samples**.

This validation phase was intended to assess the system's ability to distinguish legitimate traffic from malicious activity under real-data conditions.

## Experimental Results

The final Hybrid v7 model was evaluated on a test subset containing **128 samples**:

- 76 normal traffic samples.
- 52 attack samples.

| Metric | Random Forest | Isolation Forest | Hybrid v7 |
|---|---:|---:|---:|
| Accuracy | 97.7% | 40.6% | 93.8% |
| Recall | 94.23% | 100% | 100% |
| False Positives | 0 | 76 | 8 |
| False Negatives | 3 | 0 | 0 |

The hybrid model achieved **100% recall** on the evaluated test subset, identifying all attack samples, with 8 false positives.

Although Random Forest achieved higher overall accuracy, the hybrid approach combined complete attack detection with substantially fewer false positives than Isolation Forest.

### Detailed Experimental Analysis

![Detailed experimental analysis of Hybrid v7](docs/assets/figures/graphique%20v7.png)

*Feature distributions, ROC curves, confusion matrix, and Random Forest feature importance.*

For further details, see [Experimental Results](docs/results.md).

## Documentation

Explore the different aspects of the research project:

- [System Architecture](docs/architecture.md)
- [Research Methodology](docs/methodology.md)
- [Experimental Results](docs/results.md)
- [Copyright and Usage Restrictions](COPYRIGHT.md)

## Technologies and Tools

- Python
- Scikit-learn
- Scapy
- SIP / VoIP
- Asterisk
- Jupyter Notebook
- Network Traffic Analysis

## Research Context

**Academic level:** Master's Degree in Networks and Telecommunications

**Official research title:**

*Conception et Réalisation d'un système de prévention d'intrusion intelligent pour la sécurisation des communications VoIP.*

**English translation:**

*Design and Implementation of an Intelligent Intrusion Prevention System for Securing VoIP Communications.*

**Research status:** Completed and defended on 10 September 2026.

## Scope and Limitations

This repository serves as a professional and technical presentation of the research project.

It does not provide the complete source code, trained models, datasets, packet captures, notebooks, or sensitive internal implementation details.

The reported results are experimental findings and do not constitute a production deployment or a security certification.

## Copyright & Usage Restrictions

**© 2026 MendrikaUwU. All Rights Reserved.**

This repository contains original research documentation, technical descriptions, architectural materials, and other intellectual contributions.

No general license or permission is granted to reproduce, adapt, redistribute, republish, or commercially exploit the original materials presented here.

The following activities are expressly prohibited without prior written authorization from the author, to the extent permitted by applicable law:

- Plagiarism or presenting the author's original work as one's own.
- Copying or reproducing substantial portions of the original documentation or materials.
- Republishing or distributing modified versions of the author's original materials.
- Using the original materials in academic submissions, publications, or commercial projects without appropriate authorization.

Proper attribution is required when referring to this research. Attribution alone does not constitute permission to reproduce or reuse protected materials.

Viewing this repository for personal learning, research, and professional evaluation does not grant additional reuse rights beyond those provided by applicable law and GitHub's Terms of Service.

For permission requests, please contact the author through LinkedIn.

**No open-source license is granted. All rights reserved.**

## Author

**MendrikaUwU**

Telecommunications & Security | Linux | Network Security | Applied AI
