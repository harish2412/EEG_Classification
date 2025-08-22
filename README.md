# EEG Classification for Epilepsy Detection

Deep-learning based classification of EEG signals into seizure vs. non‑seizure events using the CHB-MIT and Bonn EEG datasets.

## Overview
- **Goal:** Support epilepsy diagnosis by classifying EEG segments.
- **Datasets:** CHB‑MIT, Bonn EEG
- **Methods:**
  - Preprocessing: band‑pass filtering (1–50 Hz), 3‑second windowing, handling corrupt/missing entries
  - Feature extraction: time‑domain (mean, std, skewness, kurtosis, RMS), frequency‑domain (spectral entropy, PSD)
  - Class balancing: SMOTE
  - Models: CNN (spatial features), LSTM (temporal dependencies)

## Results (summary)
- CNN: ~77% accuracy, F1 ≈ 0.68
- LSTM: ~81% accuracy, F1 ≈ 0.74 (better recall; fewer false negatives)

## Repository Contents
- `eeg_classification.ipynb` — Jupyter notebook with the full pipeline
- `Project_Report.pdf` — final written report
- `requirements.txt` — Python dependencies
- `.gitignore` — ignore rules
- `LICENSE` — MIT license

## Setup
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

## Usage
Open the notebook and run cells in order:
```text
eeg_classification.ipynb
```

## Notes
- Keep raw EEG files out of the repo unless they are tiny; link to sources instead.
- If you read .edf files directly, you may add `mne` to requirements later.

## Author
Harish Padmanabhan
