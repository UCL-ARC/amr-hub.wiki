# Metrics of Interest and Patterns

This page summarises evidence-backed patterns from the TRE analysis described
in PR #217 and proposes how corresponding AMR-Hub outputs could be compared
with routinely collected data (RCD).

## Data structure summary

The source is a TRE database containing roster records and staff event records.
Roster start/end records are paired to define shifts; staff events within a
shift are then ordered as a sequence. The derived canonical dataset uses
pseudonymous staff and shift identifiers, and represents activity classes
(flowsheet, workstation, and door message), with optional event time, role,
roster unit, and resolved location. Raw staff identifiers remain in the
database, and absolute timestamps are omitted from the canonical dataset by
default.

Location resolution is uneven: flowsheet events can map directly to a room;
workstation locations are inferred from nearby flowsheet records; door
messages identify door points but do not indicate direction; other events can
remain unresolved. These records are event observations, not continuous
tracking of staff movement.

## Scope and evidence boundary

The findings below are taken from the aggregate descriptions in PR #217 and
its analysis handover. They do not reproduce the underlying TRE outputs.
Spatial learnability and rollout results are stated to remain in the TRE and
are therefore not reported here. No raw event, shift, staff, room-name, or
door-code data should be added to this page.

The entries distinguish measured activity-class findings from exploratory
results and limits in what the data can observe. They should not be read as
claims that the analysis has validated individual staff behaviour or
movement.

## Candidate patterns and corresponding RCD comparisons

| Candidate pattern / metric | Evidence reported in PR #217 | Comparison with RCD | Interpretation and caveats |
| --- | --- | --- | --- |
| **Activity classes show local persistence.** Repeated flowsheet and workstation events are common local transitions (`FS → FS`, `WS → WS`). | The handover describes strong local persistence, especially for these two transitions. | Using the same activity definitions and shift boundaries, compare the transition matrix and the proportion of transitions that remain in the same class. Report event coverage and missing/unknown classes alongside the rates. | This describes recorded activity-class sequences, not continuous activity or physical movement. Do not infer that repeated events mean a person stayed in one location. |
| **Recent activity history is informative for predicting the next activity class.** | On a shift-held-out test, next-class top-1 accuracy was about 76% for the majority baseline, 88.6% with current and previous class, and 88.7% with full context. | Evaluate the simulation and RCD sequences with the same class taxonomy, shift construction, train/test protocol, and top-1/top-3 metrics. Compare transition distributions as well as predictive scores; show coverage and uncertainty. | These are next-class results only. The extra time/role/unit context changed pooled top-1 by about 0.1 percentage points over current-plus-previous class. The split held out shifts, not people; the same staff member could appear in both sets, so generalisation to unseen staff has not been tested. |
| **Activity-sequence clusters are exploratory, not established staff types.** | Trigram clustering selected `k = 3` as the best score among the tested `k = 2–6`, but the reported clusters overlap and appear more like a continuum. | If comparing simulated and RCD sequences, use the same event coding and feature construction, then assess cluster stability and separation as well as cluster proportions. Do not equate labels across datasets without checking that the groupings are comparable. | The clustering stage was not recovered in the repository. Treat this as a tentative description, not a validated taxonomy or evidence of distinct staff populations. |
| **Spatial movement is only partially observable from these records.** | Flowsheets are the only direct room mapping; workstation mapping is partial; door messages can identify a door but give no direction and are described as sparse and uneven. The handover states that room learnability and rollout results remain in the TRE. | Before comparing room occupancy or transitions, quantify location-resolution coverage and unmatched records in each dataset. Compare room-level patterns only for records with an authorized, sufficiently reliable mapping; keep door counts separate from inferred routes. | Do not claim that the activity-class results demonstrate movement prediction. Do not publish room/door identifiers or TRE-only spatial results here. Any additional spatial finding requires an approved TRE disclosure review. |

## Conclusion

The TRE analysis provides evidence that recent activity-class history is
useful for predicting the next recorded activity class, while adding broader
context made little difference to the pooled score. This supports comparing
activity-class frequencies, transitions, and held-out prediction between
simulated sequences and RCD, provided that event and shift definitions are
aligned and data coverage is reported. It does not establish that staff
movement can be predicted: spatial observations are incomplete, door records
have no direction, and the spatial learnability results are not available in
the PR. Treat the clustering as exploratory, and do not infer movement or
individual behaviour from these findings.

## References and provenance

- [PR #217: “add docker image analyses”](https://github.com/UCL-ARC/amr-hub/pull/217), especially the handover and learnability-analysis changes.
- [PR #217 analysis README: `learning-from-data/README.md`](https://github.com/UCL-ARC/amr-hub/blob/b6d9d91fa094de5089b6c484910021f7118727a/learning-from-data/README.md).
- [PR #217 handover: `docs/AMR_HUB_handover.md`](https://github.com/UCL-ARC/amr-hub/blob/b6d9d91fa094de5089b6c484910021f7118727a/docs/AMR_HUB_handover.md).
- [PR #217 analysis-method comparison: `docs/learnability-analysis-changes.md`](https://github.com/UCL-ARC/amr-hub/blob/b6d9d91fa094de5089b6c484910021f7118727a/docs/learnability-analysis-changes.md).
- [Issue #245](https://github.com/UCL-ARC/amr-hub/issues/245) defines the requested patterns as “stylised facts” and cites Grimm and Railsback, [“Pattern-oriented modelling: a multi-scope for model development and validation”](https://royalsocietypublishing.org/rstb/article-abstract/367/1586/298/21739/Pattern-oriented-modelling-a-multi-scope-for?redirectedFrom=fulltext).
- [Issue #246](https://github.com/UCL-ARC/amr-hub/issues/246) requests an explanation of how the metrics and patterns would be compared with RCD.
