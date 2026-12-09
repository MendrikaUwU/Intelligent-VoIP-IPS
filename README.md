# Intelligent VoIP Intrusion Prevention System

**An intelligent hybrid machine-learning approach for intrusion prevention in VoIP communications.**

## Overview

This project explores the design of an intelligent Intrusion Prevention System (IPS) for Voice over IP (VoIP) communications.

It combines supervised and unsupervised machine-learning approaches to identify suspicious activity in SIP-based VoIP traffic and support risk-based prevention decisions.

The project was developed as part of a Master's research project in Networks and Telecommunications.

## Research Objectives

- Explore machine-learning approaches for VoIP security.
- Identify suspicious patterns in SIP traffic.
- Combine known-attack classification with anomaly detection.
- Investigate intelligent risk-assessment and intrusion-prevention mechanisms.

## System Architecture

The proposed system combines two complementary machine-learning approaches:

- **Random Forest:** supervised classification of known attack patterns.
- **Isolation Forest:** anomaly detection to identify potentially unusual traffic.

Their outputs contribute to a hybrid risk-assessment mechanism supporting three possible decisions:

| Decision | Description |
|---|---|
| PASS | Allow the traffic |
| ALERT | Flag suspicious activity for further attention |
| DROP | Block traffic assessed as highly threatening |

*This section presents a high-level conceptual overview. Internal implementation details and model configurations are intentionally withheld.*

## Experimental Results

The final experimental evaluation of the hybrid model achieved:

- **Recall:** 100%
- **False Positive Rate:** 10.53%
- **False Positives:** 8
- **False Negatives:** 0

These results reflect the experimental conditions of the research and should not be interpreted as a guarantee of performance in real-world production environments.

## Technologies and Tools

- Python
- Scikit-learn
- Scapy
- SIP / VoIP
- Asterisk
- Jupyter Notebook
- Network traffic analysis

## Research Context

**Academic level:** Master's Degree in Networks and Telecommunications

**Official research title:**

*Conception et Réalisation d'un système de prévention d'intrusion intelligent pour la sécurisation des communications VoIP.*

**English translation:**

*Design and Implementation of an Intelligent Intrusion Prevention System for Securing VoIP Communications.*

**Research status:** Completed and defended in **September 10, 2026**.

## Scope and Limitations

This repository serves as a professional and technical presentation of the research project.

It does not provide the complete source code, trained models, datasets, packet captures, notebooks, or internal implementation details.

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
