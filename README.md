# FCLogit

`FCLogit` provides an R/Rcpp implementation of conditional logistic regression for stratified binary data, with optional Firth-type bias correction.

The implementation supports:

- exact Howard--Gail (HG) recursions for small or moderate strata;
- saddlepoint approximation (SP) for larger or numerically challenging strata;
- a hybrid mode that chooses HG or SP separately for each stratum;
- individual-level and grouped-data input formats.

This repository is currently organized as a research-code prototype rather than a formal R package.

## Files

- `fclogit_wrapper.R`: R wrapper functions, preprocessing, model fitting, and summary methods.
- `fclogit_hg_sp.cpp`: Rcpp/RcppArmadillo backend for HG, SP, and hybrid score equations.
- `example.R`: examples for simulation, ordinary conditional logistic regression, Firth correction, hybrid switching, and grouped data.

## Requirements

The code requires the following R packages:

```r
install.packages(c("Rcpp", "RcppArmadillo", "nleqslv", "MASS"))
