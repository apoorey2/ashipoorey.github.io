
---
layout: page
title: "Changing-Look AGN: Time-Domain Photometric Analysis"
---

**University of Illinois Urbana-Champaign**

**Research Advisors:** Prof. K. Decker French and Margaret Verrico

**Status:** Ongoing Research | Senior Thesis

## Research Overview

Changing-look active galactic nuclei (CL-AGN) exhibit dramatic changes in their spectral features over relatively short timescales, potentially driven by changes in accretion onto their central supermassive black holes or obscuration.

This project investigates the photometric variability of AGN using time-domain observations from the Zwicky Transient Facility (ZTF). The primary objective is to distinguish intrinsic stochastic AGN variability from changing-look transitions, characterize transition and recurrence timescales, and identify potential changing-look AGN candidates through their photometric signatures.

Understanding these transitions provides insight into accretion physics, the duty cycles of supermassive black holes, and the broader connection between black hole activity and galaxy evolution.

## Data and Methodology

### Observational Light Curve Analysis

- Retrieval and processing of archival ZTF g-band photometric light curves.
- Photometric quality filtering, signal-to-noise selection, and sigma-clipping of observational outliers.
- Analysis of observational cadence, temporal baselines, photometric uncertainties, and sampling limitations.
- Characterization of intrinsic AGN variability using Gaussian process modeling.

### Damped Random Walk (DRW) Modeling

- Modeling stochastic AGN variability using a Damped Random Walk (DRW), a Gaussian process commonly used to describe quasar variability.
- Fitting observational light curves using EzTao to estimate characteristic variability timescales and asymptotic structure function amplitudes.
- Characterizing the empirical distributions and correlations of DRW parameters across the AGN sample.
- Investigating the reliability of recovered variability parameters in relation to observational cadence, signal-to-noise ratio, and photometric scatter.

### Simulated Changing-Look AGN Light Curves

- Generating synthetic AGN light curves using DRW models informed by observationally derived variability parameters.
- Injecting synthetic brightening and fading transitions into stochastic light curves to reproduce potential photometric signatures of changing-look events.
- Simulating transitions with varying amplitudes, durations, and recurrence timescales.
- Incorporating observational noise, irregular sampling, and seasonal gaps to reproduce realistic ZTF observing conditions.
- Comparing simulated changing-look light curves with ordinary stochastic AGN variability.

## Current Research Objectives

- Develop a statistically motivated framework for distinguishing changing-look transitions from intrinsic AGN variability.
- Investigate the detectability of transitions under different observational conditions.
- Characterize the timescales, amplitudes, and recurrence patterns of changing-look events.
- Identify potential CL-AGN candidates for further spectroscopic investigation.
- Constrain the activity timescales of accreting supermassive black holes.

## Research Tools

Python, NumPy, Pandas, SciPy, Astropy, AstroML, EzTao, Matplotlib, Gaussian Process Modeling, and Statistical Time-Series Analysis.

*This research is ongoing and contributes toward my senior thesis.*
