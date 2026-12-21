---
name: rainbowstats-cross-section
description: "Use to analyze a CSV dataset with the RainbowStats connector: OLS, collinearity, robust standard errors, influence checks, group-slope tests, and model-search stability on a cross section."
---

# RainbowStats: cross-section studies

Load `rainbowstats-core` first for syntax and reporting rules.

## Load the data
```
C=CROSS_SECTION("https://vincentarelbundock.github.io/Rdatasets/csv/datasets/swiss.csv")
EXTRACT(C,"summary")
EXTRACT(C,"correlation")
```
- CSV hosts are limited to an allowlist. If a host is refused, say so and ask the
  user for an allowed copy; do not try another route around it.
- Column names are case-sensitive. Use them exactly (for example `Infant.Mortality`).
- Each row is one observation. Check whether spatial or temporal dependence could affect inference.

## Interactive case influence

Run this complete example in one tool call.

```text
C=CROSS_SECTION("https://vincentarelbundock.github.io/Rdatasets/csv/datasets/swiss.csv")
M=EXTRACT(C,"ols_model:Fertility:Agriculture,Examination,Education,Catholic,Infant.Mortality")
EXTRACT(M,"influence_widget")
```

For this model, `widget` opens the generic result explorer. Use `influence_widget` for the case plot. For numbers, rerun the setup with `influence` or `loo_stability` as the final extract. For examples with multiple extracts, use one final extract per call and repeat the assignments.

## Fit and check a model
```
M=EXTRACT(C,"ols_model:Y:X1,X2,X3")
EXTRACT(M,"coefficients")
EXTRACT(M,"vif")
EXTRACT(M,"hc3")
EXTRACT(M,"loo_stability")
```
- `vif` reports variance inflation factors and tolerance. As a rule of thumb, values
  under 5 are moderate; do not treat any cutoff as a test.
- `hc3` gives heteroskedasticity-robust standard errors. It does not change the fit.
- `loo_stability` refits with each row deleted and reports each coefficient's minimum,
  maximum and number of sign changes. Check valid deletion counts before interpreting sign changes.
- Other documented extracts: `leverage`, `cooks_distance`, `studentized`, `dfbetas`,
  `influence`, `influence_widget`. Confirm with `DESCRIBE_COMMAND("CROSS_SECTION")`
  before use. For long results, page with `influence:101`.
- Variance test: `BREUSCH_PAGAN(C,"Y","X1,X2")`. Koenker is the primary result.
  Failing to reject does not establish constant variance, and n is often small.

## Derived columns and subsets
```
C2=EXTRACT(C,"derive:G=Catholic>50")
C3=EXTRACT(C2,"derive:Inter=G*Education")
C4=EXTRACT(C,"drop_rows:45,46,47")
```
- `derive:` makes a numeric column; chain it. `filter:` evaluates a numeric condition. `include_rows:` and
  `drop_rows:` use original CSV row IDs.
- State any cutoff you chose (for example 50%) and whether it was chosen before inspecting results.

## Does a slope differ by group?
```
ANCOVA(C2,"Fertility","Education","G")
```
- It tests separate slopes against a common slope and reports each group's slope and
  N. Adjusted means use the common slope; a comparison outside a group's range is
  extrapolation.
- Keep the full sample as the primary fit. Label any justified deletion check as sensitivity analysis and report both fits.

## Model search and its stability
```
D=DISCOVER_CROSS_SECTION_MODEL(C,"Y","X1,X2,X3","seed=42;holdout=20;repeats=5;benchmark=full|X1,X2")
EXTRACT(D,"benchmarks")
EXTRACT(D,"paired")
EXTRACT(D,"stability")
EXTRACT(D,"rejected")
EXTRACT(D,"candidates")
EXTRACT(D,"validation")
```
- It reserves a holdout, ranks candidates by cross-validation, and applies a
  one-standard-error rule that prefers fewer parameters.
- A candidate needs enough training rows (at least the larger of 12 and 5 times its
  parameters); the full model can be rejected for that reason on small data. Use the
  `benchmark=` option to evaluate a named model on the same split.
- `repeats>1` runs several splits. Winner frequencies describe stability; splits
  overlap, so they are not independent.
- It reports no p-values after selection. Do not add them.

## Interpreting
- Provinces, counties, firms and other aggregate units give ecological results. They
  do not describe individuals.
- State sample size next to every claim. Small samples make holdout error noisy.
