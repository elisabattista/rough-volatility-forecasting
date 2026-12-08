# From Fractional to Rough Volatility: An Empirical Forecasting Study

Master's thesis in Financial Risk and Data Analysis — Sapienza University of Rome, 2025.

## Motivation

Rough volatility models have changed the way volatility dynamics are understood and modelled in quantitative finance. However, a model that provides a more realistic description of volatility does not necessarily produce better forecasts.

This project investigates whether incorporating fractional and rough dynamics into volatility forecasting improves predictive accuracy relative to a simpler econometric benchmark, the HAR-RV model.

## Data

The empirical analysis uses daily realised variance (`rv5_ss`) from the [Oxford-Man Realized Library](https://realized.oxford-man.ox.ac.uk/), covering six equity indices between 2000 and 2018:

| Index | Market |
|---|---|
| EURO STOXX 50 | Eurozone |
| FTSE 100 | United Kingdom |
| S&P 500 | United States |
| NASDAQ Composite | United States |
| Nikkei 225 | Japan |
| Hang Seng | Hong Kong |

The forecasting target is next-day log-realised volatility, defined as half the logarithm of realised variance.

## Methodology

Four forecasting specifications are considered:

| Model | Forecasting approach |
|---|---|
| HAR-RV | Autoregressive regression using daily, weekly and monthly volatility components |
| Comte–Renault-inspired | Fractional-memory regression with a power-law weighting structure |
| RFSV-inspired | Fractional regression parameterised by an estimated roughness exponent |
| Rough Bergomi-inspired | Nonlinear extension incorporating linear and quadratic fractional features |

The fractional and rough specifications are discrete-time forecasting approximations inspired by the corresponding stochastic volatility models, rather than full structural implementations.

The empirical analysis includes Hurst exponent estimation through a Kolmogorov–Smirnov distributional scaling criterion, fractional feature construction, regularised regression and hyperparameter selection using chronological training and validation samples.

Forecasting performance is evaluated using:

- **QLIKE:** the primary loss function, applied to realised variance forecasts.
- **MSE:** mean squared error on log-realised volatility.
- **Diebold–Mariano test:** statistical comparison of predictive accuracy.

Time-varying forecasting performance is also examined through rolling loss analysis.

## Empirical Findings

In the original experiments, HAR-RV achieved the lowest QLIKE loss in five of the six equity indices. The Hang Seng Index was the exception, with all three alternative specifications recording lower losses than the benchmark.

These results suggest that incorporating fractional dynamics does not necessarily improve daily volatility forecasts. They also raise a further question: whether fractional features provide additional predictive information when combined with, rather than substituted for, established econometric models.

## Research Status

This repository documents the original master's thesis. The empirical implementation is currently under methodological review, particularly with respect to temporal alignment, training-only parameter estimation and statistical forecast comparison.

The original findings are retained for reference pending a revised and fully reproducible evaluation.

## Repository Structure

- `notebooks/` — Data preparation, parameter estimation and forecasting models.
- `figures/` — Empirical results and forecast visualisations.
- `TESI_ELISA.pdf` — Full master's thesis, including theoretical background and empirical analysis.
- `PRESENTATION.pdf` — Thesis defence presentation.
- `Project_Overview.md` — Additional research context.

## Tools

Python · NumPy · pandas · SciPy · scikit-learn · Matplotlib · Jupyter Notebook

## Author

**Elisa Battista**

MSc Financial Mathematics (2026–Present), University College London
MSc Financial Risk and Data Analysis (2025), Sapienza University of Rome

Research interests: quantitative finance, stochastic volatility, fractional processes and financial time-series modelling.

[LinkedIn](https://www.linkedin.com/in/elisa-battista-qf/) | [GitHub](https://github.com/elisabattista)
