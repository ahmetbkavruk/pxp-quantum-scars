# Polynomial Filter Diagonalization of the PXP Model

An individual computational physics project investigating quantum many-body scars in the PXP model, a constrained quantum spin system exhibiting weak ergodicity breaking.

## Overview

This project explores the spectral and dynamical properties of the PXP Hamiltonian through numerical simulations, with particular emphasis on symmetry reduction, entanglement analysis and polynomial filter diagonalization.

## Computational Methods

- Construction of the constrained Hilbert space and sparse Hamiltonian representation.
- Exploitation of translational symmetry to reduce computational complexity.
- Exact diagonalization and spectral analysis.
- Calculation of eigenstate entanglement entropy.
- Chebyshev polynomial filtering for targeted spectral investigations.
- Numerical analysis of quantum many-body scar states.

## Repository Contents

| File | Description |
|---|---|
| `main.ipynb` | Numerical implementation and computational analysis |
| `eigenvalues_L16.npy` | Numerical eigenvalues for a system of 16 sites |
| `eigenvectors_L16.npy` | Corresponding eigenvectors |
| `project_06_scars_Ahmet-Berk-Kavruk.pdf` | Full project report, theoretical framework and numerical results |
| `presentation.pdf` | Project presentation |
| `main.tex` | LaTeX source of the report |

## Project Documentation

- [Full Project Report](project_06_scars_Ahmet-Berk-Kavruk.pdf)
- [Project Presentation](presentation.pdf)
- [Computational Notebook](main.ipynb)

## Technologies

- NumPy, numerical linear algebra and complex-valued computations
- SciPy, sparse matrix representations, dense and iterative eigensolvers, matrix-free linear operators
- NetworkX, graph-based Hamiltonian analysis and connected-component decomposition

## Author

**Ahmet Berk Kavruk**  
M.Sc. Physics, University of Bonn

Completed as an individual computational physics project during my M.Sc. Physics studies at the University of Bonn.
