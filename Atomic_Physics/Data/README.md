# Atomic Physics — Experimental Data

This directory contains original optical spectroscopy measurements
collected during the Atomic Physics experiment for PHYSICS 111B:
Advanced Experimentation Laboratory at the University of
California, Berkeley.

## Mercury and Hydrogen Spectroscopy

The `Emission_Spectra/` directory contains original emission spectra
acquired using a diffraction-grating monochromator,
photomultiplier tube, and LabVIEW data acquisition software.

Mercury emission spectra were collected under different
instrumentation configurations and wavelength sampling
intervals to establish the wavelength calibration of the
spectrometer.

Hydrogen emission spectra were subsequently collected to
characterize the Balmer series and experimentally determine
the Rydberg constant.

## Mercury Emission Spectra

| Dataset | Measurements | Wavelength range (Å) | Sampling interval (Å) |
|---|---:|---:|---:|
| [GoodEnoughMercury](2022_Data/GoodEnoughMercury) | 257 | 2980–8100 | 20 |
| [Mercury1kV100Rate](2022_Data/Mercury1kV100Rate) | 567 | 2998–8658 | 10 |
| [MercurySlow](2022_Data/MercurySlow) | 904 | 3465–7980 | 5 |
| [Mercury1kV50Rate](2022_Data/Mercury1kV50Rate) | 641 | 3900–7100 | 5 |
| [Mercury1.3kV20RateFullSpectrum](2022_Data/Mercury1.3kV20RateFullSpectrum) | 2001 | 3600–7600 | 2 |

## Hydrogen Emission Spectra

| Dataset | Measurements | Wavelength range (Å) | Sampling interval (Å) |
|---|---:|---:|---:|
| [Hydrogen_1kV50Rate](2022_Data/Hydrogen_1kV50Rate) | 661 | 3720–7020 | 5 |
| [Hydrogen1.2k20Rate](2022_Data/Hydrogen1.2k20Rate) | 257 | 3720–4232 | 2 |
| [Hydrogen1.3kV20RateLowspec](2022_Data/Hydrogen1.3kV20RateLowspec) | 401 | 3840–4640 | 2 |
| [Hydrogen1.3kV20Rate3850_4340](2022_Data/Hydrogen1.3kV20Rate3850_4340) | 251 | 3840–4340 | 2 |

The wavelength ranges in these tables are rounded to the
nearest ångström. Original numerical precision is preserved
in the data files.

## Data Format

The datasets are stored as tab-separated plain-text files
with the following columns:

| Column | Description |
|---|---|
| `Wavelength` | Measured wavelength in ångströms |
| `intensity` | Recorded detector signal |

The original filenames retain the experimental acquisition
configuration identifiers.

## Loading the Experimental Data

From the Atomic_Physics directory, the datasets can be
loaded using Pandas:

```python
from pathlib import Path
import pandas as pd

data_dir = Path("Data") / "Emission_Spectra"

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

These datasets support:

- Optical emission spectrum visualization.
- Spectral peak identification.
- Full width at half maximum (FWHM) calculations.
- Spectrometer wavelength calibration.
- Polynomial regression and residual analysis.
- Air-to-vacuum wavelength conversions.
- Hydrogen Balmer series identification.
- Experimental determination of the Rydberg constant.
- Experimental uncertainty propagation.

## Fabry–Pérot Interferometer Images

The `Interferometer_Images/` directory contains original experimental
images acquired during the investigation of Zeeman splitting
in the helium emission spectrum.

Interference fringes were recorded under different applied
magnetic field strengths to investigate the splitting of atomic
energy levels and the corresponding changes in the optical
interference pattern.

### Image Specifications

| Property | Description |
|---|---|
| File format | BMP |
| Image dimensions | 640 × 480 pixels |
| Color mode | 8-bit grayscale |
| Data type | Original experimental interferometric images |

The original filenames preserve recorded experimental
configuration identifiers, including applied voltage,
current, and magnetic field strength where available.

### Computational Applications

The interferometric images support:

- Scientific image processing and visualization.
- Pixel intensity analysis.
- Radial intensity profile extraction.
- Interference fringe identification.
- Analysis of magnetic-field-dependent spectral splitting.
- Investigation of the normal Zeeman effect.
- Experimental estimation of the Bohr magneton.

### Loading Interferometer Images

From the Atomic_Physics directory, individual images can
be loaded and visualized using Python:

```python
from pathlib import Path
import matplotlib.pyplot as plt

image_dir = Path("Data") / "Interferometer_Images"

image = plt.imread(image_dir / "30G_0V_0I.bmp")

plt.imshow(image, cmap="gray")
plt.colorbar(label="Pixel intensity")
plt.title("Fabry–Pérot Interference Fringes")
plt.show()
```

### Data Preservation

The original BMP images and acquisition filenames are
preserved without modification.

Selected images converted to PNG format may be included
in the experiment's Figures directory for visualization
and presentation purposes.


## Associated Research Materials

- [Atomic Spectroscopy and Zeeman Analysis](../Atomic_Spectroscopy_and_Zeeman_Analysis.ipynb)
- [Full Laboratory Report](../Atomic_Physics_Experiment.pdf)

## Data Preservation

All 5,940 experimental measurements are preserved in their
original files, including their original numerical precision,
column names, filenames, and acquisition order.

[Return to Atomic Physics Experiment](../)
