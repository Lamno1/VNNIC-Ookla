# Half-year windows H1/H2: exploratory specification, 30 October 2026

Written before this half-year calculation, after exposure to quarterly/year-level results and at the author's explicit request. Not an external preregistration or confirmatory analysis. Retain all halves, years and outcomes, including reversals and missing cells. Do not choose a half after seeing results. No frozen script or result file will be overwritten.

## Question and scope

Does the descriptive four-level comparison change when the temporal support is six calendar months rather than a quarter or the stated year-level aggregation? Study 2021–2024, same 63 historical provinces. H1=January–June; H2=July–December. Retain the full H1/2021 despite the app's public launch on 2 April; label this baseline as spanning the pre-launch and launch period, not as six months of established app operation. Do not relabel April–June as H1.

## Source-specific aggregation

VNNIC: median directly across the six published province-month download values in the half, at least five observed months. Do not use a median of quarterly medians. Also compute strict six-of-six sensitivity, reporting losses and common counts; do not silently fill a month or drop a province. Ookla: median of the two province-quarter unweighted tile-median download values for that half, requiring both quarters; with two values this is their arithmetic midpoint. This is not a six-month pooled tile statistic or median across all tests. Preserve the source-specific two-stage construction and label it. A half-year comparison is a new estimand, not a mathematically necessary interpolation of quarter/year correlations.

Reuse the documented saved monthly table and province-quarter table, fixed province order and identifiers from upg_common.Data; inspect input uniqueness and overlap before importing its outputs. Verify any overlapping province-quarter values across base/extension files agree; fail on conflicts. Hash every input used, code, this specification, geometry identifier/order where available and source package versions. No new downloads. This reaggregates saved source summaries; it does not rebuild global Ookla tiles.

## Outcomes, reported symmetrically

- L1 H1 and H2, 2021→2024: both-positive and same-sign province counts; each source's ratio of cross-province medians; difference of log growth ratios V minus O; province counts with larger O growth.
- L2 H1 and H2, 2021→2024: six dispersion statistics (SD levels, SD logs, CV, IQR, p90/p10, max/min), each source's log ratio, and direct V-minus-O log-ratio contrasts (12 contrasts). Use ddof=1 for SD, NumPy percentile default linear interpolation as in all-quarter code.
- L3: source Spearman for every year × half (eight cells); H1/H2 separately, difference rho2024−rho2021. Also report each source's H1/H2 rank stability within each year descriptively.
- L4: Spearman of provincial log speed changes from H1/2021 to H1/2024 and H2/2021 to H2/2024; include changes in Mbps alongside log changes. Describe each source's correlation between the H1 and H2 provincial log-change vectors (cross-half stability).
- Strict coverage sensitivity recomputes these outputs on each required common set; report all N and changes to point estimates. Distinguish missing from failure.

## Uncertainty and validation

Nominal marginal 95% paired province percentile bootstrap intervals, B=5000, seed 20261010 and same shared resampling indices as upg_common for N=63; recompute ranks within resamples. For reduced common sets use same deterministic seed at the corresponding N. Resample the same province index for both sources, times and halves whenever comparing them. No p-values, Holm or new resolved/unresolved labels. Intervals describe the specified province-resampling procedure, not spatially validated uncertainty; existing simulations do not certify half-year inference. Report all nonfinite replicates; fail on undefined estimates or invalid bootstrap draws rather than silently remove them. No spatially corrected p is produced.

Validate loaded Q2 values against stored Q2 arrays, rank computations against SciPy on explicit repeated samples, and selected half-year aggregation/point statistics via a second implementation reading input tables directly. Compare all numerical results if repeated. Keep source counts/table of excluded IDs, input hashes, actual wall time and a machine-readable report. Existing quarter/year figures are comparators, not pass/fail targets for H1/H2.

## Manuscript integration rule

Keep quarterly comparisons as core; add H1/H2 as a labelled exploratory temporal-aggregation sensitivity with complete supplementary tables. Replace the obsolete statement that half-year windows were not evaluated; rolling windows remain unexamined. Explain aggregation differences and H1/2021 history. Discuss reversals or attenuation without claiming causality, accuracy, or spatially validated significance. Only expand abstract/discussion if results change the main descriptive conclusion. Preserve rev15 and the prior rev16 outputs in dated backups before revising rev16.
