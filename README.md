# PA-Measles-Outbreak

An analysis of Pennsylvania's 2026 measles outbreak, testing whether population density or vaccination rate better explains county-level case counts, and whether the outbreak's geographic pattern reflects density-driven spread or clustering of under-vaccinated populations.

## Motivation

Pennsylvania's measles outbreak began largely in Lancaster County, home to a large Plain (Amish/Mennonite) community, and has since produced additional foci in central and west-central Pennsylvania. A common intuition is that lower-density, more rural areas should see less spread than urban areas. This project tests that intuition against the alternative that vaccination coverage, and specifically how under-vaccination is structured within and across counties, better explains where measles takes hold regardless of density.

## Key Findings (through MMWR week 52, 2026; 2,040 cases in 47 of 67 counties)

**Vaccination coverage is a stable negative predictor of case counts.**
In the negative binomial model (log population offset), each 1-percentage-point increase in county kindergarten MMR coverage was associated with a 21.8% lower case rate (rate ratio 0.78, 95% CI 0.68–0.90). The coefficient was stable in sign and magnitude across the 20 weekly snapshots.

**Density has no raw relationship with cases, but is negative after controlling for coverage.**
Pearson, Spearman, and Kendall correlations between density and cases are near zero. In the regression, density has a significantly negative coefficient once vaccination rate is held constant, consistent with a suppression effect (denser counties tend toward somewhat higher coverage). This argues against density as a driver of county-level counts. It does not show that density is protective, and the coefficient may be sensitive to a few very dense zero-case counties such as Philadelphia and Delaware.

**Cases cluster geographically in two regions.**
Global Moran's I on log(1 + cases) was positive at every snapshot and rose from about 0.34 to about 0.43 after a central Pennsylvania cluster emerged around week 40. Local Moran's I identifies a southeastern cluster (Lancaster, Lebanon, Dauphin, Berks) and a central cluster (Mifflin, Snyder, Union, Centre, Juniata, Clearfield) at unadjusted permutation p < 0.05. **No county's local statistic survives FDR adjustment**, so these clusters are exploratory.

**An earlier finding was withdrawn.**
Version 1 reported Berks and Dauphin as significant negative outliers. That result came from analytic p-values on extremely skewed counts and does not hold under permutation inference on the log scale.

**Under-vaccination structure is visible at the school level.**
Lancaster County's kindergarten MMR rates range from 26.1% to 100% across 83 reporting schools. Plain-community-flagged schools (n = 7) have a median of 57.1% (mean 56.3%) versus 91.4% (mean 88.6%) for all other schools (n = 76; Wilcoxon p < 0.001).

**A large under-vaccinated pocket does not by itself produce a large outbreak.**
Allegheny County has the most kindergarteners in schools below 70% MMR coverage but had recorded only 2 cases by week 52.

**Counties with near-uniform sub-threshold coverage can also sustain outbreaks.**
Mifflin County has the highest incidence in the state (474.8 per 100,000). Four of its five schools sit narrowly below the 95% threshold (mean 91.0%), and one school is flagged at 66.7%, so it may combine diffuse and concentrated structure.

**A third focus formed where county coverage is 91–93%.**
Jefferson, Indiana, Clearfield, and Clarion Counties. There is no apparent plain-community subgroup difference between these schools.

## Methods

**Data collection.** County case counts were pulled manually from the PA DOH measles dashboard, which is not scrapable. For each MMWR week, the Monday pull is used, or Wednesday if no Monday pull exists, giving 20 snapshots (weeks 33–52). Kindergarten MMR coverage is from the PA DOH 2025–26 school immunization data. Density is Census population divided by county area.

**Correlation.** Pearson, Spearman, and Kendall are run in parallel because case counts are zero-heavy and skewed, which violates the assumptions of any single method.

**Regression.** Poisson, negative binomial (NB), and zero-inflated negative binomial (ZINB), each with a log population offset to model rate rather than raw count. Poisson was rejected for severe overdispersion (deviance/df ≈ 60). NB and ZINB fit similarly at every snapshot, and NB had the lower AIC at week 52 (481.0 vs 482.4), so NB is used for interpretation. Rate ratios are exp(β × 0.01) for vaccination rate and exp(β × 100) for density.

**Spatial autocorrelation.** Global and local Moran's I (`spdep`) with queen-contiguity adjacency from `tigris` county boundaries. Because case counts are extremely skewed, statistics are computed on log(1 + cases) with 1,000-permutation inference (`moran.mc`, `localmoran_perm`). Local p-values are reported unadjusted and Benjamini–Hochberg FDR-adjusted across the 67 counties.

**School-level analysis.** Within-county school MMR distributions. In Lancaster, schools flagged as plain-community by name keyword (Mennonite, Amish, Anabaptist) are compared to all other schools with a Wilcoxon rank-sum test and Welch's t-test as a sensitivity check.

## Limitations

- **County resolution.** Public case data are county-level (small-cell suppression), so cases cannot be linked to the schools or communities studied. Results are aggregate patterns, not claims about any individual or family.
- **Cumulative, non-independent snapshots.** Successive snapshots describe one ongoing outbreak, so stability across snapshots is a robustness check, not replication.
- **Keyword-based plain-community flag.** Schools are identified by name, which likely under-ascertains plain-community schools. The Mifflin (n = 1 flagged) and statewide (n = 9) comparisons are descriptive.
- **Multiple testing.** Local Moran's I cluster results do not survive FDR adjustment.
- **Small sample and skew.** 67 counties and one extreme value (Lancaster) mean coefficient uncertainty is substantial.
- **Live outbreak data.** Results are as of 2026 MMWR week 52 and should be re-checked as the outbreak continues.

## Author

Evan M. Heffelfinger
