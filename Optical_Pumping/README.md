# Optical Pumping of Rubidium Vapor

**UC Berkeley — PHYSICS 111B: Advanced Experimentation Laboratory**

**Authors:** Emilie Cote and Asia deGraw

## Experiment Overview

This experiment investigates the hyperfine structure and
magnetic resonance properties of two rubidium isotopes,
$^{85}\mathrm{Rb}$ and $^{87}\mathrm{Rb}$, using optical pumping
and optically detected magnetic resonance (ODMR).

Circularly polarized light is used to redistribute atomic
populations among magnetic sublevels, while radio-frequency
magnetic fields drive transitions between Zeeman energy levels.

Experimental resonance measurements are combined with quantum
mechanical theory and statistical analysis to determine nuclear
spin, characterize the ambient magnetic field, and investigate
optical pumping and relaxation timescales.

## Experimental Objectives

- Investigate the hyperfine and Zeeman structure of rubidium.
- Derive the Breit–Rabi formula from the hyperfine Hamiltonian.
- Determine the optimal vapor-cell temperature for resonance
  measurements.
- Measure Zeeman resonance frequencies using lock-in detection.
- Determine the ratio of resonance frequencies between the
  two rubidium isotopes.
- Calculate the nuclear spin of both isotopes.
- Estimate the ambient magnetic field in the laboratory.
- Measure optical pumping and relaxation timescales.

## Experimental Apparatus

The experimental setup incorporates:

- Rubidium discharge source lamp
- Circular polarizer
- 795 nm D1 interferometric pass filter
- Temperature-controlled rubidium vapor cell
- Helmholtz coils
- Radio-frequency coils
- SRS DS345 function generator
- Photodiode detector
- SR560 amplifier
- Oscilloscope
- Digital multimeter

The Helmholtz coils generate an approximately uniform axial
magnetic field, while the radio-frequency coils drive transitions
between Zeeman sublevels. Changes in optical transmission are
measured using the photodiode and oscilloscope.

## Theoretical Framework

The theoretical analysis includes the construction of the
hyperfine Hamiltonian:

$$
H_{\mathrm{hfs}} =
Ah\mathbf{I}\cdot\mathbf{J}
-
(g_I\mu_N\mathbf{I}+g_J\mu_B\mathbf{J})
\cdot\mathbf{B}_{\mathrm{ext}}
$$

The Hamiltonian is expressed in matrix form using angular
momentum ladder operators. Its energy eigenvalues are used
to derive the Breit–Rabi formula, which describes the magnetic
field dependence of the hyperfine energy levels.

The theoretical framework connects experimentally measured
resonance frequencies to nuclear spin and magnetic field strength.

## Experimental Data Analysis

[Optical_Pumping_Data_Analysis.ipynb](Optical_Pumping_Data_Analysis.ipynb)

The analysis notebook contains original experimental measurements,
numerical calculations, statistical analyses, and scientific
visualizations.

### Statistical Analysis

- Weighted and unweighted linear least-squares regression
- Regression parameter uncertainty calculations
- Residual analysis
- Chi-squared goodness-of-fit tests
- Statistical p-values
- Uncertainty propagation
- Comparison with theoretical predictions
- Analysis of positive and negative magnetic field polarities

### Temperature Optimization

Optically detected magnetic resonance measurements were
performed at different vapor-cell temperatures to determine
the optimal temperature range for subsequent resonance
measurements.

### Resonance Frequency Analysis

The resonance frequencies of both rubidium isotopes were
measured as a function of Helmholtz coil current.

Weighted and unweighted regression models were compared to
investigate the influence of measurement uncertainties on
the fitted parameters.

### Optical Pumping Timescales

Video recordings of the oscilloscope were used to reconstruct
the photodiode signal by extracting and overlaying pixel
values from individual video frames.

The resulting signal trace was used to estimate characteristic
optical pumping and relaxation times.

## Experimental Results

### Resonance Frequency Ratio

The theoretical resonance frequency ratio is:

$$
\frac{\nu_{87}}{\nu_{85}}=\frac{3}{2}
$$

| Regression method | Experimental ratio |
|---|---:|
| Unweighted regression | $1.515 \pm 0.022$ |
| Weighted regression | $1.493 \pm 0.011$ |
| Theoretical value | $1.500$ |

Both regression methods produced frequency ratios consistent
with the theoretical prediction within their reported
uncertainties.

### Nuclear Spin

| Isotope | Unweighted regression | Weighted regression | Theoretical value |
|---|---:|---:|---:|
| $^{85}\mathrm{Rb}$ | $2.54 \pm 0.45$ | $2.50 \pm 0.43$ | $5/2$ |
| $^{87}\mathrm{Rb}$ | $1.51 \pm 0.25$ | $1.51 \pm 0.25$ | $3/2$ |

The experimentally determined nuclear spin values are consistent
with the theoretical values for both rubidium isotopes.

### Additional Experimental Measurements

| Physical quantity | Experimental result |
|---|---:|
| Optimal vapor-cell temperature | 47–48 °C |
| Ambient magnetic field | $0.3899^{+0.0737}_{-0.0739}$ G |
| Local geomagnetic field reference | $0.4775 \pm 0.0015$ G |
| Optical pumping time | $0.2 \pm 0.1$ ms |
| Relaxation time | $0.1 \pm 0.1$ ms |

The measured ambient magnetic field was compared with the
local geomagnetic field obtained from the NOAA National
Centers for Environmental Information geomagnetic calculator.

## Written Laboratory Report

[Optical Pumping of Rubidium Vapor — Full Laboratory Report](Optical_Pumping_Experiment.pdf)

The report includes:

- Quantum mechanical derivation of the Breit–Rabi formula
- Experimental apparatus diagram
- Experimental methodology and instrumentation
- Resonance frequency measurements
- Statistical regression and uncertainty analysis
- Nuclear spin calculations
- Ambient magnetic field determination
- Optical pumping and relaxation time measurements
- Experimental figures and scientific references

## Physics Concepts

- Atomic and quantum physics
- Hyperfine interactions
- Zeeman splitting
- Angular momentum and ladder operators
- Magnetic dipole moments
- Quantum mechanical selection rules
- Optical pumping
- Magnetic resonance
- Light-matter interactions

## Computational and Experimental Skills

- Python
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook
- Scientific image processing
- Statistical modeling
- Experimental uncertainty analysis
- Optical instrumentation
- Radio-frequency electronics
- Lock-in detection
- Scientific writing and LaTeX

## Experimental Data and Reproducibility

The original resonance frequency and temperature measurements
are stored directly within the analysis notebook as numerical
arrays.

Original calculations, statistical analyses, numerical results,
and experimental figures are preserved alongside the written
laboratory report.

## Academic Context

This experiment was conducted as part of PHYSICS 111B,
Advanced Experimentation Laboratory, at the University of
California, Berkeley.

[Return to PHYSICS 111B Repository](../)
