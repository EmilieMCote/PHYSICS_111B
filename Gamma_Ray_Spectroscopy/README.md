# Gamma Ray Spectroscopy

**UC Berkeley — PHYSICS 111B: Advanced Experimentation Laboratory**

**Author:** Emilie Cote

## Experiment Overview

This experiment investigates the energy spectra of radioactive
isotopes using a thallium-doped sodium iodide scintillation
detector, NaI(Tl), coupled to a photomultiplier tube (PMT).

Experimental measurements and computational analysis are used
to characterize detector response, calibrate gamma-ray spectra,
investigate photon-matter interactions, and determine radiation
attenuation properties for several materials.

## Radioactive Sources

| Isotope | Characteristic photon energies |
|---|---|
| Sodium-22 ($^{22}\mathrm{Na}$) | 0.511 and 1.2745 MeV |
| Cobalt-60 ($^{60}\mathrm{Co}$) | 1.1732 and 1.3325 MeV |
| Cesium-137 ($^{137}\mathrm{Cs}$) | 0.6616 MeV |
| Manganese-54 ($^{54}\mathrm{Mn}$) | 0.835 MeV |

## Experimental Objectives

- Characterize the response of the photomultiplier tube
  and amplifier.
- Investigate the effects of voltage, gain, attenuation,
  and frequency on signal measurements.
- Calibrate pulse-height analyzer channels to photon energy.
- Determine spectral peak energies and detector resolution.
- Calculate Compton edge and backscattering energies.
- Investigate the inverse-square dependence of radiation intensity.
- Estimate the absolute intensity of a radioactive source.
- Determine mass attenuation coefficients for copper,
  aluminum, and lead.

## Experimental Apparatus

- NaI(Tl) scintillation detector
- Photomultiplier tube (PMT)
- Variable high-voltage power supply
- Signal amplifier
- Pulse-height analyzer (PHA)
- LabVIEW data acquisition software
- SRS DG645 Digital Delay Pulse Generator
- Analog and digital oscilloscopes
- Geiger counter
- Lead shielding and collimators
- Copper, aluminum, and lead absorbers

Incident gamma rays deposit energy within the scintillator,
producing lower-energy photons. These photons are converted
into electrical signals by the photomultiplier tube.

The pulse-height analyzer records the distribution of signal
amplitudes, allowing the reconstruction of gamma-ray energy
spectra after calibration.

## Computational Analysis Notebooks

### 1. Detector and Amplifier Characterization

[Detector_and_Amplifier_Characterization.ipynb](Detector_and_Amplifier_Characterization.ipynb)

This notebook investigates the influence of experimental
instrumentation parameters on the measured signal.

The analysis includes:

- Frequency-dependent detector response.
- Voltage-dependent peak positions and count measurements.
- Amplifier gain characterization.
- Linear and quadratic regression.
- Spectral peak identification.
- Comparison of experimental parameter configurations.

### 2. Preliminary Spectral Calibration

[Preliminary_Spectral_Calibration.ipynb](Preliminary_Spectral_Calibration.ipynb)

This notebook documents preliminary spectral measurements
and exploratory calibration procedures.

The analysis includes:

- Loading experimental pulse-height analyzer data.
- Identification of spectral peaks.
- Energy calibration using known gamma-ray energies.
- Preliminary comparisons of radioactive source spectra.
- Analysis of digitally generated signals.

### 3. Comprehensive Gamma Ray Spectroscopy Analysis

[Gamma_Ray_Spectroscopy_Analysis.ipynb](Gamma_Ray_Spectroscopy_Analysis.ipynb)

This notebook contains the principal computational analyses
associated with the written laboratory report.

The analysis includes:

- Background subtraction.
- Energy calibration of gamma-ray spectra.
- Spectral peak identification.
- Full width at half maximum (FWHM) measurements.
- Detector energy resolution.
- Compton edge and backscattering calculations.
- Experimental uncertainty propagation.
- Inverse-square-law fitting.
- Absolute radiation intensity calculations.
- Mass attenuation coefficient determination.
- Scientific visualization.

## Theoretical Framework

### Detector Energy Resolution

The energy resolution of the detector is characterized by
the ratio of the full width at half maximum of a spectral
peak to its corresponding photon energy:

$$
R=\frac{\mathrm{FWHM}}{E_\gamma}
$$

### Compton Scattering

The energy of a photon following Compton scattering is:

$$
E'=\frac{E}
{1+\frac{E}{m_ec^2}(1-\cos\theta)}
$$

For scattering through an angle of 180 degrees, the
backscattered photon energy becomes:

