[README.md](https://github.com/user-attachments/files/27379014/README.md)
# Preictal State Detection in Intracranial EEG
### A Two-Stream Mahalanobis Distance Pipeline — Single-Patient Analysis

**Dissertation:** Characterising Preictal State Dynamics in Intracranial EEG
Using a Multivariate Mahalanobis Distance Pipeline: A Single-Patient Analysis
**Author:** Elil Sanjeev
**Institution:** London School of Economics
**Degree:** iBSc Medical Science with Mathematics, Computers and Medicine
**Year:** 2025–2026

---

## Overview

This repository contains the analysis pipeline accompanying the above
dissertation. The pipeline detects and classifies preictal state transitions
in intracranial EEG (iEEG) from patient ID04 of the SWEC-ETHZ iEEG database,
across six clinical seizures.

The central finding is that the six seizures divide into two mechanistically
distinct subtypes based on their preictal feature trajectories:

- **UNI-dominant seizures** — preictal signal driven by univariate
  amplitude and energy features (22 features × 20 channels)
- **PAIR-dominant seizures** — preictal signal driven by inter-channel
  synchrony features (5 pairwise features × 45 channel pairs)

---

## Pipeline Summary

Each recording hour is segmented into 2-second sliding windows (1-second
step). Two feature streams are computed per window:

| Stream | Features | Dimensionality |
|--------|----------|----------------|
| UNI | 22 univariate features per channel (time-domain, spectral, wavelet) | 440-dim (22 × 20 ch) |
| PAIR | 5 pairwise synchrony features across top channel pairs | 225-dim (5 × 45 pairs) |

For each stream, a Mahalanobis distance D(t) is computed against a matched
interictal baseline using Ledoit-Wolf shrinkage covariance estimation. The
preictal drift scalar **d300** is the mean D(t) in the 300 seconds before
seizure onset, z-scored against the baseline distribution.

Statistical significance is assessed using a per-seizure permutation null
(1,000 surrogate onsets drawn from the matched baseline hour), with a pooled
interictal null as a fallback.

Channel selection uses a two-pass leave-one-out (LOO) procedure to prevent
circularity across seizures.

---

## Repository Structure

```
├── seizure_preictal_pipeline.ipynb   # Main analysis notebook
├── README.md                         # This file
└── .gitignore                        # Excludes data files and caches
```

---

## How to Run

1. Obtain the SWEC-ETHZ iEEG dataset from
   [ieeg.org](https://www.ieeg.org) or the original database portal
2. Set `DATA_DIR` in **Cell 2** of the notebook to the folder containing
   the `ID04_Nh.mat` files
3. Install dependencies (see below)
4. Run all cells sequentially — feature arrays are cached to `.npz` files
   on first run and reloaded automatically on subsequent runs

---

## Dependencies

```
numpy
scipy
scikit-learn
PyWavelets
plotly
matplotlib
```

Install with:

```bash
pip install numpy scipy scikit-learn PyWavelets plotly matplotlib
```

---

## Data

Raw iEEG data is from the **SWEC-ETHZ iEEG Database** (patient ID04,
hours 4–15). Data files are not included in this repository due to size
and data access restrictions. The database is publicly available at:

> Burrello, A. et al. (2019). *An Ensemble of Hyperdimensional Classifiers:
> Hardware-Friendly Short-Latency Seizure Detection with Patient-Specific
> Postprocessing.* IEEE TBME.

---

## Key Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `FS` | 1024 Hz | Sampling frequency |
| `WIN_SEC` | 2 s | Feature window length |
| `STEP_SEC` | 1 s | Window step size |
| `N_CH` | 32 | EEG channels |
| `N_FEAT` | 22 | Univariate features per channel |
| `N_PAIR_FEAT` | 5 | Pairwise features per channel pair |
| `N_PAIR_CH` | 10 | Channels used for pairwise analysis |
| `N_PERMS` | 1000 | Permutation null iterations |

---

## Note on Reproducibility

Feature extraction is computationally intensive (~30–60 minutes per hour
on a standard laptop). Cached `.npz` files are written automatically after
first run. All random seeds are fixed (`seed=42`) for reproducibility of
null distributions.
