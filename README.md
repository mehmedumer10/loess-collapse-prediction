<p align="center"><img src="docs/images/banner.jpg" alt="Loess collapse prediction banner" width="100%"></p>

# Loess collapse prediction

Loess, a wind-blown silt, can lose much of its volume when it gets wet under load. This research predicts the collapsibility coefficient of remoulded loess from three measurements (moisture content, dry density and applied pressure) and attaches an honest uncertainty to every prediction.

<p align="center"><img src="docs/images/how-it-works.png" alt="How Loess collapse prediction works" width="100%"></p>

## Data

The Ili Valley remoulded loess dataset: 235 records from 47 test curves, each measured at 5 pressures. About a third of the records show little or no collapse, and 40 are exactly zero, so the response is floor-censored.

## Method

| Step | Detail |
| --- | --- |
| Diagnostics | Repeated-curve structure, exact zeros and monotone trends with pressure |
| Validation | Repeated group k-fold: all records from one curve stay on the same side of the split |
| Model | Hurdle model: a classifier decides whether collapse happens, a regressor sizes it, with monotone constraints |
| Tuning | Bayesian optimisation, particle swarm, genetic algorithm and grey wolf, compared on equal budgets |
| Uncertainty | Group-split conformal intervals, quantile forests, Gaussian process and NGBoost |
| Interpretation | SHAP, grouped permutation importance, partial dependence and Sobol indices |
| Statistics | Friedman, Nemenyi and Wilcoxon tests with Holm correction |
| External check | Validation on an independent Lanzhou loess dataset |

## Status

This is active research. Code will be released after the paper is published; this page describes the scope and method so the work can be discussed. For questions or collaboration, open an issue or email mehmedumer10@gmail.com.

## Author

Muhammad Umer Khan, [Neurals Solutions](https://neuralssolutions.com) · [Kaggle](https://www.kaggle.com/mehmedumer0028)
