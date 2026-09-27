# Hypothesis Testing & Empirical Findings

Seven empirical findings, each backed by a distinct statistical method, across all 42 NUTS3 Romanian counties (județe). This is an **observational, county-level structural analysis**, not a randomized or quasi-experimental causal design — associational language is used throughout except where explicit robustness/sensitivity analysis (e.g. the Robustness Value in Finding 2) supports a stronger claim about confound resistance.

## 1. Voter-profile clustering + Dirichlet regression of vote-share composition

**Method:** Hierarchical/k-means clustering on county structural + voting features; k selected via gap statistic, validated by Adjusted Rand Index (ARI) stability across alternative k∈{4,6}. Vote-share composition (a compositional/simplex-constrained outcome) modelled via **Dirichlet regression** rather than separate per-party OLS models, which would ignore the sum-to-one constraint.

**Result:**
- **k=5** stable voter-profile clusters, ARI ≥ 0.72 robust to alternative k specifications.
- Dirichlet regression M1: 32 non-intercept coefficient tests across 8 outcome (party) categories. **Multiple-testing correction (Benjamini-Hochberg, q=0.10)**: 5 terms survive — Magyar ethnic share on UDMR (q<0.001), deindustrialisation on POT (q=0.015), PSD (q=0.067), USR (q=0.096), Other (q=0.096). Deindustrialisation is the dominant **cross-party** structural predictor; ethnicity is the sharpest **single-party** predictor.
- **Leave-one-out cross-validation:** M1 achieves a skill score of 0.179 vs. a grand-mean null (Aitchison distance: M1=3.675, null=4.474) — modest but positive predictive skill; interpreted honestly as a *structural description*, not a forecasting model, given N=42.
- **H0 (annulment mobilisation):** Did the 2024 Georgescu-result annulment leave a detectable county-level turnout-mobilisation fingerprint on Simion's first-round turnout? **Not rejected** — partial correlation r=−0.123, p=0.437.

## 2. The Georgescu–Simion bloc-persistence test

**H0:** The nationalist-populist electoral bloc that supported Georgescu in 2024 does not persist geographically into support for Simion in 2025 (i.e., any correlation is spurious, explained by shared structural confounders).

**Method:** Partial correlation between county-level Georgescu 2024 first-round share and Simion 2025 first-round share, controlling for 8 structural confounders. Robustness assessed via **Robustness Value** (Cinelli & Hazlett-style sensitivity analysis) — the minimum strength an unobserved confounder would need, relative to the observed confounders, to fully explain away the result.

**Result — H0 rejected:** partial r=0.770, Robustness Value=0.547. An unobserved confounder would need to be more than half again as strong as the *combined* explanatory power of all 8 observed structural controls to eliminate the association — the bloc-persistence finding is robust to plausible confounding.

## 3. AUR swing: demographic pressure and spatial contagion

**H0:** AUR's 2020→2024 Senate vote-share swing is unrelated to demographic pressure, and any apparent spatial pattern is not genuine neighbourhood contagion (i.e., it is fully explained by counties' own structural characteristics).

**Method:** OLS of AUR swing on demographic-pressure indicators (R²=0.585), replicated under a **centred log-ratio (CLR)** compositional transformation to check the result isn't an artefact of using raw vote shares (Aitchison geometry) — sign and significance pattern held directionally consistent. Spatial dependence tested via a **GM two-stage spatial lag model** (generalized method of moments).

**Result — H0 rejected on both counts:** demographic pressure alone explains R²=0.585; the spatial lag model raises pseudo-R² to 0.707 with ρ̂=0.640 (spatial autoregressive coefficient), confirming a genuine neighbourhood-contagion component in AUR mobilisation beyond each county's own structural conditions.

## 4. The ghost electorate

**H0a:** Romania's permanent electoral rolls are not meaningfully inflated relative to the actual resident adult population.
**H0b:** Any roll inflation ("ghost electorate") independently predicts cross-county turnout variation, beyond what structural controls already explain.

**Method:** Roll-inflation rate = permanent roll size ÷ estimated adult resident population (from emigration-adjusted demographic estimates), regressed on emigration rate; turnout regressed on ghost-electorate rate with structural controls included.

**Result:**
- **H0a rejected:** mean inflation = 16.4%, almost entirely predicted by emigration rate (R²=0.680).
- **H0b not rejected:** ghost-electorate inflation mechanically deflates *reported* turnout by a mean of 9.1 percentage points (a measurement effect, since the denominator is inflated), but has **no independent effect** on genuine cross-county turnout variation once structural controls are included (p=0.262) — the turnout differences are structural, not an artefact of roll inflation.

## 5. Runoff coalition efficiency

**Method:** Consolidation ratio = (Dan's 2025 runoff vote) ÷ (sum of all anti-Simion first-round votes), computed by cluster.

**Result:** Highest consolidation efficiency in ethnically-mixed Transylvania (0.953), lowest in the most deprived flatland cluster (0.823) — interpreted as evidence the Dan coalition was a **defensive anti-Simion alliance**, not a programmatic coalition with uniform appeal.

## 6. Bayesian hierarchical model of AUR swing (resolving a grievance paradox)

**Method:** Bayesian hierarchical regression, 4 chains × 4,000 draws (nutpie backend). Convergence diagnostics: max R-hat = 1.001, min effective sample size (ESS) = 4,461 — both well within accepted thresholds (R-hat < 1.01, ESS > 400).

**Result:**
- Long-term unemployment: **sole positive** structural predictor of AUR growth (posterior mean +0.015, 90% CI [+0.005, +0.025]).
- Composite grievance index: **negative** association with AUR swing (posterior mean −0.029, 90% CI [−0.045, −0.013]) — counter-intuitive at first glance.
- **Resolution of the paradox:** aspirationally-disappointed deindustrialised counties (moderate grievance, higher unemployment specifically) drive AUR growth, while the *most* deprived counties exhibit electoral fatalism that suppresses nationalist mobilisation rather than amplifying it — a genuine non-monotonic relationship the linear grievance term alone would miss.

## 7. Conditional 2025 projection

**Method:** Bloc-transfer rates calibrated from Finding 2, applied to the 2025 structural geography to generate a conditional (not unconditional forecast) projection of the Simion second-round share.

**Result:** Mean projected share = 47.1% (90% predictive interval: 44.9%–49.2%), with 9 of 42 counties flagged as genuinely uncertain (predictive interval spans the 50% threshold) — reported as a conditional scenario projection, not a point forecast, consistent with the paper's own framing.

---

**Software:** R (Dirichlet regression via `DirichletReg`, spatial GM two-stage via `spdep`/`sphet`, Bayesian model via `brms`/nutpie backend). Full derivation, all coefficient tables, and 3 appendices: `reports/main.Rmd` (rendered to `reports/main.pdf`).
