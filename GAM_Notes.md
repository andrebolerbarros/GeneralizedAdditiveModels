# Generalized Additive Models — notes

A short overview of GAMs: what they are, the main model families, how to check them, and tooling. Drafted with AI assistance.

## 1. What a GAM is

A GAM replaces the linear predictor's fixed-slope terms with **unknown smooth functions** estimated from the data:

$$
g(E[Y]) = \beta_0 + \sum_j f_j(x_j)
$$

where each $f_j$ is a smooth (typically a penalized spline basis) rather than a coefficient times $x_j$. This sits between linear/generalized linear models (fixed functional form) and fully nonparametric or black-box ML (no functional form, no interpretability) — and its reason to exist is that middle ground: **flexible enough to capture nonlinearity, structured enough to remain interpretable and to support inference** (CIs on smooth terms, significance tests on whether a term is linear/nonlinear/null at all).

GAMs recur across regression, time series, spatial/spatiotemporal data, mixed/hierarchical designs and distributional (GAMLSS-style) modeling, all built on the same smoothing/penalization core.

Three structural issues make GAMs non-trivial to just "pick up and use," for three reasons:

- **Basis and penalty choice isn't cosmetic.** Thin plate vs. cubic regression vs. cyclic vs. tensor-product bases encode different assumptions (periodicity, isotropy, interaction structure); picking the wrong one silently misspecifies the model rather than throwing an error.
- **Smoothness is a tuning parameter, not a hyperparameter you eyeball.** Under- or over-smoothing is estimated (GCV, REML, ML) rather than chosen by hand, but understanding *why* REML is generally preferred over GCV, and when the optimizer fails to converge to a sensible smoothness, requires understanding the underlying mixed-model representation of the penalty.
- **"Significant smooth" is a different claim than "significant slope."** Inference on smooth terms (edf, approximate p-values on whether $f_j \equiv 0$) is more subtle than GLM coefficient tests, and mgcv's own documentation is explicit that these p-values are approximate.

## 2. Model families

**Standard univariate smooths (the entry point).** A GAM with `s(x)` terms per covariate, fit via penalized regression splines. This is the baseline everything else builds on.

**Tensor product smooths / interactions (`te()`, `ti()`).** For interactions between covariates on different scales (e.g. space × time), where a simple 2D thin-plate smooth assumes isotropy that doesn't hold; `ti()` decomposes into main effects + pure interaction, which matters for interpretation.

**Hierarchical/mixed GAMs (HGAMs).** Smooth terms that vary by group (e.g. a global trend plus group-specific deviations), formalized by Pedersen, Miller, Simpson & Ross (PeerJ 2019) as an explicit taxonomy of model structures (shared smooth only, group-specific smooths with common or different wiggliness, etc.). It is a good reference for choosing an HGAM structure.

**GAMLSS-style / distributional GAMs.** Smooth terms on parameters beyond the mean (scale, shape), needed when variance or skew itself changes with covariates, not just the mean.

**Dynamic / State-Space GAMs for time series and forecasting (`mvgam`).** Extends GAMs into a Bayesian State-Space framework (via Stan) for multivariate time series forecasting, combining `mgcv`-style smooth terms in the observation model with explicit dynamic (AR, VAR, Gaussian Process) trend components in the process model. This is a materially different use case from a single cross-sectional smooth.

**Gaussian Process smooths as an alternative basis** (`bs = "gp"`), relevant specifically for irregularly-spaced time or spatial data where a standard spline basis is a poor fit.

## 3. Model checking and diagnostics

How far the fitted smooths can be trusted depends on these checks:

