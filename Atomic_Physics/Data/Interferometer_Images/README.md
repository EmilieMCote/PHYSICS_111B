# Fabry–Pérot Interferometer Images

**UC Berkeley — PHYSICS 111B: Advanced Experimentation Laboratory**

## Overview

This directory contains original experimental interferometric
images acquired during the investigation of the Zeeman effect
in the atomic emission spectrum of helium.

A Fabry–Pérot interferometer was used to observe changes in
optical interference fringes under varying magnetic field
strengths.

The splitting and subsequent overlap of interference fringes
provide experimental information about magnetic-field-induced
energy-level splitting.

## Experimental Objectives

- Investigate the normal Zeeman effect.
- Observe magnetic-field-dependent interference fringe splitting.
- Identify fringe doubling and overlap.
- Characterize changes in optical interference patterns.
- Experimentally estimate the Bohr magneton.

## Image Specifications

| Property | Description |
|---|---|
| File format | BMP and FITS |
| Image dimensions | 640 × 480 pixels |
| Color mode | 8-bit grayscale |
| Pixels per image | 307,200 |
| Data type | Original experimental interferometric images |

The original acquisition filenames retain experimental
configuration identifiers, including voltage, current,
and magnetic field strength where recorded.

## Representative Experimental Images

| File | Recorded configuration |
|---|---|
| [30G_0V_0I.bmp](30G_0V_0I.bmp) | 30 G, zero applied voltage and current |
| [650G_10V_0.65.bmp](650G_10V_0.65.bmp) | 650 G |
| [20V_1.5A_1kG.bmp](20V_1.5A_1kG.bmp) | 1 kG |
| [12V_.89a_1.1kG.bmp](12V_.89a_1.1kG.bmp) | 1.1 kG |
| [12.2V_8.1a_1400G.bmp](12.2V_8.1a_1400G.bmp) | 1400 G |
| [17.5V_1.15a_2.2G.bmp](17.5V_1.15a_2.2G.bmp) | Original acquisition label retained |
| [20V_1.5a_2.6kG.bmp](20V_1.5a_2.6kG.bmp) | 2.6 kG |
| [take2of10V.bmp](take2of10V.bmp) | Additional 10 V acquisition |
| [take20V.bmp](take20V.bmp) | Additional 20 V acquisition |

## Loading and Visualizing Images

From the Atomic_Physics directory:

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
## FITS Image Data

Additional helium interferometric images are provided in the
Flexible Image Transport System (FITS) format, generated using
ImageJ.

These images support the computational investigation of the
Zeeman effect, including comparisons of interference patterns
with and without an applied magnetic field, radial intensity
profile extraction, and interference fringe analysis.

The FITS images can be loaded directly using Astropy:

```python
from pathlib import Path
from astropy.io import fits

image_dir = Path("Data") / "Interferometer_Images"
image = fits.getdata(image_dir / "ZeemanHe.fits")
```

Original acquisition filenames and experimental configuration
labels have been retained.


## Computational Applications

- Scientific image processing
- Pixel intensity analysis
- Radial intensity profile extraction
- Interference fringe identification
- Analysis of spectral splitting
- Comparison of magnetic field configurations
- Experimental estimation of the Bohr magneton

## Physics Concepts

- Fabry–Pérot interferometry
- Optical interference
- Zeeman splitting
- Atomic energy-level structure
- Magnetic dipole interactions
- Angular momentum
- Landé g-factors

## Data Preservation

The original BMP images are preserved without modification
to maintain the integrity and provenance of the experimental
measurements.

Original acquisition filenames and experimental configuration
labels have been retained.

## Associated Materials

- [Atomic Spectroscopy and Zeeman Analysis](../../Atomic_Spectroscopy_and_Zeeman_Analysis.ipynb)
- [Bohr Magneton Estimation](../../Bohr_Magneton_Estimation.ipynb)
- [Full Laboratory Report](../../Atomic_Physics_Experiment.pdf)
- [Return to Experimental Data](../)
