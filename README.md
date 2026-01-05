
<!-- README.md is generated from README.Rmd. Please edit that file -->

# `{Apptool}`

<!-- badges: start -->

<!-- badges: end -->

## Installation

You can install the development version of `{Apptool}` like so:

``` r
# FILL THIS IN! HOW CAN PEOPLE INSTALL YOUR DEV PACKAGE?
```

## Run

You can launch the application by running:

``` r
Apptool::run_app()
```

## About

You are reading the doc about version : 0.0.0.9000

This README has been compiled on the

``` r
Sys.time()
#> [1] "2026-01-05 18:13:16 CET"
```

Here are the tests results and package coverage:

``` r
devtools::check(quiet = TRUE)
#> ══ Documenting ═════════════════════════════════════════════════════════════════
#> ℹ Installed roxygen2 version (7.3.3) doesn't match required (7.1.1)
#> ✖ `check()` will not re-document this package
#> ── R CMD check results ───────────────────────────────── Apptool 0.0.0.9000 ────
#> Duration: 22.4s
#> 
#> ❯ checking DESCRIPTION meta-information ... ERROR
#>   Champ Description incorrect : il doit contenir une ou plusieurs phrases complètes.
#> 
#> 1 error ✖ | 0 warnings ✔ | 0 notes ✔
#> Error: R CMD check found ERRORs
```

``` r
covr::package_coverage()
#> Apptool Coverage: 0.00%
#> R/app_config.R: 0.00%
#> R/app_ui.R: 0.00%
#> R/run_app.R: 0.00%
```
