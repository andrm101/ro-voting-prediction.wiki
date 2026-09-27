# RO-Voting-Prediction

**Multi-method structural analysis of Romania's 2024–2025 electoral cycle — clustering, Dirichlet regression, spatial lag models, Bayesian hierarchical modelling, and conditional projection — across all 42 NUTS3 counties.**

ML-driven model predicting Romanian voting patterns at sub-national level using NUTS 2/3 socio-economic and demographic indicators from Eurostat and official election results from roaep.ro. Covers Presidential (2019, 2024), Parliamentary (2020, 2024), Local (2020, 2024), and European Parliament (2019, 2024) elections.

## Abstract

Romania's 2024–2025 electoral cycle produced historic parliamentary fragmentation and the unexpected rise of nationalist-populist candidates, culminating in a second-round presidential contest between George Simion and Elena Lasconi-Dan. Using official county-level (județ) data for all 42 NUTS-3 units and a multi-method analytical framework, this paper documents seven empirical findings — summarised in [Hypothesis Testing & Empirical Findings](Hypothesis-Testing-and-Empirical-Findings). Under the 2025 structural geography and calibrated bloc transfer rates, a conditional projection places the mean Simion second-round share at **47.1%** (90% PI: 44.9%–49.2%), with 9 of 42 counties in genuine uncertainty.

**Keywords:** Romanian elections, Dirichlet regression, electoral geography, deindustrialisation, spatial autocorrelation, ghost electorate, compositional data, Bayesian hierarchical model, conditional projection.

## Seven headline findings (see wiki page for full statistics)

1. **Five stable voter-profile clusters** (ARI≥0.72 across k∈{4,6}); deindustrialisation is the dominant cross-party predictor (5 terms survive BH-FDR q=0.10); ethnicity is the sharpest single-party predictor. Georgescu-annulment mobilisation on Simion's turnout: **no detectable effect** (r_partial=−0.123, p=0.437).
2. **Nationalist-populist bloc persistence**: Georgescu 2024 → Simion 2025 partial correlation r=0.770 after controlling for 8 structural confounders (Robustness Value=0.547).
3. **AUR's 2020–2024 Senate swing** explained by demographic pressure (R²=0.585); spatial lag model raises pseudo-R² to 0.707 (ρ̂=0.640) — genuine neighbourhood contagion beyond shared structural conditions.
4. **Ghost electorate**: permanent rolls inflate 16.4% vs. estimated adult resident population (predicted by emigration, R²=0.680); deflates turnout by 9.1pp on average but has **no independent effect** on turnout variation once structural controls included (p=0.262).
5. **Runoff consolidation**: Dan's anti-Simion coalition most efficient in ethnically-mixed Transylvania (0.953), weakest in the most deprived flatland cluster (0.823) — a defensive, not programmatic, coalition.
6. **Bayesian hierarchical AUR model** (4×4000 draws, max R-hat=1.001): long-term unemployment is the sole positive structural predictor of AUR growth (+0.015, 90% CI [+0.005,+0.025]); higher composite grievance is associated with **lower** AUR swing (−0.029, 90% CI [−0.045,−0.013]) — a paradox resolved by distinguishing aspirationally-disappointed deindustrialised counties from the worst-off counties where electoral fatalism suppresses mobilisation.
7. **Conditional 2025 projection**: mean Simion second-round share 47.1% (90% PI 44.9–49.2%), 9/42 counties genuinely uncertain.

## Figures

![Final vote-profile clusters](images/06c_vote_profiles_final.png)
*Five structurally coherent county voter-profile clusters (k=5, ARI≥0.72 robust to k∈{4,6}).*

![Partial correlation by cluster](images/07a_partial_corr_clusters.png)
*Georgescu 2024 → Simion 2025 bloc persistence, controlling for structural confounders.*

![AUR swing heatmap](images/09a_swing_heatmap.png)
*2020–2024 AUR Senate swing by county.*

![Ghost electorate rate, ranked](images/10c_ger_ranked.png)
*County-level electoral-roll inflation rate vs. estimated resident population.*

![Romania county map](images/11a_romania_map.png)
*NUTS3 county reference map.*

![Dirichlet regression cluster predictions](images/08a_dirichlet_cluster_pred.png)
*Fitted vs. observed vote-share composition by cluster (Dirichlet regression).*

## Architecture

```mermaid
flowchart TD
    Eurostat["Eurostat NUTS2/3 socio-economic data"] --> Ingest["01_ingest/"]
    Roaep["roaep.ro official election results"] --> Ingest
    Ingest --> Clean["02_clean/"]
    Clean --> Features["03_features/"]
    Features --> Cluster["06 Clustering — 5 voter-profile clusters"]
    Features --> Dirichlet["08 Dirichlet regression — vote-share composition"]
    Features --> Transfer["07 Bloc transfer analysis"]
    Features --> Swing["09 Swing / spatial lag models"]
    Features --> Ghost["10 Ghost electorate analysis"]
    Features --> Bayes["14 Bayesian hierarchical model"]
    Cluster --> Report["reports/main.Rmd -> main.pdf"]
    Dirichlet --> Report
    Transfer --> Report
    Swing --> Report
    Ghost --> Report
    Bayes --> Report
```

## Pages

- [Hypothesis Testing & Empirical Findings](Hypothesis-Testing-and-Empirical-Findings)
