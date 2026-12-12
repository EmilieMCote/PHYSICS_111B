# Primary Experimental Runs

**UC Berkeley — PHYSICS 111B: Advanced Experimentation Laboratory**

## Overview

This directory contains the original experimental measurements
collected by our laboratory group during the Semiconductor
Hall Effect (SHE) experiment in September 2023.

Measurements were collected over a temperature range of
approximately 96–352 K under varying sample currents and
positive, negative, and approximately zero applied magnetic
fields.

## Experimental Datasets

| File | Acquisition Date | Median Absolute Current (µA) | Temperature Range (K) | Measurements |
|---|---|---:|---:|---:|
| `SHE_1st_real_run.dat` | Sep. 13, 2023 | 402.35 | 96.03–348.80 | 168 |
| `SHE_2nd_real_run.dat` | Sep. 13, 2023 | 100 | 96.05–350.10 | 168 |
| `SHE_3rd_real_run.dat` | Sep. 14, 2023 | 50 | 96.05–350.90 | 168 |
| `SHE_4th_real_run.dat` | Sep. 14, 2023 | 10 | 96.05–352.10 | 168 |
| `SHE_6th_real_run.dat` | Sep. 15, 2023 | 200.1 | 96.04–350.70 | 168 |
| `SHE_7th_run_7e-6_M2000.dat` | Sep. 15, 2023 | 7 | 96.05–351.20 | 168 |

The current values reported above are the median absolute
values across the recorded current channels, rather than
the nominal instrument current settings.

The original filenames and experimental run numbering have
been retained. A fifth experimental run is not included
in the available dataset.

## Data Specifications

| Property | Description |
|---|---|
| File format | Tab-separated plain text (`.dat`) |
| Experimental runs | 6 |
| Measurements per run | 168 |
| Total measurement records | 1,008 |
| Numerical columns | 18 |
| Temperature range | Approximately 96–352 K |
| Recorded magnetic field range | Approximately −2,283 to +2,282 G |
| Electrical contacts | A, B, C, D |

## Measurement Channels

Each measurement record contains the following channels:

| Column | Measurement |
|---|---|
| 1 | Temperature (K) |
| 2 | Magnetic field (Gauss) |
| 3–6 | Sample currents: AB, AD, AC, BD |
| 7–10 | Reversed sample currents: −AB, −AD, −AC, −BD |
| 11–14 | Voltages: DC, BC, BD, AC |
| 15–18 | Voltages measured under reversed current configurations |

Current and voltage measurements are recorded in amperes
and volts, respectively.

## Computational Applications

These measurements support the investigation of:

- Temperature-dependent electrical resistivity
- Van der Pauw resistivity calculations
- Hall voltage and Hall coefficient
- Charge carrier concentration
- Hall mobility
- Intrinsic and extrinsic conduction regimes
- Semiconductor band gap energy
- Temperature-dependent carrier scattering mechanisms
- Systematic measurement offsets and experimental uncertainty

Measurements under reversed current and magnetic field
configurations support the separation of Hall and
longitudinal voltage contributions and the investigation
of systematic measurement offsets.

## Data Provenance

All measurements in this directory were acquired by our
experimental group. Original numerical measurements,
acquisition dates, and filenames have been preserved.

Additional measurements provided by another experimental
group are maintained separately in the supplementary
dataset directory.

## Related Data

- [Supplementary Experimental Runs](../Supplementary_Runs/)
- [Preliminary Test Runs](../Preliminary_Test_Runs/)
- [Experimental Data Overview](../)

[Return to Semiconductor Hall Effect Experiment](../../)
