# Supplementary Experimental Runs

**UC Berkeley — PHYSICS 111B: Advanced Experimentation Laboratory**

## Overview

This directory contains supplementary experimental measurements
provided by another laboratory group, with permission, for
the Semiconductor Hall Effect (SHE) experiment.

These measurements supplement missing experimental data and
extend the available range of sample currents and applied
magnetic fields for the investigation of electrical transport
properties in aluminum-doped germanium.

## Experimental Datasets

| File | Acquisition Date | Median Absolute Current (µA) | Temperature Range (K) |
|---|---|---:|---:|
| `extra_run_1e-3.txt` | Aug. 29, 2023 | 379.75 | 96.02–349.15 |
| `extra_run-1e-5.txt` | Aug. 28, 2023 | 10 | 95.99–351.55 |
| `extra_run-1e-6.txt` | Aug. 25, 2023 | 1 | 96.01–351.80 |
| `extra_run-1e4.txt` | Not recorded in file | 100 | — |
| `extra_run-5e-4.txt` | Aug. 29, 2023 | 388.65 | 96.06–349.60 |
| `extra_run-25e-6.txt` | Aug. 30, 2023 | 25 | 64.94–351.60 |
| `extra_run-50e-6.txt` | Aug. 30, 2023 | 50 | 94.52–348.40 |

The reported current values are the median absolute values
across the recorded current channels rather than the nominal
instrument settings.

## Data Specifications

| Property | Description |
|---|---|
| File format | Tab-separated plain text (`.txt`) |
| Experimental runs | 7 |
| Numerical columns | 18 |
| Nominal magnetic field magnitude | Approximately 4,000 G (0.4 T) |
| Recorded magnetic field range | −4,282 to +4,133 G |
| Electrical contacts | A, B, C, D |

## Measurement Channels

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

These supplementary measurements support:

- Temperature-dependent electrical resistivity
- Van der Pauw resistivity calculations
- Hall coefficient and Hall mobility
- Charge carrier concentration
- Intrinsic and extrinsic conduction regimes
- Hall coefficient inversion temperature
- Magnetoresistance analysis
- Comparison of transport properties across different
  sample currents and magnetic field strengths
- Investigation of systematic measurement errors

## Data Quality Considerations

Some experimental runs exhibit differences between nominal
and measured sample currents. Consequently, calculations
should use the recorded current measurements rather than
assuming a constant nominal current.

The dataset `extra_run-1e4.txt` corresponds to a measured
current of approximately 100 µA (1e-4 A), despite the
apparent typographical error in its filename.

Temperature readings and magnetic field measurements
should be evaluated for anomalous values before combining
datasets or performing numerical fits.

## Data Provenance and Acknowledgments

All measurements in this directory were acquired by another
laboratory group and were generously shared with permission
to supplement our experimental analysis.

The files have been relabeled with the `extra_run` prefix
to distinguish them from measurements acquired by our own
laboratory group.

These supplementary measurements are maintained separately
to ensure transparent data provenance and appropriate
attribution in the computational analysis and experimental
presentation.

## Related Data

- [Primary Experimental Runs](../Experimental_Runs/)
- [Preliminary Test Runs](../Preliminary_Test_Runs/)
- [Magnetic Field Sweep](../Magnetic_Field_Sweep/)
- [Experimental Data Overview](../)

[Return to Semiconductor Hall Effect Experiment](../../)
