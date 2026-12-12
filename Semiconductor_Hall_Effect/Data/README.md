# Semiconductor Hall Effect — Experimental Data

**UC Berkeley — PHYSICS 111B: Advanced Experimentation Laboratory**

## Overview

This directory contains experimental measurements collected
for the Semiconductor Hall Effect (SHE) experiment, including
temperature-dependent electrical transport measurements under
varying applied magnetic fields and sample currents.

These datasets support the investigation of semiconductor
transport properties, including electrical resistivity,
Hall coefficient, charge carrier concentration, carrier
mobility, and semiconductor band gap energy.

## Dataset Organization

| Directory | Description | Files |
|---|---|---:|
| [Experimental_Runs](Experimental_Runs/) | Measurements collected by our experimental group | 6 |
| [Supplementary_Runs](Supplementary_Runs/) | Additional measurements provided by another experimental group with permission | 7 |
| [Preliminary_Test_Runs](Preliminary_Test_Runs/) | Preliminary measurements used to investigate experimental operating conditions | 3 |
| [Magnetic_Field_Sweep](Magnetic_Field_Sweep/) | Measurements acquired under varying magnetic field strengths to investigate field-dependent electrical transport | 19 |

## Data Format

The experimental measurements are stored in plain-text
files (`.dat` and `.txt`), with some files retaining their
original extensionless filenames.

The measurement channels include:

- Sample temperature (K)
- Applied magnetic field (Gauss)
- Sample current measurements (A)
- Voltage measurements (V)
- Multiple electrical contact configurations
- Positive and negative current measurements

Measurements at positive, negative, and approximately zero
magnetic fields allow for the separation of longitudinal
and transverse electrical transport contributions and the
investigation of systematic measurement offsets.

## Computational Analysis

The experimental datasets support the following analyses:

- Temperature-dependent electrical resistivity
- Van der Pauw resistivity calculations
- Hall voltage and Hall coefficient extraction
- Charge carrier concentration
- Hall mobility
- Intrinsic and extrinsic conduction regimes
- Semiconductor band gap estimation
- Temperature-dependent carrier scattering mechanisms
- Comparison of measurements across experimental runs
- Investigation of systematic errors and measurement uncertainty

## Data Provenance and Acknowledgments

The primary experimental measurements were collected by
our laboratory group.

Supplementary measurements were generously provided by
another experimental group, with permission, to supplement
missing experimental data and extend the available range
of measurement conditions.

These supplementary datasets are identified by the
`extra_run` filename prefix and are stored separately
from our group's original measurements to maintain
transparent data provenance.

The original numerical measurements have been preserved.

## Associated Materials

The computational notebooks and experimental presentation
are located in the parent directory.

[Return to Semiconductor Hall Effect Experiment](../)
