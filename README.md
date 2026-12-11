# ThreatWatch Prototype

Anomaly-scoring prototype operating on a generated 600-row synthetic employee dataset using CPU scikit-learn `IsolationForest` and `MinMaxScaler`.

**Status:** `PROTOTYPE` (synthetic data only) · **Licence:** All rights reserved

## Overview
ThreatWatch generates synthetic activity logs for 20 simulated employees over 30 days (`600` rows total, with days `26–30` seeded with synthetic rogue patterns) and scores 6 features using CPU scikit-learn `IsolationForest(n_estimators=100, contamination=0.05)` paired with `MinMaxScaler` and heuristic sub-scores. This repository is a synthetic prototype only and makes no claim of real-world insider-threat detection effectiveness or GPU acceleration.

## Key Capabilities
- **Synthetic log generator:** [`data_generator_v2.py`](https://github.com/SAHAL-gpp-hub/threatwatch-prototype/blob/a990ce4/data_generator_v2.py) produces `employee_logs.csv` (`600` rows, `12` columns) and `employee_summary.json` (`20` synthetic entries).
- **CPU unsupervised scoring:** [`train_model_v2.py`](https://github.com/SAHAL-gpp-hub/threatwatch-prototype/blob/a990ce4/train_model_v2.py) fits CPU scikit-learn `IsolationForest(n_estimators=100, contamination=0.05)` and `MinMaxScaler` across `6` numeric features, outputting [`employee_logs_scored.csv`](https://github.com/SAHAL-gpp-hub/threatwatch-prototype/blob/a990ce4/employee_logs_scored.csv).

## Architecture
```mermaid
flowchart LR
  G["data_generator_v2.py (600 synthetic rows)"] --> M["MinMaxScaler (6 features)"]
  M --> F["CPU IsolationForest (n_estimators=100, contamination=0.05)"]
  F --> S["employee_logs_scored.csv"]
```

## Stack
- **Language & ML:** Python, CPU scikit-learn (`IsolationForest`, `MinMaxScaler`), `joblib`

## Visuals & Demo
- Synthetic cohort schematic (`Days 1–25` baseline vs `Days 26–30` synthetic anomaly tail) published in the portfolio showcase.

## Run It
- **Prerequisites:** Python `3.10+`, `scikit-learn`, `pandas`, `joblib`.
- **Generate & Score:** `pip install scikit-learn pandas joblib && python data_generator_v2.py && python train_model_v2.py`

> **Security Warning (`pickle` deserialization):** `isolation_forest_model.pkl` and `scaler.pkl` are `joblib`-serialized pickle artifacts. **Never run `pickle.load` or `joblib.load` on untrusted `.pkl` files**, as pickle deserialization executes arbitrary opcodes. Regenerate outputs directly from `train_model_v2.py`.

## Project Structure
- `data_generator_v2.py` — Generates synthetic 600-row CSV fixtures
- `train_model_v2.py` — CPU `IsolationForest` + `MinMaxScaler` scoring script
- `employee_logs_scored.csv` / `employee_summary.json` — Synthetic scored outputs

## Status and Known Limitations
- **Zero ground-truth evaluation:** `train_model_v2.py` contains no precision, recall, or F1 metrics (`0` tests, `0` CI).
- **CPU only:** No GPU acceleration exists in code (`use_gpu` absent).

## Licence
All rights reserved.

Last verified: 2026-12-11
