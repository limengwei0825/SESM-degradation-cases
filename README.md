# SESM Degradation Simulation Cases

This repository provides simulated degradation cases for satellite energy storage modules (SESMs) under different orbital conditions. The dataset is intended for degradation trend prediction, prognostics modeling, and comparative evaluation of learning-based prediction methods for satellite energy storage modules.

## Repository Structure

```text
.
├── data/
│   ├── cases/
│   │   ├── Case000.csv
│   │   ├── Case001.csv
│   │   ├── ...
│   │   └── Case059.csv
│   └── Cases_summary.csv
├── README.md
└── LICENSE
```

## Dataset Description

The dataset contains 60 simulated SESM degradation cases. Each case corresponds to one simulated satellite energy storage module trajectory. The file `Cases_summary.csv` provides case-level metadata and summary indicators.

### Summary File

`data/Cases_summary.csv` contains the following columns:

| Column | Description |
|---|---|
| `case_id` | Case identifier, from `Case000` to `Case059`. |
| `orbit_type` | Orbit group label used in the simulation. |
| `n_points` | Number of time points in the corresponding case file. |
| `a_km` | Semi-major axis of the satellite orbit, in kilometers. |
| `e` | Orbital eccentricity. |
| `i_deg` | Orbital inclination, in degrees. |
| `final_soh` | Final state of health of the SESM at the end of the simulated trajectory. |
| `total_dose` | Accumulated radiation dose indicator during the simulated period. |
| `mean_temperature` | Mean operating temperature during the simulated period. |

### Case Files

Each file in `data/cases/` stores the time-series data for one simulation case. The case file name corresponds to the `case_id` field in `Cases_summary.csv`.

## Suggested Usage

The dataset can be used for:

- SESM degradation trend prediction
- State-of-health forecasting
- Cross-orbit or cross-case generalization analysis
- Incremental, transfer, or federated prognostics experiments
- Sensitivity analysis of degradation prediction models


## Citation

If you use this dataset in academic work, please cite the related paper or repository:

```bibtex
@misc{sesm_degradation_cases,
  title        = {Self-Organizing Evolutionary Modeling and Directed Enhancement for Performance Degradation Prediction of Energy Storage Modules in Satellite Constellations},
  author       = {Mengwei Li,Meng Xu,Jing Gao,Jian Ma },
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/limengwei0825/SESM-degradation-cases}
}
```

