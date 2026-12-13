# CM2607: Advanced Mathematics for Data Science — Coursework

Computational mathematical modeling and numerical analysis implemented in Python for **CM2607 (Stage 2, Semester 1)**. This repository covers multivariable optimization, differential equations/integration for concentration dynamics, and Fourier series wave approximation.

## Overview of Tasks

### 1. Multivariable Optimization & Hessian Analysis
- **Objective:** Analyze a multivariable loss surface, compute first- and second-order partial derivatives, construct the **Hessian matrix**, and locate critical/minimum points in a 3D loss landscape.
- **Key Techniques:** Partial differentiation, gradient/stationary point analysis, Hessian second-derivative classification, and numerical/symbolic verification.

### 2. Concentration Dynamics (ODE & Definite Integration)
- **Objective:** Model and track how the concentration of a substance in a beaker changes over a **12-second** window (starting from **100%** concentration) using a first-order ordinary differential equation (ODE) and definite integration.
- **Key Techniques:** Formulation and solution of first-order ODEs, evaluating concentration across time intervals ($t \in [0, 12]\text{ s}$), and visualizing/tabulating decay or change profiles.

### 3. Fourier Series Sawtooth Wave Approximation
- **Objective:** Construct a **sawtooth-like waveform** by summing sine and cosine harmonic components via a **Fourier series** expansion.
- **Key Techniques:** Fourier coefficients, harmonic series truncation, and convergence/Gibbs behavior visualization.

## Repository Structure

```text
CM2607 Maths/
├── 2609842.ipynb      # Main Jupyter Notebook with implementations and visualizations
├── 2609842.pdf        # Exported notebook / submission document
└── README.md          # Project documentation