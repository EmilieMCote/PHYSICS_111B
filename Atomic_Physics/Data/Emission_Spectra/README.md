# Mercury and Hydrogen Emission Spectra

**UC Berkeley — PHYSICS 111B: Advanced Experimentation Laboratory**

## Overview

This directory contains original optical spectroscopy measurements
of mercury and hydrogen acquired using a diffraction-grating
monochromator, photomultiplier tube (PMT), and LabVIEW data
acquisition software.

The mercury emission spectra were used to establish the wavelength
calibration of the spectrometer. The calibrated spectrometer was
subsequently used to characterize the Balmer series of hydrogen
and experimentally determine the Rydberg constant.

## Mercury Emission Data

| Dataset | Measurements | Wavelength range (Å) | Sampling interval (Å) |
|---|---:|---:|---:|
| [GoodEnoughMercury](GoodEnoughMercury) | 257 | 2980–8100 | 20 |
| [Mercury1kV100Rate](Mercury1kV100Rate) | 567 | 2998–8658 | 10 |
| [MercurySlow](MercurySlow) | 904 | 3465–7980 | 5 |
| [Mercury1kV50Rate](Mercury1kV50Rate) | 641 | 3900–7100 | 5 |
| [Mercury1.3kV20RateFullSpectrum](Mercury1.3kV20RateFullSpectrum) | 2001 | 3600–7600 | 2 |

## Hydrogen Emission Data

| Dataset | Measurements | Wavelength range (Å) | Sampling interval (Å) |
|---|---:|---:|---:|
| [Hydrogen_1kV50Rate](Hydrogen_1kV50Rate) | 661 | 3720–7020 | 5 |
| [Hydrogen1.2k20Rate](Hydrogen1.2k20Rate) | 257 | 3720–4232 | 2 |
| [Hydrogen1.3kV20RateLowspec](Hydrogen1.3kV20RateLowspec) | 401 | 3840–4640 | 2 |
| [Hydrogen1.3kV20Rate3850_4340](Hydrogen1.3kV20Rate3850_4340) | 251 | 3840–4340 | 2 |

## Data Format

The datasets are stored as tab-separated plain-text files
without file extensions.

| Column | Description |
|---|---|
| `Wavelength` | Measured wavelength in ångströms |
| `intensity` | Recorded detector signal |

The original filenames preserve experimental acquisition
configuration identifiers, including voltage and scan-rate
settings where recorded.

## Loading the Data

From the Atomic_Physics directory:

```python
from pathlib import Path
import pandas as pd

data_dir = Path("Data") /  "Emission_Spectra"

mercury = pd.read_csv(
    data_dir / "Mercury1.3kV20RateFullSpectrum",
    sep="\t"
)

hydrogen = pd.read_csv(
    data_dir / "Hydrogen_1kV50Rate",
    sep="\t"
)
```

## Computational Applications

- Optical emission spectrum visualization
- Automated spectral peak detection
- Full width at half maximum (FWHM) calculations
- Spectrometer wavelength calibration
- Polynomial regression and residual analysis
- Air-to-vacuum wavelength conversions
- Hydrogen Balmer series identification
- Experimental determination of the Rydberg constant
- Experimental uncertainty propagation

## Data Preservation

The original experimental measurements, filenames, numerical
precision, and acquisition order are preserved without
modification.

## Associated Materials

- [Atomic Spectroscopy and Zeeman Analysis](../../Atomic_Spectroscopy_and_Zeeman_Analysis.ipynb)
- [Full Laboratory Report](../../Atomic_Physics_Experiment.pdf)
- [Return to Experimental Data](../)
