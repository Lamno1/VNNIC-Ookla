# Decision stability of provincial improvement rankings

Status: exploratory specification written before the new ranking/selection calculations,
after exposure to all-quarter, half-year and 2023–2024 findings. Not preregistered.
The author requested evidence assessing a possible contribution; no outcome is required
to be positive and no search for a favourable specification is authorised by this design.
Existing analyses/manuscript/frozen code will not be overwritten.

## Exact question and contribution candidate

Does switching between VNNIC and Ookla or temporal supports change which observed
provinces are classified among the fastest improving, and does this occur also for
2023–2024? This is a descriptive decision-stability audit, NOT accuracy validation,
causal attribution, a new rank statistic, or a verified first-in-literature claim.
Selection by speed improvement alone is an illustrative analytical classification,
not a sufficient rule for allocating infrastructure funds or identifying need.

## Fixed design

- Two endpoint periods: 2021 to 2024 and 2023 to 2024, kept separate.
- Seven matched supports: Q1–Q4, H1, H2, annual. No rolling supports, removal of
  April/May 2024, or search over additional baseline years.
- Core source definitions: VNNIC median directly over published monthly values,
  requiring >=2/3 months, >=5/6, >=9/12 respectively. Ookla unweighted tile-median
  province-quarter series; median of the two/four quarter summaries for H/year,
  requiring all constituent Ookla quarters (the realised data are complete).
  Those are different observational units, not harmonised microdata estimands.
- Primary improvement: log(endpoint/start). Secondary: endpoint minus start Mbps.
- Primary selection size k=10, descriptive sensitivity k=5 and k=16. These are
  illustrative group sizes, not a known policy budget or substantively validated cutoff.
- Four saved panels per period: base; VNNIC monthly arithmetic mean with the
  same availability rule; complete-month median; complete-month mean. Ookla
  unchanged. Use a common province set across ALL seven supports, both sources,
  and both endpoint years within each panel. Do not mix denominators.
- Aggregation is symmetric over all seven supports for VNNIC. A full alternative
  Ookla tile estimator panel is unavailable; do not invent or substitute it.
- Core panel is two sources x seven supports =14 rankings per period/metric.
  Quarter-only and non-Q2-support subset (Q1,Q3,Q4,H2: none include Q2) summaries
  are mandatory, so larger aggregate windows do not create all the reported variation.
  The latter subset excludes the whole quarter, not only anomalous months; it is a
  diagnostic and cannot establish a cause. It was specified after Q2 findings were known.

## Outcomes, all reported

1. Matched-source comparisons: all seven within-support comparisons.
2. Matched-source within-window comparisons: all 21 pairs of supports for each
   source, with explicit source/window axes; never interpret changing windows as
   manipulation of the same estimand.
3. For every comparison: Spearman, Kendall tau-b; average and maximum absolute
   rank displacement; common top-k mass, retention, weighted Jaccard; and strict
   pairwise order inversions out of jointly untied province pairs. Report ties and N.
4. Per-province descending average ranks, minimum/maximum/range across supports,
   selection membership/frequency within each source and across the 14 rankings.
   Frequencies are equally weighted scenario frequencies, NOT probabilities or
   confidence and NOT 14 independent replications. Keep windows/sources balanced;
   report quarter-only and non-Q2 subsets separately. No composite quality score.
5. Count provinces always/ever/never selected in each fixed set; report complete
   source/window tables and province identities, not only illustrative extremes.
6. For every province pair, report positive, negative and tied order counts across
   the fixed 14 rankings, and whether both strict directions occur. This localises
   discordance hidden by a global correlation. It is not a new mathematical metric.
7. Across VNNIC monthly mean/median choices, report all matched rankings' top-k
   retention and displacement, not only the least stable support.

Ranks use average ties, descending. For top-k boundary ties allocate remaining slots
equally across the tied provinces. Each top-k vector sums to k; common mass is the
sum of componentwise minima, retention=common mass/k, Jaccard=mass/(2k-mass).
For no boundary ties these reduce to ordinary intersection, overlap/k and Jaccard.
Do not use province name or input row order to break ties. Report boundary tie counts.
Pair inversions count (a_i-a_j)*(b_i-b_j)<0 without multiplying numerically; tied
pairs excluded from denominator and separately counted. No significance labels,
p-values, confidence intervals, sampling claims or independent-bootstrap inference.

## Interpretation and stopping rule

All observed replacements and reversals are effect magnitudes, with no binary
threshold asserted to establish novelty. If changes are small, confined to Q2,
absent in 2023–2024, or disappear under complete data/mean aggregation, report
that limitation. Strong aggregate correlation with top-group turnover, if observed,
shows that the global statistic alone does not determine group membership; do not
select a correlation cutoff retrospectively. Report both periods regardless.
One implementation, one independently written calculation path, complete outputs,
and an audit against neighbouring literature complete this task. Failure of the
proposed contribution is an acceptable stopping outcome; no iterative fishing.

## Validation and provenance

Check monthly/quarterly uniqueness and overlapping Ookla tables before loading.
Save raw reaggregated panel, every rank and membership, all comparisons, pair
counts, province names/IDs, input/code/spec SHA256 and package versions. Reconcile
core L3/L4 values with existing tables. Independently reaggregate saved input tables
without upg_common or analysis functions; recalculate rankings, selection, pair flips
and summaries using a second path. Include synthetic boundary ties, identical,
reversed and strictly monotone rankings, and verify input row-order invariance.
Neither path is an independent research team or an independent source of measurements.
No frozen manifests will be silently refreshed to hide file differences.

## Numerical implementation correction during validation

The first independent check found that pandas grouped arithmetic means and the
column-wise mean used different floating-point summation, breaking an exact tie
in a secondary Mbps ranking. Both real-data paths now use Python math.fsum for
arithmetic monthly sums before dividing by counts, independently grouped in the
two implementations. This prevents input-order-dependent summation; no outcome
threshold or rounding tolerance was tuned. Median definitions and the fixed design
are unchanged. The preliminary run is not the final validated result.
