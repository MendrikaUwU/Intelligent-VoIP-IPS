# Intelligent VoIP Intrusion Prevention System (IPS)

**An intelligent hybrid machine-learning approach for securing SIP-based VoIP communications.**

## Overview

This project presents the design and implementation of an intelligent Intrusion Prevention System (IPS) for Voice over IP (VoIP) communications.

It combines supervised classification and unsupervised anomaly detection to identify suspicious activity in SIP-based VoIP traffic and support risk-based prevention decisions.

The system was developed as part of a Master's research project in Networks and Telecommunications.

## Experimental Workflow

![Intelligent VoIP IPS - Experimental Workflow](docs/assets/figures/ips_experimental_workflow.png)

*High-level overview of the proposed hybrid IPS, from VoIP traffic collection and feature extraction to machine-learning analysis and prevention decisions.*

## Research Objectives

- Explore machine-learning approaches for VoIP security.
- Identify suspicious patterns in SIP traffic.
- Combine known-attack classification with anomaly detection.
- Investigate intelligent risk-assessment and intrusion-prevention mechanisms.

## System Architecture

The proposed system combines two complementary machine-learning approaches:

- **Random Forest:** supervised classification based on learned traffic patterns.
- **Isolation Forest:** unsupervised anomaly detection for potentially unusual traffic patterns.

Their outputs contribute to a hybrid risk-assessment mechanism supporting three possible decisions:

| Decision | Description |
|---|---|
| PASS | Allow legitimate traffic |
| ALERT | Flag suspicious activity for further attention |
| DROP | Block traffic assessed as malicious |

The architecture and methodology are documented at a high level. Internal implementation details and model configurations are intentionally withheld.

## Experimental Approach

The research was conducted in two successive phases.

### Phase 1 — Synthetic Data Development

A synthetic dataset containing **6,500 samples** was used to establish the initial system design, develop the machine-learning models, and build the hybrid detection approach.

### Phase 2 — Real-World Data Validation

The developed system was subsequently evaluated using **640 real traffic samples** to assess its detection performance under real-data conditions.

Both datasets followed the same 60/20/20 training, validation, and testing split.

For detailed results, see [Experimental Results](docs/results.md).

## Key Experimental Results

### Synthetic Dataset

The Hybrid v7 model achieved:

- Accuracy: **98.92%**
- True Negatives: 396
- False Positives: 4
- False Negatives: 10
- True Positives: 890

### Real Dataset

On the real-data test subset, the Hybrid v7 model achieved:

- Accuracy: **93.8%**
- Recall: **100%**
- False Positives: 8
- False Negatives: 0

These results correspond to the evaluated test subsets and should not be interpreted as a guarantee of performance in production environments.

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

**Research status:** Completed and defended in 2026.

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
