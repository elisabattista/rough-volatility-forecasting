# Research Methodology

## Research Background

The starting point of this research was the distinction between persistence and local irregularity in financial volatility.

The Comte–Renault framework introduces fractional dynamics to account for long-range dependence, while more recent rough volatility models focus on the irregular behaviour of volatility at short time scales.

My objective was to investigate the forecasting implications of these different modelling approaches. Rather than studying their derivative pricing applications, I focused on the prediction of future realised volatility.

## Forecasting Target

The analysis uses log-realised volatility:

$$
\ell_t = \frac{1}{2}\log(RV_t)
$$

where \(RV_t\) denotes daily realised variance.

The logarithmic transformation reduces the asymmetry of realised variance and provides a more suitable representation for regression-based forecasting.

The prediction target is \(\ell_{t+1}\), corresponding to a one-trading-day forecasting horizon.

## Benchmark Selection

HAR-RV was selected as the benchmark because of its established empirical performance and parsimonious representation of volatility persistence.

Its daily, weekly and monthly components capture volatility dynamics across different time scales without requiring an explicit fractional process.

This makes HAR-RV a useful reference against which to assess the predictive contribution of fractional features.

## Fractional and Rough Forecasting Specifications

The alternative specifications translate selected properties of continuous-time volatility models into discrete-time regression features.

- **Comte–Renault-inspired:** a weighted representation of historical log-volatility, with the weighting structure governed by a fractional exponent.
- **RFSV-inspired:** a fractional-memory specification parameterised by an estimated roughness exponent.
- **Rough Bergomi-inspired:** an extension incorporating both linear and quadratic transformations of the fractional volatility feature.

These specifications were designed for forecasting rather than structural calibration or derivative pricing.

## Hurst Exponent Estimation

Two approaches were explored:

- Variogram-based estimation and Geweke–Porter-Hudak estimation for the fractional specification.
- A distributional scaling criterion based on pairwise Kolmogorov–Smirnov distances for the rough specifications.

The latter examines how the distributions of normalised log-volatility increments vary across daily, weekly and monthly horizons.

The original roughness estimation was conducted over a restricted parameter grid. Its results should therefore be interpreted as estimates conditional on the assumed rough regime, rather than an independent statistical test of roughness.

## Model Selection and Evaluation

The original experiments used chronological training, validation and test partitions. Hyperparameters were selected according to validation performance.

QLIKE was chosen as the primary evaluation criterion because of its established use in volatility forecast comparison. Mean squared error on log-volatility was retained as a complementary measure.

The analysis also included rolling loss comparisons and Diebold–Mariano tests.

## Methodological Review

A subsequent review of the original implementation identified several areas requiring further investigation:

- Estimation of forecasting parameters using training data only.
- Consistent forecast origins, information sets and evaluation periods.
- Explicit identification of model versions and verification of target alignment.
- Statistical inference for the roughness estimator.
- Consistent parameter selection and refitting procedures.

These considerations are particularly important when comparing models with different memory structures and feature construction methods.

## Further Research

A direction I am particularly interested in is whether fractional features contain incremental predictive information beyond the daily, weekly and monthly components of HAR-RV.

This would shift the research question from replacing an established benchmark to investigating whether its forecasting performance can be improved through additional representations of volatility dynamics.

Other extensions include rolling parameter estimation, alternative forecasting horizons and high-frequency volatility analysis.
