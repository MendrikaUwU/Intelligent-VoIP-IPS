# Methodology

## 1. Research Approach

The project follows an experimental approach to designing and evaluating an intelligent Intrusion Prevention System (IPS) for SIP-based VoIP communications.

The methodology combines supervised machine learning and unsupervised anomaly detection to improve the identification of potentially malicious network activity.

## 2. Data Preparation

A dataset representing SIP-based VoIP traffic was prepared to support model development and evaluation.

The data preparation process included:
- Traffic characterization
- Feature selection
- Data preprocessing
- Dataset partitioning for training, validation, and testing

## 3. Feature Engineering

Selected traffic characteristics were used to represent SIP communication behavior.

The feature selection process focused on identifying relevant indicators that could help distinguish legitimate traffic from suspicious or malicious activity.

## 4. Machine Learning Approach

Two complementary machine learning techniques were considered:

- **Random Forest:** used for supervised classification and recognition of previously characterized attack patterns.
- **Isolation Forest:** used for unsupervised anomaly detection to identify potentially unusual traffic behavior.

## 5. Hybrid Assessment

The outputs of both models are combined through a hybrid assessment mechanism.

This approach aims to benefit from supervised classification while incorporating anomaly detection capabilities to improve the identification of potentially unknown threats.

## 6. Prevention Strategy

The system uses a risk-based decision mechanism to classify traffic into three possible outcomes:

- **PASS:** traffic is considered acceptable.
- **ALERT:** traffic requires further attention.
- **DROP:** traffic is considered sufficiently threatening to be blocked.

The prevention strategy is designed to avoid blocking legitimate traffic unnecessarily.

## 7. Evaluation

The system was evaluated using experimental data and performance indicators related to:

- Detection performance
- Recall
- False Positive Rate (FPR)
- Ability to identify previously characterized and potentially unknown threats

## 8. Scope of Disclosure

This document presents the general methodology only.

Detailed feature configurations, mathematical formulations, model parameters, internal thresholds, training procedures, and implementation code are intentionally not disclosed.