$$
E_{\mathrm{backscatter}}
=\frac{Em_ec^2}{m_ec^2+2E}
$$

The maximum energy transferred to the recoil electron
defines the Compton edge:

$$
E_{\mathrm{Compton}}
=\frac{2E^2}{m_ec^2+2E}
$$

These expressions are used to calculate expected spectral
features from theoretical and experimentally determined
photopeak energies.

### Radiation Attenuation

Gamma-ray attenuation through a material is described by:

$$
I=I_0e^{-\mu t}
$$

where $\mu$ is the linear attenuation coefficient and $t$
is the absorber thickness.

Taking the natural logarithm gives:

$$
\ln\left(\frac{I}{I_0}\right)=-\mu t
$$

The linear attenuation coefficient is determined through
regression, and the mass attenuation coefficient is
calculated using the material density $\rho$:

$$
\mathrm{MAC}=\frac{\mu}{\rho}
$$

## Experimental Results

### Calibrated Gamma-Ray Spectra

| Source | Measured peak energy (MeV) | FWHM (MeV) | Resolution |
|---|---:|---:|---:|
| Na-22, first peak | $0.546 \pm 0.023$ | 0.046 | 8.4% |
| Na-22, second peak | $1.261 \pm 0.026$ | 0.052 | 4.2% |
| Cs-137 | $0.697 \pm 0.023$ | 0.045 | 6.5% |
| Co-60, first peak | $1.176 \pm 0.032$ | 0.063 | 5.4% |
| Co-60, second peak | $1.311 \pm 0.029$ | 0.056 | 4.3% |

The apparent peak in the Mn-54 spectrum disappeared after
background subtraction. Its energy was also inconsistent
with the expected Mn-54 emission energy. Consequently,
this source was excluded from the energy-resolution analysis.

### Mass Attenuation Coefficients

Experimental mass attenuation coefficients were determined
for Na-22 and Cs-137 using three absorber materials.

All values are expressed in cm²/g.

| Material | Na-22 | Cs-137 |
|---|---:|---:|
| Copper (Cu) | $0.0702 \pm 0.0049$ | $0.0592 \pm 0.0035$ |
| Aluminum (Al) | $0.0821 \pm 0.0067$ | $0.0437 \pm 0.0019$ |
| Lead (Pb) | $0.156 \pm 0.024$ | $0.108 \pm 0.012$ |

### Absolute Radiation Intensity

Using experimental Cs-137 measurements and published
NaI detector efficiency values, the estimated absolute
intensity was:

$$
I_{\mathrm{absolute}}=63{,}123\pm358
\quad\mathrm{counts/min}
$$

### Inverse-Square-Law Investigation

The expected geometric dependence of radiation intensity
from an ideal point source is:

$$
I(r)\propto\frac{1}{r^2}
$$

Measurements were collected for Na-22 at varying
source-to-detector distances.

The experimental measurements did not closely follow the
expected inverse-square relationship. The influence of
collimation and deviations from ideal point-source geometry
were considered as possible explanations for the observed
discrepancies.

## Written Laboratory Report

[Gamma Ray Spectroscopy — Full Laboratory Report](Gamma_Ray_Experiment.pdf)

The report contains the theoretical background, experimental
methodology, instrumentation characterization, calibrated
spectra, scattering calculations, attenuation measurements,
uncertainty analysis, and interpretation of experimental results.

## Physics Concepts

- Nuclear physics and radioactive decay
- Beta decay and electron capture
- Electron-positron annihilation
- Gamma-ray spectroscopy
- Scintillation detection
- Photoelectric effect
- Compton scattering
- Photon-matter interactions
- Radiation attenuation
- Detector efficiency and energy resolution

## Computational and Experimental Skills

- Python
- NumPy
- SciPy
  - `scipy.signal.find_peaks`
  - `scipy.optimize.curve_fit`
- Matplotlib
- Jupyter Notebook
- LabVIEW data acquisition
- Signal processing
- Spectral analysis
- Linear and nonlinear regression
- Experimental uncertainty analysis
- Detector calibration
- Scientific instrumentation
- Scientific writing and LaTeX

## Experimental Data and Reproducibility

The notebooks preserve original experimental calculations,
numerical results, and scientific visualizations.

External experimental data are referenced through relative
paths within the `Data/` directory. Analyses requiring these
files depend on the availability of the original pulse-height
analyzer measurements.

Selected experimental measurements, including those used
for mass attenuation coefficient calculations, are stored
directly within the analysis notebooks.

## Academic Context

This experiment was conducted as part of PHYSICS 111B,
Advanced Experimentation Laboratory, at the University of
California, Berkeley.

[Return to PHYSICS 111B Repository](../)
