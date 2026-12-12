# Magnetic Field Sweep

**UC Berkeley — PHYSICS 111B: Advanced Experimentation Laboratory**

## Overview

This directory contains experimental measurements acquired
under varying magnetic field strengths during the Semiconductor
Hall Effect (SHE) experiment.

These datasets support the investigation of magnetic-field-dependent
electrical transport properties in aluminum-doped germanium,
including the relationship between longitudinal and transverse
electric fields, Hall voltage, and magnetoresistance.

## Experimental Datasets

| File | Nominal Field (G) | Temperature Range (K) | Measurements |
|---|---:|---:|---:|
| `2000G` | 2000 | 201.10–300.20 | 63 |
| `2000G_1` | 2000 | 201.20–247.30 | 30 |
| `2000G_2` | 2000 | 201.20–300.30 | 63 |
| `2500G` | 2500 | 201.20–286.20 | 54 |
| `2750G` | 2750 | 145.05–300.30 | 63 |
| `2800G` | 2800 | 201.15–300.20 | 63 |
| `2850G` | 2850 | 167.10–300.85 | 63 |
| `2900G` | 2900 | 201.20–300.30 | 63 |
| `2950G` | 2950 | 201.10–300.25 | 63 |
| `3000G_1` | 3000 | 154.80–300.90 | 63 |
| `3000G_2` | 3000 | 201.15–300.40 | 63 |
| `3100G` | 3100 | 201.20–299.80 | 63 |
| `3200G` | 3200 | 201.20–299.85 | 63 |
| `3300G` | 3300 | 201.20–300.20 | 63 |
| `3400G` | 3400 | 201.15–300.40 | 63 |
| `3500G` | 3500 | 201.15–300.30 | 63 |
| `3500G_2` | 3500 | 121.03–302.45 | 120 |
| `4000G` | 4000 | 201.15–299.60 | 63 |
| `5000G` | 5000 | 142.75–300.30 | 63 |

Nominal magnetic field values are taken from the original
filenames and do not necessarily correspond to the actual
recorded magnetic field strengths.

## Data Specifications

| Property | Description |
|---|---|
| Acquisition period | August 15–28, 2023 |
| File format | Tab-separated plain text |
| Experimental runs | 19 |
| Total measurement records | 1,212 |
| Numerical columns | 18 |
| Typical measured sample current | 5 µA |
| Nominal magnetic field range | 2,000–5,000 G |
| Recorded magnetic field range | −5,106 to +5,100 G |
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

Measurements include positive, negative, and approximately
zero applied magnetic fields.

## Computational Applications

These datasets support the investigation of:

- Magnetic field dependence of the Hall voltage
- Longitudinal and transverse electrical transport
- Determination of the magnetic field at which the Hall
  and longitudinal electric fields have equal magnitudes
- Magnetoresistance
- Magnetic field offsets
- Repeatability across experimental runs
- Selection of appropriate experimental operating conditions

## Data Quality Considerations

The recorded magnetic field strengths differ from the nominal
values indicated in the filenames. Quantitative calculations
should therefore use the measured magnetic field values.

Voltage contact labels differ between some acquisition files
(e.g., CD versus DC and CB versus BC). These conventions must
be reconciled before combining measurements.

Some runs contain incomplete measurements, zero-current
readings, or unexpected temperature and magnetic field values.
These measurements require validation before inclusion in
quantitative analysis.

## Data Organization

Original filenames and numerical measurements have been
preserved. Repeated measurements at the same nominal magnetic
field are distinguished by their original numerical suffixes.

## Related Data

- [Primary Experimental Runs](../Experimental_Runs/)
- [Supplementary Experimental Runs](../Supplementary_Runs/)
- [Preliminary Test Runs](../Preliminary_Test_Runs/)
- [Experimental Data Overview](../)

[Return to Semiconductor Hall Effect Experiment](../../)
