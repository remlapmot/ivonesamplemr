# ivonesamplemr Stata package

One-sample Mendelian randomization (MR) / instrumental variable (IV) analyses in Stata.

* [Latest updates](#latest-updates)
* [Description](#description)
* [Installation](#installation)

## Latest updates

* November 2026:
  - With thanks to Prof. Kit Baum **ivonesamplemr** is now available on SSC
  - New `ivfsw` postestimation command, which calculates the Sanderson and Windmeijer (2016) conditional F-statistics after `ivregress` or `ivreg2`
  - New `estmethod()` option for `ivmsmm`, which adds the `gmm`, `tsls`, and `tslsalt` estimation methods of the multiplicative structural mean model. The default, `estmethod(gmmalt)`, is the previous behaviour, i.e. a wrapper to `ivpoisson`. These are the same methods, giving the same estimates, as the `msmm()` function in the R package [OneSampleMR](https://CRAN.R-project.org/package=OneSampleMR)
* October 2026:
  - Document that Stata 13 or later is required, and add a `version 13` statement to `ivmsmm`
  - `ivtsps`, `ivtsri`, and `ivlsmm` now only report the exponentiated causal effect estimates for the exposure, labelled with the exposure's variable name. Previously `ivtsri` also reported the coefficient of the first stage residuals (`b2`), and `ivlsmm` the coefficients of any covariates, as causal effect estimates
* July 2026:
  - Bug fixes
* May 2026:
  - Fix some typos
  - Reran certification scripts under StataNow 19.5
* September 2025:
  - Reran certification scripts under StataNow 19.5
* May 2025:
  - Reran certification scripts under StataNow 18.5
* July 2024:
  - Amend legend position in `ivmw` and `ivxtile` to use the 6 o'clock position as per in Stata 17 and earlier
* January 2024:
  - Reran certification scripts under Stata 18.0
* August 2023:
  - Added a record of the Stata version in the certification scripts
* April 2023:
  - The images in the package website now have accompanying alt text descriptions
  - Checked the certification scripts run under the latest Stata 17.0
  - Rewrote the website using [Quarto](https://quarto.org/)
* February 2023:
  - Updated the R Markdown code generating the website to use the CRAN version of the [**Statamarkdown**](https://cran.r-project.org/package=Statamarkdown) package
* November 2022:
  - For an example Mendelian randomization analysis using **ivonesamplemr** please see Madley-Dowd et al., Maternal vitamin D during pregnancy and offspring autism and autism-associated traits: a prospective cohort study, Molecular Autism, 2022, [here](https://doi.org/10.1186/s13229-022-00523-4)
* February 2022:
  - Ran cscripts under Stata 17.0
  - **ivonesamplemr** now has a website <https://remlapmot.github.io/ivonesamplemr/>

## Description

The package includes implementations of:

* additive structural mean model: see `help ivasmm`
* logistic structural mean model: see `help ivlsmm`
* multiplicative structural mean model, with several estimation methods: see `help ivmsmm`
* two-stage predictor substitution estimators: see `help ivtsps`
* two-stage residual inclusion estimators: see `help ivtsri`
* moving window (a.k.a. sliding/rolling window) versions of these estimators: see `help ivmw`
* performing estimation within quantiles of the first stage residuals: see `help ivxtile`
* the Sanderson and Windmeijer (2016) conditional F-statistic for models with multiple exposures: see `help ivfsw`

The `ivtsps` and `ivtsri` commands implement the following link functions for the second stage model: 

* identity (i.e. linear regression) - for a binary outcome this estimates a causal risk difference 
* logadd (log additive, i.e. Poisson/log-binomial regression) and logmult (log multiplicative, i.e. gamma regression) - for a binary outcome these estimate a causal risk ratio
* logit (i.e. logistic regression) - for a binary outcome this estimates a causal odds ratio

## Installation

**ivonesamplemr** requires Stata 13 or later (`ivmsmm` uses `ivpoisson`, which was introduced in Stata 13; the other commands use `gmm`, which was introduced in Stata 11). The certification scripts are run under Stata 17 and later.

Install the **ivonesamplemr** package within Stata from the SSC archive using

```stata
ssc install ivonesamplemr
```

or for the very latest version install from the GitHub repo

``` stata
net install github, from("https://haghish.github.io/github/")
github install remlapmot/ivonesamplemr
```

Or use the following code
``` stata
net install ivonesamplemr, from("https://raw.githubusercontent.com/remlapmot/ivonesamplemr/main/") replace
do "https://raw.githubusercontent.com/remlapmot/ivonesamplemr/main/dependency.do"
```

Launch the main package helpfile with
``` stata
help ivonesamplemr
```

To check for an update to the package run within Stata
``` stata
adoupdate ivonesamplemr, update
```

Uninstall the package within Stata using
``` stata
ado uninstall ivonesamplemr
```
