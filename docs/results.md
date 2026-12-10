# Experimental Results

## 1. Evaluation Context

The Intelligent VoIP Intrusion Prevention System was evaluated using real-world data related to SIP-based VoIP communications.

The evaluation focused on assessing the system's ability to identify malicious traffic while limiting the risk of incorrectly blocking legitimate communications.

## 2. Model Performance

The experimental evaluation produced the following results:

| Model | Recall |
|---|---:|
| Random Forest | 94.23% |
| Hybrid Model | 100% |

The hybrid approach achieved a higher recall than the standalone supervised model in the evaluated dataset.

## 3. False Positive Analysis

The hybrid model produced the following results:

| Metric | Result |
|---|---:|
| False Positive Rate (FPR) | 10.53% |
| False Positives | 8 |
| False Negatives | 0 |

These results indicate that no malicious samples were missed during this evaluation, while some legitimate samples were incorrectly flagged.

## 4. Interpretation

The results suggest that combining supervised classification with anomaly detection can improve the identification of malicious SIP traffic.

However, the observed false positives highlight the importance of carefully managing prevention decisions to avoid unnecessary disruption of legitimate VoIP communications.

## 5. Limitations

These results reflect the evaluated dataset and experimental conditions. They should not be interpreted as a guarantee of equivalent performance in every operational VoIP environment.

Further testing under additional network conditions would be necessary before deployment in production environments.
