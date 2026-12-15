# Automated Python Pipeline for Pre-processing and Standardizing High-Resolution Optical Spectra

**Course:** MAST920 — Data Analysis with Python (M.Sc. in Astronomy, CITEVA, Universidad de Antofagasta)  
**Author:** Renzo Joel Trujillo Díaz  
**Instructor:** Prof. Sara Turriziani  

---

## 1. Scientific Motivation & Objective

Submillimeter observations from the **ALMA ARKS** (*ALMA survey to Resolve exoKuiper belt Substructures*) Large Programme reveal fine debris-disk architectures (belts, gaps, and azimuthal asymmetries) around nearby FGK stars. Linking disk dynamics to host-star properties requires homogeneous, high-precision stellar parameters and chemical abundances derived via Equivalent Widths (EWs).

This repository provides a **deterministic, reproducible Python pipeline** that replaces interactive reduction workflows (e.g., IRAF/iSpec) to standardize raw and 1D archival spectra from multiple spectrographs into **continuum-normalized, rest-frame, standard-air spectra** ready for spectral synthesis and EW analysis.

---

## 2. Archival Dataset & Sample

The pipeline ingests and homogenizes multi-instrument spectra across four ALMA ARKS host stars:

| Target Star | Spectral Type ($T_{\mathrm{eff}}$) | Instrument & Archive | Native Format & Frame | Measured $v_r$ ($\mathrm{km\,s^{-1}}$) |
| :--- | :--- | :--- | :--- | :---: |
| **Solar Reference / HD 107146** | G2V ($\sim 5777\text{ K}$) | Keck HIRES (KOA) | 52 Échelle orders (Vacuum) | $+1.014$ |
| **HD 10647** | F9V ($\sim 6100\text{ K}$) | HARPS (ESO Phase 3 ADP) | Merged 1D, $3781\text{--}6912\text{ \AA}$ (Air) | $+27.616$ |
| **HD 61005** | G8V ($\sim 5500\text{ K}$) | FEROS (ESO Phase 3 ADP) | Merged 1D, $3564\text{--}9217\text{ \AA}$ (Air) | $+22.510$ |
| **HD 92945** | K1V ($\sim 5150\text{ K}$) | FEROS (ESO Phase 3 ADP) | Merged 1D, $3563\text{--}9216\text{ \AA}$ (Air) | $+22.635$ |

* **Data Citations:** Keck Observatory Archive (KOA, NASA/IPAC) and ESO Science Archive Facility (Phase 3 `ADP.*.fits` data products).

---

## 3. Pipeline Architecture & Core Modules

1. **Multi-Archive Data Ingestion (`load_koa_bintable`, `load_eso_adp`):**  
   Parses FITS binary tables and 1D primary/extension HDUs (`astropy.io.fits`, `astropy.table.Table`), squeezes `(1, N)` arrays, filters non-finite pixels (`NaN`/`Inf`), and enforces monotonically increasing wavelength arrays.
2. **Continuum Normalization (`normalize_continuum_chebyshev`, `normalize_merged_spectrum`):**  
   * *Order-by-order Échelle spectra:* Iterative asymmetric $\sigma$-clipping using `numpy.polynomial.Chebyshev.fit()` to prevent Runge edge oscillations, paired with a positive flux floor (`np.maximum(fit, 1e-8)`).
   * *Wide-band merged spectra ($>3000\text{ \AA}$):* Sliding-window Chebyshev fitting ($120\text{ \AA}$ windows, $80\text{ \AA}$ step) blended with smooth $\sin^2$ weights.
3. **Kinematic Alignment (`compute_radial_velocity`):**  
   Resamples spectra onto a uniform $\ln \lambda$ grid (`scipy.interpolate.interp1d`), computes the Cross-Correlation Function (`scipy.signal.correlate`) against a Kurucz Solar Atlas rest-frame template bounded to $|v_r| \le 150\text{ km\,s^{-1}}$, and extracts sub-pixel radial velocities via a 3-point parabolic peak fit.
4. **Vacuum-to-Air Calibration (`vac_to_air`):**  
   Applies the IAU standard refractive index conversion (Morton 2000) to align Keck HIRES vacuum wavelengths with ESO air-calibrated spectra and ESPRESSO line lists.
5. **Quality Control & Science-Ready Export:**  
   Filters low-signal orders using a dynamic SNR gate ($\text{median flux} \ge 500\text{ ADUs}$, retaining 48/52 Keck orders + 3 merged ESO spectra = **51 science-ready spectra**), cross-validates continuum placement against `iSpec`, and exports `#`-commented ASCII tables.

---

## 4. Installation & Reproducibility

### Prerequisites
* Python 3.9+
* Recommended: a clean `conda` or `venv` virtual environment

### Setup
```bash
git clone [https://github.com/RenzoTD/optical-spectra-preprocessing-pipeline.git](https://github.com/RenzoTD/optical-spectra-preprocessing-pipeline.git)
cd optical-spectra-preprocessing-pipeline
pip install -r requirements.txt
