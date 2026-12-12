# Preliminary Test Runs

**UC Berkeley — PHYSICS 111B: Advanced Experimentation Laboratory**

## Overview

This directory contains preliminary experimental measurements
collected to investigate experimental operating conditions
for the Semiconductor Hall Effect (SHE) experiment.

Measurements were acquired under varying sample currents,
magnetic field strengths, and temperature ranges to evaluate
experimental operating conditions before the primary
experimental runs.

## Experimental Datasets

| File | Acquisition Date | Median Absolute Current (µA) | Temperature Range (K) | Measurements |
|---|---|---:|---:|---:|
| `Test_5000G_1E-4_200K-350K` | Sep. 7, 2023 | 100 | 201.20–353.05 | 96 |
| `Test_5000G_5E-6_200K-350K` | Sep. 6, 2023 | 5 | 201.20–353.15 | 96 |
| `SHE_testrun.txt` | Sep. 11, 2023 | 5 | 121.06–201.20 | 57 |

## Data Specifications

| Property | Description |
|---|---|
| File format | Tab-separated plain text |
| Experimental runs | 3 |
| Total measurement records | 249 |
| Numerical columns | 18 |
| Sample currents | 5 and 100 µA |
| Nominal magnetic fields | Approximately 2,000 and 5,000 G |
| Recorded magnetic field range | −5,100 to +5,109 G |
| Electrical contacts | A, B, C, D |

## Measurement Channels

Each measurement record contains:

- Sample temperature (K)
- Magnetic field (Gauss)
- Four sample current configurations
- Four reversed current configurations
- Four voltage measurements
- Four voltage measurements under reversed current configurations

Current and voltage measurements are recorded in amperes
and volts, respectively.

## Computational Applications

These preliminary measurements can support:

- Evaluation of experimental operating conditions
- Comparison of measurements at different sample currents
- Investigation of current-dependent measurement errors
- Assessment of Hall voltage and longitudinal resistance
- Magnetoresistance analysis
- Evaluation of measurement consistency under current
  and magnetic field reversals

## Data Organization

These preliminary measurements are maintained separately
from the primary experimental datasets.

Original filenames, acquisition dates, and numerical
measurements have been preserved.

## Related Data

- [Primary Experimental Runs](../Experimental_Runs/)
- [Supplementary Experimental Runs](../Supplementary_Runs/)
- [Magnetic Field Sweep](../Magnetic_Field_Sweep/)
- [Experimental Data Overview](../)

[Return to Semiconductor Hall Effect Experiment](../../)
