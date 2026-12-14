
# Semiconductor Hall Effect

**University of California, Berkeley | PHYSICS 111B — Advanced Experimentation Laboratory**

## Overview

This project investigates the electrical transport properties of p-type germanium through experimental measurements of electrical resistivity and the Hall effect as functions of temperature and magnetic field.

The analysis examines the transition from extrinsic toward intrinsic semiconductor conduction, the temperature dependence of charge carrier mobility, magnetoresistance, and the competing contributions of electrons and holes to electrical transport.

Experimental measurements are combined with numerical methods, statistical analysis, and semiconductor transport models to extract physical quantities and characterize the underlying conduction mechanisms.

## Research Objectives

- Determine electrical resistivity and conductivity using the van der Pauw method.
- Investigate the magnetic field dependence of electrical transport and magnetoresistance.
- Examine the temperature dependence and sign reversal of the Hall coefficient.
- Investigate charge carrier mobility and acoustic phonon scattering.
- Estimate individual electron and hole mobilities and concentrations using a two-carrier transport model.
- Characterize the transition between extrinsic and intrinsic conduction regimes.

## Computational Analysis

The computational analysis is organized into individual Jupyter notebooks, each addressing a distinct aspect of semiconductor transport.

| Notebook | Description |
|---|---|
| [Primary Transport](Primary_Transport.ipynb) | Numerical solution of the van der Pauw equation and calculation of temperature-dependent resistivity and conductivity. |
| [Magnetic Field Dependence](Magnetic_Field_Dependence.ipynb) | Analysis of supplementary experimental measurements, magnetic field sweeps, magnetoresistance, and empirical scaling relationships. |
| [Hall Effect](Hall_Effect.ipynb) | Calculation of the Hall coefficient, Hall mobility, apparent carrier concentration, and comparison with theoretical scattering behavior. |
| [Two-Carrier Analysis](Two_Carrier_Analysis.ipynb) | Experimental data quality assessment, extrapolation of extrinsic conductivity, and estimation of individual electron and hole transport properties. |
| [Conduction Regimes](Conduction_Regimes.ipynb) | Temperature-dependent two-carrier transport modeling and identification of characteristic conduction regime temperatures. |

## Experimental and Computational Methods

### Experimental Methods

- Van der Pauw resistivity measurements
- Magnetic field reversal and Hall voltage measurements
- Temperature-dependent electrical transport measurements
- Comparison of measurements at different sample currents and magnetic fields

### Computational Methods

- Numerical root finding
- Experimental data processing and interpolation
- Nonlinear curve fitting
- Statistical comparison of transport models
- Experimental data quality assessment
- Single-carrier and two-carrier transport modeling
- Scientific data visualization

## Repository Structure

- [Data](Data/) — Original experimental measurements.
- [Results](Results/) — Computationally generated results and documentation.
  - [Processed Data](Results/Processed_Data/) — Derived physical quantities, fitted parameters, and numerical summaries.
  - [Figures](Results/Figures/) — Generated plots, experimental comparisons, and theoretical model visualizations.

## Computational Tools

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook

## Reproducibility

The analysis notebooks document the computational procedures, physical assumptions, experimental limitations, and data quality considerations associated with the derived results.

The original experimental measurements are preserved separately from the computational outputs. Generated figures and processed numerical data are exported to the corresponding subdirectories within `Results/`.

Individual electron and hole transport properties obtained through two-carrier modeling are model-dependent estimates rather than independent experimental measurements.