- **Basis dimension (`gam.check()` / `k.check()`)**: whether `k` is large enough for each smooth. Too small silently under-fits. The check is a test on residuals, not a guarantee, so read it rather than treating it as pass/fail.
- **Concurvity**: the GAM analogue of collinearity, for smooth (possibly nonlinear) relationships between predictors. Standard VIF does not catch it, and high concurvity can make individual smooth estimates unstable even when the overall fit looks fine.
- **Complementary adequacy assessments**: visual residual checks involve some subjectivity. Mainguy et al. (2026) propose two quantitative tools for `mgcv` models:
  - **Half-normal plots with simulated envelopes (`hnp`)**: the percentage of residuals outside the envelope, with a guideline of <5% for an adequate fit and 5–10% for an acceptable one. The percentage varies between runs, so repeat the diagnostic at least 10 times and summarise (mean or mode).
  - **`mgcViz` score**: a realized-coverage score for a chosen smooth or parametric term, compared against the nominal 80% interval. Above 80% suggests overfitting and below 80% underfitting.

  Their examples are fisheries GAMMs (continuous, count and proportion data), with code at [julienmainguy/GAM-adequacy](https://github.com/julienmainguy/GAM-adequacy).

## 4. Good-practice checklist

- **Smoothness selection method** — REML or ML over GCV by default (GCV is more prone to undersmoothing and to multiple minima).
- **Basis dimension (`k`) is a ceiling, not a target** — set generously, then let the penalty shrink it back; check via `k.check()` rather than assuming the default is adequate.
- **Report edf alongside significance** — a smooth with edf ≈ 1 is behaving linearly regardless of its p-value; this is a distinct, additional QC fact, not a replacement for the significance test.
- **Distinguish "wiggly because informative" from "wiggly because undersmoothed/overfit"** — visual/posterior-predictive checks per smooth, not just global deviance explained.
- **Extrapolation caveat** — smooths are locally estimated; predicting outside the range of the covariate data used to fit them is not defensible without an explicit justification.

## 5. Worked examples

The worked examples use **simulated data with a known ground truth**, so recovered smooths can be compared with the generating function.

- Done: [`workflow/98_notebooks/01_gam_basics_simulated.qmd`](workflow/98_notebooks/01_gam_basics_simulated.qmd), a single smooth with basis-dimension checks.
- Done: [hierarchical GAMs](workflow/98_notebooks/02_hierarchical_gams_simulated.qmd) and [concurvity](workflow/98_notebooks/03_concurvity_simulated.qmd).
- Planned: `hnp` / `mgcViz` adequacy checks, and `mvgam` for time series.
- For real data later, the [`gamair`](https://cran.r-project.org/package=gamair) package ships the datasets from Wood's book.

## 6. Tooling

**R (the ecosystem is overwhelmingly R-centric for GAMs):**

- [`mgcv`](https://cran.r-project.org/package=mgcv) — the base package; this is not optional tooling, it *is* the field standard implementation (Simon Wood is the author and also wrote the canonical textbook, see the references).
- [`gratia`](https://github.com/gavinsimpson/gratia) — ggplot2-based plotting and tidy helper functions for `mgcv` models (residuals, smooth visualization, derivatives, posterior simulation); the de facto companion package once you're past base `mgcv::plot.gam()`.
- [`gamFactory`](https://github.com/mfasiolo/gamFactory) — extends `mgcv` with "nested effect" smooths (smooths of a transformation of covariates), relevant for more exotic/multi-parameter (GAMLSS-style) model structures; more advanced/niche than `gratia`.
- [`hnp`](https://cran.r-project.org/package=hnp) and [`mgcViz`](https://cran.r-project.org/package=mgcViz) — adequacy/diagnostic tooling for §3 above (half-normal envelope plots and the under/overfitting coverage score respectively); `DHARMa` also relevant for overdispersion/zero-inflation checks on GAMM residuals.
- [`mvgam`](https://github.com/nicholasjclark/mvgam) — Bayesian State-Space Dynamic GAMs (via Stan/`cmdstanr`) for multivariate time-series forecasting; substantially heavier dependency chain (Stan) than base `mgcv`, so it is an optional, advanced step.

**Python:** the ecosystem is smaller. `pyGAM` exists, but its maintenance status and feature parity with `mgcv` were not checked here. These notes are R-only.

## References and further reading

**Tools and packages**

- [gratia](https://github.com/gavinsimpson/gratia) — ggplot2 plotting/helpers for `mgcv` GAMs
- [gamFactory](https://github.com/mfasiolo/gamFactory) — nested-effect smooths extending `mgcv`
- [mvgam](https://github.com/nicholasjclark/mvgam) — Bayesian Dynamic GAMs for multivariate forecasting (Stan-based)
- [gam-resources](https://github.com/noamross/gam-resources) — curated list of further GAM learning resources (course, talks, papers, blog); good as a meta-reference/index

**Course material**

- [physalia-gam-course](https://github.com/gavinsimpson/physalia-gam-course) — Gavin Simpson's GAM course materials
- [au-viborg-gam-course](https://github.com/gavinsimpson/au-viborg-gam-course) — Gavin Simpson's GAM course (Aarhus/Viborg)
- [gams-in-animal-science-manuscript](https://github.com/gavinsimpson/gams-in-animal-science-manuscript) — applied GAM manuscript/materials, animal science context
- [physalia-forecasting-course](https://github.com/nicholasjclark/physalia-forecasting-course) — ecological forecasting with `mvgam` and `brms`
- [QCBSRworkshops/workshop08](https://github.com/QCBSRworkshops/workshop08) — QCBS R workshop on GAMs

**Scientific sources — papers & books**

- Wood, S.N. — *Generalized Additive Models: An Introduction with R* — [Taylor & Francis](https://www.taylorfrancis.com/books/mono/10.1201/9781315370279/generalized-additive-models-simon-wood) — the canonical `mgcv`-aligned textbook; treat as primary reference, not supplementary
- Pedersen, Miller, Simpson & Ross (2019) — *Hierarchical generalized additive models in ecology: an introduction with mgcv* — [PubMed](https://pubmed.ncbi.nlm.nih.gov/31179172/) — the HGAM taxonomy paper referenced in §2
- Simpson, G.L. — *Modelling palaeoecological time series using generalized additive models* — [Frontiers in Ecology and Evolution](https://www.frontiersin.org/journals/ecology-and-evolution/articles/10.3389/fevo.2018.00149/full)
- Mainguy, McInerney, Millar, Valiquette, Bélanger & de Andrade Moral (2026) — *Generalized Additive Modeling of Ecological Data With mgcv: New Adequacy Assessment Tools* — [Ecology and Evolution, doi:10.1002/ece3.72825](https://onlinelibrary.wiley.com/doi/10.1002/ece3.72825) — describes the `hnp`/`mgcViz` adequacy assessments in §3; code and data at [github.com/julienmainguy/GAM-adequacy](https://github.com/julienmainguy/GAM-adequacy)
- Guisan, Edwards & Hastie (2002) — *Generalized linear and generalized additive models in studies of species distributions: setting the scene* — [Ecological Modelling, doi:10.1016/S0304-3800(02)00204-1](https://www.sciencedirect.com/science/article/pii/S0304380002002041) — general GLM/GAM framing paper (introduction to a special issue); useful as broad background/motivation, not GAM-specific depth
