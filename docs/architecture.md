# System Architecture

## 1. Overview

The Intelligent VoIP Intrusion Prevention System (IPS) is designed to assess SIP-based VoIP traffic and identify potentially malicious activity through a hybrid machine-learning approach.

Its architecture combines supervised classification and unsupervised anomaly detection to support intelligent traffic assessment and prevention decisions.

## 2. High-Level Architecture

```text
       VoIP Network Traffic
                |
                v
       Traffic Feature Extraction
                |
                v
       Data Preprocessing
                |
          +-----+-----+
          |           |
          v           v
     Random Forest  Isolation Forest
          |           |
          +-----+-----+
                |
                v
       Hybrid Risk Assessment
                |
                v
       Prevention Decision Engine
                |
          +-----+-----+
          |     |     |
          v     v     v
         PASS  ALERT  DROP
```

## 3. Main Components

### Traffic Feature Extraction

The system analyzes selected characteristics of SIP-based VoIP traffic to identify patterns potentially associated with malicious behavior.

### Supervised Classification

Random Forest is used to classify traffic based on previously learned attack patterns.

### Anomaly Detection

Isolation Forest complements supervised classification by identifying potentially unusual traffic patterns.

### Hybrid Risk Assessment

The outputs of both models are combined to produce a risk assessment that supports the prevention decision process.

### Prevention Decision Engine

The final decision mechanism assigns one of three possible actions:

- **PASS:** Allow the traffic.
- **ALERT:** Flag suspicious activity for attention.
- **DROP:** Block traffic assessed as highly threatening.

## 4. Design Principles

The architecture is based on the following principles:

- Combining complementary machine-learning approaches.
- Assessing both known and potentially unknown attack patterns.
- Supporting risk-based prevention decisions.
- Reducing the impact of false-positive decisions.

## 5. Implementation Scope

This document provides a conceptual overview of the system architecture.

Detailed implementation logic, model configurations, internal thresholds, training procedures, and source code are intentionally excluded from this public repository.
