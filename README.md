# Heatwaves in Brest, 1940 → 2100

Statistical analysis of heatwaves in Brest (France) from 85 years of ERA5 reanalysis data, and
probabilistic projections of annual temperature extremes up to 2100 under three IPCC CO2 scenarios
(SSP1-2.6, SSP2-4.5, SSP5-8.5).

Group mini-project, MCE / SMA course, IMT Atlantique (2026). The notebook is written in French.
It was developed as a group on Google Colab and imported to GitHub after completion.

![Probabilistic projections of the annual maximum temperature in Brest](figures/08_tmax_projections.png)

## Key results

| Scenario | Median annual max in 2100 | 90 % interval | P(> 40 °C in 2100) | P(> 40 °C at least once, 2026–2100) |
|---|---|---|---|---|
| SSP1-2.6 | 26.5 °C | 22.8 – 30.1 °C | ~0 % | ~0 % |
| SSP2-4.5 | 28.6 °C | 24.6 – 32.5 °C | ~0 % | ~0 % |
| SSP5-8.5 | 33.0 °C | 27.7 – 38.3 °C | 1.5 % | 8 % |

- **Heatwaves are becoming more frequent.** Days above the seasonal 90 % quantile rose from about
  25 per year in the 1960s–70s to about 73 per year over 2020–2025. The most intense episode was July 2022
  (+7.7 °C above the seasonal median for 3 days).
- **The 2022 record (34.2 °C) is exceeded about one year in three by 2100 under SSP5-8.5.**
- **Warming is asymmetric.** Hot extremes respond about 2.3 times faster to CO2 forcing than cold ones
  (+1.4 vs +0.6 °C per W/m²): the ocean keeps Brest's winters mild.

## Method

1. **Heatwave detection (1940–2025).** A heatwave is a run of consecutive days above the day-of-year
   90 % quantile (smoothed over 30 days). Its intensity is the mean anomaly relative to the seasonal median.
2. **Choice of covariate.** CO2 enters through its radiative forcing, F = 5.35 ln(CO2 / 280) W/m².
   A quadratic CO2 term fits the past equally well but extrapolates to an implausible 48 °C in 2100,
   so it was rejected.
3. **Annual maximum: Bayesian linear regression** (scikit-learn `BayesianRidge`), T = w0 + w1 F + ε.
   Fitted model: T = 23.8 + 1.41 F, with σ = 2.2 °C. The residuals are checked for normality,
   independence and constant variance. 5,000 Monte Carlo trajectories per scenario combine parameter
   uncertainty and year-to-year weather noise.
4. **Annual minimum: non-stationary GEV** (extreme value distribution whose location depends on F),
   fitted by maximum likelihood with PyTorch, with bootstrap uncertainty.
5. **Bonus: conditional diffusion model (DDPM, PyTorch).** The network learns only the shape of the
   distribution, and CO2 shifts it linearly. An unconstrained network extrapolated absurdly far outside
   the observed CO2 range. The diffusion model agrees with the GEV on medians and on the forcing effect,
   and differs on rare cold extremes, which shows the uncertainty due to the choice of model.

## Figures

| | |
|---|---|
| ![Seasonal cycle](figures/01_seasonal_cycle.png) | ![Bayesian regression](figures/06_bayesian_regression.png) |
| ![Distribution of the annual maximum in 2100](figures/09_tmax_distribution_2100.png) | ![Annual minimum in 2100, diffusion model](figures/13_tmin_distribution_2100_diffusion.png) |

All 13 figures are in [`figures/`](figures/). Their labels are in French.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook brest_heatwaves.ipynb
```

The data is in [`data/`](data/): daily mean temperature in Brest (ERA5, 1940–2025), annual extremes,
and global CO2 concentration under the three SSP scenarios to 2100.

The GEV bootstrap and the diffusion-model ensemble take a few minutes on CPU. A GPU (for example on
Google Colab) speeds up the diffusion part.

## Team

Etienne Bertin, Mael Bourhis, Amaury Janin, Anthony Der Kevorkian, Lucas Ozel.
