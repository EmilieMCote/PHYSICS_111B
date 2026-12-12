# Optical Pumping of Rubidium

UC Berkeley — PHYSICS 111B: Advanced Experimentation Laboratory

## Experiment Overview

This experiment investigates the quantum mechanical properties
of rubidium atoms through optical pumping and magnetic resonance
measurements of the two rubidium isotopes, Rb-85 and Rb-87.

Optical pumping uses circularly polarized light to redistribute
atomic populations among magnetic sublevels. The response of
these populations to applied magnetic fields provides a means
of investigating atomic energy-level structure and magnetic
interactions.

## Experimental Objectives

- Investigate magnetic resonance in Rb-85 and Rb-87.
- Examine the relationship between resonance frequency and
  applied magnetic field.
- Compare resonance measurements under forward and reverse
  current configurations.
- Investigate the ratio of resonance frequencies between
  the two rubidium isotopes.
- Estimate Earth's magnetic field from experimental measurements.
- Investigate the temperature dependence of the optical signal.
- Compare experimentally determined quantities with theoretical
  predictions.

## Experimental Data Analysis

[Optical_Pumping_Data_Analysis.ipynb](Optical_Pumping_Data_Analysis.ipynb)

The analysis notebook contains original experimental measurements,
statistical calculations, numerical results, and scientific
visualizations.

### Resonance Frequency Analysis

Resonance frequencies are analyzed as a function of applied
current for both rubidium isotopes under forward and reverse
magnetic field configurations.

The computational analysis includes:

- Weighted and unweighted linear least-squares regression.
- Determination of regression slopes and intercepts.
- Statistical uncertainty calculations.
- Propagation of experimental uncertainties.
- Chi-squared goodness-of-fit tests.
- Calculation of statistical p-values.
- Comparison of experimental and theoretical quantities.

### Isotope Frequency Ratio

The ratio of resonance frequencies between Rb-87 and Rb-85
is investigated as a function of applied current.

The measured ratios are compared across the experimental
current range to characterize the relationship between the
magnetic resonance properties of the two isotopes.

### Temperature Dependence

The optical signal of each rubidium isotope is examined as a
function of vapor-cell temperature to investigate the influence
of temperature on the observed optical response.

## Written Laboratory Report

[Optical Pumping Experiment — Full Laboratory Report](Optical_Pumping_Experiment.pdf)

The written report accompanies the computational analysis and
documents the theoretical background, experimental methodology,
measurements, and interpretation of the experimental results.

## Physics Concepts

- Optical pumping
- Atomic energy-level structure
- Hyperfine structure
- Zeeman splitting
- Magnetic resonance
- Angular momentum
- Atomic magnetic moments
- Light-matter interactions

## Computational Tools

- Python
- NumPy
- SciPy
  - `scipy.stats`
  - `scipy.optimize`
- Matplotlib
- Jupyter Notebook

## Experimental Data and Reproducibility

The original experimental measurements are stored directly
within the analysis notebook as numerical arrays.

The notebook preserves the original calculations, statistical
analyses, numerical results, and experimental figures, allowing
the computational analysis to be explored without requiring
separate experimental data files.

## Academic Context

This experiment was conducted as part of PHYSICS 111B,
Advanced Experimentation Laboratory, at the University of
California, Berkeley.

[Return to PHYSICS 111B Repository](../)
