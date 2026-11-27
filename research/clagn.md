
---
layout: page
title: Changing-Look AGN Transitions with ZTF Light Curves
---

Investigating the photometric signatures of changing-look active galactic nuclei (CL-AGN) using time-domain observations from the Zwicky Transient Facility (ZTF) and developing machine learning methods to distinguish changing-look transitions from intrinsic stochastic AGN variability.

**University of Illinois Urbana-Champaign**

**Research Advisors:** Prof. K. Decker French and Margaret Verrico

**Status:** Ongoing Research 

## Research Overview

Changing-look active galactic nuclei (CL-AGN) exhibit dramatic spectral transformations between Type 1 and Type 2 AGN, characterized by the appearance or disappearance of broad emission lines on timescales of months to years. These transitions challenge the orientation-based explanation of the standard AGN unification model and provide insight into the accretion processes of supermassive black holes.

The primary objective of this project is to construct a realistic set of simulated AGN light curves, with and without changing-look transitions, to train a machine learning model capable of identifying these events in observational photometric data.

## Research Methodology

### Modeling Intrinsic AGN Variability

- Simulating stochastic AGN variability using Damped Random Walk (DRW) models.
- Characterizing intrinsic variability through the characteristic damping timescale (τ) and asymptotic structure function amplitude (SF∞).
- Generating matched pairs of light curves with and without changing-look transitions, including both noiseless and noisy realizations.

### Modeling Changing-Look Transitions

- Developing a smoothed five-piece linear function to simulate changing-look transitions, incorporating a baseline, rising phase, plateau, declining phase, and return to baseline.
- Simulating transitions across a range of amplitudes and durations.
- Injecting synthetic transitions into stochastic AGN light curves to construct labeled machine learning training datasets.

![Simulated AGN Light Curve and Changing-Look Transition](../assets/lightcurve.png)

*Example of a simulated AGN light curve and an injected changing-look transition superimposed on intrinsic stochastic variability.*

### Observationally Informed Simulations

- Querying archival ZTF g-band photometric light curves of known AGN.
- Incorporating actual ZTF observation times to reproduce realistic observational cadence, irregular sampling, and seasonal gaps.
- Processing observational light curves through photometric quality filtering and sigma-clipping.
- Incorporating observational noise and photometric uncertainties into simulated light curves.

![Simulated Light Curves with Observational Gaps](../assets/obs_gaps.png)

*Simulated AGN light curves incorporating actual ZTF observation times to reproduce realistic observational sampling and gaps.*

### DRW Parameter Estimation and Statistical Analysis

- Comparing methods for characterizing intrinsic AGN variability, including qso_fit and EzTao.
- Fitting Damped Random Walk models directly to observational ZTF light curves using EzTao.
- Constructing empirical distributions of characteristic damping timescales, asymptotic structure function amplitudes, and mean magnitudes to inform realistic simulations.
- Investigating correlations between recovered variability parameters and observational properties.
- Evaluating the effects of photometric uncertainties, signal-to-noise ratios, observational cadence, and measurement noise on the recovery of intrinsic variability parameters.

<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 15px; align-items: center;">
    <img src="../assets/params.png"
         alt="DRW Parameter Distributions"
         style="width: 48%; min-width: 250px;">
    <img src="../assets/sfinf_param.png"
         alt="Asymptotic Structure Function Amplitude Analysis"
         style="width: 48%; min-width: 250px;">
</div>

*Analysis of DRW variability parameters recovered from observational ZTF light curves, including characteristic damping timescales, asymptotic structure function amplitudes, and their relationship with mean g-band magnitude.*

## Current Research and Future Directions

My current work focuses on refining the observationally derived DRW parameter distributions and investigating the effects of measurement noise and observational sampling on the recovery of characteristic AGN variability timescales.

The next stage of this project involves:

- Finalizing empirical DRW parameter distributions derived from observational AGN light curves.
- Generating realistic simulated light curves using observationally derived parameters.
- Developing a Gaussian process-based machine learning approach to detect changing-look transitions.
- Training and validating the model using simulated light curves with and without transitions.
- Applying the trained model to observational ZTF light curves to identify potential changing-look AGN candidates.

The broader scientific motivation is to improve the identification of changing-look AGN in time-domain surveys and advance our understanding of accretion variability, supermassive black hole activity, and AGN duty cycles.

## Research Tools and Techniques

- Python, NumPy, Pandas, SciPy, Astropy, and Matplotlib
- AstroML and EzTao
- Damped Random Walk Modeling
- Gaussian Process Modeling
- Statistical Time-Series Analysis
- Photometric Data Analysis
- Scientific Simulations
- Machine Learning

