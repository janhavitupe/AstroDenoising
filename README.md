📘 README.md (Clean & Professional)
# AstroDenoising

AstroDenoising is a structured study of classical denoising techniques applied to astronomical images, focusing on how different object classes respond to noise reduction methods.

## Project Objectives
- Analyze noise characteristics in astronomical images
- Evaluate denoising effects on stars, nebulae, galaxies, and star clusters
- Compare Gaussian filtering and Non-Local Means (NLM)
- Preserve scientific integrity while reducing noise

## Project Structure


notebooks/
├── 01_preprocessing_and_noise_analysis.ipynb
├── 02_star_psf_analysis.ipynb
├── 03_nebula_denoising_analysis.ipynb
└── 04_cluster_denoising_analysis.ipynb

data/
├── galaxies/
├── nebulae/
└── clusters/

results/
├── background_subtracted/
├── denoised/
└── comparisons/


## Methods Used
- Background estimation and subtraction
- Gaussian denoising
- Non-Local Means denoising
- PSF intensity profiling
- FWHM measurement
- Noise statistics and SNR analysis
- Star proxy counting for cluster evaluation

## Key Findings
- PSF shape remains stable under careful denoising
- Gaussian filtering is effective for diffuse nebulae
- NLM preserves stars and crowded cluster structures better
- Denoising must be structure-aware for astronomical validity

## Dependencies
- Python 3.x
- numpy
- matplotlib
- opencv-python
- scikit-image
- scipy
- jupyter
