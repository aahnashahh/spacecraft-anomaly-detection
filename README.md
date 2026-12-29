# Spacecraft Anomaly Detection (NASA SMAP/MSL)

An LSTM predicts the next telemetry value; large smoothed errors are flagged.
The threshold is the 99th percentile of validation error.

## P-1 (development channel)
Validation MAE: LSTM 0.105, last-value baseline 0.118.

| Method | Precision | Recall |
|---|---|---|
| LSTM | 0.07 | 0.01 |
| Flat-line | 0.96 | 0.24 |
| Combined | 0.63 | 0.25 |

## 10 random other channels (mean)
| Method | Precision | Recall |
|---|---|---|
| LSTM | 0.32 | 0.51 |
| Flat-line | 0.01 | 0.09 |
| Combined | 0.16 | 0.61 |

Mean anomaly base rate: 0.04.

## Finding
The flat-line rule, designed after inspecting P-1, did not generalise.

## Limitations
One random seed, 10 channels, time-step level metrics, not yet compared
with Telemanom.

Data: Kaggle, patrickfleith/nasa-anomaly-detection-dataset-smap-msl
