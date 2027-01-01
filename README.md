# ThermoSpectral: Benchmarking Numerical Methods and Neural Operators for Heat Equation Simulation

## Overview

ThermoSpectral is a computational study comparing a conventional numerical method, the **Finite Difference Method (FDM)**, with a deep learning-based approach, the **Fourier Neural Operator (FNO)**, for solving the one-dimensional heat equation.

The project investigates how accurately a trained neural operator approximates heat equation solutions compared with a numerical solver, using a common set of test simulations.

## Governing Equation

The one-dimensional heat equation with a cooling term is:

```math
\frac{\partial T}{\partial t}
=
\alpha \frac{\partial^2 T}{\partial x^2}
-
k(T-T_{\mathrm{env}})
```

Subject to Dirichlet boundary conditions:

```math
T(0,t)=T_{\mathrm{left}},
\qquad
T(L,t)=T_{\mathrm{right}}
```

### Parameters

- \(T\): Temperature
- \(\alpha\): Thermal diffusivity
- \(k\): Cooling coefficient
- \(T_{\mathrm{env}}\): Environmental temperature
- \(x\): Spatial coordinate
- \(t\): Time
- \(L\): Length of the spatial domain

## Methodology

### 1. Finite Difference Method (FDM)

An explicit finite difference scheme is implemented to numerically solve the governing heat equation. The solver uses spatial discretisation and stable time stepping to calculate the temperature distribution.

### 2. Fourier Neural Operator (FNO)

A Fourier Neural Operator is trained to approximate the mapping from initial temperature profiles and physical parameters to final temperature distributions.

The model uses five input features:

- Initial temperature profile
- Thermal diffusivity (\(\alpha\))
- Cooling coefficient (\(k\))
- Environmental temperature (\(T_{\mathrm{env}}\))
- Elapsed time

### 3. Comparative Evaluation

Both methods are evaluated against the same reference solutions on **8,898 test simulations**.

The evaluation includes:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Simulation-wise RMSE comparison
- Temperature distribution heatmaps

## Experimental Results

### FDM vs FNO

| Metric | FDM | FNO |
|---|---:|---:|
| MAE | 0.34361 | 0.38228 |
| RMSE | 0.45538 | 0.49757 |

### Key Findings

- FDM achieved approximately **10.12% lower MAE** than FNO.
- FDM achieved approximately **8.48% lower RMSE** than FNO.
- FDM achieved lower RMSE in 6,469 out of 8,898 simulations (72.70%).
- FNO achieved lower RMSE in 2,429 simulations (27.30%).

These findings apply to the evaluated dataset and test simulations. They do not establish that FDM is universally more accurate than FNO.

## Project Structure

```text
ThermoSpectral-Heat-Equation-Benchmark/
│
├── README.md
├── .gitignore
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── 01_ThermoSpectral_FDM_vs_FNO.ipynb
│
├── models/
│
└── results/
    └── fno_heat1d_checkpoint.pth
```

## Dataset

This project uses the **1D Heat Equation PDE Dataset** created by Nicholas Leland.

- Original dataset: https://huggingface.co/datasets/nick-leland/heat1d-pde-dataset
- Dataset creator: Nicholas Leland
- Declared licence: MIT

The downloaded dataset files are mirrored in a Hugging Face storage bucket:

https://huggingface.co/buckets/infinity2290/heat1d-pde-dataset-bucket

For dataset file information and download instructions, refer to [`data/README.md`](data/README.md).

## Reproducibility

To reproduce the experiments:

1. Clone this repository.
2. Install the required Python dependencies.
3. Download the dataset files using the instructions in `data/README.md`.
4. Place the downloaded files in the `data/` directory.
5. Open the Jupyter notebook in the `notebooks/` directory.
6. Execute the notebook cells to explore the data, run the FDM solver, train the FNO, and compare their predictions.

## What Makes This Project Different?

This project provides a direct comparison between a conventional numerical PDE solver and a neural operator using the same test simulations.

It combines:

- Numerical solution of partial differential equations
- Fourier Neural Operator implementation
- Data-driven scientific computing
- Quantitative error analysis
- Simulation-wise performance comparison

## Dataset Attribution

The original dataset was created by **Nicholas Leland**. The project acknowledges the original creator and retains attribution to the source dataset.

Please refer to the original dataset repository for its full description, licence, and copyright information.