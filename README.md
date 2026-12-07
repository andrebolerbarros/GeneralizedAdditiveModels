# Generalized Additive Models

A short primer on GAMs with `mgcv`, and three worked examples on simulated data. This is a starting point, not a full course.

- [`GAM_Notes.md`](GAM_Notes.md): what a GAM is, model families, diagnostics, good practice, tooling and references.
- [`workflow/98_notebooks/01_gam_basics_simulated.qmd`](workflow/98_notebooks/01_gam_basics_simulated.qmd) ([rendered HTML](workflow/98_notebooks/01_gam_basics_simulated.html), download to view): recover a known smooth, check the basis dimension, compare REML with GCV.
- [`02_hierarchical_gams_simulated.qmd`](workflow/98_notebooks/02_hierarchical_gams_simulated.qmd) ([HTML](workflow/98_notebooks/02_hierarchical_gams_simulated.html)): shared, partially pooled and separate group smooths.
- [`03_concurvity_simulated.qmd`](workflow/98_notebooks/03_concurvity_simulated.qmd) ([HTML](workflow/98_notebooks/03_concurvity_simulated.html)): nonlinear dependence between predictors and what it does to individual smooths.

**Planned, not done yet:** `hnp` / `mgcViz` adequacy checks, time series with `mvgam`.

## Requirements

R with `mgcv` and `ggplot2`; Quarto to render. The saved render used R 4.6.2 and mgcv 1.9.5. No data files are needed.

```bash
quarto render workflow/98_notebooks/01_gam_basics_simulated.qmd
quarto render workflow/98_notebooks/02_hierarchical_gams_simulated.qmd
quarto render workflow/98_notebooks/03_concurvity_simulated.qmd
```

Drafted with AI assistance.

## License

MIT — see [`LICENSE`](./LICENSE).
