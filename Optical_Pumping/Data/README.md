# Optical Pumping — Experimental Data

This directory contains original experimental measurements
collected during the optical pumping of rubidium vapor experiment
for PHYSICS 111B: Advanced Experimentation Laboratory at the
University of California, Berkeley.

**Experiment conducted by:** Emilie Cote and Asia deGraw

## Data Files

| File | Description |
|---|---|
| [OPT_Data-Sheet3.csv](OPT_Data-Sheet3.csv) | Rb-85 resonance frequency measurements |
| [OPT_Data-Sheet4.csv](OPT_Data-Sheet4.csv) | Rb-87 resonance frequency measurements |

## Experimental Measurements

Resonance frequencies were measured using lock-in detection
under positive and negative Helmholtz coil current polarities.

For each current setting, upper and lower frequency bounds
were recorded based on the observed symmetry of the Lissajous
figure displayed on the oscilloscope.

The midpoint of these bounds was used as the measured
resonance frequency.

## Data Format

| Physical quantity | Units | Description |
|---|---|---|
| Helmholtz coil current | A | Applied current, including polarity |
| Lower frequency bound | MHz | Lower bound of the resonance measurement |
| Upper frequency bound | MHz | Upper bound of the resonance measurement |
| Resonance frequency midpoint | MHz | Central value of the recorded frequency bounds |

Each dataset contains 14 measurements covering both current
polarities.

The original column names and recorded measurements have
been preserved.

## Computational Applications

These datasets support the following analyses:

- Weighted and unweighted linear regression.
- Experimental uncertainty estimation.
- Resonance frequency ratio calculations.
- Ambient magnetic field determination.
- Nuclear spin calculations.
- Comparison of experimental measurements with theoretical
  predictions.

## Associated Analysis

- [Preliminary Resonance and Magnetic Field Analysis](../Preliminary_Resonance_and_Magnetic_Field_Analysis.ipynb)
- [Optical Pumping Data Analysis](../Optical_Pumping_Data_Analysis.ipynb)
- [Full Laboratory Report](../Optical_Pumping_Experiment.pdf)

## Data Preservation

The CSV files are preserved in their original form to maintain
the integrity of the experimental measurements and support
reproducibility of the associated computational analyses.

[Return to Optical Pumping Experiment](../)
