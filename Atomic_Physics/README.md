# Atomic Physics — The Balmer Spectrum and the Zeeman Effect

**University of California, Berkeley**  
PHYSICS 111B: Advanced Experimentation Laboratory

## Overview

This experiment investigates the quantized energy levels of atoms
through optical spectroscopy and the effects of an external magnetic
field on atomic emission spectra.

A diffraction-grating spectrometer was used to characterize the
Balmer spectrum of hydrogen and experimentally determine the
Rydberg constant. A Fabry–Pérot interferometer was used to investigate
the normal and anomalous Zeeman effects in helium and experimentally
estimate the Bohr magneton.

## Experimental Objectives

- Calibrate a diffraction-grating spectrometer using known mercury
  emission lines.
- Identify and characterize the Balmer series of hydrogen.
- Experimentally determine the Rydberg constant.
- Investigate the normal and anomalous Zeeman effects.
- Analyze the splitting of helium emission lines in an external
  magnetic field.
- Experimentally estimate the Bohr magneton.
- Investigate spectral linewidth broadening and sources of
  experimental uncertainty.

## Experimental Apparatus

- Diffraction-grating monochromator
- Mercury, hydrogen, and helium discharge lamps
- Photomultiplier tube (PMT)
- Fabry–Pérot interferometer
- CCD camera
- Electromagnet and gaussmeter
- Optical filters and polarizers
- LabVIEW data acquisition software

## Computational Analysis

### Wavelength Calibration and the Balmer Series

The mercury emission spectrum was used to establish a wavelength
calibration for the spectrometer. The calibration was subsequently
applied to the measured hydrogen emission spectrum.

Computational methods include:

- Automated spectral peak detection.
- Full width at half maximum (FWHM) calculations.
- Polynomial regression and calibration model comparisons.
- Regression residual analysis.
- Air-to-vacuum wavelength conversions.
- Experimental uncertainty propagation.
- Linear regression of the Balmer formula.

The Rydberg constant was determined using the relationship

$$
\frac{1}{\lambda_n}
=
R_H\left(\frac{1}{4}-\frac{1}{n^2}\right).
$$

### Zeeman Effect and Interferometric Analysis

The splitting of helium emission lines was investigated using
a Fabry–Pérot interferometer under varying magnetic field strengths.

The red helium emission line at approximately 667.8 nm was used
to investigate the normal Zeeman effect, while the yellow emission
line at approximately 587.5 nm was used to investigate the anomalous
Zeeman effect.

Computational methods include:

- FITS image processing and visualization.
- Radial intensity profile extraction.
- Asymmetric least-squares baseline subtraction.
- Comparison of dark-subtracted and flat-field-corrected images.
- Interference fringe analysis.
- Interferometer finesse calculations.
- Bohr magneton estimation and uncertainty analysis.

## Experimental Results

| Physical Quantity | Experimental Value | Reference Value |
|---|---:|---:|
| Rydberg constant | 109879 ± 332 cm⁻¹ | 109677.57 cm⁻¹ |
| Magnetic field at fringe overlap | 2800 ± 600 G | — |
| Bohr magneton | (2.2 ± 0.6) × 10⁻²⁷ J/G | 9.274 × 10⁻²⁸ J/G |

The experimentally determined Rydberg constant agrees with the
theoretical value within experimental uncertainty.

The experimental estimate of the Bohr magneton deviates from
its theoretical value. Significant uncertainty in the magnetic
field measurements was identified as an experimental limitation.

The normal Zeeman effect produced observable splitting and
subsequent overlap of interference fringes. The anomalous Zeeman
effect produced a more complex, unresolved fringe pattern,
consistent with transitions between states having different
Landé g-factors.

## Repository Contents

| File | Description |
|---|---|
| [Atomic_Physics_Experiment.pdf](Atomic_Physics_Experiment.pdf) | Full written laboratory report, including theoretical derivations, experimental methods, figures, and results |
| [Atomic_Spectroscopy_and_Zeeman_Analysis.ipynb](Atomic_Spectroscopy_and_Zeeman_Analysis.ipynb) | Spectral calibration, Balmer series analysis, interferometric image processing, and Zeeman effect analysis |
| [Bohr_Magneton_Estimation.ipynb](Bohr_Magneton_Estimation.ipynb) | Supplementary Bohr magneton calculations and experimental uncertainty estimates |

## Software and Libraries

- Python
- Jupyter Notebook
- NumPy
- SciPy
- Pandas
- Matplotlib
- Astropy
- LabVIEW

## Data Availability

The computational notebooks document the original experimental
analysis, including intermediate calculations, exploratory methods,
and visualizations.

Some analyses require the original spectrometer measurements
and interferometric images acquired during the experiment.
The laboratory report provides the principal experimental
results and associated figures.

[Return to PHYSICS 111B Repository](../)
